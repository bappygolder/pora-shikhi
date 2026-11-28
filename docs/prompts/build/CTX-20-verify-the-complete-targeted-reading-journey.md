# CTX-20 — Verify the complete targeted reading journey

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=10 dollar=2 ease=3 urgency=5
**Automation**: manual
**Touches**: App.tsx, lib/learning.ts, lib/targetText.ts, components/path/CustomPresetCreator.tsx, package.json, docs/PROJECT-STATE.md, docs/TASKS.md
**Mentions**: 0 (last: —)

## What this context window does

Exercise the complete focused-reading journey, catch remaining broken behaviour in that journey, and leave repeatable regression evidence for release.

## Prerequisites

- [ADMIN-02](../admin/ADMIN-02-document-core-logic.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Only an integrated browser pass can establish that the full reading/session/PWA flow works across the repaired boundaries.
- Codex model: gpt-5.6-sol
- Effort: High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `App.tsx`
- `lib/learning.ts`
- `lib/targetText.ts`
- `components/path/CustomPresetCreator.tsx`
- `package.json`
- `docs/PROJECT-STATE.md`
- `docs/TASKS.md`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Build a durable end-to-end browser regression suite under tests/e2e/ using a suitable local test runner. If one is absent, add the smallest practical setup and reproducible commands; do not replace meaningful unit tests. Use controlled clocks/seeds/isolated storage where needed, without shipping a public debug bypass.
- Drive actual UI entry points, not only pure helpers. Cover fresh anonymous visit; manual 1/2-card paths; pasted শনিবার, রবিবার, সোমবার; সোমবার ৩ দিন; target preview changes; selected-card practice; wrong-heavy rotation; draft/save/edit/delete; known-card revisit; rapid grade and keyboard focus guards; breaks/override; goal result; reload/session resume; invalid storage and backup recovery.
- Verify no account, writing task, or whole-alphabet completion is required anywhere. The full original target can be shown before component graduation. A record of reading it with help is never labelled independent success.
- Run the production PWA matrix from DEPLOY-02, including offline reopen and a build update preserving progress. Check small-device layouts and required actions, with physical-device evidence distinguished from emulation.
- Review active source and existing bug notes for broken issues in these flows. Fix bounded reproducible defects here with regression coverage. If a defect needs a structural change, create a scored FIX prompt with evidence and dependencies, return to it before claiming this wave complete, and rerun only affected checks afterwards.
- Save docs/audits/bornomala-targeted-reading-release-check.md with commands/results, tested browser/OS/build, issues corrected, remaining physical-device checks, and explicit pass/fail/not-tested cells. Do not hide a required failed test as a future nice-to-have.
- Include a short optional supervisor pilot worksheet: chosen text, session duration, help required, observed target reading, repeated-loop incidents, breaks/overrides, and next-session recheck. No names/private personal details required and no remote collection. Bappy's reported first improvement remains separate from new measured observations.
- No promise of literacy speed or whole-alphabet learning. Functional release checks can be complete without inventing new learner testing; mark unobserved educational outcomes honestly.

## Verification checklist

- [ ] Existing unit suite, typecheck, production build, and named end-to-end regression scenarios pass with recorded commands.
- [ ] Original stuck-loop symptom cannot be reproduced via selected-card, custom preview, wrong-heavy, reload, or tiny-path routes under declared scenarios.
- [ ] Required PWA/device checks are passed or explicitly outstanding; no unresolved functional failure is marked Done.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Exercise the complete focused-reading journey, catch remaining broken behaviour in that journey, and leave repeatable regression evidence for release.
1. In a fresh profile, paste a short Bangla goal, practise with mistakes, take/override a break, and check the original text without logging in.
2. Close/reopen offline after caching; resume the same saved work and verify the target result and progress.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-ctx-20-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Terminal — continue from the top runnable row of docs/PROMPT-INDEX.md.
