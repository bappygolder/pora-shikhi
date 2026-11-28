# FIX-09 — Single source of truth for the displayed card

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=10 dollar=2 ease=3 urgency=5
**Automation**: manual
**Touches**: App.tsx, lib/learning.ts, lib/learning.test.ts, components/path/CustomPath.tsx
**Mentions**: 0 (last: —)

## What this context window does

Remove the display-versus-queue desynchronization that makes a chosen letter repeat or grades the wrong path. The session must be the single owner of the displayed item.

## Prerequisites

- [FIX-11](../fixes/FIX-11-restore-trustworthy-verification-baseline.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: The state ownership decision spans multiple entry points and is the central repeated-loop root cause.
- Codex model: gpt-5.6-sol
- Effort: Extra High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `App.tsx`
- `lib/learning.ts`
- `lib/learning.test.ts`
- `components/path/CustomPath.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Replace independently managed currentCardId versus cycleQueue position with one coherent session transition. A read-only derived display ID is acceptable; a second mutable display override is not. Empty/unresolvable paths produce a recoverable empty state, not a silent default-path fallback.
- Every entry point routes through the same transition: initial load, built-in/custom path selection, selected-card practice from the heatmap/stats modal, practice-list switch, edit/delete selected custom path, and creator preview. Reconcile membership and invalidate an old pending grade on every context switch.
- A targeted selection puts that item first and in the eligible rotation, including custom word cards and a previously graduated card. It does not silently switch to a built-in path when that glyph exists in both.
- Grade commits assert the item belongs to the active path and displayed presentation. Grade the displayed item, then select the next one from the same resulting session.
- Keep extraction bounded: a focused session transition/helper is appropriate; a wholesale App.tsx refactor is not.

## Reproduction and regression evidence
Reproduce before changing: choose a letter from another preset, grade several times, and compare displayed IDs with queue IDs; practise an unsaved custom path; delete the selected custom path. Add transition tests against these actual entry points or the shared controller they call, not only the shuffle helper.

## Boundary with FIX-06
This prompt owns coherent session selection and safe handling of unresolved paths. FIX-06 owns valid draft/saved preset lifecycle and hydration validation. Do not claim creator persistence fixed until that prompt runs.

## Verification checklist

- [ ] All selectable entry points display the expected first card and maintain display/grade/path membership for 20 accepted grades.
- [ ] Cross-preset selection, custom shared glyphs, editing/deleting current cards, and targeted graduated-card practice do not snap to an unrelated first card.
- [ ] Empty path and missing saved ID recover without indexing cards[0]; FIX-01 guard stays green.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Remove the display-versus-queue desynchronization that makes a chosen letter repeat or grades the wrong path. The session must be the single owner of the displayed item.
1. From another path's stats, select a letter and practise several cards; the chosen letter appears first, then the same path rotates.
2. Open a custom path, select one of its items, then edit/delete the selected path; there is no crash or unrelated grading.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-09-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-06-custom-preset-lifecycle-practice-selection-and-persistence.md`
