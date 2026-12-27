# Lab 03 – Implementing Agent Instructions and Configuration

## 1. Context

Instructions configure how the agent speaks and which facts it must include. The same chat client can create two agents with different instruction sets.

This lab configures a detailed `ConfiguredOrderAgent` and a warehouse agent, asks each about `ORD-1001`, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `AgentConfigurationLab`.

The application must print a non-empty configured answer, a host line with `32.08`, a non-empty warehouse answer, and reject empty input.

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
mkdir C:\LearnPath\Module12\Lab03
cd C:\LearnPath\Module12\Lab03
dotnet new console -n AgentConfigurationLab -f net10.0
cd AgentConfigurationLab
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

IChatClient chat = CreateChatClient();
AIAgent configured = chat.AsAIAgent(
    instructions: "You support Northwind Retail. Always mention the customer Northwind Retail and the ORD-1001 total 32.08. Copy 32.08 exactly. SKU-TEA is 12.50. SKU-MUG is 7.08.",
    name: "ConfiguredOrderAgent");
AIAgent warehouse = chat.AsAIAgent(
    instructions: "You are a warehouse clerk. Always mention WH-NORTH when asked where ORD-1001 was packed. Reply in one sentence.",
    name: "WarehouseAgent");

Console.WriteLine("Instructions: Northwind Retail 32.08");
Console.WriteLine("Instructions: WH-NORTH");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

await AskAsync(configured, "Configured", "Summarize ORD-1001.");
await AskAsync(warehouse, "Warehouse", "Where was ORD-1001 packed?");
await AskAsync(configured, "Configured", "   ");

static async Task AskAsync(AIAgent agent, string label, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    AgentResponse response = await agent.RunAsync(question);
    Console.WriteLine($"{label} question: {question}");
    Console.WriteLine($"{label} answer: {response.Text}");
    if (label == "Configured")
    {
        Console.WriteLine("Host configured total: 32.08");
    }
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

The configured answer varies and must be non-empty. The host line must print `Host configured total: 32.08`. The warehouse answer varies and must be non-empty. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm both instruction lines are printed.
2. Confirm the host configured line mentions `32.08`.
3. Confirm the warehouse answer is not empty.
4. Confirm empty input is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
