# FIX-07 — Drag reorder stabilization long press and scroll offset

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=7 dollar=1 ease=3 urgency=3
**Automation**: T2
**Touches**: components/path/CustomPresetCreator.tsx, docs/plans/bornomala-preset-drag-drop-indicator.md
**Mentions**: 0 (last: —)

## What this context window does

Make path editing scroll and reorder reliably on touch and mouse without accidental movement or stuck drag state.

## Prerequisites

- [FIX-13](../fixes/FIX-13-recover-local-progress-and-resume-safely.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: Known gesture issues are bounded, but scroll geometry and input alternatives require browser evidence.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `components/path/CustomPresetCreator.tsx`
- `docs/plans/bornomala-preset-drag-drop-indicator.md`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Read the actual gesture and measurement code after CTX-18. Use one documented coordinate convention: either viewport-to-grid with scroll delta since measurement, or stable content coordinates. Do not add full scrollOffset twice after a remeasure.
2. Recompute bounds after viewport resize, content changes, or relevant scroll changes. Dragging after adding/removing generated candidates while scrolled must land at the indicated position.
3. Restore deliberate hold-to-drag activation (approximately 200 ms); a normal swipe over the grid scrolls. Cancellation/end outside the active editor must not commit a reorder. Always clean draggingIndex, opacity, and lifted state on finalization.
4. Use a lightweight visible insertion/target indicator. Do not blindly apply an old plan's translate animation if its component architecture no longer exists.
5. Provide accessible Move earlier/Move later controls or equivalent keyboard actions for selected items, so reordering is possible without a precision drag. Preserve stable card IDs and target metadata when order changes.
6. Bound this to correctness and usability; no new drag library unless the installed one demonstrably cannot meet the contract. Record platform-specific limitations rather than presenting emulation as a physical-device result.

## Verification checklist

- [ ] Pure coordinate/index helper cases include nonzero scroll, remeasure while scrolled, variable candidate sizes, first/last positions, and cancelled drag.
- [ ] Keyboard/button reorder changes only order; cards/progress/target references stay stable.
- [ ] Touch scroll, deliberate drag, resize, and cancellation are exercised in the browser; no stuck lifted tile.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make path editing scroll and reorder reliably on touch and mouse without accidental movement or stuck drag state.
1. Scroll down in a longer custom path, add an item, hold and drag it; it lands at the visible target.
2. Swipe normally, cancel a drag, then use Move earlier; scrolling works, cancellation preserves order, and buttons reorder correctly.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-07-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-08-dark-mode-completion-for-path-components.md`
