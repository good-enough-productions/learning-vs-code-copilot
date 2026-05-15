# Learning VS Code Copilot - Workspace Instructions

This project is a static, local-first curriculum and workbook for learning GitHub Copilot in VS Code.

## Project shape

- Primary entry point: `readme.html`
- Companion guides: `deep-dives/`
- Workflow assets: `.github/`
- Pages are published as self-contained HTML files with inline CSS and JavaScript

## What to optimize for

- Reading-first, practice-driven content
- Clear navigation and obvious next actions
- Queue visibility and duplicate cleanup
- Durable workflow assets that reduce repeated prompting
- Evidence capture when a page or workflow meaningfully improves

## HTML rules

- Keep pages self-contained. No frameworks, no JSX, no build step, no external runtime dependencies.
- Preserve local-first behavior. `readme.html` stores progress under `copilotMasteryStudioState` and includes export/import.
- Do not rename or break the `readme.html` data model unless you also add migration logic.
- Prefer additive companion pages in `deep-dives/` when a concept deserves a dedicated surface.

## Copilot workflow rules

- Default improvement loop: research -> design -> review -> evidence.
- Use least privilege for custom agents: orchestrator reads and routes, researcher is read-only, designer edits HTML, reviewer is read-only.
- Prefer VS Code-native custom agents, prompt files, and instructions before recommending external orchestration frameworks.
- Mention LangGraph or deepagents only when the workflow needs background jobs, cancellation, or tracked multi-agent runs.

## Writing style

- Favor direct, practical language over hype.
- Treat lessons as tools that should improve real repos, not as abstract reading alone.
- Keep before/after reporting concrete: what changed, why it matters, and what evidence exists.