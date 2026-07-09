# Ritual — Session start

Run this at the start of every working session, before touching code.

## Steps

1. **Read the router** (`CLAUDE.md`) — doc map, invariants, conventions, verified commands.
2. **Read the state doc** it points to (`HANDOFF.md`, or `COMPASS.md` + the START HERE
   handoff) — where things stand, what's next.
3. **Verify the state doc against reality, before acting on anything in it as fact:**
   - `git status` and `git log` — does the working tree and history match what the doc claims?
   - PR states (if a remote exists) — merged/open/stale, and whether the doc's "next action"
     is already done or already blocked upstream.
   - Run the app if it's cheap to do so — a claim like "X works" or "no remote yet" is not
     trustworthy until checked, not merely read.
4. **If you find staleness:** fix the doc *now*, don't just work around it silently, and add
   a one-line dated entry to `LEARNINGS.md` (or `MISTAKES.md` in full profile) — staleness
   found is a lesson, not just a correction.
5. Only then start the actual work.

## Why

Handoffs go stale between sessions — a merged PR, a pushed commit, a changed remote don't
announce themselves in a doc that isn't re-read against reality. This has caused real
failures: a state doc claimed "no remote" while four PRs sat merged on GitHub. **Trust but
verify** is not a suggestion — it is the difference between orienting correctly and building
on a stale premise for an entire session.

## Anti-pattern

Reading the state doc and proceeding as if it's ground truth. The doc is the *last known*
state, written by a session that is not this one — it is a starting hypothesis, not a fact.
