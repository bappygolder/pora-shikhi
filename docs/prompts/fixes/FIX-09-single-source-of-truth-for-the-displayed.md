# FIX-09 — Single source of truth for the displayed card

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=3 ease=3 urgency=5
**Automation**: manual
**Mentions**: 0 (last: —)

## What this context window does

Fixes the deepest structural bug in the app (audit `docs/AUDIT-2026-07.md` §5, root cause 1): `currentCardId` and `session.cycleQueue[session.cycleIndex]` are two separate sources of truth for "what card is shown", and five entry points update one without the other — `handleChooseLetter` (heatmap tap / stats-modal practice, App.tsx:1436–1455), `handlePracticeFromCreator`, `handleDeleteCustomPreset` (1404–1406), and the reconciliation effect (982–992) that papers over the mismatch by snapping to the preset's first unmastered card. Result: after a heatmap tap or preset delete, the learner is shown ONE letter on repeat for its full mastery run — the literal "same card over and over" complaint. Fix: the session becomes the single owner of the displayed card; every preset-selection path goes through one session-rebuild; targeted-letter practice repositions the session rather than overriding the display.

## Prerequisites

- FIX-01 merged (variety guard protects this refactor).
- Run BEFORE FIX-06 (preset persistence/validation builds on the consolidated selection path).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `high-capability` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: High
- Reason: state-architecture surgery in a 2,200-line component with five interacting entry points; regressions here recreate the app's worst bug.
- Effort: Extra High — the desync class has shipped three times from this exact seam.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-01's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§5 — C1, C2, H1, M6 and the root-cause summary)
- App.tsx: selectedPreset resolution (~903–907), reconciliation effect (~982–992), handleGrade next-card pick (~1193–1198), handleChooseLetter (~1436–1455), handlePracticeFromCreator (~1425–1434), handleSelectPresetDirect (~1376–1389), handleDeleteCustomPreset (~1404–1406)
- lib/learning.ts: initSessionState, buildCycleQueue, SessionState shape

---

## Task 1 — one session-rebuild path

Create a single function (or one effect watching selectedPresetId) that: resolves the preset (built-in + custom), rebuilds the session via initSessionState, and sets the displayed card FROM the new session's queue. Every selection entry point (preset picker, heatmap tap, stats-modal practice, creator practice, preset delete) must route through it. Delete the reconciliation effect once nothing needs papering over — or reduce it to a dev-mode assertion that display and queue agree.

---

## Task 2 — targeted letter practice done right

handleChooseLetter's intent is "practice THIS letter now". Implement it via the session: rebuild the session for the letter's preset with the chosen card placed first in spaces/queue (add a small lib/learning.ts helper with tests — e.g. an initSessionState option `leadCardId`). The chosen letter then stays in rotation (it's in spaces) instead of appearing once (audit M6). Custom-preset letters must resolve too (C1's forced-switch-away bug).

---

## Task 3 — displayed card derived, not stored (if feasible)

Prefer deriving the current card from session state (cycleQueue[cycleIndex] with a memoized lookup) and deleting currentCardId entirely. If a separate state is unavoidable (animation timing), it may only ever be written by the Task 1 rebuild path and handleGrade's advance — grep-verify no other writer remains.

---

## Task 4 — tests

lib-level: leadCardId session init (chosen card first, stays in spaces). Add a regression test simulating the C1 scenario end-to-end at the lib level: build session for preset A, "switch" to preset B via the new rebuild helper, assert the queue serves ≥3 distinct B-cards over 10 picks (would have failed before this fix).

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green including FIX-01's variety guard
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add App.tsx lib/learning.ts lib/learning.test.ts
   git commit -m "fix(session): single source of truth for displayed card; targeted practice via session (audit §5 C1/H1/M6)"
5. Bump minor version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Heatmap tap → that letter shows AND stays in rotation with its preset-mates: [PASS / FAIL]
- [ ] Cross-preset heatmap tap never pins one card on repeat (manual + lib test): [PASS / FAIL]
- [ ] Deleting the selected custom preset rebuilds cleanly to a working session: [PASS / FAIL]
- [ ] grep confirms no writer of the displayed card outside the sanctioned paths: [PASS / FAIL]
- [ ] Typecheck + all tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** rewired card selection so the practice screen always shows what the learning engine actually scheduled — tapping any letter practices THAT letter properly instead of getting stuck on one card.
**Open:** http://localhost:8081 (`npm run web`)

1. **Path tab → tap a letter in a different group** than you last practiced → practice opens showing that letter, and within ~6 cards you see 2–3 different letters from its group (NOT the same letter every time).
2. **Custom path → open a custom preset → tap a letter** — it must stay within your custom preset.
3. Delete the custom preset you're currently practicing → app lands on a working session, no repeated single card.

**It works if:** no flow ever shows one letter on endless repeat.  ·  ~4 min.

---

## What NOT to do

- Do NOT touch cap logic (FIX-03), milestones (FIX-04), or preset storage validation (FIX-06).
- Do NOT rewrite the algorithm — this is App.tsx state architecture plus one small lib helper.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-06-custom-preset-lifecycle-practice-selection-and-persistence.md`
```
