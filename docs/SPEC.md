# Itqan — Framework Spec (decision-closed)

> **Itqan** (إتقان — mastery; the perfecting of one's craft): a pluggable framework that equips
> AI models to build production-grade software on any project. This spec is decision-closed in
> the framework's own sense: every decision that would otherwise surface mid-build is recorded
> in §6 or explicitly deferred with a reason. Evidence and rationale live in `MINING.md`.
>
> Written 2026-07-09, mined from two live doc systems (hadaya full-scale, nadim lite), one
> template (salla-template), three curated memory banks, and session-transcript archaeology.

---

## §1 — What it is

A repo that **instantiates a working memory-and-workflow system into any software project**, so
that any capable model picking up the project gets: orientation in one read, the project's
decisions and lessons at hand, gates that force decision-closure before code, and rituals that
keep all of it honest. It packages what has *demonstrably run* across Sobhi's projects; the
autonomous loop remains a staged blueprint it points to, not a v1 deliverable.

**The one-line diagnosis it operationalizes** (from the hadaya design record): rework comes from
fuzzy specs upstream of code; the bottleneck is decision availability, not build capacity; the
goal is agentic **yield** (rework→zero), not speed.

## §2 — What it contains (repo layout)

```
itqan/
├── README.md               # what/why, 2-minute orientation, link to SPEC
├── PHILOSOPHY.md           # the diagnosis + 8 principles (distilled, portable half of the
│                           #   hadaya design record & playbook)
├── INSTALL.md              # the model-executed install protocol (see §6-D1)
├── docs/
│   ├── SPEC.md             # this file
│   └── MINING.md           # evidence + convergence map
├── templates/              # the six-role spine, with profile markers and {{slots}}
│   ├── CLAUDE.router.md    #   entry point: doc map + rituals + conventions (lean router style)
│   ├── HANDOFF.md          #   single-track state (lite) — State/NEXT/Session-log shape
│   ├── COMPASS.md          #   multi-track board + decisions ledger (full)
│   ├── DECISIONS.md        #   short-form ADRs, newest last
│   ├── LEARNINGS.md        #   dated, prunable lessons (lite merges MISTAKES+KNOWLEDGE here)
│   ├── KNOWLEDGE.md        #   distilled rubric slot (full; content is always per-domain)
│   ├── MISTAKES.md         #   append-only raw capture (full, loop-stage)
│   ├── BACKLOG.md          #   deferred-work tracker
│   ├── FEATURES.md         #   the behaviour map: what the system does today (both profiles)
│   ├── RELEASE-NOTES.md    #   per-release verification slice of the behaviour map
│   ├── CHANGELOG.md        #   Keep-a-Changelog seed + changelog-on-merge rule
│   ├── SPEC-CONTRACT.md    #   the gate template: §1–§4 describe, §5–§7 gate, findings slot
│   └── spec.template.md    #   per-feature spec file consuming the contract
├── rituals/                # one page each; referenced by the router template
│   ├── session-start.md    #   read router → state doc → VERIFY against reality (git/PRs/app)
│   ├── session-end.md      #   checkpoint: state+log+lessons+backlog, same commit as code
│   ├── release.md          #   propose bump → wait for approval → fold changelog → tag → notes
│   ├── release-notes.md    #   diff the behaviour map → verification steps → pre-prod gate
│   ├── distillation.md     #   raw capture → rubric graduation → delete graduated lines
│   └── supersede.md        #   how a doc dies: archived-with-reason or superseded-by header —
│                           #     never silent abandonment
└── rules/
    ├── standing-rules.md   # seed rules from mined failure patterns (§4 of MINING.md):
    │                       #   verify-before-claim · retest-after-change · deferred→backlog ·
    │                       #   confirm-ambiguous-referent · never-silently-tag ·
    │                       #   external-API-ids-are-guilty-until-verified · paired-docs-update-
    │                       #   together · comment-out-dont-delete (might-return UI)
    └── guardrails.md       # delegation model (lead validates, sub-agents execute), model
                            #   tiering, human gates (merge/tag/destructive), skill-vetting,
                            #   page-only-on-BLOCKED, no-self-merge, branch & merge discipline
                            #   (agent never merges; feature→integration→main, owner-gated),
                            #   no-op-is-not-progress
```

## §3 — The seven roles and the one-way flow (the core design)

Every instantiation, at any scale, fills seven roles. Six are the convergent structure found in
all three live instances; the seventh (**Behaviour**) was added by D10 to close a gap none of the
three had filled — see the decision for its evidence status.

| Role | Question it answers | Lite file | Full file |
|---|---|---|---|
| **Router** | where is everything, how do we work | `CLAUDE.md` | `CLAUDE.md` |
| **State** | where are we, what's next | `docs/HANDOFF.md` | `COMPASS.md` + `handoffs/HANDOFF-<track>.md` |
| **Queue** | what's decided and ready to build | "Next up" list in HANDOFF | `docs/specs/*.spec.md` (decision-closed only) |
| **Decisions** | why we chose X, don't re-litigate | `docs/DECISIONS.md` | `DECISIONS.md` + COMPASS locked ledger |
| **Lessons** | what we must not re-buy | `docs/LEARNINGS.md` | `MISTAKES.md` (raw) → `KNOWLEDGE.md` (rubric) |
| **Behaviour** | what the system does *today* | `docs/FEATURES.md` | `docs/FEATURES.md` + `docs/releases/` notes |
| **Record** | what changed, and when | git history | `CHANGELOG.md` + release process |

**Behaviour vs. Record — the distinction the seventh role exists to hold.** Record is
*delta-shaped and chronological*: what changed, in the order it changed. Behaviour is
*state-shaped and cumulative*: what is true of the system right now, regardless of when it became
true. A changelog cannot answer "does the system do X?" without replaying every entry ever
written, and a spec cannot answer it either — specs describe intent at build time, per feature,
and go stale the moment the next feature touches the same surface. `FEATURES.md` is the only file
that answers it directly, and release notes are its per-release verification slice (§3.1).

**Knowledge flows one way:** raw capture → distillation → rubric → sharper specs. One writer per
file per stage. Claude auto-memory (`~/.claude/projects/…/memory/`) is a **personal layer beside
all seven** — the owner's preferences and cross-project facts, never project state; when it and
repo docs disagree, verify against reality and fix the stale one. No second memory store, ever.

## §3.1 — Behaviour: the feature map and release notes

The role has two artifacts, and they are the same knowledge at two altitudes:

| Artifact | Shape | Lifetime | Written when |
|---|---|---|---|
| `docs/FEATURES.md` | The standing map: every user-facing behaviour the system has, grouped by surface, each with its observable outcome | Permanent, edited in place | In the **same PR** as any behavioural change |
| `docs/releases/vX.Y.Z.md` | The diff of that map for one release, plus how to verify each changed behaviour | Frozen at release | At release, by diffing the map |

**Release notes here are a pre-production verification artifact, not marketing copy and not a
changelog.** Their consumer is whoever (human or automated suite) has to confirm the build is
safe to promote: each entry names a behaviour that changed, the surface it lives on, and the
steps that prove it works. This is why they derive from the feature map rather than from
`[Unreleased]` — the changelog says *what changed*, the release notes say *what to check and how
to check it*, and only the behaviour map knows the full surface a change touched.

**Why this earns a role rather than a folder.** The understanding-debt failure it prevents is
specific to agentic building: a model can ship correct, tested, reviewed behaviour that no human
ever forms a mental model of. Nothing in the other six roles catches this — the code is good, the
decisions are recorded, the lessons are captured, and the system still drifts outside human
scope one silently-correct feature at a time. The debt compounds because each unmapped behaviour
makes the next spec slightly blinder to what already exists.

**The staleness risk, stated plainly.** `FEATURES.md` is the highest-staleness-risk file in the
spine: it is the largest, and it must change on every behavioural change rather than on a
cadence. A stale feature map is *worse than no feature map* — it produces confident wrong
answers, where absence at least produces a question. Two mechanisms defend it, and both are
load-bearing: the `paired-docs-update-together` standing rule (the map is a paired doc of any
behavioural change), and the release ritual, which reality-tests the map against the running
system before every promotion. A project that adopts the file without the release-time
verification has adopted the risk without the defense.

## §4 — Profiles and the growth path

- **Lite** (proven by nadim): router + HANDOFF + DECISIONS + LEARNINGS + BACKLOG + FEATURES. For
  solo projects, single track, no release cadence yet. (BACKLOG is in both profiles — the
  deferred-work rule depends on it existing; resolved during install #1, which found SPEC
  and templates contradicting each other on this. FEATURES is in both profiles by D11 — the
  understanding-debt pain is structural to agentic building, not project-specific.)
- **Full** (proven by hadaya): adds COMPASS + per-track handoffs, the spec queue with
  SPEC-CONTRACT gates, BACKLOG, CHANGELOG + release/regression rituals, KNOWLEDGE/MISTAKES split,
  and `docs/releases/` notes derived from the feature map.
- **Graduation is pain-gated, per file** — the install defines the triggers: a second parallel
  track ⇒ COMPASS; the first real release ⇒ CHANGELOG + release ritual; LEARNINGS grows past ~40
  lines or lessons stop being findable ⇒ split MISTAKES/KNOWLEDGE; a feature gets rebuilt because
  a decision surfaced mid-build ⇒ SPEC-CONTRACT gates; the first promotion to production users
  ⇒ the release-notes ritual on top of the already-present feature map.
- **The two exceptions to pain-gating are BACKLOG and FEATURES**, and both are deliberate: a
  rule depends on the first existing, and the pain the second answers has already been felt
  across every agentic project rather than waiting to be re-felt per project (D11). Every other
  file still earns its place by relieving a pain the project itself has hit.
- The **loop** (eval gate, auto-capture, scheduler — playbook stages 3–6) is *referenced* by
  PHILOSOPHY.md as the destination, staged behind its own felt pain. Itqan v1 ships the ground
  the loop will later stand on, not the loop.

## §5 — Assumptions validated

| Assumption | Validated how | Status |
|---|---|---|
| The six roles are project-shape-agnostic | Same structure converged independently in nadim (lite, private app) and hadaya (full, SaaS) plus the auto-memory banks | ✅ |
| Capture must be zero-schema or it dies | hadaya's hours-tracked work-log TEMPLATE abandoned; freeform PR narratives thrived; `/learn`-style MISTAKES designed-but-never-ran when it required wiring | ✅ |
| A single honest entry point prevents doc chaos | hadaya's two-"start here" drift (INDEX vs COMPASS) is exactly what nadim's router avoided | ✅ |
| Handoffs go stale; rituals must say verify-vs-reality | nadim HANDOFF claimed "no remote" while 4 PRs sat merged; sideways-merge repeated twice in one day | ✅ |
| Models can execute an install protocol without tooling | ⏭️ deferred to first install — the win condition of stage 1 (§8); if it proves unreliable, D1 falls back to a script | ✅ (install #1, nadim) |
| A behaviour map stays current enough to be trusted | ⏭️ **unvalidated** — D10 is owner-asserted, not mined; no live instance has run one yet. Falsification condition and fallback recorded in D10 | |

## §6 — Decisions (recorded; do not re-litigate silently)

- **D1 · Carrier: model-executed install, no tooling (v1).** `INSTALL.md` is a protocol the
  installing model follows: interview the owner briefly (project shape, profile, existing docs),
  instantiate templates with slots filled, *absorb* any existing docs into the roles (supersede
  ritual applied — hadaya-style accretion chaos is migrated, not duplicated), commit as one PR.
  No CLI, no plugin, no submodule in v1 — packaging as a Claude Code plugin/skill is v2,
  pain-gated on install friction. *(Rejected: git submodule — living docs can't be shared files;
  npm/CLI scaffolder — dead tooling to maintain before the protocol is even proven.)*
- **D2 · Templates ship slots, not content.** Standing prompts, findings, invariants, rubric
  content are per-project, mined from each project's own churn (the contract template includes
  *how to mine them* — the hadaya method: git-log for high-rework files → what got rewritten →
  root cause → which gate it strengthens). *(Rejected: shipping salla-template's findings as
  defaults — they'd read as noise on a journaling app.)*
- **D3 · v1 packages only what ran.** The proven set: router, state layer, decisions,
  lessons, changelog-on-merge, release ritual, supersede ritual, standing rules, guardrails,
  spec-contract gates (ran at hadaya/salla-template as stage 0). The 7-step loop, eval gate,
  auto-capture, scheduler: blueprint reference only. *(Rejected: shipping the full playbook as
  v1 — packaging never-run machinery repeats the comprehensive-system trap.)*
- **D4 · No cross-project rules sync in v1.** Projects fork the seed rules and drift freely;
  a periodic *manual* harvest back into itqan (like this mining) is the sync mechanism.
  *(Rejected: symlinks/submodule-shared rules — one writer per file breaks the moment two repos
  share one.)* Revisit when drift causes a re-bought lesson across projects.
- **D5 · Name: itqan.** Arabic, names the goal (perfected craft / production-grade), fits the
  family (nadim, hadaya, umnia).
- **D6 · Itqan governs itself.** This repo instantiates its own lite profile (router, handoff,
  decisions, learnings) at install-protocol maturity — it is instance #4 and its own first
  dogfood.

- **D7 · First install target: nadim** (closed by owner, 2026-07-09). Lite profile, clean docs —
  isolates protocol bugs from migration complexity. Hadaya is install #2 and tests the absorb
  path. *(Rejected for #1: hadaya — hardest case first conflates failure causes; fractal-code —
  no live doc system to converge with yet.)*
- **D8 · Rules seed: minimal 8, mined only** (closed by owner, 2026-07-09). The weekly operating
  model ships with the loop blueprint, not the v1 rules — it presumes scheduling machinery.
- **D9 · Visibility: private for now** (closed by owner, 2026-07-09). Nothing in v1 blocks going
  public later.
- **D10 · Behaviour is a seventh role, not a folder under Record** (closed by owner,
  2026-07-18). `FEATURES.md` answers "what does the system do today"; `CHANGELOG.md`/git answer
  "what changed, and when". Record is delta-shaped and chronological, Behaviour is state-shaped
  and cumulative — folding them into one role makes one file answer two questions, which is the
  exact "two start-heres" failure mode §3 exists to prevent, one level down. Release notes are
  the per-release verification slice of the behaviour map (§3.1), consumed by whoever tests the
  build before production — not marketing copy, and not a second changelog.
  *(Rejected: extending the Record role — cheaper and preserves "six roles, any scale", but
  conflates a cumulative doc with a delta doc. Rejected: templates + ritual with no role — fills
  the gap in practice while leaving it unnamed in the spec, so installs would drop it first
  under time pressure.)*
  **Evidence status: owner-asserted, not mined.** Unlike D1–D9, this role does not come from
  the three live instances — none of them had it. It comes from a pain the owner has felt
  directly in agentic building: a model ships correct, reviewed behaviour that no human ever
  forms a mental model of, and the resulting understanding debt compounds because each unmapped
  behaviour makes the next spec blinder to what already exists. This is a deliberate,
  flagged exception to §7's "every included rule/ritual carries mined evidence". It is honest
  to name it as such rather than to retrofit evidence. **Falsification condition:** if installs
  #3–#5 produce feature maps that go stale faster than they are read, or that no session
  actually consults, D10 is wrong and Behaviour folds back into Record.
- **D11 · FEATURES ships in both profiles from day one** (closed by owner, 2026-07-18). Not
  pain-gated, unlike every file except BACKLOG. The reasoning the owner closed on: the
  understanding-debt pain is *structural to agentic coding itself*, present from the first
  agent-written feature, so requiring each project to re-feel it before earning the file just
  buys the same lesson repeatedly — which principle 5 already forbids. Release *notes* remain
  pain-gated on the first production promotion; the map does not.
  *(Rejected: full-profile-only with a lite graduation trigger — consistent with principle 6,
  but principle 6 exists to stop machinery being adopted before its pain is felt, and here the
  pain is already felt everywhere. The rule and its exception are both recorded so a future
  session can see this was decided, not overlooked.)*

## §7 — Non-goals (v1)

- No autonomous loop, scheduler, eval gate, or auto-capture wiring (blueprint reference only).
- No vector/graph/Obsidian memory; no second store beside repo docs + Claude auto-memory.
- No multi-agent orchestration framework; the delegation model is guidance, not machinery.
- No CLI/plugin/packaging; no template versioning/update-propagation mechanism.
- Not a general methodology book — every included rule/ritual carries mined evidence; anything
  without evidence stays out until it earns entry via a project's LEARNINGS.

## §8 — Stage & build order (pain-gated)

1. **Done 2026-07-09:** SPEC.md + MINING.md committed; repo skeleton per §2.
2. **Done 2026-07-09 — payload written:** PHILOSOPHY, INSTALL protocol, templates, rituals,
   rules (Sonnet execution from this spec, Fable review; 3 integration defects found and
   fixed in INSTALL.md — itqan-internal reference resolution, contract path convention).
3. **Done 2026-07-09 — first install (win condition met):** a fresh Sonnet agent executed
   INSTALL.md cold on nadim → conformance PR (nadim #9) with zero hand-editing needed, plus
   a 6-item protocol-defect report, all fixed here same-day ("fix the protocol, not the
   output"): pre-batched interview answers, BACKLOG lite/full contradiction, don't-write-new
   itqan-internal references, seeds-actually-written check, verify-by-inspection tier,
   PR-body ADR pointer.
4. **Done 2026-07-18 — the Behaviour role (D10/D11):** seventh role added to the spine with
   `templates/FEATURES.md`, `templates/RELEASE-NOTES.md`, and `rituals/release-notes.md`;
   wired into the router template, INSTALL phases 2/4/5, and the
   `paired-docs-update-together` rule. Owner-asserted evidence, falsification condition
   recorded in D10.
5. **Stage 3 — migration install:** absorb hadaya's existing docs (INDEX/ROADMAP/strays
   superseded properly). Proves the absorb path, and is the first real test of D10 — hadaya has
   three shipped releases whose behaviour was never mapped, so its feature map must be
   *reconstructed* rather than accumulated. Also due at this maturity: itqan self-instantiates
   its own lite profile (D6). ← *you are here*
6. **Then:** harvest learnings back (D4), revisit packaging (D1) and the loop blueprint only
   when their pain is felt. Check D10's falsification condition after installs #3–#5.

## Done-means (this spec)

- [x] Every §6 decision recorded with rejected alternatives, or listed as an owner gate.
- [x] Every §5 assumption validated with evidence or deferred with reason.
- [x] Non-goals and stage explicit.
- [x] Owner closed all gates (D7–D9, 2026-07-09). Stage 1 is unblocked.
