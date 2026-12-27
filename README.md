# Module 12 – Microsoft Agent Framework

This module builds Microsoft Agent Framework agents for Northwind order fulfilment. Warehouse and billing staff look up `ORD-1001` (total `32.08`, `SKU-TEA` `12.50`, `SKU-MUG` `7.08`, packed at `WH-NORTH`), route `HIGH` and `STANDARD` work, hand billing questions to a specialist, pause refunds for a person, and recover when `ORD-MISSING` fails.

Labs use `AsAIAgent`, `RunAsync`, sessions, `StateBag`, sequential and concurrent workflows, executors, handoffs, `RequestPort`, and `WorkflowErrorEvent`. Each lab prints more than one variation and includes corner cases such as empty input, a second order question, a session follow-up, a state change, both `HIGH` and `STANDARD` routes, approved and rejected human decisions, and a missing-order failure.

## Learning objectives

- Set up Microsoft Agent Framework on `IChatClient` in a .NET 10 project.
- Create an agent, configure instructions, and register C# tools.
- Keep conversation in an `AgentSession` and store host values in `StateBag`.
- Compose sequential, parallel, and conditional workflows.
- Hand work from a triage agent to a specialist.
- Pause a workflow for human approval and print both approved and rejected outcomes.
- Catch `WorkflowErrorEvent` when `ORD-MISSING` fails.
- Build an order fulfilment workflow that succeeds for `ORD-1001` and fails for `ORD-MISSING`.

## Prerequisites

- AI agent fundamentals from Module 11.
- ASP.NET Core and dependency injection experience.
- Docker Desktop running for Ollama chat labs and optional SQL Server order facts.

## Required software and technology

- .NET 10 SDK
- Git
- Docker Desktop
- Microsoft Agent Framework packages:
  - `Microsoft.Agents.AI` 1.29.0
  - `Microsoft.Agents.AI.OpenAI` 1.29.0
  - `Microsoft.Agents.AI.Workflows` 1.29.0
  - `Microsoft.Extensions.AI` 11.1.0
  - `Microsoft.Extensions.AI.OpenAI` 11.1.0
- Chat model fallback: Groq when `GROQ_API_KEY` is set, otherwise OpenAI when `OPENAI_API_KEY` is set, otherwise Ollama `llama3.2:1b`
- Ollama container `learnpath-ollama` for local chat
- Optional SQL Server container `learnpath-sql` (`sa` / `LearnPath!2026`, `TrustServerCertificate=True`) for live order facts. Labs fall back to in-memory Northwind facts when SQL Server is not running.

Start local services before a chat lab:

```powershell
docker start learnpath-ollama
docker start learnpath-sql
$env:GROQ_API_KEY = "<your-groq-key>"
```

`docker start` works only after the container already exists. Never write a real API key into source or lab files.

## Labs

1. [Setting Up Microsoft Agent Framework](Labs/01-Setting-Up-Microsoft-Agent-Framework.md) — framework assembly, two order questions, empty input rejected.
2. [Creating Your First Agent](Labs/02-Creating-First-Agent.md) — `OrderAgent` answers `ORD-1001` and `SKU-MUG`, empty input rejected.
3. [Implementing Agent Instructions and Configuration](Labs/03-Implementing-Agent-Instructions-And-Configuration.md) — two instruction sets, `32.08` required, empty input rejected.
4. [Registering Tools with an Agent](Labs/04-Registering-Tools-With-An-Agent.md) — `GetOrderTotal` and `GetSkuPrice`, `ORD-MISSING`, empty input rejected.
5. [Implementing Agent Sessions and Conversation Management](Labs/05-Implementing-Agent-Sessions-And-Conversation-Management.md) — session follow-up, second session isolation, empty input rejected.
6. [Implementing Agent State Management](Labs/06-Implementing-Agent-State-Management.md) — write `ORD-1001` / `32.08`, change warehouse state, missing key, empty input rejected.
7. [Creating Sequential Agent Workflows](Labs/07-Creating-Sequential-Agent-Workflows.md) — sequential lookup then confirm for two requests, empty input rejected.
8. [Implementing Parallel Agent Execution](Labs/08-Implementing-Parallel-Agent-Execution.md) — warehouse and billing specialists in parallel for two reviews, empty input rejected.
9. [Implementing Conditional Workflow Routing](Labs/09-Implementing-Conditional-Workflow-Routing.md) — `STANDARD` for `ORD-1001`, `HIGH` priority route, `ORD-MISSING`, empty input rejected.
10. [Implementing Agent Handoffs](Labs/10-Implementing-Agent-Handoffs.md) — triage hands billing and a second total question to `billing-agent`, empty input rejected.
11. [Implementing Human-in-the-Loop Workflows](Labs/11-Implementing-Human-In-The-Loop-Workflows.md) — one run prints approved and rejected refund outcomes without interactive stdin.
12. [Implementing Workflow Error Handling](Labs/12-Implementing-Workflow-Error-Handling.md) — `ORD-1001` succeeds, `ORD-MISSING` prints `WorkflowError`, empty input rejected.
13. [Building an Order Fulfilment Agent Workflow](Labs/13-Building-Order-Fulfilment-Agent-Workflow.md) — sequential fulfilment for `ORD-1001`, failure path for `ORD-MISSING`, empty input rejected.

## Recommended learning sequence

Follow the labs in the order listed above. Learn a single agent, tools, sessions, and state before you compose workflows. Run each lab once, then confirm the printed variations and corner cases in the verification section.

Workflow-only labs 09, 11, and 12 stay deterministic and still print more than one route or outcome. Chat labs need Groq, OpenAI, or Ollama. Lab 04 and Lab 13 can read order facts from `learnpath-sql` when that container is running.
