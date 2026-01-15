# Orchestrator Instructions (Facilitator Checklist)

This document describes how a human facilitator runs a session inside the IDE using Markdown state.

## Before starting

- Confirm the decision is specific enough to be decided in one session.
- Confirm constraints are explicit (time, budget, tooling, non-negotiables).
- Confirm the decision is not a hidden bundle of multiple decisions. If it is, split it.

## Session creation

1. Copy an existing session file (e.g., `sessions/session_001.md`) to a new session file with the next sequence number.
2. Fill in:
   - Decision statement
   - Constraints
   - Context
   - Assumptions (falsifiable)
   - Success criteria (what “good” looks like)

## Running a round (repeat up to 3 times)

For each round:

1. **Explorer** writes their turn following `agents/explorer.md`.
2. **Executor** writes their turn following `agents/executor.md`.
3. **Judge** writes their turn following `agents/judge.md` and either:
   - Terminates with a decision, or
   - Opens the next round by listing what must be addressed next (as constraints/tests), not open-ended prompts.

## Facilitation rules

- Enforce formatting: each turn must follow the agent’s required sections.
- Enforce “one critique + one improvement/alternative” per turn.
- Enforce non-repetition across rounds.
- If a turn violates constraints or role boundaries, mark it as invalid and require rewrite.
- If the debate stalls, do not “extend the debate.” Instead:
  - Reduce scope, or
  - Ask for a minimal test that resolves the key uncertainty, or
  - Terminate with the best available decision + explicit risks.

## Output expectations

A completed session must contain:

- The final Judge decision and rationale
- Explicit remaining risks and mitigations
- A short “What changed vs initial assumptions” note

