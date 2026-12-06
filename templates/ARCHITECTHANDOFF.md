# `<project-name>` — Architecture Handoff

Repository: `C:\Projects\<project-name>`
Platform: Windows 11, Git Bash, Node.js `<node-version>`, npm `<npm-version>`
Package manager: `npm` (locked — no pnpm, yarn, or bun lockfiles permitted)
Document status: Pass 0 — filled in during Pass 0 of this project. Cold-start context for Xavi. Nothing from earlier chat history is required.

> Read this file first in every new architect chat, then read `STATUS.md`. Never start a pass until the previous pass is `COMPLETE` in `STATUS.md` with verbatim gate output.

---

## Section A — Boot Instructions, Rolling-Wave Roadmap & Verified Skill Inventory

### A.1 Roles & Cold-Start Sequence

- **Xavi (Lead Software Architect — Gemini / Chatbot):** issues every unit of work in the mandatory 4-section format (`1. Plain-English Summary`, `2. Manual TO-DOs`, `3. Prompt for Freebuff`, `4. Next Step Instructions`). Never runs terminal commands or writes application code directly.
- **Iniesta (Windows 11 Terminal Executor — Freebuff / Claude Code):** executes specifications literally inside `C:\Projects\<project-name>`, runs verification gates, reports verbatim stdout/stderr, and updates `ARCHITECTHANDOFF.md`, `HANDOFF.md`, and `STATUS.md` at the end of every pass.

**Cold-start sequence for any new Xavi or Iniesta session:**

1. Read `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`, and `AGENTS.md` (if present) in full before acting.
2. Confirm `pwd` is `/c/Projects/<project-name>` and verify `.agents/skills/` matches A.3.
3. Open every executor prompt with `Load skills: <comma-separated verified folder names>` on line 1 (or `Load skills: none`).
4. Never start Pass `N+1` until Pass `N` is marked `COMPLETE` in `STATUS.md` with verbatim gate output.

### A.2 Rolling-Wave Pass 0 → Pass N Roadmap

| Pass | Port | Theme | Deliverables | Exit gate |
| --- | --- | --- | --- | --- |
| 0 | — | Foundation (docs only) | Git LF repo, verified skills in `.agents/skills/`, `.gitattributes`, `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md` | Zero forbidden markers; Sections A–E present; `http=000` on the first pass port |
| 1 | `127.0.0.1:3001` | `<pass 1 theme>` | `<scaffold, stack, constants, schemas, baseline routes>` | `<typecheck, test, lint, build gates>`; `http=000` after teardown |
| 2 | `127.0.0.1:3002` | `<pass 2 theme>` | `<vertical slice deliverables>` | `<gates>`; `http=000` on 3001–3002 |
| 3 | `127.0.0.1:3003` | `<pass 3 theme>` | `<vertical slice deliverables>` | `<gates>`; `http=000` on 3001–3003 |
| N | `127.0.0.1:300N` | `<final pass theme>` | `<delivery deliverables>` | `<gates>`; `http=000` on every retired port |

### A.3 Verified `.agents/skills/` Inventory

Record the exact folder names reported by `ls -1 .agents/skills`. Do not invent or respell a skill.

```text
<skill-folder-1>
<skill-folder-2>
<skill-folder-3>
```

### A.4 Skill Usage Matrix

| Skill folder | Applies to (pass numbers) |
| --- | --- |
| `<skill-folder-1>` | `<0, 1>` |
| `<skill-folder-2>` | `<1–N>` |
| `<skill-folder-3>` | `<0–N>` |

### A.5 2-Strike Rule & Prompt Rules

- **2-Strike Rule:** if any command fails twice in a row, HALT immediately and report: (1) exact command, (2) exit code, (3) raw stdout/stderr verbatim, and (4) files touched on disk. Wait for Xavi.
- **Zero magic numbers:** every port range, timeout, and cap lives in an exported constant (for example `src/lib/constants/ports.ts`, `src/lib/constants/security.ts`).
- **Sequential port teardown:** every pass closes its assigned port and proves `http=000` via `curl` before completion.

---

## Section B — Immutable Security, Determinism & Hygiene Invariants

State the invariants that no pass may violate. Add one numbered entry per invariant.

1. **B.1 Subprocess & network hardening:** `<shell: false, argument arrays, loopback-only binding, zero external network calls>`.
2. **B.2 Loopback origin & host guard:** `<Host header allow-list, Content-Type enforcement, foreign Origin rejection>`.
3. **B.3 Bounded input & output:** `<MAX_* byte caps, record caps, redaction of sensitive values before persistence>`.
4. **B.4 Offline test determinism:** `<injectable adapters, injectable clock, test exclusion globs>`.
5. **B.5 Atomic persistence:** `<temp-file name pattern, atomic rename, bounded retry constant>`.
6. **B.6 TypeScript & platform hygiene:** `<strict, forceConsistentCasingInFileNames, noUncheckedIndexedAccess, zero any, token-only colors, lowercase public assets, LF via .gitattributes>`.

---

## Section C — Semantic Design Tokens & `/public/**` Asset Manifest

### C.1 Design Token File

| Token | Hex | Role |
| --- | --- | --- |
| `<BG_CANVAS>` | `<#000000>` | `<page background>` |
| `<BG_SURFACE>` | `<#000000>` | `<cards and table surfaces>` |
| `<BORDER_SUBTLE>` | `<#000000>` | `<default 1px borders>` |
| `<TEXT_PRIMARY>` | `<#000000>` | `<primary headings and values>` |
| `<TEXT_SECONDARY>` | `<#000000>` | `<supporting copy>` |
| `<ACCENT_PRIMARY>` | `<#000000>` | `<primary interactive controls>` |
| `<STATUS_PASS>` | `<#000000>` | `<success state>` |
| `<STATUS_WARN>` | `<#000000>` | `<warning state>` |
| `<STATUS_BLOCK>` | `<#000000>` | `<blocking error state>` |

### C.2 `/public/**` Asset Manifest

- `/public/<file-1>` (`<dimensions and purpose>`)
- `/public/<file-2>` (`<dimensions and purpose>`)

---

## Section D — TypeScript Schemas, CLI Exit Codes & Route Map

### D.1 CLI Commands & Exit Codes

```ts
export const EXIT_CODES = {
  SUCCESS: 0,
  EXPECTED_CONDITION: 1,
  RUNTIME_ERROR: 2,
} as const;
```

- `<command-1> [`--json`]` — `<behavior and exit-code meaning>`.
- `<command-2> <argument> [`--json`]` — `<behavior and exit-code meaning>`.

### D.2 Core Interfaces

```ts
export interface <EntityName> {
  id: string;
  createdAt: string;
}

export interface <StoreName> {
  schemaVersion: "<x.y.z>";
  updatedAt: string;
  records: <EntityName>[];
}
```

### D.3 Route Map

| Route | Type | Purpose |
| --- | --- | --- |
| `/` | Page | `<entry route purpose>` |
| `/<route-1>` | Page | `<route purpose>` |
| `GET /api/<resource>` | Route Handler | `<response shape and caching policy>` |
| `POST /api/<resource>` | Route Handler | `<mutation behavior and origin guard>` |

---

## Section E — Pass 0 Checkpoint Snapshot & Pass 1 Entry Conditions

- **Status:** `<Pass 0 status>`. `<Application files on disk: none / listed>`.
- **Pass 1 entry conditions:** `<confirm http=000 on the assigned port, initialize package.json with the locked package manager, configure toolchain, write constants and schemas, verify every Pass 1 gate>`.
