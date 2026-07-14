# FIX-03 — Session cap rework soft daily stop

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=8 client=8 dollar=3 ease=3 urgency=4
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Stops the daily cap from locking learners out after ~2 minutes. Today `CARD_MAX_ATTEMPTS_PER_SESSION = 10` ends the whole session the moment ANY card hits 10 attempts — with 2–3 cards rotating that happens after ~19–28 total flashcards — and App.tsx then locks that preset until tomorrow (`sessionCapKey`, per-preset per-day, App.tsx:909–934). Audit `docs/AUDIT-2026-07.md` §4C. On top of that, the cap counters LEAK (audit §6): `sessionStats` is created once per app launch and never reset on preset switch, so 60 attempts on preset A can trip the cap after 1 attempt on preset B (writing "done for today" under B's key), and the 12-minute `duration` cap counts from app launch, not from when practicing started — leave the app open through lunch, grade one card, get "done for today". The cap was built (v1.14.0) to break the infinite-repeat loop, but it punishes the learner for the algorithm's lack of variety. After FIX-01/FIX-02 land, rework the caps into a *soft* stop: celebrate the break, let the learner continue by choice, stop ending the whole session because one card is struggling, and scope the counters to an actual session.

## Prerequisites

- FIX-01 and FIX-02 merged (variety + mastery economics fixed — cap numbers only make sense against the fixed loop).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: bounded behavior change across lib/learning.ts + the App.tsx session-done flow, with clear acceptance rules.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-01 and FIX-02 commits are present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§4C)
- lib/learning.ts (checkSessionCap + SESSION_* constants, lines ~20–40)
- App.tsx — the session-cap wiring: sessionCapKey (~line 159), the cap read effect (~909–934), the cap write (~1247), the "Done for today" card (~1534–1580)

---

## Task 1 — lib/learning.ts (cap semantics)

Change the card-attempt rule so a hot card stops ENDING the session:
- When a card reaches CARD_MAX_ATTEMPTS_PER_SESSION, it should be *benched for the rest of the session* (removed from spaces / replaced from waitingPool) instead of returning the 'card' cap reason.
- Keep 'duration' (12 min) and 'attempts' (60) as session-enders — those are genuine fatigue stops.
- Export a new helper for the bench behavior with tests.

---

## Task 2 — App.tsx ("Done for today" becomes a soft stop)

- When a session-ending cap fires, keep the celebration card, but add a clearly secondary "আরও পড়ব" (keep practicing) action that starts a fresh session for the same preset (new cycle state, counters reset) instead of locking until tomorrow.
- The daily lock record can stay (it powers the default message on re-entry) but must never *block* a deliberate continue.
- A benched card (Task 1) needs no UI beyond simply not appearing again this session.

---

## Task 3 — App.tsx (scope the counters to a session)

Reset `sessionStats` (attempts, startedAtMs, per-card attempts) whenever a NEW session actually starts: preset switch (handleSelectPresetDirect), "keep practicing" continue (Task 2), and app foreground after a long gap if trivial to detect. `startedAtMs` must mark the start of the current practice session, not app launch — the audit's §6 leak scenarios (cross-preset trip, open-app-through-lunch trip) must both be impossible afterwards.

---

## Task 4 — lib/learning.test.ts

- Test: card reaching per-card max is benched, session continues with remaining cards.
- Test: bench + backfill from waitingPool keeps the queue non-empty for decks > spaces.
- Test: 'duration' and 'attempts' still end the session.
- Test (helper-level if App state isn't testable): fresh session state zeroes attempts/cardAttempts and stamps startedAtMs.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green (FIX-01 variety guard included)
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add lib/learning.ts lib/learning.test.ts App.tsx
   git commit -m "feat(session): soft daily stop — bench hot cards, allow deliberate continue (audit §4C)"
5. Bump minor version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] One struggling card no longer ends the session (test proves it): [PASS / FAIL]
- [ ] "Done for today" screen offers and honors "keep practicing": [PASS / FAIL]
- [ ] Duration/attempt caps still fire: [PASS / FAIL]
- [ ] Type/build check zero errors; all tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** turned "done for today" from a lock-out into a friendly break — and one hard letter can no longer end your whole session.
**Open:** http://localhost:8081 (`npm run web`)

1. **Practice screen** — practice until the daily-done card appears (or trigger it fast by many attempts on a small preset).
2. Tap "keep practicing" — a fresh session must start on the same preset, immediately.

**It works if:** you can always choose to continue after the break screen, and sessions run noticeably longer than ~20 cards.  ·  ~3 min.

---

## What NOT to do

- Do NOT remove the caps entirely — the break screen is good UX; the lock-out is the bug.
- Do NOT touch mastery thresholds or milestones (FIX-02 / FIX-04).

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-04-reward-loop-monotonic-progress-and-reachable-milestones.md`
```
