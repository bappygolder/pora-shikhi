# Bornomala / PoraShikhi — Project State

_Last updated: 2026-07-14 09:00 GMT+6 · Full project audit completed; fix wave queued as prompts; Dev OS re-wired_

---

## What This Is

**PoraShikhi** (repo folder "bornomala") — a mobile-first Bangla adult-literacy flashcard app: letters, sounds, and practical reading fast. Local-only (AsyncStorage), no accounts yet. At v1.15.0; untouched between 2026-05-12 and the 2026-07-14 audit.

**Stack**: Expo SDK 54, React Native 0.81, TypeScript, react-native-web (Metro, port 8081)
**Phase**: Post-audit stabilization — the teaching loop is mechanically healthy but pedagogically broken; a ranked FIX wave is queued

---

## Active Work

- **2026-07-14 full audit shipped** → `docs/AUDIT-2026-07.md` (read this first — it is the map of everything wrong and why)
- Fix wave authored as prompts (FIX-01…FIX-08, CONTENT-01, ADMIN-04) → ranked in `docs/PROMPT-INDEX.md`
- Nothing is currently being implemented — implementation intentionally deferred to separate agent sessions per prompt

---

## Next Steps

1. Run `docs/prompts/fixes/FIX-01-variety-regression-guard-and-starting-set-fix.md` — reinstates the lost DIAG-01 fix ("stuck on 2 letters") with a permanent guard test
2. Run FIX-09 (single source of truth for the displayed card — the deepest "same card forever" cause) → then FIX-06 (practice-from-creator / persistence)
3. Then FIX-02 (mastery economics) → FIX-03 (session caps) → FIX-04 (reward loop) → FIX-10 (input hardening); full chain in `docs/PROMPT-INDEX.md`
4. Decide the mastery-model pedagogy question → `docs/inbox/decide/2026-07-14-bornomala-mastery-model-pedagogy.md` (parameterizes FIX-02)

---

## Open Blockers

- [ ] Mastery-model decision (Bappy's pedagogy call) — FIX-02 ships a recommended default, but the decision stub should be ratified
- [ ] Bangla content review of CONTENT-01's 7 new letters needs Bappy's eyes at smoke test

---

## Recent Decisions

| Date | Decision | Why |
|------|----------|-----|
| 2026-07-14 | Audit-first, implement-later: all fixes authored as prompts, none implemented in the audit session | Separate agents implement with fresh context; audit stays reviewable |
| 2026-07-14 | Dev OS re-wired to `~/.claude/golder-dev-os/` (v1.27.0) | All three tool files pointed at the dead `~/.claude/shared/` path |
| 2026-07-14 | Variety guard test must exist before ANY lib/learning.ts change | The DIAG-01 fix was silently lost once in the 2026-05-11 rewrite |
| 2026-05-06 | Firebase (Auth + Firestore) over Supabase for future accounts | CTX-09; branch was deleted, work not merged |

---

<!-- now:end -->

## Session Log

_Most recent first. Max 10 entries._

| Date | Summary |
|------|---------|
| 2026-12-20 | Reviewed older Dev OS releases through v1.96.0 and bounded session startup reads. |
| 2026-07-14 | Full audit: algorithm mathematically broken for real learners; 10 prompts + 4 stubs + report shipped |
| 2026-05-12 | v1.14–v1.15: daily session caps, "Done for today", milestone celebrations, drag rewrite (RNGH pan grid) |
| 2026-05-11 | v1.11–v1.13: Memory Spaces algorithm rewrite, practice mode, custom path editing, path view switcher |
| 2026-05-10 | DIAG-01 completed (variety fix — later lost in the rewrite); CTX-09 Firebase scaffold on branch (abandoned) |
| 2026-05-06 | v2 algorithm chain (CTX-05…07) + reviews; rebrand groundwork; Firebase decision |
| 2026-05-04 | Project bootstrap, MVP flashcard trainer, first real teaching session journal |
