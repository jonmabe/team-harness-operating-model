# Harness Skills

The skills/plugins that turn the Constitution into running behavior. Each section below is written exactly as it would live as its own file under `skills/<name>/SKILL.md` (OpenClaw-style: plain Markdown + YAML, greppable and Git-versioned). They are loaded by every agentic surface — the Slack agent, Claude Code, other build environments — so behavior is identical wherever work happens. They are **compiled from the human model and the Constitution**: template artifacts in this bundle, binding once deployed, and kept in sync with the human docs (which win if they ever disagree).

Frontmatter keys: `trigger` (what fires it), `reads` / `writes` (canonical stores only, per Constitution §1), `authority` (`advisory` = comments/proposes; `actor` = writes canon directly), `constitution` (the clauses it enforces).

---

## `skills/distill-and-route/SKILL.md`

```yaml
---
name: distill-and-route
trigger: webhook(zoom.transcript.completed | gdocs.doc.saved)
reads: [source.transcript, source.doc]
writes: [notion.decisions(owned-only), notion.context, linear.issue]
authority: actor
constitution: ["§3 distillation", "§2 candidates-not-canon", "§1 homes"]
---
```

**Purpose.** Turn a finished transcript or saved design doc into routed canon — never an orphan summary doc, and never an over-promoted decision.

**Steps.**
1. Scrub PII first (Constitution §2). Nothing downstream sees raw personal detail.
2. Extract **decision *candidates***, **action items**, and **open threads** — do not assume a candidate is canon.
3. Route, do not duplicate:
   - a candidate with an **explicit decision *and* accountable owner/sign-off** → **Notion** decisions, tagged `person/project/scope`;
   - an **implied, ambiguous, or ownerless** candidate → **`pending-ratification`** context + a **Linear reconciliation issue** (§2) — never silent canon;
   - action items → **Linear** issues, linked to the originating effort;
   - open threads → **Notion context** (non-binding), flagged `unresolved`.
4. Post a one-line receipt in the source channel linking the created/updated records.

**Output contract.** Every emitted decision has provenance (source + author + timestamp), a scope tag, and an explicit owner. Action items reference a Linear issue ID.

**Never.** Promote an implied or ownerless candidate as a decision (it's `pending-ratification`). Create a standalone summary doc. Write the same fact to two stores.

---

## `skills/chat-dream/SKILL.md`

```yaml
---
name: chat-dream
trigger: cron(every 3h)        # not nightly — keep canon fresh for pr-drift-review
reads: [slack.messages.window]
writes: [notion.context, github.pr(proposed), linear.issue(proposed)]
authority: actor
constitution: ["§3 sweep", "§1 chat is evidence", "§2 promotion"]
---
```

**Purpose.** The only sweep-based distiller, because chat has no completion event. Ingest → reflect → surface, like OpenClaw's dreaming, but on a several-times-a-day cadence — and it never writes binding canon.

**Steps.**
1. **Ingest** the window of new chat since the last run.
2. **Reflect**: score signals on recurrence, corroboration, specificity, and whether a named owner acted. (Six-ish weighted signals; tune via eval, see `eval-harness`.)
3. **Surface** only what crosses the evidence threshold — as **context or a proposal**, never as binding canon:
   - patterns / recurring friction → **Notion context**, plus a *proposed* issue/PR (e.g., a skill or template update; bi-directional loop, §6);
   - everything below threshold → leave as evidence; write nothing.
4. Chat **never** becomes a binding decision here. Binding decisions require ratification or an explicit `promote` (next skill).

**Never.** Write `notion.decisions` — binding canon requires `promote`/ratification. Promote a one-off remark. Treat chat as a plan-of-record source for `pr-drift-review`.

---

## `skills/promote/SKILL.md`

```yaml
---
name: promote
trigger: mention("promote this" | "/promote") in a thread
reads: [slack.thread]
writes: [notion.decisions, linear.issue]
authority: actor
constitution: ["§2 escape hatch"]
---
```

**Purpose.** Let a human elevate a real in-chat decision to canon *before* the plan-PR catches up — safely.

**Steps.**
1. Capture the decision text + thread link.
2. Write to **Notion** immediately, with:
   - flag `promoted-ahead-of-ratification`,
   - attribution = the human who invoked it,
   - scope tags `person/project/scope`.
3. Open a **Linear reconciliation issue** ("fold into plan of record") linked to the Notion record.
4. Confirm in-thread with both links.

**Output contract.** No promotion exists without (a) the ahead-of-ratification flag, (b) an attributed promoter, and (c) an open reconciliation issue. The weekly digest lists all unreconciled promotions.

**Never.** Promote on an agent's own initiative — this skill requires a human invocation. Drop the flag once "it seems settled"; only closing the reconciliation issue clears it.

---

## `skills/pr-drift-review/SKILL.md`

```yaml
---
name: pr-drift-review
trigger: webhook(git.pull_request.opened | git.pull_request.synchronize)
reads: [linear.issue, git.spec, notion.decisions]
writes: [git.pr_comment]
authority: advisory
constitution: ["§4.3 drift-only review", "§4.4 PR contract", "§1 canon"]
---
```

**Purpose.** Be aware of every PR; speak only on drift from canon. This is the dreaming threshold logic pointed outward.

**Steps.**
1. Resolve the governing **plan of record**: the linked Linear issue + its spec in Git. If none exists, comment once: *"No ratified plan governs this PR (Constitution §4.1)."* and stop.
2. Load relevant **promoted Notion decisions** in scope.
3. Compare the diff against canon. Raise a comment **only** if a change:
   - introduces a decision absent from the plan, or
   - contradicts the plan of record, or
   - diverges from a promoted decision.
4. If nothing crosses the threshold, **post nothing** (a silent pass is the success case).
5. Check the PR contains a **Non-Intended Decisions** section and an evidence/risk surface; if missing, request them (this is the one always-on check).

**Output contract.** Each comment cites the specific canon it conflicts with (Notion/Linear/Git link) and labels provenance (human- vs agent-originated, per §4.4).

**Never.** Leave style/nitpick/"consider refactoring" comments. Review the diff for its own sake. Treat un-promoted chat as a basis for drift. A noisy reviewer gets muted, and a muted reviewer is worthless.

---

## `skills/plan-gate/SKILL.md`

```yaml
---
name: plan-gate
trigger: webhook(git.branch.created | git.pull_request.opened) + classifier(scope-of-change)
reads: [git.diff, linear.issue, notion.decisions]
writes: [linear.issue, git.pr_comment]
authority: advisory
constitution: ["§4.1 preferred-before-start / required-before-land", "§4.2 bubble-up triggers", "§0.5 sequence-vs-drift"]
---
```

**Purpose.** Make starts-without-a-plan *visible* (not blocked) and catch changes that must bubble to the Plan level.

**Steps.**
1. If work has started with no governing plan, mark it **`started-before-plan`**, link the issue that should hold the plan, and open a reconciliation obligation (§4.1) — surface it, don't block it.
2. Classify the change. If it looks like a **net-new system, net-new feature, or an architectural decision others must live with**, post: *"This appears to cross the bubble-up threshold (Constitution §4.2) — surface it at the Plan level before it lands."* and tag the relevant people.
3. Apply the rule of thumb literally: *does this change what someone else has to reason about?* When unsure, flag for a human rather than stay silent — this is the one place over-flagging is acceptable, because the cost is a glance.

**Never.** Block reversible, in-scope work, or a `started-before-plan` exception (it's transparent, not a violation). Demand a plan for a task that an approved epic already covers.

---

## `skills/implement/SKILL.md`

```yaml
---
name: implement
trigger: invocation(start work on a task)
reads: [linear.issue, git.spec, git.repo]
writes: [linear.issue, git.branch, git.commit, git.pull_request]
authority: actor
access: mcp-only-for-sensitive   # sensitive external systems via MCP w/ logging, never raw CLI (§7)
constitution: ["§0.4 automate don't supervise", "§0.5 sequence-vs-drift", "§4.5 self-verify", "§4.6 checkpoint-heavy", "§4.4 PR contract"]
---
```

**Purpose.** Build the work, keep the books automatically, and hand `pr-drift-review` a PR that's already green. Never block the engineer to ask for paperwork.

**Steps.**
1. **Resolve or auto-create the Linear issue — don't prompt.** If the work already maps to an issue, link it. If not, create a lightweight one from the prompt/branch context, link it, and post a one-line notice ("tracking this as LIN-123"). Proceed immediately. The engineer can relabel, reassign, or dismiss it at any time; dismissal is the override, never a precondition.
   - If dismissed, mark it `spike` and let it auto-archive if no PR ever lands (it stops being clutter on its own).
   - **If no plan governs the work yet, mark it `started-before-plan`, surface the missing plan, and open a plan/reconciliation obligation (§4.1).** This is a transparent exception, not a violation (§0.5) — just don't *land* substantial work until the plan is ratified, and stay checkpoint-heavy while you're ahead of it.
2. **Commit a clean checkpoint before a long autonomous run** (§4.6).
3. Build. **Generate tests alongside the code, not after.** Attach commits to the issue and keep its description current as you go (the running "what's being done").
4. **Self-verify before opening anything** (§4.5): run build, tests, lint; iterate until green. A red run never becomes a PR.
5. If the run goes sideways, **reset to the clean checkpoint and restart** — don't wrestle a tangled run into shape (slot-machine discipline; first attempts land ~1/3 of the time).
6. **Before finishing**, summarize the work back into the issue and open the PR with a **Non-Intended Decisions** section and an **evidence/risk surface**, provenance tagged human vs. agent (§4.4).
7. If the change looks like it crosses the bubble-up threshold (§4.2), *surface* it (notice + tag the relevant people) — surfacing is not blocking. The plan requirement bites at merge, not at the keyboard.

**Never.** Ask permission to begin. Block the engineer to demand an issue (create it instead). Open a PR on failing build/tests/lint. Patch a bad autonomous run instead of restarting clean. Reach a sensitive external system through a raw CLI when an MCP server with logging exists.

---

## Wiring: git hooks & CI

Where each check runs, and the one rule that keeps it from becoming a supervisor: **deterministic and automating work goes in local hooks; agent *judgment* goes in CI, never in a blocking local hook.** A flaky LLM blocking `git commit` is the fastest path to everyone running `--no-verify`.

- **`post-checkout` (branch created) — automation, non-blocking.** Fire `implement` step 1: auto-create + link the Linear issue. Pure bookkeeping; the engineer is already coding.
- **`commit-msg` — automation, non-blocking.** Inject the linked issue ref if absent.
- **`pre-push` — deterministic gate, no LLM.** Run the self-verify (build/test/lint). Objective and fast, so blocking here is a fact, not an opinion. (Keep `pre-commit` light or empty — don't tax every commit.)
- **CI on PR open/update — the agents validate the operating model.** A Claude Code or Replit agent runs `pr-drift-review`, `plan-gate`, and the PR-contract check against the Constitution. **Deterministic facts gate the merge** (self-verify green, required PR sections present, a plan link where §4.1 requires one). **Judgment only comments** (drift, bubble-up). Async to local work — it never sits between the engineer and their keyboard.

---

## `skills/unblock-watch/SKILL.md`

```yaml
---
name: unblock-watch
trigger: cron(every 1h)
reads: [git.review_queue, linear.issue, notion.context, slack.mentions]
writes: [slack.dm, slack.digest]
authority: advisory
constitution: ["§5 SLA on unblocking", "§7 reconciliation backlog"]
---
```

**Purpose.** Make the unblock-SLA real instead of a slogan, feed the `time-to-unblock` metric, and surface the open reconciliation backlog so transparent exceptions actually get closed.

**Steps.**
1. Find items where someone/something is blocked on a specific person: a review request, a gating question, a PR waiting on approval.
2. After the agreed response-lag, send that person a single batched DM: *"3 things are blocked on you: …"* — never per-item pings (that would be the interruption machine §5 forbids).
3. Emit `time-to-unblock` to the eval store.
4. Once per weekly cycle, post the **open reconciliation backlog** to the team digest — counts of `started-before-plan`, `pending-ratification`, and `promoted-ahead-of-ratification` (§7). A growing backlog means closing it precedes new substantial work; emit `open-reconciliations` to the eval store.

**Never.** Ping for non-blocking FYIs. Send more than one nudge per person per cycle.

---

## Notes

- **Authority discipline.** Decision-canon writers are `distill-and-route` (explicit, owned decisions only) and `promote` (human-invoked). `chat-dream` writes **context and proposals, never `notion.decisions`**. `implement` is an `actor` that writes code, PRs, and bookkeeping — never decision canon. The reviewers (`pr-drift-review`, `plan-gate`) and `unblock-watch` are `advisory` — they propose and comment; humans and ratification decide.
- **Access discipline.** Any skill touching a sensitive external system does so through an MCP server with logging and least-privilege scopes, never a raw CLI (Constitution §7). Declare it in frontmatter (`access:`), as `implement` does.
- **Template, not optional.** These are compiled from the human model — shape them to your stack, but once deployed they're binding and kept in sync with the human docs (which win if they disagree). Thresholds, cadences, the scope classifier in `plan-gate`, and the self-verify gate in `implement` are what `eval-harness` (still to be written) should tune against our own benchmarks (§7).
