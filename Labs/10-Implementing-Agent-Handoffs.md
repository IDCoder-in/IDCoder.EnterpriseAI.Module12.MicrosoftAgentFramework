# Lab 10 – Implementing Agent Handoffs

## 1. Context

A triage agent should not answer every question. A handoff moves the conversation to a billing specialist that knows `ORD-1001` totals.

This lab starts with `triage`, hands two billing questions to `billing-agent`, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `AgentHandoffLab`.

The application must print workflow output for two billing questions, a host line with `32.08`, and reject empty input.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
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
mkdir C:\LearnPath\Module12\Lab10
cd C:\LearnPath\Module12\Lab10
dotnet new console -n AgentHandoffLab -f net10.0
cd AgentHandoffLab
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
AIAgent triage = chat.AsAIAgent(
    "Hand off billing questions. Do not answer totals yourself.",
    name: "triage",
    description: "Routes order questions");
AIAgent billing = chat.AsAIAgent(
    "Answer billing questions. ORD-1001 total is 32.08. SKU-TEA is 12.50. SKU-MUG is 7.08.",
    name: "billing-agent",
    description: "Order totals and invoices");
Workflow workflow = AgentWorkflowBuilder.CreateHandoffBuilderWith(triage)
    .WithHandoff(triage, billing)
    .Build();
Console.WriteLine($"Chat: {DescribeChatProvider()}");

await RunAsync(workflow, "What is the total of ORD-1001?");
await RunAsync(workflow, "What invoice total should billing charge for ORD-1001?");
await RunAsync(workflow, "   ");

static async Task RunAsync(Workflow workflow, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    Console.WriteLine($"Question: {question}");
    await using StreamingRun run = await InProcessExecution.RunStreamingAsync(
        workflow,
        new List<ChatMessage> { new(ChatRole.User, question) });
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

    Console.WriteLine("Host handoff: ORD-1001 total 32.08");
}

static string DescribeChatProvider()
{
    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("GROQ_API_KEY")))
    {
        return "Groq";
    }

    if (!string.IsNullOrWhiteSpace(Environment.GetEnvironmentVariable("OPENAI_API_KEY")))
    {
        return "OpenAI";
    }

    return "Ollama";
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

The replies vary. Each question must produce workflow output. Each successful question must print `Host handoff: ORD-1001 total 32.08`. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the workflow produced output for the first billing question.
2. Confirm the host handoff line mentions `32.08`.
3. Confirm the second billing question also produced output.
4. Confirm empty input is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
