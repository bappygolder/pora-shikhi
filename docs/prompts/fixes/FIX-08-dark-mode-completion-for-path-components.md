# FIX-08 — Dark mode completion for path components

**Status**: ⏳ Pending
**Author tool**: Claude Code (claude-fable-5)
**Created**: 2026-07-14
**Last updated**: 2026-07-14
**Completed**: —
**Ran by**: —
**Usefulness**: me=5 client=5 dollar=1 ease=4 urgency=2
**Automation**: T2
**Mentions**: 0 (last: —)

## What this context window does

Five of the six path components hardcode the light palette (`#f5f0e8`, `#faf7f0`, `#111827`, …) while the app ships a complete dark token set in `lib/theme.tsx` — so dark-mode users get blinding light surfaces on the path tab and both modals (audit `docs/AUDIT-2026-07.md` §6). Convert `CustomPresetCreator.tsx`, `CustomPath.tsx`, `FlatPath.tsx`, `PathSwitcher.tsx`, `PresetDetailModal.tsx` to `useTheme()` tokens, using the already-compliant `PresetPath.tsx` as the pattern.

## Prerequisites

- FIX-06 and FIX-07 merged (same files; run this after to avoid conflicts).
- Verify with: `git log --oneline -5`

## Working directory

`/Users/bappygolder/Desktop/Desktop - MacBook Pro/Projects/_1. Co-Work Projects/04_bornomala-bangla-alphabet-training`

## Recommended Model
- Tier: `fast` — see `MODEL-GUIDE.md` for the vendor mapping
- Complexity: Low
- Reason: mechanical token substitution with an existing in-repo pattern to copy.

---

## Prompt to paste

```
## Before starting

git pull origin main
git log --oneline -5

**Read these files first:**
- lib/theme.tsx (token names, both palettes; useTheme hook)
- components/path/PresetPath.tsx (the compliant pattern to copy)
- The five target components listed above

---

## Task — one component at a time

For each of CustomPresetCreator.tsx, CustomPath.tsx, FlatPath.tsx, PathSwitcher.tsx, PresetDetailModal.tsx: replace literal colors with theme tokens via useTheme(), matching PresetPath.tsx's approach. Map by role (surface/background/text/border/accent), not by hex similarity. No layout or behavior changes.

---

## After all tasks

1. `npx tsc --noEmit` — zero errors
2. `npm test` — all green
3. Do NOT touch this prompt's own Status/Completed fields.
4. git add components/path/
   git commit -m "fix(theme): dark-mode tokens across all path components (audit §6)"
5. Bump patch version, push, report: smoke test first, then next step

---

## Verification checklist

- [ ] Zero literal hex colors remain in the five components (grep proves it): [PASS / FAIL]
- [ ] Light mode looks unchanged (spot-check): [PASS / FAIL]
- [ ] Typecheck + tests green: [PASS / FAIL]
- [ ] Smoke test executed: [PASS / FAIL]

---

## Smoke test

**We just:** made the path tab and its modals respect dark mode.
**Open:** http://localhost:8081 (`npm run web`)

1. Toggle dark mode in the app, open the path tab, the preset detail modal, and the preset creator.

**It works if:** every path surface is dark — no blinding light panels.  ·  ~2 min.

---

## What NOT to do

- Do NOT restyle or change any layout — token substitution only.
- Do NOT touch theme.tsx token values.

## Next step

Open a new session and: Run `docs/prompts/build/CONTENT-01-complete-bangla-consonant-set.md`
```
