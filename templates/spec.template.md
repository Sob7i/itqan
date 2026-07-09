<!-- profile: full -->
<!-- Per-feature spec file. One of these per feature in docs/specs/, instantiating
     SPEC-CONTRACT.md's sections at feature size. A spec is not ready to build from until
     the loop-ready checklist at the bottom is fully checked — that checklist, not a
     feeling, is what "decision-closed" means for this file. -->

# Spec — {{feature-name}}

status: {{status, e.g. "decision-closed" | "drafting" | "blocked"}} · updated: {{date}}

## §1 — What the feature is

{{feature-description}}

## §2 — Data it reads/writes

{{data-touched}}

## §3 — Identity & auth

{{identity-and-auth}}

## §4 — Runtime surface

{{runtime-surface}}

## §5 — Assumptions to validate

| Assumption | Validated how? | Status |
|---|---|---|
| {{assumption}} | {{validation-method}} | {{status}} |

## §6 — Decisions to record

| Decision | Choice | Recorded by |
|---|---|---|
| {{decision-question}} | {{chosen-rule}} | {{decisions-doc-ref}} |

## §7 — External-API success semantics

- [ ] {{success-semantics-check}}

## Non-goals

{{non-goals-list}}
<!-- installer/session: explicit — what this feature deliberately does not do, so scope
     creep has to be a conscious new decision, not a drift. -->

## Stage

{{stage-note}}
<!-- installer/session: is this the full feature or a staged slice? What triggers the next
     stage? -->

## State-doc pointer

{{state-doc-row-pointer}}
<!-- session: the row/link in HANDOFF-<track>.md or HANDOFF.md that tracks this spec's
     build progress. A spec with no state-doc pointer is invisible to session-start. -->

---

## Loop-ready criteria (this spec is not ready to build from until all are checked)

- [ ] Definition of done is checked against SPEC-CONTRACT.md's DoD list.
- [ ] "Done" for this feature is verifiable **by command** (a test, a script, a reproducible
      manual check) — not by reading the code and believing it.
- [ ] Non-goals and stage are explicit — no silent scope assumptions.
- [ ] The relevant state doc has a row/link pointing at this spec.
- [ ] The decision test passes: reading this finished spec, you cannot still ask "but what
      about X?" where X would change the code. If you can, it isn't closed yet — close it
      here, not mid-build.
