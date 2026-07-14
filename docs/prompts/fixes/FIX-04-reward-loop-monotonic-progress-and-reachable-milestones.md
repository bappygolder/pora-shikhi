# FIX-04 — Reward loop monotonic progress and reachable milestones

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=8 dollar=3 ease=3 urgency=3
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

Fixes the reward psychology (audit `docs/AUDIT-2026-07.md` §4D). Two problems: (1) the visible progress bar moves BACKWARDS when a learner errs in phase 2/3 (`levelCorrect` resets to 0, dropping up to 9 earned points at a stroke) — demoralizing for exactly the users who err most; (2) the 35%/70% milestone celebrations key off that same percent, so weak learners may never see one. Make *displayed* progress monotonic (internal state may still reset; the display shows best-ever earned), and re-verify milestone reachability against the FIX-02 economics by simulation. Depends on FIX-02.

## Prerequisites

- FIX-02 merged (mastery economics rebalanced — milestone reachability is a function of it).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `default` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Medium
- Reason: contained change to progress computation/display + milestone check, with a simulation acceptance gate.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

Confirm FIX-02's commit is present. If not, stop.

**Read these files first:**
- docs/AUDIT-2026-07.md (§4D)
- lib/learning.ts (computeGlobalProgress, applyGrade, MILESTONE_THRESHOLDS, milestoneKey)
- App.tsx — milestone wiring (search MILESTONE_STORAGE_PREFIX / milestoneKey; the multiGet effect ~line 936; the crossing check in the grade handler) and every ProgressBar usage

---

## Task 1 — lib/learning.ts (monotonic displayed progress)

Add a `bestEarned` (or equivalent) field to LetterProgress that only ratchets upward; `computeGlobalProgress` returns max(current formula, ratchet). Bump schemaVersion with a migration seeding bestEarned from current earned. Internal levelCorrect reset behavior stays — this is display semantics only.

---

## Task 2 — App.tsx (milestone correctness)

- Milestones must fire on UPWARD crossings only, never on load/rehydrate, and never twice for the same threshold+preset (verify the AsyncStorage persistence actually guarantees this — write a note in the code where it does).
- Fix the custom-preset hydration hole (audit §6): the milestone `multiGet` effect runs once on mount with `customPresets` still `[]` (App.tsx:936–955, deps `[]`), so custom presets' earned milestones never load and the same celebration replays after every restart. Re-run hydration when customPresets loads (or include them in the initial multiGet after the boot parse). Also guard against grading before hydration resolves (audit §5 H2 race).
- Fix the write path (audit §5 H2): `updated = [...alreadyHit, newHit]` OVERWRITES storage from possibly-stale state — a preset that had [35,70] can become [70]. Merge with the stored value (read-merge-write or a functional pattern) so thresholds are never dropped.
- Make resets consistent (audit §5 H3): every reset path (full app reset, per-preset reset) must clear that scope's `MILESTONE_STORAGE_PREFIX` keys AND the in-memory `milestonesHit`, so markers don't sit on an empty bar and celebrations re-fire on re-learn. Backfill the inverse case: presets already at 100% mastery should have both milestones marked as hit at hydration (no "দারুণ শুরু!" on a finished set — audit §5 H3).
- Fix the bar/label mismatch (audit §5 M5): the fill shows granular percent while the label shows mastered-count ("45%" fill next to "০/৬") — make both use the same semantic, or label the granular bar as percent explicitly.
- Validate stored milestone arrays at read (only 35/70 pass) so corrupt storage can't crash render (audit §5 L4).
- With monotonic progress, re-crossing is impossible by construction — assert that assumption near the check.
- Confirm the overlay is dismissible and doesn't steal the next-card tap (report if it does; fix if trivial).

---

## Task 2b — make milestone markers actually visible

The ⭐/🔥 markers on the practice progress bar are clipped invisible: they render inside `styles.progressTrack` which has `height: 20, overflow: 'hidden'` while the 22×22 marker sits at `bottom: -10` (App.tsx:357–365, lib/theme.tsx:249–258 + 575–584). Move the markers outside the clipping container (wrap track + marker layer in a relative parent) so the full emoji and its tap target render.

---

## Task 3 — tests + simulation

- Tests: bestEarned ratchet (wrong answers never lower the returned percent), migration seeds correctly.
- Simulation (temp/sim-audit.ts): at 70% accuracy the 35% milestone must be reached within ~3 capped sessions on a 10-card preset — capture the table in the commit body. If it isn't reached, flag it against FIX-02's tuning rather than tuning thresholds here.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add lib/learning.ts lib/learning.test.ts App.tsx
   git commit -m "feat(reward): monotonic displayed progress; milestone reachability verified (audit §4D)"
5. Bump minor version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Displayed progress never decreases across a simulated error-heavy session: [PASS / FAIL]
- [ ] Milestones fire once, upward-only, never on load: [PASS / FAIL]
- [ ] Simulation: 35% milestone reachable at 70% accuracy in ~3 sessions: [PASS / FAIL]
- [ ] Migration preserves existing progress: [PASS / FAIL]
- [ ] Typecheck + all tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** made the progress bar only ever move forward, and made the ⭐/🔥 celebrations actually show up for learners who make mistakes.
**Open:** http://localhost:8081 (`npm run web`)

1. **Practice screen** — practice a preset and deliberately get several wrong in a row.
2. Watch the progress bar: it must hold its ground (never visibly shrink).
3. Keep going until 35% — the ⭐ celebration should appear exactly once.

**It works if:** wrong answers never shrink the bar, and the 35% celebration fires once and only once.  ·  ~4 min.

---

## What NOT to do

- Do NOT change mastery thresholds (FIX-02) or caps (FIX-03).
- Do NOT remove the internal streak-reset — only the *displayed* value ratchets.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-10-grade-input-hardening-keyboard-overlays-and-double.md`
```
