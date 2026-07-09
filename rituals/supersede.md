# Ritual — Supersede

How a doc dies. Applies to any file in the doc map — state docs, plans, specs, whole
sections of a router. No doc is ever abandoned silently.

## The two legal deaths

A doc that no longer serves its role must be killed one of two ways:

**(a) Superseded-by header.** If a new doc takes over the role, add a one-line header to the
old one pointing at the successor: `> Superseded by <path> — <one-line reason>.` Leave the
old content in place for historical reference; the header is what stops it from being read
as current.

**(b) Move to `docs/archive/`.** If nothing replaces the doc's role (the role itself is
gone), move the file to `docs/archive/` with a one-line reason committed alongside it (in
the commit message, or a leading note in the file itself).

## Steps

1. Identify every doc that currently claims the role the new/changed doc now serves.
2. Apply (a) or (b) to each — never both silence and a new doc coexisting.
3. **Fix every reference** to the old doc (router doc map, other docs' links) to point at the
   successor, or remove the reference if archived.
4. Verify: grep the repo for the old doc's filename and any "start here" / "read first"
   language it used — nothing should still claim that authority.

## Why

The single biggest documented chaos pattern in this framework's source material was
accretion without a supersede ritual: two competing "start here" docs, four overlapping
"what's next" authorities, stray handoffs coexisting with the real state system, months-old
one-shot docs never cleaned up. All five traced to the same root cause — no honest single
index, no rule for retiring a doc. The router's doc map is that index; this ritual is what
keeps it honest.

## Anti-pattern

Leaving an old doc in place, unlinked but not marked, "just in case" — it will get read by
someone who doesn't know it's dead, and it will disagree with the doc that replaced it.
