# Lab 05 – Implementing Agent Sessions and Conversation Management

## 1. Context

A **session** (`AgentSession`) is one conversation: the messages so far, and some small notes. The agent has no memory of its own. In this lab, you look into a session, save it, load it, and keep it short.

> **Concept – a folder at the doctor's.** The doctor (agent) has many patients. For each one, there is a folder (session). In the evening, the folders go into the cabinet (save). At the next visit, the right folder is taken out again (load). If a folder gets too thick, somebody writes a summary. And the worst mistake is to open the wrong folder.

## 2. Goal

- Keep two conversations apart.
- Look at the messages in a session.
- Save a session, and continue after a restart.
- Limit the length of the history automatically.
- Branch a conversation.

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
mkdir C:\LearnPath\Module12\Lab05
cd C:\LearnPath\Module12\Lab05
dotnet new console -n AgentSessions -f net10.0
cd AgentSessions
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

### Step 2 – Two customers, two sessions

> **Concept.** The same agent speaks with two customers in turns. The only thing that keeps them apart is the session that you pass.

**Create:** `TwoSessions.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class TwoSessions
{
    public static readonly AIAgent Agent = Ai.Chat.AsAIAgent("You are a shop assistant. Answer in one short sentence. Use only what the customer told you.", name: "Assistant");

    public static async Task RunAsync()
    {
        AgentSession lena = await Agent.CreateSessionAsync(), omar = await Agent.CreateSessionAsync();
        await Agent.RunAsync("My order is ORD-1001.", lena);
        await Agent.RunAsync("My order is ORD-1002.", omar);
        Console.WriteLine($"lena: {(await Agent.RunAsync("What is my order number?", lena)).Text.Trim()}");
        Console.WriteLine($"omar: {(await Agent.RunAsync("What is my order number?", omar)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TwoSessions.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
lena: Your order number is ORD-1001.
omar: Your order number is ORD-1002.
```

### Step 3 – What is in a session?

> **Concept.** By default, the history is kept in the memory of your program. `TryGetInMemoryChatHistory` lets you read it. This helps when an answer is strange: you see exactly what the model got.

**Create:** `LookInside.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class LookInside
{
    public static async Task RunAsync()
    {
        AgentSession session = await TwoSessions.Agent.CreateSessionAsync();
        foreach (string text in new[] { "Hello, I am Lena.", "Do you sell mugs?" })
        {
            await TwoSessions.Agent.RunAsync(text, session);
            session.TryGetInMemoryChatHistory(out List<ChatMessage>? messages);
            Console.WriteLine($"after '{text}': {messages!.Count} messages");
        }
        session.TryGetInMemoryChatHistory(out List<ChatMessage>? all);
        foreach (ChatMessage m in all!) Console.WriteLine($"   {m.Role,-9}: {m.Text.ReplaceLineEndings(" ").Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await LookInside.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
after 'Hello, I am Lena.': 2 messages
after 'Do you sell mugs?': 4 messages
   user     : Hello, I am Lena.
   assistant: Hello, Lena.
   user     : Do you sell mugs?
   assistant: I sell a variety of items including mugs. Can I help you with something else?
```

The instructions are **not** in the list. They belong to the agent. So you can improve the instructions today, and old conversations use the new version tomorrow.

### Step 4 – Save and load

> **Concept.** If the program restarts, everything in memory is gone. `SerializeSessionAsync` turns the session into JSON. You can store it in a file or a database under a conversation id. Later, `DeserializeSessionAsync` brings it back.

**Create:** `SaveAndLoad.cs`

```csharp
using System.Text.Json;
using Microsoft.Agents.AI;

public static class SaveAndLoad
{
    public static async Task RunAsync()
    {
        AIAgent agent = TwoSessions.Agent;
        AgentSession session = await agent.CreateSessionAsync();
        await agent.RunAsync("I would like to order 3 blue mugs.", session);

        JsonElement json = await agent.SerializeSessionAsync(session);
        File.WriteAllText("session-42.json", json.GetRawText());
        Console.WriteLine($"saved     : session-42.json, {new FileInfo("session-42.json").Length} bytes");

        AgentSession empty = await agent.CreateSessionAsync();              // "restart" without loading
        Console.WriteLine($"not loaded: {(await agent.RunAsync("What did I want to order?", empty)).Text.Trim()}");

        AgentSession loaded = await agent.DeserializeSessionAsync(JsonDocument.Parse(File.ReadAllText("session-42.json")).RootElement);
        Console.WriteLine($"loaded    : {(await agent.RunAsync("What did I want to order?", loaded)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await SaveAndLoad.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
saved     : session-42.json, 375 bytes
not loaded: You wanted to order a shirt.
loaded    : You wanted to order 3 blue mugs.
```

Without the saved session, our small model did not even say "I do not know". It **invented** an order. So a lost session is not only inconvenient. It can lead to wrong answers.

> **Security.** The file contains personal data. Protect it like a customer database. When a web user sends a conversation id, always check that this conversation **belongs** to them. And load only files that your own program has written.

### Step 5 – Keep it short

> **Concept – chat reducer.** Long conversations become expensive and slow (Module 11, Lab 07). In the framework, you give the history a **reducer**. `MessageCountingChatReducer(4)` keeps only the last 4 messages. You do not have to think about it in each call.

**Create:** `KeepShort.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

#pragma warning disable MEAI001   // the reducer is still marked as "experimental"
public static class KeepShort
{
    public static async Task RunAsync()
    {
        string[] turns = ["I am allergic to nuts.", "Do you sell mugs?", "And kettles?", "Do you deliver on Saturday?", "What am I allergic to?"];
        foreach (bool reduce in new[] { false, true })
        {
            ChatClientAgentOptions options = new() { ChatOptions = new() { Instructions = "You are a shop assistant. Answer in at most 10 words. Use only this conversation." } };
            if (reduce) options.ChatHistoryProvider = new InMemoryChatHistoryProvider(new InMemoryChatHistoryProviderOptions { ChatReducer = new MessageCountingChatReducer(4) });
            AIAgent agent = Ai.Chat.AsAIAgent(options);
            AgentSession session = await agent.CreateSessionAsync();

            AgentResponse last = null!;
            foreach (string t in turns) last = await agent.RunAsync(t, session);
            Console.WriteLine($"{(reduce ? "last 4 messages" : "everything     ")}: {last.Usage?.InputTokenCount,3} input tokens | {last.Text.ReplaceLineEndings(" ").Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await KeepShort.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
everything     : 150 input tokens | You are allergic to nuts.
last 4 messages:  96 input tokens | Please provide more information about your allergies.
```

The reducer saves tokens, and the price is visible: the allergy is no longer in the messages. Important facts belong into the **state** of the session, and not only into the messages. This is the topic of Lab 06.

### Step 6 – Branch a conversation

> **Concept.** Sometimes you want to try two ways from the same point, for example two styles of an offer. Save the session once, and load it **twice**. Both copies know the past, and after that they are independent.

**Create:** `Branch.cs`

```csharp
using System.Text.Json;
using Microsoft.Agents.AI;

public static class Branch
{
    public static async Task RunAsync()
    {
        AIAgent agent = TwoSessions.Agent;
        AgentSession start = await agent.CreateSessionAsync();
        await agent.RunAsync("I need a present for my mother. She likes flowers and tea.", start);
        JsonElement saved = await agent.SerializeSessionAsync(start);

        AgentSession a = await agent.DeserializeSessionAsync(saved), b = await agent.DeserializeSessionAsync(saved);
        await agent.RunAsync("My budget is 10 euros.", a);
        await agent.RunAsync("My budget is 200 euros.", b);
        foreach (var (name, s) in new[] { ("A", a), ("B", b) })
            Console.WriteLine($"{name}: {(await agent.RunAsync("Who is the present for, and what is my budget?", s)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Branch.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
A: The present is for your mother, and your budget is 10 euros.
B: The present is for your mother, and your budget is 200 euros.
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

if (only is "all" or "1") await TwoSessions.RunAsync();
if (only is "all" or "2") await LookInside.RunAsync();
if (only is "all" or "3") await SaveAndLoad.RunAsync();
if (only is "all" or "4") await KeepShort.RunAsync();
if (only is "all" or "5") await Branch.RunAsync();
```

## 6. Expected Output

The sentences depend on the model. The number of messages in part 2 is 2 and then 4.

| Question | Answer |
|---|---|
| Where is the history? | In the session, not in the agent |
| How long does it live? | Until the program ends, or until you delete the saved JSON |
| Who may load it? | Only its owner |
| What if it gets too long? | A reducer, plus state for facts |

**Common mistakes**

| Mistake | Better |
|---|---|
| A `static` session in a web application | One for each conversation id |
| Two requests at the same time with one session | One after the other |
| Never deleting sessions | A rule, for example 30 days |

## 7. Verification

1. Part 1: each customer hears their own number.
2. Part 3: only the loaded session knows the mugs.
3. Part 4: compare tokens and knowledge.
4. **Try it.** Open `session-42.json`, and find the messages.
5. **Think.** A user wants all their data to be deleted. What do you have to delete? (The saved sessions, and everything that was made out of them: memories, logs, summaries.)

**Key takeaways**

- One conversation, one session.
- Save sessions as JSON, and protect them.
- A reducer shortens the history automatically, and it forgets.

Next: [Lab 06 – Implementing Agent State Management](06-Implementing-Agent-State-Management.md)
