# Ritual — Release

Condensed from a proven process (three real releases, followed each time). Applies once a
project has `CHANGELOG.md` + versions users depend on (full profile, or lite + CHANGELOG).

## Steps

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

## Why

Tags are irreversible and often trigger downstream effects (deploys, store submissions,
public release notes) — a silent tag is a mistake that can't be quietly undone. Proposing
and waiting for approval is the human gate; it is not optional and not a formality.

## Anti-pattern

Tagging on your own judgment because the bump "seemed obvious," or writing changelog entries
at release time instead of finding them already there from `[Unreleased]` — both defeat the
reason this ritual exists.
