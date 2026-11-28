# ADMIN-02 — Document current targeted reading implementation

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-05-04
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=6 dollar=1 ease=4 urgency=3
**Automation**: T1
**Touches**: README.md, docs/ARCHITECTURE.md, docs/ALGORITHM.md, docs/LEARNING-ALGORITHM.md, docs/LEARNING-LOGIC.md, docs/SCHEMA.md, docs/PRODUCT-LOGIC.md, docs/ROADMAP.md, docs/TASKS.md, docs/PROJECT-STATE.md, AGENTS.md, CLAUDE.md, GEMINI.md
**Mentions**: 0 (last: —)

## What this context window does

Replace misleading historical implementation descriptions with a concise, source-backed map of the now-implemented targeted reading app for future AI sessions.

## Prerequisites

- [DEPLOY-02](../deploy/DEPLOY-02-installable-offline-pwa-with-safe-updates.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Low
- Reason: The implementation has landed; this is a source-backed documentation reconciliation, not new product design.
- Codex model: gpt-5.6-terra
- Effort: Medium
- Change lane: Prompt-first.

## Read and inspect

- `README.md`
- `docs/ARCHITECTURE.md`
- `docs/ALGORITHM.md`
- `docs/LEARNING-ALGORITHM.md`
- `docs/LEARNING-LOGIC.md`
- `docs/SCHEMA.md`
- `docs/PRODUCT-LOGIC.md`
- `docs/ROADMAP.md`
- `docs/TASKS.md`
- `docs/PROJECT-STATE.md`
- `AGENTS.md`
- `CLAUDE.md`
- `GEMINI.md`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Read the actual code after DEPLOY-02, plus per-prompt evidence in docs/audits/. Update ARCHITECTURE, ALGORITHM, and SCHEMA with exact source symbols, current state transitions/schema/storage keys, parser/target contracts, and PWA build/update behaviour. Do not copy July numbers or assume proposed schemas shipped unchanged.
2. Keep PRODUCT-LOGIC as the owner requirement source. Update its current-versus-planned section from evidence; preserve no-login, targeted reading, supervisor overrides, and no writing curriculum.
3. Turn LEARNING-ALGORITHM and LEARNING-LOGIC into short clearly superseded pointers or archive their old bodies with provenance; do not leave three competing algorithm authorities. Add historical notices to old audit/spec docs that are still linked.
4. Update README, ROADMAP, TASKS, and PROJECT-STATE with actual build/version, verified commands, shipped work, remaining release checks, and one next step. Keep optional accounts/audio/full-alphabet plans explicitly deferred.
5. Mirror shared product/dev-server guidance across AGENTS/CLAUDE/GEMINI. Avoid framework rollout or vendor model-table changes unrelated to this project.
6. Reconcile the original teaching journal's requests with shipped features and explicit deferrals; preserve raw observations. Do not fabricate pilot results or retrospectively mark a prompt as tested because similar UI exists.
7. Refresh PROMPT-INDEX using the canonical script. Fix active successor links; leave historical IDs stable and explain superseded prompts. Docs-only: no source version bump.

## Verification checklist

- [ ] Each current algorithm/schema/command claim points to actual code or recorded successful execution; no conflicting current source-of-truth docs.
- [ ] Every active prompt link resolves; Done statuses have evidence and Deferred work is absent from the active wave.
- [ ] Product constraints agree across entry files; old pilot observations are preserved and labelled as observations.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Replace misleading historical implementation descriptions with a concise, source-backed map of the now-implemented targeted reading app for future AI sessions.
1. Start from AGENTS.md and follow its links; a new AI can find product scope, current algorithm, and the next executable prompt.
2. Compare documented session/break/storage behaviour against the implemented app and verification reports.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-admin-02-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/build/CTX-20-verify-the-complete-targeted-reading-journey.md`
