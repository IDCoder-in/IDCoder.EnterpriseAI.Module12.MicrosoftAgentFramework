# Lab 03 – Implementing Agent Instructions and Configuration

## 1. Context

Module 11 (Lab 03) showed how to **write** good instructions. This lab is about how you **set** them in the framework, together with the other settings, and how you change them for one call, one user or one environment.

> **Concept – a radio.** The programme is the instruction. The knobs are the configuration: volume, tone, station. You do not build a new radio to turn down the volume. And some knobs are only for one evening: tomorrow, the normal volume is back.

| Setting | Meaning |
|---|---|
| `Instructions` | Role and rules |
| `Temperature` | 0 = nearly always the same, 1 = more variety |
| `MaxOutputTokens` | The longest possible answer |
| `StopSequences` | Stop as soon as this text appears |

## 2. Goal

- Create an agent with options.
- See the effect of temperature and token limit.
- Change a setting for one call only.
- Add instructions that are calculated for each call.
- Load the configuration from a file, and check it.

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
mkdir C:\LearnPath\Module12\Lab03
cd C:\LearnPath\Module12\Lab03
dotnet new console -n AgentConfig -f net10.0
cd AgentConfig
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

### Step 2 – Temperature

> **Concept.** A model chooses each next word from a list of probable words. With temperature 0 it always takes the most probable one. With a higher value, it also takes others. For facts and data you want 0. For ideas and names, you want more.

**Create:** `TemperatureTest.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class TemperatureTest
{
    public static async Task RunAsync()
    {
        foreach (float t in new[] { 0f, 1.2f })
        {
            AIAgent agent = Ai.Chat.AsAIAgent(new ChatClientAgentOptions
            {
                Name = "NameFinder",
                ChatOptions = new ChatOptions { Instructions = "You invent product names. Reply with the name only.", Temperature = t, MaxOutputTokens = 20 }
            });
            List<string> names = [];
            for (int i = 0; i < 4; i++) names.Add((await agent.RunAsync("A name for a new mint tea.")).Text.Trim().Trim('"'));
            Console.WriteLine($"temperature {t.ToString("0.0", System.Globalization.CultureInfo.InvariantCulture)}: {names.Distinct().Count()} different of 4: {string.Join(", ", names)}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await TemperatureTest.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
temperature 0.0: 1 different of 4: Mintz Bliss, Mintz Bliss, Mintz Bliss, Mintz Bliss
temperature 1.2: 4 different of 4: Cool Leaf Tea, LeafChill Tea, Breezy Balm Mint Tea, Mintze Delight
```

### Step 3 – The token limit cuts, it does not shorten

> **Concept.** `MaxOutputTokens` is a **knife** and not an instruction. The model does not know the limit, so it does not write shorter. The text simply ends in the middle. If you want short answers, write it into the instructions, and use the limit only as protection against costs.

**Create:** `TokenLimit.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class TokenLimit
{
    public static async Task RunAsync()
    {
        foreach (var (label, instructions, max) in new[]
        {
            ("only the limit ", "You are a tea expert.", 25), ("only the rule  ", "You are a tea expert. Answer in at most 12 words.", 200)
        })
        {
            AIAgent agent = Ai.Chat.AsAIAgent(new ChatClientAgentOptions { ChatOptions = new ChatOptions { Instructions = instructions, MaxOutputTokens = max } });
            AgentResponse r = await agent.RunAsync("What is the difference between green and black tea?");
            Console.WriteLine($"{label} finish={r.FinishReason,-7}: {r.Text.ReplaceLineEndings(" ").Trim()}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await TokenLimit.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
only the limit  finish=length : Green tea and black tea are both types of tea, but they are processed differently, leading to significant differences in their flavor,
only the rule   finish=stop   : Green: Unfermented; Black: Fermented with more oxidation.
```

`finish=length` is your alarm: the text is not complete. (With the Groq model, a part of the 25 tokens is used for thinking, so the text can even be empty.)

### Step 4 – A setting for one call

> **Concept.** The agent has its normal settings. With `ChatClientAgentRunOptions`, you change something for **one** call. The agent itself stays as it was.

**Create:** `OneCall.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class OneCall
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You are a tea expert. Answer in one short sentence.");
        const string q = "What is oolong?";
        Console.WriteLine($"normal    : {(await agent.RunAsync(q)).Text.Trim()}");

        ChatClientAgentRunOptions once = new(new ChatOptions { Instructions = "For this answer: write for a six year old child." });
        Console.WriteLine($"for a child: {(await agent.RunAsync(q, options: once)).Text.Trim()}");
        Console.WriteLine($"normal    : {(await agent.RunAsync(q)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await OneCall.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
normal    : Oolong is a semi-fermented tea that comes in various grades ranging from light to heavily oxidized.
for a child: Oolong is like a tea that gets a little bit sun-burned, making it taste both sweet and a bit like fruit.
normal    : Oolong is a semi-fermented tea that falls between green and black teas in terms of processing.
```

The third line is like the first one again. The change was not permanent.

### Step 5 – Instructions that are calculated

> **Concept – context provider.** Some information is only known at the moment of the call: the date, the language of the user, the opening state of the shop. An **`AIContextProvider`** is asked before **each** call, and adds something. So your main instructions stay fixed, and you never build long strings by hand.

**Create:** `Calculated.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public sealed class ShopContext(Func<TimeOnly> clock) : AIContextProvider
{
    protected override ValueTask<AIContext> ProvideAIContextAsync(InvokingContext context, CancellationToken cancellationToken = default)
    {
        TimeOnly now = clock();
        bool open = now >= new TimeOnly(9, 0) && now < new TimeOnly(18, 0);       // C# decides, not the model
        return new(new AIContext { Instructions = $"It is {now:HH\\:mm}. The shop is {(open ? "OPEN until 18:00" : "CLOSED and opens again at 09:00")}." });
    }
}

public static class Calculated
{
    public static async Task RunAsync()
    {
        TimeOnly now = new(10, 30);
        Microsoft.Extensions.AI.ChatOptions options = new() { Instructions = "You are a shop assistant. Answer in one short sentence." };
        AIAgent without = Ai.Chat.AsAIAgent(new ChatClientAgentOptions { ChatOptions = options });
        AIAgent with = Ai.Chat.AsAIAgent(new ChatClientAgentOptions { ChatOptions = options, AIContextProviders = [new ShopContext(() => now)] });

        const string q = "Can I come to the shop right now?";
        Console.WriteLine($"without     : {(await without.RunAsync(q)).Text.Trim()}");
        Console.WriteLine($"with, 10:30 : {(await with.RunAsync(q)).Text.Trim()}");
        now = new(21, 0);
        Console.WriteLine($"with, 21:00 : {(await with.RunAsync(q)).Text.Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Calculated.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
without     : I'm sorry, as an AI I don't have real-time capabilities, you'll need to check the shop's operating hours.
with, 10:30 : Yes, you can come to the shop now as it is currently 10:30 and the shop is open until 18:00.
with, 21:00 : No, the shop is closed at 21:00 and won't reopen until 09:00.
```

Notice that C# calculates `OPEN` or `CLOSED`. The model gets a finished fact, and does not have to compare times.

### Step 6 – Configuration from a file

> **Concept.** Texts and numbers change more often than code. If they are in a JSON file, a colleague can change them without a new build, and test and production can have different values. But a file can contain mistakes. So **check** the values when the program starts, and not when the first customer asks.

**Create:** `FromFile.cs`

```csharp
using System.Text.Json;

public sealed record AgentSettings(string Name, string Instructions, float Temperature, int MaxOutputTokens)
{
    public IEnumerable<string> Problems()
    {
        if (string.IsNullOrWhiteSpace(Instructions)) yield return "Instructions are empty";
        if (Temperature is < 0 or > 2) yield return $"Temperature {Temperature} is not between 0 and 2";
        if (MaxOutputTokens is < 20 or > 4000) yield return $"MaxOutputTokens {MaxOutputTokens} is not between 20 and 4000";
    }
}

public static class FromFile
{
    public static Task RunAsync()
    {
        File.WriteAllText("agent.test.json", """{ "Name": "Helper", "Instructions": "Answer in one short sentence.", "Temperature": 0, "MaxOutputTokens": 200 }""");
        File.WriteAllText("agent.broken.json", """{ "Name": "Helper", "Instructions": " ", "Temperature": 7, "MaxOutputTokens": 200 }""");
        foreach (string file in new[] { "agent.test.json", "agent.broken.json" })
        {
            AgentSettings s = JsonSerializer.Deserialize<AgentSettings>(File.ReadAllText(file))!;
            string[] problems = s.Problems().ToArray();
            Console.WriteLine($"{file,-18}: {(problems.Length == 0 ? "ok, the agent can start" : "STOP: " + string.Join("; ", problems))}");
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await FromFile.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
agent.test.json   : ok, the agent can start
agent.broken.json : STOP: Instructions are empty; Temperature 7 is not between 0 and 2
```

> **Never** write an API key into this file. Keys belong into environment variables or a key vault.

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

if (only is "all" or "1") await TemperatureTest.RunAsync();
if (only is "all" or "2") await TokenLimit.RunAsync();
if (only is "all" or "3") await OneCall.RunAsync();
if (only is "all" or "4") await Calculated.RunAsync();
if (only is "all" or "5") await FromFile.RunAsync();
```

## 6. Expected Output

Part 5 is exact. The names and sentences depend on the model.

| Where does it belong? | Example |
|---|---|
| Agent instructions | Role, tone, rules |
| Run options | Something for this one answer |
| Context provider | Date, user, opening state |
| Tool | Data that the model must search for |
| File | Values that differ between test and production |

**Common mistakes**

| Mistake | Better |
|---|---|
| High temperature for data | 0 |
| Token limit for short answers | A rule in the instructions |
| Today's date fixed in the instructions | A context provider |

## 7. Verification

1. Part 1: count the different names for each temperature.
2. Part 2: find `length`.
3. Part 4: the answer changes with the time, without new code.
4. **Try it.** Add the language of the user to `ShopContext`.
5. **Think.** When is a context provider better than a tool? (If the information is needed nearly always, and it is short.)

**Key takeaways**

- Fixed rules, one-time options and calculated facts have different places.
- The token limit cuts. Only the instructions make answers short.
- Check the configuration at the start.

Next: [Lab 04 – Registering Tools with an Agent](04-Registering-Tools-With-An-Agent.md)
