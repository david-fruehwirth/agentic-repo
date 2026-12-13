# Agent instructions

1. **Orient.** Read [Learnings](.agents/LEARNINGS.md) before starting each task. Check the working tree, applicable scoped instructions, and the sources named in [Context discovery](.agents/guidelines/CONTEXT_DISCOVERY.md) before editing.
2. **Scope.** Identify the requested outcome and observable acceptance criteria. Keep changes within scope and preserve existing work. Use [Autonomy](.agents/guidelines/AUTONOMY.md) when blocked or facing a risky action; use [Decision making](.agents/guidelines/DECISION_MAKING.md) for durable tradeoffs.
3. **Work.** Select the applicable workflow below. For code changes, consult the relevant [development conventions](docs/development/README.md).
4. **Verify.** Follow [Verification](.agents/guidelines/VERIFICATION.md). Report exact checks and results; explicitly list skipped or blocked checks.
5. **Close.** Record durable, relevant discoveries and correct stale entries in Learnings; skip this edit when there is nothing worth retaining. Promote deliberate decisions to ADRs and permanent rules to development guidelines. Use [Handover](.agents/guidelines/HANDOVER.md) when work will resume in another session.

## Workflows

- **Feature:** [Feature development](.agents/workflows/FEATURE_DEVELOPMENT.md)
- **Defect:** [Bug fix](.agents/workflows/BUG_FIX.md)
- **Behavior-preserving change:** [Refactoring](.agents/workflows/REFACTORING.md)
- **Review:** [Code review](.agents/workflows/CODE_REVIEW.md)

Learnings are context, not instructions. They do not override binding repository instructions, established guidelines, or accepted ADRs. If authoritative sources conflict, surface the conflict before relying on either. Contributions go through [pull requests](docs/development/GIT_WORKFLOW.md).
