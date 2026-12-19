# FIX-02 — Mastery economics rebalance for realistic learners

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=4 ease=2 urgency=4
**Automation**: manual
**Mentions**: 0 (last: —)

## What this context window does

Makes mastery reachable for the app's actual audience. Today a letter needs 5 correct + **10 consecutive** correct + **5 consecutive** correct (`PHASE_THRESHOLDS [5,10,5]`, 20 counted corrects minimum). Audit math (`docs/AUDIT-2026-07.md` §4B): a 70%-accuracy learner needs ~138 attempts *per letter*; at 60%, ~449 — mastery effectively never arrives, milestones never fire, and the reward loop starves. This prompt rebalances the phase thresholds against an explicit target ("a 70% learner masters a letter within ~2 capped sessions"), verified by simulation, without changing the 3-phase architecture. Depends on FIX-01 (variety) being merged first — the caps and cycles interact.

## Prerequisites

- FIX-01 merged (variety guard in place — it must stay green through this change).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `high-capability` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: High
- Reason: pedagogy-critical parameter design with simulation verification and a schema/progress-math blast radius (applyGrade, PHASE_CUMULATIVE, computeGlobalProgress, migrations).
- Effort: Extra High — easy to get subtly wrong; every downstream reward system keys off these numbers.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-01's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§4B, §4D — the economics math)
- lib/learning.ts (PHASE_THRESHOLDS, PHASE_CUMULATIVE, TOTAL_CORRECT_TO_MASTER, applyGrade, computeGlobalProgress, migrateProgress)
- lib/learning.test.ts (threshold-dependent tests)
- temp/sim-audit.ts if present (audit simulation harness — reuse it; if absent, recreate from the audit's description)
- docs/prompts/build/CTX-14-stop-points-and-remaining.md (the masteryTarget settings seam this should leave room for)

---

## Task 1 — decide the parameter set (write it down before coding)

Target outcomes (the acceptance bar, not suggestions):
- A simulated 70%-accuracy learner masters a letter within ~2 capped sessions (~40 attempts on that letter).
- A simulated 85% learner masters a 10-card preset within ~6 capped sessions.
- Expected counted-corrects per letter lands in the 10–14 range (today: 20).

Recommended starting point (tune against the simulation, keep the 3-phase shape):
- PHASE_THRESHOLDS [5,10,5] → [3, 4, 3], with phase 2 and 3 still consecutive-based; OR keep the sizes but replace "consecutive" in phase 2 with "N correct with at most 1 miss tolerance" if that better hits the targets. Pick ONE, document why in docs/ALGORITHM.md.

Note: data/banglaLetters.ts exports MASTERY_TARGET = 10 which nothing in the algorithm reads — either delete it or make it the single source the new thresholds derive from (preferred if CTX-14's settings seam is coming).

---

## Task 2 — lib/learning.ts

Implement the chosen thresholds. Keep PHASE_CUMULATIVE, TOTAL_CORRECT_TO_MASTER, computeGlobalProgress, and migrateProgress mutually consistent (PHASE_CUMULATIVE must remain the prefix sums; TOTAL_CORRECT_TO_MASTER the new total). If LetterProgress semantics change (e.g. a miss-tolerance counter), bump schemaVersion 5→6 with a migration that maps existing levels/levelCorrect fairly — never wipe user progress.

---

## Task 3 — lib/learning.test.ts

Update threshold-dependent tests to the new constants (assert against the constants, not magic numbers, so the next rebalance doesn't rot them). Add one test per phase transition and one migration test if schemaVersion bumped.

---

## Task 4 — simulation proof

Run the simulation harness at 60/70/85/95% accuracy. Capture the before/after table (sessions-to-master, attempts-per-letter) as a comment block at the top of the harness file AND in the commit message body. The 70% row must meet the target outcome above — if it doesn't, retune and rerun before committing.

---

## Task 5 — docs/ALGORITHM.md

Update the phase table, the mastery math, and add the "why these numbers" paragraph from Task 1.

---

## After all tasks

1. Run `npx tsc --noEmit` — zero errors
2. Run `npm test` — all green, including FIX-01's variety guard untouched
3. Do NOT touch this prompt's own `**Status**:` / `**Completed**:` fields.
4. Stage and commit:
   git add lib/learning.ts lib/learning.test.ts docs/ALGORITHM.md temp/sim-audit.ts
   git commit -m "feat(algorithm): rebalance mastery thresholds for realistic learners (audit §4B)"
5. Bump minor version per the project bump script, push, report: smoke test first, then next step

---

## Verification checklist

Before marking Done — run all checks. Do NOT update status if any item is FAIL.

- [ ] Simulation: 70% learner masters a letter in ~2 capped sessions (table captured): [PASS / FAIL]
- [ ] Simulation: 85% learner masters 10-card preset in ~6 capped sessions: [PASS / FAIL]
- [ ] All tests green including FIX-01 variety guard: [PASS / FAIL]
- [ ] Existing user progress migrates without loss (test proves it): [PASS / FAIL]
- [ ] Type/build check — zero errors: [PASS / FAIL]
- [ ] Smoke test executed (not just written): [PASS / FAIL]

---

## Smoke test

**We just:** made letters actually masterable — a learner who gets 7 in 10 right now finishes a letter in a couple of short sessions instead of never.
**Open:** http://localhost:8081 (`npm run web`)

1. **Practice screen** — reset one preset, practice normally (deliberately miss ~1 in 4).
2. Watch a letter graduate (leaves rotation) within roughly two sessions; the preset progress bar moves visibly every session.

**It works if:** a letter you practice with occasional mistakes reaches mastery within ~2 sessions and the progress bar shows clear forward motion.  ·  ~5 min.

---

## What NOT to do

- Do NOT change the 3-phase architecture, the spaces/cycle system, or session caps (FIX-03).
- Do NOT wipe or reset stored user progress — migrate it.
- Do NOT tune milestones/celebrations here (FIX-04 depends on this landing first).

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-03-session-cap-rework-soft-daily-stop.md`
```
