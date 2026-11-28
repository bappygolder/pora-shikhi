# CTX-18 — Quick text to custom reading path

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=10 dollar=2 ease=3 urgency=4
**Automation**: T2
**Touches**: components/path/CustomPresetCreator.tsx, components/path/CustomPath.tsx, App.tsx, data/banglaLetters.ts, lib/targetText.ts
**Mentions**: 0 (last: —)

## What this context window does

Let a supervisor paste a short target, review its breakdown, and immediately practise or save a focused custom reading path without login.

## Prerequisites

- [CTX-17](../build/CTX-17-decompose-targeted-bangla-text-safely.md) implemented and verified on the current checkout.
- [FIX-04](../fixes/FIX-04-reward-loop-monotonic-progress-and-reachable-milestones.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: default
- Complexity: Medium
- Reason: The parser and session contracts are established; this is a specified integration into the existing creator.
- Codex model: gpt-5.6-terra
- Effort: High
- Change lane: Prompt-first.

## Read and inspect

- `components/path/CustomPresetCreator.tsx`
- `components/path/CustomPath.tsx`
- `App.tsx`
- `data/banglaLetters.ts`
- `lib/targetText.ts`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Implementation
1. Add a labelled target-text entry mode to the existing custom creator, preserving the current manual-word/letter workflow for old paths. Consume CTX-17's exported result types; original target input remains editable when parsing fails.
2. Show a compact preview with original text, word/number targets, and letters/vowel marks/contextual clusters. Default to components and target words/numbers selected; allow toggling/reordering within the generated limit. Clearly distinguish teaching kind when the same glyph occurs in multiple roles.
3. Warn and allow correction/removal of unsupported content; do not silently accept an empty candidate list. A one-item target is valid. No alphabet-unlock check. The supervisor can choose a particular item first.
4. Extend CustomPreset with backward-compatible optional target metadata: original text, normalized source fingerprint/revision, parser version, selected candidate references, and saved card identities. Store new candidate teaching metadata additively rather than coercing clusters into incorrect existing groups. Existing legacy paths remain playable without target metadata.
5. Give generated cards deterministic stable identities by normalized text + teaching kind within the chosen identity namespace; decoration/source-context changes do not reset learning. Preserve old manual card IDs. Do not merge a word and a letter's progress merely because their glyphs match.
6. Practice uses FIX-06's explicit draft ownership and FIX-09's shared selection path. Save retains the target and selected order; edit reuses unchanged identities and reconciles changed active membership. Changing original target creates a new goal revision for CTX-19, not inherited success.
7. Keep the main flow to enter → review → Practice; naming is optional for a draft, and Save can suggest a short label from the target. Retain the draft on a save failure and give a useful retry action.

## Verification checklist

- [ ] Enter target → preview → one-item selection → unsaved practice → save → reload → edit preserves expected content and identities.
- [ ] Legacy manual path loads unchanged; canonical-equivalent generated candidates do not duplicate learning records.
- [ ] Target edits change goal revision; cancelled edits and failed saves preserve original content and progress.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Let a supervisor paste a short target, review its breakdown, and immediately practise or save a focused custom reading path without login.
1. Paste সোমবার ৩ দিন, deselect an unneeded component, and tap Practice; the displayed items match the reviewed selection.
2. Save, reload, and edit the path; original text, choices, order, and unchanged-card progress remain.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-ctx-18-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/build/CTX-19-check-reading-of-the-chosen-text.md`
