# Debate Engine (Deterministic Multi-Agent Decision Reasoning)

This repository implements a **deterministic, human-in-the-loop decision engine** that simulates structured internal debate using **fixed agent roles** and **enforced convergence rules**.

It is intentionally **not** a chatbot, demo toy, automated service, or API product. The system is designed to run entirely inside an IDE with **Markdown files as state** and explicit orchestration rules.

## What this system is

- **Deterministic orchestration**: a fixed debate protocol with a maximum of 3 rounds.
- **Human-in-the-loop**: a facilitator (you) updates the session file and decides what enters the record.
- **Explainable artifacts**: every decision produces a durable written trace: critiques, alternatives, convergence, and residual risks.

## What this system is not

- No paid APIs.
- No automation loops.
- No async systems.
- No UI.
- No “AI vibes” framing.

## Repository layout (locked)

```
/agents
  executor.md
  explorer.md
  judge.md

/orchestrator
  rules.md
  instructions.md

/sessions
  session_001.md

README.md
```

## How to run a session (IDE-only)

1. Read `orchestrator/rules.md` once and treat it as the protocol contract.
2. Open `sessions/session_001.md` as a template.
3. For a new decision, create a new session by copying the template file and updating:
   - Decision statement and constraints
   - Context and assumptions
   - Round inputs and agent turns
   - Judge convergence output
4. Treat `agents/*.md` as role boundaries. Do not blend roles.

## Resume-grade framing

This project demonstrates:

- **Systems design discipline**: explicit protocol, fixed roles, deterministic convergence rules.
- **Decision quality**: structured surfacing of tradeoffs, assumption challenges, and forced recommendations.
- **Explainability**: durable reasoning artifacts suitable for audit and peer review.

