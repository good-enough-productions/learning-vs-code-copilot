---
mode: ask
description: Run the review-before-commit checklist from M06 against the current diff before staging any Copilot-generated change.
---

# Review Diff

I am about to stage and commit changes that were generated or modified with Copilot's help. Run the review checklist against the current diff before I proceed.

## The change

<!-- Summarize what you asked Copilot to do, or paste the relevant diff section here. -->

## Checklist

Go through each item below and give a brief pass or flag for this diff:

1. **Scope** — Does the diff touch only what I asked for? Any extra files or functions edited beyond the request?
2. **Deletions** — Are removed lines intentional? Check especially for removed error handling, edge cases, or test assertions.
3. **New dependencies** — Did any import, `require`, or package reference appear that I did not explicitly request?
4. **Secrets and paths** — Does the diff contain hardcoded tokens, local file paths, private strings, or internal hostnames?
5. **Tests** — If any test changed, is the new assertion at least as strong as the original?
6. **Style consistency** — Does the change match the naming conventions, formatting, and code style already in the file?

## Verdict

Based on the checklist:

- [ ] **Safe to commit** — All items pass. Stage and commit with a brief evidence note.
- [ ] **Needs repair** — Flag the specific item(s) above, fix before staging.
- [ ] **Stop and re-scope** — The diff has exceeded the original intent. Re-run the request with a narrower surface.
