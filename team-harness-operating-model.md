# The Team Harness

### Operating model for an AI-native tiny team

**Core principle.** Humans spend their judgment on the highest-value work. AI automates the work of *collaboration* — persisting, retrieving, and injecting context, and maintaining the operating model that keeps a fast-moving team out of chaos. The humans bring taste and experience; the harness creates the visibility and shared context that lets them collaborate on the hard, messy 10%.

---

## Overview

One loop: a proposal becomes a ratified plan (**PDLC**), the plan becomes shipped code (**SDLC**), and the **Agentic Team Harness** persists and injects the context that connects the two. Linear, Notion, and Git are the shared memory it curates.

```
  PDLC · propose & decide
  ─────────────────────────────────────────────────────────────────────────
    Proposal ──▶ Harness distills ──▶ Plan PR ──▶ Sign-off (= ratified)
    (Slack)      → context              (epic spec)   → writes decision to Notion
                       │                     │
                       ▼                     ▼
                    Notion               Linear + Git

                       approved plan │
                                     ▼
  SDLC · build & ship
  ─────────────────────────────────────────────────────────────────────────
    Coding agent ──▶ PR + Non-Intended ──▶ Drift review ──▶ Merge ──▶ Deploy
    builds branch    Decisions             → writes drift to Notion
                                                                        │
    ▲──────────────────── measure / feedback ◀──────────────────────────┘

  Shared memory the harness curates:
    Linear · work        Notion · knowledge        Git · code + specs
```

*Polished, exportable version: [`team-harness-overview.excalidraw`](team-harness-overview.excalidraw) — open in Excalidraw, export PNG/SVG to drop into Google Docs.*

---

## I. Tenets

The thesis:

- **Humans focus on the highest-value work; AI automates the work of collaboration.** Persisting, retrieving, and injecting context — and maintaining the operating model — is overhead the harness carries so humans don't.
- **Humans apply taste and experience; the harness supplies visibility and shared context** so the team can collaborate on the hard, messy 10% instead of re-deriving state.
- **The connective tissue is the Agentic Team Harness** — the always-on system that carries context between independent efforts. We build and improve it like any other part of the stack, with its own design, failure modes, and metrics.

Operating leans — defaults with a bias, not bright lines:

- **Meeting-light.** Build over talking about building; a meeting is the exception you justify, not the reflex you reach for. A meeting that produces a promoted decision has a completion event and distills cleanly into canon.
- **Async-first; the SLA is on unblocking, not presence.** Slack, email, and Git are the workplace. Be fast on the critical path — anything a teammate or a waiting PR is blocked on — and batch the rest. Not "watch three channels all day"; the harness is the always-on attention on the firehose so humans can protect focus.
- **Let fires burn.** The value is in the critical 10%; protect it by deliberately under-reacting to the rest.
- **Don't learn it twice.** Every recurring lesson becomes a reusable primitive — a skill, a template, a promoted memory.
- **Kill dead processes.** When a process no longer closes the gap it was built for, anyone has explicit permission to question and retire it. Pick the noisiest or most-dreaded workflow and ask: does it still serve its purpose — and if so, can it be automated?
- **Roles blur; index on capability, not title.** PMs prototype, engineers take on design and context. We hire for creative builders with product sense and for deep systems expertise — and index less on raw throughput, since the models supply that.

---

## II. PDLC / Collaboration

**The harness.** One system that hears and sees the team's work, distills it into shared memory, and acts — answers questions, reviews changes, does infra and ops work — only when it has earned the right to. The substrate the team runs on, not a chatbot bolted onto Slack.

**Ask the harness, not the author.** When every PR is agent-assisted, "who wrote this?" stops being the useful question. Go a level deeper to what you actually need — who caused a regression, the context behind a decision, an expert to route a customer question to — and ask the harness, which answers from canon plus the work graph. Recurring questions get automated, not re-asked: a daily customer-feedback digest, a "what changed in X this week" summary, surfaced on a schedule instead of done by hand with coffee.

**Distillation.** Ingest broadly, persist narrowly. Don't hoard raw logs — distilled artifacts are the asset; raw capture past a volume is a liability. The trigger is the source's completion event, not perceived importance.

- **Event-triggered (active, near-immediate)** — sources with a "done" moment:
  - *Meeting transcripts* finalize → scrub PII → extract decision candidates (explicit/owned → Notion decisions; ambiguous/ownerless → `pending-ratification` + Linear reconciliation issue); action items → Linear issues; open threads → context.
  - *Design / brainstorm docs* save → distill into "decided / still open."
  - *Pull requests* open or update → fire the drift check (§III).
- **Sweep-based (passive, frequent)** — chat, the one source with no completion event:
  - "Dreaming" pass that ingests, reflects, and surfaces; scores signals and lifts only those crossing an evidence bar.
  - Writes to **context and proposals only, never binding decisions** — chat earns canon through ratification (a Plan PR), never the sweep.
  - Run several times a day, not nightly, so memory is fresh enough for the drift-detector to trust.
- **Multi-scope authorship.** Tag every promoted memory by person, project, and scope — so a deliberate human override is distinguishable from an agent silently diverging.
- **PII scrubbing at distillation, not after.** A property of the promotion step; raw personal detail never reaches the shared store.

**Memory — two canons, one home per artifact:**

- **Linear — operational source of truth.** Every effort is an issue; the issue contains or links its plan of record; commits attach to it; punch lists are checklists or sub-issues *inside* it. No parallel status sheet, no plan in someone's Drive.
- **Notion — knowledge canon.** Durable promoted truth the harness curates: decisions, conventions, patterns, the Constitution. Outlives any single issue.
- **Git — code and specs.**
- **Everything else (Slack, transcripts, drafts) — evidence, never canon.** The load-bearing rule: a decision isn't binding because the sweep noticed it.
- **Linear is the hub**, durable layers always *linked from* the work they govern, never duplicated into it.

**Authority — the harness automates ratification.** Promotion into canon is a harness job, not a manual filing step. Decisions enter through one path — the Plan PR — and the harness does the bookkeeping:

- **Ratification.** When a Plan PR is approved and merged, a GitHub webhook fires the harness: it writes the decision to Notion, backlinked to the PR and its Linear issue. The merge *is* the ratification — no separate filing step.
- **From chat to plan.** A decision reached in Slack doesn't get a one-click "make it canon" button — Slack holds none of the plan's context, so a reaction would promote a fragment with nothing around it. Instead, ask the agentic chatbot to capture it: it drafts the Plan PR around what was discussed and routes it into the same review-and-merge flow. Fast to start, still ratified properly.

Everything routes through the PR, so provenance is automatic and there's never a second competing copy.

**One set of primitives, many harnesses.** Coding agent, other build environments, ambient Slack agent — all read/write the same canon (Linear, Notion), obey the same Constitution, use the same skills.

- Skills and plugins follow Anthropic's Agent Skills format — a `SKILL.md` Markdown file with a short YAML frontmatter header for metadata. Readable, diffable, Git-tracked.
- Bi-directional loop: agents improve the primitives — a recurring friction becomes a proposed skill; a repeated manual fix becomes a template.
- We run the team on the harness we build. Dogfooding is non-negotiable — it's how the failure modes surface and get fixed before anyone else hits them.

**Guardrails — the trust we can't spend:**

- **Off-the-record exists.** Not every space is captured; people need somewhere to think out loud that never becomes evidence.
- **Capture is legible and reversible.** Memory is plain files in stores we control; anyone can inspect, correct, or delete what the harness believes. Canon has provenance.
- **Sensitive access through governed tools, not raw pipes** — MCP servers with logging and access control. Build compliance tooling early, while the surface is small.

---

## III. SDLC

Coding is no longer the bottleneck — writing code, tests, and refactors rarely slows us down. Verification, review, and security took its place. This section is organized around the new bottleneck, not the old one.

**Spec-driven development.** The spec is the source of truth; code is the regenerable output. Specify → plan → tasks → implement, with the spec staying alive as requirements change.

- **Plans are PRs — preferred before work starts, required before substantial work lands.** A plan is a Markdown PR with sign-off before anything substantial merges. Plans live at the **epic/story level** — legible intent and constraints, not tasks.
- **Starting before the plan is fine.** Work can begin ahead of its plan — the harness opens the Linear issue, links the branch/PR, and surfaces the missing plan so it gets reconciled. The point is visibility, not permission.
- **Just-in-time planning — the right amount at the right moment.** Don't write a six-month roadmap when the ground moves monthly; it's stale by month three. For exploratory work, prototype first → put internal users on it → act on their feedback, and let the Plan PR emerge from what the prototype proves before it ships substantially. Heavy up-front spec'ing is reserved for the rare problem that's genuinely well-understood.
- **Autonomy is high and deliberately modulated.** Inside an approved plan, agents and engineers have a wide lane and aren't gated per task. But some decisions **bubble up to the Plan level for everyone to see, whoever's executing**: any net-new system, any net-new feature, any architectural decision others must live with. Rule of thumb: *if it changes what someone else has to reason about, it bubbles* — a starting heuristic, not the whole skill.
- **The Constitution.** The operating model itself — conventions, skills, promotion rules — is a versioned doc agents read before acting. The team-scale agent-instructions file (`AGENTS.md` / `CLAUDE.md`, whichever a given tool reads), with per-repo files as local extensions. The rules are themselves canon.
- **Review is three layers, not one:**
  - *Quality (automated).* The coding agent / a review tool handles style, lint, bugs, and tests, and fixes them before the PR reaches human eyes.
  - *Drift (the harness).* The harness sees every PR and **stays silent by default**, commenting only when something crosses canon: a decision not in the plan, a change that contradicts the plan of record (Linear issue + linked spec), or a divergence from a Notion decision. Drift detection, not blanket review — false positives, not missed bugs, are what kill review tools.
  - *Expertise (humans).* People review where judgment is irreducible — legal and risk tolerance, security and trust boundaries, product sense and taste. The trust-vs-verify line keeps moving as models improve; re-check it rather than assuming today's split holds.
- **Every PR ships with:**
  - A **Non-Intended Decisions** section — the choices the author/agent made that the plan didn't specify, so a reviewer can separate human intent from AI improvisation. The harness generates this automatically by diffing the PR against its plan of record, so it isn't left to the agent to self-report.
  - Enough **evidence and risk surface** to be trusted without re-deriving it; the implementer runs its own build, tests, and lint **before** opening the PR. Self-verify first.
- **Antipattern refused:** heavy up-front specs and big-bang releases — waterfall in a spec costume. Plans are epics, not blueprints; the wide autonomy lane is the point. Spec'ing tasks means we've drifted.

---

## Day in the life — a Builder ships a proposed feature

Last week someone floated *"let users save and share their dashboard filter presets"* in `#product`. The harness already distilled that thread into a `pending-ratification` note and parked the open questions. Today Maya picks it up.

- **9:10 — The context is already there.** Maya opens Linear. The harness has a stub issue linked to the original Slack thread, the distilled "what was floated / what's still open," and the two related Notion decisions it pulled in (the existing filter schema, the sharing-permissions convention). She reads, not reconstructs.
- **9:30 — Plan PR.** She writes an epic-level spec — what saved presets are, what's in scope, the open question on per-team vs. per-user sharing — and opens it as a Markdown PR. The harness injects the relevant canon into the PR description so reviewers don't go digging.
- **10:15 — Sign-off = ratified.** Two teammates review async; one flags the sharing model. Maya picks per-user-with-share-link, they approve, she merges. The merge fires the webhook: the harness writes the decision to Notion, backlinked to the PR and issue. No one files anything.
- **10:30 — Hand to the agent.** From the Linear issue, Maya kicks the coding agent against the spec. Wide lane: she doesn't gate each step. She moves to a different issue while it builds.
- **12:40 — PR comes back.** The agent's PR carries a **Non-Intended Decisions** section the harness generated by diffing the PR against the spec — it chose to store presets as JSONB and added a migration the plan didn't specify. Build, tests, and lint ran first. The drift review is silent on most of it but flags one thing: the migration touches a table governed by a Notion decision. That's real drift, surfaced because it crosses canon — not noise.
- **1:15 — Resolve the drift in chat.** Quick thread in `#eng`: the table owner is fine with it, with a constraint. Maya asks the chatbot to capture the amendment — it drafts a one-line Plan PR against the spec with the constraint and the thread linked. A quick approve-and-merge and the spec is current again.
- **1:30 — Merge → live.** Tests green, drift cleared. Squash merge → GitHub webhook → deploy. Live in a couple of minutes.
- **Later — measure, and the loop closes.** Usage shows up; if presets get shared a lot, that feeds the next proposal. Everything Maya decided today is already canon, already linked, already retrievable — the next Builder who touches presets inherits the context instead of asking her for it.

The throughline: Maya spent her day on the two judgment calls that mattered (the sharing model, the migration constraint). Persisting, retrieving, and injecting all the context around those calls — that was the harness.

---

## Future improvements

Named, not yet built — the honest open work:

- **Measurement / eval harness.** We don't yet have an arm's-length way to prove the harness earns its keep, so today its value is asserted, not measured. Build evals for the questions that matter: is the drift-detector net-positive (catch vs. noise)? Is distillation faithful to what was actually decided? Is promoted memory genuinely trusted and used? Once that exists, any component that can't show its worth gets cut like any other dependency — until then, we're flying on judgment.
- **Leading indicators to watch now.** Even before the eval harness exists, track the cheap signals: onboarding ramp time (how fast a new person ships something real), PR cycle time (and where CI/build strain shows up as code volume grows), and the share of agent-assisted commits. Caveat: don't confuse throughput with success — throughput is a means; the real metric is movement on the problem you're actually solving.

---

## References / prior art

One source per essential concept; the rest of the research is folded into the design.

- **Spec-driven development** (the SDLC backbone) — *SDD: The Definitive 2026 Guide*, BCMS: https://thebcms.com/blog/spec-driven-development
- **"Dreaming" / memory consolidation** (the distillation engine) — *OpenClaw Dreaming Guide 2026*: https://dev.to/czmilo/openclaw-dreaming-guide-2026-background-memory-consolidation-for-ai-agents-585e
- **Distilled over raw memory** (why we don't hoard logs) — *How Slack Manages Context in Long-Running Multi-agent Systems*, InfoQ: https://www.infoq.com/news/2026/04/slack-agent-context-management/
- **AI review false-positive failure** (why review is drift-only) — *AI Code Review in 2026*, Sourcegraph: https://sourcegraph.com/blog/ai-code-review
- **Async-first** (meeting-light's other half) — *Asynchronous communication*, The GitLab Handbook: https://handbook.gitlab.com/handbook/company/culture/all-remote/asynchronous/
- **AI-native engineering org** (JIT planning, ask-the-harness, three-layer review, metrics) — *Running an AI-native Engineering Org*, Fiona Fung, Anthropic: https://claude.com/blog/running-an-ai-native-engineering-org
