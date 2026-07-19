# Philosophy

The diagnosis and principles behind everything in this repo. Distilled from the design record
and playbook (`docs/research/`), kept to one page because it's meant to be *held in mind*, not
referenced. Every template, ritual, and rule downstream is one of these principles made concrete.

## The diagnosis

Six months of building Hadaya produced significant rework — and the rework did **not** come from
bad code or weak review. It came from **fuzzy specs**: decisions deferred until the code forced
them, then rewritten to match what should have been decided up front. Every mined failure class
(980 commits of churn) reduces to a decision nobody made or an assumption nobody validated.

Three consequences order the whole system:

1. **Fix the spec layer, not the build layer.** A review factory checks code against a spec;
   when there is no firm spec, it catches nothing that matters.
2. **The bottleneck is decision availability, not build capacity.** Models can build faster
   than a human can close decisions. So the human's job is closing decisions; the system's job
   is executing closed ones — and never inventing scope that isn't there.
3. **The goal is yield, not speed.** More output from a fuzzy spec is faster sloppiness.
   Agentic *yield* = usable code per unit of effort, rework driven toward zero.

## The loop (the destination)

```
Spec → Build → Eval → Memory → Knowledge → (sharper) Spec → …
```

Self-improving not because any component is clever, but because what Eval catches is captured,
distilled into the rubric, and binds the next Build *and* the next Eval. One rubric arbitrating
writer and reviewer is what ends writer↔reviewer thrash. Itqan v1 ships the ground this loop
stands on (the memory spine, the gates, the rituals); the loop itself is adopted stage by stage,
each stage behind its own felt pain.

## The principles

1. **Root cause of rework is upstream** — fix the spec layer, not the build layer.
2. **Decision-closure, not completeness, makes a spec good.** The test: if reading the finished
   spec you can still ask "but what about X?" where X would change the code, it isn't closed.
3. **The bottleneck is decision availability, not build capacity.**
4. **One rubric binds writer and reviewer** — it ends the negotiation.
5. **Memory makes loops self-improving** — raw capture is automatic and zero-schema;
   the rubric is distilled; a repeated lesson graduates into an enforced rule, or it will be
   re-bought (proven twice in one day).
6. **Pain-triggered upgrades, not date-triggered.** Comprehensive systems are avoidance.
   Every file, tool, and stage earns its place by relieving a pain already felt.
7. **Docs die by ritual, not abandonment** — superseded-with-reason, never silently stale.
   One entry point stays honest; state docs are verified against reality, not trusted.
8. **Different layers, different philosophies** — product layer thin & durable (invariants),
   feature layer thick & strict (closed specs), build layer mechanical (execution only).
9. **What the system does must stay legible without reading the code.** Agentic building has a
   failure mode the other principles miss: a model ships behaviour that is correct, tested, and
   reviewed, and that no human ever forms a mental model of. Nothing is broken, so nothing
   raises an alarm — and the debt compounds, because every unmapped behaviour makes the next
   spec blinder to what already exists. A behaviour map maintained as code changes is the cheap
   payment; archaeology across the diff history is the expensive one.

## A note on principle 9

It is the one principle not mined from a live instance — it comes from felt pain rather than
from evidence in the archives, and SPEC D10 records that honestly along with the condition that
would prove it wrong. It is stated here anyway because the diagnosis that opens this page is
about *upstream* fuzziness, and understanding debt is the same disease pointed backwards: a spec
written against a system nobody can see clearly is fuzzy before anyone writes a line of it.
