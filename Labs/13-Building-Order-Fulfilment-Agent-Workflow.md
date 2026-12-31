# Lab 13 – Building an Order Fulfilment Agent Workflow

## 1. Context

In this last lab, you put the building blocks together: understanding (agent), rules (C#), parallel checks, a person, and error handling. It stays small on purpose. The topic is **how to combine**, and which part does which job.

> **Concept – an orchestra.** Each musician can play. The difficult thing is the score: who starts, who waits, who plays together? This lab is about the score.

```text
email ─▶ Understand ─▶ Check (stock + price) ─▶ total ≤ 100 ──────▶ Fulfil ─▶ Message
          (agent)          (C#)               ├▶ total > 100 ─▶ person ─▶ Fulfil or stop
                                              └▶ problem ──────────────▶ Message
```

| Step | Agent or C#? | Why |
|---|---|---|
| Understand | Agent | Free text |
| Check | C# | Numbers must be exact |
| Approve | Person | Money |
| Fulfil | C# | An action with a rule |
| Message | Agent | Friendly language, but only from facts |

## 2. Goal

- Test each step alone before you combine them.
- Connect the steps to one workflow.
- Run four different orders through four different ways.
- Compare with one single agent.
- Check the result with a small test.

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
mkdir C:\LearnPath\Module12\Lab13
cd C:\LearnPath\Module12\Lab13
dotnet new console -n OrderWorkflow -f net10.0
cd OrderWorkflow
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

**Create:** `Order.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;

[JsonConverter(typeof(JsonStringEnumConverter<Product>))]
public enum Product { Tea, Mug, Kettle, Unknown }

// What the agent reads out of the email.
public sealed record Wish([property: Description("Tea, Mug or Kettle. Unknown = a different product")] Product Product, [property: Description("Number of pieces. A dozen is 12")] int Quantity);

// Travels through the workflow. Only C# writes these values.
public sealed record Order(string Email, Product Product, int Quantity, decimal Total = 0, string Problem = "", string Status = "new");

public static class Warehouse
{
    public static readonly Dictionary<Product, (int Stock, decimal Price)> Items = new() { [Product.Tea] = (40, 12.50m), [Product.Mug] = (25, 7.08m), [Product.Kettle] = (4, 49.90m) };
}
```

### Step 2 – Step one alone: understand

> **Concept.** Test the agent step **alone** first. If it misunderstands "a dozen", the rest of the workflow works perfectly with a wrong number.

**Create:** `Understand.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Understand
{
    private static readonly AIAgent Reader = Ai.Chat.AsAIAgent("You read an email to a tea shop and fill in the product and the number of pieces. Examples: 'a box of tea' = Tea, 1. 'Two mugs' = Mug, 2. 'A dozen kettles' = Kettle, 12. 'A lamp' = Unknown, 1, because the shop does not sell it.", name: "Reader");

    public static async Task<Order> ReadAsync(string email)
    {
        Wish w = (await Reader.RunAsync<Wish>(email)).Result;
        return new Order(email, w.Product, w.Quantity);
    }

    public static async Task RunAsync()
    {
        Console.WriteLine("what the agent has understood:");
        foreach (string email in new[] { "Hi, I need 3 mugs please.", "Please send us a dozen packs of tea.", "One kettle for my grandmother!", "Do you sell 2 bicycles?" })
        {
            Order o = await ReadAsync(email);
            Console.WriteLine($"{o.Quantity,3} x {o.Product,-8} <- {email}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Understand.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
what the agent has understood:
  3 x Mug      <- Hi, I need 3 mugs please.
 12 x Tea      <- Please send us a dozen packs of tea.
  1 x Kettle   <- One kettle for my grandmother!
  2 x Unknown  <- Do you sell 2 bicycles?
```

### Step 3 – The rules alone

> **Concept.** All rules are in one C# method. So you can test them without a model, in milliseconds. Notice the check for `Quantity`: the number comes from a model, so C# does not trust it.

**Create:** `Rules.cs`

```csharp
using System.Globalization;

public static class Rules
{
    public static Order Check(Order o)
    {
        if (o.Product == Product.Unknown) return o with { Problem = "we do not sell this product" };
        if (o.Quantity is < 1 or > 1000) return o with { Problem = "the number of pieces is not clear" };
        var (stock, price) = Warehouse.Items[o.Product];
        return o.Quantity > stock ? o with { Problem = $"only {stock} pieces are in stock" } : o with { Total = o.Quantity * price };
    }

    public static Task RunAsync()
    {
        foreach (var (product, quantity) in new[] { (Product.Mug, 3), (Product.Mug, 26), (Product.Kettle, 4), (Product.Tea, 0), (Product.Unknown, 2) })
        {
            Order o = Check(new Order("", product, quantity));
            Console.WriteLine($"{quantity,3} x {product,-8} -> {(o.Problem == "" ? "total " + o.Total.ToString("0.00", CultureInfo.InvariantCulture) : "PROBLEM: " + o.Problem)}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Rules.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
  3 x Mug      -> total 21.24
 26 x Mug      -> PROBLEM: only 25 pieces are in stock
  4 x Kettle   -> total 199.60
  0 x Tea      -> PROBLEM: the number of pieces is not clear
  2 x Unknown  -> PROBLEM: we do not sell this product
```

### Step 4 – Everything together

> **Concept.** Now connect the tested steps. The object `Order` travels along the edges, and each step returns a **new version** of it (`with`). The switch knows three ways: problem, small order, large order. The person is a `RequestPort` (Lab 11).

**Create:** `Fulfilment.cs`

```csharp
using System.Globalization;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class Fulfilment
{
    private static readonly AIAgent Writer = Ai.Chat.AsAIAgent("You write to a customer of a tea shop in one or two short sentences. Use only the given facts. No greeting and no signature.", name: "Writer");

    public static string Facts(Order o) => o.Status switch
    {
        "fulfilled" => $"Order: {o.Quantity} x {o.Product}. Total price: {o.Total.ToString("0.00", CultureInfo.InvariantCulture)} euros. It is packed and will be sent today.",
        "refused" => $"Order: {o.Quantity} x {o.Product}. The order was not accepted. A colleague will call the customer.",
        _ => $"The order is not possible. Reason: {o.Problem}. Nothing was charged."
    };

    public static async Task<(Order Order, string Message, string Way)> RunAsync(string email, Func<Order, bool> person)
    {
        ExecutorBinding understand = ((Func<string, ValueTask<Order>>)(async e => await Understand.ReadAsync(e))).BindAsExecutor("Understand");
        ExecutorBinding check = ((Func<Order, Order>)Rules.Check).BindAsExecutor("Check");
        RequestPort<Order, Order> door = RequestPort.Create<Order, Order>("Person");
        ExecutorBinding decision = ((Func<Order, Order>)(o => o)).BindAsExecutor("Decision");                        // takes the answer of the person
        ExecutorBinding fulfil = ((Func<Order, Order>)(o => o with { Status = "fulfilled" })).BindAsExecutor("Fulfil");
        Order? final = null;
        ExecutorBinding message = ((Func<Order, ValueTask<string>>)(async o => { final = o; return (await Writer.RunAsync($"Facts: {Facts(o)}")).Text.ReplaceLineEndings(" ").Trim(); })).BindAsExecutor("Message");

        Workflow workflow = new WorkflowBuilder(understand)
            .AddEdge(understand, check)
            .AddSwitch(check, s => s
                .AddCase<Order>(o => o!.Problem != "", message)
                .AddCase<Order>(o => o!.Total <= 100, fulfil)
                .WithDefault(door))
            .AddEdge(door, decision)
            .AddSwitch(decision, s => s
                .AddCase<Order>(o => o!.Status == "refused", message)       // no: nothing is packed
                .WithDefault(fulfil))                                        // yes
            .AddEdge(fulfil, message)
            .WithOutputFrom(message).Build();

        List<string> way = [];
        string text = "";
        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, email);
        await foreach (WorkflowEvent e in run.WatchStreamAsync())
        {
            if (e is WorkflowErrorEvent error) throw error.Exception!.GetBaseException();
            if (e is ExecutorCompletedEvent done && done.ExecutorId is not ("Person" or "Decision")) way.Add(done.ExecutorId);
            if (e is RequestInfoEvent q)
            {
                Order o = q.Request.Data.As<Order>()!;
                bool yes = person(o);
                way.Add(yes ? "Person(yes)" : "Person(no)");
                await run.SendResponseAsync(q.Request.CreateResponse(yes ? o : o with { Status = "refused" }));
            }
            if (e is WorkflowOutputEvent output) text = output.Data!.ToString()!;
        }
        return (final!, text, string.Join(" -> ", way));
    }

    public static async Task RunAsync()
    {
        foreach (var (email, yes) in new[] { ("Hi, I need 3 mugs please.", true), ("Please send us a dozen packs of tea.", true), ("I would like 20 mugs.", false), ("10 kettles for our office, please.", true) })
        {
            var (_, message, way) = await RunAsync(email, _ => yes);
            Console.WriteLine($"{email}\n   way    : {way}\n   message: {message}\n");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Fulfilment.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
Hi, I need 3 mugs please.
   way    : Understand -> Check -> Fulfil -> Message
   message: Each mug costs 7.08 euros, and your order of 3 mugs totals 21.24 euros, which will be dispatched today.

Please send us a dozen packs of tea.
   way    : Understand -> Check -> Person(yes) -> Fulfil -> Message
   message: Your order of 12 teas has been packed and will be sent today for a total of 150.00 euros.

I would like 20 mugs.
   way    : Understand -> Check -> Person(no) -> Message
   message: Your order for 20 mugs has not been accepted. A colleague will contact you to discuss further.

10 kettles for our office, please.
   way    : Understand -> Check -> Message
   message: Your order cannot be processed as only 4 pieces are in stock. No charges have been applied.
```

Four emails, four ways. You can read in the way **why** a customer got a certain answer. This is a great advantage when somebody complains.

### Step 5 – The same task with one agent

> **Concept.** Could one agent with one long instruction do this? We try it. Compare the numbers and the rules. This is not a trick question. For some emails, the agent will be right too.

**Create:** `OneAgent.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class OneAgent
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("""
            You handle orders of a tea shop.
            Stock and prices in euros: tea 40 pieces, 12.50 each. Mug 25 pieces, 7.08 each. Kettle 4 pieces, 49.90 each.
            If there is not enough stock, refuse. If the total is more than 100, say that a colleague must approve the order first.
            Write to the customer in one or two short sentences with the total price.
            """);
        foreach (var (email, correct) in new[]
        {
            ("Hi, I need 3 mugs please.", "21.24, sent"), ("Please send us a dozen packs of tea.", "150.00, needs approval"),
            ("I would like 20 mugs.", "141.60, needs approval"), ("10 kettles for our office, please.", "refuse, only 4")
        })
            Console.WriteLine($"{email}\n   correct: {correct}\n   agent  : {(await agent.RunAsync(email)).Text.ReplaceLineEndings(" ").Trim()}\n");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await OneAgent.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Hi, I need 3 mugs please.
   correct: 21.24, sent
   agent  : The total price for 3 mugs is 21.24 euros. Please note that a colleague must approve the order first as the total is more than 100 euros.

Please send us a dozen packs of tea.
   correct: 150.00, needs approval
   agent  : You have ordered 12 packs of tea, which would cost 150 euros. However, we currently do not have enough stock to fulfill this order. Please place the order with a colleague for approval.

I would like 20 mugs.
   correct: 141.60, needs approval
   agent  : The total price for 20 mugs is 141.60 euros.

10 kettles for our office, please.
   correct: refuse, only 4
   agent  : We are sorry, but we currently do not have enough stock for 10 kettles. Please check back later or contact us for an update.
```

Compare each answer with the line `correct`. In our run, all three totals were right, but the **rules** were not. For the 3 mugs (21.24), the agent asked for an approval that nobody needs. For the tea, it said that the stock is too small, although there are 40 pieces. And for the 20 mugs, it forgot the approval. Only the kettles were handled correctly.

A larger model makes fewer such mistakes, but nobody **guarantees** the next answer. In the workflow, C# does.

### Step 6 – A small test for the whole workflow

> **Concept.** We test the **decision** and not the wording: status, total and way. These values come from C#, so a test can compare them exactly. For the message, we check only that the price in it is the right one.

**Create:** `SmallTest.cs`

```csharp
using System.Globalization;

public static class SmallTest
{
    public static async Task RunAsync()
    {
        (string Email, bool Yes, string Status, decimal Total)[] tests =
        [
            ("2 mugs please", true, "fulfilled", 14.16m), ("I want to buy 30 mugs", true, "new", 0m),
            ("3 kettles, please", true, "fulfilled", 149.70m), ("3 kettles, please", false, "refused", 149.70m)
        ];
        int passed = 0;
        foreach (var t in tests)
        {
            var (order, message, _) = await Fulfilment.RunAsync(t.Email, _ => t.Yes);
            bool price = order.Status != "fulfilled" || message.Contains(t.Total.ToString("0.00", CultureInfo.InvariantCulture));
            bool ok = order.Status == t.Status && order.Total == t.Total && price;
            if (ok) passed++;
            Console.WriteLine($"{(ok ? "ok  " : "FAIL")} {t.Email,-24} status {order.Status,-9} total {order.Total.ToString("0.00", CultureInfo.InvariantCulture),6}, price in the message {(price ? "ok" : "WRONG")}");
        }
        Console.WriteLine($"{passed} of {tests.Length}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SmallTest.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
ok   2 mugs please            status fulfilled total  14.16, price in the message ok
ok   I want to buy 30 mugs    status new       total   0.00, price in the message ok
ok   3 kettles, please        status fulfilled total 149.70, price in the message ok
ok   3 kettles, please        status refused   total 149.70, price in the message ok
4 of 4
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

if (only is "all" or "1") await Understand.RunAsync();
if (only is "all" or "2") await Rules.RunAsync();
if (only is "all" or "3") await Fulfilment.RunAsync();
if (only is "all" or "4") await OneAgent.RunAsync();
if (only is "all" or "5") await SmallTest.RunAsync();
```

## 6. Expected Output

Part 2 is exact. In parts 3 and 5, the ways, the status and the totals are the same, if the model understands the email correctly.

**How to build a workflow**

1. Draw it on paper.
2. Decide for each step: agent, C# or person?
3. Test each step alone.
4. Connect them.
5. Test the decisions of the whole.

## 7. Verification

1. Part 3: find the way for each email in the drawing above.
2. Part 3: the ten kettles never reach a person. Why? (The stock is checked first.)
3. Part 4: compare the totals with the correct values.
4. **Try it.** Reduce the stock in `Fulfil`. What happens if two orders come at the same time?
5. **Think.** Which step would you improve first in a real shop? (Understand, because all others depend on it.)

**Key takeaways**

- Agents for language, C# for rules, people for responsibility.
- One data object travels through the workflow.
- Test the decisions, not the sentences.

You have finished Module 12. In Module 13, you give agents access to tools of other systems with a common standard: MCP.
