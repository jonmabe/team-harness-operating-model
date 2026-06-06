# The Team Harness — operating model bundle

An AI-native operating model for a tiny team, plus example executable config compiled from it.

## Two layers

**Human model (canonical).** The source of truth. If anything below disagrees with these, these win.

- **`team-harness-operating-model.md`** — the model as components, organized in three sections (Tenets, PDLC/Collaboration, SDLC). Declarative, near-zero narrative.

**Harness artifacts (compiled from the human model; binding once deployed).** Not the canonical docs themselves — they're the human model expressed as something agents execute. Keep them in sync; the human model wins on any conflict.

- **`CONSTITUTION.md`** — the human model compiled into rules agents and humans load before acting (the *what you must do*). Versioned by PR.
- **`harness-skills.md`** — the skills/plugins (OpenClaw / Claude-Code file format) that make the Constitution executable: `distill-and-route`, `chat-dream`, `promote`, `pr-drift-review`, `plan-gate`, `implement`, `unblock-watch`, plus the git-hooks & CI wiring.

## How they relate

The operating model is the human source of truth. The Constitution is its rules, compiled. The skills run the rules. They must stay in sync — if a harness artifact drifts from the human model, that's the system violating its own one-home principle, and the human model is the one that's right.

## Core invariant

**Sequence breaks are allowed; hidden drift is not.** Work may start before its plan and a decision may precede ratification — fine, as long as the harness makes the gap visible and opens an obligation to reconcile it. Untracked work, un-owned decisions, and un-reconciled exceptions are the only things the model truly forbids.

## Known open work

- **`eval-harness`** is named but not built — defining what "net-positive drift-detector," "faithful distillation," "self-verify gate effectiveness," and "shrinking reconciliation backlog" actually measure against your own benchmarks. The next real build, and the one worth not hand-waving.
- **Reconciliation backlog hygiene** depends on the open-obligation count actually being surfaced and acted on (`unblock-watch` emits it). Transparency without closure decays into visible-but-ignored drift.
