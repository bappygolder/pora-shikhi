# CTX-19 — Check reading of the chosen text

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=10 dollar=2 ease=3 urgency=4
**Automation**: T2
**Touches**: App.tsx, components/path/PresetDetailModal.tsx, components/path/CustomPath.tsx, data/banglaLetters.ts, lib/learning.ts
**Mentions**: 0 (last: —)

## What this context window does

Make success mean reading the supervisor's chosen text, and record that outcome separately from flashcard progress.

## Prerequisites

- [CTX-18](../build/CTX-18-quick-text-to-custom-reading-path.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: The original-target model is already defined; the outcome capture and review actions have explicit semantics.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `App.tsx`
- `components/path/PresetDetailModal.tsx`
- `components/path/CustomPath.tsx`
- `data/banglaLetters.ts`
- `lib/learning.ts`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Add a clearly labelled Show target / Check reading action on a target-backed custom path, available before component graduation. Display original text in large readable Bangla, with whole words/numbers intact. Do not require a spelling or writing exercise.
2. Supervisor records one of three explicit outcomes: read independently, read with help, or revisit. Save the outcome, date, path ID, and target revision locally. Label the result as supervisor-observed; do not infer it from algorithm scores.
3. A changed original target invalidates current success for the new revision while preserving historical outcomes. Editing component order alone does not erase the same target's result. Legacy manual paths without originalText keep working and can offer their selected words as an explicitly labelled practice list, not an invented sentence.
4. A help/revisit result can return to the same target's practice, with the supervisor choosing difficult components for review. Provide a bounded "practise again" override for graduated cards that flags review without deleting history. Do not implement arbitrary numeric mastery sliders.
5. A later visit offers an optional recheck of the same target; no forced tomorrow gate or requirement to read unrelated words. A previous successful result remains dated evidence, not a guarantee of today's retention.
6. Target screen pauses the drill timer and blocks grading shortcuts. Returning resumes coherently through FIX-03/FIX-10. Keep at most the latest 20 target-check records per path with a documented bounded history policy; no remote telemetry.
7. Explain results simply: "practised", "needs review", and "read this target" are different. No claim that the learner has become universally literate.

## Verification checklist

- [ ] Independent/help/revisit results persist against the exact target revision and do not change card grades automatically.
- [ ] Original-text edit cannot inherit success; reordered components retain the appropriate same-target check.
- [ ] Goal overlay pauses time and blocks grades; review override returns the selected known item to the target path without clearing history.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make success mean reading the supervisor's chosen text, and record that outcome separately from flashcard progress.
1. Open a target before finishing its cards, read it aloud, and record a supervisor result.
2. Change the sentence, reopen the check, and confirm the old success is not applied to the new text; practise a difficult item again.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-ctx-19-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-13-recover-local-progress-and-resume-safely.md`
