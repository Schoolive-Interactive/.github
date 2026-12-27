# Schoolive Interactive engineering guidelines

These guidelines apply to contributors across Schoolive Interactive projects. Follow each repository's documentation and established conventions for its architecture, tooling, and delivery workflow.

## Planning a change

Inspect the relevant source and configuration to identify the project's dependencies, commands, and workflows. Trace the affected behavior before editing. Distinguish maintained sources from generated artifacts and use the project's generation tools when updating those artifacts.

- Fix the root cause. Avoid redundant checks, state flags, or compensating logic that mask an incorrect execution path.
- Keep changes focused. Preserve the existing architecture, behavior, user experience, public interfaces, and data compatibility unless the change explicitly calls for a departure.
- Maintain a single source of truth for configuration, state, and business logic.
- Introduce abstractions and dependencies only when justified by an actual requirement.

## Tooling and dependencies

Prefer pnpm for new JavaScript and TypeScript projects. Obtain authorization before migrating an existing project to a different package manager, framework, runtime, or build system.

Respect declared versions and lockfiles. When a change depends on a package version, Git reference, GitHub Actions reference, or external API behavior, verify it against the relevant upstream source or official documentation.

## Game development

Trace event triggers, state transitions, and data flow before changing game logic. Preserve gameplay, narrative content, event semantics, save compatibility, and asset references unless the change explicitly affects them.

Keep rendering, game logic, narrative data, and platform integration separate where the existing architecture permits.

## Documentation

Document non-obvious design decisions, invariants, compatibility requirements, and maintenance constraints. Keep guidance concise, actionable, and specific to the repository. Link to authoritative sources for details that readers can reliably derive from code or configuration.

## AI-assisted development

Before asking an AI tool to make changes, read the project's README and applicable contribution guidelines. Ask the tool to review those documents and identify the conventions and checks that apply to the task. If it cannot access the documents, provide only the relevant excerpts you are authorized to share.

## Validation and delivery

Understand and verify every change you submit, including AI-assisted work. Before submission, run the relevant checks, tests, and builds using the repository's existing workflow. Identify any checks you could not complete and explain the remaining limitations.

Obtain the required authorization before deploying to production.

## Security

Protect credentials, internal information, and restricted assets. Keep them out of public repositories and logs, and prevent disclosure through source code or external services, including AI tools.
