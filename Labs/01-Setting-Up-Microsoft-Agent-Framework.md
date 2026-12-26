# Lab 01 – Setting Up Microsoft Agent Framework

## 1. Context

Microsoft Agent Framework builds agents on `IChatClient`. This lab adds the framework packages and confirms that an agent can be created from Groq, OpenAI, or Ollama.

## 2. Goal

Create a .NET 10 console application named `AgentFrameworkSetup`.

The application must print the loaded framework assembly name and a non-empty agent answer.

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
using System.Reflection;
using Microsoft.Agents.AI;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

Console.WriteLine($"Framework: {typeof(ChatClientAgent).Assembly.GetName().Name}");

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "You are a Northwind order assistant. Reply with the ORD-1001 total 32.08.",
    name: "SetupAgent");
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

The framework line must contain `Microsoft.Agents.AI`. The answer varies and must be non-empty.

## 7. Verification

1. Confirm the framework assembly is printed.
2. Confirm the answer is not empty.
3. Confirm chat uses Groq, OpenAI, or Ollama.
