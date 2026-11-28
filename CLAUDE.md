# CLAUDE.md — Bornomala

Read this file at the start of every session in this project directory.

---

## YOU ARE HERE

This is **Bornomala** running under the **Golder Dev OS** framework.

You are reading this because you are **Claude Code**. Other AI tools on this project read sibling files:

- `CLAUDE.md` → Claude Code (this file)
- `GEMINI.md` → Gemini CLI
- `AGENTS.md` → Codex / Copilot CLI

All three files point at the **same** framework at `~/.claude/golder-dev-os/`. Pick the one matching your tool; ignore the others. They are kept in sync by the `use-dev-os` skill — do not edit one without updating the others.

If you're new to this project: read `~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md` first, then come back to the sections below.

---

## WHAT THIS PROJECT IS

**Bornomala** — a mobile-first assistive app for quickly learning to read supervisor-selected Bangla text.

**Owner**: Bappy Golder  
**Stack**: Expo React Native + TypeScript.
**`PROJECT_SLUG`**: `bornomala` ← used as the filename prefix for every plan, temp, and project-scoped file (see `~/.claude/golder-dev-os/NAMING-CONVENTIONS.md`).

---

## PRODUCT BOUNDARY — READ BEFORE PLANNING OR BUILDING

Read `docs/PRODUCT-LOGIC.md`: the owner's 2026-09-05 scope supersedes older broad-literacy plans.

- Help adults first, and young people too, read the **specific text chosen by a supervisor** quickly.
- Fully usable **without login**; anonymous local progress is a requirement.
- No writing curriculum or requirement to finish all letters/numbers. One- and two-card paths are valid.
- Short supervised sessions recommend breaks; the supervisor can pause, resume, end, or override.
- Future custom paths decompose supplied Bangla text into reviewable letters, vowel marks, words, and numbers. Success is reading the original target.
- Owner reports improvement in an older learner's first pilot. Do not invent quantitative results.
- Use `docs/PROMPT-INDEX.md` for rank and `docs/plans/bornomala-targeted-reading-implementation-sequence.md` for dependency order. Pending means not implemented.

---

## MODEL RECOMMENDATIONS

See `~/.claude/golder-dev-os/MODEL-GUIDE.md` for the full table.

| Task | Model | Model ID |
|---|---|---|
| Architecture / audits / plans | Fable 5 | `claude-fable-5` |
| Heavy execution, hard bugs | Opus 4.8 | `claude-opus-4-8` |
| Feature implementation (default) | Sonnet 5 | `claude-sonnet-5` |
| Small edits, quick lookups | Haiku 4.5 | `claude-haiku-4-5-20251001` |

---

## SHARED FRAMEWORK

This project uses the shared AI collaboration system. Framework docs live at `~/.claude/golder-dev-os/` — read them when relevant, not every session.

**Project-specific prompts, plans, decisions, inbox items, scratch files, and docs all live inside this project.** The shared framework at `~/.claude/golder-dev-os/` is read-only from a project's perspective — never create project content there. Project content goes in:

```
<project>/
├── docs/
│   ├── plans/        ← project plans (filename: <slug>-<area>-<title>.md)
│   ├── prompts/      ← CTX, UX, FIX, etc. (see PROMPT-SYSTEM.md)
│   ├── decisions/    ← decision records
│   └── inbox/        ← discuss / decide / do
└── temp/             ← scratch, debug traces, throwaways (gitignored)
```

| Doc | When to read |
|---|---|
| `~/.claude/golder-dev-os/COMMUNICATION-GUIDE.md` | Start of any build session |
| `~/.claude/golder-dev-os/NAMING-CONVENTIONS.md` | Before naming any new file |
| `~/.claude/golder-dev-os/CONTENT-ROUTING.md` | Before creating any file (decides where it goes) |
| `~/.claude/golder-dev-os/BOARD-SYSTEM.md` | Before any board or role session |
| `~/.claude/golder-dev-os/ROLES-SYSTEM.md` | When adding or invoking a role |
| `~/.claude/golder-dev-os/PROMPT-SYSTEM.md` | Before creating or running a prompt |
| `~/.claude/golder-dev-os/PRIORITY-SYSTEM.md` | Before ranking or choosing what to work on |
| `~/.claude/golder-dev-os/PRIORITY-INDEX.md` | To find the current top-20 items across the OS |
| `~/.claude/golder-dev-os/DOC-MAINTENANCE.md` | When a build step completes or a doc looks stale |

---

## AVAILABLE ROLES

<!-- Add roles as they are set up for this project -->

| Role | Trigger phrase | Skill file |
|---|---|---|
| GM | "open gm" | `~/.claude/skills/bornomala-gm/SKILL.md` |

---

## Dev Server

| Setting | Value |
|---|---|
| Stack | Expo SDK 54 (Metro web) |
| Kill command | `pkill -f "expo start" \|\| true` |
| Start command | `npm run web` |
| Port | `8081` (Metro web default — corrected from the old webpack `19006`; confirm on your next interactive `npm run web`) |
| URL | [http://localhost:8081](http://localhost:8081) |
| Version source | `package.json` + `app.json` (both must match — same as version-bump rule) |
| Auto-refresh | `on` — the mandatory **report** (version + clickable URL + smoke test after every visible change) applies. **The deterministic Stop-hook auto-restart is intentionally NOT wired for this project** (no `.devserver`): `expo start` is an interactive dev server that does not bind a port headlessly, so the hook would kill your running server and relaunch one that never comes up. Restart Expo manually; the report is what's enforced here. |

---

## PROJECT SKILLS

These skills apply to every session in this project. Load them when the trigger applies.

| Skill | Trigger | File |
|---|---|---|
| `bornomala-version-bump` | Before every commit containing a feature, fix, or visible change | `~/.claude/skills/bornomala-version-bump/SKILL.md` |
| `dev-server-refresh` | After completing any feature, fix, or visible change | `~/.claude/skills/dev-server-refresh/SKILL.md` |

---

## KEY DOCS

| Doc | When to read |
|---|---|
| `docs/ARCHITECTURE.md` | Before adding any new component or route |
| `docs/SCHEMA.md` | Before touching database queries |
| `docs/ROADMAP.md` | To check scope |

---

## BUILD CONTEXT WINDOWS

<!-- Add CTX prompts as the project develops -->

| CTX | File | Scope | Status |
|---|---|---|---|
| 01 | `docs/prompts/CTX-01-bootstrap.md` | Scaffold + first flashcard MVP | ✅ |

---

## CONVENTIONS

### File naming
- Components: PascalCase (`MyComponent.tsx`)
- Hooks: camelCase with `use` prefix (`useMyData.ts`)
- Stores: camelCase with `Store` suffix (`myStore.ts`)

### State management
- Server/async data → TanStack Query
- Draft form state → Zustand
- Don't use useState for data that Query or Zustand should own

### Mutations
- Always implement optimistic updates
- Always handle the error case (rollback + toast)

---

## WHAT NOT TO BUILD IN THIS PHASE

<!-- List anything explicitly deferred or out of scope -->

- Audio pronunciation — deferred beyond MVP
- Letter tracing — deferred beyond MVP
- Accounts/cloud sync — deferred beyond MVP
- Unsure/skip grading — deferred beyond MVP
