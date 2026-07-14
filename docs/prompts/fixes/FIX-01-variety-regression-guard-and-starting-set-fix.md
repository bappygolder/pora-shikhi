# FIX-01 — Variety regression guard and starting-set fix

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=8 dollar=3 ease=4 urgency=5
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Fixes the #1 user-facing bug: fresh learners see exactly 2 letters alternating A-B-A-B for an entire session (audit `docs/AUDIT-2026-07.md` §3–4A). This is a **regression** — DIAG-01 fixed it on 2026-05-10 by widening the starting active set 2→3, but the 2026-05-11 Memory Spaces rewrite reintroduced the 2-card start (`SPACES_INIT = 2`) and deleted the regression-guard test (commit `27c2996`). This prompt re-instates the guard test FIRST (it must fail against current code), then makes the smallest fix that passes it. No algorithm rewrite.

## Prerequisites

- None — runs directly against `main` at v1.15.0 or later.
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: narrow, well-specified parameter fix with a test-first guard; the diagnosis is already done in the audit.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm the working tree is clean and on main. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§3 and §4A only — the diagnosis)
- lib/learning.ts (entire file — the Memory Spaces algorithm)
- lib/learning.test.ts (test conventions: node:test via tsx, seeded RNG helpers)
- docs/prompts/build/DIAG-01-variety-loop-diagnose.md (the historical fix that was lost — Phase 4 shows the guard-test shape)

---

## Task 1 — lib/learning.test.ts (guard test FIRST — must FAIL against current code)

Add a permanent variety regression test adapted to the Memory Spaces API:
- Build a fresh 10-card path, empty progress, seeded RNG.
- Drive the real session loop the way App.tsx does: card = cycleQueue[cycleIndex] → applyGrade → advance → tickCycle at end of queue.
- Simulate 30 picks with all-correct grading, and a second case at ~70% accuracy (seeded).
- Assert: at least 3 distinct cards appear within the first 30 picks in BOTH cases.
Run `npm test` and confirm this new test FAILS (current code shows only 2 distinct cards). Do not weaken the assertion to make it pass.

---

## Task 2 — lib/learning.ts (the smallest fix)

Change `SPACES_INIT` from 2 to 3 (line ~13). Leave `SPACES_MIN = 2` (adaptive shrink for a struggling learner is intentional) and `SPACES_MAX = 4` unchanged.

Then re-run `npm test`: the Task 1 guard must now PASS, and all pre-existing tests must still pass. If any pre-existing test hard-codes the 2-card start, update that test's expectation — but if more than ~5 tests break, STOP and report instead of forcing it.

---

## Task 3 — lib/learning.ts (dead-constant cleanup, same file)

Remove the unused exported constant `NEW_CARD_PRIORITY_CYCLES` (line ~17) — it is referenced nowhere. Also fix the misleading anti-repeat slice: `cycleHistory.slice(-2)` is only ever compared against its last element (lines ~402–405); simplify to compare against the single previous cycle and adjust the comment so intent and code match.

---

## Task 4 — docs/ALGORITHM.md

Update the constants table / prose for the new `SPACES_INIT = 3` so the closest-to-reality doc doesn't drift further. Note the DIAG-01 regression history in one line.

---

## After all tasks

1. Run `npx tsc --noEmit` — zero errors required
2. Run `npm test` — all tests green including the new guard
3. Do NOT touch this prompt's own `**Status**:` / `**Completed**:` fields — the execution lifecycle flips those after verification.
4. Stage and commit:
   git add lib/learning.ts lib/learning.test.ts docs/ALGORITHM.md
   git commit -m "fix(algorithm): reinstate variety guard; SPACES_INIT 2→3 (DIAG-01 regression)"
5. Bump patch version per the project bump script, then push and report: smoke test first, then next step

---

## Verification checklist

Before marking Done — run all checks. Do NOT update status if any item is FAIL.

- [ ] New variety guard test FAILED before the fix (proof captured in the run log): [PASS / FAIL]
- [ ] New variety guard test passes after the fix: [PASS / FAIL]
- [ ] All pre-existing tests still pass: [PASS / FAIL]
- [ ] Type/build check — zero errors: [PASS / FAIL]
- [ ] Smoke test executed (not just written) — "it works if" confirmed: [PASS / FAIL]

---

## Smoke test

**We just:** made a brand-new learning session start with 3 different letters instead of 2 letters ping-ponging.
**Open:** http://localhost:8081 (`npm run web`)

1. **Practice screen** — reset progress for one preset (menu → reset), start practicing, answer ~10 cards.
2. Count the different letters you see — there must be at least 3 distinct letters, not the same 2 alternating.

**It works if:** three or more different letters appear in the first ~10 cards of a fresh session.  ·  ~2 min.

---

## What NOT to do

- Do NOT rewrite the queue/cycle system — this is a 1-constant fix plus a guard test.
- Do NOT touch session caps, milestones, or mastery thresholds (FIX-02 / FIX-03 territory).
- Do NOT touch files outside the list above.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-09-single-source-of-truth-for-the-displayed.md`
```
