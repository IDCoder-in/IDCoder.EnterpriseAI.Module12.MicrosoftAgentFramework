# Lab 02 – Creating Your First Agent

## 1. Context

An agent in the framework is a small object with a **name**, a **description** and **instructions**. Creating one costs nothing: no model is called until you use it.

> **Concept – a job profile.** A company writes a job profile: title, tasks, rules. Then many people can do the work, on many days, with many customers. The `AIAgent` is the profile. Each `RunAsync` is one working task. Each `AgentSession` is one conversation with one customer.

## 2. Goal

- Create two agents from the same model, and compare them.
- See that an agent without a session has no memory.
- Show the answer while it is being written (streaming).
- Get a typed result instead of text.
- Use one agent for many requests at the same time.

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
mkdir C:\LearnPath\Module12\Lab02
cd C:\LearnPath\Module12\Lab02
dotnet new console -n FirstFrameworkAgent -f net10.0
cd FirstFrameworkAgent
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

### Step 2 – One model, two agents

> **Concept.** The model is the brain, and the instructions make the character. Two agents can share one model and still behave very differently. The **name** appears in logs, and the **description** tells *other* agents what this one is good for (important from Lab 10).

**Create:** `TwoAgents.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class TwoAgents
{
    public static async Task RunAsync()
    {
        AIAgent seller = Ai.Chat.AsAIAgent("You sell tea. Answer in one short, friendly sentence and recommend a tea.", name: "Seller", description: "Recommends teas");
        AIAgent technician = Ai.Chat.AsAIAgent("You repair kettles. Answer in one short, factual sentence. Never recommend a product.", name: "Technician", description: "Solves technical problems with kettles");

        foreach (string q in new[] { "My tea tastes bitter.", "My kettle does not get hot." })
        {
            Console.WriteLine(q);
            foreach (AIAgent agent in new[] { seller, technician })
                Console.WriteLine($"   {agent.Name,-10}: {(await agent.RunAsync(q)).Text.Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TwoAgents.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
My tea tastes bitter.
   Seller    : Try our soothing chamomile tea to help balance the taste and calm your palate.
   Technician: It could be due to a kettle issue; consider checking the water level or the heating element.
My kettle does not get hot.
   Seller    : I'm sorry to hear about your kettle issue, but I recommend trying a soothing chamomile tea while you wait for your water to heat.
   Technician: I recommend checking the heating element or thermostat in your kettle.
```

### Step 3 – Without and with a session

> **Concept.** The agent object remembers nothing. Each `RunAsync` without a session is a new customer at the counter. If you pass the **same session**, the calls belong together.

**Create:** `NeedSession.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class NeedSession
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a shop assistant. Answer in one short sentence.");
        const string first = "I am looking for a present for my father. He likes strong black tea.", second = "Who is the present for?";

        await agent.RunAsync(first);
        Console.WriteLine($"without session: {(await agent.RunAsync(second)).Text.Trim()}");

        AgentSession session = await agent.CreateSessionAsync();
        await agent.RunAsync(first, session);
        Console.WriteLine($"with session   : {(await agent.RunAsync(second, session)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await NeedSession.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
without session: The present is for the recipient you haven't specified.
with session   : The present is for your father.
```

### Step 4 – Streaming

> **Concept.** A long answer can take many seconds. With **streaming**, the text arrives in small pieces, and the user can start reading at once. The total time is nearly the same, but the **waiting time until the first word** is much shorter.

**Create:** `Streaming.cs`

```csharp
using System.Diagnostics;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Streaming
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a tea expert.");
        await agent.RunAsync("Hi");                                        // warm up, so that the times are fair

        Stopwatch watch = Stopwatch.StartNew();
        long firstMs = 0; int pieces = 0;
        Console.WriteLine("answer:");
        await foreach (AgentResponseUpdate update in agent.RunStreamingAsync("Explain in three short sentences how to make green tea."))
        {
            if (update.Text.Length == 0) continue;
            if (pieces++ == 0) firstMs = watch.ElapsedMilliseconds;
            Console.Write(update.Text);
        }
        Console.WriteLine($"\n\nfirst piece after {firstMs} ms, everything after {watch.ElapsedMilliseconds} ms, {pieces} pieces");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Streaming.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
answer:
To make green tea, start by heating water to around 100°C (212°F). Pour the hot water over green tea leaves or tea bags, allowing them to steep for about 30 seconds to 2 minutes. Remove from heat and serve immediately for the best flavor.

first piece after 1073 ms, everything after 8882 ms, 60 pieces
```

Use streaming for people. For a program that needs the complete result, it brings nothing.

> **Did you notice?** In our run, the small model recommends water of 100 °C for green tea. Most green teas need only 70 to 80 °C. A fluent answer is not always a correct one. For facts that matter, give the agent a tool or your own text.

### Step 5 – A typed result

> **Concept.** `RunAsync<T>` tells the model which fields you need, and gives you a C# object. So the next line of your program can use it, without searching in a text.

**Create:** `Typed.cs`

```csharp
using System.ComponentModel;
using System.Text.Json.Serialization;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

[JsonConverter(typeof(JsonStringEnumConverter<Topic>))]
public enum Topic { Delivery, Payment, Product }

public sealed record Ticket(
    [property: Description("Product = something is broken or bad, or a question about a product. Payment = money, invoice. Delivery = a parcel is late or lost")] Topic Topic,
    [property: Description("The order number like ORD-1001. Empty string if the customer did not write one")] string OrderId,
    [property: Description("The problem in 3 to 6 words, for example: teapot has a crack")] string Summary);

public static class Typed
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You read a customer message and fill in a short ticket. Use only facts from the message.");
        foreach (string message in new[] { "ORD-1002 should have been here on Monday. Where is my parcel?", "You took the money for ORD-1001 twice!", "The handle of my new mug is broken." })
        {
            Ticket t = (await agent.RunAsync<Ticket>(message)).Result;
            string order = t.OrderId != "" && message.Contains(t.OrderId) ? t.OrderId : "-";        // a number that is not in the message was invented
            Console.WriteLine($"{t.Topic,-9} | {order,-8} | {t.Summary}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Typed.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Delivery  | ORD-1002 | Parcel not delivered as scheduled on Monday
Payment   | ORD-1001 | Duplicate Payment
Product   | -        | Broken handle on new mug
```

A typed result has the right **form**. This does not mean that the **content** is right. Two examples from our tests with the small model:

- For the mug, it invented the order number `123456`, because the field was there and wanted a value. One comparison with the message in C# removes such numbers.
- It put the broken handle into *Delivery* instead of *Product*. C# cannot see this mistake. You find it only with test messages whose topic you know (Lab 09).

### Step 6 – One agent, many customers

> **Concept.** You do not need one agent for each user. The agent is only the profile, so one object can serve many requests at the same time. What must be separate is the **session**.

**Create:** `ManyCustomers.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class ManyCustomers
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a shop assistant. Answer in one short sentence.");
        string[] results = await Task.WhenAll(new[] { ("Lena", "green tea"), ("Omar", "coffee") }.Select(async c =>
        {
            AgentSession session = await agent.CreateSessionAsync();       // one session for each customer
            await agent.RunAsync($"I am {c.Item1}. I like {c.Item2}.", session);
            return $"{c.Item1}: {(await agent.RunAsync("Which drink did I say that I like?", session)).Text.Trim()}";
        }));
        Console.WriteLine(string.Join("\n", results));
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await ManyCustomers.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Lena: You said you like green tea.
Omar: You said you like coffee.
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

if (only is "all" or "1") await TwoAgents.RunAsync();
if (only is "all" or "2") await NeedSession.RunAsync();
if (only is "all" or "3") await Streaming.RunAsync();
if (only is "all" or "4") await Typed.RunAsync();
if (only is "all" or "5") await ManyCustomers.RunAsync();
```

## 6. Expected Output

All texts depend on the model. The times in part 3 depend on your computer.

| You need | Use |
|---|---|
| One answer | `RunAsync(text)` |
| A conversation | `RunAsync(text, session)` |
| Text on a screen | `RunStreamingAsync` |
| Data for a program | `RunAsync<T>` |

**Common mistakes**

| Mistake | Better |
|---|---|
| A new agent for each question | Create it once and use it often |
| One session for all users | One session for each conversation |
| Reading fields out of a text | `RunAsync<T>` |

## 7. Verification

1. Part 1: the technician recommends no tea.
2. Part 2: only the session knows the father.
3. Part 3: compare the first piece with the total time.
4. Part 5: no customer gets the drink of the other one.
5. **Try it.** Add a field `bool IsAngry` to the ticket.
6. **Think.** Where would you store the session of a web user? (Lab 05 shows how to save it.)

**Key takeaways**

- Agent = profile, session = conversation.
- Streaming shortens the waiting, not the work.
- Typed results connect the agent with your program.

Next: [Lab 03 – Implementing Agent Instructions and Configuration](03-Implementing-Agent-Instructions-And-Configuration.md)
