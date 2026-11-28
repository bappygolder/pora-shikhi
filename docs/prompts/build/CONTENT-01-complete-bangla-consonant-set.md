# CONTENT-01 — Complete Bangla consonant set

> **2026-09-05 scope review:** Full-alphabet completeness is not a launch gate. CTX-17 supports needed target glyphs without requiring this optional dataset expansion. No implementation was executed by this status reconciliation.


**Status**: ⏸ Deferred
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=7 client=8 dollar=3 ease=4 urgency=3
**Automation**: T3
**Mentions**: 0 (last: —)

## What this context window does

The dataset stops at হ — 7 standard Bangla letters/signs are missing: **ড়, ঢ়, য়, ৎ, ং, ঃ, ঁ** (audit `docs/AUDIT-2026-07.md` §6). For an adult-literacy app this is a curriculum gap: learners "finish" the consonants without ever seeing letters common in everyday words (বড়, পড়া, হয়, হঠাৎ, বাংলা…). Add the missing cards with correct names/examples, extend or add a preset group so they're reachable, and keep the preset partition invariant (every card in exactly one preset) that the audit verified.

## Prerequisites

- FIX-02 merged is *preferred* (so new letters enter a sane mastery economy) but not required.
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `fast` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Low
- Reason: structured data addition with a clear invariant; content must be verified by a Bangla speaker (Bappy) at smoke test.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

**Read these files first:**
- data/banglaLetters.ts (card shape, order numbering 1–63, preset slicing at the bottom)
- docs/AUDIT-2026-07.md (§6 — data findings: unique IDs, partition invariant)

---

## Task 1 — data/banglaLetters.ts (cards)

Append the 7 cards after হ with sequential `order` values: ড় (rôyô / ড়-এ শূন্য ড়), ঢ় (ঢ়-এ শূন্য ঢ়), য় (অন্তঃস্থ য়), ৎ (খণ্ড ত), ং (অনুস্বার), ঃ (বিসর্গ), ঁ (চন্দ্রবিন্দু). Follow the existing card field conventions exactly (id pattern consonant-NN or a new sign-NN group — match how the file distinguishes groups today). For each, include the same metadata fields the existing cards carry (name, sound/example if present).

---

## Task 2 — data/banglaLetters.ts (presets)

Extend PRACTICE_PRESETS so the new cards belong to exactly one preset: either widen the last consonant preset or add a "বিশেষ বর্ণ" (special letters) preset — pick whichever keeps preset sizes balanced (~8–12 cards). Preserve: unique IDs, unique sequential order, full partition with no overlaps/gaps.

---

## Task 3 — guard test

Add a small test (new file lib/data.test.ts, wired into the npm test script) asserting: all card IDs unique, orders unique and sequential, every LETTER_CARDS member appears in exactly one preset. This locks the invariant the audit verified manually.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green including the new data guard
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add data/banglaLetters.ts lib/data.test.ts package.json
   git commit -m "feat(content): complete Bangla consonant/sign set — ড় ঢ় য় ৎ ং ঃ ঁ (audit §6)"
5. Bump minor version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] All 7 letters present with correct glyphs (Bangla-literate review at smoke test): [PASS / FAIL]
- [ ] Partition guard test passes: [PASS / FAIL]
- [ ] Typecheck + tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** added the 7 missing Bangla letters (ড়, ঢ়, য়, ৎ, ং, ঃ, ঁ) so the alphabet is actually complete.
**Open:** http://localhost:8081 (`npm run web`)

1. **Path tab** — find the preset holding the new letters; open it and confirm all 7 appear with correct names.
2. Practice a couple — cards render correctly (no tofu/missing glyphs).

**It works if:** all 7 letters are visible, named correctly, and practicable.  ·  ~2 min. **Bappy must eyeball the Bangla.**

---

## What NOT to do

- Do NOT reorder or rename existing cards/IDs — stored user progress keys off them.
- Do NOT touch algorithm files.

## Next step

Open a new session and: Run `docs/prompts/ux/UX-01-help-info-overlay.md`
```
