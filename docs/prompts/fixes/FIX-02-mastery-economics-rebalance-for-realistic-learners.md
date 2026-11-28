# FIX-02 — Mastery economics rebalance for realistic learners

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=9 dollar=2 ease=3 urgency=5
**Automation**: manual
**Touches**: lib/learning.ts, lib/learning.test.ts, data/banglaLetters.ts, docs/ALGORITHM.md
**Mentions**: 0 (last: —)

## What this context window does

Make card progression attainable despite ordinary mistakes, while treating graduation as a scheduling signal rather than proof the learner can read the target.

## Prerequisites

- [FIX-12](../fixes/FIX-12-prevent-starvation-and-repeated-learning-loops.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Learning-state semantics, migration, review scheduling, and truthful progress require a coherent design.
- Codex model: gpt-5.6-sol
- Effort: Extra High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `lib/learning.ts`
- `lib/learning.test.ts`
- `data/banglaLetters.ts`
- `docs/ALGORITHM.md`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Replace the long consecutive-streak contract with this initial engineering default: phase thresholds [3,4,3]; a correct answer adds one toward its phase, phase 1 errors preserve its count, and phase 2/3 errors subtract one with a floor of zero rather than clearing the phase. Completed phases are retained. Ten all-correct accepted answers graduate a new item. These tunable defaults are not scientifically validated learning thresholds.
- Bound terminal state: a graduated card never increments level beyond the terminal level or accumulates unbounded levelCorrect during practice. A mistake on a graduated item marks it for review without erasing its past practice history. The scheduler includes review-needed items; a new correct review can clear that flag. Use an explicit meaning shared with FIX-04 and CTX-19.
- A zero-correct learner never graduates. Repeated same-frame input cannot advance because FIX-10 owns input acceptance. Progress from current schemas migrates without discarding counts/history/known cards; map partial phase credit proportionally, clamp counters, and test unsupported/corrupt input separately.
- Derive phase cumulative values and total from one threshold source. Remove or explicitly deprecate the unused MASTERY_TARGET export; do not leave competing definitions.
- Keep teacher-requested focused review available. No mandatory day gate, universal alphabet gate, or claim of target literacy from a card percentage.

## Simulation acceptance
Run deterministic fresh and existing-progress cases at 60/70/85/95% answer accuracy plus all-correct/all-wrong. All-correct requires exactly 10 grades per new card under this default; wrong-answer transitions obey the one-step rule; all-wrong never graduates. For the stochastic rows report medians and upper percentiles across at least 20 seeds, capped with an explicit unresolved count. Report attempts per card independently of session length: FIX-03 has not set the final break policy yet. Do not reuse the old mathematically contradictory "40 attempts in two ten-attempt-capped sessions" claim.

## Migration ownership
Read the schema actually produced by previous prompts, increment it only if needed, and document old→new mapping in ALGORITHM.md. Preserve existing mastered status as historical graduation, not a fabricated target-reading result.

## Verification checklist

- [ ] Phase transitions, one-step penalties, floor/terminal bounds, review-needed status, and exact all-correct graduation count.
- [ ] Migration from existing v5 and any earlier supported formats preserves counts, IDs, dates, and graduated cards.
- [ ] Reported seeded distribution is reproducible; FIX-12 exposure bounds and FIX-01 tests still pass.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make card progression attainable despite ordinary mistakes, while treating graduation as a scheduling signal rather than proof the learner can read the target.
1. Practise a new small path with occasional mistakes; a mistake removes at most one current-phase step.
2. Review a graduated card incorrectly; it becomes eligible for review without losing its history or claiming the whole text cannot be read.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-02-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-03-session-cap-rework-soft-daily-stop.md`
