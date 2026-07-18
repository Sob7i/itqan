<!-- profile: both -->
<!-- The Behaviour role (SPEC §3, §3.1). This file answers ONE question: what does the system
     do today? Not what changed (that's CHANGELOG.md / git), not what's planned (BACKLOG.md),
     not why (DECISIONS.md), not what's next (the state doc).

     THE RULE THAT KEEPS THIS ALIVE — every PR that changes observable behaviour updates this
     file in the SAME PR. It is a paired doc of the code (see the paired-docs-update-together
     standing rule). A behaviour that ships without its row here is the exact understanding
     debt this file exists to prevent.

     THE FAILURE MODE TO FEAR — a stale feature map is worse than no feature map: it answers
     confidently and wrongly, where an absent map at least produces a question. If this file
     is not verified against the running system at release time, it will become a liability.
     Ships in both profiles by SPEC D11.

     Installer: fill every {{slot}}, then delete this comment block. -->

# {{project-name}} — Feature Map

> **What the system does today.** The source of truth for observable behaviour. Read this to
> answer "does it do X?" without reading code.
>
> **This file is not a changelog.** It describes the current state, not the history of how it
> got here. When behaviour changes, the row is *edited in place* — the history lives in git
> and `{{changelog-or-git-path}}`.
>
> **Trust but verify:** like every state doc in this system, this one can drift. It is
> reality-tested against the running system at every release (see the release-notes ritual).
> If you find a row that no longer matches reality, fix it in the same session you found it
> and add the drift as a `{{lessons-doc-path}}` entry — the drift itself is the lesson.
>
> Last reality-tested: {{date}} against {{version-or-commit}}.

## How to read a row

| Column | Means |
|---|---|
| **Behaviour** | One user-observable capability, stated as what the system does |
| **Expected outcome** | What an observer sees when it works — the thing a test or a human asserts |
| **Verify** | The cheapest way to confirm it right now: a command, a route + action, or an automated test id |
| **Since** | The version or commit where this behaviour became true |

Granularity rule: **one row per behaviour a user could notice changing.** If splitting a row
would produce two rows with the same verification steps, it's one row. If a single row needs
"and also" to describe its outcome, it's two.

---

## Surfaces

<!-- installer: one section per surface the system actually has — a screen, a CLI command, an
     API endpoint group, a background job, an integration. Use the project's own vocabulary,
     not these placeholder names. Add and remove surfaces freely; this list is per-project. -->

### {{surface-1, e.g. "Authentication"}}

| Behaviour | Expected outcome | Verify | Since |
|---|---|---|---|
| {{behaviour}} | {{observable-outcome}} | {{how-to-verify}} | {{version}} |

### {{surface-2, e.g. "Checkout"}}

| Behaviour | Expected outcome | Verify | Since |
|---|---|---|---|
| {{behaviour}} | {{observable-outcome}} | {{how-to-verify}} | {{version}} |

---

## Invariants in force

<!-- session: behaviours that must hold across ALL surfaces — the product-layer rules from
     CLAUDE.md's invariants section, restated here as observable outcomes so they are
     verifiable rather than aspirational. If CLAUDE.md has none recorded yet, write
     "None recorded yet" rather than inventing them. -->

| Invariant | Observable outcome | Verify |
|---|---|---|
| {{invariant}} | {{observable-outcome}} | {{how-to-verify}} |

## Deliberately not supported

<!-- session: the negative space, and it is load-bearing. Behaviours a reasonable person would
     expect the system to have, that it deliberately does NOT — each with a pointer to the
     decision that closed it. This section is what stops the same "should we add X?" question
     being re-asked and re-answered every few months, and stops an agent "helpfully" building
     something that was decided against. -->

| Not supported | Why | Decision |
|---|---|---|
| {{behaviour-not-supported}} | {{one-line-reason}} | {{decisions-doc-path}}#{{adr}} |

## Known gaps in this map

<!-- session: honesty slot. Surfaces or behaviours known to be under-documented here — areas
     nobody has mapped yet, or rows that are suspected stale but not yet verified. An empty
     section is a claim of completeness; make that claim only when it is true. Anything listed
     here that needs scheduled work also gets a BACKLOG entry — do not let this section become
     a second, competing backlog. -->

{{known-gaps-list}}
