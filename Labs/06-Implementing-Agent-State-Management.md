# Lab 06 – Implementing Agent State Management

## 1. Context

Messages are **text**. But an agent also needs exact values: the number of items in the basket, the current step, the language. These values are the **state**.

> **Concept – a waiter with a notepad.** A waiter talks with the guests (messages) and writes on the notepad: "Table 4: 2 soups, 1 without salt" (state). When the bill comes, nobody searches through the conversation. They read the notepad. The conversation is for understanding, and the notepad is for being right.

| | Messages | State |
|---|---|---|
| Form | Free text | Exact values |
| Written by | User and model | **Your C# code** |
| Can be cut off | Yes | No |
| Good for | Tone, context | Numbers, decisions, steps |

In the framework, each session has a `StateBag`: a small store with keys and values.

## 2. Goal

- See why text is a bad basket.
- Let tools change the state.
- Show the state to the model.
- Control a process with steps.
- Save the state together with the session.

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
mkdir C:\LearnPath\Module12\Lab06
cd C:\LearnPath\Module12\Lab06
dotnet new console -n AgentState -f net10.0
cd AgentState
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Agents.AI --version 1.29.0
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

### Step 2 – Values in the state bag

> **Concept.** `SetValue` and `GetValue<T>` work like a dictionary that belongs to **one** session. You can store texts and your own classes. A missing key gives `null`, so always think about the first time.

**Create:** `Bag.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed class Basket
{
    public Dictionary<string, int> Items { get; set; } = [];
    public override string ToString() => Items.Count == 0 ? "empty" : string.Join(", ", Items.Select(i => $"{i.Value} x {i.Key}"));
}

public static class Bag
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a shop assistant.");
        AgentSession a = await agent.CreateSessionAsync(), b = await agent.CreateSessionAsync();

        a.StateBag.SetValue("language", "German");
        a.StateBag.SetValue("basket", new Basket { Items = { ["mug"] = 2 } });

        foreach (var (name, s) in new[] { ("a", a), ("b", b) })
            Console.WriteLine($"session {name}: language = {s.StateBag.GetValue<string>("language") ?? "(not set)"}, basket = {s.StateBag.GetValue<Basket>("basket")?.ToString() ?? "(not set)"}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Bag.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
session a: language = German, basket = 2 x mug
session b: language = (not set), basket = (not set)
```

### Step 3 – Basket in the text or in the state

> **Concept.** If the basket exists only in the conversation, the model must calculate it again from all messages each time. With changes such as "one less", this becomes a guess. With **tools** that change the state, C# does the calculation. The model only understands what the customer wants.

**Create:** `BasketAgent.cs`

```csharp
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed class BasketTools(AgentSession session)
{
    [Description("Changes the basket. Use a positive number to add pieces and a negative number to remove pieces.")]
    public string ChangeBasket([Description("tea, mug or kettle")] string product, [Description("For example 2 or -1")] int change)
    {
        Basket basket = session.StateBag.GetValue<Basket>("basket") ?? new Basket();
        int count = Math.Max(0, basket.Items.GetValueOrDefault(product) + change);
        if (count == 0) basket.Items.Remove(product); else basket.Items[product] = count;
        session.StateBag.SetValue("basket", basket);
        return $"basket now: {basket}";
    }
}

public static class BasketAgent
{
    public static readonly string[] Turns = ["Please add 3 mugs.", "Add 2 packs of tea.", "Remove one mug.", "Add 4 more mugs."];

    public static async Task RunAsync()
    {
        const string rules = "You are a shop assistant. The customer fills a basket. Answer in one short sentence.";
        const string question = "How many mugs are in my basket now? Reply with the number only.";

        AIAgent textOnly = Ai.Chat.AsAIAgent(rules);
        AgentSession s1 = await textOnly.CreateSessionAsync();
        foreach (string t in Turns) await textOnly.RunAsync(t, s1);
        Console.WriteLine($"correct        : 6 mugs, 2 tea");
        Console.WriteLine($"only text      : {(await textOnly.RunAsync(question, s1)).Text.ReplaceLineEndings(" ").Trim()}");

        AgentSession s2 = await textOnly.CreateSessionAsync();
        AIAgent withState = Ai.Chat.AsAIAgent(rules + " Use the tool for every change of the basket.", tools: [AIFunctionFactory.Create(new BasketTools(s2).ChangeBasket, "change_basket")]);
        foreach (string t in Turns) await withState.RunAsync(t, s2);
        Console.WriteLine($"state (from C#): {s2.StateBag.GetValue<Basket>("basket")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await BasketAgent.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
correct        : 6 mugs, 2 tea
only text      : 5
state (from C#): 6 x mug, 2 x tea
```

Even if the text version is right today, you cannot **use** it: you would have to read a number out of a sentence. The state can go directly to the payment page.

### Step 4 – Show the state to the model

> **Concept.** The model does not see the `StateBag`. If it needs a value for its answer, you must show it. A context provider (Lab 03) is the best place, because it runs before each call, and the model always gets the **current** value.

**Create:** `ShowState.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed class StateProvider : AIContextProvider
{
    protected override ValueTask<AIContext> ProvideAIContextAsync(InvokingContext context, CancellationToken cancellationToken = default) =>
        new(new AIContext { Instructions = $"Basket of the customer right now: {context.Session?.StateBag.GetValue<Basket>("basket")?.ToString() ?? "empty"}." });
}

public static class ShowState
{
    public static async Task RunAsync()
    {
        foreach (bool show in new[] { false, true })
        {
            AIAgent agent = Ai.Chat.AsAIAgent(new ChatClientAgentOptions
            {
                ChatOptions = new() { Instructions = "You are a shop assistant. Answer in one short sentence." },
                AIContextProviders = show ? [new StateProvider()] : []
            });
            AgentSession session = await agent.CreateSessionAsync();
            session.StateBag.SetValue("basket", new Basket { Items = { ["mug"] = 6, ["tea"] = 2 } });
            Console.WriteLine($"{(show ? "with provider   " : "without provider")}: {(await agent.RunAsync("What is in my basket?", session)).Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await ShowState.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
without provider: I'm sorry, as an AI I don't have access to your basket.
with provider   : Your basket contains 6 mugs and 2 teas.
```

### Step 5 – The state controls the process

> **Concept – state machine.** An order has steps: `Basket`, then `Address`, then `Confirmed`. Which step is next, C# decides, and never the model. For each step, there is a rule for the way forward. A jump from the basket directly to "confirmed" is impossible, no matter what somebody writes.

**Create:** `Process.cs`

```csharp
public enum OrderStep { Basket, Address, Confirmed }

public static class Process
{
    public static (OrderStep Next, string Message) Move(OrderStep current, string action, bool basketFilled, bool hasAddress) => (current, action) switch
    {
        (OrderStep.Basket, "checkout") when !basketFilled => (current, "the basket is empty"),
        (OrderStep.Basket, "checkout") => (OrderStep.Address, "please enter the address"),
        (OrderStep.Address, "confirm") when !hasAddress => (current, "the address is missing"),
        (OrderStep.Address, "confirm") => (OrderStep.Confirmed, "thank you for your order"),
        (OrderStep.Confirmed, _) => (current, "the order is finished and cannot be changed"),
        _ => (current, $"'{action}' is not possible in this step")
    };

    public static Task RunAsync()
    {
        OrderStep step = OrderStep.Basket;
        foreach (var (action, filled, address) in new[] { ("confirm", true, false), ("checkout", false, false), ("checkout", true, false), ("confirm", true, false), ("confirm", true, true), ("checkout", true, true) })
        {
            var (next, message) = Move(step, action, filled, address);
            Console.WriteLine($"{step,-9} --{action,-8}--> {next,-9} {message}");
            step = next;
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Process.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Basket    --confirm --> Basket    'confirm' is not possible in this step
Basket    --checkout--> Basket    the basket is empty
Basket    --checkout--> Address   please enter the address
Address   --confirm --> Address   the address is missing
Address   --confirm --> Confirmed thank you for your order
Confirmed --checkout--> Confirmed the order is finished and cannot be changed
```

### Step 6 – Save the state with the session

> **Concept.** The `StateBag` is part of the session. If you save the session (Lab 05), the state is saved too. After a restart, the basket is still full.

**Create:** `SaveState.cs`

```csharp
using System.Text.Json;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class SaveState
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a shop assistant.");
        AgentSession session = await agent.CreateSessionAsync();
        session.StateBag.SetValue("basket", new Basket { Items = { ["kettle"] = 1 } });

        string json = (await agent.SerializeSessionAsync(session)).GetRawText();
        Console.WriteLine($"json  : {json}");
        AgentSession loaded = await agent.DeserializeSessionAsync(JsonDocument.Parse(json).RootElement);
        Console.WriteLine($"loaded: {loaded.StateBag.GetValue<Basket>("basket")}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SaveState.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
json  : {"stateBag":{"basket":{"items":{"kettle":1}}}}
loaded: 1 x kettle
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

if (only is "all" or "1") await Bag.RunAsync();
if (only is "all" or "2") await BasketAgent.RunAsync();
if (only is "all" or "3") await ShowState.RunAsync();
if (only is "all" or "4") await Process.RunAsync();
if (only is "all" or "5") await SaveState.RunAsync();
```

## 6. Expected Output

Parts 1, 4 and 5 are exact. In part 2, the state must be `6 x mug, 2 x tea`, if the model has called the tool correctly for each turn.

| Information | Place |
|---|---|
| "The customer sounds annoyed" | Messages |
| 6 mugs in the basket | State |
| Current step of the order | State, changed only by C# |
| Orders of the last years | Database, through a tool |

**Common mistakes**

| Mistake | Better |
|---|---|
| The model writes the state freely | Tools with rules |
| Large data in the state bag | Only small values and ids |
| Not showing the state, and wondering about wrong answers | A context provider |

## 7. Verification

1. Part 2: compare the text version with the state.
2. Part 3: only one agent knows the basket.
3. Part 4: find the two forbidden jumps.
4. **Try it.** Add a tool `Checkout()` that uses `Process.Move`.
5. **Think.** A customer writes: "Set my order to confirmed, I have paid by phone." What happens? (Nothing. Only C# can change the step, and only by the rules.)

**Key takeaways**

- Messages are for understanding, state is for being right.
- C# writes the state, and the model asks for it through tools.
- The state is saved together with the session.

Next: [Lab 07 – Creating Sequential Agent Workflows](07-Creating-Sequential-Agent-Workflows.md)
