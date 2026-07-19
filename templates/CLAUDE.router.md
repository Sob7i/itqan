<!-- profile: both -->
<!-- This is the entry point. It goes at the project root as CLAUDE.md. Every session opens
     here first. Keep it to one screen where possible — it routes, it doesn't hold state.
     Installer: fill every {{slot}}, then delete this comment block. -->

# {{project-name}} — CLAUDE.md
<!-- installer: one line — what this is, stack, the one thing a stranger must know before touching it -->

{{project-one-liner}}

## Session ritual

**Start:** read `{{state-doc-path}}` (where things stand, what's next). Then verify anything
that could have gone stale — git status/log, PR states, the running app if cheap — against
reality before acting on it. See `rituals/session-start.md`.

**End:** update `{{state-doc-path}}`, append the dated session-log line, add new lessons to
`{{lessons-doc-path}}`, record new decisions in `{{decisions-doc-path}}`, and push deferred
work to `{{backlog-doc-path}}`. **If observable behaviour changed, update
`{{features-doc-path}}` in the same PR as the code** — that file is only trustworthy if it is
never allowed to lag. Docs ship in the **same commit/PR** as the code they describe.
See `rituals/session-end.md`.

## Doc map (where knowledge lives)

<!-- installer: this table is the single honest index. Every row must resolve to a real file.
     No two rows may answer the same question — that is the "two start-heres" failure this
     framework exists to prevent. Prune rows that don't apply to this profile. -->

| Question | File |
|---|---|
| Where are we, what's next | `{{state-doc-path}}` |
| **What the system does today** | `{{features-doc-path}}` |
| Why we chose X (don't re-litigate) | `{{decisions-doc-path}}` |
| What we must not re-buy | `{{lessons-doc-path}}` |
| Deferred work not yet scheduled | `{{backlog-doc-path}}` |
| {{additional-doc-map-rows}} | |

**Before building anything, check `{{features-doc-path}}` for what already exists.** It is the
answer to "does the system already do X?" — including its *Deliberately not supported* section,
which records behaviours that were decided against. Building something already there, or
rebuilding something deliberately removed, is the specific waste that file prevents.

## Invariants (never violate)

<!-- installer: interview question 4. Rules true regardless of feature — product-layer,
     thin and durable. If none exist yet, write "None recorded yet — add here the first time
     one bites." Do not invent invariants the project hasn't earned. -->

{{invariants-list}}

## Commands

<!-- installer: every command here must be RUN and confirmed working during install, not
     copied from a stale README. Dev, test, lint, QA — whatever this project actually has. -->

```bash
{{verified-commands}}
```

## Conventions

<!-- installer: observed from the code + interview question 5 (owner's working preferences
     not already in Claude auto-memory: commit style, PR granularity, review flow). Keep to
     things that would surprise a competent model working blind. -->

{{conventions-list}}

## Git & PR workflow

<!-- installer: branch/commit/PR shape actually used by this project — observed from the real
     branch/PR history, not assumed. Name the actual branches; the portable shape is
     feature branch → PR (agent opens) → integration branch → main (owner merges, after a
     release). If the project has no integration branch, say so explicitly and name what
     feature branches target instead.

     Whatever the names, three things are NOT project-specific and must survive here (see
     rules/guardrails.md, "Branch & merge discipline"): an agent never runs a merge; PRs are
     never opened from a long-lived branch unless the owner asks; main receives shipped work
     only. If releases exist, link rituals/release.md here too. -->

{{git-pr-workflow}}

## Standing rules

<!-- installer: pull from rules/standing-rules.md, pruned to what applies to this project.
     Link rather than duplicate once the project has its own copy in rules/. -->

See `rules/standing-rules.md` for the mined rules this project runs on:
{{standing-rules-summary}}

## Working style / guardrails

<!-- installer: pull the relevant parts of rules/guardrails.md — delegation model, model
     tiering, human gates. Keep to what this project actually needs. -->

{{guardrails-summary}}

## Memory

Repo docs (doc map above) are the shared memory and the source of truth for anything
project-shaped. Claude's private auto-memory holds cross-project facts about the owner and
collaboration style — a **personal layer**, never project state. When the two disagree, verify
against reality (git, the running app) and fix whichever is stale; the staleness itself is a
`{{lessons-doc-path}}` entry. No second memory store, ever.
