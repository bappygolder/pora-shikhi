# FIX-08 — Readable path screens on small devices

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=8 dollar=1 ease=4 urgency=3
**Automation**: T2
**Touches**: components/path/CustomPresetCreator.tsx, components/path/CustomPath.tsx, components/path/FlatPath.tsx, components/path/PathSwitcher.tsx, components/path/PresetDetailModal.tsx, components/path/PresetPath.tsx, lib/theme.tsx
**Mentions**: 0 (last: —)

## What this context window does

Keep existing path and supervisor controls legible and reachable on small screens in both themes, without a redesign.

## Prerequisites

- [FIX-07](../fixes/FIX-07-drag-reorder-stabilization-long-press-and-scroll.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: This expands the old colour-only scope to concrete small-device control failures.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `components/path/CustomPresetCreator.tsx`
- `components/path/CustomPath.tsx`
- `components/path/FlatPath.tsx`
- `components/path/PathSwitcher.tsx`
- `components/path/PresetDetailModal.tsx`
- `components/path/PresetPath.tsx`
- `lib/theme.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Convert hardcoded path/modal colours to semantic theme roles using PresetPath and useTheme as the existing pattern. Inspect active, selected, disabled, warning, and focus states; do not equate similar hex values with identical meaning.
2. Fix short-viewport modal layout: title/content/actions remain reachable with an outer scroll or bounded content area. The on-screen keyboard must not permanently obscure Save/Practice or trap the user in the creator.
3. Give small edit/delete/move buttons nonoverlapping accessible hit areas (aim for at least 44 CSS px), clear labels, and visible focus. Preserve compact reading cards; expand the button target rather than making all glyph cards huge.
4. Avoid clipping vowel-mark/context display, long words, milestone markers, or translated labels. Support text scaling and narrow widths without horizontal overflow.
5. Check 320×568 and 390×844 viewports, light/dark/system theme, and a short landscape viewport. Keep save/practice/break/close controls operable by keyboard and touch. Do not alter the overall design direction or navigation model.

## Verification checklist

- [ ] Browser checks confirm reachable actions, no horizontal overflow, meaningful contrast, and unclipped Bangla/context glyphs in the declared matrix.
- [ ] Theme switching while creator/detail modal is open updates every surface; focus/labels remain useful.
- [ ] Typecheck and existing interaction tests pass; add layout-specific regression evidence only where it catches a real failure.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Keep existing path and supervisor controls legible and reachable on small screens in both themes, without a redesign.
1. Open creator/detail on a narrow short screen in dark mode; scroll and reach all actions.
2. Increase text size and focus the text input; dismiss the keyboard and save or practise without losing input.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-08-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/ux/UX-01-help-info-overlay.md`
