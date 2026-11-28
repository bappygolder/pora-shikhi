# Keep AI context accurate and verify the whole flow

**Created**: 2026-09-05
**Status**: Captured — awaiting prompt expansion
**Source**: Bappy's 2026-09-05 product clarification and current source audit
**Usefulness**: me=9 client=10 dollar=2 ease=3 urgency=5
**Total**: 29 (highest-value outcome in this group; not an additional prompt score)

## Problem and intent

The old docs and prompt statuses describe different product and algorithm generations. Unit tests pass but the current local typecheck includes a broken scratch simulation.

## Required outcome

Source-backed docs and a repeatable end-to-end matrix cover no-login entry, small custom goals, loops, breaks, reload, and offline operation. Phone and learner observations are labelled separately from simulations.

## Proposed prompt coverage

- [ADMIN-02: Document current targeted reading implementation](../../prompts/admin/ADMIN-02-document-core-logic.md)
- [CTX-20: Verify the complete targeted reading journey](../../prompts/build/CTX-20-verify-complete-targeted-reading-journey.md)

## Constraints

Follow [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md): targeted assisted reading, adults first and young people supported, no required login, no writing curriculum, no full-alphabet gate. This capture is not evidence that implementation has shipped.

