# Custom Preset Tile Grid — Equal Sizing & Drag Handle

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix unequal tile sizes in the CustomPresetCreator card grid and add a drag handle visual indicator.

**Architecture:** Single-file change in `components/path/CustomPresetCreator.tsx`. Tile sizing moves from `flex: 1 + aspectRatio: 1` to computed explicit `width + height` via `useWindowDimensions`. A 3-dot drag handle is added as an absolutely-positioned View at the bottom of each tile.

**Tech Stack:** React Native, Expo, `react-native-draggable-flatlist`, `useWindowDimensions`

---

## Recommended Model
- Model: Sonnet 4.6 (`claude-sonnet-4-6`)
- Complexity: Low
- Reason: Single-file UI adjustment with no algorithmic changes

---

## Root Cause of Unequal Tiles

`DraggableFlatList` with `numColumns={3}` wraps items in flex rows via `columnWrapperStyle`. Each tile currently uses `flex: 1`, so:

- Full row (3 tiles) → each tile gets 1/3 width ✓
- Partial last row (2 tiles) → each tile stretches to 1/2 width ✗ → visibly wider/larger

**Fix:** Compute a fixed pixel `tileSize` from `useWindowDimensions`, then apply `width: tileSize, height: tileSize` on each tile inline.

---

## File Map

| File | Change |
|---|---|
| `components/path/CustomPresetCreator.tsx` | Add `useWindowDimensions`, computed `tileSize`, update `cardTile` style, add drag handle View + styles |

---

## Task 1 — Compute tile size from window dimensions

**Files:**
- Modify: `components/path/CustomPresetCreator.tsx`

- [ ] **Step 1: Add `useWindowDimensions` to the React Native import**

Find the existing `import { ... } from 'react-native'` at the top. Add `useWindowDimensions`:

```tsx
import { ..., useWindowDimensions } from 'react-native';
```

- [ ] **Step 2: Ensure `useMemo` is imported from React**

```tsx
import React, { useCallback, useMemo, useState } from 'react';
```

- [ ] **Step 3: Add tile size computation inside the component body**

After the existing `useState` declarations (around line 85–90), add:

```tsx
const { width: windowWidth } = useWindowDimensions();
const tileSize = useMemo(() => {
  const MODAL_MAX_WIDTH = 540;
  const CONTENT_PADDING_H = 32; // 16px each side from scrollContent.paddingHorizontal
  const TILE_GAP = 8; // columnWrapper gap
  const contentWidth = Math.min(windowWidth, MODAL_MAX_WIDTH) - CONTENT_PADDING_H;
  return Math.floor((contentWidth - TILE_GAP * (CARD_COLUMNS - 1)) / CARD_COLUMNS);
}, [windowWidth]);
```

- [ ] **Step 4: Run TypeScript check**

```bash
npx tsc --noEmit
```

Expected: no errors.

---

## Task 2 — Apply fixed tile size in renderItem + update styles

**Files:**
- Modify: `components/path/CustomPresetCreator.tsx` (renderOrderedCard ~line 164, styles ~line 643)

- [ ] **Step 1: Pass computed `tileSize` into the tile Pressable**

In `renderOrderedCard`, the outer `<Pressable>` currently uses `creatorStyles.cardTile`. Merge in the computed size:

```tsx
<Pressable
  onLongPress={drag}
  delayLongPress={150}
  style={[
    creatorStyles.cardTile,
    { width: tileSize, height: tileSize },
    isActive && creatorStyles.cardTileActive,
  ]}
>
```

- [ ] **Step 2: Remove `flex: 1` and `aspectRatio: 1` from `cardTile` StyleSheet**

Find `cardTile` in the StyleSheet (around line 646). Replace with:

```ts
cardTile: {
  borderRadius: 8,
  borderWidth: 1,
  borderColor: '#e5ddc7',
  backgroundColor: '#fff',
  alignItems: 'center',
  justifyContent: 'center',
  marginBottom: 8,
  overflow: 'hidden',
},
```

(Width and height are now supplied inline per tile — `flex: 1` and `aspectRatio: 1` are removed.)

- [ ] **Step 3: Update `columnWrapper` to left-align the partial last row**

```ts
columnWrapper: {
  gap: 8,
  justifyContent: 'flex-start',
},
```

- [ ] **Step 4: Run TypeScript check**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 5: Visual check in Expo**

Start Expo if not running: `npx expo start --web`

Open the Custom Path modal. Add 5 cards (non-multiple of 3). Verify: all tiles are identical size; last row (2 tiles) tiles are the same square size as the first row, left-aligned.

---

## Task 3 — Text visibility: padding and minimumFontScale

**Files:**
- Modify: `components/path/CustomPresetCreator.tsx`

- [ ] **Step 1: Add `minimumFontScale` to the tile label `<Text>`**

Find the label `<Text>` in `renderOrderedCard` (around line 193):

```tsx
<Text
  style={creatorStyles.cardTileText}
  numberOfLines={1}
  adjustsFontSizeToFit
  minimumFontScale={0.5}
>
  {label}
</Text>
```

(`minimumFontScale={0.5}` allows the text to shrink to 50% of `fontSize: 26` = 13px minimum before clipping.)

- [ ] **Step 2: Add `paddingHorizontal` to `tileLabelArea`**

Find `tileLabelArea` in the StyleSheet (around line 667). Add `paddingHorizontal: 8`:

```ts
tileLabelArea: {
  flex: 1,
  alignItems: 'center',
  justifyContent: 'center',
  width: '100%',
  paddingHorizontal: 8,
},
```

- [ ] **Step 3: Visual check**

Add tiles with short (`ক`), medium (`কলম`), and long (`বাংলাদেশ`) text. All labels should be visible and not clip the tile edge.

---

## Task 4 — Drag handle visual indicator

**Files:**
- Modify: `components/path/CustomPresetCreator.tsx`

- [ ] **Step 1: Add drag handle View inside `renderOrderedCard`**

After the `tileLabelArea` Pressable block and before the remove button, add the handle (hidden while editing):

```tsx
{isEditing ? (
  <TextInput ... />
) : (
  <Pressable onPress={...} style={creatorStyles.tileLabelArea}>
    <Text ...>{label}</Text>
  </Pressable>
)}
{!isEditing && (
  <View style={creatorStyles.tileDragHandle}>
    {[0, 1, 2].map((i) => (
      <View key={i} style={creatorStyles.tileDragDot} />
    ))}
  </View>
)}
<Pressable onPress={() => removeCard(item)} style={creatorStyles.tileRemoveBtn} hitSlop={6}>
  <Text style={creatorStyles.tileRemoveBtnText}>✕</Text>
</Pressable>
```

- [ ] **Step 2: Add drag handle styles to StyleSheet**

After `tileRemoveBtnText` (around line 703), add:

```ts
tileDragHandle: {
  position: 'absolute',
  bottom: 6,
  left: 0,
  right: 0,
  flexDirection: 'row',
  justifyContent: 'center',
  gap: 3,
  pointerEvents: 'none',
},
tileDragDot: {
  width: 3,
  height: 3,
  borderRadius: 1.5,
  backgroundColor: '#c8c0ad',
},
```

- [ ] **Step 3: Run TypeScript check**

```bash
npx tsc --noEmit
```

Expected: no errors.

- [ ] **Step 4: Visual and interaction check**

Verify: 3 small grey dots appear at the bottom center of each tile when not editing. Long-press on any tile initiates drag-to-reorder. Verify the dots disappear correctly when a tile is in edit mode.

---

## Task 5 — Final checks and commit

- [ ] **Step 1: Run full test suite**

```bash
node --test --require tsx/cjs 'lib/**/*.test.ts'
```

Expected: all tests pass (56+).

- [ ] **Step 2: Invoke version bump skill**

Use the `bornomala-version-bump` skill to bump the version.

- [ ] **Step 3: Commit**

```bash
git add components/path/CustomPresetCreator.tsx
git commit -m "fix(ui): equal tile sizing in preset creator grid, drag handle indicator"
```

---

## End-to-End Verification

1. Open the Custom Path modal from the Fast Path tab
2. Add 4, 5, or 7 cards (any non-multiple of 3)
3. All tiles are the same square size — no last-row stretching
4. Short (1-char) and long (7+ char) labels are both readable
5. Each tile has 3 small grey dots at its bottom centre
6. Long-press any tile → drag to reorder works
7. `npx tsc --noEmit` → no errors
8. `node --test --require tsx/cjs 'lib/**/*.test.ts'` → all pass
