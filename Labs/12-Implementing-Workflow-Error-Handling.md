# Lab 12 – Implementing Workflow Error Handling

## 1. Context

A workflow has several steps. If step 3 of 5 fails, there are new questions: What about steps 1 and 2, which have already happened? Do we start from the beginning? Who gets informed?

> **Concept – booking a trip.** Flight booked, hotel booked, and the rental car is sold out. You now have three choices: try again, take the train instead of the car, or **cancel the flight and the hotel**. The worst choice is to do nothing and not to notice it.

| Strategy | Idea |
|---|---|
| **Retry** | Try the same step again |
| **Fallback** | Take another way |
| **Compensation** | Undo the steps that have already happened |
| **Resume** | Continue at the last good place |

## 2. Goal

- See how a workflow reports an error.
- Repeat a step that fails sometimes.
- Take another branch in case of an error.
- Undo completed steps.
- Continue from a checkpoint.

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
mkdir C:\LearnPath\Module12\Lab12
cd C:\LearnPath\Module12\Lab12
dotnet new console -n WorkflowErrors -f net10.0
cd WorkflowErrors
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

**Create:** `Flow.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class Flow
{
    public static ExecutorBinding Step(string name, Func<string, string> work) => work.BindAsExecutor(name, threadsafe: true);

    // Runs a workflow and prints what happened in each step.
    public static async Task PrintAsync(Workflow workflow, string input)
    {
        await using Run run = await InProcessExecution.RunAsync(workflow, input);
        foreach (WorkflowEvent e in run.OutgoingEvents)
            Console.Write(e switch
            {
                ExecutorCompletedEvent done => $"   {done.ExecutorId}: ok\n",
                ExecutorFailedEvent failed => $"   {failed.ExecutorId}: FAILED ({failed.Data?.GetBaseException().Message})\n",
                WorkflowErrorEvent => "   workflow: stopped with an error\n",
                WorkflowOutputEvent output => $"   result: {output.Data}\n",
                _ => ""
            });
    }
}
```

### Step 2 – How an error looks

> **Concept.** If a step throws an exception, your program does **not** crash. The workflow stops and raises **events**: `ExecutorFailedEvent` (which step?) and `WorkflowErrorEvent` (the whole run). If you only wait for the output, you see nothing at all. So always look for errors.

**Create:** `SeeError.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class SeeError
{
    public static async Task RunAsync()
    {
        ExecutorBinding check = Flow.Step("Check", x => x), pay = Flow.Step("Pay", x => x == "ORD-1002" ? throw new InvalidOperationException("card refused") : x), send = Flow.Step("Send", x => $"{x} sent");
        Workflow workflow = new WorkflowBuilder(check).AddEdge(check, pay).AddEdge(pay, send).WithOutputFrom(send).Build();

        await using (Run careless = await InProcessExecution.RunAsync(workflow, "ORD-1002"))
            Console.WriteLine($"careless program: outputs = {careless.OutgoingEvents.OfType<WorkflowOutputEvent>().Count()}, and nobody knows why");
        foreach (string id in new[] { "ORD-1001", "ORD-1002" }) { Console.WriteLine(id); await Flow.PrintAsync(workflow, id); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await SeeError.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
careless program: outputs = 0, and nobody knows why
ORD-1001
   Check: ok
   Pay: ok
   Send: ok
   result: ORD-1001 sent
ORD-1002
   Check: ok
   Pay: FAILED (card refused)
   workflow: stopped with an error
```

### Step 3 – Repeat a step

> **Concept.** Temporary errors belong into the step itself: it tries again, and the workflow does not notice it. Repeat only what **can** get better. "Card refused" will not change in one second.

**Create:** `RepeatStep.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class RepeatStep
{
    private static Func<string, ValueTask<string>> WithRetry(Func<string, string> work, int attempts) => async x =>
    {
        for (int i = 1; ; i++)
            try { return work(x); }
            catch (TimeoutException) when (i < attempts) { Console.WriteLine($"   attempt {i}: timeout"); await Task.Delay(50 * i); }
    };

    public static async Task RunAsync()
    {
        foreach (var (label, failures) in new[] { ("2 failures", 2), ("5 failures", 5) })
        {
            int calls = 0;
            string Unstable(string x) => ++calls <= failures ? throw new TimeoutException("stock service: timeout") : $"{x}: 12 in stock";
            ExecutorBinding stock = WithRetry(Unstable, attempts: 3).BindAsExecutor("Stock");
            Console.WriteLine(label);
            await Flow.PrintAsync(new WorkflowBuilder(stock).WithOutputFrom(stock).Build(), "mug");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await RepeatStep.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
2 failures
   attempt 1: timeout
   attempt 2: timeout
   Stock: ok
   result: mug: 12 in stock
5 failures
   attempt 1: timeout
   attempt 2: timeout
   Stock: FAILED (stock service: timeout)
   workflow: stopped with an error
```

### Step 4 – Another way

> **Concept.** Do not throw an exception for an error that you **expect**. Return a result that says "failed", and let an edge decide about the way. So the error becomes a normal part of the plan, and the customer gets an answer. An agent can explain the situation, but only from facts.

**Create:** `AnotherWay.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

public sealed record PayResult(string OrderId, bool Ok, string Reason);

public static class AnotherWay
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You write to a customer in one or two short sentences. Use only the given facts. No greeting.");
        ExecutorBinding pay = ((Func<string, PayResult>)(id => id == "ORD-1002" ? new(id, false, "the card has expired") : new(id, true, ""))).BindAsExecutor("Pay", threadsafe: true);
        ExecutorBinding send = ((Func<PayResult, string>)(r => $"{r.OrderId} is on its way")).BindAsExecutor("Send", threadsafe: true);
        ExecutorBinding explain = ((Func<PayResult, ValueTask<string>>)(async r =>
            (await agent.RunAsync($"Facts: the payment for order {r.OrderId} failed because {r.Reason}. Nothing was charged. The order is reserved for 3 days. The customer can enter another card.")).Text.ReplaceLineEndings(" ").Trim())).BindAsExecutor("Explain", threadsafe: true);

        Workflow workflow = new WorkflowBuilder(pay)
            .AddSwitch(pay, s => s.AddCase<PayResult>(r => r!.Ok, send).WithDefault(explain))
            .WithOutputFrom(send, explain).Build();
        foreach (string id in new[] { "ORD-1001", "ORD-1002" }) { Console.WriteLine(id); await Flow.PrintAsync(workflow, id); }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await AnotherWay.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
ORD-1001
   Pay: ok
   Send: ok
   result: ORD-1001 is on its way
ORD-1002
   Pay: ok
   Explain: ok
   result: The payment for order ORD-1002 failed due to an expired card. The order is reserved for 3 days and can be paid with another card.
```

### Step 5 – Undo

> **Concept – compensation.** Stock reserved, card charged, and then the shipping fails. Now the customer has paid and gets nothing. For each step that changes something, write down **how to undo it**. In case of an error, run the list **backwards**: first refund, then release the stock.

**Create:** `Undo.cs`

```csharp
public static class Undo
{
    public static Task RunAsync()
    {
        foreach (bool shippingWorks in new[] { true, false })
        {
            Console.WriteLine(shippingWorks ? "shipping works" : "shipping fails");
            Stack<(string Name, Action Undo)> done = new();
            void Do(string name, Action work, string undo)
            {
                work();
                Console.WriteLine($"   {name}");
                done.Push((name, () => Console.WriteLine($"   undo: {undo}")));
            }
            try
            {
                Do("reserve 1 kettle", () => { }, "release 1 kettle");
                Do("charge 49.90", () => { }, "refund 49.90");
                Do("book the shipping", () => { if (!shippingWorks) throw new InvalidOperationException("no truck available"); }, "cancel the shipping");
                Console.WriteLine("   finished");
            }
            catch (InvalidOperationException ex)
            {
                Console.WriteLine($"   ERROR: {ex.Message}");
                while (done.TryPop(out var step)) step.Undo();
            }
        }
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Undo.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
shipping works
   reserve 1 kettle
   charge 49.90
   book the shipping
   finished
shipping fails
   reserve 1 kettle
   charge 49.90
   ERROR: no truck available
   undo: refund 49.90
   undo: release 1 kettle
```

Some things cannot be undone, for example an email that was sent. Such steps belong to the **end** of the workflow.

### Step 6 – Continue at the last good place

> **Concept.** The first step was slow and expensive. If the last step fails, you do not want to pay for the first one again. With a checkpoint, you repair the problem and continue **from there**.

**Create:** `Continue.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class Continue
{
    public static async Task RunAsync()
    {
        int expensive = 0; bool printerWorks = false;
        ExecutorBinding analyse = Flow.Step("Analyse", x => { expensive++; return $"report about {x}"; });
        ExecutorBinding print = Flow.Step("Print", x => printerWorks ? $"{x} printed" : throw new IOException("the printer is off"));
        Workflow workflow = new WorkflowBuilder(analyse).AddEdge(analyse, print).WithOutputFrom(print).Build();

        CheckpointManager store = CheckpointManager.CreateInMemory();
        CheckpointInfo? last = null;
        await using (StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, "tea sales", store))
            await foreach (WorkflowEvent e in run.WatchStreamAsync())
            {
                if (e is SuperStepCompletedEvent { CompletionInfo.Checkpoint: { } c }) last ??= c;       // the state after "Analyse"
                if (e is ExecutorFailedEvent f) Console.WriteLine($"1st run: {f.ExecutorId} failed ({f.Data?.GetBaseException().Message})");
            }

        printerWorks = true;                                                    // somebody switches the printer on
        await using StreamingRun again = await InProcessExecution.ResumeStreamingAsync(workflow, last!, store);
        await foreach (WorkflowEvent e in again.WatchStreamAsync())
            if (e is WorkflowOutputEvent output) { Console.WriteLine($"2nd run: {output.Data}"); break; }
        Console.WriteLine($"the expensive step ran {expensive} time(s)");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await Continue.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
1st run: Print failed (the printer is off)
2nd run: report about tea sales printed
the expensive step ran 1 time(s)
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

if (only is "all" or "1") await SeeError.RunAsync();
if (only is "all" or "2") await RepeatStep.RunAsync();
if (only is "all" or "3") await AnotherWay.RunAsync();
if (only is "all" or "4") await Undo.RunAsync();
if (only is "all" or "5") await Continue.RunAsync();
```

## 6. Expected Output

Everything is exact, except for the message to the customer in part 3.

| Kind of error | Strategy |
|---|---|
| Timeout, service busy | Retry in the step |
| Expected (card refused) | Result object and another branch |
| Something has already been changed | Compensation, backwards |
| Expensive steps before the error | Checkpoint and resume |
| Unknown | Stop, log, inform a person |

**Common mistakes**

| Mistake | Better |
|---|---|
| Only waiting for the output | Look at the error events |
| Sending the email first | Steps that cannot be undone come last |
| Undoing in the same order | Backwards |

## 7. Verification

1. Part 1: which event names the step?
2. Part 2: with 5 failures, the step gives up after 3 attempts.
3. Part 4: the refund comes before the release of the stock.
4. Part 5: the expensive step ran once.
5. **Try it.** What happens if an **undo** step fails too? Add a list "for a person".
6. **Think.** Why is a retry for "charge 49.90" dangerous? (The first attempt may have worked. Use a unique key for each payment.)

**Key takeaways**

- Errors are events. Look for them.
- Plan expected errors as a branch.
- Undo backwards, and continue from a checkpoint.

Next: [Lab 13 – Building an Order Fulfilment Agent Workflow](13-Building-Order-Fulfilment-Agent-Workflow.md)
