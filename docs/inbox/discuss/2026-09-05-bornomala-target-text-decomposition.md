# Break chosen Bangla text into teachable cards

**Created**: 2026-09-05
**Status**: Captured — awaiting prompt expansion
**Source**: Bappy's 2026-09-05 product clarification and current source audit
**Usefulness**: me=10 client=10 dollar=2 ease=3 urgency=4
**Total**: 29 (highest-value outcome in this group; not an additional prompt score)

## Problem and intent

The supervisor enters days such as শনিবার, রবিবার, সোমবার or a short practical schedule. Teach only its letters, vowel marks, words, and numbers. Existing parseWordInput only splits commas.

## Required outcome

Quick input preserves original text and shows a reviewable decomposition. Context keeps vowel marks and conjuncts readable; no network service or alphabet-completion prerequisite.

## Proposed prompt coverage

- [CTX-17: Decompose targeted Bangla text safely](../../prompts/build/CTX-17-decompose-targeted-bangla-text-safely.md)
- [CTX-18: Quick text to custom reading path](../../prompts/build/CTX-18-quick-text-to-custom-reading-path.md)

## Constraints

Follow [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md): targeted assisted reading, adults first and young people supported, no required login, no writing curriculum, no full-alphabet gate. This capture is not evidence that implementation has shipped.

