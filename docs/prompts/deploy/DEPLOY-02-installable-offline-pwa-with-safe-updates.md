# DEPLOY-02 — Installable offline PWA with safe updates

**Status**: ⏳ Pending
**Author tool**: Codex (gpt-6)
**Created**: 2026-09-05
**Last updated**: 2026-09-05
**Completed**: —
**Ran by**: —
**Usefulness**: me=9 client=9 dollar=2 ease=3 urgency=4
**Automation**: manual
**Touches**: app.json, vercel.json, package.json, index.ts, App.tsx, assets/icon.png, assets/favicon.png
**Mentions**: 0 (last: —)

## What this context window does

Package the existing anonymous reading app as an installable PWA that can reopen and practise offline after caching, with safe updates and honest save status.

## Prerequisites

- [UX-01](../ux/UX-01-help-info-overlay.md) implemented and verified on the current checkout.
- [FIX-13](../fixes/FIX-13-recover-local-progress-and-resume-safely.md) implemented and verified on the current checkout.
- Read [PRODUCT-LOGIC.md](../../PRODUCT-LOGIC.md) and [PROMPT-GUIDE.md](../../PROMPT-GUIDE.md). The 2026-09-05 owner scope overrides historical audit recommendations.
- Inspect git status and current source, not just the last five commits. Do not overwrite pre-existing user changes.

## Working directory

/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training

## Recommended Model
- Tier: high-capability
- Complexity: High
- Reason: Caching, installability, exported resources, and persistence-safe updates are a high-impact cross-browser boundary.
- Codex model: gpt-5.6-sol
- Effort: High
- Change lane: Branch (codex/ prefix); prompt-first within the branch.

## Read and inspect

- `app.json`
- `vercel.json`
- `package.json`
- `index.ts`
- `App.tsx`
- `assets/icon.png`
- `assets/favicon.png`
- New helpers/tests may be added alongside their owning module. Record exact new paths in the completion evidence; keep extraction scoped to this outcome.

## Required outcomes
- Inspect Expo's current official PWA instructions and the actual single-page Metro export. Add an HTML-linked web manifest with correct name, start URL, scope, standalone display, theme/background colours, and usable 192/512 icons. Native app.json metadata alone is not the web manifest.
- Add a production service-worker/caching build step for the exported app shell and essential local assets/content. Verify generated HTML/JS/font/image paths, not just configuration source. All core target parsing/practice/storage/check flows work without a network after initial cache.
- Cache only this app's necessary assets; do not intercept unrelated origins. Version caches and remove obsolete assets after a safe activation. A missing asset or interrupted first cache should produce an honest recoverable state, not a false "offline ready".
- Prompt for an available app update at an idle/break boundary. Do not force reload mid-session or call skipWaiting plus reload indiscriminately. Save/flush pending state before an accepted update; on save failure keep the current app and offer retry/export.
- Keep service worker, manifest, and version metadata cache headers suitable for updates; immutable hashed assets can be long-cached. Ensure Vercel's SPA fallback does not return HTML for a missing sw.js/manifest/asset. No blanket rewrite masking resource errors.
- Add concise Android install and iPhone Add to Home Screen guidance only when relevant; hiding an unsupported browser install button is acceptable. No push notification permission or account prompt.
- Runtime offline indicator and FIX-13 save warnings must remain distinct: offline is expected; failed local saving is a different problem.
- Avoid registering the production service worker against the normal development server, where stale caches conceal source changes. Document how to remove test registrations.
- Verify production export on localhost or an authorized HTTPS preview. Publishing to the live domain is a separate deployment action; do not claim production rollout from a local export.

## Required matrix
Fresh online cache → standalone launch → airplane/offline reload → create/edit/practise → close/reopen → goal check → update from build A to build B → progress still present. Inspect manifest and service-worker control in Chromium; also check Safari/home-screen on a physical iPhone when available. Record exact browser/OS versions. Desktop emulation does not establish iOS installation behaviour.

## Verification checklist

- [ ] npm run build:web emits manifest, icons, worker, and referenced assets; links and resource content types are valid.
- [ ] Offline cold reopen after caching supports all core actions and persistent progress; no remote dependency is required for target parsing.
- [ ] Update while active waits for supervisor/idle boundary; accepting later preserves state; failed cache/update can recover.
- [ ] Android and iOS physical-device results are recorded separately; unavailable hardware remains an explicit release check.
- [ ] Follow the shared execution checks in PROMPT-GUIDE.md; record actual results and unresolved limits.
- [ ] Preserve no-login use and existing progress. No source schema reset disguised as a migration.
- [ ] Execute the smoke test below; do not mark Done from authored test instructions alone.

## Smoke test

**We just:** Package the existing anonymous reading app as an installable PWA that can reopen and practise offline after caching, with safe updates and honest save status.
1. Install/open the exported app, load it once, switch offline, close and reopen it, then practise and check the target.
2. Serve an updated test build; continue the current session, accept the update at a break, and confirm progress remains.
**Works if:** all described outcomes occur and the verification checklist passes. Use test-clock/fixture controls for long timing cases, and distinguish those from a physical-device observation.

## Completion

Use the canonical prompt lifecycle: Pending → In Progress → verified Done; stamp Completed/Ran by only when earned and refresh PROMPT-INDEX. Follow PROMPT-GUIDE.md for scoped commits, version/build reporting, and browser evidence. Authoring this file does not execute it. Record implementation evidence in `docs/audits/bornomala-deploy-02-verification.md`.

## Scope boundaries

No required login, backend, writing curriculum, full-alphabet gate, unrelated visual redesign, or broad dependency upgrade. Preserve valid tiny paths. If a newly found broken issue is within this prompt's owned flow, fix and test it; otherwise capture a scored prerequisite/follow-up with evidence and do not claim the dependent flow is complete.

## Next step

Open a new session and: Run `docs/prompts/admin/ADMIN-02-document-core-logic.md`
