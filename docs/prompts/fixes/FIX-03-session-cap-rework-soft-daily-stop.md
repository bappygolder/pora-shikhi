# FIX-03 — Supervisor controlled breaks and session timing

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=10 dollar=2 ease=4 urgency=5
**Automation**: manual
**Touches**: App.tsx, lib/learning.ts, lib/learning.test.ts, lib/theme.tsx
**Mentions**: 0 (last: —)

## What this context window does

Give the supervisor short, correctly timed sessions with clear break recommendations and deliberate override, replacing preset-per-day lockouts.

## Prerequisites

- [FIX-02](../fixes/FIX-02-mastery-economics-rebalance-for-realistic-learners.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Timing, persisted legacy locks, supervisor overrides, and grade guards form one state machine.
- Codex model: gpt-5.6-sol
- Effort: High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `App.tsx`
- `lib/learning.ts`
- `lib/learning.test.ts`
- `lib/theme.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Model explicit active, paused, break-recommended, and ended states. The elapsed practice timer runs only while a visible practice presentation is usable; stop it in background, other tabs, editors, modals, pause, feedback transitions, and break screens. Use an injectable clock and elapsed-duration accumulator; a changed wall clock must not create negative time or an instant cap.
- Initial defaults: recommend a break after 5 active minutes or 30 accepted grades, and recommend a teaching pause after 8 presentations of one item within the current practice block. These are adjustable implementation defaults, not medical advice or claimed optimum learning intervals. Put them in one policy object.
- Break screen provides Pause/rest, Continue this path (supervisor override), and End session. Pause/resume preserves totals. Continue resets the recommendation interval/counters so it does not instantly reopen, while preserving the overall session summary and learning progress. End retains saved progress.
- A new session/path gets fresh session counters. Resuming the same paused session preserves them. App launch time, time spent composing a path, and another path's totals never trigger a new path's break.
- A hot-card recommendation does not silently remove an essential target forever. Offer supervisor teaching/retry, continue rotation, or rest through the same state machine. If temporary rotation cooldown is used, it expires after at most 3 other presentations; if no alternative exists, show the recommendation instead of spinning an empty queue.
- Supersede legacy sessionCap:v1 same-day locks on migration. Their existence must never block today's practice, even after reload or midnight. Do not retain a rehydration path that reapplies the old lock.
- canGrade is false in pause/break/ended states. Break, victory, milestone, and goal overlays use one priority rule so they cannot stack. Keep presentation tokens coherent when returning.
- Expose an always-reachable supervisor Pause/End action. No login, PIN, age check, or mandatory waiting period to override a break.

## State evidence
Record the transition table in ALGORITHM.md. Distinguish whole-session totals, current recommendation interval, and per-card interval counts; use those exact meanings in the UI and persistence interface for FIX-13.

## Verification checklist

- [ ] Fake-clock tests: app idle 20 minutes before practice, background/menu time, pause/resume, path switch, midnight, backward clock, and continue after every recommendation.
- [ ] Continue allows another block immediately but preserves session summary; new session resets session totals; zero grades accrue behind a break.
- [ ] Tiny/all-hot paths have a valid recommendation/continue route and never an empty-queue busy loop; legacy day-lock data cannot block entry.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Give the supervisor short, correctly timed sessions with clear break recommendations and deliberate override, replacing preset-per-day lockouts.
1. Pause a session, leave the screen, then resume; practice time and counts exclude the pause.
2. Reach a break recommendation, choose Continue, then switch paths; practice resumes and the new path has fresh counters.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-03-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-05-small-preset-guardrails-and-tiny-deck-handling.md`
