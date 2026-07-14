# Mastery Model — What Should "Mastered" Mean for an Adult Literacy Learner?

**Created**: 2026-07-14 (from the full project audit, `docs/AUDIT-2026-07.md` §4B)
**Type**: Decide — pedagogy call that parameterizes the algorithm
**Owner**: Bappy
**Status**: Open

---

## The question

FIX-02 rebalances the mastery numbers so letters are learnable at realistic accuracy — but it implements a *default*, not a pedagogy. The underlying decision is Bappy's:

1. **What accuracy bar equals "knows this letter"?** Today's implicit bar (10-consecutive then 5-consecutive) demands near-perfection — ~138 attempts/letter at 70% accuracy. Is ~85% sustained accuracy "mastered" for this audience, or stricter?
2. **Are consecutive streaks the right instrument at all?** Streaks punish exactly the learners the app is for (one slip erases 9 answers of work). Alternatives: windowed accuracy ("8 of last 10"), spaced re-test ("correct on 3 separate days"), or teacher sign-off.
3. **Who sets the bar?** `data/banglaLetters.ts` has an unused `MASTERY_TARGET = 10`; recovered prompt CTX-14 plans a `masteryTarget` settings seam for Teacher Mode. Should mastery strictness be a teacher-adjustable setting rather than a constant?
4. **What does "finished" look like?** After all presets are mastered — practice mode forever, or a graduation/next-course concept?

## Why it matters

Every reward system (progress %, milestones, celebrations, daily caps) keys off the mastery math. Tuning them before deciding the pedagogy means tuning twice. FIX-02's simulation targets are a sane default; this decision either ratifies or moves them.

## Recommended default (override freely)

Windowed accuracy over streaks (phase 2 = "N correct with 1-miss tolerance"), bar ≈ 85%, teacher-adjustable via the CTX-14 seam later. Rationale in `docs/AUDIT-2026-07.md` §4B.

## Next action

Discuss in a session with the audit's §4B table on screen; record the outcome as a decision record; feed the chosen parameters into FIX-02 (if not yet run) or a follow-up tune.
