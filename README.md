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

**Stage 2 complete — payload written and proven by a cold first install (nadim #9). The
Behaviour role (D10/D11) landed 2026-07-18. Stage 3 — the migration install — is next.**

- [`INSTALL.md`](INSTALL.md) — the model-executed install protocol. To install itqan into a
  project, point a capable model at this file and the target repo.
- [`PHILOSOPHY.md`](PHILOSOPHY.md) — the diagnosis and the 9 principles, one page.
- [`templates/`](templates/) — the seven-role spine as fill-in templates (lite + full profiles),
  including [`FEATURES.md`](templates/FEATURES.md) (the behaviour map, both profiles) and
  [`RELEASE-NOTES.md`](templates/RELEASE-NOTES.md) (pre-production verification).
- [`rituals/`](rituals/) — session-start/end, release, release-notes, distillation, supersede:
  one page each.
- [`rules/`](rules/) — the 8 mined standing rules + the guardrails (delegation, tiering,
  human gates).
- [`docs/SPEC.md`](docs/SPEC.md) — the decision-closed framework spec: the seven-role spine,
  profiles, decisions D1–D11, non-goals, build order.
- [`docs/dashboard.html`](docs/dashboard.html) — the visual overview of this repo, kept in
  step with the markdown it summarizes.
- [`docs/MINING.md`](docs/MINING.md) — the evidence: what was mined from hadaya, nadim,
  salla-template, and the session archives; what ran vs. what was only designed.
- [`docs/research/`](docs/research/) — the canonical home of the upstream research: the
  engineering-system design record, the agentic playbook (the loop blueprint), and the
  memory-system completion note.

## The core ideas (one screen)

1. **Rework comes from fuzzy specs upstream of code** — so decisions close before building.
2. **The bottleneck is decision availability, not build capacity** — the human's job is
   closing decisions; the system's job is executing them.
3. **Seven roles, any scale:** router · state · queue · decisions · lessons · behaviour ·
   record. A lite project fills them with a handful of files; a full one with a doc system.
   Same flow either way: raw capture → distillation → rubric → sharper specs, one writer
   per file.
4. **What the system does must stay legible without reading code** — the behaviour map
   (`FEATURES.md`) answers "does it do X?", and release notes verify the changed slice of it
   before production. Agentic building ships correct behaviour nobody has a mental model of;
   that debt compounds silently.
5. **Docs die by ritual, not abandonment** — superseded-with-reason, never silently stale.
6. **Pain-gated growth** — every upgrade (more files, more machinery, eventually the loop)
   waits for its pain to be felt. Comprehensive systems are avoidance.

## How the system flows

```mermaid
flowchart TB
    subgraph install ["INSTALL · once · model-executed, no tooling"]
        direction LR
        I1["Read<br/>philosophy + spec"] --> I2["Interview owner<br/>6 decisions"] --> I3["Choose profile<br/>lite / full"]
        I3 --> I4["Absorb existing docs<br/>supersede, never duplicate"] --> I5["Instantiate<br/>slots, not content"] --> I6(["Owner merges<br/>installer never self-merges"])
    end

    install ==> SS

    subgraph loop ["EVERY SESSION"]
        direction TB
        SS["Session start<br/>router → state doc<br/>verify against reality"] --> CHK{"Does the system<br/>already do this?<br/>read FEATURES.md"}
        CHK -->|"yes — stop"| DONE(["Nothing to build"])
        CHK -->|"no"| DEC{"Is the decision<br/>closed?"}
        DEC -->|"no"| HUMAN(["Owner closes it<br/>the real bottleneck"])
        DEC -->|"yes"| BUILD["Build<br/>closed decisions only"]
        HUMAN --> BUILD
        BUILD --> SE["Session end · same commit/PR as the code<br/>state · lessons · decisions · backlog · FEATURES.md"]
        SE -->|"next session"| SS
    end

    loop ==> REL

    subgraph release ["RELEASE · only once builds reach production users"]
        direction TB
        REL["Diff FEATURES.md<br/>since the last release"] --> RN["Release notes<br/>what to check, and how"]
        RN --> RW["Regression watch<br/>from the code diff, not intuition"]
        RW --> VERIFY{"Every row<br/>verified?"}
        VERIFY -->|"no — findings:<br/>fix the map, log the lesson"| RN
        VERIFY -->|"yes"| APPROVE(["Owner approves the bump<br/>never silently tag"])
        APPROVE --> TAG["Fold changelog · tag · promote"]
    end

    TAG -.->|"the record"| CL["CHANGELOG + git history"]
```

Rounded nodes are **human gates** — the points where the system stops and waits for the owner.
The two files the loop turns on are `FEATURES.md` (read before building, written after) and the
state doc; everything else routes off them.

**The one-way flow underneath it:** raw capture → distillation → rubric → sharper specs. One
writer per file per stage. The behaviour map is the exception that closes the circle — it's
written by the build and read by the next spec, which is how a system stops re-deciding what
it already does.

## The visual dashboard

[`docs/dashboard.html`](docs/dashboard.html) renders this repo — roles, files, decisions,
rituals, stage — as one readable page. Open it directly in a browser; it is self-contained
with no build step and no external assets.

**It is a paired doc** (see [`rules/standing-rules.md`](rules/standing-rules.md)): any PR that
changes the framework's structure — a role, a template, a ritual, a decision, the stage —
updates the dashboard in the same PR. Its footer records the commit it was last generated
from, so drift is visible rather than assumed absent.
