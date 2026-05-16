---
mode: ask
description: Diagnose a bad Copilot output using the failure recovery loop from M02.
---

# Debug Output

I received output that was not useful. Help me diagnose and recover from it.

## What I asked for

<!-- Paste your original prompt or request here -->

## What I got

<!-- Paste the problematic output here. Truncate long outputs to the relevant section. -->

## Classify the failure

Based on what I got, which failure type fits best?

- [ ] Wrong answer — confident but incorrect or misread my requirements
- [ ] Partial answer — correct in intent but incomplete or missing edge cases
- [ ] Hallucinated reference — mentions a file, function, or API that does not exist in my repo
- [ ] Context overflow — ignored details I provided earlier in the conversation
- [ ] Refusal or no-op — returned a meta-comment or declined to act

## First repair move

For the failure type identified above:

- **Wrong answer**: Restate the outcome I need and add a concrete counter-example that shows what I do not want.
- **Partial answer**: Name the specific missing piece and ask only for that.
- **Hallucinated reference**: Provide the actual file or symbol from the repo and re-run.
- **Context overflow**: Start a new chat session with a tighter context slice focused only on this task.
- **Refusal or no-op**: Simplify the request, remove any sensitive-looking strings, and consider switching models.

## Lesson to log

If this failure pattern has appeared before, encode the missing context into an instruction file or prompt so future sessions do not start from the same gap.

File: `.github/instructions/` for persistent guidance, or `.github/prompts/` for a reusable request template.
