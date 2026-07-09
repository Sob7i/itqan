<!-- profile: lite -->
<!-- Single-track state doc. Read second, right after CLAUDE.md. This file answers "where are
     we, what's next" for the whole project — there is only one track in lite. When a second
     parallel track appears, that's the graduation trigger to COMPASS.md (full profile). -->

# {{project-name}} — Session Handoff

> Continuation notes for the next working session (human or agent). Updated {{date}}.
> Read `CLAUDE.md` first (session ritual, conventions, doc map); this file is only
> "where we are and what's next."
>
> **Trust but verify:** this file can go stale between sessions — merged PRs, pushed commits,
> or a changed remote state don't announce themselves here. Cross-check git/PR reality before
> acting on anything below as fact. See `rituals/session-start.md`.

## Where things stand

<!-- installer/session: 2-5 lines, current actual state — what's shipped, what's in flight,
     what docs are current. Not aspirational. -->

{{current-state-summary}}

## How to pick up

<!-- installer/session: numbered steps a fresh session runs to get oriented and productive —
     install, run, where to look first. -->

{{pickup-steps}}

## Next up

<!-- session: ordered list of what's decided and ready to build. If an item isn't decision-
     closed yet, it belongs in BACKLOG.md or a note here that it needs a decision first —
     never silently start building an undecided thing. -->

{{next-up-list}}

## Blockers / needs-human

<!-- session: anything an agent cannot resolve alone — human decisions, destructive ops,
     external QA, approvals. Empty is fine; write "None" rather than deleting the section. -->

{{blockers-list}}

## Session log (append-only)

<!-- session: one dated entry per session, appended, never edited/deleted. What was done,
     what was decided, what's next. This is the project's memory of its own execution. -->

- **{{date}}** — {{session-log-entry}}
