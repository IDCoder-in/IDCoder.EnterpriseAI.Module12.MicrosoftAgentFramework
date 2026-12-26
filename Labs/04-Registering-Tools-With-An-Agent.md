# Lab 04 – Registering Tools with an Agent

## 1. Context

Agent Framework agents call C# tools through `AIFunctionFactory`. This lab registers `GetOrderTotal` and asks the agent for `ORD-1001`.

## 2. Goal

Create a .NET 10 console application named `AgentToolsLab`.

The application must print a tool result of `32.08` and a non-empty answer.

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
mkdir C:\LearnPath\Module12\Lab04
cd C:\LearnPath\Module12\Lab04
dotnet new console -n AgentToolsLab -f net10.0
cd AgentToolsLab
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

[Description("Returns the total for a Northwind Retail order.")]
static decimal GetOrderTotal([Description("The order identifier.")] string orderId)
{
    decimal total = string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? 32.08m : 0m;
    Console.WriteLine($"Tool GetOrderTotal returned {total}");
    return total;
}

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "Use GetOrderTotal when asked for an order total. Reply with the total.",
    name: "ToolAgent",
    tools: [AIFunctionFactory.Create(GetOrderTotal)]);
AgentResponse response = await agent.RunAsync("What is the total of ORD-1001?");
Console.WriteLine($"Answer: {response.Text}");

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

The answer varies. The tool line must contain `32.08`. The answer must be non-empty.

## 7. Verification

1. Confirm `GetOrderTotal` returned `32.08`.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
