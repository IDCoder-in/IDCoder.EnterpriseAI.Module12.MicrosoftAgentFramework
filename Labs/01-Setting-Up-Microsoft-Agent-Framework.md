# Lab 01 – Setting Up Microsoft Agent Framework

## 1. Context

Microsoft Agent Framework builds agents on `IChatClient`. `AsAIAgent` wraps that client so a console host can run a named agent with `RunAsync`.

This lab loads the framework, prints the chat provider, asks two Northwind questions, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `AgentFrameworkSetup`.

The application must print the loaded framework assembly name, a non-empty answer for `ORD-1001`, a non-empty answer for `SKU-TEA`, and reject empty input.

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
mkdir C:\LearnPath\Module12\Lab01
cd C:\LearnPath\Module12\Lab01
dotnet new console -n AgentFrameworkSetup -f net10.0
cd AgentFrameworkSetup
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

Console.WriteLine($"Framework: {typeof(ChatClientAgent).Assembly.GetName().Name}");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "You are a Northwind order assistant. ORD-1001 total is 32.08. SKU-TEA is 12.50. SKU-MUG is 7.08. Packed at WH-NORTH. Reply briefly and copy those facts.",
    name: "SetupAgent");

await AskAsync(agent, "What is the total of ORD-1001?");
await AskAsync(agent, "What is the price of SKU-TEA?");
await AskAsync(agent, "   ");

static async Task AskAsync(AIAgent agent, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    AgentResponse response = await agent.RunAsync(question);
    Console.WriteLine($"Question: {question}");
    Console.WriteLine($"Answer: {response.Text}");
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

The framework line must contain `Microsoft.Agents.AI`. The chat line must be `Groq`, `OpenAI`, or `Ollama`. Both answers vary and must be non-empty. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the framework assembly is printed.
2. Confirm the chat provider is Groq, OpenAI, or Ollama.
3. Confirm the `ORD-1001` answer is not empty.
4. Confirm the `SKU-TEA` answer is not empty.
5. Confirm empty input is rejected.
