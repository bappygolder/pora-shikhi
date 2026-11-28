# CTX-12 — Mastery Confetti + Unlock Celebration

> **2026-09-05 scope review:** Existing celebration behaviour is repaired by FIX-04; do not rerun this obsolete confetti specification. No implementation was executed by this status reconciliation.


**Status**: ⏸ Deferred
**Author tool**: Codex (gpt-6)
**Created**: 2026-05-10
**Roadmap link**: `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-12`
**Touches**: `App.tsx`, `package.json` (adds `react-native-reanimated` + confetti lib)
**Risk**: Medium
**Parallel-safe with**: CTX-09 (different files)
**Depends on**: CTX-11 merged (App.tsx serial chain)
**$ value**: 2500
**Urgency**: 3
**Score**: 5

## What this context window does

Add Reanimated to the project and wire two celebration moments: a confetti burst + banner when a card is mastered, and a bigger celebration screen when a full path completes. Respects reduced-motion preference.

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Worktree

Branch: `feat/ctx-12-confetti` off `main` after CTX-11 lands.

## Recommended model

Sonnet 4.6 (`claude-sonnet-4-6`) — animation setup + event wiring.

---

## Prompt to paste

```markdown
## Before starting

Confirm CTX-11 is merged:
git log --oneline -5

**Read these files first:**
- `App.tsx` — find `applyGrade` / `handleGrade`, and any existing mastery event or path-complete check
- `package.json` — check if `react-native-reanimated` is already installed
- `docs/plans/bornomala-roadmap-may2026-improvements.md` → `### CTX-12` section

---

## Checklist

- [ ] **Install dependencies:**
  ```bash
  npx expo install react-native-reanimated react-native-confetti-cannon
  ```
  Add Reanimated babel plugin to `babel.config.js`:
  ```js
  plugins: ['react-native-reanimated/plugin']
  ```

- [ ] **Check reduced-motion:** Import `AccessibilityInfo` from React Native. Add a `useReducedMotion()` hook (or inline check) that reads `AccessibilityInfo.isReduceMotionEnabled()`. All animations below must check this and show a static badge instead if true.

- [ ] **Card mastery celebration:** In `applyGrade` (or wherever mastery is detected), when a card transitions to `mastered: true`, trigger:
  - A confetti burst from `react-native-confetti-cannon` (or equivalent) centered on the card
  - A brief banner `"🎉 শিখলে!"` that auto-dismisses after 2s

- [ ] **Path-complete celebration:** When all cards in the active preset reach `mastered: true`, show a full-screen celebration overlay:
  - Large ✅ + `"শাবাশ! পথ শেষ!"`
  - Confetti rain for 3s
  - A "পরবর্তী পথ" button that advances to the next preset (or dismisses if no next)
  - Reduced-motion fallback: static overlay, no confetti

- [ ] **Dev trigger:** In the debug/dev menu (if one exists), add a "Test confetti" button to fire the mastery celebration without needing to actually master a card.

---

## Verification

1. `npx tsc --noEmit` — passes
2. `npm test` — all tests pass (no algorithm changes)
3. `npm run web`:
   - Master a card (or use dev trigger) → confetti + banner appear
   - Reduced-motion ON (simulate via OS setting) → static badge, no animation
   - Path complete (force via dev menu) → full-screen celebration

---

## Out of scope

- Color-progression on bars (CTX-15)
- Hearts/stars animations (CTX-15)
- Toast milestone system (CTX-15)

## Handoff

When complete, update status to ✅ and append:
- Branch + commit hash
- Packages added + versions
- Confirm reduced-motion path tested
```
