# Lab 08 – Implementing Parallel Agent Execution

## 1. Context

Some steps do not depend on each other. Then they can run **at the same time**, and the workflow waits only for the slowest one.

> **Concept – cooking.** Potatoes 20 minutes, sauce 10 minutes, salad 5 minutes. One after the other: 35 minutes. At the same time: 20 minutes. But you cannot fry the potatoes before they are cooked. Parallel works only for steps that **do not need each other**.

```text
              ┌─▶ agent A ─┐
input ─ fan out ─▶ agent B ─ fan in ─▶ one result
              └─▶ agent C ─┘
```

**Fan out** = distribute. **Fan in** = wait for all and collect.

## 2. Goal

- Measure the gain with exact times.
- Let three agents look at one text from three sides.
- Combine the results.
- Let several answers vote.
- Continue when one branch fails, and limit the load.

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
mkdir C:\LearnPath\Module12\Lab08
cd C:\LearnPath\Module12\Lab08
dotnet new console -n ParallelWorkflow -f net10.0
cd ParallelWorkflow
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

### Step 2 – Measure without AI

> **Concept.** We use steps that only wait. So the times are exact, and you see the principle: **sum** or **maximum**.

**Create:** `SumOrMaximum.cs`

```csharp
using System.Diagnostics;

public static class SumOrMaximum
{
    private static async Task<string> CheckAsync(string name, int ms) { await Task.Delay(ms); return name; }

    public static async Task RunAsync()
    {
        (string Name, int Ms)[] checks = [("stock", 300), ("price", 200), ("address", 600)];

        Stopwatch watch = Stopwatch.StartNew();
        foreach (var c in checks) await CheckAsync(c.Name, c.Ms);
        Console.WriteLine($"one after the other: about {Math.Round(watch.ElapsedMilliseconds / 100.0) * 100} ms (sum)");

        watch.Restart();
        await Task.WhenAll(checks.Select(c => CheckAsync(c.Name, c.Ms)));
        Console.WriteLine($"at the same time   : about {Math.Round(watch.ElapsedMilliseconds / 100.0) * 100} ms (the slowest one)");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await SumOrMaximum.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
one after the other: about 1200 ms (sum)
at the same time   : about 600 ms (the slowest one)
```

### Step 3 – Three views on one text

> **Concept.** `BuildConcurrent` sends the same input to all agents. Each one looks for something else, and none of them sees the answers of the others. This is good for an independent opinion.

**Create:** `ThreeViews.cs`

```csharp
using System.Diagnostics;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public static class ThreeViews
{
    public static async Task RunAsync()
    {
        AIAgent mood = Ai.Chat.AsAIAgent("Name the mood of the customer. Reply with one word: happy, neutral or angry.", name: "Mood");
        AIAgent topic = Ai.Chat.AsAIAgent("Name the topic of the message. Reply with one word: delivery, payment or product.", name: "Topic");
        AIAgent wish = Ai.Chat.AsAIAgent("What does the customer want us to do? Reply with at most 8 words.", name: "Wish");
        foreach (AIAgent a in new[] { mood, topic, wish }) await a.RunAsync("Hi");        // warm up all three, so that the comparison is fair

        Workflow workflow = AgentWorkflowBuilder.BuildConcurrent("three-views", [mood, topic, wish]);
        const string text = "This is the third time that my parcel is late! I want my money back now.";

        Stopwatch watch = Stopwatch.StartNew();
        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, new List<ChatMessage> { new(ChatRole.User, text) });
        await run.TrySendMessageAsync(new TurnToken(emitEvents: true));
        Console.WriteLine($"message: {text}");
        await foreach (WorkflowEvent e in run.WatchStreamAsync())
            if (e is WorkflowOutputEvent output && output.Is(out List<ChatMessage>? messages))
                foreach (ChatMessage m in messages!.Where(m => m.Role == ChatRole.Assistant)) Console.WriteLine($"   {m.AuthorName,-5}: {m.Text.Trim()}");
        long parallel = watch.ElapsedMilliseconds;

        const string other = "This is already the second time that my order is wrong! I want to cancel it today.";   // a new text, because a server may remember the old one
        watch.Restart();
        foreach (AIAgent a in new[] { mood, topic, wish }) await a.RunAsync(other);
        Console.WriteLine($"parallel {parallel} ms, one after the other {watch.ElapsedMilliseconds} ms");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await ThreeViews.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
message: This is the third time that my parcel is late! I want my money back now.
   Mood : angry
   Topic: delivery
   Wish : I want a refund for delayed shipment.
parallel 7495 ms, one after the other 12360 ms
```

> **Be honest with the numbers.** A local model on one computer shares one processor. So the gain can be small or zero, and parallel can even be **slower**, because the calls disturb each other. With a hosted service, the calls run on different machines, and you come much closer to the "maximum" from Step 2.

### Step 4 – Fan out and fan in by hand

> **Concept.** With `AddFanOutEdge` and `AddFanInBarrierEdge`, you build it yourself, and you can use C# steps too. **Barrier** means: the last step starts only when **all** branches have delivered. Each branch sends one message, so the last step collects them and counts.

**Create:** `FanOutFanIn.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

[SendsMessage(typeof(string))]
internal sealed class Check(string name, Func<string, string> rule) : Executor<string>(name)
{
    public override async ValueTask HandleAsync(string order, IWorkflowContext context, CancellationToken cancellationToken = default) =>
        await context.SendMessageAsync($"{Id}: {rule(order)}", cancellationToken: cancellationToken);
}

[YieldsOutput(typeof(string))]
internal sealed class Collect(int expected) : Executor<string>("Collect")
{
    private readonly List<string> _results = [];
    public override async ValueTask HandleAsync(string result, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        _results.Add(result);
        if (_results.Count < expected) return;                                // wait for the others
        string summary = string.Join(" | ", _results.Order());
        await context.YieldOutputAsync($"{(_results.All(r => r.EndsWith("ok")) ? "ACCEPT" : "REJECT")}  ({summary})", cancellationToken);
    }
}

public static class FanOutFanIn
{
    public static async Task RunAsync()
    {
        foreach (string order in new[] { "3 mugs to Berlin", "900 mugs to Berlin", "2 mugs to nowhere" })
        {
            ExecutorBinding start = ((Func<string, string>)(x => x)).BindAsExecutor("Start");
            ExecutorBinding[] checks =
            [
                new Check("stock", x => int.Parse(x.Split(' ')[0]) <= 50 ? "ok" : "not enough"),
                new Check("address", x => x.EndsWith("nowhere") ? "unknown" : "ok")
            ];
            ExecutorBinding collect = new Collect(checks.Length);
            Workflow workflow = new WorkflowBuilder(start).AddFanOutEdge(start, checks).AddFanInBarrierEdge(checks, collect).WithOutputFrom(collect).Build();

            await using Run run = await InProcessExecution.RunAsync(workflow, order);
            Console.WriteLine($"{order,-20} -> {run.OutgoingEvents.OfType<WorkflowOutputEvent>().Last().Data}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await FanOutFanIn.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
3 mugs to Berlin     -> ACCEPT  (address: ok | stock: ok)
900 mugs to Berlin   -> REJECT  (address: ok | stock: not enough)
2 mugs to nowhere    -> REJECT  (address: unknown | stock: ok)
```

`Collect` stores results in a field, so we build a **new** workflow for each order. If you used one object for all orders, old results would mix with new ones.

### Step 5 – Vote

> **Concept – majority.** Ask the same question three times (with some temperature), and take the most frequent answer. One strange answer then does no harm. It costs three times as much, so use it only for important decisions. And remember: three times the same mistake is still a mistake.

**Create:** `Vote.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;

public static class Vote
{
    public static async Task RunAsync()
    {
        AIAgent judge = Ai.Chat.AsAIAgent(new ChatClientAgentOptions
        {
            ChatOptions = new() { Temperature = 1f, MaxOutputTokens = 200, Instructions = "Is the message a complaint, a question or praise? Reply with one word: complaint, question or praise." }
        });
        foreach (string text in new[] { "The mug is broken.", "Do you have this mug in blue?", "Well, great. The parcel is late again." })
        {
            string[] votes = await Task.WhenAll(Enumerable.Range(0, 3).Select(async _ => (await judge.RunAsync(text)).Text.Trim().TrimEnd('.').ToLowerInvariant()));
            var winner = votes.GroupBy(v => v).OrderByDescending(g => g.Count()).First();
            Console.WriteLine($"{text,-40} {string.Join(", ", votes),-34} -> {(winner.Count() >= 2 ? winner.Key : "no majority: ask a person")}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Vote.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
The mug is broken.                       complaint, complaint, complaint    -> complaint
Do you have this mug in blue?            question, question, question       -> question
Well, great. The parcel is late again.   complaint, complaint, complaint    -> complaint
```

### Step 6 – One branch fails, and the load is limited

> **Concept.** With `Task.WhenAll`, one exception destroys the whole result, although the other branches were fine. So catch errors **inside** each branch. And do not start 200 calls at the same time: services limit the number of requests (error 429). A `SemaphoreSlim` lets only some through, like a doorman.

**Create:** `SafeBranches.cs`

```csharp
public static class SafeBranches
{
    public static async Task RunAsync()
    {
        using SemaphoreSlim door = new(3);
        int now = 0, most = 0;
        async Task<string> BranchAsync(int i)
        {
            await door.WaitAsync();
            try
            {
                most = Math.Max(most, Interlocked.Increment(ref now));
                await Task.Delay(50);
                return i == 4 ? throw new TimeoutException() : $"{i}: ok";
            }
            catch (TimeoutException) { return $"{i}: missing"; }
            finally { Interlocked.Decrement(ref now); door.Release(); }
        }
        string[] results = await Task.WhenAll(Enumerable.Range(1, 8).Select(BranchAsync));
        Console.WriteLine(string.Join(", ", results));
        Console.WriteLine($"usable: {results.Count(r => r.EndsWith("ok"))} of 8, at the same time at most: {most}");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await SafeBranches.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
1: ok, 2: ok, 3: ok, 4: missing, 5: ok, 6: ok, 7: ok, 8: ok
usable: 7 of 8, at the same time at most: 3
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

if (only is "all" or "1") await SumOrMaximum.RunAsync();
if (only is "all" or "2") await ThreeViews.RunAsync();
if (only is "all" or "3") await FanOutFanIn.RunAsync();
if (only is "all" or "4") await Vote.RunAsync();
if (only is "all" or "5") await SafeBranches.RunAsync();
```

## 6. Expected Output

Parts 1, 3 and 5 are exact. The times in part 2 depend on your computer.

| Question | If yes |
|---|---|
| Does B need the result of A? | One after the other |
| Do all look at the same input? | Parallel |
| Do they change the same data? | Careful: better one after the other |

**Common mistakes**

| Mistake | Better |
|---|---|
| Parallel for dependent steps | Sequential (Lab 07) |
| No limit | `SemaphoreSlim` |
| One error stops everything | Catch it in the branch, and mark the result as missing |

## 7. Verification

1. Part 1: sum and maximum.
2. Part 3: each order has its own reason.
3. Part 5: 7 of 8 results are usable.
4. **Try it.** Add a check "payment" in part 3. How many lines change?
5. **Think.** Three agents give three opinions. Who decides at the end? (A rule in C#, or a fourth agent that sees all three.)

**Key takeaways**

- Parallel = the time of the slowest branch, but the cost of all of them.
- Fan out, wait, collect, decide.
- Protect against failures and overload.

Next: [Lab 09 – Implementing Conditional Workflow Routing](09-Implementing-Conditional-Workflow-Routing.md)
