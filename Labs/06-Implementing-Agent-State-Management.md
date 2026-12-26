# Lab 06 – Implementing Agent State Management

## 1. Context

Session state stores values the agent or host needs later. This lab writes `ORD-1001` and `32.08` into `StateBag`, then reads them back.

## 2. Goal

Create a .NET 10 console application named `AgentStateLab`.

The application must print the stored order identifier and total.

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
mkdir C:\LearnPath\Module12\Lab06
cd C:\LearnPath\Module12\Lab06
dotnet new console -n AgentStateLab -f net10.0
cd AgentStateLab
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
AIAgent agent = chat.AsAIAgent(instructions: "Reply briefly.", name: "StateAgent");
AgentSession session = await agent.CreateSessionAsync();
session.StateBag.SetValue("orderId", "ORD-1001");
session.StateBag.SetValue("total", "32.08");
Console.WriteLine($"State: {session.StateBag.GetValue<string>("orderId")} {session.StateBag.GetValue<string>("total")}");
AgentResponse response = await agent.RunAsync("Confirm that session state is ready for ORD-1001.", session);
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

The state line must contain `ORD-1001` and `32.08`. The answer varies and must be non-empty.

## 7. Verification

1. Confirm the stored order identifier is `ORD-1001`.
2. Confirm the stored total is `32.08`.
3. Confirm the answer is not empty.
4. Confirm chat uses Groq, OpenAI, or Ollama.
