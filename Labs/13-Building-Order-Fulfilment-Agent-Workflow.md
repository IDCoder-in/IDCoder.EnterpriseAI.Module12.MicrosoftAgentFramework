# Lab 13 – Building an Order Fulfilment Agent Workflow

## 1. Context

Order fulfilment needs lookup, warehouse confirmation, and a final packing reply. This lab runs those three agents in sequence for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `OrderFulfilmentWorkflow`.

The application must print replies from `lookup`, `warehouse`, and `fulfilment`. The fulfilment reply must mention `ORD-1001` or `32.08`.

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
mkdir C:\LearnPath\Module12\Lab13
cd C:\LearnPath\Module12\Lab13
dotnet new console -n OrderFulfilmentWorkflow -f net10.0
cd OrderFulfilmentWorkflow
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
AIAgent lookup = chat.AsAIAgent("Reply with ORD-1001 total 32.08.", name: "lookup");
AIAgent warehouse = chat.AsAIAgent("Confirm warehouse WH-NORTH for the previous order.", name: "warehouse");
AIAgent fulfilment = chat.AsAIAgent("Write one fulfilment sentence for ORD-1001. Include 32.08 and WH-NORTH.", name: "fulfilment");
Workflow workflow = AgentWorkflowBuilder.BuildSequential("order-fulfilment", lookup, warehouse, fulfilment);

await using StreamingRun run = await InProcessExecution.RunStreamingAsync(
    workflow,
    new List<ChatMessage> { new(ChatRole.User, "Fulfil ORD-1001") });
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

The replies vary. The output must include `lookup`, `warehouse`, and `fulfilment`. The fulfilment reply must mention `ORD-1001` or `32.08`.

## 7. Verification

1. Confirm all three agents produced output.
2. Confirm the fulfilment reply mentions `ORD-1001` or `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
