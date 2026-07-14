# FIX-06 — Custom preset lifecycle practice selection and persistence

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=8 dollar=3 ease=3 urgency=5
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Fixes the CRITICAL custom-preset lifecycle bugs found by the 2026-07-14 audit (`docs/AUDIT-2026-07.md` §6): (1) tapping "অনুশীলন করুন" (Practice) from the preset creator silently practices the DEFAULT vowel preset, not the user's drafted cards — `handlePracticeFromCreator` builds a throwaway `temp-${Date.now()}` preset that the `selectedPreset` lookup (App.tsx:903–906) can never resolve, so it falls back to `DEFAULT_PRESET` and even persists the bogus id; (2) a saved custom-preset selection never restores on restart — boot resolves `savedPresetId` against `PRACTICE_PRESETS` only (App.tsx:767–771); (3) custom presets load from AsyncStorage with zero shape validation (App.tsx:810–819) so one corrupt entry crashes the Fast Path tab or the whole app; (4) deleting the currently-selected custom preset silently falls back to the default and orphans its progress entries.

## Prerequisites

- FIX-09 merged (the single session-rebuild path this prompt's fixes plug into).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: precise, audit-located App.tsx state bugs; the fixes are unambiguous but touch the persistence pipeline.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

**Read these files first:**
- docs/AUDIT-2026-07.md (§6 — component findings, first four items)
- App.tsx: selectedPreset derivation (~903–906), handlePracticeFromCreator (~1425–1434), handleSelectPresetDirect (~1376–1389), boot/restore block (~752–830), custom-preset save/delete (~1395–1410)
- components/path/CustomPresetCreator.tsx (the Practice footer wiring only)

---

## Task 1 — App.tsx (practice-from-creator practices the drafted cards)

Replace the throwaway temp-preset flow: save-or-update the draft as a real custom preset first (reuse the existing save path), then select its real id. If the user backs out without naming it, either prompt for the name or use a clearly-labeled auto-name — but the cards practiced MUST be the drafted cards. Never persist an unresolvable `temp-…` id to SELECTED_PRESET_STORAGE_KEY.

---

## Task 2 — App.tsx (restore custom selection on boot)

Resolve `savedPresetId` against BOTH `PRACTICE_PRESETS` and the just-parsed `savedCustomPresets` (they are available in the same callback). Fall back to default only when the id resolves nowhere.

---

## Task 3 — App.tsx (validate custom presets at load)

Add a shape guard when parsing `porashikhi.customPresets.v1`: each entry must have string id/label and a non-empty `cards` array of valid card objects; drop invalid entries (keep valid ones), log a console.warn. The app must boot with a corrupt entry present.

---

## Task 4 — App.tsx (delete-selected behavior)

When deleting the currently-selected custom preset: switch selection explicitly (with the existing selection UI updating) and leave a one-line code comment on the deliberate choice about its orphaned progress entries (keep them — cheap, and restores if the user recreates the preset; removing them is FIX-scope creep).

---

## Task 5 — regression coverage

Add tests where feasible (extract the preset-resolution + validation helpers into lib/ so they're testable without React): resolve-order, corrupt-entry filtering, temp-id never persisted.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add App.tsx components/path/CustomPresetCreator.tsx lib/
   git commit -m "fix(presets): practice-from-creator uses real preset; restore custom selection; validate stored presets (audit §6)"
5. Bump patch version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Practice-from-creator drills the drafted cards (manually verified): [PASS / FAIL]
- [ ] Custom preset selection survives app restart: [PASS / FAIL]
- [ ] App boots with a hand-corrupted customPresets entry in storage: [PASS / FAIL]
- [ ] Typecheck + tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** made custom presets trustworthy — practicing from the creator uses YOUR cards, and your selected path survives closing the app.
**Open:** http://localhost:8081 (`npm run web`)

1. **Custom path → create preset** — add 3+ word cards, tap অনুশীলন করুন. The flashcards shown must be YOUR words, not vowels.
2. Select a custom preset, reload the page — the same preset must still be selected.

**It works if:** both checks show your custom content, never the default vowel set.  ·  ~3 min.

---

## What NOT to do

- Do NOT redesign the creator UI or touch drag logic (FIX-07).
- Do NOT change algorithm/session code (FIX-01…04).

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-02-mastery-economics-rebalance-for-realistic-learners.md`
```
