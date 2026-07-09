# Guardrails

Operating model for how work gets delegated, tiered, and gated by a human. Installs prune
to what the project actually needs; the shape is portable, the specifics (which model,
which gate) are per-project.

## Delegation model

- **The lead model does judgment and validation:** architecture calls, product/UX
  judgment, anything security- or privacy-sensitive, and it validates every sub-agent's
  output before it lands — a sub-agent's summary describes what it *intended* to do, not
  necessarily what it did.
- **Sub-agents do well-specified execution and sweeps:** implementation with a detailed
  spec (per-screen UI, mechanical refactors), codebase-wide searches, parallelizable work
  with a clear definition of done. Give them enough context to make judgment calls, not just
  a narrow instruction — a terse command-style prompt to a fresh agent produces shallow,
  generic work.
- The lead never rubber-stamps a sub-agent's own claim of success; it checks the actual
  diff/output against what was asked.

## Model tiering

- **Cheap/fast models** for mechanical evaluation, extraction, and search — tasks with a
  narrow, checkable definition of done.
- **Strong models** for judgment: architecture, product decisions, anything where a wrong
  call is expensive to unwind.
- Match the model to the task's actual difficulty, not to habit — over-using a strong model
  on mechanical work is waste; under-using one on a judgment call is risk.

## Human gates

These require explicit human approval — no agent proceeds past them alone:

- **PR merge** — no self-merge, ever (see below).
- **Version tag / release** — see `rituals/release.md`; never silently tag.
- **Destructive or irreversible operations** — force-push, hard reset, deleting data,
  anything that can't be undone by re-running the work.
- **Third-party skill/tool installs** — vetted one at a time, behind approval; not batch-
  installed on trust.

## No-self-merge

An agent may not merge its own newly authored PR without human review, regardless of how
confident it is or how mechanical the change looks. This is not a suggestion to work around
when it's inconvenient — if merge is blocked, the PR waits for the human.

## Page-only-on-BLOCKED

The operating model exists so the owner can be away from the computer. Never propose
babysitting check-ins ("should I keep going?", periodic status pings). Work autonomously
until genuinely blocked — a decision only a human can make, a gate above, or missing
information that can't be inferred — and page only then.

## No-op runs report as no-op, not progress

If a session finds nothing to do, or a planned action turns out to already be done or
inapplicable, say so plainly. Do not manufacture busywork or inflate a no-op into a summary
that reads like progress — an honest "nothing to do here" is more useful than padded output.
