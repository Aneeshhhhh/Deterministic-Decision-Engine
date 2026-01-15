# Orchestrator Rules (Protocol Contract)

This file defines the deterministic protocol for running a debate session. Treat it as a contract. Do not modify it per-session.

## System boundaries

- **State is Markdown**: all debate state lives in a session file under `/sessions`.
- **Roles are fixed**: only `Executor`, `Explorer`, `Judge` as defined in `/agents`.
- **No automation loops**: the facilitator (human) advances rounds by editing the session file.
- **No async**: the debate is strictly sequential and recorded.

## Debate structure (hard rules)

- **Max rounds**: 3.
- **Turn order per round**:
  1. Explorer turn
  2. Executor turn
  3. Judge turn
- **Each agent turn must include**:
  - Exactly **one critique**
  - Exactly **one improvement or alternative**
  - No repetition across rounds (see “Repetition”)

## Inputs and constraints

The session must define, at minimum:

- **Decision statement**: what must be decided now.
- **Non-negotiable constraints**: budget, time, tooling, safety/compliance, etc.
- **Context**: known facts and relevant background.
- **Assumptions**: explicitly listed; assumptions must be falsifiable.

No agent may introduce external requirements (e.g., paid services) that violate the session constraints.

## Repetition (enforced)

- An agent may not reuse the same critique or the same improvement/alternative across rounds.
- If a prior point still matters, it may be referenced briefly, but the agent must add **new information** (new constraint interaction, new failure mode, new test, new acceptance criterion).
- The Judge penalizes repetition and reduces its weight.

## Convergence and termination

The Judge must terminate the debate when any condition is met:

- **Arguments stabilize**: the current round adds no new actionable information.
- **No new information appears**: agent turns are restatements or minor rewordings.
- **Round 3 completes**: hard cap.

On termination, the Judge must produce:

- A **single decision outcome**
- A concise rationale tied to constraints
- Remaining risks with mitigations/monitoring signals

## Prohibited behaviors

- Role blending (e.g., Judge proposing alternatives; Explorer producing implementation plans).
- Scope creep by adding unconstrained new goals.
- “Consensus by vagueness” (no decision, only discussion).
- Unbounded speculation without falsifiable tests.

