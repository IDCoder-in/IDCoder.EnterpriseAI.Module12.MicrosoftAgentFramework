# Lab 07 – Creating Sequential Agent Workflows

## 1. Context

A sequential workflow runs agents in order. This lab looks up `ORD-1001`, then confirms the total.

## 2. Goal

Create a .NET 10 console application named `SequentialWorkflowLab`.

The application must print replies from `lookup` and `confirm`. The confirm reply must mention `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module12\Lab07
cd C:\LearnPath\Module12\Lab07
dotnet new console -n SequentialWorkflowLab -f net10.0
cd SequentialWorkflowLab
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

IChatClient chat = CreateChatClient();
AIAgent lookup = chat.AsAIAgent("Reply with ORD-1001 total 32.08 only.", name: "lookup");
AIAgent confirm = chat.AsAIAgent("Confirm the previous total in one sentence. Include 32.08.", name: "confirm");
Workflow workflow = AgentWorkflowBuilder.BuildSequential("order-confirm", lookup, confirm);

await using StreamingRun run = await InProcessExecution.RunStreamingAsync(
    workflow,
    new List<ChatMessage> { new(ChatRole.User, "Confirm ORD-1001") });
await run.TrySendMessageAsync(new TurnToken(emitEvents: true));
await foreach (WorkflowEvent evt in run.WatchStreamAsync())
{
    if (evt is WorkflowOutputEvent output && output.Is(out List<ChatMessage>? messages))
    {
        foreach (ChatMessage message in messages)
        {
            Console.WriteLine($"{message.AuthorName}: {message.Text}");
        }
    }
}

static IChatClient CreateChatClient()
{
    string? groqKey = Environment.GetEnvironmentVariable("GROQ_API_KEY");
    if (!string.IsNullOrWhiteSpace(groqKey))
    {
        return new ChatClient(
            model: "openai/gpt-oss-20b",
            credential: new ApiKeyCredential(groqKey),
            options: new OpenAIClientOptions { Endpoint = new Uri("https://api.groq.com/openai/v1") })
            .AsIChatClient();
    }

    string? openAiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY");
    if (!string.IsNullOrWhiteSpace(openAiKey))
    {
        return new ChatClient("gpt-4.1-mini", openAiKey).AsIChatClient();
    }

    return new ChatClient(
        model: "llama3.2:1b",
        credential: new ApiKeyCredential("ollama"),
        options: new OpenAIClientOptions { Endpoint = new Uri("http://localhost:11434/v1") })
        .AsIChatClient();
}
```

### Step 3 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

The replies vary. The output must include `lookup` and `confirm`. The confirm reply must mention `32.08`.

## 7. Verification

1. Confirm both agents produced output.
2. Confirm the confirm reply mentions `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
