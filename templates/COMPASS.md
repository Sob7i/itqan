<!-- profile: full -->
<!-- Multi-track orientation board. Read first, every session, once a project has more than
     one live track — that's the graduation trigger from HANDOFF.md. COMPASS is state, not
     knowledge: it tells you what's next and which per-track handoff to open, it does not
     hold the narrative (that lives in per-track handoffs or a plan doc it links to). -->

# {{project-name}} — COMPASS

> **Read this first, every session.** It is the single orientation board across all active
> tracks. It tells you *what's next* and *which handoff to open* — without re-reading the
> full plan.
>
> **Updated:** {{date}}

---

## Goal (north star)

<!-- installer: one or two sentences — the destination all tracks serve, and the ordering
     principle if one exists (e.g. "decisions close before code; agents come last"). -->

{{north-star-goal}}

---

## Tracks

<!-- session: one row per live track. Keep this table current — it's the whole point of
     COMPASS. Status uses the key below; Next action is imperative and specific; Handoff
     links to the per-track file; Blocking gate names what's stopping progress, or "none". -->

| Track | Status | Next action | Handoff | Blocking gate |
|---|---|---|---|---|
| {{track-name}} | {{status-emoji}} {{status-note}} | {{next-action}} | [{{handoff-name}}]({{handoff-path}}) | {{blocking-gate}} |

**Status key:** ✅ done · 🔨 active · 🚧 blocked · ⏸ queued

---

## ▶ START HERE

<!-- session: point at exactly one handoff — the track with the live NEXT ACTION. If two
     tracks are simultaneously actionable, say which one has priority and why. This section
     exists so a fresh session doesn't have to read the whole table to know what to do. -->

{{start-here-pointer}}

---

## Decisions ledger (LOCKED — do not re-open)

<!-- session: decisions closed at the board level (cross-track, or track-defining). LOCKED
     means a future session must treat these as settled. Reopening requires editing HERE
     first, with a reason — never silently drift back to a rejected option. -->

These were closed and must be treated as settled. If one genuinely needs revisiting, change
it *here* first, with a reason.

{{locked-decisions-list}}

---

## Assumptions open (needs a probe before the work they gate)

<!-- session: cross-track unknowns that block a specific piece of work, with what would
     resolve them. Track-local assumptions belong in that track's SPEC-CONTRACT §5 instead. -->

{{open-assumptions-list}}

---

## How to use this board (the checkpoint ritual)

Before ending a session or clearing context:

1. Update the active handoff's **State** + **NEXT ACTION**.
2. Append a dated line to that handoff's **Session log**.
3. Update the track's **row in this table** (status + next action).

A fresh session then reads this compass, opens the START HERE handoff, executes its
NEXT ACTION, and writes the log back. See `rituals/session-end.md`.
