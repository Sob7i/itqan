# Itqan — إتقان

**A pluggable framework that equips AI models to build production-grade software on any project.**

Itqan instantiates a working memory-and-workflow system into a software project: one entry
point that orients any capable model in a single read, files that hold the project's state,
decisions, and hard-won lessons, gates that force decisions closed *before* code, and rituals
that keep all of it honest over time.

It packages only what has **demonstrably run** across real projects (a full-scale SaaS, a lite
local-first app, and their session archives) — mined evidence, not methodology. The autonomous
build loop it ultimately serves remains a staged blueprint, adopted pain-by-pain.

The name: *itqan* is the perfecting of one's craft — doing work as if it will be examined.

## Status

**Stage 1 complete — payload written; first install (stage 2) in progress.**

- [`INSTALL.md`](INSTALL.md) — the model-executed install protocol. To install itqan into a
  project, point a capable model at this file and the target repo.
- [`PHILOSOPHY.md`](PHILOSOPHY.md) — the diagnosis and the 8 principles, one page.
- [`templates/`](templates/) — the six-role spine as fill-in templates (lite + full profiles).
- [`rituals/`](rituals/) — session-start/end, release, distillation, supersede: one page each.
- [`rules/`](rules/) — the 8 mined standing rules + the guardrails (delegation, tiering,
  human gates).
- [`docs/SPEC.md`](docs/SPEC.md) — the decision-closed framework spec: the six-role spine,
  profiles, decisions D1–D9, non-goals, build order.
- [`docs/MINING.md`](docs/MINING.md) — the evidence: what was mined from hadaya, nadim,
  salla-template, and the session archives; what ran vs. what was only designed.
- [`docs/research/`](docs/research/) — the canonical home of the upstream research: the
  engineering-system design record, the agentic playbook (the loop blueprint), and the
  memory-system completion note.

## The core ideas (one screen)

1. **Rework comes from fuzzy specs upstream of code** — so decisions close before building.
2. **The bottleneck is decision availability, not build capacity** — the human's job is
   closing decisions; the system's job is executing them.
3. **Six roles, any scale:** router · state · queue · decisions · lessons · record. A lite
   project fills them with four files; a full one with a doc system. Same flow either way:
   raw capture → distillation → rubric → sharper specs, one writer per file.
4. **Docs die by ritual, not abandonment** — superseded-with-reason, never silently stale.
5. **Pain-gated growth** — every upgrade (more files, more machinery, eventually the loop)
   waits for its pain to be felt. Comprehensive systems are avoidance.
