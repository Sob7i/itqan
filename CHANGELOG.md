# itqan — Changelog

All notable changes to **itqan** are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Versioning policy

Pre-1.0: `0.MINOR.PATCH`. `MINOR` bumps for new roles, rituals, or guardrails that change how
an install behaves; `PATCH` for protocol fixes, doc corrections, and other changes that don't
add or remove a role. 1.0.0 is reserved for the point the seven-role spine and install protocol
are considered stable across multiple real installs.

---

## [Unreleased]

### Added

### Changed

### Fixed

- **Back-ported the loop's `STATE` step and shipping conventions into the canonical playbook**
  (`docs/research/AGENTIC_SYSTEM_PLAYBOOK.md`). The canonical copy still described a **7-step**
  loop while the `salla-apps` operating instance had been running the **8-step** version — with
  the mandatory step-7 `STATE` write-back, the DISCOVER lease on `building` rows, and the explicit
  step-4 SHIP conventions — since 2026-07-23. The canonical doc was twelve days behind its own
  instance. Recorded inline in the playbook as evidence for pointing at a canonical doc rather
  than copying it, since a copy that drifts silently is the failure mode `rituals/supersede.md`
  exists to prevent.

### Documentation

---

## [0.1.0] — 2026-07-19

First tagged release — the decision-closed framework spec, the Stage 1 payload, Stage 2
protocol fixes, and the Behaviour role, promoted from `develop` to `main` in #3.

### Added

- Framework spec (`docs/SPEC.md`) and mining evidence (`docs/MINING.md`): the decision-closed
  itqan v0 framework.
- Stage 1 payload: `PHILOSOPHY.md`, the `INSTALL.md` install protocol, the seven-role template
  spine (`templates/`), rituals (`session-start`, `session-end`, `distillation`, `supersede`,
  `release`), `rules/guardrails.md` and `rules/standing-rules.md`, and the canonical research
  docs under `docs/research/`.
- **Behaviour role** (D10/D11): `rituals/release-notes.md`, `templates/FEATURES.md` (the
  behaviour map, both profiles), and `templates/RELEASE-NOTES.md` (pre-production verification
  derived by diffing the map). Answers "what does the system do today?" — a gap none of the
  original six roles covered.
- **Branch & merge discipline** in `rules/guardrails.md` (owner-stated): an agent never merges
  — not its own PR, not anyone's; an agent never opens a PR from a long-lived branch
  (`develop`/`main`) unless the owner explicitly asks; `main` is reached only by the owner,
  only from the integration branch, only after a release.
- MIT `LICENSE`, ahead of going public.
- `docs/dashboard.html` — a self-contained visual overview of the framework (no build step, no
  external assets).

### Changed

- `rituals/release.md` gains step 0 (confirm `rituals/release-notes.md` verification is
  complete before tagging) and links the verification file from the GitHub Release.
- `rules/standing-rules.md`: the paired-docs-update-together rule extended with the behaviour
  map as its highest-stakes instance — a behaviour change updates `FEATURES.md` in the same PR.
- `INSTALL.md` and `docs/SPEC.md`: protocol fixes from the first real install's defect report
  (nadim #9).

### Fixed

- Accessibility: `lang`/`dir` attributes added to the Arabic title span in
  `docs/dashboard.html`.
- `README.md`: principle count corrected from 8 to 9 after the Behaviour role addition.

### Documentation

- `README.md` updated across all stages: the seven-role list, the install → session →
  release flow, and current status.

[Unreleased]: https://github.com/Sob7i/itqan/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Sob7i/itqan/releases/tag/v0.1.0
