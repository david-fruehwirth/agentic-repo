# Agentic project template

A stack-neutral starting point for projects maintained by humans and coding agents. It keeps agent instructions, persistent learnings, and technical decisions in separate places so each stays useful.

## Start a project

On GitHub, select **Use this template** if available, or copy this scaffold into a new repository. Then ask your agent: “Set up this repository using the onboarding checklist in `README.md`.” To make a repository reusable this way, enable **Template repository** in its GitHub settings.

## Agent onboarding checklist

Use this checklist when setting up a new project from this template. Start by reading [agent instructions](AGENTS.md) and inspecting the existing repository. **Ask one question at a time and wait for the answer.** Use answers and repository evidence to skip questions already resolved. When exactly one choice is needed and the options are clear, offer a single-select list with an “Other” or “Not sure yet” option. Ask follow-ups until you can summarize the project’s purpose, contents, constraints, and workflow back to the user.

- [ ] **Repository contents.** Ask what this repository will contain: applications, libraries, tools, docs, or other deliverables. Clarify who will use them, what already exists, and what belongs in a different repository.
- [ ] **North star.** Ask what problem the code should solve, for whom, and what observable outcome would make it successful. Capture the agreed outcome in [Vision](docs/project/VISION.md).
- [ ] **Goals and non-goals.** Separate functional requirements (what it must do) from non-functional requirements (how well it must do it). Agree on observable acceptance criteria and explicit exclusions. Record them in [Requirements](docs/project/REQUIREMENTS.md) and [Non-goals](docs/project/NON_GOALS.md).
- [ ] **Quality and failure stakes.** Ask what happens if the system is wrong, slow, unavailable, or exposes data. Agree on expected error handling and recovery, performance targets, security and privacy requirements, and the depth of testing and required checks. Separate hard requirements from preferences, and ask which preferences take priority when they conflict. Record limits in [Constraints](docs/project/CONSTRAINTS.md) and agreed practices in the relevant [development docs](docs/development/index.md).
- [ ] **Workflow and dependencies.** Ask whether PRs are mandatory or recommended, what commit messages should look like, which reviews or checks gate merges, what coding style and tooling to use, and what other projects or services this repository depends on. Confirm the intended stack and layout rather than assuming the placeholders fit. If the agreed workflow differs from the template, update [Git workflow](docs/development/GIT_WORKFLOW.md) and [AGENTS.md](AGENTS.md) together.
- [ ] **Confirm and configure.** Summarize the agreed scope, quality requirements, and workflow. Resolve open questions that block setup and record any explicitly deferred decisions. Apply the agreed layout and tooling, and document actual setup, build, and check commands in the [development guide](docs/development/README.md). Add CI after local checks work, if wanted. Choose a license with the user before distribution; this template does not select one.
- [ ] **Review the scaffold.** Use directory indexes, incoming links, and workflow references to identify which Markdown files will be used. Propose a keep, merge, or remove list with reasons and affected references. **Get explicit user approval for the specific files before deleting any.** Keep unapproved files. After approved changes, update affected links and indexes.
- [ ] **Publish a project README.** Once onboarding and setup are complete, run the available checks and confirm which setup and usage instructions work. Replace this checklist and the template introduction with a GitHub-ready README: state the project’s name and purpose, explain the problem it solves if applicable, include a getting-started or quick-start guide, and link to further documentation.

## Where things go

| Location                                          | Responsibility                                            |
| ------------------------------------------------- | --------------------------------------------------------- |
| [`AGENTS.md`](AGENTS.md)                          | Binding instructions and task routing for agents          |
| [`.agents/`](.agents/README.md)                   | Agent workflows, task templates, and persistent learnings |
| [`docs/development/`](docs/development/README.md) | Development setup and implementation conventions          |
| [`docs/project/`](docs/project/index.md)          | Project intent, boundaries, and current architecture      |
| [`docs/decisions/`](docs/decisions/README.md)     | Architectural decision records (ADRs)                     |

Use the [repository index](index.md) to find root documents and the [Git workflow](docs/development/GIT_WORKFLOW.md) to check the current contribution rules.
