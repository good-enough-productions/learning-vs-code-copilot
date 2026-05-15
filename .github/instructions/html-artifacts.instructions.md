---
description: Rules for the self-contained HTML curriculum artifacts in this workspace
applyTo: "**/*.html"
---

- Keep each page self-contained with inline CSS and inline JavaScript.
- Do not introduce framework dependencies, JSX, or a build pipeline.
- Preserve the existing visual language: editorial hero, readable cards, and strong mobile behavior.
- Treat `readme.html` as the main learning surface. Preserve its localStorage contract unless you add migration logic.
- Prefer additive companion pages in `deep-dives/` when a topic needs more room than the main studio page.
- When improving workflow surfaces, prioritize recommended next actions, queue visibility, duplicate cleanup, and reusable prompts or agents.
- Use official docs and concrete GitHub examples when they sharpen the lesson.