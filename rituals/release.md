# Ritual — Release

Condensed from a proven process (three real releases, followed each time). Applies once a
project has `CHANGELOG.md` + versions users depend on (full profile, or lite + CHANGELOG).

> **Runs second.** If the project promotes builds to production users, `rituals/release-notes.md`
> runs first and must be complete: it verifies the build's behaviour against `docs/FEATURES.md`
> and produces `docs/releases/vX.Y.Z.md`. This ritual assigns and tags the version — a claim
> about behaviour that verification has already checked. Do not start step 1 with unverified
> rows outstanding.

## Steps

0. **Confirm verification is complete** — `docs/releases/vX.Y.Z.md` exists, every row has a
   result, and the owner has approved it. Skip only if the project has not yet adopted the
   release-notes ritual (no production promotion), in which case say so explicitly in the
   release PR rather than leaving the omission silent.
1. **Propose the version bump** (patch / minor / major) based on `CHANGELOG.md`'s
   `[Unreleased]` section — and **wait for explicit owner approval before tagging.** Never
   silently tag; tags are irreversible.
2. **Re-check for late entries** — anything merged after the release proposal opened that
   isn't yet in `[Unreleased]`. Fold it in before proceeding.
3. **Fold `[Unreleased]` into a versioned section** (`## [X.Y.Z] — YYYY-MM-DD`) on a release
   branch (e.g. `chore/release-vX.Y.Z-changelog`) → PR → merge.
4. **Merge the release PR with a merge commit** (not squash, not rebase) — the release
   history needs a real merge point to tag.
5. **Tag the merge commit, annotated:** `git tag -a vX.Y.Z <sha> -m "..."`, then push the tag.
6. **Create the release** (e.g. GitHub Release) using the `[X.Y.Z]` CHANGELOG section
   verbatim as the notes — the changelog is already release-ready because entries landed
   with their PRs (see `CLAUDE.router.md`'s changelog rule), not written at release time.
   Link `docs/releases/vX.Y.Z.md` from the release for the verification record; the changelog
   section is what users read, the verification file is what the team can audit later.

## Why

Tags are irreversible and often trigger downstream effects (deploys, store submissions,
public release notes) — a silent tag is a mistake that can't be quietly undone. Proposing
and waiting for approval is the human gate; it is not optional and not a formality.

## Anti-pattern

Tagging on your own judgment because the bump "seemed obvious," or writing changelog entries
at release time instead of finding them already there from `[Unreleased]` — both defeat the
reason this ritual exists.

## Known limitation — the shared `[Unreleased]` section

Step 6 works because entries land with their PRs. But they all land in the *same*
`[Unreleased]` block, so two feature branches open at once collide there — same file, often
the same insertion point — and every such pair pays a manual conflict resolution that has
nothing to do with the work. The cost is small per incident and constant in aggregate; under
parallel agent execution, where several PRs are in flight at once, it is a standing tax
(observed repeatedly across one project's go-live: every pair of concurrent doc PRs conflicted
on `[Unreleased]`).

**Intended evolution — changelog lanes.** Each PR writes its entry to its *own* fragment file
(a `changelog.d/<id>.md` "news fragment" — the changesets / towncrier shape) instead of
editing a shared section. The fold step (step 3) assembles the fragments into the
`## [X.Y.Z]` section and deletes them. PRs never touch a common file, so they cannot conflict
there; the fold turns "resolve N conflicts by hand" into a mechanical assembly an orchestrator
runs. Not yet built — captured here because the release ritual is where the assembly lands and
where a future implementer will look.
