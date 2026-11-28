# CTX-10 — Letter Stats Drill-down

> **2026-09-05 scope review:** Stats UI already exists in App.tsx; do not blindly rerun this old build. Remaining journey checks belong to CTX-20. No implementation was executed by this status reconciliation.


**Status**: ⏸ Deferred
**Author tool**: Codex (gpt-6)
**Created**: 2026-05-10
**Roadmap link**: `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-10`
**Touches**: `App.tsx` (new stats modal), `lib/learning.ts` (schema v2→v3, adds `dayHistory`)
**Risk**: Medium
**Parallel-safe with**: CTX-09 (different files)
**Depends on**: UX-04 merged to main
**$ value**: 4000
**Urgency**: 4
**Score**: 6.5

## What this context window does

Change letter-card tap to open a stats modal instead of routing directly to practice. Modal shows attempts, correct, wrong, streak, mastery date, and days practised. Adds `dayHistory: string[]` to `LetterProgress` schema (v2→v3 migration). Includes "Practice this letter" button in the modal.

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Worktree

Branch: `feat/ctx-10-letter-stats` off `main` after UX-04 lands.

## Recommended model

Sonnet 4.6 (`claude-sonnet-4-6`) — modal UI + narrow schema migration.

---

## Prompt to paste

```markdown
## Before starting

Confirm UX-04 is merged:
git log --oneline -5

**Read these files first:**
- `lib/learning.ts` (full file — understand LetterProgress schema, current version, applyGrade)
- `lib/learning.test.ts` (understand existing tests before touching schema)
- `App.tsx` (find handleChooseLetter tap handler and the letter card render)
- `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-10` section

---

## Checklist

- [ ] **Schema v2→v3:** Add `dayHistory: string[]` (ISO date strings, e.g. `"2026-05-10"`) to `LetterProgress`. This tracks unique calendar days the card was seen. Bump `SCHEMA_VERSION` to 3. Write a migration function `migrateV2ToV3(state)` that sets `dayHistory: []` on all existing cards. Apply migration on app load (same pattern as any existing migrations).

- [ ] **Update `applyGrade`:** When a grade is applied, check if today's ISO date is already in `card.dayHistory`. If not, push it. Cap the array at 365 entries (drop oldest) to prevent unbounded growth.

- [ ] **Change tap behaviour:** Today: tapping a letter card calls `handleChooseLetter(card)` → routes to practice. New: tap → opens `LetterStatsModal`. Long-press keeps existing reset behaviour if any, otherwise no change.

- [ ] **`LetterStatsModal` component (inline in `App.tsx` or extracted to `components/LetterStatsModal.tsx`):**
  Shows from `LetterProgress`:
  - অক্ষর (letter glyph, large)
  - মোট চেষ্টা: `seenCount`
  - সঠিক: `correctCount`
  - ভুল: `wrongCount`
  - সেরা ধারা: `bestStreak`
  - শেখা হয়েছে: `mastered` → show ✅ + mastery date if true, else `—`
  - দিন অনুশীলন: `dayHistory.length`
  - প্রথম দেখা: `firstSeenAt` (formatted as Bengali date or `—` if null)
  - শেষ দেখা: `lastSeenAt` (formatted, or `—`)
  - Bottom button: "এই অক্ষর অনুশীলন করো" → calls old `handleChooseLetter(card)` and closes modal

- [ ] **Active-letter highlight:** keep existing `letterTileActive` style on the currently active card.

- [ ] **Unit test:** Add test for `dayHistory` accumulation — same day grades don't duplicate; cross-day grades add an entry; migration sets `[]` on v2 state.

---

## Verification

1. `npx tsc --noEmit` — passes
2. `npm test` — all existing 31 tests + new `dayHistory` tests pass
3. `npm run web` — tap a letter card → stats modal opens with correct data; "অনুশীলন" button routes to practice; long-press still works if it existed

---

## Out of scope

- Mastery stop-points indicator (CTX-14 — that builds on this modal)
- Firebase sync of stats (CTX-09)
- Sorting or filtering by stats

## Handoff

When complete, update status to ✅ and append:
- Branch + commit hash
- Schema version before/after
- List of new tests added
- Confirm all 31 existing tests still pass
```
