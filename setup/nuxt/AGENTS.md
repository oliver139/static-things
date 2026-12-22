# Project guide for coding agents

<!--
Optional project notes for maintainers. Add only what applies.
- Purpose and scope, key directories, and architecture references
- Required tools and versions, working directory, and setup commands
- Commands for development, linting, tests, type checking, and production builds
- Generated files, regeneration commands, and project-specific validation rules
-->

## Before editing

- In a Git repository, review `git status`, `git diff`, and `git diff --staged`. Preserve unrelated work, licenses, and asset attribution.
- Read the relevant project instructions, documentation, source, and tests. Check how callers use the code before changing its behavior. Treat exploratory notes as ideas unless the user adopts them.
- For an empty project, start with the user's requirements. Ask about missing choices only when they materially affect the design or would be costly to reverse.

## Planning and scope

- When asked to create a **new function or component**, first propose its behavior, affected files, interfaces, and validation. Wait for explicit agreement before implementing. The initial request alone does not approve the plan.
- For **revisions to existing functions or components**, proceed without plan approval unless the user requests it.
- Keep changes focused on the request. Leave unrelated cleanup, refactoring, and dependency upgrades out of scope.
- When committing, separate distinct changes into focused commits. Review the staged diff before each commit.

## Tooling and dependencies

- Use the project's configured tools, versions, and working directories. Check manifests, lockfiles, task definitions, and CI workflows for the actual commands. Inspect unfamiliar scripts for side effects before running them.
- Check installed versions, types, and configuration before relying on an API. Use relevant skills available in the current session and follow project conventions when examples differ.
- Reuse existing dependencies where practical. Keep intentional dependency changes and their lockfile updates together. Never weaken trust policies or package permissions to make an install pass.
- Change the source or generator configuration and regenerate outputs as needed. Do not hand-edit generated files or installed dependencies.

## Implementation

- Follow nearby naming, formatting, and error-handling conventions. Use the configured formatter and linter. Avoid broad suppressions or rule changes to silence diagnostics.
- Keep small, cohesive behavior local. Extract shared logic when it removes duplication or isolates complexity. Preserve public interfaces unless the task calls for a change.
- Keep request-specific state isolated. Clean up resources, listeners, and background work when their owner is disposed.
- Keep secrets out of version control, logs, and client bundles. Document configuration with safe example values.

## User interfaces, when applicable

- Reuse the existing design system, components, and styling conventions. Preserve supported themes and layouts.
- Use semantic controls, accessible names, visible keyboard focus, and meaningful alternative text. Respect reduced-motion preferences.
- For localized projects, follow the existing translation workflow for visible copy and accessible labels. Preserve locale-aware navigation and metadata.
- For code that runs in multiple environments, guard platform-specific APIs and preserve existing fallbacks.

## Validation and handoff

- Run the project's lint command after every task, including documentation changes, when configured. For documentation, verify claims against the source and distinguish current behavior from conventions.
- Follow the project's validation requirements and run requested checks. Use relevant existing tests for changed behavior. Keep dependency updaters, data refreshes, and publishing commands out of routine checks.
- For browser checks, mute each test tab before loading the site and keep it muted throughout testing. Leave system audio settings unchanged.
- Unless the project or user specifies otherwise, run the production build only before pushing. If a configured build fails or cannot run, do not push.
- Review the final diff, including new files. Summarize changes, assumptions, checks run, failures, and any relevant skipped or blocked checks. Report lint, tests, type checks, and builds separately. A successful install does not verify the change.
