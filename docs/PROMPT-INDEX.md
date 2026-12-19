# Prompt Index

> Last updated: 2026-12-20 GMT+6
> **Total: 46** | ✅ Done: 10 | ⏳ Pending: 31 | 🔄 In Progress: 0 | ⏸ Deferred: 0 | 🗄️ Retired: 0 | ⚠️ Stale (>7d, runnable): 36 | 🎯 Runnable scored: 11 | ⚠️ Invalid Usefulness: 0 | ⚠️ Unparseable provenance: 9 | ⚠️ Unparseable authorship: 7 | ⚠️ Stale authorship: 17

---

## 🎯 Runnable — ranked by usefulness

> Scored, runnable prompts only (not Done / Deferred / Future / retired), ranked by **Score** (effective). Score = Total + recurrence boost (capped +5, decays to 0 after ~3wk; `PRIORITY-SYSTEM.md` → "Recurrence boost"). Total = me + client + $ + ease + urgency (me,client /10 · $,ease,urgency /5 · max 35). 🔁 = mention count. Work top-down.

| # | Score | Total | 🔁 | me·cl·$·ea·ur | ID | Title | Area | Status |
|---|---|---|---|---|---|---|---|---|
| 1 | **29.0** | 29 | — | 9·9·3·3·5 | FIX-09 | Single source of truth for the displayed card | Fixes | ⏳ Pending |
| 2 | **28.0** | 28 | — | 9·8·3·3·5 | FIX-06 | Custom preset lifecycle practice selection and persistence | Fixes | ⏳ Pending |
| 3 | **28.0** | 28 | — | 9·9·4·2·4 | FIX-02 | Mastery economics rebalance for realistic learners | Fixes | ⏳ Pending |
| 4 | **26.0** | 26 | — | 8·8·3·3·4 | FIX-03 | Session cap rework soft daily stop | Fixes | ⏳ Pending |
| 5 | **25.0** | 25 | — | 7·8·3·4·3 | CONTENT-01 | Complete Bangla consonant set | Build | ⏳ Pending |
| 6 | **24.0** | 24 | — | 7·8·3·3·3 | FIX-04 | Reward loop monotonic progress and reachable milestones | Fixes | ⏳ Pending |
| 7 | **22.0** | 22 | — | 7·7·2·3·3 | FIX-07 | Drag reorder stabilization long press and scroll offset | Fixes | ⏳ Pending |
| 8 | **22.0** | 22 | — | 7·7·2·3·3 | FIX-10 | Grade input hardening keyboard overlays and double taps | Fixes | ⏳ Pending |
| 9 | **21.0** | 21 | — | 6·6·2·4·3 | FIX-05 | Small preset guardrails and tiny deck handling | Fixes | ⏳ Pending |
| 10 | **19.0** | 19 | — | 7·3·1·5·3 | ADMIN-04 | Prompt and task status reconciliation sweep | Admin | ⏳ Pending |
| 11 | **17.0** | 17 | — | 5·5·1·4·2 | FIX-08 | Dark mode completion for path components | Fixes | ⏳ Pending |

---

## ⚠️ Unparseable provenance

> `**Ran by**` values that don't parse as `<Tool> (<model-id>[ · Effort <level>]) · YYYY-MM-DD` (or two such segments joined by ` → `), plus a bare `—` on a ✅ Done prompt (provenance is required once shipped). Never auto-corrected — flagged, not rewritten (`PROMPT-EXAMPLES.md` → "`Ran by`"). Legacy yaml-frontmatter prompts are exempt (own schema, never carried this field).

| ID | Status | Diagnostic |
|---|---|---|
| CTX-01 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-05 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-06 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-07 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-08 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-11 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| CTX-12 Handover | ✅ Complete — code committed (bc78cb3), PR created. Do not re-run. | '—' on a ✅ Done prompt — provenance is required once shipped |
| DEPLOY-01 | ✅ Done | '—' on a ✅ Done prompt — provenance is required once shipped |
| DIAG-01 | ✅ Complete | '—' on a ✅ Done prompt — provenance is required once shipped |

---

## ⚠️ Unparseable authorship

> `**Author tool**` values that don't resolve to a live model ID from `MODEL-GUIDE.md` §B — including a bare tier name, which resolves to `unknown` on purpose (resolving it to today's model would silently re-date an old prompt as freshly authored). Also a missing value on a prompt created on or after 2026-09-03. Never auto-corrected — flagged, not rewritten (`PROMPT-EXAMPLES.md` → "`Author tool`"). Legacy yaml-frontmatter prompts are exempt.

| ID | Status | Diagnostic |
|---|---|---|
| CTX-01 | ✅ Done | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| CTX-09 | — | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| CTX-12 Handover | ✅ Complete — code committed (bc78cb3), PR created. Do not re-run. | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| CTX-16 | ⏳ Pending | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| Context Handover | — | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| Mid-Session Handover | — | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |
| UX-04 | — | missing '**Author tool**' — required on prompts created on or after 2026-09-03 |

---

## ⚠️ Stale authorship

> Runnable prompts whose `**Author tool**` model has been superseded. Not a defect list — a **re-author candidate** list. Prompt text written to correct an older model's behavior actively taxes a newer one running it (`MODEL-GUIDE.md` → era notes: "verify your answer" scaffolding now causes over-verification; micro-step plans underuse the current tier), so these may execute *worse* than their text suggests. `prompt-run`'s pre-flight offers a re-author pass on each. Sorted by how far behind. ✅ Done / ⏸ Deferred rows are excluded — shipped authorship is history and is never re-authored.

| ID | Status | Authored by | Behind | Diagnostic |
|---|---|---|---|---|
| ADMIN-03 | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| CTX-05R | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| CTX-05-MASTER | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| CTX-06R | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| CTX-07R | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| UX-03 | ⏳ Pending | Claude Code (Opus 4.7) | 3 | `claude-opus-4-7` is 3 generations behind — re-author pass offered at run |
| ADMIN-04 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| CONTENT-01 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-02 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-03 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-04 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-05 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-06 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-07 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-08 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-09 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |
| FIX-10 | ⏳ Pending | Claude Code (claude-fable-5) | 2 | `claude-fable-5` is 2 generations behind — re-author pass offered at run |

---

## Admin

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| ADMIN-01 | Rename To Porte Shikhi | ❌ Superseded | — | ⚠️ 2026-05-04 | — |
| ADMIN-02 | Document Core Logic | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| ADMIN-03 | Rename App To Porashikhi (পড়াশিখি) | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| ADMIN-04 | Prompt and task status reconciliation sweep | ⏳ Pending | 19 | ⚠️ 2026-07-14 | — |
| REBRAND-02 | GitHub Repo Rename (Bappy executes manually) | ⏳ Pending (waiting on Bappy) | — | ⚠️ — | — |

## Build

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| CONTENT-01 | Complete Bangla consonant set | ⏳ Pending | 25 | ⚠️ 2026-07-14 | — |
| CTX-02 | Teacher Quick Teach Mode | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| CTX-03 | Database Foundation | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| CTX-04 | User Accounts Progress Sync | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| CTX-05 | Algorithm v2 Foundations (schema, migration, applyGrade) | ✅ Done | — | 2026-05-05 | — |
| CTX-05R | Foundations Review (independent verification) | ⏳ Pending | — | ⚠️ 2026-05-05 | — |
| CTX-05-MASTER | Run the v2 Algorithm Chain | ⏳ Pending | — | ⚠️ 2026-05-05 | — |
| CTX-06 | Algorithm v2 Selection (chooseNextCard, active set, struggle mode) | ✅ Done | — | 2026-05-06 | — |
| CTX-06R | Selection Review (independent verification) | ⏳ Pending | — | ⚠️ 2026-05-05 | — |
| CTX-07 | Sprinkle, Path-complete, Doc Alignment | ✅ Done | — | 2026-05-06 | — |
| CTX-07R | Completion Review (independent verification) | ⏳ Pending | — | ⚠️ 2026-05-05 | — |
| CTX-08 | UI Quick-Wins Party | ✅ Done | — | — | — |
| CTX-09 | Accounts Foundation (Firebase) | ⏳ Pending | — | ⚠️ — | — |
| CTX-09 | Launch Prompt (paste into a fresh Opus 4.6 chat) | — | — | ⚠️ — | — |
| CTX-10 | Letter Stats Drill-down | ⏳ Pending | — | ⚠️ — | — |
| CTX-11 | Path View Switcher + Flat View | ✅ Done | — | — | — |
| CTX-12 | Mastery Confetti + Unlock Celebration | ⏳ Pending | — | ⚠️ — | — |
| CTX-13 | Sound Hint Button (Auto-Fail) | ⏳ Pending | — | ⚠️ — | — |
| CTX-14 | Mastery Stop Points + Remaining-Steps Indicator | ⏳ Pending | — | ⚠️ — | — |
| DIAG-01 | Algorithm Variety / "Stuck on 2 Letters" Diagnose & Fix | ✅ Complete | — | — | — |
| REBRAND-01 | PoraShikhi Name Sweep (Follow-up) | ⏳ Pending | — | ⚠️ — | — |

## Deploy

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| DEPLOY-01 | Vercel Olab Subdomain | ✅ Done | — | 2026-05-04 | — |

## Fixes

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| FIX-01 | Variety regression guard and starting-set fix | ✅ Done | 29 | 2026-08-18 | Claude Code (claude-opus-5 · Effort Ultra Code) · 2026-08-18 |
| FIX-02 | Mastery economics rebalance for realistic learners | ⏳ Pending | 28 | ⚠️ 2026-07-14 | — |
| FIX-03 | Session cap rework soft daily stop | ⏳ Pending | 26 | ⚠️ 2026-07-14 | — |
| FIX-04 | Reward loop monotonic progress and reachable milestones | ⏳ Pending | 24 | ⚠️ 2026-07-14 | — |
| FIX-05 | Small preset guardrails and tiny deck handling | ⏳ Pending | 21 | ⚠️ 2026-07-14 | — |
| FIX-06 | Custom preset lifecycle practice selection and persistence | ⏳ Pending | 28 | ⚠️ 2026-07-14 | — |
| FIX-07 | Drag reorder stabilization long press and scroll offset | ⏳ Pending | 22 | ⚠️ 2026-07-14 | — |
| FIX-08 | Dark mode completion for path components | ⏳ Pending | 17 | ⚠️ 2026-07-14 | — |
| FIX-09 | Single source of truth for the displayed card | ⏳ Pending | 29 | ⚠️ 2026-07-14 | — |
| FIX-10 | Grade input hardening keyboard overlays and double taps | ⏳ Pending | 22 | ⚠️ 2026-07-14 | — |

## Handover

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| Context Handover | Bornomala · 2026-05-11 (Session 2) | — | — | ⚠️ — | — |
| Mid-Session Handover | 2026-05-11 | — | — | ⚠️ — | — |

## Other

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| CTX-01 | Bootstrap First Flashcard MVP | ✅ Done | — | 2026-05-04 | — |
| CTX-12 Handover | Progress Bar Bug Fixes | ✅ Complete — code committed (bc78cb3), PR created. Do not re-run. | — | — | — |
| CTX-16 | Custom Path: Edit, Reorder, and Play | ⏳ Pending | — | ⚠️ 2026-05-11 | — |

## Ux

| ID | Title | Status | Useful | Updated | Ran by |
|---|---|---|---|---|---|
| UX-01 | Help Info Overlay | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| UX-02 | Landing Page | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| UX-03 | Process First Teaching Session UX Journal | ⏳ Pending | — | ⚠️ 2026-05-04 | — |
| UX-04 | Visual Polish Party | — | — | ⚠️ — | — |

