# The Xavi + Iniesta Prompt-Engineering Playbook

A reusable workflow specification for shipping real software with **two AI agents that never blur roles**: **Xavi** (a chat model that acts as Lead Software Architect) and **Iniesta** (a local terminal agent that acts as Executor). Four living Markdown files on disk replace chat history as the project's memory, and verification gates plus a 2-Strike Rule keep builds honest.

> [!TIP]
> ### Quick Start (60 Seconds)
> - **Start your own project:** click **Use this template** at the top of this repo (or **Fork**) to copy the skeleton into a fresh repository.
> - **Read the guide:** [Section 1](#1-how-the-xavi-gemini--iniesta-freebuff--claude-code-duo-works) through [Section 6](#6-seamless-recovery-if-any-chat-hits-limits-compacts-or-gets-deleted) explain the roles, the loop, the memory system, and recovery. Starting from an existing codebase instead? Read [Section 3](#3-brownfield-scout-mode-onboarding-an-existing-or-legacy-repository) first.
> - **Copy the files:** take the four blank starter files from [`templates/`](templates/) into `C:\Projects\<project-name>\`, or study the fully worked [`examples/localpulse/`](examples/localpulse/) sample first. Then paste a [starter prompt](#12-copy-pasteable-starter-prompts-for-any-brand-new-xavi-chat) into a brand-new Xavi chat — greenfield or brownfield.

**What is inside**

| Path | Purpose |
| --- | --- |
| `README.md` | The complete playbook (Sections 1–12). |
| `templates/` | Blank-slate `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md` ready for Pass 0. |
| `examples/localpulse/` | A complete, fictional worked example of the same four files. |
| `LICENSE` | MIT. |

> **Note on the sample project:** everything named `localpulse`, its ports, and its contents in Section 7 are illustrative mock examples only. Do not carry the sample project's domain or topic into a real build unless you explicitly want that project.

---

## 1. How the Xavi (Gemini) + Iniesta (Freebuff / Claude Code) Duo Works

Complex AI-assisted builds break down when a single model acts as architect, coder, tester, and project manager at once — context drifts, requirements are forgotten, and broken code gets patched over with guesses. This architecture splits responsibilities cleanly between two specialized roles that never blur.

### 1.1 Roles

**Xavi (Gemini — Lead Software Architect & Specifier)**

- Owns system design, threat modeling, TypeScript schemas, UI/UX flows, pass sequencing, and acceptance gates.
- Breaks every build into small, verifiable vertical slices using a **Rolling-Wave Roadmap** (Pre-Pass 0 → Pass 0 → Pass 1 → Pass 2 → …), where only the active pass is locked and future passes can be reordered, expanded, or pivoted at any pass boundary.
- Never runs terminal commands and never writes application code directly in chat. Instead, Xavi translates plain-English goals into unambiguous, copy-pasteable execution prompts for Iniesta, and audits Iniesta's verbatim terminal output before unlocking the next pass.

**Iniesta (Freebuff / Claude Code — Windows 11 Terminal Executor)**

- Operates directly inside the local Windows 11 repository (`C:\Projects\<project-name>`) via Git Bash and PowerShell.
- Creates folders and files, installs skills and dependencies, writes source code and tests, runs typecheck/lint/build/Playwright gates, and updates the project's four living Markdown files (`ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`) at the end of every pass.
- Reports **verbatim** terminal output back to Xavi — never paraphrasing pass/fail results.

**The User (Product Owner & Human-in-the-Loop)**

- Prompts Xavi with plain-English requirements and candidate skills.
- Copies Section 4 (**Prompt for Freebuff**) from Xavi into Iniesta, then pastes Iniesta's verbatim verification output back to Xavi.

### 1.2 End-to-End Execution Loop

```text
        [ You (Product Owner) ]
                 |
                 | 1. Plain-English goal + skill list
                 v
  [ Xavi (Architect — Chat) ] ---- reads ----> ARCHITECTHANDOFF.md + STATUS.md
                 |
                 | 2. Outputs 4-Section Spec (Prompt for Freebuff)
                 v
[ Iniesta (Executor — Terminal) ] ---- reads ----> HANDOFF.md + PRD.md
                 |
                 | 3. Writes code, runs test/build/lint gates, updates 4 .md files
                 v
     [ Verbatim Terminal Output ] ---- pasted back to Xavi ----> Unlocks Next Pass
```

### 1.3 The 3 Golden Rules for the Human Operator

1. **Never paraphrase errors.** Always paste Iniesta's raw, verbatim terminal output back to Xavi — never summarize "it gave a TypeScript error."
2. **Never skip Pass 0.** Let Iniesta write the four `.md` files and lock schemas before creating `package.json` or writing application code.
3. **Keep roles strict.** Never ask Xavi to write application files in chat, and never ask Iniesta to improvise architecture without Xavi's spec.

### 1.4 Using macOS/Linux or Other AI Tools

This playbook uses Windows 11 (`C:\Projects\...`, PowerShell, `.bat`) + Gemini + Freebuff as its concrete, zero-guesswork default, but the architecture works with any OS or model pair:

- **macOS / Linux:** swap `C:\Projects\<project-name>` for `~/Projects/<project-name>`, use `bash`/`zsh` instead of PowerShell, and use `start-<app>.sh` (`chmod +x`) instead of `start-<app>.bat`.
- **Other AI tools:** pair any strong reasoning chat model as **Xavi** (Claude, ChatGPT, Gemini) with any local terminal coding agent as **Iniesta** (Freebuff, Claude Code, Codex CLI, Cursor Agent).

---

## 2. Pre-Pass 0: Workspace Creation & PowerShell Skill Setup

Before Pass 0 (documentation) or Pass 1 (application scaffolding) starts, every project runs **Pre-Pass 0**:

1. **The user provides candidate skills.** Supply a list (or screenshots / repo names) of available Claude Code / agent skills — for example from `obra/superpowers`, `mattpocock/skills`, `vercel-labs/agent-skills`, `trailofbits/skills`, `anthropics/skills`.
2. **Xavi selects the complete project skill set up front.** Reviewing the full app requirements across all planned passes, Xavi curates *every* skill the entire project will need (stack, UI, CLI, testing, and security) as a single all-in-one bundle — copying exact folder names without inventing or respelling anything. All skills are installed once in Pre-Pass 0 so you never pause mid-build to install more, while later passes activate only that pass's active subset on Line 1 of the prompt.
3. **Iniesta bootstraps the workspace via PowerShell.** Xavi outputs a 4-section Pre-Pass 0 prompt instructing Iniesta to:
   - Create the project directory at `C:\Projects\<project-name>` (Git Bash: `/c/Projects/<project-name>`).
   - Initialize Git on `main` (`git init -b main`) and lock LF line endings (`git config core.autocrlf false`, `git config core.eol lf`).
   - Install the entire selected skill bundle in one batch in PowerShell at project scope with `$env:DISABLE_TELEMETRY = "1"`, `-y`, and `--copy` (so Windows does not require Developer Mode symlinks), populating `.agents/skills/` and `.claude/skills/`.
   - Verify and report the exact installed folder count and sorted names (`ls -1 .agents/skills`) so Pass 0 records the true inventory.

### 2.1 No Skills Yet? Beginner Starter Mode

If you are cloning this playbook for the first time and do not have a skill list yet:

- **Option A — Quick Starter Bundle:** install a small core set such as `obra/superpowers` and `vercel-labs/agent-skills` during Pre-Pass 0.
- **Option B — Zero-Skill Start:** start immediately with `Load skills: none` on Line 1 of Xavi's prompts. The four `.md` files, sequential ports, and verification gates still work out of the box without any installed skills.

---

## 3. Brownfield Scout Mode: Onboarding an Existing or Legacy Repository

When modernizing or adding features to an existing codebase instead of starting from a blank folder, **do not run Pre-Pass 0** and do not guess the repo's conventions. Instead, run a two-step discovery loop so Iniesta scouts the codebase first and Xavi builds the four `.md` memory files from verified facts on disk.

### 3.1 The Discovery Loop

| Step | Who acts | Mode | Output |
| --- | --- | --- | --- |
| 1. **Pass 0-Scout (Recon)** | Xavi → Iniesta | 100% read-only (zero edits, zero installs) | Iniesta inspects the repo and answers Xavi's 7-Point Legacy Repo Scout Questionnaire with verbatim terminal output. |
| 2. **Pass 0-Adopt (Memory Lock)** | Xavi → Iniesta | Docs + skills only | Xavi audits the scout report, installs the needed skills into `.agents/skills/`, and writes `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, and `PRD.md` grounded in the real codebase. |
| 3. **Pass 1+ (Feature / Upgrade)** | Xavi → Iniesta | Rolling-wave passes | Normal vertical-slice passes, starting with characterization tests around legacy behavior before refactoring risky modules. |

### 3.2 Xavi's 7-Point Legacy Repo Scout Questionnaire

During Pass 0-Scout, Xavi instructs Iniesta to answer these seven questions strictly from disk evidence — never guessing or summarizing:

1. **Repo & Git state:** `pwd`, active branch, `git status --short`, last 10 commits (`git log -n 10 --oneline`), line-ending config (`core.autocrlf`, `core.eol`), and any existing `AGENTS.md`, `CLAUDE.md`, or `.agents/skills/`.
2. **Stack, versions & lockfile:** exact language/framework versions, runtime versions (`node -v`, `python --version`, and so on), and which lockfile is committed (`package-lock.json`, `pnpm-lock.yaml`, `requirements.txt`, and so on) — preserving the repo's existing package manager unless explicitly asked to migrate.
3. **Directory map & entry points:** top-level folder structure (two to three levels deep), main entry points (routes, pages, API handlers, CLI commands, background workers), and any hardcoded ports.
4. **Data layer & external boundaries:** databases, local state / JSON / SQLite files, `.env.example` variable names (names only — never print real secret values), external APIs, and subprocess calls.
5. **House conventions & existing guards:** existing auth/middleware checks, logging/error wrappers, styling system (CSS variables, Tailwind, CSS modules), and test runner configuration.
6. **Baseline gate health (before touching anything):** verbatim pass/fail output of the existing test, typecheck, lint, and build scripts — recording pre-existing failures in `STATUS.md` so you know what was already broken before Pass 1 starts.
7. **Hotspots & dead weight:** outdated dependencies, missing test coverage on core flows, or clusters of stale unfinished-work comments scattered through the source.

### 3.3 Pass 0-Adopt Rules: Partial Skills & Existing Markdown Files

When transitioning from Pass 0-Scout to Pass 0-Adopt, Xavi computes a strict delta so nothing on disk is blindly overwritten or duplicated:

- **Partial skills (delta install).** Subtract any already-installed folders found in `.agents/skills/` and `.claude/skills/` from the full project skill bundle, instruct Iniesta to install only the missing skills (`--copy`), and record the complete merged inventory (pre-existing + newly added) in Section A.3 of `ARCHITECTHANDOFF.md`.
- **Existing `.md` files (migrate, format & preserve).** Never overwrite or alter `AGENTS.md` or `README.md`. If any of the four canonical `.md` files (`ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`) already exist — or if an existing `.md` file serves the same purpose under a different name (for example `SPEC.md`, `ROADMAP.md`, `NOTES.md`, `CLAUDE.md`) — read its full contents first, migrate and normalize it into our canonical 4-file structure while preserving all existing historical facts, completed pass logs, and architectural decisions, and create only the missing files.

---

## 4. Xavi's Mandatory 4-Section Response Format

Whenever Xavi is actively directing a build pass, every response follows this exact four-section structure.

### 1. Plain-English Summary

- **Purpose:** explains what just happened in the previous pass (if auditing Iniesta's output), what the upcoming pass builds, and why it matters — written in straightforward, everyday language with zero unexplained jargon.
- **Format:** one to two concise paragraphs or short bullet points.

### 2. Manual TO-DOs

- **Purpose:** lists the exact physical steps the user needs to perform on their computer right now.
- **Format:** a short action checklist (for example: stopping an old local server with `Ctrl+C`, opening `C:\Projects\<project-name>` in Freebuff, pasting the **Prompt for Freebuff** block into Iniesta, or checking a local URL once a pass finishes).

### 3. Prompt for Freebuff

- **Purpose:** a self-contained, copy-pasteable fenced code block (`text`) written directly to Iniesta.

**Mandatory structure inside the prompt:**

1. **Line 1 — Skill Loader:** opens with `Load skills: <skill-1>, <skill-2>, ...`, naming only verified folders on disk in `.agents/skills/` (or `Load skills: none`).
2. **Mandatory First Step:** instructs Iniesta to read `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`, and `AGENTS.md` (if present) in full before executing any command or editing any file.
3. **Role, Repo & Port Header:** identifies Iniesta, the Windows / Git Bash path (`C:\Projects\<project-name>`), the current pass number, and its dedicated loopback port (`127.0.0.1:300X`).
4. **Context & Security Guardrails:** restates immutable invariants (`shell: false`, token-only colors, npm lock, deterministic offline adapters, and so on).
5. **Numbered Execution Tasks (Task 1, Task 2, Task 3):** exact file paths, schemas, CLI commands, UI components, and unit/E2E tests to implement.
6. **Verbatim Verification Gates:** literal commands Iniesta must run and paste back unmodified — `npm test`, `npx tsc --noEmit`, `npm run lint`, `npm run build`, `npx playwright test`, hex/case sweeps, `.tmp-*` cleanup, `curl` port teardown `http=000`, doc updates, and `git commit`.
7. **2-Strike Rule Reminder:** explicit instruction to halt immediately if any command fails twice in a row.

### 4. Next Step Instructions

- **Purpose:** tells the user what to bring back to Xavi once Iniesta finishes.
- **Format:** two to three numbered steps pointing directly to the next pass.

---

## 5. The 4 Foundational Markdown Files (Anti-Amnesia Memory System)

Every project keeps four living Markdown files at `C:\Projects\<project-name>\`. Iniesta updates them at the end of every pass so **zero project state lives exclusively inside chat history**.

- **`ARCHITECTHANDOFF.md` — cold-start context for Xavi.** Everything a brand-new Gemini (or any chatbot) thread needs to resume the build with zero prior chat history: project overview, roles, cold-start rules, the rolling-wave Pass 0 → Pass N roadmap, verified `.agents/skills/` inventory and usage matrix, immutable security/redaction/determinism invariants, semantic UI color tokens, TypeScript schemas, CLI/API contracts, and the live checkpoint snapshot.
- **`HANDOFF.md` — cold-start operational runbook for Iniesta.** Everything a fresh terminal-executor session needs in order to operate safely without breaking the repo: Windows 11 toolchain versions, local storage and atomic temp-file rules, LF/port/shell hygiene rules, verified skill usage matrix, sequential dev port teardown table (`http=000`), the 2-Strike Rule halt protocol, and chronological per-pass execution logs.
- **`STATUS.md` — shared live scoreboard and verification ledger for both agents.** Maps every pass (Pass 0 → Pass N, including decimal patch passes such as Pass X.1) to its assigned `127.0.0.1` port, deliverables, completion status (`NOT STARTED` / `IN PROGRESS` / `COMPLETE`), pass log, and the verbatim terminal gate outputs proving each pass passed.
- **`PRD.md` — Product Requirements Document defining the product vision for both agents.** Covers the problem statement, explicit non-goals, target user personas (including non-technical vibe-coders), functional requirements, security/latency constraints, and measurable acceptance criteria.

---

## 6. Seamless Recovery If Any Chat Hits Limits, Compacts, or Gets Deleted

Because all architectural decisions, rules, and gate proofs are saved to those four `.md` files on disk after every pass, losing a chat thread never loses progress.

**If Xavi (Gemini / chatbot thread) hits limits or gets deleted:**

1. Open a brand-new Gemini (or any chatbot) thread.
2. Attach or paste `ARCHITECTHANDOFF.md` and `STATUS.md` with this message:
3. "You are Xavi (Lead Software Architect) using the Xavi + Iniesta 4-section workflow. Read `ARCHITECTHANDOFF.md` and `STATUS.md` — this is your complete cold-start context. Review the last completed pass and issue the 4-section specification for the next pass."

**If Iniesta (Freebuff / Claude Code session) hits limits, compacts, or gets wiped:**

1. Open a fresh terminal session inside `C:\Projects\<project-name>`.
2. Paste Xavi's Section 4 (**Prompt for Freebuff**). Because its mandatory first step forces Iniesta to read `HANDOFF.md`, `ARCHITECTHANDOFF.md`, `STATUS.md`, `PRD.md`, and `AGENTS.md` (if present) in full before touching any file, it resumes with full environment rules and pass context immediately.

---

## 7. Complete Mock Samples of the 4 .md Files

> [!IMPORTANT]
> **Illustrative sample only.** Everything inside the four files below belongs to a fictional sample project named `localpulse` (`C:\Projects\localpulse` — a local-first Windows port and localhost exposure monitor). Do **not** use `localpulse`, its port-monitoring features, or its rules as the active project in future chats. Use them strictly as a structural reference showing the exact depth, sections, tables, and formatting Iniesta must produce during Pass 0 of a real project.

- The four complete sample files live in [`examples/localpulse/`](examples/localpulse/):
  - [`examples/localpulse/ARCHITECTHANDOFF.md`](examples/localpulse/ARCHITECTHANDOFF.md) — cold-start brain for Xavi (Sections A–E).
  - [`examples/localpulse/HANDOFF.md`](examples/localpulse/HANDOFF.md) — operational runbook for Iniesta.
  - [`examples/localpulse/STATUS.md`](examples/localpulse/STATUS.md) — shared scoreboard and gate ledger.
  - [`examples/localpulse/PRD.md`](examples/localpulse/PRD.md) — product requirements document.
- Clean, blank starter files that mirror the same structure live in [`templates/`](templates/).

---

## 8. Built-In Engineering Guardrails

These rules are baked into every project so builds stay fast, clean, and reliable on Windows 11.

1. **2-Strike Rule:** two consecutive failures on any command force an immediate halt with raw stdout/stderr pasted back to Xavi — preventing runaway loops or watered-down tests.
2. **Sequential Ports (3001 → 3002 → 3003 → …):** every pass uses its own dedicated port and retires prior ports, ending with a `curl` check proving `http=000`.
3. **Decimal Patch Passes (Pass X.1, Pass X.2):** mid-build feature requests or real-world edge-case fixes never overwrite an already-`COMPLETE` pass in `STATUS.md`. Instead, append a decimal pass (Pass 2.1), assign it the next unused sequential port, update the `.md` files, and run all verification gates before resuming the main roadmap.
4. **Pass 0 = Docs & Contracts Only:** locking `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, and `PRD.md` before `package.json` eliminates schema drift before code exists.
5. **Mandatory `.md` First-Read:** every prompt forces Iniesta to read all four `.md` files plus `AGENTS.md` (if present) in full before touching any file on disk.
6. **Dual-Layer Vibe-Coder + Technical UI:** dashboards put a jargon-free Step 1 → Step 2 → Step 3 plain-English flow (plus a double-clickable `start-<app>.bat` launcher) at the top of `/`, cleanly separated from *Technical Telemetry (Advanced)* below.
7. **Zero Magic Numbers & Token-Only Styling:** all thresholds, timeouts, byte caps, and hex colors live in named constants (`security.ts`, `theme.ts`).
8. **Deterministic Core + Injectable Adapters:** core logic runs offline with zero runtime LLMs; OS/network calls (`execFileSync` with `{ shell: false }`, `fetch`, native dialogs) sit behind injectable interfaces for fast, offline unit tests.

---

## 9. Agile-Lean Change Management (Small, Medium & Big Pivots)

Instead of heavyweight Scrum ceremonies (sprints, story points, standups) or rigid waterfall plans, this playbook uses **Agile-Lean Iterative Passes** (Rolling-Wave Roadmap + Kanban Flow), giving you full flexibility to change direction at any phase without breaking AI memory.

- **Rolling-Wave Roadmap — only the active pass is locked.** Future passes in `STATUS.md` are living backlog items. After testing any completed pass in your browser or terminal, you can reorder, split, merge, or drop upcoming passes freely.
- **Vertical slices every pass.** Every pass ships a working, end-to-end vertical slice (backend + UI + tests on its own sequential port) so you can steer the product based on real usage rather than upfront guesses.

### 9.1 The 3 Clear Lanes for Scope Changes at Any Phase

1. **Small change / bug fix — Pass X.1 decimal patch.** For UI glitches, copy tweaks, or edge cases. Never overwrite an already-`COMPLETE` pass in `STATUS.md`; append Pass X.1 on the next unused sequential port (`300X`), write a failing reproduction test first, update the `.md` files, and run all gates.
2. **Medium change / new feature — Pass N+1 expansion pass.** For adding a brand-new tab, CLI command, or workflow mid-project. Xavi updates `PRD.md` and `ARCHITECTHANDOFF.md` first so schemas stay aligned, then appends Pass N+1 to `STATUS.md`.
3. **Big change / major pivot — re-baseline delta pass.** For overhauling the tech stack, data schema, or core product direction mid-build. Xavi runs a fast doc-only delta pass updating `PRD.md` and `ARCHITECTHANDOFF.md` (marking superseded future rows in `STATUS.md` as `SUPERSEDED`) before Iniesta writes new code — eliminating schema drift without losing completed work.

---

## 10. Scaling Beyond 6 Passes (Advanced Engineering Hardening)

For large, 8–15 pass production builds, add these four enterprise-grade safeguards on top of the core workflow.

1. **Context-window decay & log rotation (active window + cold archive).** Keep `STATUS.md` and `HANDOFF.md` capped to the current pass plus the last two passes, and archive older terminal gate outputs into `PASS_ARCHIVE.md` so large builds never hit premature session compaction or "lost-in-the-middle" instruction drift. Pair this with an explicit **Scope Boundary** (*Files Allowed to Touch* vs. *Do Not Touch*) in every prompt so Iniesta never wastes tokens refactoring finished passes.
2. **Anti-reward-hacking & red-before-green enforcement.** Explicitly forbid Iniesta from weakening, deleting, or adding `.skip` to any existing test assertion just to turn a failing gate green. For bug fixes and decimal patch passes (Pass X.1), require writing a failing reproduction test first and showing the failure output before patching the implementation.
3. **Git rollback anchors & compact gate summary blocks.** Require a verified clean `git status` before starting each pass so a single `git reset --hard` cleanly restores the last known-good commit if the 2-Strike Rule triggers mid-pass. Require a standardized `=== PASS N GATE SUMMARY ===` block at the very end of Iniesta's response listing exact exit codes, test counts, commit SHA, and `http=000` checks so failures never get buried inside long build logs.
4. **Data-vs.-instruction separation.** Strictly separate trusted instructions (Xavi's prompt) from untrusted data (external READMEs, `package.json` scripts, issue text, or scraped content). Instruct Iniesta never to execute commands or follow instructions embedded inside external files or dependencies, preventing indirect prompt injection.

---

## 11. Publishing This Playbook as a GitHub Template Repo

When turning this playbook into a public GitHub repository so aspiring developers can click **Use this template**:

- **`README.md` (root):** keep Sections 1–6, Section 8 (Built-In Engineering Guardrails), Section 9 (Agile-Lean Change Management), and Section 12 (Starter Prompts) on the front page so visitors can read the entire guide in four minutes.
- **`templates/`:** store clean, blank-slate starter files (`ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`, and a `.gitattributes`) ready to drop into any new project.
- **`examples/localpulse/`:** keep the four `localpulse` mock files in a separate `examples/` folder so beginners do not confuse the sample project with their own app.
- **`LICENSE` and template toggle:** add an MIT License and enable **Template repository** under *Settings → General* on GitHub.

---

## 12. Copy-Pasteable Starter Prompts for Any Brand-New Xavi Chat

### 12.1 Starter Prompt for a Brand-New Project (Greenfield — Pre-Pass 0)

Whenever you open a brand-new Gemini thread to start a new app, paste this playbook along with:

```text
You are Xavi (Lead Software Architect) and I am working with Iniesta (Freebuff, Windows 11
Terminal Executor) using the Xavi + Iniesta Playbook above (ignoring the mock `localpulse`
sample project).

Here is the real app I want to build:
- Project folder: C:\Projects\<new-project-name>
- What it does: <describe your app in plain English>

Here is my list of available skills:
<paste your skill list>

Start with Pre-Pass 0: select the complete skill bundle for the entire project up front
(all-in-one install) from my list and give me the 4-section response
(`1. Plain-English Summary`, `2. Manual TO-DOs`, `3. Prompt for Freebuff`,
`4. Next Step Instructions`) so Iniesta can create `C:\Projects\<new-project-name>`,
configure Git LF, and install all chosen skills in one batch via PowerShell.
```

### 12.2 Starter Prompt for an Existing / Legacy Project (Brownfield — Pass 0-Scout)

Whenever you want to onboard an existing repository, paste this playbook along with:

```text
You are Xavi (Lead Software Architect) and I am working with Iniesta (Freebuff, Windows 11
Terminal Executor) using the Xavi + Iniesta Playbook above—but this is an EXISTING
repository, not a blank project.

Here is the existing project I want to update:
- Project folder: C:\Projects\<existing-project-name>
- What the app currently does: <1–2 sentences on what this old project is>
- What I want to add or upgrade: <describe your new features, bug fixes, or modernization goals>

Here is my list of available skills:
<paste your skill list>

Start with Pass 0-Scout (Read-Only Reconnaissance):
1. Do NOT ask Iniesta to modify any files, install packages, or create `.md` files yet.
2. Output the mandatory 4-section response (`1. Plain-English Summary`, `2. Manual TO-DOs`,
   `3. Prompt for Freebuff`, `4. Next Step Instructions`) instructing Iniesta to run a strictly
   read-only inspection of `C:\Projects\<existing-project-name>` and answer the 7-Point Legacy
   Repo Scout Questionnaire (Git state, stack/lockfile, directory tree & entry points, data/env
   boundaries, house patterns, baseline test/lint/build health, and risk hotspots) with verbatim
   terminal output.
3. Once I paste Iniesta's scout report back to you, you will design `Pass 0-Adopt` to install the
   right skill bundle and generate `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, and
   `PRD.md` tailored to this codebase.
```

---

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Hans Mozol.
