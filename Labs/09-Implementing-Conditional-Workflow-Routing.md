# Lab 09 – Implementing Conditional Workflow Routing

## 1. Context

Not every request needs the same way. **Routing** means: look at the request, and send it to the right branch.

> **Concept – the reception of a hospital.** At the reception, somebody asks two questions and sends you to the right department. The reception does not treat you. If it sends you to the wrong place, the best doctor cannot help. So the reception must be simple and reliable, and it needs an answer for "I do not know".

Two ways to decide:

| | Rule in C# | Model |
|---|---|---|
| Good for | Numbers, codes, fixed words | Free text |
| Costs | Nothing | One small call |
| Mistakes | Only if the rule is wrong | Possible, so you need a default way |

## 2. Goal

- Route with a rule in C#.
- Route free text with a model and an `enum`.
- Give each branch its own instructions, and see the difference.
- Handle unsure cases.
- Measure how good the router is.

## 3. Prerequisites

- .NET 10 SDK (`dotnet --version` prints `10.0.x`)
- PowerShell or another terminal
- **One** AI provider: local Ollama (free, used for the outputs in this lab), a Groq API key, or an OpenAI API key

Local setup with Docker Desktop. The `docker run` line is needed only the first time:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker start learnpath-ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b
```

To use a hosted provider instead, set its key in the terminal. Never write a key in a source file.

```powershell
$env:GROQ_API_KEY = "<your-groq-key>"
# or
$env:OPENAI_API_KEY = "<your-openai-key>"
```

This lab stands alone. You do not need code from any other lab.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module12\Lab09
cd C:\LearnPath\Module12\Lab09
dotnet new console -n ConditionalWorkflow -f net10.0
cd ConditionalWorkflow
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
```

**Replace the entire file:** `Program.cs`

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";
```

Each step below adds one small file (one idea) and one line here, so you can run the ideas one at a time.

**Create:** `Ai.cs`

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Ai
{
    public static string Provider { get; private set; } = "";
    public static IChatClient Chat { get; } = CreateChatClient();

    // Sends one prompt (plus an optional system message) and returns the reply text.
    public static async Task<string> AskAsync(
        string prompt, string? system = null, float temperature = 0f, int maxTokens = 200)
    {
        List<ChatMessage> messages = [];
        if (system is not null) messages.Add(new ChatMessage(ChatRole.System, system));
        messages.Add(new ChatMessage(ChatRole.User, prompt));

        ChatResponse response = await Chat.GetResponseAsync(messages, Options(temperature, maxTokens));
        return response.Text.Trim();
    }

    // The Groq model "thinks" before it answers, and thinking uses output tokens too.
    public static ChatOptions Options(float temperature = 0f, int maxTokens = 200) => new()
    {
        Temperature = temperature,
        MaxOutputTokens = Provider == "Groq" ? maxTokens + 1000 : maxTokens
    };

    private static IChatClient CreateChatClient()
    {
        string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
        if (!string.IsNullOrWhiteSpace(groqKey))
            return Connect("Groq", "openai/gpt-oss-20b", groqKey, "https://api.groq.com/openai/v1");

        string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
        if (!string.IsNullOrWhiteSpace(openAiKey))
            return Connect("OpenAI", "gpt-4.1-mini", openAiKey, "https://api.openai.com/v1");

        string localModel = Environment.GetEnvironmentVariable("OLLAMA_MODEL") ?? "qwen2.5:3b";
        return Connect("Ollama", localModel, "ollama", "http://localhost:11434/v1");
    }

    private static IChatClient Connect(string provider, string model, string key, string endpoint)
    {
        Provider = provider;
        OpenAIClientOptions options = new()
        {
            Endpoint = new Uri(endpoint),
            NetworkTimeout = TimeSpan.FromMinutes(3)
        };
        return new OpenAIClient(new ApiKeyCredential(key), options).GetChatClient(model).AsIChatClient()
            .AsBuilder()
            .ConfigureOptions(o =>                                          // defaults for every agent
            {
                o.Temperature ??= 0f;
                o.MaxOutputTokens ??= provider == "Groq" ? 1300 : 300;
            })
            .Build();
    }
}
```

`Ai.cs` is plumbing, not the lesson. It picks a provider (Groq, then OpenAI, then local Ollama) and gives you `Ai.Chat`, the model behind every agent of this lab. The temperature is `0` by default, so that two runs differ because of **your change**, not because of chance.

### Step 2 – A rule decides

> **Concept.** `threadsafe: true` tells the framework that a step keeps no data of its own, so we may run the same workflow several times. `AddSwitch` works like a `switch` in C#: the first case that fits gets the message. `WithDefault` is for everything else. Never leave it out. A message without a branch disappears silently.

**Create:** `ByRule.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class ByRule
{
    public static async Task RunAsync()
    {
        ExecutorBinding read = ((Func<string, decimal>)(text => decimal.TryParse(text, out decimal d) ? d : -1)).BindAsExecutor("Read", threadsafe: true);
        ExecutorBinding small = ((Func<decimal, string>)(a => $"refund {a} automatically")).BindAsExecutor("Automatic", threadsafe: true);
        ExecutorBinding medium = ((Func<decimal, string>)(a => $"ask the team leader about {a}")).BindAsExecutor("TeamLeader", threadsafe: true);
        ExecutorBinding other = ((Func<decimal, string>)(a => a < 0 ? "not a valid amount" : $"{a} goes to the management")).BindAsExecutor("Other", threadsafe: true);

        Workflow workflow = new WorkflowBuilder(read)
            .AddSwitch(read, s => s
                .AddCase<decimal>(a => a is >= 0 and <= 20, small)
                .AddCase<decimal>(a => a is > 20 and <= 500, medium)
                .WithDefault(other))
            .WithOutputFrom(small, medium, other).Build();

        foreach (string amount in new[] { "7", "20", "21", "900", "a lot" })
        {
            await using Run run = await InProcessExecution.RunAsync(workflow, amount);
            Console.WriteLine($"{amount,-6} -> {run.OutgoingEvents.OfType<WorkflowOutputEvent>().Last().Data}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await ByRule.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
7      -> refund 7 automatically
20     -> refund 20 automatically
21     -> ask the team leader about 21
900    -> 900 goes to the management
a lot  -> not a valid amount
```

Test the **borders** in particular: 20 and 21. Most mistakes in rules happen there.

### Step 3 – A model decides

> **Concept.** For free text, a small agent chooses from a fixed list (`enum`), and C# does the rest. The routing agent does **not** answer the question. It only names the department. Short descriptions and one example for each department help a small model a lot.

**Create:** `ByModel.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

[JsonConverter(typeof(JsonStringEnumConverter<Department>))]
public enum Department { Delivery, Payment, Repair, Other }

public sealed record Route([property: Description("Delivery = parcel, shipping, address. Payment = money, invoice, refund. Repair = something is broken or does not work. Other = everything else")] Department Department);

public static class ByModel
{
    private static readonly AIAgent Router = Ai.Chat.AsAIAgent("""
        You are the reception of a tea shop. Choose the department for the customer message.
        Delivery: parcel, driver, address, arrival. Payment: money, invoice, card, charged, refund.
        Repair: a product is broken, leaks or does not work. Other: everything else, for example questions about the shop.
        Examples:
        "My card was debited two times." -> Payment
        "The handle fell off." -> Repair
        "The parcel is late." -> Delivery
        "Do you have a job for me?" -> Other
        """, name: "Router");

    public static async Task<Department> DecideAsync(string message)
    {
        try { return (await Router.RunAsync<Route>(message)).Result.Department; }
        catch (Exception ex) when (ex is System.Text.Json.JsonException or InvalidOperationException) { return Department.Other; }   // unreadable answer = default way
    }

    public static async Task RunAsync()
    {
        foreach (string m in new[] { "Where is my parcel?", "You charged me twice.", "My kettle does not heat any more.", "Do you also give tea courses?" })
            Console.WriteLine($"{await DecideAsync(m),-9} {m}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ByModel.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Delivery  Where is my parcel?
Payment   You charged me twice.
Repair    My kettle does not heat any more.
Other     Do you also give tea courses?
```

> **Our first version** had only the sentence "Choose the department". The small model then sent "You charged me twice" to *Repair* and the tea courses to *Delivery*. The names of the departments alone were not clear enough.

### Step 4 – Why routing? One prompt or specialists

> **Concept.** Each branch has its own short instructions with its own facts. The specialist does not need to read the rules of the other departments. We compare one agent without department knowledge with the complete workflow.

**Create:** `Specialists.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public sealed record Request(string Text, Department Department);

public static class Specialists
{
    private static ExecutorBinding Branch(string name, string facts)
    {
        AIAgent agent = Ai.Chat.AsAIAgent($"You work in the department {name} of a tea shop. Facts: {facts} Answer in one short sentence and use the facts.", name: name);
        return ((Func<Request, ValueTask<string>>)(async r => $"[{name}] {(await agent.RunAsync(r.Text)).Text.Trim()}")).BindAsExecutor(name, threadsafe: true);
    }

    public static async Task RunAsync()
    {
        ExecutorBinding route = ((Func<string, ValueTask<Request>>)(async text => new Request(text, await ByModel.DecideAsync(text)))).BindAsExecutor("Route", threadsafe: true);
        ExecutorBinding delivery = Branch("Delivery", "Delivery takes 3 working days. Changes of the address are possible until 12:00.");
        ExecutorBinding payment = Branch("Payment", "Refunds take 5 days. We accept cards and bank transfer.");
        ExecutorBinding repair = Branch("Repair", "Kettles have a guarantee of 2 years. The repair is free. Send it to Tea Street 5.");
        ExecutorBinding person = ((Func<Request, string>)(r => "[Person] A colleague will answer you by email.")).BindAsExecutor("Person", threadsafe: true);

        Workflow workflow = new WorkflowBuilder(route)
            .AddSwitch(route, s => s
                .AddCase<Request>(r => r!.Department == Department.Delivery, delivery)
                .AddCase<Request>(r => r!.Department == Department.Payment, payment)
                .AddCase<Request>(r => r!.Department == Department.Repair, repair)
                .WithDefault(person))
            .WithOutputFrom(delivery, payment, repair, person).Build();

        AIAgent single = Ai.Chat.AsAIAgent("You work in a tea shop. Answer in one short sentence.");
        foreach (string m in new[] { "My kettle is 1 year old and does not heat any more. What can I do?", "When do I get my refund?", "Do you also give tea courses?" })
        {
            await using Run run = await InProcessExecution.RunAsync(workflow, m);
            Console.WriteLine($"{m}\n   without: {(await single.RunAsync(m)).Text.ReplaceLineEndings(" ").Trim()}\n   with   : {run.OutgoingEvents.OfType<WorkflowOutputEvent>().Last().Data}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Specialists.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
My kettle is 1 year old and does not heat any more. What can I do?
   without: Consider replacing your kettle as it may be beyond repair.
   with   : [Repair] Send your 1-year-old kettle to Tea Street 5 for free repair as it is under the 2-year guarantee.
When do I get my refund?
   without: Refunds typically arrive within 7-10 business days after receiving the returned item.
   with   : [Payment] Refunds take 5 days, and you can use cards or bank transfer.
Do you also give tea courses?
   without: Yes, we offer tea tasting and brewing courses for our customers.
   with   : [Person] A colleague will answer you by email.
```

Look at the last question. The single agent may promise something that does not exist. The default way leads to a person, and this is the right answer if nobody knows the facts.

### Step 5 – Two topics in one message

> **Concept.** "The kettle is broken, and you also charged me twice" belongs to **two** departments. A switch takes only the first one that fits, and half of the message is lost. So first let a model **split** the message into single concerns, and then route each of them.

**Create:** `TwoTopics.cs`

```csharp
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed record Concerns([property: Description("Each separate problem or question of the customer as one short sentence")] string[] Items);

public static class TwoTopics
{
    public static async Task RunAsync()
    {
        AIAgent splitter = Ai.Chat.AsAIAgent("You read a customer message and list each separate problem or question in it. Do not add anything. If there is only one, the list has one item.");
        foreach (string message in new[] { "My kettle is broken, and you also charged me twice.", "Where is my parcel?" })
        {
            Console.WriteLine($"{message}\n   one route : {await ByModel.DecideAsync(message)}");
            foreach (string item in (await splitter.RunAsync<Concerns>(message)).Result.Items)
                Console.WriteLine($"   split     : {await ByModel.DecideAsync(item),-9} {item}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await TwoTopics.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
My kettle is broken, and you also charged me twice.
   one route : Repair
   split     : Repair    My kettle is broken
   split     : Payment   You also charged me twice
Where is my parcel?
   one route : Delivery
   split     : Delivery  Where is my parcel?
```

### Step 6 – How good is the router?

> **Concept.** All branches depend on the router. So measure it with messages whose department you know. Look not only at the percentage, but at the **kind** of mistake: a wrong "Other" costs a little time, and a wrong department gives a wrong answer.

**Create:** `MeasureRouter.cs`

```csharp
public static class MeasureRouter
{
    public static async Task RunAsync()
    {
        (string Text, Department Expected)[] tests =
        [
            ("The parcel was sent to my old address.", Department.Delivery), ("I need an invoice for my company.", Department.Payment),
            ("The lid of the teapot does not close.", Department.Repair), ("When do I get my money back?", Department.Payment),
            ("How many people work for you?", Department.Other), ("The driver did not ring the bell.", Department.Delivery),
            ("Water runs out of the kettle.", Department.Repair), ("Can I visit your shop with my dog?", Department.Other)
        ];
        int right = 0;
        foreach (var (text, expected) in tests)
        {
            Department d = await ByModel.DecideAsync(text);
            if (d == expected) right++; else Console.WriteLine($"   wrong: '{text}' expected {expected}, got {d}");
        }
        Console.WriteLine($"right: {right} of {tests.Length}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await MeasureRouter.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
right: 8 of 8
```

If a message is wrong, improve the **description of the department** first, for example "Delivery = parcel, driver, address". Then measure again.

## 5. Execution

Run every part in order:

```powershell
dotnet run
```

Or run one part, for example part 2:

```powershell
dotnet run -- 2
```

Your finished `Program.cs`:

```csharp
// dotnet run        -> runs every part
// dotnet run -- 2   -> runs only part 2
Console.OutputEncoding = System.Text.Encoding.UTF8;   // show é, ₹ and emoji correctly
string only = args.FirstOrDefault() ?? "all";

if (only is "all" or "1") await ByRule.RunAsync();
if (only is "all" or "2") await ByModel.RunAsync();
if (only is "all" or "3") await Specialists.RunAsync();
if (only is "all" or "4") await TwoTopics.RunAsync();
if (only is "all" or "5") await MeasureRouter.RunAsync();
```

## 6. Expected Output

Part 1 is exact. The others depend on the model.

**Common mistakes**

| Mistake | Better |
|---|---|
| No default branch | Always `WithDefault` |
| The router also answers | It only decides |
| Departments that overlap | Describe the difference |
| A model for `amount > 500` | A rule in C# |

## 7. Verification

1. Part 1: 20 and 21 take different ways.
2. Part 3: the specialist uses the facts of its department.
3. Part 4: the split finds both concerns.
4. **Try it.** Add the department `Courses` with one fact. Which places do you have to change?
5. **Think.** The router is right in 90 % of the cases. Is this enough for a tea shop? For a hospital? (It depends on the price of a mistake.)

**Key takeaways**

- C# rules for numbers and codes, a model for free text.
- Always have a default way.
- Measure the router, because everything depends on it.

Next: [Lab 10 – Implementing Agent Handoffs](10-Implementing-Agent-Handoffs.md)
