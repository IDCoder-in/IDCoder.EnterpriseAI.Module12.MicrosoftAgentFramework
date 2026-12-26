# Lab 09 – Implementing Conditional Workflow Routing

## 1. Context

Not every order follows the same path. Conditional routing sends a high-value order to one executor and a standard order to another.

This lab routes `ORD-1001` with total `32.08` to the standard path.

## 2. Goal

Create a .NET 10 console application named `ConditionalWorkflowLab`.

The application must print `Route: STANDARD` and a standard-path result for `ORD-1001`.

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

ClassifyExecutor classify = new();
HighValueExecutor high = new();
StandardExecutor standard = new();
WorkflowBuilder builder = new(classify);
builder.AddSwitch(classify, switchBuilder => switchBuilder
        .AddCase<string>(route => route == "HIGH", high)
        .WithDefault(standard))
    .WithOutputFrom(high, standard);
Workflow workflow = builder.Build();

await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, "ORD-1001");
await foreach (WorkflowEvent evt in run.WatchStreamAsync())
{
    if (evt is WorkflowOutputEvent output)
    {
        Console.WriteLine($"Result: {output.Data}");
    }
}

[SendsMessage(typeof(string))]
internal sealed class ClassifyExecutor() : Executor<string>("Classify")
{
    public override async ValueTask HandleAsync(string orderId, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        decimal total = orderId == "ORD-1001" ? 32.08m : 0m;
        string route = total >= 100m ? "HIGH" : "STANDARD";
        Console.WriteLine($"Route: {route}");
        await context.SendMessageAsync(route, cancellationToken: cancellationToken);
    }
}

[YieldsOutput(typeof(string))]
internal sealed class HighValueExecutor() : Executor<string>("High")
{
    public override async ValueTask HandleAsync(string route, IWorkflowContext context, CancellationToken cancellationToken = default)
        => await context.YieldOutputAsync("HIGH path requires manager review.", cancellationToken);
}

[YieldsOutput(typeof(string))]
internal sealed class StandardExecutor() : Executor<string>("Standard")
{
    public override async ValueTask HandleAsync(string route, IWorkflowContext context, CancellationToken cancellationToken = default)
        => await context.YieldOutputAsync("STANDARD path approved for ORD-1001 total 32.08.", cancellationToken);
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
Route: STANDARD
Result: STANDARD path approved for ORD-1001 total 32.08.
```

## 7. Verification

1. Confirm the route is `STANDARD`.
2. Confirm the result contains `ORD-1001` and `32.08`.
3. Confirm the high-value path did not run.
