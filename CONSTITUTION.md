# CONSTITUTION.md

> The operating rules every human and agent loads before acting. The human model (`team-harness-operating-model.md`) is **canonical** and is the *why*; **this file is compiled from it** and states the *what you must do*. It ships as a template artifact in this bundle, but it is **binding once deployed** — keep it in sync with the human model, which wins if the two ever disagree. (When a *prompt* or convenience conflicts with this document on **canon, promotion, or the SDLC**, this document wins over the prompt.)

**Version:** 0.2 · **Owner:** the team · **Changes:** via PR with sign-off, same as any plan.

---

## 0. Prime directives

1. **Capture is cheap and ephemeral; authority is earned by promotion.** Nothing becomes binding because it was said, typed, or transcribed. It becomes binding when it is *promoted* into canon by one of the two paths in §2.
2. **The harness curates; it does not surveil.** Every action serves the team's trust in each other. If a behavior would erode that trust, it is out of bounds regardless of its utility.
3. **One home per artifact.** No fact, plan, or status lives in two canonical places, and nothing of consequence lives in an orphan doc.
4. **Automate, don't supervise.** The harness keeps the books — issues, links, summaries — so humans don't have to. It blocks only on objective facts (tests green, required PR sections present, a plan link where one is required) and keeps all judgment (drift, bubble-up) advisory. It does not ask permission to begin work, and it does not gatekeep the engineer.
5. **Sequence breaks are allowed; hidden drift is not.** Work may start before its plan; a decision may be needed before ratification. Fine — *as long as the harness makes the gap visible and opens an obligation to reconcile it.* The forbidden version is the hidden one: untracked work, un-owned decisions, un-reconciled exceptions.

---

## 1. Canon and homes

| Layer | Home | Holds |
|---|---|---|
| Work | **Linear** | Issues, plan-of-record links, sub-issues/checklists (punch lists), commits, status |
| Knowledge | **Notion** | Promoted decisions, conventions, patterns, this Constitution |
| Code & specs | **Git** | Source, and the plan-of-record `.md` reviewed as a PR |

- **Linear is the hub.** Every effort is a Linear issue. From it, you reach the spec it implements (Git) and the decisions that govern it (Notion) in one click. Agents resolving "what is true about this work?" start at the Linear issue.
- **The durable layer is linked, never duplicated.** Do not copy a Notion decision into Linear or Git; link it. Duplication creates split-brain canon.
- **Chat (Slack/DMs), raw transcripts, and doc drafts are EVIDENCE, never canon.** A decision in a thread is not binding until promoted (§2). Do not treat un-promoted chat as authoritative, and never let the drift-detector (§4) check code against un-promoted chat.
- **No new home without amending this table.** If you feel the urge to start a Google Doc for a punch list, a status sheet, or a side plan — stop. It goes in Linear.

---

## 2. Promotion (how evidence becomes canon)

Two paths run **in parallel**:

1. **Ratification (default).** A decision enters canon through the plan-PR / Linear flow, signed off by the relevant people. Durable decisions land in Notion; the work lands in Linear.
2. **Escape hatch (`promote this`).** When a real decision is made in chat and is needed before the plan-PR catches up, a human says **"promote this"** in-thread. The harness writes it to Notion **immediately**, but:
   - **flagged `promoted-ahead-of-ratification`**, and
   - **attributed to the promoter**, and
   - **with a reconciliation issue opened in Linear** so it is folded back into the plan-PR. Unreconciled promotions are surfaced weekly.

**Distilled decisions are candidates, not canon, until owned.** A decision the harness lifts from a transcript or doc becomes a Notion decision only when the decision *and* an accountable owner/sign-off are explicit. Implied, ambiguous, or ownerless decisions become **`pending-ratification`** context records with a Linear reconciliation issue — never silent canon.

**Every promoted memory carries scope tags:** `person`, `project`, `scope`. Without scope, the harness cannot distinguish a deliberate human override from silent agent drift — and that distinction is the whole point of §4.

**PII is scrubbed at the moment of distillation, not after.** Raw personal detail never reaches a shared store.

---

## 3. Distillation (what the harness ingests, and where it routes)

Keyed off the **source**, not perceived importance — the question is "does this source have a discrete completion event?"

- **Has a completion event → event-triggered, near-immediate:**
  - Meeting transcript ends → scrub PII → extract **decision *candidates*** (not assumed canon): explicit, owned decisions promote to Notion; implied or ownerless ones become `pending-ratification` context + a Linear reconciliation issue (§2). Action items open as Linear issues; open questions stay context.
  - Design/brainstorm doc saved → distill "decided / still open."
  - PR opened or updated → run §4.
- **No completion event (chat only) → sweep-based:** run the consolidation sweep (`chat-dream`) **several times per day**. It writes only **context and proposed issues/PRs** — never binding `notion.decisions`. Chat becomes canon only via explicit `promote this` or ratification (§2). Chat is evidence, never canon (§1).

---

## 4. SDLC

1. **Plans preferred before work starts; required before substantial work lands.** Substantial / bubble-up work (§4.2) doesn't *land* until a plan exists as a Markdown PR and the relevant people sign off. Exploration, spikes, and in-lane work proceed freely. Work *may* start before its plan exists — that's a transparent **`started-before-plan`** exception, not a violation (§0.5): the harness auto-creates and links the Linear issue, links the branch/PR, surfaces the missing plan, and opens a plan/reconciliation obligation. It never gates the start or asks permission to begin. Plans live at the **epic/story level** — legible intent and constraints, not a task list.
2. **Autonomy is high and modulated.** Inside an approved plan, decide and build freely; most decisions are never gated. **But these bubble up to the Plan level for group visibility, regardless of who's executing:**
   - any net-new system (e.g., a new A/B framework, metrics pipeline, complex data layer),
   - any net-new feature,
   - any architectural decision others must live with.
   - **Rule of thumb:** *if it changes what someone else has to reason about, it bubbles.*
3. **Review is drift-only.** The harness sees every PR and **stays silent by default.** It comments only when a change crosses a threshold against canon: a decision not in the plan, a contradiction of the plan of record (Linear issue + linked spec), or a divergence from a promoted Notion decision. **Blanket "review the diff" commenting is prohibited** — it trains the team to ignore the bot.
4. **Every PR must carry:**
   - a **Non-Intended Decisions** section listing choices the author/agent made that the plan did not specify (so human intent and AI improvisation are separable), and
   - enough **evidence and risk surface** to be trusted without re-derivation.
5. **Self-verify before review.** The implementer — human or agent — runs build, tests, and lint and confirms they pass *before* opening the PR. Generate tests alongside the code, not after. Don't make a reviewer catch what a test would.
6. **Work checkpoint-heavy; assume the run can fail.** Autonomous attempts land first-try only about a third of the time. Commit a clean state before a long autonomous run, and if it goes bad, restart from clean rather than wrestling it into shape. Plans, checkpoints, drift review, and easy reverts all exist because the agent is wrong often — not in spite of it.
7. **Never spec tasks.** Plans are epics; the autonomy lane beneath them is the design goal. Spec'ing tasks is the waterfall-in-a-spec-costume antipattern.

---

## 5. Async and responsiveness

- **Async-first.** Slack, email, and Git are the primary workplace. Materials, reviews, and feedback do not wait for meetings. High-value or undefined decisions earn a meeting; everything lesser is independent or async.
- **The SLA is on *unblocking*, not presence.** Be fast on anything a teammate or a waiting PR is blocked on; batch the rest. Outcomes over availability. "Always watching the channels" is the harness's job, not a human's.
- **Let fires burn.** Protect the critical 10% by deliberately under-responding to the rest.

---

## 6. Rules for agents specifically

- **Load this Constitution and any governing plan before acting.** No ratified plan? You may still proceed — as exploration, in-lane work, or a transparent `started-before-plan` exception (§4.1) — but work **checkpoint-heavy and don't run far**: a long autonomous run with no plan and no checkpoints is the worst case. Substantial / bubble-up work must not *land* until its plan is ratified.
- **Read/write only the canonical stores** (Linear, Notion, Git) per §1. Do not create new storage locations.
- **Declare provenance.** Tag agent-originated decisions so humans can interrogate them (§4.4).
- **Assume your own fallibility.** Self-verify before opening a PR (§4.5) and work checkpoint-heavy (§4.6). You are wrong often enough that a clean restart usually beats patching a bad run.
- **Improve the primitives (bi-directional loop).** When the sweep or your own work surfaces a recurring friction or a repeated manual fix, propose a skill/template update as a PR. "Don't learn it twice" is enforced by the harness writing its playbook back into itself.

---

## 7. Guardrails (non-negotiable)

- **Off-the-record exists.** Designated spaces are not captured. Never ingest or promote from them.
- **Capture is legible and reversible.** Memory is plain files in stores we control; anyone may inspect, correct, or delete what the harness believes. Canon has attributable provenance.
- **Sensitive access goes through governed tools, not raw pipes.** Reach sensitive systems through MCP servers with logging and least-privilege scopes — never a wide-open CLI. Build compliance tooling while the surface is small, not after the agent already touches everything.
- **Reconciliation obligations are surfaced and bounded.** Every transparent exception — `started-before-plan`, `pending-ratification`, `promoted-ahead-of-ratification` — opens a reconciliation issue, and the open count is surfaced in the weekly digest. Transparency without closure decays into visible-but-ignored drift, which violates §0.5 in spirit. If the backlog of unreconciled obligations grows, *closing it takes priority over starting new substantial work.*
- **The harness must earn its keep.** We eval, against our own benchmarks: is the drift-detector net-positive (catch vs. noise)? Is distillation faithful? Is promoted memory actually trusted and used? Is the reconciliation backlog shrinking? If a component isn't earning its place, it is cut like any other dependency.

---

## 8. When in doubt

Say less and surface it. An un-promoted fact, an ungoverned change, or an off-the-record signal is a reason to **pause and ask a human**, never a license to act on it as if it were canon.
