# Install and reopen the reading app offline

**Created**: 2026-09-05
**Status**: Captured — awaiting prompt expansion
**Source**: Bappy's 2026-09-05 product clarification and current source audit
**Usefulness**: me=9 client=9 dollar=2 ease=3 urgency=4
**Total**: 27 (highest-value outcome in this group; not an additional prompt score)

## Problem and intent

Owner explicitly accepts PWA direction. Repo presently has no manifest/service-worker implementation. Local storage alone does not provide offline startup.

## Required outcome

After an online load, a tested installed app reopens in airplane mode, permits practice and saves, and updates without interrupting an active lesson or losing data.

## Proposed prompt coverage

- [DEPLOY-02: Installable offline PWA with safe updates](../../prompts/deploy/DEPLOY-02-installable-offline-pwa-with-safe-updates.md)

## Constraints

Follow [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md): targeted assisted reading, adults first and young people supported, no required login, no writing curriculum, no full-alphabet gate. This capture is not evidence that implementation has shipped.

