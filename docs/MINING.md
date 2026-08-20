# Mining Report — evidence behind the Itqan spec

> What was mined, what the evidence says, and the convergence map the spec is built on.
> Mined 2026-07-09 from: hadaya (docs + git history), salla-template (SPEC-CONTRACT, KNOWLEDGE),
> nadim (memory system built 2026-07-09), and past Claude Code session transcripts.
> This file is the *rationale*; `SPEC.md` is the contract.

---

## 1. The two generations in hadaya (what ran vs. what was designed)

Hadaya's workflow docs split cleanly into a **proven layer** and an **aspirational layer**.

### Proven (repeated, load-bearing, evidence of running)

| Mechanism | Evidence |
|---|---|
| **CHANGELOG-on-merge** | 3 real releases (0.1.0–0.3.0), PR-numbered entries in consistent voice, updated same-day as merges; enforced as a hard rule in CLAUDE.md ("don't defer to release time — that's how the changelog drifts") |
| **COMPASS + per-track HANDOFFs** | Live 4-track status board with status key; handoffs share one template (State / NEXT ACTION / Decisions locked / Blockers / Verify / append-only dated Session log); session logs show genuine ran-and-recorded entries incl. operational reality ("blocked by the auto-mode policy… left open pending human merge") |
| **RELEASE_PROCESS + RELEASE_REGRESSION** | Stable since June, actually followed in HANDOFF-hadaya's release log |
| **Decisions ledger** (in COMPASS) | "LOCKED — do not re-open… if one genuinely needs revisiting, change it *here* first, with a reason" |
| **archive/ discipline** | Superseded plans moved out *with the reason why* |
| **Work-logs** | Ran heavily Nov 2025→mid-June 2026, then deliberately superseded by handoff session logs — a ritual that *evolved*, not failed |

### Designed but never ran (aspirational as of 2026-07-09)

| Mechanism | Reality |
|---|---|
| `/learn` → `MISTAKES.md` → distill → `KNOWLEDGE.md` memory loop | Fully specified in 4 docs; **neither file exists in hadaya**; `/learn` is an unwired global skill. The single biggest design-vs-reality gap. |
| The 7-step scheduled loop (eval gate, auto-memory, guardrails, scheduler — stages 3–6) | All pain-gated, none built; the loop-harness spec is still to-be-written |
| Work-log TEMPLATE.md (hours, week summaries) | Abandoned — actual logs drifted to freeform PR narratives. Lesson: **capture formats must match how writing actually happens, or they die** |

### Chaos observed (what the framework must prevent)

- **Two "start here" answers**: INDEX.md says "see ROADMAP for status"; COMPASS says "read me first". INDEX is 6 weeks stale and blind to the entire new layer.
- **Four overlapping "what's next" authorities**: ROADMAP vs SPRINT_PLAN vs BACKLOG vs COMPASS — resolved on paper by the playbook ("COMPASS is state, not knowledge") but the older docs still claim authority.
- **Competing handoff patterns**: superseded root `HANDOFF.md` + untracked `.claude/HANDOFF-224.md` strays coexist with the real `docs/planning/handoffs/` system.
- **Dangling doc references**: design docs stranded on a side branch while COMPASS linked them (fixed by PR #242); a "locked" decision reading two ways across two live docs (stage-6 carrier).
- **Gen-0 strays**: 7–8-month-old one-shot prompts/personas never cleaned up.

**Root pattern behind all five:** documents were added *by accretion during discovery*, with no
single index that must stay honest, no supersede ritual, and no freshness signal. The framework's
counter-measures: one canonical entry point with a routing table (the CLAUDE.md router), an
explicit supersede rule (a doc dies by being archived-with-reason or marked superseded-by, never
by silent abandonment), and dated updates on every state doc.

---

## 2. The second instance: nadim (built 2026-07-09, independently convergent)

A deliberately *lite* memory system, built before this mining, that landed on the same roles:

| Role | Nadim file | Hadaya equivalent |
|---|---|---|
| Entry point + conventions + doc map | `CLAUDE.md` (lean router style) | `CLAUDE.md` (comprehensive monolith style) |
| Where we are / what's next | `docs/HANDOFF.md` (single track) | `COMPASS.md` + `handoffs/HANDOFF-*.md` (multi-track) |
| Why we chose X | `docs/DECISIONS.md` (D1–D8 ADRs) | COMPASS decisions ledger + ADR-ish sections in specs |
| Durable lessons | `docs/LEARNINGS.md` (dated one-liners, prunable) | designed `MISTAKES.md`→`KNOWLEDGE.md` (never ran) |
| Rules that never change | invariants in ARCHITECTURE.md, restated in CLAUDE.md | designed "invariants constitution" (stage 1, not yet extracted from KNOWLEDGE.md) |
| Session ritual | start: read HANDOFF, *verify against reality*; end: update docs in same commit as code | COMPASS checkpoint ritual (same shape) |

Two validated lessons from nadim's first day that fed the spec directly:

- **Handoffs go stale; verify against reality.** Nadim's HANDOFF claimed "no GitHub remote" while
  4 PRs sat merged on GitHub. The session-start ritual must say *trust but verify*.
- **The stacked-PR sideways-merge failure repeated twice in one day** (v0.2 stack, then PRs #6/#7)
  — proof that lessons not encoded as standing rules get re-bought. This is the strongest
  single argument for the LEARNINGS→rules pipeline.

---

## 3. The domain boundary (portable vs. per-project)

`salla-template/KNOWLEDGE.md` (782 lines of Salla/Supabase patterns) and
`salla-template/SPEC-CONTRACT.md` (whose §5–§7 standing prompts and 7 findings are mined from
*Hadaya's* churn) are **domain content, not framework**. Nadim's six invariants likewise.

The framework therefore ships **slots with contracts, not content**:
- the *shape* of a spec contract (sections + gate semantics + decision-closure test) — the
  standing prompts and findings are per-domain seeds each project mines from its own churn;
- the *slot* for a rubric/knowledge file — its content is always project- or stack-specific;
- the *slot* for invariants — every project has some; none are shared.

What IS portable, with direct evidence from both instances: the roles, the one-way knowledge
flow (raw capture → distillation → rubric → sharper specs), the rituals (session start/end,
checkpoint, release, supersede), the gate semantics (decision-closure), the guardrails, and the
delegation model.

---

## 4. Lessons mined from session transcripts & memory banks

**Meta-finding first:** the best source wasn't raw transcripts — it was the *already-curated*
per-project Claude auto-memory banks (`~/.claude/projects/…-hadaya/memory/` holds 23 distilled
feedback/project files; salla-gifts-wrapping-app holds 5 more). The auto-memory layer is a
**third live instance** of the capture→distill pattern, and it works. The framework must define
its role (personal/collaboration facts) rather than compete with it — one file-based system,
no second store (Sobhi explicitly rejected external memory tooling like claude-mem, 2026-06-25).

**Framework-relevant lessons that became spec requirements:**

- **Release ritual:** propose the version bump and wait for explicit approval before tagging —
  "never silently tag"; tags are irreversible. → release ritual, human gate.
- **Deferred work must land as a tracked backlog entry, not prose** in some doc — Sobhi had to
  repeat this until it became a standing rule. → session-end ritual checklist.
- **Retest after any code change** — "I already tested earlier" is not proof. → verify ritual.
- **Paired artifacts update together** (a doc with a presentational HTML sibling, docs with the
  code they describe) — same commit. → doc-pairing rule slot.
- **Reversibility over deletion** for might-return UI: comment out + backlog entry, don't delete.
  → standing-rules seed.
- **Commit granularity is a preference, not a law**: small related changes combine into one
  commit ("for this time combine both") — per-project CLAUDE.md carries the owner's taste.
- **Vet third-party skills one at a time behind approval** (supply-chain caution). → guardrails.
- **Page only on BLOCKED** — the operating model exists so the owner can be computer-free;
  never propose babysitting check-ins. → loop-stage guardrail.

**Assistant failure patterns (recurring across projects) → seed standing rules:**

1. Confident wrong-field/wrong-id assumptions about external APIs, *reproduced across sibling
   projects* (Salla OAuth-user id vs merchant id shipped in hadaya, then again in umnia) —
   a lesson patched once is not a lesson learned; it must become a standing prompt in the
   spec contract. → the strongest evidence for the findings→contract pipeline.
2. Real-world data shapes discovered reactively over 3–4 production-bug rounds instead of
   specced up front. → the SPEC-CONTRACT's whole reason to exist.
3. Claiming "unchanged/unaffected" in changelogs without verifying the diff's actual scope
   (caught by an external reviewer, not self-caught). → verify-before-claim rule.
4. Deferred work narrated in prose instead of tracked. → deferred→backlog rule.
5. Proceeding on an assumption when a request is ambiguous between two adjacent things
   (two buttons, two similar repos, two release paths). → confirm-referent rule.

Domain-specific lessons (RLS `WITH CHECK`, `.finally()` needs `.catch()`, RTL breakpoint
scope, tier/upsell logic) stay in their projects' KNOWLEDGE/LEARNINGS files — they are exactly
the content the framework's rubric *slot* holds, more proof the slot/content boundary is right.

---

## 4.1 Post-install evidence: agentic-os, first sustained run (2026-08-20)

**Source:** the agentic-os install (itqan installed 2026-07-27), across Stage 3 and Stage 3b —
roughly eleven tickets executed by sub-agents under lead review, each agent reading the installed
`CLAUDE.md` with the pruned standing rules in it. This is the first evidence about the rules from
watching them **operate**, rather than from the transcripts they were mined out of.

**The finding: the rules divided by the shape of their trigger, not by importance or by how
prominently they were stated.**

Followed consistently, including by fresh sub-agents that read the rules once at task start:

| Rule | Its trigger | Observed |
|---|---|---|
| `deferred-work-goes-to-backlog` | *"the moment you decide 'not now'"* | 63 backlog entries; findings landed as entries rather than dissolving into PR prose |
| `external-API-fields-are-guilty-until-verified` | *"any external API field a decision keys on"* | Shaped a spec section outright, and caught that no real `agentos.yml` existed anywhere — so the format was defined deliberately instead of guessed |
| `paired-docs-update-together` | *"before opening a PR"* | The behaviour map stayed current across every PR |
| `confirm-ambiguous-referent` | *"if you notice yourself picking one of two plausible readings"* | Invoked **by name** by a sub-agent, which flagged a spec-versus-code tension rather than silently choosing a reading |

Violated repeatedly, in the same sessions, by agents with the rule in context:

| Rule | Its trigger | Observed |
|---|---|---|
| `verify-before-claim` | *"before writing a claim"* | Roughly seven tickets shipped acceptance checks that passed for the wrong reason. The **lead** violated it twice in one day: a suite count written into a state document without running the count, and a scripted edit that deleted 50 of 61 backlog entries by slicing between two anchors 323 lines apart without asserting what lay between them |

**The mechanism.** *"Before writing a claim"* only fires once you have classified your own output
as a claim — and that classification fails precisely when you are confident, which is the state the
rule exists to catch. The four rules that held name an **event in the world**: you decided not now;
you are keying on an API field; you are opening a PR; you are choosing between two readings. None
requires you to be suspicious of yourself first.

**A second-order confirmation, from the same install.** Briefing sub-agents with the quality bar as
a *principle* ("prove every check by making it fail") produced no change across six tickets. Briefing
the next agent with **two named prior failures and two named probes to run** produced an agent that
ran the probes, found a hole in its own work, and closed it before review — the first time that class
was self-caught there. Same shape, one level up: a bar stated as a principle is advice; the same bar
stated as a trigger and a procedure is followed.

**→ Consequence:** `verify-before-claim` gains **named triggers** rather than a rewritten rule
(`rules/standing-rules.md`), and the file gains a short constraint on how future rules are written.
No rule was added — SPEC §7's bar for that is unchanged, and this evidence supports amending an
existing rule's *How to apply*, not minting a ninth.

## 5. Sources

- `hadaya/docs/research/AGENTIC_ENGINEERING_SYSTEM.MD` — the diagnosis (rework ← fuzzy specs; yield over speed)
- `hadaya/docs/planning/AGENTIC_SYSTEM_PLAYBOOK.md` — weekly model, memory spine, loop-ready criteria, stages 0–6
- `hadaya/docs/planning/COMPASS.md` + `handoffs/*` — the proven state layer
- `hadaya/CLAUDE.md`, `CHANGELOG.md`, `RELEASE_PROCESS.md`, `RELEASE_REGRESSION.md` — the proven release layer
- `salla-template/SPEC-CONTRACT.md` — gate design + 7 churn-mined findings
- `salla-template/KNOWLEDGE.md` — the rubric-slot exemplar (domain content)
- `nadim/CLAUDE.md`, `docs/{HANDOFF,LEARNINGS,DECISIONS}.md` — the lite instance
- Claude Code session transcripts (`~/.claude/projects/`) — collaboration lessons
