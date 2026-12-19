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

<!-- Golder Dev OS v1.96.0 · shared instructions -->
Use `~/.claude/golder-dev-os/BOOT-TRIAGE.md` for the shortest read path. If the framework is absent, use this project's local rules, checks and evidence. Keep private data local. Report which checks or delivery steps you could not verify.

---

## QUICK ORIENTATION

Read only the current section of `docs/PROJECT-STATE.md` through `<!-- now:end -->` (first 8 KiB if unmarked). Verify the branch and working tree before changes. Consult history only when the task needs it.

If state is missing, follow the framework's `skills/project-state/SKILL.md` when available. For other missing skills, use `SKILLS-ROUTING.md`. For saved prompts use `scripts/prompt-run.sh` read-only first, then follow `PROMPT-SYSTEM.md`. Never infer that a hook ran.

Refresh current state and the session log at the work boundary. Include the state update with the work where practical. A state-only commit needs no further state update.

---

## WHAT THIS PROJECT IS

**Bornomala** — a mobile-first Bangla adult literacy app for learning letters, sounds, and practical reading fast.

**Owner**: Bappy Golder  
**Stack**: Expo React Native + TypeScript.
**`PROJECT_SLUG`**: `bornomala` ← used as the filename prefix for every plan, temp, and project-scoped file (see `~/.claude/golder-dev-os/NAMING-CONVENTIONS.md`).

---

## MODEL RECOMMENDATIONS

Use the live `~/.claude/golder-dev-os/MODEL-GUIDE.md` when available. The table is a fallback for this tool. Apply `TOKEN-BUDGET.md` phase routing first. Use only supported controls and record the actual model.

| Task | Model | Model ID |
|---|---|---|
| Architecture / audits / plans | Fable 5.2 | `claude-fable-5-2` |
| Heavy execution, hard bugs | Opus 5.5 | `claude-opus-5-5` |
| Everyday work (default) | Sonnet 5.5 | `claude-sonnet-5-5` |
| Small edits, quick lookups | Haiku 5.5 | `claude-haiku-5-5` |

---

## SHARED FRAMEWORK

The private operator data layer lives at `<DATA-ROOT>`. Resolve it with `~/.claude/golder-dev-os/data/` or run `bash ~/.claude/golder-dev-os/scripts/lib/devos-roots.sh --data-root`. Keep private data out of project files.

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
| `<DATA-ROOT>/PRIORITY-INDEX.md` | To find the current top-20 items across the OS |
| `~/.claude/golder-dev-os/DOC-MAINTENANCE.md` | When a build step completes or a doc looks stale |

---

## Deploy

**Host**:
**Auto-deploys**:
**Live URL**:
**Deploy-gate**: blocked

Hosting is unverified. Leave unattended deployment blocked until the production settings are confirmed.

---

## Quick Wins

- **Quick-wins**: `on` — offer at most one small user benefit at completion, never mid-task. Follow `QUICK-WINS-SYSTEM.md`.

For a business quick win, name who pays and how it affects conversion, retention, price or cost. See `<DATA-ROOT>/brain/profitability.md`.

---

## Session Naming

- **Session-naming**: `on` — start prompt runs with `<ID>: <short title>`. Rename only this session when supported. Otherwise print the title in the run banner. Never invent IDs.

---

## Parallel Work

- **Track-sweep**: `report` — at close use `scripts/track-sweep.sh` from Dev OS in report mode. Preserve other sessions and unmerged work.

---

## Close Verdict

- **Close-verdict**: `on` — at completion give the next eligible step and state whether checks and delivery succeeded. Follow `COMMUNICATION-GUIDE.md` rule 18.

---

## Batch Run

- **Mode**: `normal`
- **Ship**: `hold`
- **Smoke walk**: `walk`

Follow `BATCH-RUN-SYSTEM.md` for approved batches. Keep production changes for review.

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
