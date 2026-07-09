# The Memory System — the playbook's missing piece, completed

> Research note, 2026-07-09. The playbook (§2) *designed* a memory spine for one project
> (hadaya) but its capture half never ran (`MISTAKES.md`/`KNOWLEDGE.md` were never created —
> see `../MINING.md` §1). On 2026-07-09 a memory system was built from scratch on **nadim**,
> independently converging on the same roles at smaller scale — and the comparison of the two
> instances (plus the already-working Claude auto-memory banks as a third) is what produced
> the generalized design now locked in `../SPEC.md` §3–§4. This note records what the
> generalization adds beyond the playbook.

## What the playbook already had right

One writer per file · one-way flow (raw capture → distillation → rubric → sharper specs) ·
COMPASS is state-not-knowledge · capture must be zero-schema or it dies · vectors/graphs are
pain-gated v2 · auto-memory is personal, never project state.

## What the nadim build added (the completions)

1. **The router role.** The playbook's spine had no entry point — hadaya's chaos (two "start
   here" answers, a 6-week-stale INDEX blind to the whole new layer) is the direct result.
   The router (a lean CLAUDE.md: doc map + rituals + invariants + conventions) is the one
   file that must stay honest, because it's loaded into every session automatically.
2. **Trust-but-verify at session start.** Handoffs go stale between sessions — nadim's claimed
   "no GitHub remote" while four merged PRs sat on GitHub. The ritual is: read the state doc,
   then *verify its claims against reality* (git, PRs, the running app) before acting. A
   staleness found is itself a lesson to capture.
3. **Profiles: the spine scales down.** The playbook's six files presume a multi-track project.
   Nadim proved four files (router, HANDOFF, DECISIONS, LEARNINGS) fill all six roles for a
   single-track project — LEARNINGS serving as merged MISTAKES+KNOWLEDGE until distillation
   pain separates them. Growth is pain-gated *per file*, not all-at-once (SPEC §4).
4. **The supersede ritual.** The playbook prevents duplicate storage but not zombie docs.
   Every one of hadaya's drift problems was a doc that died silently instead of being
   archived-with-reason or marked superseded-by. Docs must die by ritual.
5. **Reconciliation across memory layers.** When repo docs and auto-memory disagree, neither
   wins by default — reality (git, GitHub, the app) arbitrates, and the stale one gets fixed.
   This ran live on day one: auto-memory was right about nadim's remote; the handoff was wrong.
6. **Lessons must graduate into standing rules, or they get re-bought.** The sideways
   stacked-PR merge happened twice in one day *after* being written down as a lesson. Capture
   is necessary but not sufficient — the distillation target for a repeated lesson is a rule
   the router or a gate enforces, not a line in a lessons file.

## Evidence trail

- First instance (lite): `nadim/CLAUDE.md`, `nadim/docs/{HANDOFF,LEARNINGS,DECISIONS}.md`
  (nadim PRs #6, #8).
- Full-scale instance: hadaya's proven quartet (`MINING.md` §1).
- Third instance: curated Claude auto-memory banks (23 files for hadaya alone) — the
  capture→distill pattern already working at the personal layer.
- Generalization: `../SPEC.md` §3 (six roles, one-way flow), §4 (profiles, graduation
  triggers).
