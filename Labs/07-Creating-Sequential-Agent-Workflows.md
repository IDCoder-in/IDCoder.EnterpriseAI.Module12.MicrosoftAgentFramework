# Lab 07 – Creating Sequential Agent Workflows

## 1. Context

A **workflow** connects several steps. In a **sequential** workflow, they run one after the other, and each step gets the result of the one before. The steps are fixed by you, and not chosen by the model.

> **Concept – an assembly line.** Station 1 cuts the wood, station 2 paints it, station 3 checks it. Each station does **one** thing and does it well. If the paint is ugly, you know where to look. If one person did everything at once, you would only see an ugly chair.

The framework has two kinds of steps:

| Step | Written as | Use it for |
|---|---|---|
| **Function / executor** | C# | Rules, calculations, checks |
| **Agent** | Instructions | Language |

They are connected with **edges** (arrows).

## 2. Goal

- Build a workflow from normal functions, without AI.
- Put agents in a row, and see how a text changes.
- Compare one large prompt with three small steps.
- Mix C# and agents.
- Look inside while the workflow is running.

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
mkdir C:\LearnPath\Module12\Lab07
cd C:\LearnPath\Module12\Lab07
dotnet new console -n SequentialWorkflow -f net10.0
cd SequentialWorkflow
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

### Step 2 – A workflow without AI

> **Concept.** First learn the building blocks with plain functions. `BindAsExecutor` makes a workflow step out of a function. `AddEdge(a, b)` means "the output of a goes to b". `WithOutputFrom` names the step whose result is the final result.

**Create:** `Plain.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class Plain
{
    public static async Task RunAsync()
    {
        ExecutorBinding trim = ((Func<string, string>)(text => text.Trim())).BindAsExecutor("Trim");
        ExecutorBinding upper = ((Func<string, string>)(text => text.ToUpperInvariant())).BindAsExecutor("Upper");
        ExecutorBinding frame = ((Func<string, string>)(text => $"*** {text} ***")).BindAsExecutor("Frame");

        Workflow workflow = new WorkflowBuilder(trim).AddEdge(trim, upper).AddEdge(upper, frame).WithOutputFrom(frame).Build();

        await using Run run = await InProcessExecution.RunAsync(workflow, "   green tea   ");
        foreach (WorkflowEvent e in run.OutgoingEvents)
        {
            if (e is ExecutorCompletedEvent done) Console.WriteLine($"{done.ExecutorId,-6} -> '{done.Data}'");
            if (e is WorkflowOutputEvent output) Console.WriteLine($"result -> '{output.Data}'");
        }
        Console.WriteLine($"\n{WorkflowVisualizer.ToMermaidString(workflow)}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await Plain.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
Trim   -> 'green tea'
Upper  -> 'GREEN TEA'
Frame  -> '*** GREEN TEA ***'
result -> '*** GREEN TEA ***'

flowchart TD
  Trim["Trim (Start)"];
  Upper["Upper"];
  Frame["Frame"];
  Trim --> Upper;
  Upper --> Frame;
```

The last lines are a drawing in the **Mermaid** language. Paste it into a Markdown file on GitHub, and you see the diagram. The picture comes from the code, so it is never out of date.

### Step 3 – Agents in a row

> **Concept.** `BuildSequential` puts agents in a row. Each agent sees the conversation so far, including the answers of the agents before it, and adds its own. Give each agent **one** job.

**Create:** `InARow.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class InARow
{
    // Runs a workflow of agents and returns all messages that they wrote.
    public static async Task<List<ChatMessage>> RunAsync(Workflow workflow, string input)
    {
        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, new List<ChatMessage> { new(ChatRole.User, input) });
        await run.TrySendMessageAsync(new TurnToken(emitEvents: true));          // "start now"
        await foreach (WorkflowEvent e in run.WatchStreamAsync())
        {
            if (e is WorkflowErrorEvent error) throw error.Exception!;
            if (e is WorkflowOutputEvent output && output.Is(out List<ChatMessage>? messages)) return messages!.Where(m => m.Role == ChatRole.Assistant).ToList();
        }
        return [];
    }

    public static async Task RunAsync()
    {
        AIAgent writer = Ai.Chat.AsAIAgent("Write one plain sentence that describes the product for a shop. Use only the given facts.", name: "Writer");
        AIAgent shortener = Ai.Chat.AsAIAgent("Rewrite the last sentence with at most 10 words. Reply with the new sentence only.", name: "Shortener");
        AIAgent translator = Ai.Chat.AsAIAgent("Translate the last sentence into German. Reply with the translation only.", name: "Translator");

        Workflow workflow = AgentWorkflowBuilder.BuildSequential("product-text", [writer, shortener, translator]);
        foreach (ChatMessage m in await RunAsync(workflow, "Kettle, steel, 1.7 litres, 2 years guarantee, switches off automatically."))
            Console.WriteLine($"{m.AuthorName,-10}: {m.Text.ReplaceLineEndings(" ").Trim()}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await InARow.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
Writer    : This steel kettle, with a capacity of 1. 7 litres, comes with a 2-year guarantee and features an automatic switch-off function for convenient and safe use.
Shortener : Steel kettle: 1. 7L, 2yrs gu, auto switch-off.
Translator: Dieser Stahlkessel mit einer Kapazität von 1. 7 Litern kommt mit einer Garantie von 2 Jahren und einer automatischen Schaltfunktion zum Konsum.
```

You can see each step, and so you can find the mistake. Read the German line of our run: it is a translation of the **long** sentence from the writer, and not of the short one. Why? With `BuildSequential`, each agent sees the **whole conversation**, and the small translator took the wrong sentence. A large model does this less often.

If an agent should see only the last result, connect the steps yourself, as in Step 5. Then it cannot choose the wrong text.

### Step 4 – One big prompt or three steps?

> **Concept.** Can one prompt not do all of this? Often yes, and it is cheaper. We measure both with checks in C#: at most 10 words for the short sentence, and three separate parts. With a small model or strict rules, small steps are usually safer.

**Create:** `OneOrThree.cs`

```csharp
using System.Diagnostics;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class OneOrThree
{
    private static int Words(string s) => s.Split(' ', StringSplitOptions.RemoveEmptyEntries).Length;

    public static async Task RunAsync()
    {
        string[] products = ["Mug, blue, 0.3 litres, safe for the dishwasher.", "Green tea from Japan, 100 grams, mild taste, harvested in spring.", "Teapot, glass, 1 litre, with a strainer made of steel."];
        AIAgent all = Ai.Chat.AsAIAgent("Do three things. 1: Describe the product in one sentence. 2: Rewrite this sentence with at most 10 words. 3: Translate the short sentence into German. Reply with three lines and nothing else: the sentence, the short sentence, the translation.");
        AIAgent writer = Ai.Chat.AsAIAgent("Describe the product in one sentence. Use only the given facts.", name: "Writer");
        AIAgent shortener = Ai.Chat.AsAIAgent("Rewrite the last sentence with at most 10 words. Reply with the new sentence only.", name: "Shortener");
        AIAgent translator = Ai.Chat.AsAIAgent("Translate the last sentence into German. Reply with the translation only.", name: "Translator");
        await all.RunAsync("Hi");

        foreach (string way in new[] { "one prompt", "three steps" })
        {
            Stopwatch watch = Stopwatch.StartNew();
            int ok = 0;
            foreach (string p in products)
            {
                string[] parts = way == "one prompt"
                    ? (await all.RunAsync(p)).Text.Split('\n', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries)
                    : (await InARow.RunAsync(AgentWorkflowBuilder.BuildSequential([writer, shortener, translator]), p)).Select(m => m.Text.Trim()).ToArray();
                bool good = parts.Length == 3 && Words(parts[1]) <= 10;
                if (good) ok++;
                Console.WriteLine($"   {way}: {parts.Length} parts, short sentence {(parts.Length > 1 ? Words(parts[1]) : 0)} words: {(parts.Length > 1 ? parts[1] : "-")}");
            }
            Console.WriteLine($"{way}: {ok} of {products.Length} correct, {watch.Elapsed.TotalSeconds:0} s");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await OneOrThree.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
   one prompt: 1 parts, short sentence 0 words: -
   one prompt: 3 parts, short sentence 5 words: Green tea Japan mild spring,
   one prompt: 4 parts, short sentence 8 words: the short sentence: Glass teapot with steel strainer.
one prompt: 1 of 3 correct, 29 s
   three steps: 3 parts, short sentence 7 words: 0.3 litre blue mug safe for dishwasher.
   three steps: 3 parts, short sentence 7 words: Green tea from Japan, 100g, spring-harvested, mild.
   three steps: 3 parts, short sentence 6 words: Glass teapot with steel strainer, 1L.
three steps: 3 of 3 correct, 72 s
```

Decide with **your** numbers. If one prompt is always right, take it. If it fails sometimes, split it.

### Step 5 – C# between the agents

> **Concept.** Agents are good at language, and bad at rules. So put a C# step between them. Here an agent writes a text, and C# checks the number of characters, removes forbidden words, and adds the price from the price list. The price never passes through the model.
>
> **New here:** we run the same workflow **twice**. By default, the framework does not allow this for steps made from a function, because a step could remember something from the first run. Our functions remember nothing, and `threadsafe: true` says so. Without it, you get the error `Cannot reuse Workflow with shared Executor instances`. The other solution is to build a new workflow for each run.

**Create:** `Mixed.cs`

```csharp
using System.Text.RegularExpressions;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class Mixed
{
    public static async Task RunAsync()
    {
        AIAgent writer = Ai.Chat.AsAIAgent("You work for a tea shop. Write one short advertising sentence for the product. Use the word 'perfect'. Reply with the sentence only.");

        ExecutorBinding write = ((Func<string, ValueTask<string>>)(async product => $"{product}|{(await writer.RunAsync(product == "kettle" ? "electric kettle that boils water" : "blue mug for tea")).Text.Trim()}")).BindAsExecutor("Write", threadsafe: true);
        ExecutorBinding check = ((Func<string, string>)(x => Regex.Replace(x, @"\b(best|perfect|guaranteed|ultimate)\b", "good", RegexOptions.IgnoreCase))).BindAsExecutor("Check", threadsafe: true);
        ExecutorBinding price = ((Func<string, string>)(x => { string[] p = x.Split('|', 2); return $"{p[1]} Only {(p[0] == "mug" ? "7.08" : "49.90")}."; })).BindAsExecutor("Price", threadsafe: true);
        Workflow workflow = new WorkflowBuilder(write).AddEdge(write, check).AddEdge(check, price).WithOutputFrom(price).Build();

        foreach (string product in new[] { "mug", "kettle" })
        {
            await using Run run = await InProcessExecution.RunAsync(workflow, product);
            foreach (ExecutorCompletedEvent e in run.OutgoingEvents.OfType<ExecutorCompletedEvent>()) Console.WriteLine($"{e.ExecutorId,-5}: {e.Data}");
            Console.WriteLine();
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Mixed.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Write: mug|Discover the perfect cup with our elegant blue mug for tea.
Check: mug|Discover the good cup with our elegant blue mug for tea.
Price: Discover the good cup with our elegant blue mug for tea. Only 7.08.

Write: kettle|Perfectly brewed tea, every time, with our electric kettle.
Check: kettle|Perfectly brewed tea, every time, with our electric kettle.
Price: Perfectly brewed tea, every time, with our electric kettle. Only 49.90.
```

We told the writer on purpose to use a forbidden word, so that you can see the check at work. Compare the lines `Write` and `Check`. The model can write what it wants. The rule is applied in any case.

But a rule does only what you wrote. In our run, the word `Perfectly` in the second sentence slipped through, because the rule knows only `perfect`. **Try it:** change the pattern to `perfect(ly)?`.

### Step 6 – Stop early

> **Concept.** An assembly line should stop when the first station finds bad material. Otherwise you pay for work that you throw away. A **condition** on an edge decides if the message goes on. Here an empty or too long request never reaches the agent.

**Create:** `StopEarly.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class StopEarly
{
    public static async Task RunAsync()
    {
        int modelCalls = 0;
        AIAgent agent = Ai.Chat.AsAIAgent("Answer in one short sentence.");
        ExecutorBinding check = ((Func<string, string>)(x => x.Trim().Length is >= 5 and <= 200 ? x.Trim() : "REJECTED: please write between 5 and 200 characters")).BindAsExecutor("Check", threadsafe: true);
        ExecutorBinding answer = ((Func<string, ValueTask<string>>)(async x => { modelCalls++; return (await agent.RunAsync(x)).Text.Trim(); })).BindAsExecutor("Answer", threadsafe: true);
        ExecutorBinding reject = ((Func<string, string>)(x => x)).BindAsExecutor("Reject", threadsafe: true);

        Workflow workflow = new WorkflowBuilder(check)
            .AddEdge<string>(check, answer, x => !x!.StartsWith("REJECTED"))
            .AddEdge<string>(check, reject, x => x!.StartsWith("REJECTED"))
            .WithOutputFrom(answer, reject).Build();

        foreach (string input in new[] { "Hi", new string('x', 300), "Why is green tea green?" })
        {
            await using Run run = await InProcessExecution.RunAsync(workflow, input);
            Console.WriteLine($"{(input.Length > 25 ? input[..10] + $"... ({input.Length})" : input),-24} -> {run.OutgoingEvents.OfType<WorkflowOutputEvent>().Last().Data}");
        }
        Console.WriteLine($"model calls: {modelCalls} for 3 requests");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await StopEarly.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
Hi                       -> REJECTED: please write between 5 and 200 characters
xxxxxxxxxx... (300)      -> REJECTED: please write between 5 and 200 characters
Why is green tea green?  -> Green tea gets its green color from the leaves used, which contain chlorophyll and other pigments.
model calls: 1 for 3 requests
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

if (only is "all" or "1") await Plain.RunAsync();
if (only is "all" or "2") await InARow.RunAsync();
if (only is "all" or "3") await OneOrThree.RunAsync();
if (only is "all" or "4") await Mixed.RunAsync();
if (only is "all" or "5") await StopEarly.RunAsync();
```

## 6. Expected Output

Part 1 is exact. The texts of the others depend on the model.

| Choose | If |
|---|---|
| One prompt | The task is small, and tests show that it works |
| Several agents in a row | Each step needs different rules, or you want to see the results between |
| C# steps between | Something must be exact |

**Common mistakes**

| Mistake | Better |
|---|---|
| `Cannot reuse Workflow …` | `threadsafe: true` for steps without memory, or a new workflow for each run |
| Five agents for one sentence | As few steps as possible |
| Prices and dates through the model | Add them in C# at the end |
| Checking only at the end | Check as early as possible |

## 7. Verification

1. Part 1: follow the text through the three steps.
2. Part 2: each agent changes only one thing.
3. Part 4: the price comes from C#.
4. Part 5: only one model call for three requests.
5. **Try it.** Add an agent that translates into French after the shortener.
6. **Think.** The first step makes a mistake. What do the others do? (They continue with it. That is why checks between the steps are important.)

**Key takeaways**

- Workflow = steps + edges, defined by you.
- One job for each step makes mistakes visible.
- Mix agents for language with C# for rules.

Next: [Lab 08 – Implementing Parallel Agent Execution](08-Implementing-Parallel-Agent-Execution.md)
