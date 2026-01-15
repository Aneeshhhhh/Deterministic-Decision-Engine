# Session 001 — Decision Record

## Decision statement

Decide the **repository format** for the decision engine: how sessions are represented, how the protocol is enforced, and what “done” means for a session artifact.

## Non-negotiable constraints

- No paid APIs.
- No automation loops.
- No async systems.
- No UI overengineering.
- Works entirely inside the IDE using Markdown files as state.
- Fixed roles: Executor, Explorer, Judge.
- Max 3 rounds; Judge must terminate when stable or no new information appears.

## Context

- The goal is a deterministic, human-run protocol that produces explainable decision artifacts.
- The repository must be reviewable by a senior engineer/recruiter; clarity and discipline matter.

## Assumptions (falsifiable)

- Assumption: Reviewers will evaluate the project primarily by reading Markdown artifacts, not running code.
- Assumption: “Deterministic” here means protocol determinism (fixed structure + convergence rules), not automated reasoning determinism.

## Success criteria

- A session can be run end-to-end by a human in an IDE without scripts.
- The output clearly shows: tradeoffs, challenged assumptions, decision, rationale, and remaining risks.
- The protocol prevents role blending and limits debate to 3 rounds.

---

## Round 1

### Explorer — Round 1

**Critique (Explorer)**  
The term “deterministic” is ambiguous: without a strict session schema, contributors will drift into inconsistent formats and the artifact will become hard to audit.

**Alternative (Explorer)**  
Adopt a rigid session template with explicit sections and a “diff-style” change log (what changed since last round). This makes the process auditable without any tooling.

**Edge cases / Upside (Explorer)**  
- A future reviewer skims only the Judge output; if earlier rounds are messy, the project looks undisciplined.
- Two decisions get bundled into one session; a rigid template forces separation.
- Non-obvious: A facilitator “fixes” agent text after the fact; a change log makes edits visible.

### Executor — Round 1

**Critique (Executor)**  
A rigid template alone does not enforce compliance: if the facilitator doesn’t have clear validation rules (what counts as one critique vs two), sessions will still drift.

**Improvement (Executor)**  
Define “turn validity” checks in the orchestrator instructions (single critique, single improvement/alternative, no repetition) and require rewrites when invalid.

**Recommendation (Executor)**  
Choose a **strict Markdown schema + explicit facilitator validation steps**, not free-form notes.

Minimum viable implementation steps:
- Standardize session headers: decision, constraints, context, assumptions, success criteria.
- Standardize round sections: Explorer → Executor → Judge.
- Add a “turn validity” checklist to the orchestrator instructions.
- Require the Judge to explicitly confirm “new information: yes/no” each round.
- Require termination criteria to be recorded at the end.

Acceptance criteria:
- Every agent turn contains the required sections and exactly one critique + one improvement/alternative.
- The Judge states “new information appeared: Yes/No” and terminates when “No.”
- A reader can locate the final decision in under 30 seconds.

### Judge — Round 1

**Stability check (Judge)**  
New information appeared this round: **Yes** (explicit distinction between template vs enforcement; need turn-validity rules).

**Agreements (Judge)**  
- The system needs a fixed, auditable session structure.
- Pure free-form notes will drift and reduce reviewability.
- The protocol must be enforceable by a human without scripts.

**Disagreements (Judge)**  
- How strict the schema must be (template only vs template + validation gate).  
  - Resolve via: define what “invalid” looks like and whether rewrites are required.

**Decision (Judge)**  
Provisional: adopt a strict session template and add explicit facilitator validation steps.

**Rationale (Judge)**  
- Constraints require IDE-only, Markdown-only enforcement; facilitator validation is the only enforcement mechanism.
- Template improves auditability; validation reduces drift.

**Remaining risks (Judge)**  
- Risk: Overly rigid templates discourage use.  
  - Mitigation: keep required fields minimal; allow optional notes section.
- Risk: Facilitator inconsistency.  
  - Mitigation: publish a turn-validity checklist and require Judge stability checks.

---

## Round 2

### Explorer — Round 2

**Critique (Explorer)**  
Even with validation rules, the system may still be biased toward the first proposal if the “option space” isn’t explicitly enumerated early.

**Alternative (Explorer)**  
Require an “Options considered” subsection in the session (at least 2 options + “do nothing”), so the debate anchors on a comparison set rather than a single path.

**Edge cases / Upside (Explorer)**  
- If the first option is poorly framed, later debate becomes damage control rather than exploration.
- “Do nothing” is often the correct call under tight constraints; forcing it prevents false urgency.
- Non-obvious: Options can differ in operational burden (maintenance), not just implementation complexity.

### Executor — Round 2

**Critique (Executor)**  
“Options considered” can become a dumping ground of shallow ideas unless each option has a concrete acceptance test and a cost boundary.

**Improvement (Executor)**  
For each option, require: scope boundary, feasibility notes, and a minimal verification step (how we’d know it works).

**Recommendation (Executor)**  
Include “Options considered,” but constrain it to **2–3 options** with explicit verification and scope boundaries.

Minimum viable implementation steps:
- Add an “Options considered” section to the session template.
- Require each option to list: scope, expected effort, and a verification check.
- Require Explorer to introduce at least one alternative option per round (already mandated by role format).
- Keep the template minimal; avoid large matrices.

Acceptance criteria:
- The session lists at least 2 options plus “do nothing/defer.”
- Each option has a verification check a human can perform.
- The final decision references why the chosen option wins against the others under constraints.

### Judge — Round 2

**Stability check (Judge)**  
New information appeared this round: **Yes** (“options set” risk + bounded option evaluation criteria).

**Agreements (Judge)**  
- The process should avoid anchoring on the first proposal.
- Options should be comparable under constraints.
- Unbounded brainstorming is not the goal; options must stay constrained.

**Disagreements (Judge)**  
- How many options are required and how heavy evaluation should be.  
  - Resolve via: cap options count and require a minimal verification check.

**Decision (Judge)**  
Provisional: add a bounded “Options considered” section with per-option verification checks.

**Rationale (Judge)**  
- Prevents anchoring while staying within “no overengineering.”
- Verification checks keep options from being purely rhetorical.

**Remaining risks (Judge)**  
- Risk: Option evaluation becomes performative checklists.  
  - Mitigation: require only one verification check per option; keep it concrete.
- Risk: Sessions get longer without adding value.  
  - Mitigation: cap options to 2–3 plus “do nothing.”

---

## Round 3

### Explorer — Round 3

**Critique (Explorer)**  
The protocol still allows silent assumption drift: assumptions are listed once but may change due to debate without being explicitly updated.

**Alternative (Explorer)**  
Add a required “Assumption updates” note at the end: what assumptions were confirmed, invalidated, or added, and what evidence triggered the change.

**Edge cases / Upside (Explorer)**  
- A later session references earlier assumptions without noticing they were invalidated mid-debate.
- Non-obvious: The biggest decision driver is often an unstated assumption (e.g., reviewer expectations); tracking updates reduces hidden coupling.
- A facilitator merges sessions or reorders text; explicit assumption updates preserve the decision logic.

### Executor — Round 3

**Critique (Executor)**  
If “assumption updates” is not scoped, it can turn into narrative and blur responsibility for what actually changed.

**Improvement (Executor)**  
Constrain assumption updates to a short diff: **(Assumption → status → trigger)** and limit to 3–5 bullets.

**Recommendation (Executor)**  
Add an “Assumption updates” section with a strict short format and a hard bullet cap.

Minimum viable implementation steps:
- Add “Assumption updates” to the required end-of-session fields.
- Require each bullet to include: assumption, status (confirmed/invalidated/new), trigger (what caused change).
- Cap to 3–5 bullets.
- Require the Judge to reference any updated assumption that materially affected the decision.

Acceptance criteria:
- The session ends with a capped “Assumption updates” list.
- Any decision-driver assumption change is reflected in the Judge rationale.
- The section is short and diff-like, not narrative.

### Judge — Round 3 (Termination)

**Stability check (Judge)**  
New information appeared this round: **Yes** (explicit assumption drift control with bounded format). Round cap reached → terminate.

**Agreements (Judge)**  
- The protocol must be auditable and consistent across sessions.
- Preventing drift requires facilitator enforcement, not tooling.
- Avoiding anchoring requires an explicit option set.
- Assumptions must be tracked, not just declared once.

**Disagreements (Judge)**  
- None material remaining. Format strictness concerns are addressed by caps and checklists.

**Decision (Judge)**  
Adopt a **strict session template** with (1) facilitator turn-validity checks, (2) bounded “Options considered,” and (3) capped “Assumption updates.”

**Rationale (Judge)**  
- Meets constraints: IDE-only, Markdown-only, no automation.
- Template + validation prevents format drift and role blending.
- Bounded options prevents anchoring without turning into brainstorming.
- Assumption updates make decision drivers explicit and reviewable.

**Remaining risks (Judge)**  
- Risk: Facilitator becomes a single point of failure for enforcement.  
  - Mitigation/Signal: require “invalid turn → rewrite” notes in-session; spot-check sessions for compliance.
- Risk: Template accretes fields over time (“process creep”).  
  - Mitigation/Signal: changes to `/orchestrator` require explicit justification and must reduce ambiguity, not add narrative.

---

## Assumption updates (end-of-session, capped)

- Assumption: “Deterministic” means protocol determinism → **confirmed** → trigger: Round 1 clarified enforcement is human validation.
- Assumption: A template alone is sufficient → **invalidated** → trigger: Round 1 added need for turn-validity checks.
- Assumption: Option space will be naturally explored → **invalidated** → trigger: Round 2 anchoring risk; added “Options considered.”

