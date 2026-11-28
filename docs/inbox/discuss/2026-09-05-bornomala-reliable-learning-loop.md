# Restore a varied, correctly graded reading session

**Created**: 2026-09-05
**Status**: Captured — awaiting prompt expansion
**Source**: Bappy's 2026-09-05 product clarification and current source audit
**Usefulness**: me=10 client=10 dollar=2 ease=3 urgency=5
**Total**: 30 (highest-value outcome in this group; not an additional prompt score)

## Problem and intent

The owner stopped development because characters got stuck in loops. FIX-01 only fixed the starting set. Display/queue desynchronization, custom preset selection, input races, and scheduler starvation need separate coverage.

## Required outcome

A chosen item is actually displayed and graded; eligible target cards get opportunities even when the learner struggles. Regression tests reproduce the original symptom.

## Proposed prompt coverage

- [FIX-11: Restore trustworthy verification baseline](../../prompts/fixes/FIX-11-restore-trustworthy-verification-baseline.md)
- [FIX-09: Single source of truth for the displayed card](../../prompts/fixes/FIX-09-single-source-of-truth-for-the-displayed.md)
- [FIX-06: Custom preset lifecycle practice selection and persistence](../../prompts/fixes/FIX-06-custom-preset-lifecycle-practice-selection-and-persistence.md)
- [FIX-10: Grade input hardening keyboard overlays and double taps](../../prompts/fixes/FIX-10-grade-input-hardening-keyboard-overlays-and-double.md)
- [FIX-12: Prevent starvation and repeated learning loops](../../prompts/fixes/FIX-12-prevent-starvation-and-repeated-learning-loops.md)

## Constraints

Follow [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md): targeted assisted reading, adults first and young people supported, no required login, no writing curriculum, no full-alphabet gate. This capture is not evidence that implementation has shipped.

