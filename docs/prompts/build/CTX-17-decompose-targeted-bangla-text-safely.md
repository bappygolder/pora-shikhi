# CTX-17 — Decompose targeted Bangla text safely

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=10 client=10 dollar=2 ease=2 urgency=4
**Automation**: manual
**Touches**: lib/wordInput.ts, lib/wordInput.test.ts, data/banglaLetters.ts, components/path/CustomPresetCreator.tsx
**Mentions**: 0 (last: —)

## What this context window does

Provide a deterministic local parser that derives reviewable teaching items from chosen Bangla words, sentences, and numbers without requiring full-alphabet content.

## Prerequisites

- [FIX-05](../fixes/FIX-05-small-preset-guardrails-and-tiny-deck-handling.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Bangla orthography, Unicode identity, teaching units, and cross-browser behaviour need careful design.
- Codex model: gpt-5.6-sol
- Effort: Extra High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `lib/wordInput.ts`
- `lib/wordInput.test.ts`
- `data/banglaLetters.ts`
- `components/path/CustomPresetCreator.tsx`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Add a pure parser in lib/targetText.ts with fixture tests in lib/targetText.test.ts. Preserve originalText verbatim; create separate NFC-normalized comparison keys, ordered word/number tokens, component candidates, source-token references, and structured warnings. Do not replace the legacy comma-word parser.
- Define and export the result types for CTX-18 before integration. Each candidate needs a stable normalized key, teaching kind (letter, vowel mark, contextual cluster, word, number), exact underlying text, and display context/reference. Keep this separate from a persisted card ID until integration chooses it.
- Tokenize whitespace/punctuation without turning punctuation into drill cards. Keep full numeric runs as reading targets (e.g. ১২), with constituent digits as component candidates. Support Bangla and ASCII digits; preserve their original script and do not transliterate automatically. Mixed unsupported scripts are retained in original text with warnings, not silently dropped.
- Derive individual Bangla letters and dependent vowel marks, but retain base+mark clusters for contextual reading. Treat virama and internal joiners as structure, not standalone invisible cards. Retain conjunct clusters as readable candidates; their constituent consonants may also be suggested, with original context retained. Never use split('') or a bare Array.from list as the entire teaching model.
- A dependent vowel mark is stored as its actual mark; its preview uses a dotted circle or a source base+mark context. Presentation decoration must not become the identity. Do not teach canonical decomposition of a precomposed vowel sign as unrelated marks. Handle nukta variants and canonical equivalence explicitly.
- Deduplicate by normalized text + teaching kind within a target, preserving first source occurrence and references. Original word order/repeats remain intact for the goal check.
- Use browser-independent Unicode handling with a tested fallback if Intl.Segmenter is used; segmentation alone is not a teaching parser. No generative AI, speech service, network, or new heavyweight linguistics dependency is required.
- Bound input at 500 Unicode code points and at most 100 generated unique candidates for this initial short-target feature. Return a reviewable length/complexity error without silently truncating or destroying the user's input.

## Required fixtures
- শনিবার: preserve the word; identify শ, ন, ব, র and ি, া components, with contextual নি and বা candidates.
- রবিবার and সোমবার: derive stable words and components; repeated letters/marks deduplicate while source context remains.
- সোমবার ৩ দিন: retain the original string and three word/number tokens; ৩ is a number target/digit, and দি retains its vowel context.
- ১২ দিন and 12 দিন: both numeral runs remain whole targets; constituent digits retain their own scripts.
- কি versus কী stay distinct; no vowel mark appears as an invisible bare preview.
- ক্ষ, ক্র, র্ক, and conjuncts containing ZWJ/ZWNJ: preserve readable cluster context and never create a virama/joiner-only teaching card.
- Canonically equivalent spellings of ড়/ঢ়/য় compare consistently without changing originalText.
- Repeated whitespace, commas, danda, newlines, punctuation-only, blank, invisible-only, emoji/Latin mix, and over-limit input return explicit, noncrashing results.

## Content review
Write the expected fixture output and explain its orthographic rules in docs/TARGET-TEXT.md. A Bangla-literate supervisor review is required for the emitted teaching units before release; tests prove the contract, not pronunciation correctness. Leave no unreviewed "perfect Bengali parser" claim.

## Verification checklist

- [ ] Fixture outputs are explicit snapshots/assertions of text, type, source mapping, order, and dedup; they execute under npm test.
- [ ] No code-unit fragments, naked structural joiners, duplicate normalized candidates, destructive punctuation normalization, or silent truncation.
- [ ] Parser works offline and preserves original target exactly; original-text-only unsupported content has an editable warning state.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Provide a deterministic local parser that derives reviewable teaching items from chosen Bangla words, sentences, and numbers without requiring full-alphabet content.
1. Run the fixture preview for শনিবার, রবিবার, সোমবার and সোমবার ৩ দিন; inspect words, digits, letters, marks, and source context.
2. Review a conjunct and an isolated vowel mark; structural marks are not offered as meaningless standalone cards.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-ctx-17-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/build/CTX-18-quick-text-to-custom-reading-path.md`
