# Learner Telemetry — Measure Real Accuracy Before Tuning Further

**Created**: 2026-07-14 (from the full project audit, `docs/AUDIT-2026-07.md` §4B, §9)
**Type**: Discuss — product/privacy call plus small build
**Owner**: Bappy
**Status**: Open

---

## The observation

Every number in the audit's mastery-economics analysis assumes a learner accuracy (70%? 85%?). Nobody knows the real distribution — the app records per-card counts but nothing session-level is ever reviewed. FIX-02 tunes against simulated learners; one real teaching session's data would validate or correct it.

## What to explore

1. **Local-only session log** (no backend): per-session record of attempts, accuracy, distinct cards seen, cap reason, minutes — stored in AsyncStorage, viewable on a hidden diagnostics screen, exportable as JSON to share with Bappy.
2. **Teacher-visible readout**: after a session, a 3-line summary the teacher (Bappy) can photograph/copy.
3. Privacy: local-only until accounts exist; no decision needed beyond that today.
4. Feed into: the mastery-model decision (`decide/2026-07-14-bornomala-mastery-model-pedagogy.md`) and the spec-review cadence rule (`do/2026-05-05-bornomala-spec-review-cadence.md`), which currently runs on anecdote only.

## Next action

If agreed, a small CTX prompt (diagnostics screen + session log, ~T3) after FIX-02 lands — so real data flows from the first post-fix teaching session.
