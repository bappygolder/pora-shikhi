# UX-01 — Quick supervisor guidance and entry

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-05-04
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=8 client=8 dollar=1 ease=4 urgency=3
**Automation**: T2
**Touches**: App.tsx, components/path/CustomPath.tsx, components/path/CustomPresetCreator.tsx, lib/theme.tsx
**Mentions**: 0 (last: —)

## What this context window does

Make the assisted, no-login reading flow obvious to a supervisor with minimal setup or instruction.

## Prerequisites

- [FIX-08](../fixes/FIX-08-dark-mode-completion-for-path-components.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: The product wording and existing navigation targets are specified; this is a focused guidance pass.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `App.tsx`
- `components/path/CustomPath.tsx`
- `components/path/CustomPresetCreator.tsx`
- `lib/theme.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Add a brief optional first-use explanation and an always-available help entry: select/enter the needed text, show an item, listen to the learner, mark the response, and pause/continue according to their condition. Use simple Bangla copy, with no literacy promise.
2. Keep first-use guidance dismissible and never block practice behind onboarding, account, profile, age, or permissions setup. Do not require the learner to read the instructions themselves; they are supervisor-facing.
3. Make Continue saved path and Create from text clear entry actions in the existing navigation. Preserve the last valid selection; do not redesign the whole home screen or remove optional built-in paths.
4. Explain the difference between card practice and the original-target reading check, and that the supervisor can override a recommended break. Mention local-on-this-device saving succinctly; link to FIX-13 backup controls rather than an account upsell.
5. Ensure help does not become a grading overlay bypass: pause timing and block shortcuts while open. Closing it returns to the same ungraded presentation.
6. Use responsive theme components from FIX-08; keep adult-respectful language usable with young learners too.

## Verification checklist

- [ ] First visit, returning visit, dismissed guidance, and reopened help all allow direct anonymous practice.
- [ ] Opening help pauses time and blocks grade; closing returns to the same item.
- [ ] Supervisor can find custom text, saved path, pause/continue, goal check, and backup without an onboarding wizard.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make the assisted, no-login reading flow obvious to a supervisor with minimal setup or instruction.
1. Use a fresh browser profile and start a custom reading path without signing in or completing onboarding.
2. Open Help mid-session, then close it; the same card remains and no time/grades were added while reading help.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-ux-01-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/deploy/DEPLOY-02-installable-offline-pwa-with-safe-updates.md`
