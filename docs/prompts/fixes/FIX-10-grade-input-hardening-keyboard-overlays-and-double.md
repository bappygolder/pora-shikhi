# FIX-10 — Grade input hardening keyboard overlays and double taps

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

Hardens the grading input path against the ways it currently corrupts progress (audit `docs/AUDIT-2026-07.md` §5 H4/M1/M2): (1) the web keydown handler guards only on tab+menu, so Space/arrows keep grading invisibly behind the "Done for today" screen, VictoryScreen, and MilestoneCelebration — and with no `e.repeat` filter, holding Space grades ~20–30 cards/sec and burns the 60-attempt daily cap in seconds; (2) `handleGrade` reads render-closure state with non-functional `setProgress`/`setSession`, so two fast grades can lose one while the cap counter counts both, and side effects (including AsyncStorage writes) sit inside a `setSessionStats` updater; (3) instant auto-advance with no cooldown lets a double-tap grade a card the user never saw, and the feedback badge animates over the NEXT card.

## Prerequisites

- FIX-09 merged (same handleGrade region; the single-source refactor lands first).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: contained input/effect hygiene in one region of App.tsx with clear acceptance criteria.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-09's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§5 — H4, M1, M2)
- App.tsx: web keyboard handler (~1096–1118), playFeedback (~1143–1166), handleGrade (~1168–1268)

---

## Task 1 — keyboard guard (web)

The keydown handler must not grade when: sessionDone is showing, VictoryScreen is showing, MilestoneCelebration is showing, any modal is open, or `e.repeat` is true. Extract a single `canGrade` predicate shared by keyboard and buttons.

---

## Task 2 — grade atomicity

Convert handleGrade's state updates to functional form (or consolidate into one reducer) so back-to-back grades compute from latest state; move ALL side effects (setSessionDone, AsyncStorage writes, milestone triggers) out of updater functions into a post-update effect or explicit call after the state computation. Cap counters and progress must agree by construction afterwards.

---

## Task 3 — input cooldown + feedback timing

Add a short grading lockout (~250–350ms, matching the feedback animation) so a second tap can't grade the next unseen card; ensure the ঠিক/আবার feedback visually belongs to the graded card (simplest: keep the graded card on screen for the cooldown, then advance). On same-letter repeats there must be a visible card transition (re-trigger the entrance animation even when the id is unchanged).

---

## Task 4 — tests where extractable

canGrade predicate unit tests (each overlay state blocks). If grade-state computation gets extracted into lib/, add a two-rapid-grades test asserting progress and attempt counters agree.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add App.tsx lib/
   git commit -m "fix(input): grade guard vs overlays/key-repeat; atomic grade state; tap cooldown (audit §5 H4/M1/M2)"
5. Bump patch version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Holding Space on web grades at most ~3/sec and never behind an overlay: [PASS / FAIL]
- [ ] Rapid double-tap grades exactly one card: [PASS / FAIL]
- [ ] Feedback badge visibly belongs to the card that was graded: [PASS / FAIL]
- [ ] Same-letter repeat shows a visible transition: [PASS / FAIL]
- [ ] Typecheck + tests green: [PASS / FAIL]

---

## Smoke test

**We just:** made grading honest — no more invisible grades through celebration screens, no key-repeat burning your daily limit, no double-tap grading cards you never saw.
**Open:** http://localhost:8081 (`npm run web`)

1. **Practice screen** — hold the Space bar for 3 seconds: only a few grades should register, all visible.
2. Trigger a celebration/done screen, press Space — nothing should be graded.
3. Double-tap ঠিক as fast as you can — exactly one card advances.

**It works if:** every grade corresponds to a card you actually saw.  ·  ~3 min.

---

## What NOT to do

- Do NOT change grading semantics, thresholds, or the session engine — input/effect hygiene only.
- Do NOT remove keyboard shortcuts — guard them.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-05-small-preset-guardrails-and-tiny-deck-handling.md`
```
