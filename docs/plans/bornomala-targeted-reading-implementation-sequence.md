# Targeted Reading Implementation Sequence

**Created**: 2026-09-05
**Status**: Stubs captured and ranked; prompt expansion underway. No implementation executed.
**Goal**: A supervisor can quickly teach the chosen Bangla text through reliable short sessions, without login, in a PWA.
**Spec**: [PRODUCT-LOGIC.md](../PRODUCT-LOGIC.md)
**Architecture**: Improve the existing Expo/React Native Web app. Consolidate session ownership, extract bounded learning/input/storage helpers, and build the target-text flow on the existing custom path.
**Tech stack**: Expo SDK 54, React Native 0.81, React 19, TypeScript, AsyncStorage.
**Execution mode**: One prompt at a time through Golder Dev OS; no implementation is authorized by this authoring artifact alone.

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Multiple interacting learning, persistence, language, and PWA concerns require dependency-aware authoring.
- Codex model: gpt-5.6-sol
- Effort: Extra High

## Ranked sequence table

| Total | Mini | What it does | Risk | Effort | Model |
|---|---|---|---|---|---|
| 31 | [FIX-03](../prompts/fixes/FIX-03-session-cap-rework-soft-daily-stop.md) | Supervisor controlled breaks and session timing | High | High | gpt-5.6-sol |
| 30 | [FIX-09](../prompts/fixes/FIX-09-single-source-of-truth-for-the-displayed.md) | Single source of truth for the displayed card | High | Extra High | gpt-5.6-sol |
| 30 | [FIX-12](../prompts/fixes/FIX-12-prevent-starvation-and-repeated-learning-loops.md) | Prevent starvation and repeated learning loops | High | Extra High | gpt-5.6-sol |
| 29 | [FIX-06](../prompts/fixes/FIX-06-custom-preset-lifecycle-practice-selection-and-persistence.md) | Custom preset lifecycle practice selection and persistence | Med | High | gpt-5.6-terra |
| 29 | [FIX-10](../prompts/fixes/FIX-10-grade-input-hardening-keyboard-overlays-and-double.md) | Grade input hardening keyboard overlays and double taps | Med | High | gpt-5.6-terra |
| 29 | [FIX-02](../prompts/fixes/FIX-02-mastery-economics-rebalance-for-realistic-learners.md) | Mastery economics rebalance for realistic learners | High | Extra High | gpt-5.6-sol |
| 29 | [CTX-18](../prompts/build/CTX-18-quick-text-to-custom-reading-path.md) | Quick text to custom reading path | Med | High | gpt-5.6-terra |
| 29 | [CTX-20](../prompts/build/CTX-20-verify-complete-targeted-reading-journey.md) | Verify the complete targeted reading journey | High | High | gpt-5.6-sol |
| 28 | [FIX-05](../prompts/fixes/FIX-05-small-preset-guardrails-and-tiny-deck-handling.md) | Support tiny targeted decks safely | Med | High | gpt-5.6-terra |
| 28 | [CTX-17](../prompts/build/CTX-17-decompose-targeted-bangla-text-safely.md) | Decompose targeted Bangla text safely | High | Extra High | gpt-5.6-sol |
| 28 | [CTX-19](../prompts/build/CTX-19-check-reading-of-the-chosen-text.md) | Check reading of the chosen text | Med | High | gpt-5.6-terra |
| 27 | [FIX-11](../prompts/fixes/FIX-11-restore-trustworthy-verification-baseline.md) | Restore trustworthy verification baseline | Med | High | gpt-5.6-terra |
| 27 | [FIX-13](../prompts/fixes/FIX-13-recover-local-progress-and-resume-safely.md) | Recover local progress and resume safely | High | High | gpt-5.6-sol |
| 27 | [DEPLOY-02](../prompts/deploy/DEPLOY-02-installable-offline-pwa-with-safe-updates.md) | Installable offline PWA with safe updates | High | High | gpt-5.6-sol |
| 24 | [FIX-04](../prompts/fixes/FIX-04-reward-loop-monotonic-progress-and-reachable-milestones.md) | Honest progress and reliable celebrations | Med | High | gpt-5.6-terra |
| 24 | [UX-01](../prompts/ux/UX-01-help-info-overlay.md) | Quick supervisor guidance and entry | Med | High | gpt-5.6-terra |
| 23 | [FIX-08](../prompts/fixes/FIX-08-dark-mode-completion-for-path-components.md) | Readable path screens on small devices | Med | High | gpt-5.6-terra |
| 21 | [FIX-07](../prompts/fixes/FIX-07-drag-reorder-stabilization-long-press-and-scroll.md) | Drag reorder stabilization long press and scroll offset | Med | High | gpt-5.6-terra |
| 21 | [ADMIN-02](../prompts/admin/ADMIN-02-document-core-logic.md) | Document current targeted reading implementation | Low | Medium | gpt-5.6-terra |

Run order: FIX-11 → FIX-09 → FIX-06 → FIX-10 → FIX-12 → FIX-02 → FIX-03 → FIX-05 → FIX-04 → CTX-17 → CTX-18 → CTX-19 → FIX-13 → FIX-07 → FIX-08 → UX-01 → DEPLOY-02 → ADMIN-02 → CTX-20. Run serially; prerequisites override value rank. FIX-11 first restores trustworthy verification; CTX-20 last checks the integrated result.

## Captured stubs

- [Restore a varied, correctly graded reading session](../inbox/discuss/2026-09-05-bornomala-reliable-learning-loop.md)
- [Short supervised sessions with overrideable breaks](../inbox/discuss/2026-09-05-bornomala-supervised-sessions.md)
- [Break chosen Bangla text into teachable cards](../inbox/discuss/2026-09-05-bornomala-target-text-decomposition.md)
- [Check the exact reading goal](../inbox/discuss/2026-09-05-bornomala-target-reading-outcome.md)
- [Keep login-free work safe on this device](../inbox/discuss/2026-09-05-bornomala-local-reliability.md)
- [Make the existing mobile controls dependable](../inbox/discuss/2026-09-05-bornomala-mobile-supervisor-flow.md)
- [Install and reopen the reading app offline](../inbox/discuss/2026-09-05-bornomala-offline-pwa.md)
- [Keep AI context accurate and verify the whole flow](../inbox/discuss/2026-09-05-bornomala-release-evidence.md)

## Global constraints

Read PRODUCT-LOGIC.md first. No required account, backend, writing lesson, complete-alphabet gate, or minimum-three-card restriction. Preserve the current app and existing user progress. The supervisor can override a break. Technical simulation is not evidence of reading acquisition speed.

Use the latest definitions produced by earlier prompts, not old line numbers or schema constants. Keep original target text distinct from its normalized card identities. One state transition owns display, grade, queue, and session counters; each later prompt extends that path.

## Evidence baseline

- v1.15.1; FIX-01 shipped and protected by tests.
- Direct runner `node --import tsx --test lib/learning.test.ts lib/wordInput.test.ts`: 75 passing tests in the audit.
- `npm run typecheck`: five errors in the existing ignored `temp/sim-audit.ts`.
- `npm test` via tsx CLI hit a sandbox IPC EPERM; the direct runner passed. Do not report that environment error as an algorithm failure.
- Four untracked duplicate files ending in ` 2` existed before this work; preserve them until FIX-11 compares their contents. Do not add/delete them by broad staging.
- The original pilot improvement is owner-reported qualitative evidence.

## Completion tracking

Pending prompts are fully authored but not shipped. At execution, use the lifecycle in [PROMPT-GUIDE.md](../PROMPT-GUIDE.md), preserve the per-prompt verification evidence, and refresh PROMPT-INDEX. Do not mark tests passed merely because a smoke script was written.

## Scope coverage

| Requirement | Owning prompts |
|---|---|
| Baseline and stuck-loop causes | FIX-11, FIX-09, FIX-06, FIX-10, FIX-12 |
| Attainable scheduling and supervisor breaks | FIX-02, FIX-03, FIX-05, FIX-04 |
| Original target → Bangla cards → reading outcome | CTX-17, CTX-18, CTX-19 |
| Anonymous persistence and recovery | FIX-06, FIX-13 |
| Existing UI correctness and quick guidance | FIX-07, FIX-08, UX-01 |
| Install, offline, safe updates | DEPLOY-02 |
| Accurate AI context and integrated regression check | ADMIN-02, CTX-20 |

## Release definition of done

Start anonymously; enter a small target; review/adjust cards; practise with errors and targeted picks; pause, resume, and override a break; check the original text; close and reopen; install and reopen offline after caching. No wrong-card grading, unintended stuck loop, forced alphabet curriculum, writing task, or lost saved progress. Record actual browser/device versions and distinguish emulation from physical-device checks. Missing hardware or learner feedback is an explicit remaining check, never fabricated evidence.

