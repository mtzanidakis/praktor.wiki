# Agent Swarms

Swarms let multiple agents collaborate on a task. Define a graph of agents and connections, and Praktor orchestrates execution.

## Orchestration Patterns

| Pattern | Connection | Behavior |
|---|---|---|
| **Fan-out** | None | Agents run in parallel, independently |
| **Pipeline** | A → B | B waits for A and receives A's output as context |
| **Collaborative** | A ↔ B | Agents share a real-time chat channel |

The **lead agent** always runs last and synthesizes all results.

## From Mission Control

The **Swarms** page provides a visual graph editor: add agents, draw connections, toggle between pipeline and collaborative edges, set the lead agent, write prompts, and launch. Running swarms show real-time status updates.

## From Telegram

```
@swarm researcher,writer,reviewer: Write a blog post about AI agents
@swarm researcher>writer>reviewer: Write a blog post about AI agents
@swarm researcher<>writer,reviewer: Write a blog post about AI agents
```

Results are delivered to the originating chat when the swarm completes.
