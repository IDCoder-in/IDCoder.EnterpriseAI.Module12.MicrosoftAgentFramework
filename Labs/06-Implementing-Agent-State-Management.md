# Lab 06 – Implementing Agent State Management

## 1. Context

Session state stores values the agent or host needs later. `StateBag` keeps `ORD-1001` and `32.08` even when the chat reply varies. The host can change that state after packing.

This lab writes order state, changes the warehouse status to `WH-NORTH`, reads a missing key, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `AgentStateLab`.

The application must print the stored order identifier and total, print the changed warehouse state, report a missing key, print a non-empty answer, and reject empty input.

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
AIAgent agent = chat.AsAIAgent(instructions: "Reply briefly. ORD-1001 total is 32.08. Packed at WH-NORTH.", name: "StateAgent");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

AgentSession session = await agent.CreateSessionAsync();
session.StateBag.SetValue("orderId", "ORD-1001");
session.StateBag.SetValue("total", "32.08");
session.StateBag.SetValue("status", "RECEIVED");
Console.WriteLine($"State: {session.StateBag.GetValue<string>("orderId")} {session.StateBag.GetValue<string>("total")} {session.StateBag.GetValue<string>("status")}");

session.StateBag.SetValue("status", "PACKED");
session.StateBag.SetValue("warehouse", "WH-NORTH");
Console.WriteLine($"State changed: {session.StateBag.GetValue<string>("orderId")} {session.StateBag.GetValue<string>("status")} {session.StateBag.GetValue<string>("warehouse")}");

string? missing = session.StateBag.GetValue<string>("priority");
Console.WriteLine($"Missing key priority: {(string.IsNullOrWhiteSpace(missing) ? "none" : missing)}");

await AskAsync(agent, session, "Confirm that session state is ready for ORD-1001.");
await AskAsync(agent, session, "Confirm the packed warehouse for ORD-1001.");
await AskAsync(agent, session, "   ");

static async Task AskAsync(AIAgent agent, AgentSession session, string question)
{
    if (string.IsNullOrWhiteSpace(question))
    {
        Console.WriteLine("Question '': rejected");
        return;
    }

    AgentResponse response = await agent.RunAsync(question, session);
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

The first state line must contain `ORD-1001`, `32.08`, and `RECEIVED`. The changed state line must contain `PACKED` and `WH-NORTH`. The missing key line must contain `none`. Answers vary and must be non-empty. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the stored order identifier is `ORD-1001`.
2. Confirm the stored total is `32.08`.
3. Confirm the state change prints `PACKED` and `WH-NORTH`.
4. Confirm the missing key is reported.
5. Confirm both answers are not empty.
6. Confirm empty input is rejected.
7. Confirm chat uses Groq, OpenAI, or Ollama.
