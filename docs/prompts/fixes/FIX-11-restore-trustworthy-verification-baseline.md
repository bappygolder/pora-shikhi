# FIX-11 — Restore trustworthy verification baseline

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=8 dollar=1 ease=4 urgency=5
**Automation**: T2
**Touches**: package.json, tsconfig.json, lib/learning.test.ts, lib/wordInput.test.ts, temp/sim-audit.ts, lib/learning 2.ts, lib/learning.test 2.ts, docs/ALGORITHM 2.md, docs/prompts/fixes/FIX-01-variety-regression-guard-and-starting-set-fix 2.md
**Mentions**: 0 (last: —)

## What this context window does

Make typechecking, automated tests, and web export trustworthy before changing the teaching loop. Preserve the 75-test baseline and FIX-01 regression guard.

## Prerequisites

- FIX-01 is already shipped; verify the existing guard, do not rerun it.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: A concrete verification repair with known failure locations; source behaviour stays unchanged.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `package.json`
- `tsconfig.json`
- `lib/learning.test.ts`
- `lib/wordInput.test.ts`
- `temp/sim-audit.ts` if present (ignored historical evidence, not an authoritative test suite)
- `lib/learning 2.ts`
- `lib/learning.test 2.ts`
- `docs/ALGORITHM 2.md`
- `docs/prompts/fixes/FIX-01-variety-regression-guard-and-starting-set-fix 2.md`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Inspect git status and compare the four pre-existing duplicate files ending in " 2" against canonical files. Record whether each is identical or carries unique changes in docs/audits/bornomala-verification-baseline.md. Do not overwrite or delete unique or owner-owned content. Do not stage these files by wildcard.
2. Fix the audit harness's LetterCard type mismatch by importing the real type and creating valid fixture cards, or move its useful scenarios into a tracked test file under lib/. Keep production source typechecking strict. Exclude ignored scratch from the production tsconfig only if the tracked replacement preserves useful regression coverage; do not silence application errors or blanket-exclude lib/.
3. Make the package test script use the working direct Node/tsx loader path where supported, without the tsx CLI IPC dependency. Wire tracked tests explicitly or via a verified test-discovery pattern; a new regression file must actually execute in npm test. No network install just to run the baseline.
4. Run npm test, npm run typecheck, and npm run build:web. Record exit results and the baseline test count. Document any unrelated source failure with reproduction and resolve it within this prompt if bounded; if structural, author a scored prerequisite fix before further execution.
5. Inspect any generated output only as build evidence. Keep source/runtime dependency upgrades and algorithm behaviour out of this baseline change.

## Verification checklist

- [ ] All 75 existing tests, including FIX-01 variety guards, execute and pass.
- [ ] Typecheck has zero errors without hiding source files; any moved simulation is tracked and runnable.
- [ ] Web export succeeds from the documented command; four original duplicate files are preserved or explicitly owner-approved before removal.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make typechecking, automated tests, and web export trustworthy before changing the teaching loop. Preserve the 75-test baseline and FIX-01 regression guard.
1. Run the documented test, typecheck, and web-export commands from a fresh terminal.
2. Open the exported app and confirm the existing practice screen still loads.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-11-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-09-single-source-of-truth-for-the-displayed.md`
