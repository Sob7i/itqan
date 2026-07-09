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

**Spec stage.** The framework is specified and decision-closed; the payload (templates,
rituals, install protocol) is stage 1.

- [`docs/SPEC.md`](docs/SPEC.md) — the decision-closed framework spec: what it is, the
  six-role spine, profiles, decisions, non-goals, build order.
- [`docs/MINING.md`](docs/MINING.md) — the evidence: what was mined from hadaya, nadim,
  salla-template, and the session archives; what ran vs. what was only designed.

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
