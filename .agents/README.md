# Agent resources

Start with the root [agent instructions](../AGENTS.md). Use [workflows](workflows/index.md) for task-specific steps, [guidelines](guidelines/index.md) for decisions that recur across tasks, and [templates](templates/index.md) for artifacts that need to survive a session.

| Destination | What belongs there |
| --- | --- |
| [AGENTS.md](../AGENTS.md) | Binding instructions for agents |
| [LEARNINGS.md](LEARNINGS.md) | Verified discoveries, caveated observations, and practical pitfalls |
| [ADRs](../docs/decisions/README.md) | Deliberate technical and architectural decisions |
| [Design guidelines](../docs/development/DESIGN_GUIDELINES.md) | Established design principles |
| [Coding style](../docs/development/CODING_STYLE.md) | Binding implementation conventions |
| [Architecture](../docs/project/ARCHITECTURE.md) | Current system structure |

Verify a discovery before promoting it. If it drives a durable decision, write an ADR; if it becomes a rule, put it in the appropriate guideline. Use tests or CI for rules that can be enforced automatically. Retain the original learning only if it provides distinct context, then link it to the authoritative source.
