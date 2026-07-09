<!-- profile: full -->
<!-- The gate template. Graduation trigger (SPEC §4): a feature gets rebuilt because a
     decision surfaced mid-build. §1-§4 describe a feature; §5-§7 gate it — a spec built on
     this contract is not "done" until every applicable gate row is answered or explicitly
     deferred with a reason. This file is the CONTRACT SHAPE, shared across all feature
     specs in this project; templates/spec.template.md is the per-feature file that
     instantiates it. Findings below are SEEDED FROM THIS PROJECT'S OWN CHURN — never
     imported from another project. See the mining instructions inline in §Findings. -->

# {{project-name}} — Spec Contract

The contract every feature spec in this project must satisfy **before the first line of
code**. It exists to force two classes of failure into the open up front, where they cost a
sentence instead of a rewrite: *unvalidated assumptions about external behavior* and
*undecided business rules*.

Sections §1–§4 describe a feature. §5–§7 are the gates: a feature spec is not "done" until
every applicable row is either answered or explicitly deferred with a reason.

> **How to use this:** fill §5–§7 for the feature *before* generating code, and refuse to
> proceed while a gate row is blank. The findings at the bottom are the seed — real failures
> this project already had, kept as standing prompts so the same lesson isn't re-bought.

---

## §1 — What the feature is

- One-paragraph description of the user-visible behavior.
- The surface(s) it touches.

## §2 — Data it reads/writes

- Tables/stores touched (read vs write), and the cardinality of each relationship — never
  assume "one row" without a constraint that enforces it.
- Whether any field holds a secret/token (→ must be encrypted at rest, or otherwise justify not).

## §3 — Identity & auth

- Which identity this feature keys on, stated explicitly if there is more than one candidate
  (e.g. an OAuth user id vs. an account/org id are commonly NOT the same value — see the
  external-API standing prompt in §5).
- Which access tier/role executes this, and why.

## §4 — Runtime surface

- Which environments/clients/platforms must work (browsers, themes, native shells, offline —
  whatever varies for this project).
- How this feature survives re-entry / re-init / navigation, if relevant.

---

## §5 — Assumptions to validate (external behavior)

> **Fail mode:** you *believed* something about an external system that wasn't true.
> **Fix:** validate it before writing code — a probe, a doc citation, a captured payload —
> not after.

| Assumption | Validated how? | Status |
|---|---|---|
| {{assumption}} | {{validation-method}} | ☐ |

Status convention: `☐` open, `✅` validated, `⏭️ deferred — <reason>` (a deferral is only
complete with the reason inline).

Standing prompts (always check these — mined from this project's own churn, see §Findings):

<!-- installer: seed from this project's git-log mining. If the project is too young to have
     churn, leave this list with ONE line: "No findings yet — mine after the first rebuild
     traced to a missed assumption. See §Findings for the method." Never pad with another
     project's findings (SPEC D2). -->

- [ ] {{standing-prompt}} (Finding {{n}})

## §6 — Decisions to record (business rules)

> **Fail mode:** you *never chose* a rule, so the code chose one for you — usually the
> wrong default. **Fix:** write the rule down here before coding.

| Decision | Choice | Recorded by |
|---|---|---|
| {{decision-question}} | {{chosen-rule}} | {{finding-or-adr-ref}} |

Standing prompts (always answer these):

- [ ] {{standing-prompt}} (Finding {{n}})

## §7 — External-API success semantics

> **Fail mode:** an API call "succeeded" (no error) but did nothing, or the data shape
> silently changed. Neither a clean assumption nor a business rule — the gap between "the
> call returned" and "the thing happened."

- [ ] {{success-semantics-check}} (Finding {{n}})

---

## Non-goals

<!-- installer/session: explicit list of what this contract does NOT cover for this
     project, so a future reader doesn't assume silence means "not decided yet." -->

{{non-goals-list}}

## Stage

<!-- installer/session: what's live now vs. pain-gated for later, and the trigger that
     graduates each stage. -->

{{stage-notes}}

---

## Findings (mined from this project's own git history)

<!-- installer/session: THE MINING METHOD — run this whenever findings are seeded or
     refreshed. Never skip step 4.
     1. `git log` for the most-rewritten files (high commit count on one path = churn).
     2. For each, read the diffs: what actually changed release over release?
     3. Root cause: what assumption or undecided rule made the first version wrong?
     4. Which gate section (§5/§6/§7) would have caught it if answered up front?
     Format each finding: what got rewritten → root cause → section it strengthens. -->

Each is a real rewrite traced to the decision that, made up front, would have prevented it.

- **Finding {{n}} ({{short-name}}):** {{what-got-rewritten}} → **{{root-cause}}** →
  strengthens **§{{section}}** _(churn: {{file-or-path}}, {{commit-count}} commits)_

---

## Definition of done (per feature)

- [ ] §1–§4 describe the feature.
- [ ] Every applicable §5 row validated (with evidence) or deferred with a reason.
- [ ] Every applicable §6 row has a recorded choice.
- [ ] Every §7 row checked against the actual queries/calls written.
- [ ] Then — and only then — code.
