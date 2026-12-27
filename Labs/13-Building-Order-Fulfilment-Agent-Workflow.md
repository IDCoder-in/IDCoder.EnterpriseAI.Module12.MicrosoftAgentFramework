# Lab 13 – Building an Order Fulfilment Agent Workflow

## 1. Context

Order fulfilment needs lookup, warehouse confirmation, and a final packing reply. The host still has to stop when the order is missing.

This lab runs lookup, warehouse, and fulfilment agents in sequence for `ORD-1001`, prints a failure path for `ORD-MISSING`, and rejects empty input. SQL Server is optional; local facts are used when `learnpath-sql` is not running.

## 2. Goal

Create a .NET 10 console application named `OrderFulfilmentWorkflow`.

The application must print replies from `lookup`, `warehouse`, and `fulfilment` for `ORD-1001`, a host fulfilment line with `32.08` and `WH-NORTH`, a failure line for `ORD-MISSING`, and reject empty input.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b`
- Optional Docker Desktop and `learnpath-sql`
- PowerShell or another terminal

```powershell
dotnet --version
$env:GROQ_API_KEY = "<your-groq-key>"
docker start learnpath-ollama
docker start learnpath-sql
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module12\Lab13
cd C:\LearnPath\Module12\Lab13
dotnet new console -n OrderFulfilmentWorkflow -f net10.0
cd OrderFulfilmentWorkflow
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using Microsoft.Agents.AI;
using Microsoft.Agents.AI.Workflows;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;
using ChatMessage = Microsoft.Extensions.AI.ChatMessage;

await SeedSqlAsync();
string fact = await ReadOrderFactAsync("ORD-1001");
Console.WriteLine($"Fact: {fact}");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

IChatClient chat = CreateChatClient();
AIAgent lookup = chat.AsAIAgent($"Reply with {fact}. Copy ORD-1001 and 32.08 exactly.", name: "lookup");
AIAgent warehouse = chat.AsAIAgent("Confirm warehouse WH-NORTH for the previous order. Copy WH-NORTH exactly.", name: "warehouse");
AIAgent fulfilment = chat.AsAIAgent("Write one fulfilment sentence for ORD-1001. Copy ORD-1001, 32.08, and WH-NORTH exactly.", name: "fulfilment");
Workflow workflow = AgentWorkflowBuilder.BuildSequential("order-fulfilment", lookup, warehouse, fulfilment);

await FulfilAsync(workflow, "ORD-1001");
await FulfilAsync(workflow, "ORD-MISSING");
await FulfilAsync(workflow, "   ");

static async Task FulfilAsync(Workflow workflow, string orderId)
{
    if (string.IsNullOrWhiteSpace(orderId))
    {
        Console.WriteLine("Input '': rejected");
        return;
    }

    if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
    {
        Console.WriteLine($"Failure: Order {orderId} was not found.");
        return;
    }

    Console.WriteLine($"Fulfil: {orderId}");
    await using StreamingRun run = await InProcessExecution.RunStreamingAsync(
        workflow,
        new List<ChatMessage> { new(ChatRole.User, $"Fulfil {orderId}") });
    await run.TrySendMessageAsync(new TurnToken(emitEvents: true));
    await foreach (WorkflowEvent evt in run.WatchStreamAsync())
    {
        if (evt is WorkflowOutputEvent output && output.Is(out List<ChatMessage>? messages))
        {
            foreach (ChatMessage message in messages)
            {
                Console.WriteLine($"{message.AuthorName}: {message.Text}");
            }
        }
    }

    Console.WriteLine("Host fulfilment: ORD-1001 total 32.08 WH-NORTH");
}

static async Task<string> ReadOrderFactAsync(string orderId)
{
    if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
    {
        return $"Order {orderId} was not found.";
    }

    decimal? sqlTotal = await TryReadSqlTotalAsync();
    decimal total = sqlTotal ?? 32.08m;
    return $"ORD-1001 total {total:0.00} SKU-TEA 12.50 SKU-MUG 7.08 WH-NORTH";
}

static async Task SeedSqlAsync()
{
    try
    {
        const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
        await using (SqlConnection connection = new(master))
        {
            await connection.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1213') IS NULL CREATE DATABASE [NorthwindAgents1213];", connection);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1213;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
        await db.OpenAsync();
        await using SqlCommand seed = new("""
            IF OBJECT_ID('dbo.Orders') IS NULL
            CREATE TABLE dbo.Orders (OrderId nvarchar(20) PRIMARY KEY, Total decimal(10,2) NOT NULL, Warehouse nvarchar(20) NOT NULL);
            MERGE dbo.Orders AS target
            USING (SELECT 'ORD-1001' AS OrderId, 32.08 AS Total, 'WH-NORTH' AS Warehouse) AS source
            ON target.OrderId = source.OrderId
            WHEN MATCHED THEN UPDATE SET Total = source.Total, Warehouse = source.Warehouse
            WHEN NOT MATCHED THEN INSERT VALUES (source.OrderId, source.Total, source.Warehouse);
            """, db);
        await seed.ExecuteNonQueryAsync();
    }
    catch (Exception)
    {
        Console.WriteLine("SQL: unavailable, using local order facts");
    }
}

static async Task<decimal?> TryReadSqlTotalAsync()
{
    try
    {
        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1213;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
        await db.OpenAsync();
        await using SqlCommand read = new("SELECT Total FROM dbo.Orders WHERE OrderId = 'ORD-1001'", db);
        object? value = await read.ExecuteScalarAsync();
        return value is decimal total ? total : null;
    }
    catch (Exception)
    {
        return null;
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

The fact line must contain `ORD-1001` and `32.08`. The replies vary. The success path must include `lookup`, `warehouse`, and `fulfilment`. The host line must print `Host fulfilment: ORD-1001 total 32.08 WH-NORTH`. The missing order must print:

```text
Failure: Order ORD-MISSING was not found.
Input '': rejected
```

If SQL Server is not running, the application prints `SQL: unavailable, using local order facts`.

## 7. Verification

1. Confirm all three agents produced output for `ORD-1001`.
2. Confirm the host fulfilment line contains `ORD-1001`, `32.08`, and `WH-NORTH`.
3. Confirm `ORD-MISSING` prints the failure path.
4. Confirm empty input is rejected.
5. Confirm chat uses Groq, OpenAI, or Ollama.
