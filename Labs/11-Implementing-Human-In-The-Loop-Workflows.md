# Lab 11 – Implementing Human-in-the-Loop Workflows

## 1. Context

A refund must pause for a person. A `RequestPort` waits until the host sends an approval response. The same workflow can complete or stop depending on that decision.

This lab prints both an approved refund and a rejected refund for `ORD-1001` in one run. The host supplies the decisions, so the lab does not wait for interactive stdin. Empty input is rejected.

## 2. Goal

Create a .NET 10 console application named `HumanInTheLoopLab`.

The application must print the approval request, a completed refund for `ORD-1001`, a rejected refund, and reject empty input.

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
mkdir C:\LearnPath\Module12\Lab11
cd C:\LearnPath\Module12\Lab11
dotnet new console -n HumanInTheLoopLab -f net10.0
cd HumanInTheLoopLab
dotnet add package Microsoft.Agents.AI.Workflows --version 1.29.0
```

### Step 2 – Replace Program.cs

```csharp
using Microsoft.Agents.AI.Workflows;

await RunRefundAsync("Approve refund for ORD-1001?", approved: true);
await RunRefundAsync("Approve refund for ORD-1001?", approved: false);
await RunRefundAsync("   ", approved: true);

static async Task RunRefundAsync(string promptText, bool approved)
{
    if (string.IsNullOrWhiteSpace(promptText))
    {
        Console.WriteLine("Input '': rejected");
        return;
    }

    RequestPort approvalPort = RequestPort.Create<string, bool>("ApproveRefund");
    RefundExecutor refundExecutor = new();
    Workflow workflow = new WorkflowBuilder(approvalPort)
        .AddEdge(approvalPort, refundExecutor)
        .WithOutputFrom(refundExecutor)
        .Build();

    await using StreamingRun handle = await InProcessExecution.RunStreamingAsync(workflow, promptText);
    await foreach (WorkflowEvent evt in handle.WatchStreamAsync())
    {
        switch (evt)
        {
            case RequestInfoEvent requestEvt:
                ExternalRequest request = requestEvt.Request;
                string prompt = request.IsDataOfType<string>() ? request.Data.As<string>()! : request.Data?.ToString() ?? "";
                Console.WriteLine($"Request: {prompt}");
                Console.WriteLine(approved ? "Human: approved" : "Human: rejected");
                await handle.SendResponseAsync(request.CreateResponse(approved));
                break;
            case WorkflowOutputEvent outputEvt:
                Console.WriteLine($"Output: {outputEvt.Data}");
                return;
        }
    }
}

[YieldsOutput(typeof(string))]
internal sealed class RefundExecutor() : Executor<bool>("Refund")
{
    public override async ValueTask HandleAsync(bool approved, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        string result = approved ? "Refund approved for ORD-1001 total 32.08." : "Refund rejected for ORD-1001.";
        await context.YieldOutputAsync(result, cancellationToken);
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

```text
Request: Approve refund for ORD-1001?
Human: approved
Output: Refund approved for ORD-1001 total 32.08.
Request: Approve refund for ORD-1001?
Human: rejected
Output: Refund rejected for ORD-1001.
Input '': rejected
```

## 7. Verification

1. Confirm the workflow paused for a request.
2. Confirm the approved path contains `ORD-1001` and `32.08`.
3. Confirm the rejected path prints `Refund rejected for ORD-1001.`
4. Confirm both outcomes print in one run without typing a decision.
5. Confirm empty input is rejected.
