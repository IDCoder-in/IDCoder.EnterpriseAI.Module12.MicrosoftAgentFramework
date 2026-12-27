# Lab 12 – Implementing Workflow Error Handling

## 1. Context

A workflow step can fail. The host must catch `WorkflowErrorEvent` and report the failure without crashing silently.

This lab looks up `ORD-1001` successfully, then runs `ORD-MISSING` and prints the workflow error. Empty input is rejected.

## 2. Goal

Create a .NET 10 console application named `WorkflowErrorLab`.

The application must print a successful lookup for `ORD-1001`, a workflow error that mentions `ORD-MISSING`, and reject empty input.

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
mkdir C:\LearnPath\Module12\Lab12
cd C:\LearnPath\Module12\Lab12
dotnet new console -n WorkflowErrorLab -f net10.0
cd WorkflowErrorLab
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Agents.AI.Workflows;

await RunAsync("ORD-1001");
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
    LookupExecutor lookup = new();
    Workflow workflow = new WorkflowBuilder(lookup)
        .WithOutputFrom(lookup)
        .Build();

    await using StreamingRun run = await InProcessExecution.RunStreamingAsync(workflow, orderId);
    await foreach (WorkflowEvent evt in run.WatchStreamAsync())
    {
        switch (evt)
        {
            case WorkflowOutputEvent output:
                Console.WriteLine($"Output: {output.Data}");
                break;
            case WorkflowErrorEvent error:
                Console.WriteLine($"WorkflowError: {error.Exception?.GetBaseException().Message}");
                break;
        }
    }
}

[YieldsOutput(typeof(string))]
internal sealed class LookupExecutor() : Executor<string>("Lookup")
{
    public override async ValueTask HandleAsync(string orderId, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        if (!string.Equals(orderId, "ORD-1001", StringComparison.OrdinalIgnoreCase))
        {
            throw new InvalidOperationException($"Order {orderId} was not found.");
        }

        await context.YieldOutputAsync("ORD-1001 total 32.08 WH-NORTH", cancellationToken);
    }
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

The success path must print:

```text
Input: ORD-1001
Output: ORD-1001 total 32.08 WH-NORTH
```

The error text varies. The application must print a `WorkflowError:` line that mentions `ORD-MISSING`. Empty input must print:

```text
Input '': rejected
```

## 7. Verification

1. Confirm `ORD-1001` produces a successful output with `32.08`.
2. Confirm the missing order produces a workflow error.
3. Confirm the error mentions `ORD-MISSING`.
4. Confirm the application handles the error event.
5. Confirm empty input is rejected.
