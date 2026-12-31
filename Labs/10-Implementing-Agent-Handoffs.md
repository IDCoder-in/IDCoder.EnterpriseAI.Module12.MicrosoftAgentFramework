# Lab 10 – Implementing Agent Handoffs

## 1. Context

With routing (Lab 09), your **program** decides before the conversation. With a **handoff**, an **agent** decides during the conversation: "This is not my topic. I am connecting you with a colleague." Then the colleague takes over and talks to the customer directly.

> **Concept – a relay race.** The first runner passes the baton to the second one. From now on, the second one runs, and the first one rests. Two things are important: the baton must not fall (the **context** is passed on), and there must be no running in circles (**rules** about who may pass to whom).

| | Agent as a tool (Lab 04) | Handoff |
|---|---|---|
| Who talks to the customer? | Always the main agent | The new agent |
| Like | Calling a colleague and passing on the answer | Connecting the call |

## 2. Goal

- See the handoff principle in simple C#.
- Build a handoff with the framework.
- Compare one agent with specialists.
- Pass on a short summary.
- Prevent endless circles.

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
mkdir C:\LearnPath\Module12\Lab10
cd C:\LearnPath\Module12\Lab10
dotnet new console -n AgentHandoffs -f net10.0
cd AgentHandoffs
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

### Step 2 – The principle without AI

> **Concept.** A handoff is only a change of one variable: **who is in charge now?** Each agent either answers or names a successor. The history stays the same for all.

**Create:** `Principle.cs`

```csharp
public static class Principle
{
    // Each "agent" returns (answer, successor). Exactly one of them is set.
    private static (string? Answer, string? Next) Turn(string agent, string message) => agent switch
    {
        "Reception" when message.Contains("invoice") => (null, "Accounting"),
        "Reception" when message.Contains("broken") => (null, "Repair"),
        "Reception" => ("Hello! How can I help you?", null),
        "Accounting" when message.Contains("broken") => (null, "Reception"),
        "Accounting" => ("I am sending the invoice again.", null),
        _ => ("Please send it to us. The repair is free.", null)
    };

    public static Task RunAsync()
    {
        string current = "Reception";
        foreach (string message in new[] { "Good morning", "I need an invoice", "Send it to my new address", "And my kettle is broken" })
        {
            Console.WriteLine($"customer: {message}");
            for (int i = 0; i < 3; i++)
            {
                var (answer, next) = Turn(current, message);
                if (answer is not null) { Console.WriteLine($"   {current}: {answer}"); break; }
                Console.WriteLine($"   {current} hands over to {next}");
                current = next!;
            }
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Principle.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
customer: Good morning
   Reception: Hello! How can I help you?
customer: I need an invoice
   Reception hands over to Accounting
   Accounting: I am sending the invoice again.
customer: Send it to my new address
   Accounting: I am sending the invoice again.
customer: And my kettle is broken
   Accounting hands over to Reception
   Reception hands over to Repair
   Repair: Please send it to us. The repair is free.
```

Look at the third message. Nobody says "invoice", but Accounting is still in charge. With simple routing for each message, the customer would land at the reception again.

### Step 3 – Handoff with the framework

> **Concept.** `CreateHandoffBuilderWith(first)` names the agent that starts. `WithHandoff(a, b)` allows the way from a to b. The framework gives agent a a hidden **tool** for each allowed way. The model hands over by calling this tool, and the **description** of the target helps it to choose.

**Create:** `Office.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class Office
{
    private static readonly AIAgent Reception = Ai.Chat.AsAIAgent(
        "You are the reception of a tea shop. You connect customers with colleagues. Refund, invoice or money: hand over to accounting. Broken product: hand over to repair. Greeting: answer in one short sentence. Never send a customer away.",
        name: "reception", description: "First contact");
    private static readonly AIAgent Accounting = Ai.Chat.AsAIAgent("You are the accounting of a tea shop. Fact: refunds take 5 days. Answer in one short sentence and use the fact.", name: "accounting", description: "Accounting. Answers all questions about refunds, invoices and money");
    private static readonly AIAgent Repair = Ai.Chat.AsAIAgent("You are the repair service of a tea shop. Fact: the repair is free within 2 years. Answer in one short sentence and use the fact.", name: "repair", description: "Repair service. Answers all questions about broken products");

    public static async Task<string> AskAsync(string message)
    {
        Workflow workflow = AgentWorkflowBuilder.CreateHandoffBuilderWith(Reception).WithHandoff(Reception, Accounting).WithHandoff(Reception, Repair).Build();
        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, new List<ChatMessage> { new(ChatRole.User, message) });
        await run.TrySendMessageAsync(new TurnToken(emitEvents: true));

        List<string> way = [];
        string answer = "";
        await foreach (WorkflowEvent e in run.WatchStreamAsync())
        {
            if (e is WorkflowErrorEvent error) return $"ERROR {error.Exception?.GetBaseException().Message}";
            if (e is AgentResponseUpdateEvent u)
            {
                string who = u.Update.AuthorName ?? "?";
                if (way.LastOrDefault() != who) { way.Add(who); answer = ""; }
                answer += u.Update.Text;
            }
        }
        return $"{string.Join(" -> ", way)}: {answer.ReplaceLineEndings(" ").Trim()}";
    }

    public static async Task RunAsync()
    {
        foreach (string m in new[] { "Good morning!", "When do I get my refund?", "My kettle is broken after one year." })
            Console.WriteLine($"{m}\n   {await AskAsync(m)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Office.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Good morning!
   reception: Good morning! How can I assist you today?
When do I get my refund?
   reception: I am not able to directly answer that question as I don't have information about your specific refund. Could you please provide your order number or any other relevant details?
My kettle is broken after one year.
   reception -> repair: Since the repair is free within 2 years, your kettle can be repaired under the guarantee.
```

A handoff is a **tool call** by the reception. So the same problems can happen as with every tool. In our run, the small model handed over the broken kettle correctly. But it did **not** hand over the refund question, although the instructions say so clearly. It asked for more details instead.

A larger model is much more reliable here. If the right department is important, let the model only **name** the department, and let C# do the handoff, as in Lab 09. With the same small model, this was right in 8 of 8 messages.

### Step 4 – One agent for everything?

> **Concept.** Why not one agent with all facts? With three facts, this works well, and it is simpler. Specialists become useful when each area has many rules and **its own tools**. The most important reason is often **security**: only accounting has the tool for refunds.

**Create:** `WhoMayDoWhat.cs`

```csharp
public static class WhoMayDoWhat
{
    public static Task RunAsync()
    {
        Dictionary<string, string[]> one = new() { ["everything"] = ["get_order", "send_invoice", "refund", "delete_customer", "book_repair", "order_parts"] };
        Dictionary<string, string[]> split = new() { ["reception"] = ["get_order"], ["accounting"] = ["send_invoice", "refund"], ["repair"] = ["book_repair", "order_parts"] };
        foreach (var (label, agents) in new[] { ("one agent", one), ("specialists", split) })
        {
            Console.WriteLine(label);
            foreach (var (name, tools) in agents)
                Console.WriteLine($"   {name,-10} chooses from {tools.Length} tools, can move money: {(tools.Contains("refund") ? "YES" : "no")}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await WhoMayDoWhat.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
one agent
   everything chooses from 6 tools, can move money: YES
specialists
   reception  chooses from 1 tools, can move money: no
   accounting chooses from 2 tools, can move money: YES
   repair     chooses from 2 tools, can move money: no
```

If somebody tricks the reception, they reach only `get_order`.

### Step 5 – Do not drop the baton

> **Concept.** "I have already told this to your colleague!" Everybody hates this. At a handoff, the next agent needs the **important facts**. The whole history is safe but long. A short **handover note** is cheaper, and it can be checked. We compare no note with a note.

**Create:** `HandoverNote.cs`

```csharp
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed record Note([property: Description("Order number, or 'unknown'")] string OrderId, [property: Description("The product")] string Product, [property: Description("The problem in a few words")] string Problem);

public static class HandoverNote
{
    public static async Task RunAsync()
    {
        const string talk = "Customer: Hello, I bought a kettle, order ORD-1002.\nReception: Thank you. What is the problem?\nCustomer: It does not switch off any more.";
        AIAgent writer = Ai.Chat.AsAIAgent("You write a handover note about a conversation.");
        AIAgent repair = Ai.Chat.AsAIAgent("You are the repair service of a tea shop. First check: do you know the product and the problem? If you know both, do not ask anything. Repeat the problem and tell the customer to send the product to Tea Street 5. If you do not know them, ask for them. Two short sentences.");

        Note note = (await writer.RunAsync<Note>(talk)).Result;
        Console.WriteLine($"note        : {note.OrderId}, {note.Product}, {note.Problem}");
        Console.WriteLine($"without note: {(await repair.RunAsync("The customer is now connected with you. Greet the customer and continue.")).Text.ReplaceLineEndings(" ").Trim()}");
        Console.WriteLine($"with note   : {(await repair.RunAsync($"Handover note: order {note.OrderId}, product {note.Product}, problem: {note.Problem}. The customer is now connected with you. Greet the customer and continue.")).Text.ReplaceLineEndings(" ").Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await HandoverNote.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
note        : ORD-1002, kettle, It does not switch off any more
without note: Hello, thank you for reaching out to Tea Street. Can you please tell me the product you are referring to and the specific problem you are experiencing?
with note   : Hello, it seems your kettle is not turning off anymore. Please send it to Tea Street 5 for repair.
```

### Step 6 – No running in circles

> **Concept – ping-pong.** Accounting says: "This is a case for repair." Repair says: "No, for accounting." The customer waits forever. Two protections: allow only the necessary ways, and count the handoffs. After the maximum, a person takes over.

**Create:** `PingPong.cs`

```csharp
public static class PingPong
{
    public static Task RunAsync()
    {
        // Both departments think that the other one is responsible.
        string Next(string agent) => agent == "accounting" ? "repair" : "accounting";
        const int maxHandoffs = 3;
        List<string> way = ["accounting"];
        while (way.Count <= maxHandoffs) way.Add(Next(way[^1]));
        Console.WriteLine($"{string.Join(" -> ", way)} -> PERSON (after {maxHandoffs} handoffs)");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await PingPong.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
accounting -> repair -> accounting -> repair -> PERSON (after 3 handoffs)
```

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

if (only is "all" or "1") await Principle.RunAsync();
if (only is "all" or "2") await Office.RunAsync();
if (only is "all" or "3") await WhoMayDoWhat.RunAsync();
if (only is "all" or "4") await HandoverNote.RunAsync();
if (only is "all" or "5") await PingPong.RunAsync();
```

## 6. Expected Output

Parts 1, 3 and 5 are exact. In part 2, check the way: the greeting stays at the reception.

> Small local models sometimes answer themselves instead of handing over. If this happens in your run, make the instruction of the reception clearer, or decide with a router (Lab 09).

**Common mistakes**

| Mistake | Better |
|---|---|
| Everybody may hand over to everybody | Only the necessary ways |
| No description for the target agent | One clear sentence |
| The new agent asks everything again | History or a note |

## 7. Verification

1. Part 1: who answers the third message, and why?
2. Part 2: compare the way with the message.
3. Part 4: what does the agent ask without the note?
4. **Try it.** Allow a way back from accounting to the reception.
5. **Think.** When do you choose a router, and when a handoff? (A router for one single request. A handoff if the topic changes during a conversation.)

**Key takeaways**

- Handoff = another agent is now in charge.
- Pass on the facts.
- Few allowed ways, and a maximum.

Next: [Lab 11 – Implementing Human-in-the-Loop Workflows](11-Implementing-Human-In-The-Loop-Workflows.md)
