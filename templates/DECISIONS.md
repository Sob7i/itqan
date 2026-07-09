<!-- profile: both -->
<!-- Short-form ADRs, newest last. This is the "why we chose X, don't re-litigate" file.
     Full profile: also mirrored in COMPASS's locked ledger for board-level decisions;
     this file stays the durable per-decision record either way. -->

# {{project-name}} — Decision Record

Short-form ADRs. Newest last.

<!-- installer: seed D1 with the profile choice itself (lite vs full, and why) — this is
     always the install's first ADR. Add other real, already-made decisions you can mine
     from the project (stack, architecture stance) after it. -->

## D1 — Profile: {{lite-or-full}} ({{date}})

**Decision:** {{profile-choice-statement}}
**Rationale:** {{profile-choice-rationale}}
**Rejected:** {{profile-choice-rejected-alternatives}}

## D{{n}} — {{decision-title}} ({{date}})

**Decision:** {{decision-statement}}
**Rationale:** {{decision-rationale}}
**Rejected:** {{rejected-alternatives}}
**Consequence:** {{consequence-if-any}}
<!-- installer/session: Rationale, Rejected, Consequence are each optional — include what's
     load-bearing, drop what isn't. Decision and Rationale are the two that almost always
     earn their place. Append new ADRs at the bottom; never renumber or edit a past one —
     if a decision changes, write a new ADR that supersedes it and say so. -->
