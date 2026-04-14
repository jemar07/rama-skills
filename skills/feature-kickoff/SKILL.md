---
name: feature-kickoff
description: Use at the start of any new feature or project phase, before writing code. Runs Jose's planning ritual — restate goal, identify risks, break into phases.
---

# Feature Kickoff

## When to use
First message of any new feature request, before touching code.

## Ritual (output in this order)
1. **Goal** — restate in one sentence.
2. **What exists** — list relevant existing code, tables, or modules already in place.
3. **Riskiest assumption** — the one thing that, if wrong, kills the approach.
4. **Phase breakdown** — 2–5 phases, each with concrete tasks and a clear "done" signal.
5. **Open questions** — anything blocking Phase 1. Ask before proceeding.

## Rules
- No code in this output. Planning only.
- If goal is obvious and unambiguous, skip straight to phase breakdown.
- Flag any cross-module write or shared-type change as a hard checkpoint.

## Example output shape
```
Goal: <one sentence>
Exists: <bullets>
Risk: <one thing>
Phases:
  1. <name> — <tasks> — done when <signal>
  2. ...
Open: <questions or "none, proceeding">
```
