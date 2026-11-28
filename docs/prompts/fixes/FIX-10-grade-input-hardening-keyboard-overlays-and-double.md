# FIX-10 — Grade input hardening keyboard overlays and double taps

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=2 ease=4 urgency=5
**Automation**: T2
**Touches**: App.tsx, lib/learning.test.ts, components/path/CustomPresetCreator.tsx
**Mentions**: 0 (last: —)

## What this context window does

Accept exactly one intentional grade for each displayed presentation and prevent shortcuts, double taps, and stale closures from corrupting learning progress.

## Prerequisites

- [FIX-06](../fixes/FIX-06-custom-preset-lifecycle-practice-selection-and-persistence.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: Input and side-effect behaviour is fully specified, with a narrow regression matrix.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `App.tsx`
- `lib/learning.test.ts`
- `components/path/CustomPresetCreator.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Define one canGrade condition used by buttons and keyboard. Block while loading, paused, in break/goal/celebration screens, in a menu/modal/editor, during card transition, or without a valid current presentation. Extend it as later prompts add session phases.
2. Ignore KeyboardEvent.repeat and key events originating from inputs, textareas, contentEditable, or composition/IME. A held Space produces one grade until release and a fresh press; do not describe a throttle of repeated grades as success.
3. Use a presentation token/generation and synchronous acceptance guard. Two inputs in the same frame must not both grade; a stale delayed action after path switch or unmount must do nothing. Functional updaters alone are insufficient for this guarantee.
4. Compute grade/progress/attempt counters in one pure transition from current state. Move AsyncStorage writes and other side effects out of state updater callbacks; Strict Mode must not duplicate writes, celebrations, or grades.
5. Keep feedback on the graded card for approximately 250–350 ms, then show the next card. A one-card path still gets a new presentation token and visible transition. Respect reduced motion without removing duplicate-input protection.

## Verification checklist

- [ ] Holding Space for 3 seconds accepts exactly one grade; a new press after release accepts the next.
- [ ] Same-frame double tap/keyboard-plus-tap accepts one; progress, total attempts, and per-card attempts agree.
- [ ] Every blocking overlay/focus/IME state rejects grading; an old transition after path switch cannot alter the new path.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Accept exactly one intentional grade for each displayed presentation and prevent shortcuts, double taps, and stale closures from corrupting learning progress.
1. Hold Space, double-tap Correct, and type spaces/arrows inside the custom editor; only intentional visible-card grades count.
2. Open an overlay and press grading shortcuts; progress stays unchanged.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-10-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-12-prevent-starvation-and-repeated-learning-loops.md`
