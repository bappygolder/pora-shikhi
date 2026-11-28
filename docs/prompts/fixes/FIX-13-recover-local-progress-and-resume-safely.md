# FIX-13 — Recover local progress and resume safely

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=2 ease=3 urgency=4
**Automation**: manual
**Touches**: App.tsx, lib/learning.ts, data/banglaLetters.ts, lib/theme.tsx
**Mentions**: 0 (last: —)

## What this context window does

Protect anonymous local progress, restore coherent sessions, and provide a practical recovery path without introducing accounts.

## Prerequisites

- [CTX-19](../build/CTX-19-check-reading-of-the-chosen-text.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Anonymous persistence is the core data boundary; ordering, migration, and recovery need coordinated handling.
- Codex model: gpt-5.6-sol
- Effort: High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `App.tsx`
- `lib/learning.ts`
- `data/banglaLetters.ts`
- `lib/theme.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Consolidate local persistence behind a small repository helper in lib/ with versioned envelopes and runtime validation for progress, paths, target metadata/results, session snapshots, and preferences. Reuse validation introduced by FIX-06; do not create competing parsers.
- Hydrate related state before enabling grading. A snapshot identifies the path/card-set revision, eligible queue, presentation state, fairness counters, and FIX-03 accumulated timing/counters. Only resume if IDs and revision remain valid; otherwise rebuild safely from saved progress.
- Reload never treats background time as active practice. Restore paused and offer Resume for an unfinished session. Never restore a grade in flight or accept a stale presentation token; a captured result cannot be applied twice.
- Serialize writes so an older save cannot overwrite newer progress. Persist accepted transitions promptly; flush on controlled navigation/pause and use platform lifecycle hints as best effort. Do not rely solely on beforeunload or promise writes during process termination. Show "not saved" with Retry on failure; do not silently overwrite malformed data with empty defaults.
- Preserve recoverable raw corrupt data under a bounded backup key before an explicit reset. Isolate invalid fields/entries where safe; a blocked storage API still allows an in-memory session with an honest persistence warning. No promise of surviving browser data deletion.
- Add local export/import of a versioned backup containing paths, progress, goal checks, and necessary preferences. No external service. Validate before applying; show preview counts and a replace confirmation, preserve a pre-import recovery copy, and do not partially apply invalid input. Bound file size and record count; reject unknown future schemas with an explanation. Use a 2 MB input cap for this small local dataset, adjustable in one validation constant.
- Delete/reset operations describe their scope and preserve unrelated path data. Existing legacy keys migrate idempotently; an interrupted migration can resume. Do not clear old data before a valid new envelope has been saved.

## Evidence
Test the storage boundary with a fake adapter supporting malformed payloads, rejected reads/writes, reordered promise completion, and simulated interruptions. Verify the real browser implementation separately; unit mocks are not proof of persistence across tab closure.

## Verification checklist

- [ ] Save/reload restores progress, target, selection, and paused session with consistent queue membership; changed/deleted paths rebuild safely.
- [ ] Rejected/late writes, corrupt fields, unknown schema, migration interruption, and unavailable storage do not silently lose valid data.
- [ ] Export/import round trip; invalid/oversize backup leaves existing data untouched; accepted replacement has recoverable pre-import copy.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Protect anonymous local progress, restore coherent sessions, and provide a practical recovery path without introducing accounts.
1. Practise, pause, close/reopen the app, and resume; saved grades remain and idle time is excluded.
2. Export a backup, import it into an isolated test profile, then try invalid input; valid data restores and invalid input changes nothing.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-13-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-07-drag-reorder-stabilization-long-press-and-scroll.md`
