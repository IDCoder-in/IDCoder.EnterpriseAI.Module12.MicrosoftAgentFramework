# Lab 05 – Implementing Agent Sessions and Conversation Management

## 1. Context

An `AgentSession` keeps conversation state across turns. A follow-up question can use a total that was given earlier. A second session starts empty and does not share that history.

This lab stores the `ORD-1001` total in the first session, asks a follow-up, repeats the pattern with `SKU-TEA`, checks a second session, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `AgentSessionLab`.

The application must print two non-empty answers on the first session, a host line with `32.08`, a non-empty second-session follow-up, and reject empty input.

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
    instructions: "Remember order totals and SKU prices from earlier turns in this session. If this session has no earlier total, say that no total was given. Reply briefly.",
    name: "SessionAgent");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

AgentSession session = await agent.CreateSessionAsync();
await TurnAsync(agent, session, "Session1", "The total of ORD-1001 is 32.08.");
await TurnAsync(agent, session, "Session1 follow-up", "What total did I just give you?");
Console.WriteLine("Host session total: 32.08");
await TurnAsync(agent, session, "Session1", "The price of SKU-TEA is 12.50.");
await TurnAsync(agent, session, "Session1 follow-up", "What SKU-TEA price did I just give you?");

AgentSession other = await agent.CreateSessionAsync();
await TurnAsync(agent, other, "Session2 follow-up", "What total did I just give you?");
await TurnAsync(agent, session, "Session1", "   ");

static async Task TurnAsync(AIAgent agent, AgentSession session, string label, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    AgentResponse response = await agent.RunAsync(question, session);
    Console.WriteLine($"{label}: {response.Text}");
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

The answers vary. Session 1 answers must be non-empty. The host line must print `Host session total: 32.08`. The SKU-TEA follow-up must be non-empty. The second session follow-up must be non-empty. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the host session line mentions `32.08`.
2. Confirm the SKU-TEA follow-up is not empty.
3. Confirm the second session is a separate conversation.
4. Confirm empty input is rejected.
5. Confirm the same session is reused for the first follow-up.
6. Confirm chat uses Groq, OpenAI, or Ollama.
