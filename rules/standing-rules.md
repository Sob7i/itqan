# Standing rules

The 8 rules mined from recurring assistant failure patterns across projects (see
`docs/MINING.md` §4). Each was chosen because it happened more than once — a lesson patched
once and re-bought later is not a lesson learned; it becomes a rule instead. Installs prune
this list to what applies, but do not add rules without mined evidence (SPEC §7 non-goal).

## verify-before-claim

**Rule:** never state something is true, working, unchanged, or unaffected without checking
it against current reality first.
**Why:** "unchanged/unaffected" claimed in changelogs without verifying the diff's actual
scope was caught by an external reviewer, not self-caught.
**How to apply:** before writing a claim, run the check that would falsify it — diff scope,
git status, a live probe. If you can't check it, say "unverified," don't assert it.

## retest-after-change

**Rule:** any code change invalidates prior test results; retest, don't cite an earlier pass.
**Why:** "I already tested earlier" is not proof after the code has changed.
**How to apply:** re-run the relevant tests/QA after every change that touches the tested
path, even a "small" one — before claiming green.

## deferred-work-goes-to-backlog

**Rule:** deferred work is recorded as a `BACKLOG.md` entry, never as prose in another doc.
**Why:** this had to be repeated until it became a standing rule — prose-buried deferrals
were repeatedly forgotten.
**How to apply:** the moment you decide "not now," write the BACKLOG entry in the same
breath, before moving on.

## never-silently-tag

**Rule:** propose a version bump and wait for explicit owner approval before tagging or
releasing.
**Why:** tags are irreversible and often trigger downstream effects (deploys, submissions).
**How to apply:** state the proposed bump and the CHANGELOG entries behind it, then wait —
do not tag on your own judgment even when the bump "seems obvious."

## external-API-fields-are-guilty-until-verified

**Rule:** never assume a field/id from an external API means what it appears to mean —
verify against real payloads or docs before keying logic on it.
**Why:** a wrong-field assumption about an external API id was shipped, then reproduced in a
sibling project — a lesson patched once and not encoded as a rule got re-bought.
**How to apply:** for any external API field a decision keys on, capture a real payload or
cite the doc section that defines it, before writing the logic that trusts it.

## confirm-ambiguous-referent

**Rule:** when a request is ambiguous between two adjacent things, ask which one — don't
proceed on an assumption.
**Why:** proceeding on an assumption when a request was ambiguous between two similar
targets (two buttons, two similar repos, two release paths) caused real rework.
**How to apply:** if you notice yourself picking one of two plausible readings, that's the
signal to confirm, not to proceed and hope.

## paired-docs-update-together

**Rule:** a doc and the code/artifact it describes update in the same commit/PR — never one
without the other.
**Why:** docs and their paired artifacts (a doc with a presentational sibling, docs
describing code) drift apart the moment they're allowed to land separately.
**How to apply:** before opening a PR, check whether it changes anything a doc describes; if
so, the doc update is part of the same PR, not a follow-up.
**Highest-stakes instance — the behaviour map:** if the PR changes observable behaviour, the
`FEATURES.md` row changes in that same PR. This is the one paired doc where lagging is not
merely untidy: the map's whole value is that it can be trusted without reading code, so a map
that lags by even one PR answers confidently and wrongly. Adding behaviour adds a row; changing
it edits the row in place; removing it moves the row to *Deliberately not supported* with the
decision that closed it. (Extended 2026-07-18 with the Behaviour role — SPEC D10.)

## comment-out-dont-delete

**Rule:** UI or logic that might return is commented out (or feature-flagged) with a
BACKLOG entry, never deleted outright.
**Why:** reversibility over deletion for might-return UI — deleting loses the exact prior
implementation, forcing a rebuild instead of a re-enable.
**How to apply:** when removing something that could plausibly come back, comment it out (or
flag it off) in place and add the BACKLOG entry explaining why it's off and what would bring
it back.
