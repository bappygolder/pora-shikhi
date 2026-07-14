# Plan: Drag Drop Indicator + Drop Polish for CustomPresetCreator

**Version at time of writing:** v1.14.2  
**File:** `components/path/CustomPresetCreator.tsx`

---

## Context

The tile grid drag-to-reorder in `CustomPresetCreator` was rebuilt in v1.14.2 using a custom
`GestureDetector` + RNGH v2 `Gesture.Pan()` system (replaced `react-native-draggable-flatlist`
which had Y-axis-only drop detection). Drag now works correctly — the right individual tile moves.

Two visual issues remain:

1. **No drop indicator** — there is no visual cue showing where the tile will land. The user is
   dragging blind.
2. **Blurry/chaotic drop** — when the user releases, the tile snaps back with a spring animation
   AND the grid reorders instantly. The combined motion looks like a blur/chaos. The user wants
   it to feel calm: show a blue insertion line while dragging, then reshuffle cleanly on drop.

---

## What to build

### Preferred interaction model (user's words: "make it simpler")

- The dragged tile **stays visually in its original slot** (do NOT translate it across the grid)
- While dragging: show a **blue vertical insertion bar** (≈3px wide × tileSize tall) that slides
  into the gap before the target index tile as the user moves
- On drop: remove the insertion bar and **animate the grid reorder** using `LayoutAnimation` so
  tiles slide smoothly into their new positions (not a jarring instant reshuffle)

---

## Current architecture (what exists in v1.14.2)

### `DraggableTile` (lines ~53–210)

Each tile has:
- `useSharedValue` for `offsetX`, `offsetY`, `scale`
- `animStyle` applies `translateX`, `translateY`, `scale`, `zIndex`, `opacity`
- `Gesture.Pan().onStart/onUpdate/onEnd/onFinalize`
- `onStart`: sets `scale` to 1.08, calls `runOnJS(onDragStart)(index)`
- `onUpdate`: updates `offsetX/Y`, calls `runOnJS(onDragMove)(index, absX, absY)`
- `onEnd`: springs `offsetX/Y` back to 0, calls `runOnJS(onDragEnd)(index, absX, absY)`
- `onFinalize`: also springs back to 0 (safety fallback)

### `handleDragMove` (line ~343) — **currently a no-op**

```ts
const handleDragMove = useCallback((_index: number, _absX: number, _absY: number) => {
  // Could highlight the target slot here — skipped for now
}, []);
```

This is the hook point. **This is where to call `setDropTargetIndex`.**

### `getTargetIndex` (line ~357)

Already computes the correct target index from `(absX, absY)` by:
1. Converting absolute coords → grid-relative using `gridPageOffset` + `scrollOffsetY`
2. Hit-testing each tile's rect (from `tileLayouts` ref)
3. Falling back to nearest tile centre

This function **already works** — reuse it in `handleDragMove`.

### `draggingIndex` state (line ~222)

`null` when idle, `number` when a tile is being dragged. **Add `dropTargetIndex`** alongside it.

### Grid render (find via `tileGrid` style or the `View ref={gridRef}`)

Currently renders tiles like:
```tsx
{orderedCards.map((item, index) => (
  <DraggableTile key={...} index={index} isDragging={draggingIndex === index} ... />
))}
```

---

## Implementation steps

### Step 1 — Remove translate animation from `DraggableTile`

The tile should not physically move. Strip `translateX` and `translateY` from `animStyle` — keep
only `scale`, `zIndex`, `opacity`. Also remove `startX`/`startY` shared values and the
`offsetX/Y` update lines in `onUpdate`. Keep `onUpdate` calling `runOnJS(onDragMove)`.

```ts
// animStyle — BEFORE
transform: [
  { translateX: offsetX.value },
  { translateY: offsetY.value },
  { scale: scale.value },
],

// animStyle — AFTER
transform: [{ scale: scale.value }],
```

Also remove the `offsetX/Y` spring-back in `onEnd`/`onFinalize` (no longer needed).

### Step 2 — Add `dropTargetIndex` state

```ts
const [dropTargetIndex, setDropTargetIndex] = useState<number | null>(null);
```

Wire it up:
- `handleDragStart`: keep `setDraggingIndex(index)`, also `setDropTargetIndex(index)`
- `handleDragMove`: call `setDropTargetIndex(getTargetIndex(absX, absY, currentCount))`
  — needs access to `orderedCards.length`; pass it via a ref or closure
- `handleDragEnd`: call `setDropTargetIndex(null)` then do the splice
- `reset()`: add `setDropTargetIndex(null)`

### Step 3 — Render the blue insertion bar

Add a small `InsertionBar` component:

```tsx
function InsertionBar({ tileSize }: { tileSize: number }) {
  return (
    <View
      style={{
        width: 3,
        height: tileSize,
        backgroundColor: '#3b82f6',
        borderRadius: 1.5,
        marginBottom: 8,
        alignSelf: 'center',
      }}
    />
  );
}
```

In the grid render, inject it **before** the tile at `dropTargetIndex` (and after the last tile if
`dropTargetIndex === orderedCards.length`):

```tsx
{orderedCards.map((item, index) => (
  <React.Fragment key={item.type === 'letter' ? item.card.id : item.id}>
    {draggingIndex !== null && dropTargetIndex === index && dropTargetIndex !== draggingIndex && (
      <InsertionBar tileSize={tileSize} />
    )}
    <DraggableTile ... isDragging={draggingIndex === index} />
  </React.Fragment>
))}
{draggingIndex !== null && dropTargetIndex === orderedCards.length && (
  <InsertionBar tileSize={tileSize} />
)}
```

Don't show the bar when `dropTargetIndex === draggingIndex` (would-be no-op drop).

### Step 4 — Animate the grid reorder with LayoutAnimation

In `handleDragEnd`, before calling `setOrderedCards`, trigger a `LayoutAnimation`:

```ts
import { LayoutAnimation, Platform } from 'react-native';

const handleDragEnd = useCallback(
  (fromIndex: number, absX: number, absY: number) => {
    setDropTargetIndex(null);
    setDraggingIndex(null);
    setOrderedCards((prev) => {
      const toIndex = getTargetIndex(absX, absY, prev.length);
      if (toIndex < 0 || toIndex === fromIndex) return prev;

      if (Platform.OS !== 'web') {
        // LayoutAnimation only works reliably on native
        LayoutAnimation.configureNext(LayoutAnimation.Presets.easeInEaseOut);
      }

      const next = [...prev];
      const [moved] = next.splice(fromIndex, 1);
      next.splice(toIndex, 0, moved);
      return next;
    });
  },
  [getTargetIndex],
);
```

On web, `LayoutAnimation` is not supported — tiles will still reshuffle cleanly because the
translate animation has been removed (Step 1), so there is no competing motion.

---

## After implementing

1. `npx tsc --noEmit` — 0 errors
2. `node --test --require tsx/cjs 'lib/**/*.test.ts'` — all 73 tests pass
3. Bump patch: v1.14.2 → v1.14.3 in both `package.json` and `app.json`
4. Commit to `main`
5. Restart Expo server: `pkill -f expo; pkill -f metro; npx expo start --web --port 8081 --clear &`
6. Confirm server live at `http://localhost:8081` and report version

---

## Verification checklist

- [ ] Drag a tile — it scales up slightly but stays in its grid slot
- [ ] Blue vertical bar appears between tiles showing the drop target (updates as you move)
- [ ] Bar does NOT appear when hovering over the tile's own position (no-op drop)
- [ ] Release — bar disappears, tiles reshuffle to new order (smooth on native, instant-but-clean on web)
- [ ] ✕ and ✎ buttons still work with normal click (no drag triggered)
- [ ] Modal still scrolls with many tiles
- [ ] Version shows v1.14.3 in menu footer
