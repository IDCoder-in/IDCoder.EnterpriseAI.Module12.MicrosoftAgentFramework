# Module 12 – Microsoft Agent Framework

In Module 11, you built agents by hand. The **Microsoft Agent Framework** gives you the same parts ready to use: agents, sessions, tools with approval, and **workflows** that connect many steps.

Each lab explains one part of the framework, shows it with a small example, and compares it with the way without it.

| Part | Labs |
|---|---|
| One agent | 01 to 06 |
| Workflows with several steps | 07 to 12 |
| Everything together | 13 |

## How each lab works

Each lab is an **independent lesson about one topic**. It is not a part of a larger project, and you do not need code from any other lab. You can start with the lab that interests you.

Every lab follows the same path:

1. **Context** explains the idea in simple words, with an everyday comparison.
2. Each step starts with a **Concept** box. You read *what* and *why* before you write code.
3. You add **one small file per idea** and run only this part, for example `dotnet run -- 2`.
4. You compare: **without and with** the concept, or several inputs with the same code.
5. **Read the output** explains what you see, including mistakes that models make.
6. **Verification** has checks, small experiments (**Try it**) and the key takeaways.

> **Your output will look different.** Models do not always write the same words. The printed outputs come from real runs with the local model named below. Compare the *pattern*, not each word. Labs or parts that do not call a model are marked, and there your output should match.

## Learning objectives

- Create and configure agents.
- Register tools, with rights and approval.
- Keep conversations and data in sessions, also after a restart.
- Build sequential, parallel and conditional workflows.
- Hand a conversation over to another agent.
- Pause a workflow for a person, and handle errors.

## Prerequisites

- You know what an agent and a tool are (Module 11, Labs 01 to 04).
- C# with `async`/`await`, records and lambda expressions.

## Setup

You need the **.NET 10 SDK** and a chat model. The labs choose a provider in this order:

| Provider | Setting | Chat model |
|---|---|---|
| Groq (hosted) | `GROQ_API_KEY` | `openai/gpt-oss-20b` |
| OpenAI (hosted) | `OPENAI_API_KEY` | `gpt-4.1-mini` |
| Ollama (local, free) | nothing | `qwen2.5:3b` |

For the local way, install Docker Desktop and run this once:

```powershell
docker run -d --name learnpath-ollama -p 11434:11434 ollama/ollama
docker exec learnpath-ollama ollama pull qwen2.5:3b        # chat
```

Later, `docker start learnpath-ollama` is enough.

> **Small models make mistakes.** `qwen2.5:3b` is free and runs on a normal computer, but it sometimes chooses a wrong tool or calculates wrongly. The labs show such mistakes on purpose and explain how your program protects itself. A larger model makes fewer mistakes, but never none.

Never write a real API key in a source file. Use environment variables or user secrets.

The labs use `Microsoft.Agents.AI` 1.29.0 and `Microsoft.Agents.AI.Workflows` 1.29.0. Each lab contains the exact commands. All example data is in memory. You do not need a database.

## Labs

| Lab | The question it answers | What you compare |
|---|---|---|
| 1. [Setting Up Microsoft Agent Framework](Labs/01-Setting-Up-Microsoft-Agent-Framework.md) | What does the framework do for me? | By hand and with the framework |
| 2. [Creating Your First Agent](Labs/02-Creating-First-Agent.md) | How do I create an agent? | Two agents, one question; without and with a session |
| 3. [Implementing Agent Instructions and Configuration](Labs/03-Implementing-Agent-Instructions-And-Configuration.md) | How do I configure it? | Temperature, length, instructions; good and broken settings |
| 4. [Registering Tools with an Agent](Labs/04-Registering-Tools-With-An-Agent.md) | How do I give it tools? | Without and with tools; yes and no |
| 5. [Implementing Agent Sessions and Conversation Management](Labs/05-Implementing-Agent-Sessions-And-Conversation-Management.md) | How does a conversation continue? | New and same session; not loaded and loaded |
| 6. [Implementing Agent State Management](Labs/06-Implementing-Agent-State-Management.md) | Where do I keep exact data? | Only text and state in C# |
| 7. [Creating Sequential Agent Workflows](Labs/07-Creating-Sequential-Agent-Workflows.md) | How do I connect steps in a row? | C# steps and agents |
| 8. [Implementing Parallel Agent Execution](Labs/08-Implementing-Parallel-Agent-Execution.md) | How do steps run at the same time? | One after the other and in parallel |
| 9. [Implementing Conditional Workflow Routing](Labs/09-Implementing-Conditional-Workflow-Routing.md) | How does the workflow choose a way? | Rules and a model; known and unknown cases |
| 10. [Implementing Agent Handoffs](Labs/10-Implementing-Agent-Handoffs.md) | How does another agent take over? | Without and with a handoff |
| 11. [Implementing Human-in-the-Loop Workflows](Labs/11-Implementing-Human-In-The-Loop-Workflows.md) | How does a workflow wait for a person? | Yes, no and no answer |
| 12. [Implementing Workflow Error Handling](Labs/12-Implementing-Workflow-Error-Handling.md) | What if a step fails? | Without and with a retry; stop and go on |
| 13. [Building an Order Fulfilment Agent Workflow](Labs/13-Building-Order-Fulfilment-Agent-Workflow.md) | How do all the parts work together? | Good order, missing order, approval |

## Recommended learning sequence

Labs 01 to 06 are about one agent and are best done in order. Lab 07 is the basis for all workflow labs. After it, Labs 08 to 12 are independent. Lab 13 connects the ideas and is a good test of what you have learned.
