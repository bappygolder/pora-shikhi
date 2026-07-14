# FIX-05 — Small preset guardrails and tiny deck handling

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=6 client=6 dollar=2 ease=4 urgency=3
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Custom presets let users create degenerate decks that break the learning loop (audit `docs/AUDIT-2026-07.md` §4E): a 1-card preset shows the same card 10 times in a row then hits the card cap; a 2-card preset is strict A-B-A-B. Add creation-time guardrails (minimum size with friendly Bangla copy) and make the queue/cap logic degrade gracefully for decks smaller than the working-set size. Independent of FIX-02/03/04; run after FIX-01 to avoid merge noise in lib/learning.ts.

## Prerequisites

- FIX-01 merged.
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: validation UI + bounded algorithm edge-case handling; well-specified failure modes.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-01's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§4E)
- components/path/CustomPresetCreator.tsx (creation/edit flow + save validation)
- lib/learning.ts (initSessionState, buildCycleQueue — small-spaces behavior)
- lib/wordInput.ts (word-card entry parsing)

---

## Task 1 — components/path/CustomPresetCreator.tsx

Enforce a minimum preset size of 3 cards at save time (letters + word cards combined). Friendly inline Bangla message (e.g. "কমপক্ষে ৩টি কার্ড দরকার") instead of a disabled-button mystery. Block duplicate cards in one preset at add time.

---

## Task 2 — lib/learning.ts (grandfathered tiny decks)

Existing stored presets may already be 1–2 cards. For deckSize < 3, degrade gracefully:
- Card cap per session scales with deck size (e.g. max(10, ceil(30/deckSize))) so a 1-card deck isn't killed at 10 identical flips — or exempt tiny decks from the 'card' reason entirely if FIX-03's benching already covers it (check which landed first and integrate, don't duplicate).
- The forced-repeat fallback in weightedNoConsecutiveShuffle stays (nothing else to show) — add a test documenting the intended tiny-deck behavior.

---

## Task 3 — lib/wordInput.ts (Bangla input hygiene, audit §6)

parseWordInput currently splits on ASCII comma and trims ASCII whitespace only. Add: NFC normalization of each segment; drop segments consisting only of joiners/invisibles (ZWJ U+200D, ZWNJ U+200C); dedupe repeated words within one input; accept the Bangla danda (।) and newlines as additional separators. Extend lib/wordInput.test.ts for each case.

---

## Task 4 — tests

- Creator: save blocked below 3 cards; duplicates rejected.
- Algorithm: 1-card and 2-card sessions run to a sane stop without the instant 'card' cap.
- wordInput: joiner-only segment dropped; NFC-equivalent duplicates collapse to one card; danda/newline separators work.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add components/path/CustomPresetCreator.tsx lib/learning.ts lib/learning.test.ts lib/wordInput.ts lib/wordInput.test.ts
   git commit -m "fix(presets): min-size guardrails, tiny-deck sessions, Bangla input hygiene (audit §4E, §6)"
5. Bump patch version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Cannot save a custom preset with < 3 cards (friendly message shown): [PASS / FAIL]
- [ ] Existing 1–2 card presets still open and run without instant lockout: [PASS / FAIL]
- [ ] Typecheck + all tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** stopped tiny custom decks from breaking practice — new presets need 3+ cards, and old tiny ones no longer end after a few flips.
**Open:** http://localhost:8081 (`npm run web`)

1. **Custom path → create preset** — try saving with 2 cards: a friendly Bangla message should block you.
2. Add a 3rd card — save succeeds; practice runs normally.

**It works if:** the 2-card save is blocked with a clear message and a 3-card preset practices normally.  ·  ~2 min.

---

## What NOT to do

- Do NOT delete or auto-modify users' existing tiny presets — grandfather them.
- Do NOT touch drag-reorder code paths (separate workstream).

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-07-drag-reorder-stabilization-long-press-and-scroll.md`
```
