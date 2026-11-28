# ADMIN-04 — Prompt and task status reconciliation sweep

> **2026-09-05 scope review:** The September authoring session reconciles the backlog; ADMIN-02 owns final implementation-doc reconciliation. This old status-flip list and FIX-01 successor are stale. No implementation was executed by this status reconciliation.


**Status**: ⏸ Deferred
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=3 dollar=1 ease=5 urgency=3
**Automation**: T1
**Mentions**: 0 (last: —)

## What this context window does

Docs-only hygiene sweep. The 2026-07-14 audit (`docs/AUDIT-2026-07.md` §7–8 + the drift appendix) found many prompt/task statuses contradicting git reality: shipped work still marked ⏳ Pending, superseded prompts never retired, TASKS.md rows done-in-reality, and a stale inbox INDEX. This sweep flips every status to match reality so the prompt leaderboard (`docs/PROMPT-INDEX.md`) ranks only genuinely-open work. No source code is touched.

## Prerequisites

- None (docs-only; safe any time).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `fast` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Low
- Reason: mechanical status edits from a pre-verified findings list.

---

## Prompt to paste

```
## Before starting

git pull origin main

**Read these files first:**
- docs/AUDIT-2026-07.md (§7 Documentation drift, §8 Recovered assets, and the appendix "Prompt inventory")

---

## Task 1 — flip shipped prompts to ✅ Done (evidence in the audit appendix)

- docs/prompts/CTX-16-custom-path-edit-reorder.md → ✅ Done (shipped v1.13.x)
- docs/prompts/admin/ADMIN-03-rename-to-porashikhi.md → ✅ Done (rebrand shipped, commit aa11ea2; remaining docs long-tail is REBRAND-01's scope)
- docs/prompts/build/CTX-10-letter-stats-drilldown.md → ✅ Done (landed on main per CTX-11 header)
- docs/prompts/build/CTX-12-mastery-confetti.md → ✅ Done — superseded-by-equivalent (victory screen + v1.15.0 milestones)
Add a one-line "Completed per 2026-07-14 audit; see AUDIT-2026-07.md" note under each status.

## Task 2 — mark superseded prompts

- CTX-02 (quick teach), CTX-03 (database foundation), CTX-04 (accounts sync), CTX-05-MASTER + CTX-05R/06R/07R (v2 algorithm chain, algorithm since replaced) → ❌ Superseded, one-line reason each.

## Task 3 — docs/TASKS.md

Update rows per the audit: A-04 done (rebrand shipped), G-02 done (repo exists), D-02 done (Firebase decided 2026-05-06), A-05 superseded, D-01/D-03 superseded. Add the FIX-01…FIX-05 wave under a new "Audit 2026-07 fixes" section pointing at docs/PROMPT-INDEX.md rather than duplicating.

## Task 4 — docs/inbox/INDEX.md

Regenerate: fix the dead ~/.claude/shared/ reference → ~/.claude/golder-dev-os/; list ALL open items including the two loose root files and any stubs added by the audit; correct section counts.

## Task 5 — refresh the prompt index

Refresh docs/PROMPT-INDEX.md (Claude: prompt-index skill; any tool: scripts/refresh-prompt-index.sh) so the leaderboard reflects the new statuses.

---

## After all tasks

1. Do NOT touch this prompt's own Status/Completed fields.
2. git add docs/
   git commit -m "docs(admin): status reconciliation sweep per 2026-07-14 audit"
3. Push. No version bump (docs-only). Report: files touched + the new leaderboard top 5.

---

## Verification checklist

- [ ] Every status flip cites its evidence line from the audit: [PASS / FAIL]
- [ ] PROMPT-INDEX regenerated and lists no shipped work as Pending: [PASS / FAIL]
- [ ] inbox INDEX counts match actual files: [PASS / FAIL]

---

## Smoke test

**We just:** made the project's to-do lists tell the truth again.
**Open:** docs/PROMPT-INDEX.md

1. Skim the leaderboard — no row should be work that's already shipped (spot-check CTX-16, ADMIN-03).

**It works if:** every Pending row is genuinely runnable work.  ·  ~1 min.

---

## What NOT to do

- Do NOT touch any source code or any prompt's body/tasks — status metadata and index files only.
- Do NOT renumber or move prompt files.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-01-variety-regression-guard-and-starting-set-fix.md`
```
