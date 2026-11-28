# FIX-06 — Custom preset lifecycle practice selection and persistence

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=9 dollar=2 ease=3 urgency=5
**Automation**: T2
**Touches**: App.tsx, components/path/CustomPresetCreator.tsx, components/path/CustomPath.tsx, data/banglaLetters.ts
**Mentions**: 0 (last: —)

## What this context window does

Make draft practice, saved custom paths, editing, deletion, and reload use the actual chosen content without login.

## Prerequisites

- [FIX-09](../fixes/FIX-09-single-source-of-truth-for-the-displayed.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: The session interface is established; the work is a bounded draft and storage lifecycle correction.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `App.tsx`
- `components/path/CustomPresetCreator.tsx`
- `components/path/CustomPath.tsx`
- `data/banglaLetters.ts`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Add an explicit draft preset owner or resolve a draft through the shared FIX-09 transition. Unsaved practice must render exactly the preview's cards, with no temp ID persisted as a saved path selection. Closing a draft must leave a valid selection. Do not silently save on Practice.
2. Validate and load saved custom presets before resolving the selected preset at startup. Validate IDs, labels, cards, supported groups, orders, and createdAt; isolate malformed entries rather than crashing the entire app. Keep valid legacy entries and their progress.
3. Preserve stable IDs for unchanged cards when saving/editing; deduplicate identical IDs within a path. Rebuild session membership if active cards are removed/reordered. Deleting an active saved path chooses an explicit valid fallback; cancellation changes nothing.
4. Restore the last valid saved custom selection on restart; a missing ID recovers visibly. A word shared across paths must not silently redirect to a built-in path. Establish the owned draft/saved selection contract for CTX-18.
5. Keep data validation in a reusable helper, with narrow tests around the persistence boundary. FIX-13 will add broader recovery/export/resume; this prompt must still handle basic save failures visibly.

## Verification checklist

- [ ] Unsaved word-only preview practices only its words and leaves no dangling saved temp ID after restart.
- [ ] Save → select → reload restores the same custom path and progress; edit does not reset unchanged cards.
- [ ] Malformed stored preset/card, empty path, duplicate ID, and deleted selection cannot crash rendering or grade fallback content.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make draft practice, saved custom paths, editing, deletion, and reload use the actual chosen content without login.
1. Create a custom path with two words and tap Practice before saving; only those words appear.
2. Save it, reload, edit one item, then reopen it; unchanged progress remains and the saved selection restores.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-06-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-10-grade-input-hardening-keyboard-overlays-and-double.md`
