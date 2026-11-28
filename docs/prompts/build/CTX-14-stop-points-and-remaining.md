# CTX-14 — Mastery Stop Points + Remaining-Steps Indicator

> **2026-09-05 scope review:** Progression and session boundaries now belong to FIX-02/FIX-03; goal-reading evidence belongs to CTX-19. Old arbitrary mastery settings are not in this wave. No implementation was executed by this status reconciliation.


**Status**: ⏸ Deferred
**Author tool**: Codex (gpt-6)
**Created**: 2026-05-10
**Roadmap link**: `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-14`
**Touches**: `App.tsx`, `lib/learning.ts` (helper functions + settings seam)
**Risk**: Low-Medium
**Parallel-safe with**: CTX-09 (different files), CTX-16
**Depends on**: CTX-10 (stats modal exists), CTX-12 (Reanimated available)
**$ value**: 4000
**Urgency**: 4
**Score**: 6

## What this context window does

Show learners how far they are from mastery at every level — per card, in the stats modal, and in the path header. Add a terminal "course complete" state when all cards in a preset are mastered. Wire `masteryTarget` through a `userSettings` object to prepare the seam Teacher Mode (CTX-17) will use.

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Worktree

Branch: `feat/ctx-14-stop-points` off `main` after CTX-12 lands.

## Recommended model

Sonnet 4.6 (`claude-sonnet-4-6`) — helper functions + UI indicators.

---

## Prompt to paste

```markdown
## Before starting

Confirm CTX-10 and CTX-12 are merged:
git log --oneline -5

**Read these files first:**
- `lib/learning.ts` — full file (understand MASTERY_TARGET, LetterProgress, applyGrade)
- `lib/learning.test.ts` — existing test suite
- `App.tsx` — find practice screen header, path screen header, and the LetterStatsModal added in CTX-10
- `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-14` section

---

## Checklist

- [ ] **Settings seam:** Create a `userSettings` object (can be a simple constant for now):
  ```typescript
  const userSettings = {
    masteryTarget: MASTERY_TARGET, // default 10
  };
  ```
  Replace all direct reads of `MASTERY_TARGET` in `App.tsx` with `userSettings.masteryTarget`. This is the forward-compat seam Teacher Mode (CTX-17) will override.

- [ ] **`getRemainingForCard` helper in `lib/learning.ts`:**
  ```typescript
  function getRemainingForCard(
    progress: LetterProgress,
    settings: { masteryTarget: number }
  ): { repsLeft: number; mastered: boolean }
  ```
  Returns `repsLeft = Math.max(0, settings.masteryTarget - progress.correctCount)`.

- [ ] **`getPathProgress` helper in `lib/learning.ts`:**
  ```typescript
  function getPathProgress(
    allProgress: Record<string, LetterProgress>,
    presetCardIds: string[],
    settings: { masteryTarget: number }
  ): { mastered: number; total: number; percentComplete: number; isComplete: boolean }
  ```

- [ ] **Practice screen — per-card indicator:** Add a small info `ⓘ` icon next to the active card on the Shiki screen. Tap → tooltip or bottom-sheet: `"আরও X বার ঠিক হলে শেখা হয়ে যাবে"` where X = `getRemainingForCard(...).repsLeft`. If `repsLeft === 0`, show `"শেখা হয়ে গেছে! ✅"`.

- [ ] **Stats modal — reps remaining row:** In the `LetterStatsModal` (from CTX-10), add a prominent `"বাকি: X / Y"` line showing reps left vs mastery target.

- [ ] **Path screen header — progress summary:** Under the daily streak banner, add a small line: `"X / Y অক্ষর শেখা হয়েছে"` using `getPathProgress`.

- [ ] **Terminal "course complete" state:** When `getPathProgress(...).isComplete === true`, replace the path screen content with a completion screen:
  - Large ✅ + `"শেষ! সব অক্ষর শেখা হয়ে গেছে।"`
  - `"পরবর্তী ধাপ?"` button → advance to next preset, or if no next preset, show `"তুমি সব শেষ করেছ! 🎉"` and allow starting over.

- [ ] **Unit tests:** Add tests for `getRemainingForCard` and `getPathProgress` covering: mid-progress, mastered, and isComplete cases.

---

## Verification

1. `npx tsc --noEmit` — passes
2. `npm test` — all existing tests + new helper tests pass
3. `npm run web`:
   - Practice a card → ⓘ shows correct reps remaining, counts down on each correct
   - Tap ⓘ → tooltip visible
   - Stats modal → "বাকি" row shows correct count
   - Path header → "X / Y অক্ষর" updates
   - Manually master all cards in smallest preset → course complete screen appears

---

## Out of scope

- Teacher overrides (CTX-17 wires the settings seam this creates)
- Firebase sync (CTX-09)
- Engagement animations (CTX-15)

## Handoff

When complete, update status to ✅ and append:
- Branch + commit hash
- New helpers added + signatures
- New tests added
- Confirm all existing tests still pass
```
