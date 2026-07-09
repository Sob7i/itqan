<!-- profile: full -->
<!-- Per-track state doc, one file per live track under docs/handoffs/. Instantiate this file
     for each row in COMPASS.md's tracks table. Shape is fixed; content is track-specific. -->

# HANDOFF — {{track-name}}

branch: `{{branch-name}}` · spec: {{spec-link-or-none}} · status: {{status-emoji}} {{status-note}}
· updated: {{date}}

## Done-means (1 line)

<!-- installer/session: the single sentence that defines "this track is done." If you can't
     write it in one line, the track is probably two tracks. -->

{{done-means-statement}}

## State

<!-- session: three buckets, terse. "done" is verified-complete (not "should be done"),
     "doing" is what's actually in flight right now (often "nothing"), "next" is the ordered
     queue. Checkboxes for next items. -->

- done: {{done-items}}
- doing: {{doing-items}}
- next: {{next-items}}

**NEXT ACTION:** {{next-action-detail}}
<!-- installer/session: one paragraph — specific enough that a fresh session or a different
     model can execute it without re-deriving context. Say who does it if it needs a human. -->

## Decisions locked (don't reopen)

<!-- session: track-scoped decisions, settled. Board-level decisions belong in COMPASS instead. -->

{{locked-decisions-list}}

## Blockers / needs-human

<!-- session: anything this track cannot resolve without a human — approvals, destructive
     ops, real-device QA, ambiguous product calls. "None" if genuinely clear. -->

{{blockers-list}}

## Files + exact locations

<!-- session: what touched what, grouped by PR/change where useful. Specific enough that
     "what did this track change" never requires re-reading the diff. -->

{{files-touched-list}}

## Verify (DoD)

<!-- installer/session: checklist that makes "done" verifiable by command or observation,
     not vibes. Mirrors SPEC-CONTRACT's Definition of done if this track has a spec. -->

{{verify-checklist}}

## Session log (append-only)

<!-- session: one dated entry per session, appended, never edited/deleted. What was
     attempted, what happened, what's next. Include blockers hit and how they were resolved
     (or that they weren't). -->

- **{{date}}** — {{session-log-entry}}
