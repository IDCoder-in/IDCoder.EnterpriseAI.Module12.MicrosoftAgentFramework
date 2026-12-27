# Lab 04 – Registering Tools with an Agent

## 1. Context

Agent Framework agents call C# tools through `AIFunctionFactory`. Tools keep totals and prices in code so the model does not invent `32.08` or `12.50`.

This lab registers `GetOrderTotal` and `GetSkuPrice`, looks up `ORD-1001`, `SKU-TEA`, and `SKU-MUG`, reports `ORD-MISSING`, and rejects empty input. SQL Server is optional; local facts are used when `learnpath-sql` is not running.

## 2. Goal

Create a .NET 10 console application named `AgentToolsLab`.

The application must print a tool result of `32.08`, SKU prices `12.50` and `7.08`, a missing-order tool result, a non-empty agent answer, and reject empty input.

## 3. Prerequisites

- .NET 10 SDK
- A Groq API key, an OpenAI API key, or Ollama with `llama3.2:1b` and tool calling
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
mkdir C:\LearnPath\Module12\Lab04
cd C:\LearnPath\Module12\Lab04
dotnet new console -n AgentToolsLab -f net10.0
cd AgentToolsLab
dotnet add package Microsoft.Agents.AI --version 1.29.0
dotnet add package Microsoft.Agents.AI.OpenAI --version 1.29.0
dotnet add package Microsoft.Extensions.AI --version 11.1.0
dotnet add package Microsoft.Extensions.AI.OpenAI --version 11.1.0
dotnet add package Microsoft.Data.SqlClient --version 6.1.8
```

### Step 2 – Replace Program.cs

```csharp
using System.ClientModel;
using System.ComponentModel;
using Microsoft.Agents.AI;
using Microsoft.Data.SqlClient;
using Microsoft.Extensions.AI;
using OpenAI;
using OpenAI.Chat;

await SeedSqlAsync();
decimal knownTotal = await TryReadSqlTotalAsync() ?? 32.08m;
Console.WriteLine($"Facts: {(await TryReadSqlTotalAsync() is null ? "local ORD-1001 32.08 WH-NORTH" : "SQL ORD-1001")}");
Console.WriteLine($"Host GetOrderTotal ORD-1001: {GetOrderTotal("ORD-1001")}");
Console.WriteLine($"Host GetSkuPrice SKU-TEA: {GetSkuPrice("SKU-TEA")}");
Console.WriteLine($"Host GetSkuPrice SKU-MUG: {GetSkuPrice("SKU-MUG")}");
Console.WriteLine($"Host GetOrderTotal ORD-MISSING: {GetOrderTotal("ORD-MISSING")}");
Console.WriteLine($"Chat: {DescribeChatProvider()}");

IChatClient chat = CreateChatClient();
AIAgent agent = chat.AsAIAgent(
    instructions: "Use GetOrderTotal when asked for an order total. Use GetSkuPrice when asked for a SKU price. Reply with the number.",
    name: "ToolAgent",
    tools: [AIFunctionFactory.Create(GetOrderTotal), AIFunctionFactory.Create(GetSkuPrice)]);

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

[Description("Returns the total for a Northwind Retail order.")]
decimal GetOrderTotal([Description("The order identifier.")] string orderId)
{
    decimal total = string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase) ? knownTotal : 0m;
    Console.WriteLine($"Tool GetOrderTotal returned {total}");
    return total;
}

[Description("Returns the unit price for a Northwind SKU.")]
static decimal GetSkuPrice([Description("The SKU identifier.")] string sku)
{
    decimal price = sku.ToUpperInvariant() switch
    {
        "SKU-TEA" => 12.50m,
        "SKU-MUG" => 7.08m,
        _ => 0m
    };
    Console.WriteLine($"Tool GetSkuPrice returned {price}");
    return price;
}

static async Task SeedSqlAsync()
{
    try
    {
        const string master = "Server=localhost,1433;Database=master;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True";
        await using (SqlConnection connection = new(master))
        {
            await connection.OpenAsync();
            await using SqlCommand createDb = new("IF DB_ID('NorthwindAgents1204') IS NULL CREATE DATABASE [NorthwindAgents1204];", connection);
            await createDb.ExecuteNonQueryAsync();
        }

        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1204;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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
        await using SqlConnection db = new("Server=localhost,1433;Database=NorthwindAgents1204;User Id=sa;Password=LearnPath!2026;TrustServerCertificate=True");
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

The host lines must contain `32.08`, `12.50`, `7.08`, and `0` for `ORD-MISSING`. The agent answers vary and must be non-empty. Empty input must print:

```text
Question '': rejected
```

If SQL Server is not running, the application prints `SQL: unavailable, using local order facts` and still uses `32.08`.

## 7. Verification

1. Confirm `GetOrderTotal` returned `32.08` for `ORD-1001`.
2. Confirm `GetSkuPrice` returned `12.50` and `7.08`.
3. Confirm `ORD-MISSING` returned `0`.
4. Confirm both agent answers are not empty.
5. Confirm empty input is rejected.
6. Confirm chat uses Groq, OpenAI, or Ollama.
