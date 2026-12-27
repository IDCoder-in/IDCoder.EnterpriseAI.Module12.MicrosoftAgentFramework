# Lab 02 – Creating Your First Agent

## 1. Context

`AsAIAgent` turns a chat client into an agent with a name, instructions, and `RunAsync`. The host can reuse that agent for more than one Northwind question.

This lab creates `OrderAgent`, asks for the `ORD-1001` total and the `SKU-MUG` price, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `FirstFrameworkAgent`.

The application must print the agent name, a non-empty answer about `ORD-1001`, a non-empty answer about `SKU-MUG`, and reject empty input.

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
mkdir C:\LearnPath\Module12\Lab02
cd C:\LearnPath\Module12\Lab02
dotnet new console -n FirstFrameworkAgent -f net10.0
cd FirstFrameworkAgent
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
    instructions: "You are a Northwind order agent. Include 32.08 when asked about ORD-1001. Include 7.08 when asked about SKU-MUG. Packed at WH-NORTH.",
    name: "OrderAgent");
Console.WriteLine($"Agent: {agent.Name}");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

await AskAsync(agent, "What is the total of ORD-1001?");
await AskAsync(agent, "What is the price of SKU-MUG?");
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

The agent line must contain `OrderAgent`. Both answers vary and must be non-empty. Empty input must print:

```text
Question '': rejected
```

## 7. Verification

1. Confirm the agent name is `OrderAgent`.
2. Confirm the `ORD-1001` answer is not empty.
3. Confirm the `SKU-MUG` answer is not empty.
4. Confirm empty input is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
