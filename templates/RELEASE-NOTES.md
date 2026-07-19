<!-- profile: both (pain-gated on the first promotion to production users — SPEC §4) -->
<!-- The per-release verification slice of the Behaviour role (SPEC §3.1). One file per
     release, at docs/releases/vX.Y.Z.md, frozen once the release ships.

     WHO THIS IS FOR — whoever has to decide the build is safe to promote: a human running
     through it manually, or an automated suite generated from it. Not users, not marketing.

     HOW IT IS PRODUCED — by DIFFING docs/FEATURES.md against its state at the last release
     (`git diff v<last>..HEAD -- docs/FEATURES.md`), not by writing from memory and not by
     copying CHANGELOG entries. The changelog says what changed; this says what to check and
     how to check it. They are different documents with different consumers, and merging them
     produces something that serves neither.

     THE ORDER MATTERS — the feature map is updated by the PRs as they land, so at release
     time the diff already exists. If you find yourself writing behaviour descriptions at
     release time, the map was not maintained and that is the finding to report, not to
     paper over.

     Installer: fill every {{slot}}, then delete this comment block. -->

# {{project-name}} — Release {{version}}

| | |
|---|---|
| **Version** | {{version}} |
| **Build / commit** | {{commit-sha}} |
| **Prepared** | {{date}} |
| **Compared against** | {{previous-version}} |
| **Status** | ☐ Not verified · ☐ Verified, awaiting approval · ☐ Approved for production |

> **Gate:** this build is not promoted until every row in *Behaviour to verify* has a result
> and the owner has approved. Tagging and promotion are human gates — see the release ritual.
> An unchecked row is a blocker, not an oversight.

## Summary

<!-- session: 2-4 lines. What this release does to the system's behaviour, in plain language.
     Someone deciding whether to promote on a Friday should be able to read only this and know
     how risky it is. -->

{{release-summary}}

## Behaviour to verify

<!-- session: derived from the FEATURES.md diff. One row per changed behaviour. "Change" is
     Added / Changed / Removed. "Verify" repeats the map's verification steps — repeated
     deliberately, so this file stands alone for whoever is testing and does not require
     cross-referencing mid-run. Automated: name the test that covers it, or "manual". -->

| # | Behaviour | Surface | Change | Verify | Automated | Result |
|---|---|---|---|---|---|---|
| 1 | {{behaviour}} | {{surface}} | {{added-changed-removed}} | {{verification-steps}} | {{test-id-or-manual}} | ☐ pass ☐ fail |

## Regression watch

<!-- session: the surfaces this release did NOT intend to change but plausibly could have —
     shared components, shared data paths, anything downstream of a changed module. Derive
     from the code diff, not from optimism: `git diff --stat` on the release range, then ask
     which FEATURES.md rows sit downstream of each touched path.

     This section exists because the dangerous failures in a release are rarely in the
     behaviour you changed on purpose. An empty regression watch on a non-trivial release
     means the analysis was skipped, not that the risk was absent. -->

| Surface | Why it could be affected | Verify | Result |
|---|---|---|---|
| {{surface}} | {{shared-path-or-dependency}} | {{verification-steps}} | ☐ pass ☐ fail |

## Data & migration effects

<!-- session: anything irreversible or stateful — schema migrations, backfills, config or
     env changes, third-party state. These are the changes a rollback does NOT undo, which is
     why they are called out separately from behaviour. Write "None" if there are none;
     do not delete the section. -->

{{migration-effects}}

## Rollback

<!-- session: exactly how to get back to {{previous-version}}, and what would NOT be undone
     by doing so (see migration effects above). If rollback is not actually possible, say so
     explicitly here — that is a fact the approver needs before promoting, not after. -->

{{rollback-plan}}

## Findings

<!-- session: what verification actually turned up — failures, surprises, and any place the
     feature map disagreed with the running system. Map drift found here is a real finding:
     record it, fix the map, and add a lessons entry. Do not quietly correct the map and
     leave this section clean; the drift is the signal that the paired-docs rule slipped. -->

{{findings}}

## Sign-off

| Role | Who | Date | Approved |
|---|---|---|---|
| Verified by | {{who}} | {{date}} | ☐ |
| Approved for production by (owner) | {{who}} | {{date}} | ☐ |
