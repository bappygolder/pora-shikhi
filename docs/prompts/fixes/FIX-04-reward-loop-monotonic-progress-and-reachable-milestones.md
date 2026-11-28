# FIX-04 — Honest progress and reliable celebrations

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=8 client=8 dollar=1 ease=4 urgency=3
**Automation**: T2
**Touches**: App.tsx, lib/learning.ts, lib/learning.test.ts, lib/theme.tsx, components/path/CustomPath.tsx, components/path/FlatPath.tsx
**Mentions**: 0 (last: —)

## What this context window does

Show encouraging practice progress without misrepresenting recall, and fix repeated, missing, or clipped celebrations.

## Prerequisites

- [FIX-05](../fixes/FIX-05-small-preset-guardrails-and-tiny-deck-handling.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: Progress meanings are specified; the rest is a bounded hydration and rendering correction.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `App.tsx`
- `lib/learning.ts`
- `lib/learning.test.ts`
- `lib/theme.tsx`
- `components/path/CustomPath.tsx`
- `components/path/FlatPath.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Separate session effort (accepted attempts/practice completed) from card readiness/review status. An effort total may be monotonic, but do not ratchet a value labelled mastery or ability so it conceals worsening recall. Remove old prompt instructions requiring a best-ever mastery percentage.
2. Use FIX-02's current progression semantics. Labels and fills refer to the same quantity. A path with attempted cards but zero graduated cards must look started and remain accessible. Goal reading success comes only from CTX-19 later, not a percentage threshold.
3. Hydrate built-in and custom milestone state after path definitions load. Validate arrays against supported thresholds. Serialize/merge updates through one state owner so a late hydration or stale write cannot drop previously recorded hits. Trigger only on an actual accepted-grade crossing, never on startup or import.
4. Every existing reset route clears corresponding milestone memory and storage. Explicitly document shared-card scope: resetting a path cannot secretly clear another path's data; use path-local reset state or clearly scoped confirmation. Reset visible markers coherently. Existing completed paths should not celebrate as newly learned at boot.
5. Preserve 35/70 thresholds only if labels remain truthful under the new progression model; show a useful short session summary even if no milestone fires. Avoid forcing a celebration after a fixed number of wrong answers or delaying progress artificially.
6. Move milestone markers outside clipped tracks; one overlay at a time, respecting FIX-03 break priority and FIX-10 grading guards. Respect reduced motion.

## Verification checklist

- [ ] All-wrong session can show effort without increasing claimed readiness/reading success.
- [ ] Custom-path hydration, rapid threshold crossing, reload, reset, malformed milestone data, and existing-completed-path import do not duplicate or lose milestones.
- [ ] Paths with seenCount > 0 and no graduated card show started; fills/labels and reset scope agree.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Show encouraging practice progress without misrepresenting recall, and fix repeated, missing, or clipped celebrations.
1. Make several mistakes and inspect the session summary; it acknowledges practice without claiming you can read the target.
2. Cross a milestone, reload, and reset that path; it celebrates once, markers are fully visible, and reset clears the correct scope.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-04-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/build/CTX-17-decompose-targeted-bangla-text-safely.md`
