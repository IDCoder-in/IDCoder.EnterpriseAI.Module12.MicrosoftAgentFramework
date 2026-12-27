# Lab 09 – Implementing Conditional Workflow Routing

## 1. Context

Not every order follows the same path. Conditional routing sends a `HIGH` priority order to manager review and a `STANDARD` order to automatic approval.

This lab routes `ORD-1001` with total `32.08` to `STANDARD`, routes a `HIGH` request for the same order, reports `ORD-MISSING`, and rejects empty input.

## 2. Goal

Create a .NET 10 console application named `ConditionalWorkflowLab`.

The application must print `Route: STANDARD` for `ORD-1001`, `Route: HIGH` for the high-priority request, a missing-order result, and reject empty input.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Create the project

```powershell
mkdir C:\LearnPath\Module12\Lab09
cd C:\LearnPath\Module12\Lab09
dotnet new console -n ConditionalWorkflowLab -f net10.0
cd ConditionalWorkflowLab
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Agents.AI.Workflows;

await RunAsync("ORD-1001");
await RunAsync("ORD-1001 HIGH");
await RunAsync("ORD-MISSING");
await RunAsync("   ");

static async Task RunAsync(string orderId)
{
    if (string.IsNullOrWhiteSpace(orderId))
    {
        Console.WriteLine("Input '': rejected");
        return;
    }

    Console.WriteLine($"Input: {orderId}");
    ClassifyExecutor classify = new();
    HighValueExecutor high = new();
    StandardExecutor standard = new();
    MissingExecutor missing = new();
    WorkflowBuilder builder = new(classify);
    builder.AddSwitch(classify, switchBuilder => switchBuilder
            .AddCase<string>(route => route == "HIGH", high)
            .AddCase<string>(route => route == "STANDARD", standard)
            .WithDefault(missing))
        .WithOutputFrom(high, standard, missing);
    Workflow workflow = builder.Build();

    await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, orderId);
    await foreach (WorkflowEvent evt in run.WatchStreamAsync())
    {
        if (evt is WorkflowOutputEvent output)
        {
            Console.WriteLine($"Result: {output.Data}");
        }
    }
}

[SendsMessage(typeof(string))]
internal sealed class ClassifyExecutor() : Executor<string>("Classify")
{
    public override async ValueTask HandleAsync(string orderId, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        bool highPriority = orderId.Contains("HIGH", StringComparison.OrdinalIgnoreCase);
        string lookupId = highPriority ? "ORD-1001" : orderId.Trim();
        if (!string.Equals(lookupId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("Route: MISSING");
            await context.SendMessageAsync("MISSING", cancellationToken: cancellationToken);
            return;
        }

        decimal total = 32.08m;
        string route = highPriority || total >= 100m ? "HIGH" : "STANDARD";
        Console.WriteLine($"Route: {route}");
        await context.SendMessageAsync(route, cancellationToken: cancellationToken);
    }
}

[YieldsOutput(typeof(string))]
internal sealed class HighValueExecutor() : Executor<string>("High")
{
    public override async ValueTask HandleAsync(string route, IWorkflowContext context, CancellationToken cancellationToken = default)
        => await context.YieldOutputAsync("HIGH path requires manager review for ORD-1001 total 32.08.", cancellationToken);
}

[YieldsOutput(typeof(string))]
internal sealed class StandardExecutor() : Executor<string>("Standard")
{
    public override async ValueTask HandleAsync(string route, IWorkflowContext context, CancellationToken cancellationToken = default)
        => await context.YieldOutputAsync("STANDARD path approved for ORD-1001 total 32.08.", cancellationToken);
}

[YieldsOutput(typeof(string))]
internal sealed class MissingExecutor() : Executor<string>("Missing")
{
    public override async ValueTask HandleAsync(string route, IWorkflowContext context, CancellationToken cancellationToken = default)
        => await context.YieldOutputAsync("Order ORD-MISSING was not found.", cancellationToken);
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

```text
Input: ORD-1001
Route: STANDARD
Result: STANDARD path approved for ORD-1001 total 32.08.
Input: ORD-1001 HIGH
Route: HIGH
Result: HIGH path requires manager review for ORD-1001 total 32.08.
Input: ORD-MISSING
Route: MISSING
Result: Order ORD-MISSING was not found.
Input '': rejected
```

## 7. Verification

1. Confirm `ORD-1001` routes to `STANDARD`.
2. Confirm the standard result contains `ORD-1001` and `32.08`.
3. Confirm `ORD-1001 HIGH` routes to `HIGH`.
4. Confirm `ORD-MISSING` prints the missing-order result.
5. Confirm empty input is rejected.
