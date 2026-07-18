# Ritual — Session end

Run this before ending a session or clearing context — the checkpoint that makes the next
session-start ritual work.

## Steps

1. **Update the state doc** (`HANDOFF.md`, or the active `HANDOFF-<track>.md` + its row in
   `COMPASS.md`) — State/done/doing/next, NEXT ACTION, blockers. Reflect what's *actually*
   true now, not what was planned at session start.
2. **Append a dated line to the Session log** — append-only, never edit or delete a past
   entry. What was attempted, what happened, what's next. Include blockers hit, even if
   unresolved.
3. **Add new lessons to `LEARNINGS.md`** (or `MISTAKES.md` in full profile) — anything
   learned the hard way this session, one dated line each.
4. **Record new decisions in `DECISIONS.md`** — anything chosen this session that could
   otherwise be silently re-litigated later.
5. **Push deferred work to `BACKLOG.md`** as an entry — never leave it as a sentence buried
   in the session log or a PR description, where it will be forgotten.
6. **Update `FEATURES.md` if observable behaviour changed** — add the row, edit it in place,
   or move it to *Deliberately not supported*. Ask it as a question rather than waiting to
   notice: *would a user see anything different after this session?* If yes, the map changes
   in this same commit/PR. This is the checkpoint that keeps the map trustworthy; a map
   updated on a cadence instead of per-change is already stale by the time anyone reads it.
7. **Ship docs in the same commit/PR as the code they describe.** Do not defer doc updates
   to a follow-up — that is how docs and code drift apart.

## Why

This is the other half of session-start's trust-but-verify: the next session (human or
agent) can only verify against reality if this session left an honest, current trail. A
checkpoint skipped here is a stale doc discovered — and worked around — next time.

## Anti-pattern

"I'll update the docs at the end of the week" or "I'll note this in the PR description
instead of BACKLOG." Both are how deferred work disappears and state docs drift from
reality — the exact failure this ritual exists to prevent.
