# INSTALL.md — the model-executed install protocol

> You are a capable AI model installing Itqan into a target project. This file is the entire
> installer — there is no CLI. Follow the phases in order. The win condition: after your single
> PR merges, a fresh session in the target project orients itself in one read of its new
> CLAUDE.md and can work correctly without asking the owner anything this system already answers.
>
> Two prime directives while installing:
> **(1) Slots, not content** — you instantiate roles and fill their slots from *this project's*
> reality (its stack, its history, its owner's answers), never by copying another project's
> content. **(2) Absorb, don't duplicate** — if the project already has docs serving a role,
> they are absorbed or superseded-with-reason (see `rituals/supersede.md`), never left competing.

---

## Phase 0 — Read

1. This repo: `PHILOSOPHY.md`, `docs/SPEC.md` §3–§4 (roles, profiles, graduation triggers),
   `rituals/*`, `rules/*`, `templates/*`.
2. The target project: its README, any existing CLAUDE.md, its docs tree, `git log --oneline`
   (recent history + rough age/size), open PRs/issues if a remote exists.

## Phase 1 — Interview the owner (short; batch the questions)

Ask only what you cannot infer. The six decisions you need:

| # | Question | Drives |
|---|---|---|
| 1 | Single track of work, or multiple parallel tracks? | HANDOFF vs COMPASS+handoffs |
| 2 | Are there releases/versions users depend on (or a store/marketplace submission)? | CHANGELOG + release ritual, or defer |
| 3 | Has a feature ever been rebuilt because a decision surfaced mid-build? Which? | SPEC-CONTRACT gates now vs deferred, and the seed findings to mine |
| 4 | Any hard invariants — rules that are *never* violated regardless of feature? | Invariants section of the router |
| 5 | Owner's working preferences not already in Claude auto-memory (commit style, PR granularity, review flow)? | Router conventions |
| 6 | Do builds get promoted to production users, and who verifies before promotion (human, suite, nobody yet)? | Release-notes ritual now vs deferred; how the feature map's Verify column is written |

Default on ambiguity: **start lite**. Files are graduated later by the triggers in SPEC §4,
and adding a file when pain arrives is cheap; retiring an unused one is chaos.

Answers may arrive pre-batched (from the owner asynchronously, or via an owner-proxy) instead
of live back-and-forth — treat them as authoritative either way, and record which questions
were answered and how in the profile ADR (Phase 4.3), so a future session can tell decided
from assumed.

## Phase 2 — Choose the profile

- **Lite** (default): router + `docs/HANDOFF.md` + `docs/DECISIONS.md` + `docs/LEARNINGS.md` +
  `docs/BACKLOG.md` + `docs/FEATURES.md`. The last two are in **both** profiles and are not
  pain-gated (SPEC §4, D11) — do not defer them to keep the install small.
- **Full** (only when the interview shows the pain *already exists*): add `COMPASS.md` +
  `docs/handoffs/HANDOFF-<track>.md` per live track, `docs/specs/` + SPEC-CONTRACT,
  `docs/BACKLOG.md`, `CHANGELOG.md` + release ritual, and split LEARNINGS into
  `MISTAKES.md` (raw) / `KNOWLEDGE.md` (rubric).
- Mixed is normal: e.g. lite + CHANGELOG because the project already cuts releases.
  Record the profile choice and its reason in DECISIONS.md as the install's first ADR.

## Phase 3 — Inventory & absorb (migration projects)

Skip if the project has no existing docs. Otherwise, for every existing doc:

1. Classify it into a role (router / state / queue / decisions / lessons / record / domain
   knowledge / dead). `git log -1 --format=%as -- <path>` gives the freshness signal.
2. **Absorb**: content that belongs to a role moves into (or is linked from) that role's file.
   Domain knowledge (stack patterns, platform lessons) stays where it is — link it from the
   router's doc map; it is content the framework only points at.
3. **Supersede**: docs whose role is taken over get the supersede treatment
   (`rituals/supersede.md`) — a header pointing at the successor, or a move to `docs/archive/`
   with a one-line reason. **No doc is left claiming an authority it no longer has** — the
   "two start-heres" failure is the specific chaos this phase exists to prevent.
4. Contradictions between existing docs: verify against reality (git, the running app), keep
   the true one, supersede the stale one, and note the finding — it's the first LEARNINGS entry.

## Phase 4 — Instantiate

Work from `templates/`. Every template marks its slots `{{like-this}}` with instructions inline.

**Step 0 — resolve itqan-internal references.** Templates and rituals refer to
`rituals/*.md`, `rules/*.md`, and `CLAUDE.router.md` — paths that exist in *this* repo, not
the target. Resolve them by profile:
- **Lite:** do not copy `rituals/` or `rules/` into the target. The router carries the
  condensed session ritual and the pruned standing rules **inline** (that's what its slots
  are for). In every instantiated file, rewrite `See rituals/…` / `rules/…` references to
  point at the relevant `CLAUDE.md` section, and `CLAUDE.router.md` to `CLAUDE.md`.
- **Full:** copy the *pruned* `rituals/` and `rules/` files into the target as
  `docs/itqan/rituals/` and `docs/itqan/rules/`, then rewrite all references in instantiated
  files to those paths. The instantiated SPEC-CONTRACT lives at `docs/specs/SPEC-CONTRACT.md`
  with feature specs beside it as `docs/specs/<feature>.spec.md`.
- Either way: after instantiation, `grep -r 'rituals/\|rules/\|CLAUDE.router' <target>` must
  only hit paths that actually resolve in the target. This is part of Phase 5.
- This applies to references you *write*, not just ones you fix: when fresh content cites
  where a rule or ritual came from, name the framework ("mined by itqan", "see the itqan
  spec"), never an itqan-internal path the target can't resolve.

1. **Router** (`CLAUDE.md` at project root, from `templates/CLAUDE.router.md`): project
   one-liner · session rituals (start/end, from `rituals/`) · doc map (routing table over the
   files you just created/absorbed) · invariants (interview Q4) · exact commands (dev, test,
   QA — *verified by running them*, not copied from a stale README) · conventions (observed
   from the code + interview Q5) · git/PR workflow · the standing rules (from `rules/`,
   pruned to what applies).
   If a CLAUDE.md already exists, merge: keep its true content, restructure to router shape,
   fix anything reality-testing disproves.
2. **State**: HANDOFF (or COMPASS + handoffs) reflecting *current actual state* — where things
   stand today, next actions, blockers. Not aspirational.
3. **Decisions**: seed with real, already-made decisions you can mine from the project
   (the profile ADR from Phase 2 is #1; add the visible big ones — stack, architecture stance).
4. **Lessons**: seed from Phase 3 findings, the project's Claude auto-memory bank
   (`~/.claude/projects/<project-dir>/memory/` — feedback-type files), and any gotchas the
   existing docs recorded. Dated one-liners, prunable.
5. **Behaviour** (`docs/FEATURES.md`, from `templates/FEATURES.md`, **both profiles**): map what
   the system does **today**, by reading the code and running it — not by reading its README,
   which describes intent and is frequently stale. Group by the surfaces the project actually
   has (screens, endpoints, commands, jobs), one row per behaviour a user could notice
   changing. Fill the `Verify` column with steps you actually ran; where you could not verify a
   row, say so in *Known gaps* rather than guessing an outcome — an unverified row asserted as
   fact is precisely the confident-wrong-answer failure this file exists to avoid.
   Seed *Deliberately not supported* from decisions you mined in Phase 4.3 and anything the
   owner mentioned rejecting. On a large existing project, **do not attempt exhaustive
   coverage in the install** — map the surfaces a session is most likely to touch, then list
   the unmapped ones in *Known gaps* with a BACKLOG entry. A partial map that is honest about
   its edges beats a comprehensive one that is quietly wrong.
   If the interview (Q6) says builds reach production users, also create `docs/releases/` and
   copy the release-notes ritual; if not, note in the profile ADR that it was deferred and
   what would trigger it.
6. **Gates** (if profile includes them): instantiate SPEC-CONTRACT with §5–§7 standing prompts
   *mined from this project's churn* — the method: `git log` for the most-rewritten files →
   what got rewritten → root cause → which gate section it strengthens. If the project is too
   young to have churn, leave the findings section empty with the mining instructions inline —
   never pad it with another project's findings.

## Phase 5 — Verify (the installer's own gate)

- [ ] Every command written into the router was actually run and worked. Where the owner
      approved skipping an expensive run (a full QA suite, a deploy), the middle tier is
      **verify-by-inspection**: cross-check the documented command against the actual
      scripts/config it invokes, and mark it as inspected-not-run in the PR body.
- [ ] The seeds were actually written, not just planned: profile ADR in the decisions file,
      lessons seeded from Phase 3 findings + the auto-memory bank, deferred items moved into
      the backlog.
- [ ] Every doc-map link resolves; every absorbed/superseded doc has its pointer.
- [ ] No dangling itqan-internal references survive (Phase 4 step 0's grep is clean).
- [ ] No two docs answer the same question (grep for orphaned "start here"/"read first" claims).
- [ ] State doc describes reality as of today (cross-check git/PRs).
- [ ] `FEATURES.md` exists (both profiles), every row's `Verify` column was actually run or is
      declared unverified in *Known gaps*, and no row asserts an outcome you did not observe.
- [ ] The map's "Last reality-tested" line names the date and the commit/version you tested at.
- [ ] Unmapped surfaces are listed in *Known gaps* **and** have a BACKLOG entry — the map's
      honesty section must not become a second, competing backlog.
- [ ] A fresh-eyes read of CLAUDE.md alone tells you: what this is, how to work on it, where
      everything lives, what never to do.

## Phase 6 — Land

One branch, one PR: `chore/itqan-install`, targeting the project's integration branch if it
has one (never `main` directly, and never opened from a long-lived branch — see
`rules/guardrails.md`, "Branch & merge discipline"). The PR body lists: profile + a pointer to the
profile ADR (don't restate it), files created vs. modified, docs absorbed/superseded (with
reasons), lessons seeded, and anything Phase 5 caught (including inspected-not-run commands).
State the feature map's coverage explicitly — which surfaces are mapped, which are listed as
known gaps, and whether the release-notes ritual was adopted or deferred. Coverage the owner
thinks is complete but isn't is the one install outcome that actively misleads later sessions.
The owner merges — the installer never self-merges. After merge, add/update the project's entry in Claude
auto-memory: one line saying the project runs Itqan and the router is the entry point.

## After install

The system maintains itself through the rituals the router now prescribes (session start/end,
supersede, distillation when it graduates). Install is done **once**; there is no update
mechanism in v1 (SPEC D4) — improvements harvest back into Itqan by hand, and future installs
benefit.
