# FIX-12 — Prevent starvation and repeated learning loops

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=10 dollar=2 ease=3 urgency=5
**Automation**: manual
**Touches**: lib/learning.ts, lib/learning.test.ts, App.tsx
**Mentions**: 0 (last: —)

## What this context window does

Prevent scheduler starvation and unintentional same-letter loops beyond the already-shipped three-card starting fix, including error-heavy sessions and re-entry.

## Prerequisites

- [FIX-10](../fixes/FIX-10-grade-input-hardening-keyboard-overlays-and-double.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Fairness, shrink/growth, targeting, and queue boundaries interact; behaviour must be designed and proven together.
- Codex model: gpt-5.6-sol
- Effort: Extra High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `lib/learning.ts`
- `lib/learning.test.ts`
- `App.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Preserve FIX-01's variety tests. A three-card start is not enough: the current error-triggered shrink can return to two, while perfect-cycle growth can starve waiting cards indefinitely.
- Establish a bounded exposure policy measured in accepted presentations/cycles, independent of perfect accuracy or graduation. Keep a small teachable working set; rotate eligible waiting items rather than expanding to the entire alphabet.
- For a path with at least 3 eligible unique items, every rolling 12 accepted presentations contains at least 3 unique IDs unless the supervisor explicitly selects a single-item focus or remaining eligible count is smaller. For paths of up to 30 eligible items, every item gets an opportunity within 3 × eligibleCount accepted presentations. Document how the policy scales for larger capped imports. These are scheduler regression targets, not a claim that more variety always teaches better.
- Never show identical consecutive items when alternatives are eligible, including cycle boundaries. Wrong answers should cause timely revisit after intervening cards, not permanent exclusion of the weakest item. A temporary bench has an expiry and a route back.
- No filler items outside the selected target; one/two-item decks remain valid and are finalized in FIX-05. Explicit focused review is distinguishable from a stuck automatic loop and exits cleanly.
- Selection state and any fairness age counters remain serializable for FIX-13. No wall-clock randomness in deterministic tests.

## Evidence
Add seeded simulations using the real session transition path: all correct, all wrong, alternating, one persistently difficult item, and seeded 60/70/85/95% responses. Include path sizes 1, 2, 3, 6, 10, 30; normal entry, selected-card entry, cycle rollover, and reconstructed session. Report counts and maximum waiting gap. Freeze reported fairness limits as tests; if a bound conflicts with an existing special refresher rule, change that rule coherently instead of weakening the test silently.

## Verification checklist

- [ ] Rolling diversity and maximum exposure-gap bounds pass across the declared seeded scenarios.
- [ ] No foreign IDs, empty queue with eligible items, avoidable adjacent duplicate, or permanently starved weak card.
- [ ] Targeted/focused entry returns to fair rotation; all pre-existing variety and queue contract tests stay meaningful.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Prevent scheduler starvation and unintentional same-letter loops beyond the already-shipped three-card starting fix, including error-heavy sessions and re-entry.
1. Practise a six-item path with several deliberate mistakes; it continues rotating through the target rather than alternating forever.
2. Select one difficult item for immediate review, then continue; other eligible items return.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-12-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-02-mastery-economics-rebalance-for-realistic-learners.md`
