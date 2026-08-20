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

- `docs/MINING.md` gains **§4.1 — post-install evidence from the agentic-os install**, the first
  evidence about the standing rules from watching them *operate* across ~11 sub-agent tickets
  rather than from the transcripts they were mined out of. The finding: the rules divided by the
  **shape of their trigger**, not by importance. The four whose *How to apply* names an externally
  observable event were followed consistently, including by fresh sub-agents; the one whose trigger
  requires self-assessment (`verify-before-claim` — *"before writing a claim"*) was violated
  repeatedly by agents that had it in context, and twice by the lead in a single day.

### Changed

- `rules/standing-rules.md` — **`verify-before-claim` gains five named triggers.** The rule and its
  mined evidence are unchanged; what is added is a list of observable moments at which it fires, so
  it no longer depends on the reader first classifying their own output as a claim. The triggers:
  writing a number into a document; writing *"still works"/"unchanged"/"unaffected"/"no
  regression"*; making an edit that deletes or replaces a range; reporting a suite result; saying a
  check covers a behaviour. Each carries evidence from the agentic-os install (`docs/MINING.md`
  §4.1).
- `rules/standing-rules.md` gains **a note on the shape of these rules** — a constraint on how
  future rules are written, not a ninth rule: a rule's trigger should be something that happens,
  not something you must notice about yourself. No rule was added, so SPEC §7's mined-evidence bar
  for new rules is untouched.

### Fixed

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
