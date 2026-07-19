# Ritual — Release notes (pre-production verification)

Runs **before** the release ritual, not after it. Produces `docs/releases/vX.Y.Z.md` from
`templates/RELEASE-NOTES.md`: the artifact that decides whether a build is safe to promote.

Applies once a project promotes builds to production users. The feature map it reads from
(`docs/FEATURES.md`) exists from install in both profiles (SPEC D11); this ritual is the
pain-gated half.

## The two rituals, in order

| | Release notes (this file) | Release (`release.md`) |
|---|---|---|
| Question | Is this build safe to promote? | What version is it and how does it get tagged? |
| Reads | `FEATURES.md` diff + code diff | `CHANGELOG.md` `[Unreleased]` |
| Produces | `docs/releases/vX.Y.Z.md` | tag + changelog section + GitHub Release |
| Gate | verification complete | owner approves the bump |

Verification failing here stops the release ritual from starting. That ordering is the whole
point: a version number is a claim about behaviour, and the claim is checked before it is made.

## Steps

1. **Diff the behaviour map.** `git diff v<last>..HEAD -- docs/FEATURES.md`. Every added,
   edited, or deleted row becomes a row in *Behaviour to verify*. If the diff is empty but the
   code diff is not, **stop** — the map was not maintained, and reconstructing it now is the
   task before anything else. Record that as a finding; it means the
   `paired-docs-update-together` rule slipped and the slip will repeat if it goes unnamed.
2. **Derive the regression watch from the code diff, not from intuition.** `git diff --stat
   v<last>..HEAD` gives the touched paths; for each one, ask which feature-map rows sit
   downstream of it. Shared components, shared data access, and anything a changed module
   exports are the usual sources. An empty regression watch on a non-trivial release means the
   analysis was skipped.
3. **Call out data and migration effects separately.** Schema changes, backfills, config and
   third-party state are the parts a rollback does not undo. The approver needs them before
   deciding, not after.
4. **Run the verification.** Automated where a test covers the row; manually otherwise. Record
   the actual result, including failures — a notes file with every box ticked and no findings
   on a substantial release is a document nobody ran.
5. **Reality-test the map while you are in there.** Verification is the one moment someone is
   already exercising these behaviours against a running build. Any row that disagrees with
   reality gets fixed in `FEATURES.md`, recorded in *Findings*, and added to the lessons file.
   Then update the map's "Last reality-tested" line.
6. **Hand off to the release ritual** once every row has a result and the owner has approved.
   The notes file is frozen at that point — it is the record of what was checked for this
   version, and editing it later rewrites history rather than correcting it.

## Why

Two failures this prevents, and they are different failures:

**The one a changelog cannot catch.** A changelog lists what was intentionally changed. The
releases that hurt are the ones where something *unintended* changed — a shared component, a
default, a migration side effect. Only a document that starts from the full behaviour surface
can ask "what else touches this?", which is why these notes derive from the feature map rather
than from `[Unreleased]`.

**The one that compounds silently.** Release verification is the recurring forcing function
that keeps the feature map honest. Without it the map decays into confident wrong answers, and
a stale map is worse than none — absence produces a question, staleness produces a false
answer. This ritual is what makes the map load-bearing rather than decorative, which is why
SPEC §3.1 says a project adopting the map without this ritual has taken on the risk without
the defense.

## Anti-pattern

Writing the notes from the changelog because "the changelog already lists everything" — it
lists what changed, not what to check, and it is blind to unintended change by construction.

Filling in results after promotion to close out the paperwork. At that point the document has
recorded a decision that was never actually made, which is worse than not having it: the next
person trusts a gate that did not run.

Treating a failed row as a reason to edit the row. If reality disagrees with the map, one of
them is wrong — decide which, deliberately, and record the finding either way.
