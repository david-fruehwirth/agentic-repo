# Context discovery

- Inspect the working-tree diff and any scoped instructions before editing. If existing changes overlap the task, preserve them and clarify ownership if necessary.
- When entering a documentation directory, use its `index.md` if present to select relevant files. Read explicitly required sources regardless of the index.
- Trace the entry point, callers, and tests for the behavior in scope. Use code and active configuration to establish what actually runs.
- Read project [constraints](../../docs/project/CONSTRAINTS.md) and [non-goals](../../docs/project/NON_GOALS.md) when changing scope or interfaces. Check architecture and accepted ADRs when crossing component boundaries.
- Stop discovery when you can identify the intended outcome, likely change surface, and available verification.
