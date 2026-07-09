> **Provenance:** copied 2026-07-09 from `hadaya/docs/research/AGENTIC_ENGINEERING_SYSTEM.MD`
> (canonical there through 2026-07-09; **itqan is the canonical home going forward** — hadaya's
> copy is the historical original). This is the upstream diagnosis the itqan spec builds on.
> Where this record and `docs/SPEC.md` disagree, SPEC wins (it post-dates and supersedes on
> packaging decisions — e.g. D3 scopes v1 to proven mechanisms only).

# Agentic Engineering System — Design Record
 
A capture of the system designed for building Salla apps faster with less
rework. The throughline: **rework comes from fuzzy specs upstream of code, not
from bad code or weak review.** Every decision below follows from that.
 
---
 
## The core diagnosis
 
Hadaya took ~6 months with significant rework. The rework did **not** come from
sloppy code or missing review — it came from **fuzzy specs**: decisions deferred
until the code forced them, then rewritten to match what should have been decided
up front.
 
This single finding reorders everything. The instinct is to build a review/eval
factory first (the IndieDevDan default). But a reviewer checks "is this code
correct against the spec" — and the problem was that *there was no firm spec to
check against*. The review factory would have caught almost none of the actual
pain. **The fix is upstream of the build, not inside it.**
 
A corollary worth keeping visible: the goal is not *agentic speed* (parabolic
output). More output from a fuzzy spec is just faster sloppiness. The goal is
**agentic yield** — usable code per unit of effort, with rework driven toward zero.
 
---
 
## The loop
 
The five components first sketched (Eval, Memory, Prompts, Knowledge, Workflow)
are not five parallel projects. They are **one loop with a missing front end**:
 
```
Spec → Build → Eval → Memory → Knowledge → (sharper) Spec → …
```
 
- **Spec** — pin the decisions before code. *The missing front end. The
  diagnosed root cause. The cheapest piece to build.*
- **Build** — CC writes against the rubric.
- **Eval** — a gate checks the diff against the *same* rubric.
- **Memory** — the gate logs what it caught.
- **Knowledge** — the log is periodically distilled back into the rubric.
- → the next spec is sharper.
The loop is self-improving not because any component is clever, but because the
rubric that governs **Build** and **Eval** is *fed by* what Eval catches. The
single source of truth for "what good means" is `KNOWLEDGE.md`. The Copilot↔CC
thrash happened because the writer and the reviewer were working from different
scripts; binding both to one rubric ends the negotiation.
 
---
 
## Component verdicts
 
**Eval — validated, but two machines conflated.** "Review the diff against rules"
(a cheap, high-value *gate*) is distinct from "learn from what review caught" (a
hard *loop*). Build the gate first. The current Copilot↔CC thrash isn't an
idealism problem — it's that nothing arbitrates between writer and reviewer. The
fix is a shared rubric, which already exists scattered through `KNOWLEDGE.md`.
 
**Memory — validated need, but the trap.** "Graphs? vectors? Obsidian?" is the
wrong first question — that's premature storage-architecture. Most memory systems
are write-only graveyards. The real current problem is that documenting requires
*asking* CC, so it doesn't happen. The smallest fix: an append-only file the
eval gate writes to *automatically*. Reach for vectors only after feeling the
pain of "I documented this but can't find it."
 
**Prompting & context engineering — not a component, a practice.** A skill you
sharpen continuously, not a subsystem you stand up. The one buildable artifact in
it is the spec scaffold — fold that into the Spec layer; treat the rest as craft.
 
**Knowledge — the destination, not a starting point.** Self-improving knowledge
is *emergent* — it's what Eval + Memory produce over time. You can't author it
first. `KNOWLEDGE.md` kept alive as the eval rubric *is* the v0. Memory is the
raw log; knowledge is the distilled rubric. Same pipeline, two stages.
 
**Workflow — contains the highest-leverage item, mis-filed.** Multi-agent
FE/BE/DB orchestration and gstack team-leads are the *last* thing to build —
orchestrating agents over fuzzy specs is just parallel sloppiness. But buried in
this bullet was "strict spec creation process" — the direct fix for the root
cause. It belongs at the *front* of the system, not the bottom of component #5.
 
---
 
## Build order — gated by felt pain, not calendar
 
1. **Spec scaffold** — next. Maps to the root cause, nearly free, sandbox first.
2. **Pre-commit eval gate** — when the Copilot thrash still hurts after specs land.
3. **Auto-capture memory** — when documenting still requires asking. Flat file, no schema.
4. **Parked** — vectors, knowledge engine, multi-agent orchestration. The 16
   starred repos are *reference material for this stage*, not a syllabus to mine now.
Each stage is unlocked only when the previous layer demonstrably hits a wall.
Building stage 2 before stage 1 is validated is the all-at-once trap rebranded.
 
---
 
## The three-layer chain (Spec → Build, made predictable)
 
Features don't fall from the sky — business logic sits upstream. But the upstream
layer's failure mode is the *opposite* of the feature layer's. Feature specs fail
from too *little* decision-closure; business-logic planning fails from too *much*
(big-design-up-front that goes stale on contact with code). So the layers have
different philosophies:
 
| Layer | Philosophy | Artifact | Changes |
|-------|-----------|----------|---------|
| **Product** | Thin & durable | Invariants (constitution) + loose feature map | Rarely |
| **Feature** | Thick & strict | SPEC-CONTRACT (decision-closed, gated) | Per feature |
| **Build** | Mechanical | CC + gstack executing the closed spec | Continuously |
 
A feature needs exactly three things from upstream to not be fuzzy:
1. **Which user, which job** — or scope is arbitrary.
2. **The invariants it must not violate** — the rules true regardless of feature
   (reverse-trial tier logic, "merchant sees only own data", webhook idempotency).
3. **Where it sits in the slice order** — what must exist first.
User+job, invariants, sequence. Anything more upstream is the BDUF trap. These map
onto spec-kit's `constitution` (durable invariants) and `specify` (user+job+scope).
The gap neither spec-kit nor the contract currently owns: turning a fuzzy product
idea into a *correctly-ordered set of carvable features*. That's the feature map —
build it only when more than one feature competes for "next."
 
---
 
## The spec contract (the front end)
 
A spec is **good** when it has forced every decision that would otherwise surface
mid-build — *decision-closure*, not completeness. The test: if you can read the
finished spec and still ask "but what about X?" and X would change the code, the
spec failed.
 
Key design choices:
- **A hard gate, not a soft template.** §6 (Open questions) must be closed or
  consciously deferred before any code. The friction is the feature.
- **Assumptions separated from decisions.** An assumption is an unverified belief
  about Salla/Supabase (e.g. *does `product.updated` fire for inventory?*) — needs
  *validation*. A decision is a chosen business rule (reverse-trial mapping) —
  needs *recording*. They fail differently, so they're separate sections.
- **Non-goals and stage are explicit.** Where fuzzy specs leak: unsaid scope creep,
  and optimizing for the wrong stage (gold-plating an MVP, or shipping fragile).
- **Git-mining slots left empty on purpose.** §5/§6 only contain examples liftable
  from `KNOWLEDGE.md`; the real content comes from mining Hadaya's churn (the
  rewritten features) — that's what makes the contract *yours* vs. generic.
Sections: Feature · Outcome · Done-means (acceptance) · Data shape (inherits
KNOWLEDGE.md §6) · Salla surfaces · Assumptions-to-validate · Open-questions GATE
· Non-goals · Stage.
 
---
 
## The pre-commit eval gate (stage 2 — design target)
 
Checks the diff against the spec it came from, plus the shared rubric. **Not** a
general "is this good code" reviewer — that recreates idealist-Copilot. Four
checks, in priority order:
 
1. **Spec conformance** — did it do §1–§2, touch only §3's data shape, respect
   §7's non-goals? Catches scope drift. Nothing else matters if it solved the
   wrong problem.
2. **Rubric violations from KNOWLEDGE.md** — signature-verify-first, the RLS
   checklist, upsert-for-idempotency, admin-client misuse. Binary, mechanical.
3. **Stage-aware smell detection** — reads §8 and flags blocking vs. note-for-later
   accordingly. MVP defers the rate-limit; hardening blocks on it. Stops the
   nag-about-everything failure.
4. **Genuine bugs the spec didn't anticipate** — advisory, leans on model ability.
Must NOT: invent standards outside spec+rubric, or reopen decisions §6 closed (a
conscious deferral is a known, not a finding). Runs **pre-commit in the CC session**
so the fetch-comments-validate-fix loop dies; Copilot-on-PR becomes a cheap second
opinion, not the primary gate. Cannot exist before the spec does — a gate with no
spec to check against is just Copilot with extra steps.
 
---
 
## Tooling decisions
 
**spec-kit** (`github/spec-kit`) — a mature spec-driven-development pipeline:
`constitution → specify → clarify → plan → tasks → implement`, works with CC. Its
`clarify` step is literally a decision-closure gate; its philosophy matches this
system. **Verdict: adopt as the *pipeline*, but not first.** It's generic — knows
nothing about Salla. Its **presets** system exists to override templates with
org-specific standards: *your spec contract is the Salla preset that rides inside
spec-kit.* Don't choose between them; the contract is the template, spec-kit is the
carrier. Wire it in only when the *ceremony* of running the contract by hand becomes
the felt friction.
 
**gstack** (`garrytan/gstack`) — a **build-side** sprint/agent workflow. Already in
use on Umnia. It lives entirely inside the Build layer, so it's not part of the
Spec-vs-Build decision at all. Keep it where it is; don't bundle it into spec
tooling.
 
**The 16 starred repos** — reference material for stage 4+, not a syllabus to mine
now. Triaging all of them up front is the comprehensive-system avoidance trap.
 
---
 
## Next-week scope (held to one thing)
 
1. **Lift the invariants constitution** out of `KNOWLEDGE.md` into one page — the
   durable, reusable half of the product layer. Cheap, high-reuse, won't go stale.
2. **Mine Hadaya's churn** (~30 min, timeboxed): `git log` for high-rework files,
   find 2–3 rewritten features, reduce each to *what got rewritten → root cause →
   which contract section it strengthens.*
3. **Run the spec contract on ONE real Umnia feature** — the win condition. Prove it
   catches a decision you'd otherwise have deferred.
Not next week: the eval gate, the memory file, the feature map, spec-kit adoption,
repo triage. Each waits for its pain.
 
---
 
## Principles (the through-line)
 
- Root cause of rework is upstream — fix the spec layer, not the build layer.
- Comprehensive systems are avoidance — start with the smallest slice that resolves felt pain.
- Decision-closure, not completeness, is what makes a spec good.
- Pain-triggered upgrades, not date-triggered.
- The rubric is one source of truth, binding writer and reviewer alike.
- Tools earn their place by relieving a pain already felt — never adopted preemptively.
- Different layers, different philosophies: product thin, feature strict, build mechanical.
