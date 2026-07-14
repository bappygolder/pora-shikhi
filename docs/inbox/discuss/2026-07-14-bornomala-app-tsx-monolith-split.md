# App.tsx Monolith Split — Architecture Exploration

**Created**: 2026-07-14 (from the full project audit, `docs/AUDIT-2026-07.md`)
**Type**: Discuss — refactor scoping, not yet fix-ready
**Owner**: Bappy + architect session
**Status**: Open

---

## The observation

`App.tsx` is ~2,200 lines and owns everything: session engine, grading, caps, milestones, persistence, three tab screens, modals, and celebration overlays. The audit traced several shipped bugs directly to this shape — cross-feature state leaks (session counters leaking across presets), effects with stale dependency arrays (custom milestone hydration), and lookup tables that silently miss (temp preset fallback).

## Why not just refactor now

It's load-bearing and un-tested at the UI layer; a big split mid-bugfix-wave multiplies risk. The FIX-01…08 wave deliberately works within the current shape.

## What to explore

1. **Extraction seams**: session engine (state machine around initSessionState/tickCycle/applyGrade + caps) → `lib/session.ts` with tests; screens → `screens/`; persistence → `lib/storage.ts` with validated parsers (FIX-06 starts this).
2. **When**: after the FIX wave ships and before CTX-09 (accounts/Firebase) — sync will be much harder against the monolith.
3. **Cost/benefit**: is a 2-3 session refactor worth it before any accounts work, or should CTX-09 be re-scoped instead?

## Next action

Architect session (high-capability model) producing a phased extraction plan in `docs/plans/`; branch-isolated per CHANGE-ROUTING (Branch lane).
