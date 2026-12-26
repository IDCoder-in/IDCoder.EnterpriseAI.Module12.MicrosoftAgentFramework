# Lab 05 – Implementing Agent Sessions and Conversation Management

## 1. Context

An `AgentSession` keeps conversation state across turns. This lab stores the `ORD-1001` total in the first turn, then asks the same session for that total.

## 2. Goal

Create a .NET 10 console application named `AgentSessionLab`.

The application must print two non-empty answers. The second answer must mention `32.08`.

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
mkdir C:\LearnPath\Module12\Lab05
cd C:\LearnPath\Module12\Lab05
dotnet new console -n AgentSessionLab -f net10.0
cd AgentSessionLab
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
    instructions: "Remember order totals from earlier turns. Reply briefly.",
    name: "SessionAgent");
AgentSession session = await agent.CreateSessionAsync();
AgentResponse first = await agent.RunAsync("The total of ORD-1001 is 32.08.", session);
AgentResponse second = await agent.RunAsync("What total did I just give you?", session);
Console.WriteLine($"First: {first.Text}");
Console.WriteLine($"Second: {second.Text}");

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

The answers vary. Both answers must be non-empty. The second answer must mention `32.08`.

## 7. Verification

1. Confirm both answers are not empty.
2. Confirm the second answer mentions `32.08`.
3. Confirm the same session is reused.
4. Confirm chat uses Groq, OpenAI, or Ollama.
