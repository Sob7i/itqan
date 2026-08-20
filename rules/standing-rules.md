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

**Named triggers — the rule fires at these moments, whether or not it feels like a claim.**
Added 2026-08-20 from the agentic-os install (`docs/MINING.md` §4.1). *"Before writing a
claim"* asks you to first classify your own output as a claim, and that classification fails
exactly when you are confident — which is when the rule was needed. Each trigger below is an
**observable event** instead, so it fires without self-assessment:

1. **You are about to write a number into a document** — a count, a total, a version, a date.
   Run the command that produces it, in the working tree the document describes. Do not carry
   a number forward from earlier in the session and do not compute it in your head.
2. **You are about to write "still works", "unchanged", "unaffected", or "no regression".**
   Run the thing. These four phrases are the rule's original evidence and they have not stopped.
3. **You are about to make an edit that deletes or replaces a range** — a slice between two
   anchors, a regex spanning lines, a rewrite of a section. Assert what is being removed:
   count the items before and after and refuse if the delta is not what you intended. An edit
   that anchors on "the next thing" is asserting those two anchors are adjacent, and that is
   itself an unverified claim.
4. **You are about to report a test or suite result.** Read the summary line and the count,
   not the last line of output. A run that crashed can print passes and exit before its
   summary; an edit that silently failed to apply leaves the old result on screen.
5. **You are about to say a check covers a behaviour.** Break the behaviour, watch the check
   go red, restore it. A check demonstrated only in the passing direction has demonstrated
   nothing about what it would catch.

## A note on the shape of these rules

*Added 2026-08-20 from the agentic-os install — evidence in `docs/MINING.md` §4.1.*

Across one real install, the rules in this file divided cleanly by the shape of their **How to
apply**, not by their importance:

- Those whose trigger is an **externally observable event** were followed consistently.
  *deferred-work-goes-to-backlog* fires on "the moment you decide 'not now'";
  *external-API-fields-are-guilty-until-verified* on "any external API field a decision keys
  on"; *paired-docs-update-together* on "before opening a PR". Each names something that
  happens in the world, and each was obeyed — including by sub-agents that had read the rules
  once, at the start of a task.
- The one whose trigger required **self-assessment** was violated repeatedly, by the same
  agents, in the same sessions, while the rule sat in their context. *verify-before-claim* said
  "before writing a claim", which only fires if you have already noticed you are claiming.

**So: when writing or amending a rule, make its trigger something that happens, not something
you must notice about yourself.** A rule that asks the reader to assess their own state is
advice; the same rule pinned to an observable moment is a procedure. This is not a new rule and
does not need mined evidence of its own — it is a constraint on how the existing eight are
written, and the amendment to *verify-before-claim* above is the first application of it.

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
