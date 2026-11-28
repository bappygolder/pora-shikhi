# FIX-05 — Support tiny targeted decks safely

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-07-14
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=2 ease=4 urgency=4
**Automation**: T2
**Touches**: components/path/CustomPresetCreator.tsx, lib/learning.ts, lib/learning.test.ts, lib/wordInput.ts, lib/wordInput.test.ts
**Mentions**: 0 (last: —)

## What this context window does

Make one- and two-card targeted goals first-class and handle empty or duplicate input safely. This replaces the old prompt's incompatible minimum-three-card rule.

## Prerequisites

- [FIX-03](../fixes/FIX-03-session-cap-rework-soft-daily-stop.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: The small-deck and input rules are concrete and bounded.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `components/path/CustomPresetCreator.tsx`
- `lib/learning.ts`
- `lib/learning.test.ts`
- `lib/wordInput.ts`
- `lib/wordInput.test.ts`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Allow saving and practising a nonempty path containing 1 or 2 unique cards. Reject only zero usable cards with a clear Bangla explanation. Never add unrelated filler letters to reach a minimum.
2. One card may repeat, but each presentation has a visible transition and distinct token; it follows FIX-03 recommendations with supervisor continuation. For two cards, A/B alternation is legitimate when they are the only eligible items. Do not use a three-card variety assertion in this case.
3. Empty/all-filtered/all-temporarily-paused paths show an explicit state with edit/continue/end as appropriate. Do not index an absent card or loop while looking for a nonexistent alternative.
4. Normalize comparison keys using NFC, trim Unicode whitespace, ignore invisible-only entries, and deduplicate repeated manual word entries in first-occurrence order. Preserve meaningful internal joiners. Continue accepting comma input; accept newline and danda boundaries for this legacy manual-word field. Preserve separate words/cards rather than reinterpreting saved legacy phrases.
5. Cover creator save and unsaved Practice validation identically. CTX-17 later adds a separate full target-text parser that preserves sentence punctuation; do not use this delimiter parser to replace the original target text.
6. Stable existing IDs/progress remain unchanged; duplicate normalized entries in a new import reuse a single card, while display context can be retained separately.

## Verification checklist

- [ ] Save/practice/reload 1-card and 2-card paths; pause/override/end work with no filler cards.
- [ ] Empty, whitespace, punctuation-only, joiner-only, repeated word, NFC-equivalent variants, and mixed line/comma input produce declared results.
- [ ] Meaningful internal ZWJ/ZWNJ sequences survive; all existing paths still migrate.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Make one- and two-card targeted goals first-class and handle empty or duplicate input safely. This replaces the old prompt's incompatible minimum-three-card rule.
1. Create a path with only ৩ and practise it; take a break and continue without adding another item.
2. Create a two-word path, then try blank input; the two-word path works and blank input explains what is missing.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-fix-05-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/fixes/FIX-04-reward-loop-monotonic-progress-and-reachable-milestones.md`
