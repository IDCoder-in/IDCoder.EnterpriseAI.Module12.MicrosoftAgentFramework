# Lab 03 – Implementing Agent Instructions and Configuration

## 1. Context

Instructions configure how the agent speaks and what it must include. This lab configures `OrderAgent` to always mention `Northwind Retail` and `32.08`.

## 2. Goal

Create a .NET 10 console application named `AgentConfigurationLab`.

The application must print a non-empty answer that mentions `32.08`.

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
AIAgent agent = chat.AsAIAgent(
    instructions: "You support Northwind Retail. Always mention the customer Northwind Retail and the ORD-1001 total 32.08.",
    name: "ConfiguredOrderAgent");
Console.WriteLine("Instructions: Northwind Retail 32.08");
AgentResponse response = await agent.RunAsync("Summarize ORD-1001.");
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

The answer varies. The answer must mention `32.08`.

## 7. Verification

1. Confirm the instructions line is printed.
2. Confirm the answer mentions `32.08`.
3. Confirm chat uses Groq, OpenAI, or Ollama.
