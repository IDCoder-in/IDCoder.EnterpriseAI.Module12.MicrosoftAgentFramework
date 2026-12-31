# Lab 01 – Setting Up Microsoft Agent Framework

## 1. Context

In Module 11, you built the agent loop by hand. **Microsoft Agent Framework** is a .NET library that gives you these parts ready-made: agents, sessions, tools, approvals and workflows.

> **Concept – kitchen and fitted kitchen.** In Module 11 you built a table, a shelf and a sink yourself. Now you order a fitted kitchen. You cook the same food, but the drawers close properly, and the parts fit together. It is still useful that you know how a shelf works, because one day a screw will be loose.

| Package | Gives you |
|---|---|
| `Microsoft.Extensions.AI` | A common interface for all models (`IChatClient`) |
| `Microsoft.Agents.AI` | Agents, sessions, tools |
| `Microsoft.Agents.AI.Workflows` | Workflows with several steps or agents (from Lab 07) |

## 2. Goal

- Install the packages, and check each layer alone.
- Turn a chat client into an agent.
- Compare a chat client and an agent.
- See what is inside a response.
- Find typical setup problems quickly.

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
mkdir C:\LearnPath\Module12\Lab01
cd C:\LearnPath\Module12\Lab01
dotnet new console -n AgentSetup -f net10.0
cd AgentSetup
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

### Step 2 – Check the layers from bottom to top

> **Concept.** If something does not work, you want to know **which layer** is broken. So test them one by one: first the chat client (network, key, model), and then the agent on top of it. If the first line fails, the framework is not the problem.

**Create:** `Layers.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Layers
{
    public static async Task RunAsync()
    {
        Console.WriteLine($"provider     : {Ai.Provider}");

        ChatResponse direct = await Ai.Chat.GetResponseAsync("Reply with the word: ready");
        Console.WriteLine($"1 chat client: {direct.Text.Trim()}  (model {direct.ModelId})");

        AIAgent agent = Ai.Chat.AsAIAgent(instructions: "You reply with one word.", name: "Tester");
        AgentResponse viaAgent = await agent.RunAsync("Reply with the word: ready");
        Console.WriteLine($"2 agent      : {viaAgent.Text.Trim()}  (agent {agent.Name})");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Layers.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
provider     : Ollama
1 chat client: ready  (model qwen2.5:3b)
2 agent      : Ready  (agent Tester)
```

One line makes an agent out of a chat client: `AsAIAgent(...)`. The model is the same.

### Step 3 – Chat client or agent?

> **Concept.** With a chat client, **you** carry everything in each call: instructions, history, tools. An agent keeps its instructions and tools, and a **session** keeps the history. You only say the new sentence.

**Create:** `Compare.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Compare
{
    public static async Task RunAsync()
    {
        const string rules = "You are a shop assistant. Answer in one short sentence.";

        List<ChatMessage> history = [new(ChatRole.System, rules)];
        history.Add(new(ChatRole.User, "My name is Lena."));
        history.AddMessages(await Ai.Chat.GetResponseAsync(history));
        history.Add(new(ChatRole.User, "What is my name?"));
        Console.WriteLine($"chat client: {(await Ai.Chat.GetResponseAsync(history)).Text.Trim()}   (you manage {history.Count} messages)");

        AIAgent agent = Ai.Chat.AsAIAgent(rules);
        AgentSession session = await agent.CreateSessionAsync();
        await agent.RunAsync("My name is Lena.", session);
        Console.WriteLine($"agent      : {(await agent.RunAsync("What is my name?", session)).Text.Trim()}   (the session manages them)");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await Compare.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
chat client: Your name is Lena.   (you manage 4 messages)
agent      : Your name is Lena.   (the session manages them)
```

The result is the same. The difference is who does the bookkeeping. With ten tools and long conversations, this becomes important.

### Step 4 – Look into the response

> **Concept.** `Text` is only the visible part. An `AgentResponse` also contains the messages, the number of tokens and the reason for the end. You need them for costs and for error analysis.

**Create:** `Response.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Response
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("Answer in one short sentence.", name: "Helper");
        AgentResponse r = await agent.RunAsync("Why do we warm the teapot?");
        Console.WriteLine($"text    : {r.Text.Trim()}");
        Console.WriteLine($"messages: {r.Messages.Count}, author {r.Messages[0].AuthorName}, role {r.Messages[0].Role}");
        Console.WriteLine($"tokens  : {r.Usage?.InputTokenCount} in, {r.Usage?.OutputTokenCount} out");
        Console.WriteLine($"finish  : {r.FinishReason}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Response.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
text    : We warm the teapot to warm the tea and prepare it for serving.
messages: 1, author Helper, role assistant
tokens  : 27 in, 16 out
finish  : stop
```

If `finish` is `length`, the answer was cut off, because the token limit was reached. `stop` is what you want.

### Step 5 – When it does not work

> **Concept.** Most setup problems have only three causes: the service is not running, the key is wrong, or the model name does not exist. The exceptions look different, so translate them once into clear sentences.

**Create:** `Problems.cs`

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;

public static class Problems
{
    private static async Task TryAsync(string label, string url, string model)
    {
        OpenAIClientOptions options = new() { Endpoint = new Uri(url), NetworkTimeout = TimeSpan.FromSeconds(10), RetryPolicy = new System.ClientModel.Primitives.ClientRetryPolicy(0) };
        AIAgent agent = new OpenAIClient(new ApiKeyCredential("test"), options).GetChatClient(model).AsIChatClient().AsAIAgent("Say hi.");
        try { await agent.RunAsync("Hi"); Console.WriteLine($"{label}: works"); }
        catch (ClientResultException ex) when (ex.Status == 401) { Console.WriteLine($"{label}: 401 -> the API key is wrong or missing"); }
        catch (ClientResultException ex) when (ex.Status == 404) { Console.WriteLine($"{label}: 404 -> this model does not exist here. Run: ollama list"); }
        catch (Exception ex) { Console.WriteLine($"{label}: {ex.GetType().Name} -> the service does not answer. Is the container running?"); }
    }

    public static async Task RunAsync()
    {
        await TryAsync("wrong port ", "http://localhost:11499/v1", "qwen2.5:3b");
        await TryAsync("wrong model", "http://localhost:11434/v1", "no-such-model");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Problems.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
wrong port : ClientResultException -> the service does not answer. Is the container running?
wrong model: 404 -> this model does not exist here. Run: ollama list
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

if (only is "all" or "1") await Layers.RunAsync();
if (only is "all" or "2") await Compare.RunAsync();
if (only is "all" or "3") await Response.RunAsync();
if (only is "all" or "4") await Problems.RunAsync();
```

## 6. Expected Output

The words of the model can differ. Part 4 needs the local Ollama service for its second line.

| Symptom | Cause | Solution |
|---|---|---|
| Connection refused | Service not running | `docker start learnpath-ollama` |
| 401 | Wrong key | Check the environment variable, and open a new terminal |
| 404 | Unknown model | `ollama pull qwen2.5:3b` |
| First answer is very slow | The model is being loaded | Normal, the second one is faster |

## 7. Verification

1. Part 1: both layers answer.
2. Part 2: both ways know the name.
3. Part 3: the finish reason is `stop`.
4. **Try it.** Set `MaxOutputTokens` in `Ai.cs` to 5, and look at the finish reason in part 3.
5. **Think.** Why does the framework build on `IChatClient` and not on one provider? (You can change the model without changing the agent.)

**Key takeaways**

- `IChatClient` = the model. `AIAgent` = model + instructions + tools. `AgentSession` = the conversation.
- Test layer by layer.
- Look at tokens and finish reason, not only at the text.

Next: [Lab 02 – Creating Your First Agent](02-Creating-First-Agent.md)
