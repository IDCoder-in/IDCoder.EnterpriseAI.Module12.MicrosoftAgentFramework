# Lab 11 – Implementing Human-in-the-Loop Workflows

## 1. Context

In Lab 04, one **tool** waited for a yes. Now a whole **workflow** waits: it stops at a certain place, asks a person, and continues with the answer, perhaps hours later.

> **Concept – a form that needs a signature.** The office prepares a contract. It lies on the desk of the boss. The work stops there, but the contract is not lost, and nobody stands next to the desk and waits. When the signature is there, the next office continues at exactly this place.

| Way | The person can |
|---|---|
| **Approve** | Say yes or no |
| **Correct** | Change the text or the number |
| **Answer** | Give missing information |

## 2. Goal

- Stop a workflow with a `RequestPort`.
- Ask only when it is necessary.
- Let a person correct a draft.
- Survive a restart with a checkpoint.
- Decide what happens if nobody answers.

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
mkdir C:\LearnPath\Module12\Lab11
cd C:\LearnPath\Module12\Lab11
dotnet new console -n HumanInTheLoop -f net10.0
cd HumanInTheLoop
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

### Step 2 – Stop and ask

> **Concept.** `threadsafe: true` allows us to run the same workflow twice (Lab 07). A `RequestPort<question, answer>` is a door to the outside. When a message arrives there, the workflow raises a `RequestInfoEvent` and waits. Your program shows the question to a person, and sends the answer back with `SendResponseAsync`.

In this lab, a C# function plays the person, so that everything runs without typing.

**Create:** `AskPerson.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class AskPerson
{
    public static async Task RunAsync()
    {
        RequestPort<string, bool> door = RequestPort.Create<string, bool>("Approval");
        ExecutorBinding finish = ((Func<bool, string>)(yes => yes ? "refund is executed" : "refund is NOT executed")).BindAsExecutor("Finish", threadsafe: true);
        Workflow workflow = new WorkflowBuilder(door).AddEdge(door, finish).WithOutputFrom(finish).Build();

        foreach (bool decision in new[] { true, false })
        {
            await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, "Refund 49.90 to Omar for ORD-1002?");
            await foreach (WorkflowEvent e in run.WatchStreamAsync())
            {
                if (e is RequestInfoEvent question)
                {
                    Console.WriteLine($"question: {question.Request.Data.As<string>()}\n   person: {(decision ? "yes" : "no")}");
                    await run.SendResponseAsync(question.Request.CreateResponse(decision));
                }
                if (e is WorkflowOutputEvent output) Console.WriteLine($"   result: {output.Data}");
            }
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "1") await AskPerson.RunAsync();
```

```powershell
dotnet run -- 1
```

Output:

```text
question: Refund 49.90 to Omar for ORD-1002?
   person: yes
   result: refund is executed
question: Refund 49.90 to Omar for ORD-1002?
   person: no
   result: refund is NOT executed
```

### Step 3 – Ask only when necessary

> **Concept.** If a person must confirm each refund of 5 euros, they stop reading. Combine the door with routing (Lab 09): small amounts run through, and only large ones go to the person.

**Create:** `OnlyIfNecessary.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class OnlyIfNecessary
{
    public static async Task RunAsync()
    {
        ExecutorBinding read = ((Func<string, decimal>)(x => decimal.Parse(x))).BindAsExecutor("Read", threadsafe: true);
        ExecutorBinding automatic = ((Func<decimal, string>)(a => $"{a} refunded automatically")).BindAsExecutor("Automatic", threadsafe: true);
        RequestPort<decimal, bool> door = RequestPort.Create<decimal, bool>("Approval");
        ExecutorBinding decided = ((Func<bool, string>)(yes => yes ? "refunded after approval" : "refused by a person")).BindAsExecutor("Decided", threadsafe: true);

        Workflow workflow = new WorkflowBuilder(read)
            .AddSwitch(read, s => s.AddCase<decimal>(a => a <= 20, automatic).WithDefault(door))
            .AddEdge(door, decided).WithOutputFrom(automatic, decided).Build();

        int questions = 0;
        Console.WriteLine("amount: result");
        foreach (string amount in new[] { "5", "12", "300", "18", "9000" })
        {
            await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, amount);
            await foreach (WorkflowEvent e in run.WatchStreamAsync())
            {
                if (e is RequestInfoEvent q) { questions++; await run.SendResponseAsync(q.Request.CreateResponse(q.Request.Data.As<decimal>() < 1000)); }
                if (e is WorkflowOutputEvent output) Console.WriteLine($"{amount,5}: {output.Data}");
            }
        }
        Console.WriteLine($"questions for the person: {questions} of 5");
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "2") await OnlyIfNecessary.RunAsync();
```

```powershell
dotnet run -- 2
```

Output:

```text
amount: result
    5: 5 refunded automatically
   12: 12 refunded automatically
  300: refunded after approval
   18: 18 refunded automatically
 9000: refused by a person
questions for the person: 2 of 5
```

### Step 4 – Correct instead of only yes or no

> **Concept.** An agent writes a draft. "No" alone does not help, because the agent does not know what is wrong. Let the person give a **comment**, and the agent writes a new version. Limit the number of rounds.

**Create:** `Correct.cs`

```csharp
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;

[SendsMessage(typeof(string)), YieldsOutput(typeof(string))]
internal sealed class Drafter(AIAgent agent, AgentSession session) : Executor<string>("Drafter")
{
    private int _version;
    private string _draft = "";
    public override async ValueTask HandleAsync(string input, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        if (input == "OK") { await context.YieldOutputAsync($"sent after {_version} versions", cancellationToken); return; }
        if (_version == 3) { await context.YieldOutputAsync("NOT sent: a person writes it themselves", cancellationToken); return; }
        _draft = (await agent.RunAsync(_version == 0 ? input : $"Old message: {_draft}\nChange: {input}\nWrite the new message. Keep the old sentence with the day, and add one sentence for the change.", session, cancellationToken: cancellationToken)).Text.ReplaceLineEndings(" ").Trim();
        _version++;
        await context.SendMessageAsync(_draft, cancellationToken: cancellationToken);
    }
}

public static class Correct
{
    public static async Task RunAsync()
    {
        AIAgent agent = Ai.Chat.AsAIAgent("You write messages to customers of a tea shop in two short sentences. Reply with the message only.");
        ExecutorBinding drafter = new Drafter(agent, await agent.CreateSessionAsync());
        RequestPort<string, string> door = RequestPort.Create<string, string>("Review");
        Workflow workflow = new WorkflowBuilder(drafter).AddEdge(drafter, door).AddEdge(door, drafter).WithOutputFrom(drafter).Build();

        Queue<string> person = new(["Please offer a voucher of 5 euros as well.", "OK"]);
        await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, "Tell the customer that the kettle arrives on Friday and not on Monday.");
        await foreach (WorkflowEvent e in run.WatchStreamAsync())
        {
            if (e is RequestInfoEvent q)
            {
                string comment = person.Dequeue();
                Console.WriteLine($"draft : {q.Request.Data.As<string>()}\nperson: {comment}");
                await run.SendResponseAsync(q.Request.CreateResponse(comment));
            }
            if (e is WorkflowOutputEvent output) Console.WriteLine($"result: {output.Data}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "3") await Correct.RunAsync();
```

```powershell
dotnet run -- 3
```

Output:

```text
draft : The kettle will arrive on Friday, not Monday. Please plan accordingly.
person: Please offer a voucher of 5 euros as well.
draft : The kettle will arrive on Friday, not Monday. Please plan accordingly and we will also offer a 5 euro voucher.
person: OK
result: sent after 2 versions
```

The edge from the door back to the drafter makes a **loop**. The person controls when it ends, and the number 3 is the safety limit.

### Step 5 – The answer comes tomorrow

> **Concept – checkpoint.** A person may answer after a day. Your program must not run and wait for so long. A **checkpoint** saves the state of the workflow after each step. Later, you continue from the checkpoint, and the open question is still there.

**Create:** `Tomorrow.cs`

```csharp
using Microsoft.Agents.AI.Workflows;

public static class Tomorrow
{
    public static async Task RunAsync()
    {
        RequestPort<string, bool> door = RequestPort.Create<string, bool>("Approval");
        ExecutorBinding prepare = ((Func<string, string>)(x => { Console.WriteLine("   (prepare runs)"); return $"Refund {x}?"; })).BindAsExecutor("Prepare", threadsafe: true);
        ExecutorBinding finish = ((Func<bool, string>)(yes => yes ? "refund is executed" : "refused")).BindAsExecutor("Finish", threadsafe: true);
        Workflow workflow = new WorkflowBuilder(prepare).AddEdge(prepare, door).AddEdge(door, finish).WithOutputFrom(finish).Build();

        CheckpointManager store = CheckpointManager.CreateInMemory();         // for production: CreateJson with a file or database store
        CheckpointInfo? saved = null;

        Console.WriteLine("Monday:");
        await using (StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, "49.90", store))
            await foreach (WorkflowEvent e in run.WatchStreamAsync())
            {
                if (e is RequestInfoEvent q) Console.WriteLine($"   question: {q.Request.Data.As<string>()} (nobody answers)");
                if (e is SuperStepCompletedEvent { CompletionInfo: { Checkpoint: not null } info })
                {
                    saved = info.Checkpoint;
                    if (info.HasPendingRequests) break;                       // saved, and the program can end
                }
            }

        Console.WriteLine("Tuesday:");
        await using StreamingRun again = await InProcessExecution.ResumeStreamingAsync(workflow, saved!, store);
        await foreach (WorkflowEvent e in again.WatchStreamAsync())
        {
            if (e is RequestInfoEvent q) { Console.WriteLine($"   question again: {q.Request.Data.As<string>()} -> yes"); await again.SendResponseAsync(q.Request.CreateResponse(true)); }
            if (e is WorkflowOutputEvent output) Console.WriteLine($"   result: {output.Data}");
        }
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "4") await Tomorrow.RunAsync();
```

```powershell
dotnet run -- 4
```

Output:

```text
Monday:
   (prepare runs)
   question: Refund 49.90? (nobody answers)
Tuesday:
   question again: Refund 49.90? -> yes
   result: refund is executed
```

On Tuesday, `prepare` does **not** run again. The workflow continues at the door. This is important if the steps before cost money or have already sent an email.

### Step 6 – Nobody answers

> **Concept.** What happens if the answer never comes? Decide it **before**: remind, ask somebody else, or refuse. The safe default is always "no action". Silence is never a yes.

**Create:** `NobodyAnswers.cs`

```csharp
public static class NobodyAnswers
{
    private static string Status(int hours, bool? answer) => answer switch
    {
        true => "execute", false => "refuse",
        null when hours < 4 => "wait",
        null when hours < 24 => "send a reminder",
        null when hours < 48 => "ask the deputy",
        null => "close it, no refund, inform the customer"
    };

    public static Task RunAsync()
    {
        foreach (var (hours, answer) in new (int, bool?)[] { (1, null), (5, null), (30, null), (30, true), (72, null) })
            Console.WriteLine($"after {hours,2} h, answer {(answer is null ? "none" : answer.Value ? "yes" : "no"),-4} -> {Status(hours, answer)}");
        return Task.CompletedTask;
    }
}
```

Add this line at the end of `Program.cs`, then run it:

```csharp
if (only is "all" or "5") await NobodyAnswers.RunAsync();
```

```powershell
dotnet run -- 5
```

Output:

```text
after  1 h, answer none -> wait
after  5 h, answer none -> send a reminder
after 30 h, answer none -> ask the deputy
after 30 h, answer yes  -> execute
after 72 h, answer none -> close it, no refund, inform the customer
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

if (only is "all" or "1") await AskPerson.RunAsync();
if (only is "all" or "2") await OnlyIfNecessary.RunAsync();
if (only is "all" or "3") await Correct.RunAsync();
if (only is "all" or "4") await Tomorrow.RunAsync();
if (only is "all" or "5") await NobodyAnswers.RunAsync();
```

## 6. Expected Output

Parts 1, 2, 4 and 5 are exact. The drafts in part 3 depend on the model.

**Common mistakes**

| Mistake | Better |
|---|---|
| Waiting with `Console.ReadLine` in a web server | Checkpoint, end, continue later |
| "No" without a reason | A comment field |
| No rule for silence | Reminder, deputy, safe end |

## 7. Verification

1. Part 2: two questions for five refunds.
2. Part 3: the second draft contains the voucher.
3. Part 4: "prepare runs" appears only once.
4. **Try it.** Let the person answer "no" on Tuesday.
5. **Think.** What must be stored with each decision? (Who, when, what exactly was shown, and the answer.)

**Key takeaways**

- `RequestPort` = a door to a person.
- Ask rarely, show facts, allow corrections.
- Checkpoints make long waiting possible, and silence means no.

Next: [Lab 12 – Implementing Workflow Error Handling](12-Implementing-Workflow-Error-Handling.md)
