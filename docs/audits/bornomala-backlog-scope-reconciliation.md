# Backlog scope reconciliation

**Date**: 2026-09-05
**Mode**: Documentation and prompt authoring only. No implementation prompts executed.

Current owner scope: [PRODUCT-LOGIC.md](../PRODUCT-LOGIC.md). Existing Done prompts were preserved. Old nonactive work is Deferred with a reason, not falsely marked implemented.

## Legacy dispositions

- `docs/prompts/CTX-16-custom-path-edit-reorder.md` — Existing edit/reorder/play UI is repaired through FIX-06/FIX-07/CTX-18; this old build specification is superseded, not newly verified Done.
- `docs/prompts/admin/ADMIN-01-rename-to-porte-shikhi.md` — Old name target is superseded; app configuration already uses PoraShikhi.
- `docs/prompts/admin/ADMIN-03-rename-to-porashikhi.md` — App configuration already uses PoraShikhi; remaining documentation truth is ADMIN-02. Do not rerun a legacy rename blindly.
- `docs/prompts/admin/ADMIN-04-prompt-and-task-status-reconciliation-sweep.md` — The September authoring session reconciles the backlog; ADMIN-02 owns final implementation-doc reconciliation. This old status-flip list and FIX-01 successor are stale.
- `docs/prompts/admin/REBRAND-02-github-repo-rename.md` — Repository rename is optional owner infrastructure work, not required for anonymous targeted reading.
- `docs/prompts/build/CONTENT-01-complete-bangla-consonant-set.md` — Full-alphabet completeness is not a launch gate. CTX-17 supports needed target glyphs without requiring this optional dataset expansion.
- `docs/prompts/build/CTX-02-teacher-quick-teach-mode.md` — Legacy teacher-mode design is superseded by FIX-09, FIX-03, CTX-18, CTX-19, and UX-01. Do not restore the old algorithm.
- `docs/prompts/build/CTX-03-database-foundation.md` — Remote database work is outside the current no-login programme. The needed local storage boundary is FIX-13.
- `docs/prompts/build/CTX-04-user-accounts-progress-sync.md` — Accounts/cloud sync are outside the current no-login programme.
- `docs/prompts/build/CTX-05-MASTER-RUN-CHAIN.md` — Historical v2 execution chain/reviews target a replaced algorithm. Current engine work is FIX-09/FIX-12/FIX-02.
- `docs/prompts/build/CTX-05R-algorithm-foundations-review.md` — Historical v2 algorithm review is superseded by current engine regression tests and CTX-20.
- `docs/prompts/build/CTX-06R-algorithm-selection-review.md` — Historical v2 algorithm review is superseded by current engine regression tests and CTX-20.
- `docs/prompts/build/CTX-07R-algorithm-completion-review.md` — Historical v2 algorithm review is superseded by current engine regression tests and CTX-20.
- `docs/prompts/build/CTX-09-LAUNCH-prompt.md` — Firebase/accounts and its launch wrapper are outside the current no-login programme.
- `docs/prompts/build/CTX-09-accounts-foundation-firebase.md` — Firebase/accounts and its launch wrapper are outside the current no-login programme.
- `docs/prompts/build/CTX-10-letter-stats-drilldown.md` — Stats UI already exists in App.tsx; do not blindly rerun this old build. Remaining journey checks belong to CTX-20.
- `docs/prompts/build/CTX-12-mastery-confetti.md` — Existing celebration behaviour is repaired by FIX-04; do not rerun this obsolete confetti specification.
- `docs/prompts/build/CTX-13-sound-hint-button.md` — Optional audio is deferred. This old auto-fail and unspecified-language fallback design is rejected; a future audio prompt must be reauthored.
- `docs/prompts/build/CTX-14-stop-points-and-remaining.md` — Progression and session boundaries now belong to FIX-02/FIX-03; goal-reading evidence belongs to CTX-19. Old arbitrary mastery settings are not in this wave.
- `docs/prompts/build/REBRAND-01-porashikhi-name-sweep.md` — Naming cleanup is secondary to the targeted reading wave; current documentation alignment is ADMIN-02.
- `docs/prompts/handover/CONTEXT-HANDOVER-01-2026-05-11.md` — Historical handover/reference; not executable work in the current programme. Follow PROJECT-STATE and the ranked active sequence.
- `docs/prompts/handover/CONTEXT-HANDOVER-02-2026-05-11.md` — Historical handover/reference; not executable work in the current programme. Follow PROJECT-STATE and the ranked active sequence.
- `docs/prompts/ux/UX-02-landing-page.md` — A marketing landing page is deferred; fast supervisor entry is UX-01.
- `docs/prompts/ux/UX-03-process-first-teaching-session.md` — Preserve the raw pilot journal. Its remaining relevant observations are reconciled by ADMIN-02 and the current targeted reading prompts; do not fan out obsolete scope.
- `docs/prompts/ux/UX-04-visual-polish-party.md` — An unspecified broad visual-polish pass is deferred; known theme/layout failures are FIX-08.
- `docs/prompts/retired/FIX-01-variety-regression-guard-and-starting-set-fix 2.md` — Untracked stale duplicate of FIX-01 relocated byte-for-byte from fixes/ to retired/; canonical FIX-01 is Done. Content preserved, not executed.

## Preserved local artifacts

The untracked docs/ALGORITHM 2.md, lib/learning 2.ts, and lib/learning.test 2.ts remain untouched. FIX-11 compares them before any cleanup. The duplicate FIX-01 prompt was moved intact into retired/ so it cannot outrank the completed canonical prompt.
