> **Provenance:** copied 2026-07-09 from `hadaya/docs/planning/AGENTIC_SYSTEM_PLAYBOOK.md`
> (canonical there through 2026-07-09; **itqan is the canonical home going forward** — hadaya
> keeps its copy as the operating instance). Status relative to itqan v1: the weekly operating
> model, 7-step loop, and stages 3–6 are the **blueprint layer** — referenced, not packaged
> (SPEC D3/D8); the memory-spine section (§2) is completed and generalized by
> `docs/research/MEMORY_SYSTEM.md` and SPEC §3–§4.

# Agentic System Playbook — from design record to weekly operating system

> **This is the operational guide.** It consolidates four documents into one step-by-step
> path: `docs/research/AGENTIC_ENGINEERING_SYSTEM.MD` (the design record and diagnosis),
> `docs/research/BUILD_PROCESS.html` (gstack adopt/skip boundaries),
> `my-personal-website/content/artifacts/loop-engineering.html` (loop anatomy, cost, brakes),
> and `docs/planning/handoffs/HANDOFF-loop.md` (the staged build order). Those remain the
> rationale; this doc is what you *do*.
>
> **Created:** 2026-07-07 · Status: v1 — amends HANDOFF-loop's stage 6 carrier (see §4, Stage 6).

---

## 0. The target operating model

The goal, stated as a week:

| Day | You | The system |
|-----|-----|------------|
| **Mon** | Planning session: pick features, run SPEC-CONTRACT, close every §5–§7 gate | — |
| **Tue** | Finish closing gates. Queue 2–4 decision-closed specs in COMPASS. Kick off the loop. | First run starts (cloud or local) |
| **Wed–Thu** | **Computer-free.** Monitor on phone. Answer BLOCKED pages only. | Discover → build → eval → memory → notify, one spec at a time, inside hard caps |
| **Fri** | Verify, test, release: review PRs, run the regression smoke, merge, cut the release | — |

The shape follows the core diagnosis: **rework comes from fuzzy specs upstream of code**, and
**the bottleneck is decision availability, not build capacity**. So the week frontloads all
decisions into Mon/Tue, and everything the system touches Wed–Thu is *execution of already-made
decisions* — never invention. Friday is human judgment where it's irreplaceable: verification
and release.

**No babysitting** is not achieved by trusting the model. It's achieved by three things working
together: (1) closed specs — the loop cannot invent scope that isn't there; (2) hard brakes —
turn caps and spend caps convert runaway sessions into pages; (3) a notify step that makes
"BLOCKED — needs you" a phone message, not a discovery.

---

## 1. The loop (the system in one line)

```
Spec → Build → Eval → Memory → Knowledge → (sharper) Spec → …
```

At runtime this unrolls into the 8-step sprint loop:

```
1 TRIGGER   scheduled wake-up (no human at keyboard)
2 DISCOVER  read the loop queue → next `spec-closed` row → write `building` to CLAIM it (a lease)
            before any work; none qualifies? → page + halt clean. A row already `building` is a
            live claim — never re-picked; still `building` on a later TRIGGER = a crashed/hung
            run → page, don't silently re-run (front-end twin of step 7).
3 LOAD CTX  inject KNOWLEDGE.md (rubric) + the invariants constitution + the spec
4 BUILD     plan → implement → review → qa → SHIP, against the closed spec only
5 EVAL      diff checked vs spec + rubric (cheap model); fail 3× → BLOCKED → page
6 MEMORY    auto-append what eval caught to MISTAKES.md (no asking)
7 STATE     auto-write the run's queue row (→ `shipped` / `blocked`) AND append the track's
            HANDOFF log — no asking. Symmetric with MEMORY.
8 NOTIFY    phone message: "Shipped: PR #NN" or "BLOCKED: <where, why>"
```

The loop is self-improving because step 6 feeds step 3 of every future run: eval writes the raw
log, a periodic distillation pass graduates durable lessons into KNOWLEDGE.md, and the next spec
is written against a sharper rubric. That pipeline — not any clever component — is the memory
system.

**Step 7 (STATE) is not bookkeeping — it is what makes the loop advance.** The v1 design automated
*learning* capture (step 6 → MISTAKES.md) but left *state* capture (the queue, the handoff) as a
manual human ritual. That is fine attended and fatal unattended: a run ships PR #NN, yet the queue
still marks the spec queued and the router still points at the old work, so the next TRIGGER's
DISCOVER re-reads stale state and can re-pick finished work. Learning advances; state doesn't. So
STATE is a mandatory final step, symmetric with MEMORY — which requires the queue to carry a
**machine-updatable status field** an agent can flip one cell of, not prose an agent must rewrite.
The human checkpoint ritual survives for attended sessions; step 7 is its unattended twin.

**Shipping conventions (step 4 SHIP) — no re-invention.** Every builder — human, attended session,
or unattended run — ships the same way, following the project's existing shipping guide rather
than improvising: branch-per-spec off the integration branch, only this task's files staged, small
focused commits, a changelog entry for anything user-facing, one PR. The loop **opens** the PR and
pages; **a human merges** — the loop never merges its own work. If a convention is missing or
unclear, that gap is fixed in the shipping guide *first* — a builder never ships against an
undocumented convention.

> **Instance note (2026-08-04):** steps 2/7 and the shipping conventions above were back-ported
> from the `salla-apps` operating instance, where they were added 2026-07-23 and had been running
> since. This canonical copy still described the 7-step loop for twelve days — the exact
> silent-drift failure the framework's own supersede ritual exists to prevent, caught only when
> the two copies were diffed. It is the argument for pointing at a canonical doc rather than
> copying it.

---

## 2. The memory spine (one system, six files, one-way flow)

Today memory is split across the docs folder and Claude auto-memory with no defined flow. This
section fixes the roles. **Rule: each file has one writer per stage, and knowledge flows in one
direction** — raw capture → distillation → rubric → sharper specs. Nothing is stored twice.

| Layer | File | Written by / when | Read by / when |
|-------|------|-------------------|----------------|
| **Orientation (state)** | `docs/planning/COMPASS.md` | **Step 7 STATE, automatically** every run — plus the human checkpoint ritual for attended sessions | Every session/run, first thing (step 2 DISCOVER) |
| **Per-track state** | `docs/planning/handoffs/HANDOFF-*.md` | **Step 7 STATE** — the session/run working that track | When the track is opened |
| **Work queue** | `docs/specs/*.spec.md` (decision-closed) | You, Mon/Tue planning | Step 2 DISCOVER picks the next one |
| **Rubric (distilled)** | `KNOWLEDGE.md` + invariants constitution | Distillation pass (Friday, or when MISTAKES.md grows) | Step 3 LOAD CTX + step 5 EVAL — binds writer and reviewer |
| **Raw capture** | `MISTAKES.md` (append-only, no schema) | Step 6 MEMORY, automatically via `/learn` | Distillation pass only |
| **Personal prefs** | Claude auto-memory (`~/.claude/projects/.../memory/`) | Claude, ambient | Ambient — *your* preferences and cross-project facts, never project state |

Boundary rules that keep this from becoming a write-only graveyard:

- **COMPASS is state, not knowledge.** What's next and where things stand — never lessons.
- **Specs are the queue.** A spec that isn't decision-closed does not enter `docs/specs/` —
  it stays a draft in SPRINT_PLAN until its gates close.
- **MISTAKES.md is append-only and unstructured.** The moment capture requires schema or
  asking, it stops happening. Distillation is where structure gets added.
- **One rubric binds writer and reviewer.** Build (step 4) and eval (step 5) both load
  KNOWLEDGE.md. This is what ended the Copilot↔CC thrash: the rubric arbitrates.
- **Vectors / graphs / Obsidian are a v2 problem.** Reach for them only after feeling
  "I documented this but can't find it." Not before.

---

## 3. When is a spec "closed enough" for the loop?

(This closes the open §6 gate from HANDOFF-loop: *compass closed-enough criteria*.)

A spec is **loop-ready** when all five hold:

1. **SPEC-CONTRACT DoD is checked** — §1–§4 describe it; every §5 assumption validated or
   deferred *with reason inline*; every §6 decision recorded; §7 checked against planned queries.
2. **Done-means is verifiable by command** — tests/lint/type-check/build that the loop can run
   itself. "Looks right" is not a done-means.
3. **Non-goals and stage are explicit** — the two places fuzzy specs leak (scope creep, wrong-
   stage gold-plating).
4. **COMPASS row points at it** with status `spec-closed`.
5. **The decision test passes:** read the finished spec and try to ask "but what about X?"
   where X would change the code. If you can, it's not closed.

The loop's DISCOVER step checks these mechanically; anything failing → not picked up, and if
*nothing* qualifies → "plan session needed" page + clean halt. **This gate is the whole
anti-babysitting mechanism** — the loop only ever executes thinking that's already been done.

---

## 4. The build-out, step by step (stages gated on felt pain)

Each stage unlocks when the previous layer *demonstrably hits a wall* — not on a calendar.
Building stage N+1 before stage N is validated is the all-at-once trap.

### Stage 0 — Spec contract ✅ done
`salla-template/SPEC-CONTRACT.md` exists, seeded with the 7 findings mined from Hadaya's churn.

### Stage 1 — Invariants constitution *(next; docs-only, safe now)*
Lift the durable invariants out of `KNOWLEDGE.md` into one page beside
`salla-template/SPEC-CONTRACT.md`: reverse-trial tier logic, "merchant sees only own data,"
webhook idempotency, signature-verify-first, the RLS checklist, encrypt-tokens-at-rest.
**Done-means:** one page, rarely-changing, every future spec's §6 can reference it instead of
re-deciding. *(This is the "product layer: thin & durable" half — user+job and slice order stay
in COMPASS/SPRINT_PLAN.)*

### Stage 2 — COMPASS as the loop's backlog *(mostly done)*
COMPASS already is the backlog of decision-closed specs. Remaining: adopt §3's loop-ready
criteria and add a `spec-closed` status to track rows so DISCOVER can pick mechanically.
**Done-means:** you can answer "what would the loop build tonight?" by reading the table alone.

### Stage 3 — Pre-commit eval gate *(build when the review thrash still hurts after specs land)*
A cheap-model (Haiku) pass inside the CC session, before commit. Four checks in priority order:
① spec conformance (scope drift) → ② rubric violations from KNOWLEDGE.md (mechanical, binary)
→ ③ stage-aware smells (MVP defers the rate-limit; hardening blocks on it) → ④ incidental bugs
(advisory). Must **not** invent standards outside spec+rubric or reopen closed §6 decisions.
**Done-means:** the fetch-Copilot-comments-triage-fix loop is dead; PR review becomes a cheap
second opinion.

### Stage 4 — Auto-capture memory *(build when documenting still requires asking)*
`MISTAKES.md`, append-only, written by the eval gate automatically. `/learn` already exists —
wire it as the writer. Add a Friday distillation ritual: read MISTAKES.md, graduate durable
lessons into KNOWLEDGE.md, delete the graduated lines.
**Done-means:** a lesson caught on Wednesday appears in the rubric that governs next Monday's
spec, with zero "please document this" prompts from you.

### Stage 5 — Guardrails *(before any unattended run)*
The five brakes, all cheap to set:

| Brake | Setting |
|-------|---------|
| Hard turn cap | 10 agent turns per sprint → page + halt |
| Daily spend cap | $10/day in the Anthropic Console, set *before* the first run |
| Model tiering | Haiku for eval, Sonnet/Opus for build — reasoning depth only where it earns its cost |
| Plan before build | planner stage always runs first; scope problems cost tokens in planning, rewrites mid-build |
| Closed spec only | §3's gate — the spec contract and the turn cap are the same mechanism, expressed twice |

Plus two operational rules already in force: **the loop never merges its own PRs** (human review
is the Friday job), and **a no-op run (changed nothing) is detected and reported as no-op, not
progress.**

### Stage 6 — The scheduler *(last; dry-run first)* — **carrier amended**
HANDOFF-loop specified a GitHub Action. Since then, Claude Code itself grew the cheaper carrier,
and it matches the phone-monitoring goal better:

- **v1 carrier: scheduled cloud agents (`/schedule` routines).** Cron-scheduled Claude Code
  sessions running in the cloud — zero infra to build, no CI secrets to manage, and sessions
  are **visible and steerable from the Claude mobile app**, which is exactly the Wed–Thu
  requirement. `/loop` (self-pacing) covers the intra-day cadence within a session;
  push notifications cover "Shipped / BLOCKED."
- **v2 carrier: the GitHub Action** — only if routines hit a real wall (tool access, repo
  auth, runtime limits). The 7 steps, brakes, and halt-clean semantics are identical; only
  the trigger changes. Telegram (bot + secrets) also lands here if the mobile app's
  notifications prove insufficient.

**Unchanged from HANDOFF-loop:** ships **dry-run first** — the first scheduled runs log what
they *would* do (spec picked, plan produced, no commits) until the caps and halt-paths are
observed working. **Done-means:** a "no closed spec" run pages the phone and halts with no side
effects; a real run ends in a PR link on your phone.

---

## 5. The weekly rituals (the scripts you actually follow)

### Monday–Tuesday: planning with closed specs
1. Read COMPASS. Update track rows from Friday's release.
2. Pick the next 2–4 features (a backlog of closed specs beats a faster agent).
3. For each: run the SPEC-CONTRACT — `/office-hours` or `/plan-eng-review` to force
   assumptions out, then fill §1–§7. Validate §5 assumptions *against the real platform*
   (probe, doc citation, recorded payload) — not after.
4. Write each as `docs/specs/<feature>.spec.md`; mark its COMPASS row `spec-closed`.
5. Kick off: start the routine (stage 6) or, pre-stage-6, open a cloud session per spec and
   point it at COMPASS. Worktree/branch isolation per spec.

### Wednesday–Thursday: computer-free monitoring
- Notifications arrive on your phone. Three message types, three responses:
  - **"Shipped: PR #NN + eval summary"** → nothing. Friday's queue.
  - **"BLOCKED: <step, reason>"** → reply in the mobile app to unblock (a decision only you
    can make), or leave it halted — a halted loop is a safe loop.
  - **"No closed spec — plan session needed"** → the queue ran dry; that's Monday's input,
    not an emergency.
- Never SSH to find out what happened. If you have to, the notify step failed — fix *that*.

### Friday: verify → test → release
1. Review the week's PRs (human judgment; the loop's eval summary is the reading guide).
2. Run the regression smoke (`docs/planning/RELEASE_REGRESSION.md`).
3. Merge, then cut the release per `docs/planning/RELEASE_PROCESS.md`.
4. **Distillation pass:** MISTAKES.md → KNOWLEDGE.md (stage 4's ritual).
5. **Checkpoint ritual:** update COMPASS rows + handoff logs. Monday starts oriented.

---

## 6. Adopt / skip (tools earn their place by relieving felt pain)

**Adopt now:** `/office-hours` + `/plan-eng-review` (assumption-forcing front end) ·
`/review` + `/codex` (two reviewers, one rubric) · `/qa` (integration bugs TDD can't catch on
Salla) · `/learn` (the memory writer) · `/schedule` + `/loop` (stage 6 carrier) · worktrees
(one per in-flight spec).

**Skip for now:** parallel 10–15× sprints (premature until one sprint ships clean — parallel
sloppiness) · vector/graph memory (v2, pain-gated) · multi-agent FE/BE/DB orchestration ·
`/design-shotgun` and the taste suite (irrelevant to Salla backend work) · throughput
scoreboards (the metric is **rework-to-zero, not lines-per-day** — agentic *yield*, not speed).

---

## 7. This week's concrete next actions

Ordered; nothing here pulls focus from shipping Hadaya (COMPASS Track 1 stays top priority):

1. **Human: merge PR #231 + #232** (Track 1 — gates everything else).
2. **Write the invariants constitution** (Stage 1 — one page, docs-only, safe now).
3. **Write `docs/specs/scheduled-loop-harness.spec.md`** from SPRINT_PLAN draft C, closing its
   §6 gates with the values in this playbook (turn cap 10 · $10/day · Haiku eval / Sonnet-Opus
   build · closed-enough = §3 above · halt-clean writes a dated line to the handoff + COMPASS).
4. **One manual dry-run of the full week** on a small real feature (fractalcode v1 variant work
   is the ideal first job): you play the scheduler by hand, Mon-spec → cloud-session build →
   `/review`+`/qa` → Fri release. This validates every seam before any automation exists.
5. **Only after #4 ships clean:** stage 5 brakes, then stage 6 as a dry-run routine.

---

## 8. Principles (the through-line, kept visible)

1. Root cause of rework is upstream — fix the spec layer, not the build layer.
2. The bottleneck is decision availability, not build capacity.
3. Decision-closure, not completeness, makes a spec good.
4. One rubric binds writer and reviewer — it ends the negotiation.
5. Memory makes loops self-improving; the raw log is auto-written, the rubric is distilled.
6. Pain-triggered upgrades, not date-triggered; comprehensive systems are avoidance.
7. You designed the loop. Let it run — it knows when to page you.
