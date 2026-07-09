<!-- profile: full -->
<!-- Keep-a-Changelog seed. Graduation trigger (SPEC §4): the first real release. The rule
     that makes this work — condensed here, full version in rituals/release.md and
     CLAUDE.router.md's git/PR workflow slot:

     Every PR that changes user-facing behavior adds its entry to [Unreleased] in the SAME
     PR, suffixed with the PR number (#NN). This keeps [Unreleased] releasable at all times.
     The release ritual only FOLDS [Unreleased] into a versioned section — it never
     originates entries at release time. Do not defer changelog writing to release time;
     that is how changelogs drift and go stale. -->

# {{project-name}} — Changelog

All notable changes to **{{project-name}}** are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Versioning policy

<!-- installer: fill from the interview (releases/versions question). If pre-1.0, state the
     0.MINOR.PATCH convention and any pre-release suffix scheme; if not yet decided, say so
     explicitly rather than leaving this section silently blank. -->

{{versioning-policy}}

---

## [Unreleased]

<!-- session: every PR with user-facing impact adds its own entry here, in the same PR,
     under Added / Changed / Fixed / Documentation, ending with (#NN). See rituals/
     release.md for how this section gets folded into a version on release. -->

### Added

### Changed

### Fixed

### Documentation
