# FIX-07 — Drag reorder stabilization long press and scroll offset

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=7 dollar=2 ease=3 urgency=3
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Ends the v1.13.x–v1.14.2 drag-fix whack-a-mole by fixing the actual root causes the audit located (`docs/AUDIT-2026-07.md` §6): (1) drop-position math double-counts scroll — `getTargetIndex` adds `scrollOffsetY` to coordinates from a `measure()` that already reflects scroll, and the grid re-measures 50ms after every card-count change, typically while scrolled (CustomPresetCreator.tsx:357–425); (2) activation regressed to a bare `minDistance(4)` pan — v1.14.1 deliberately used 200ms long-press, the v1.14.2 rewrite dropped it, making the tile grid a scroll dead-zone with accidental reorders; (3) cancelled gestures still commit a reorder (`onEnd` ignores the success flag) and `draggingIndex` can stick, leaving a ghost-lifted tile. Also absorbs the two untracked plan docs: `docs/plans/bornomala-preset-drag-drop-indicator.md` (unimplemented — drop indicator, no-translate) and `docs/plans/bornomala-tile-sizing-drag.md` (outcomes shipped; archive it).

## Prerequisites

- FIX-06 merged (same component; avoid conflicting edits).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium-High
- Reason: gesture geometry + RNGH v2 web/native differences; root causes are pre-diagnosed but verification is manual on two platforms.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-06's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§6 — drag findings)
- components/path/CustomPresetCreator.tsx (gesture + geometry: ~104–145 gesture defs, ~343–425 hit-testing/measure, ~595–597 scroll tracking)
- docs/plans/bornomala-preset-drag-drop-indicator.md (the planned drop-indicator polish — implement its steps as part of this fix)

---

## Task 1 — fix the coordinate math

Make grid-space conversion scroll-correct: either re-measure with scroll compensation (record scrollOffsetY at measure time and use the delta), or measure once at scroll 0 and always add current scroll. One convention, documented in a comment, correct after (a) adding cards while scrolled, (b) window resize on web, (c) reordering while scrolled.

---

## Task 2 — restore deliberate activation

Reinstate long-press activation (~200ms, per v1.14.1's finding) via Gesture.Pan().activateAfterLongPress(200) or an equivalent LongPress+Pan composition. Tiles must scroll normally on touch-drag; reorder starts only after the hold. Verify on web AND native-style touch emulation.

---

## Task 3 — honor cancellation

In onEnd, commit the reorder only on success; onFinalize must always clear draggingIndex and reset shared values so no tile is left lifted (opacity/zIndex) after any cancellation path.

---

## Task 4 — drop indicator polish (the untracked plan)

Implement docs/plans/bornomala-preset-drag-drop-indicator.md: live drop-target indication while dragging (its InsertionBar/target-highlight approach), remove the translate-follow if the plan says so, LayoutAnimation on drop. Keep it lightweight; the plan is the spec.

---

## Task 5 — archive the stale plan docs

bornomala-tile-sizing-drag.md: outcomes shipped, architecture described is gone — move to docs/plans/archive/ (create if needed) with a one-line header note. Commit the drag-drop-indicator plan as implemented-by-this-fix with a status line at top.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Manual matrix (record results in the commit body): web drag while scrolled / native-emulated touch scroll over tiles / cancelled drag → no reorder, no stuck tile.
4. Do NOT touch this prompt's own Status/Completed fields.
5. git add components/path/CustomPresetCreator.tsx docs/plans/
   git commit -m "fix(ui): drag reorder — scroll-correct hit-testing, long-press activation, cancel-safe (audit §6)"
6. Bump patch version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Drag lands where the pointer is, after adding cards while scrolled: [PASS / FAIL]
- [ ] Grid scrolls normally; reorder needs a deliberate hold: [PASS / FAIL]
- [ ] Cancelled drag changes nothing and leaves no lifted tile: [PASS / FAIL]
- [ ] Drop indicator visible while dragging: [PASS / FAIL]
- [ ] Typecheck + tests green: [PASS / FAIL]

---

## Smoke test

**We just:** made tile reordering land exactly where you drop it, made the grid scrollable again, and added a visible drop indicator.
**Open:** http://localhost:8081 (`npm run web`)

1. **Custom path → edit a preset with 10+ cards** — scroll down, add a word, then drag a tile: it must drop exactly at the indicator, not rows away.
2. Swipe over tiles without holding — the sheet scrolls; hold ~0.2s then drag — reorder starts.

**It works if:** drops are pixel-accurate after scrolling and casual swipes scroll instead of reordering.  ·  ~3 min.

---

## What NOT to do

- Do NOT switch libraries again (no return to DraggableFlatList) — fix the existing RNGH v2 grid.
- Do NOT touch preset save/select logic (FIX-06 owns it).

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-08-dark-mode-completion-for-path-components.md`
```
