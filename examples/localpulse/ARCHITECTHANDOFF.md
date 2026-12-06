# LocalPulse — Architecture Handoff

Repository: `C:\Projects\localpulse`
Platform: Windows 11, Git Bash, Node.js 24.22.0, npm 11.19.1
Package manager: `npm` (locked — no pnpm, yarn, or bun lockfiles permitted)
Document status: Pass 0 complete — Cold-start context for Xavi. Nothing from earlier chat history is required.

> **Illustrative sample only.** LocalPulse is a fictional project used to show the depth and structure of a real Pass 0 handoff. Do not carry its domain into a real build unless you explicitly want that project.

---

## Section A — Boot Instructions, Rolling-Wave Roadmap & Verified Skill Inventory

### A.1 Roles & Cold-Start Sequence

- **Xavi (Lead Software Architect — Gemini / Chatbot):** issues every unit of work in the mandatory 4-section format (`1. Plain-English Summary`, `2. Manual TO-DOs`, `3. Prompt for Freebuff`, `4. Next Step Instructions`). Never runs terminal commands or writes application code directly.
- **Iniesta (Windows 11 Terminal Executor — Freebuff / Claude Code):** executes specifications literally inside `C:\Projects\localpulse`, runs verification gates, reports verbatim stdout/stderr, and updates `ARCHITECTHANDOFF.md`, `HANDOFF.md`, and `STATUS.md` at the end of every pass.

**Cold-start sequence for any new Xavi or Iniesta session:**

1. Read `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md`, and `AGENTS.md` (if present) in full before acting.
2. Confirm `pwd` is `/c/Projects/localpulse` and verify `.agents/skills/` matches A.3.
3. Open every executor prompt with `Load skills: <comma-separated verified folder names>` on line 1.
4. Never start Pass `N+1` until Pass `N` is marked `COMPLETE` in `STATUS.md` with verbatim gate output.

### A.2 Rolling-Wave Pass 0 → Pass 4 Roadmap

- **Pass 0 (Current — No Port):** Docs, threat model, schemas, contracts, and skill inventory only. Zero `package.json` or `src/` scaffold.
- **Pass 1 (`127.0.0.1:3001`):** Next.js 16 + React 19 + TypeScript (`strict: true`, `forceConsistentCasingInFileNames: true`, `noUncheckedIndexedAccess`, zero `any`), Tailwind CSS v4, Vitest (excluding `.agents/**`, `.claude/**`), Playwright, ESLint `--max-warnings=0`, Obsidian SOC theme tokens (`src/lib/constants/theme.ts`), constants (`src/lib/constants/ports.ts`), schemas (`src/types/localpulse.ts`), atomic `.localpulse/state.json` store, and baseline routes (`/`, `/listeners`, `/history`).
- **Pass 2 (`127.0.0.1:3002`):** CLI Listener Inspector (`localpulse scan [--json]`, `localpulse check <port> [--json]`) using `execFileSync("netstat.exe", ["-ano", "-p", "TCP"], { shell: false })` behind an injectable `SocketProbeAdapter` for deterministic offline tests.
- **Pass 3 (`127.0.0.1:3003`):** Local Loopback Dashboard (`localpulse ui [--port <number>] [--open|--no-open]` plus `start-localpulse.bat`) bound strictly to `127.0.0.1` with a `src/proxy.ts` loopback `Host` guard, plain-English 3-step beginner guide, and technical listener table.
- **Pass 4 (`127.0.0.1:3004`):** Deterministic Red-Team & Fixture Benchmark Suite (`40+` fixtures in `tests/security/`), `benchmarks/baseline.json`, and portfolio `README.md`.

### A.3 Verified `.agents/skills/` Inventory (Sample: 10 Folders)

```text
brainstorming
frontend-design
handoff
nodejs-cli-best-practices
playwright-best-practices
security-best-practices
tdd
using-superpowers
vercel-react-best-practices
verification-before-completion
```

### A.4 Skill Usage Matrix

| Skill folder | Applies to |
| --- | --- |
| `brainstorming` | 0, 1, 3 |
| `frontend-design` | 1, 3 |
| `handoff` | 0–4 |
| `nodejs-cli-best-practices` | 2 |
| `playwright-best-practices` | 1, 3, 4 |
| `security-best-practices` | 1, 2, 3, 4 |
| `tdd` | 1–4 |
| `using-superpowers` | 0–4 |
| `vercel-react-best-practices` | 1, 3 |
| `verification-before-completion` | 0–4 |

### A.5 2-Strike Rule & Prompt Rules

- **2-Strike Rule:** if any command fails twice in a row, HALT immediately and report: (1) exact command, (2) exit code, (3) raw stdout/stderr verbatim, and (4) files touched on disk. Wait for Xavi.
- **Zero Magic Numbers:** every port range, timeout, and cap lives in an exported constant in `src/lib/constants/ports.ts`.
- **Sequential Port Teardown:** every pass closes its assigned port and proves `http=000` via `curl` before completion.

---

## Section B — Immutable Security, Determinism & Hygiene Invariants

1. **B.1 Subprocess & Network Hardening:** all OS probes (`netstat.exe`, `tasklist.exe`) use `execFileSync` with argument arrays and `{ shell: false }`. Zero external network calls; the dashboard binds strictly to `127.0.0.1` (`0.0.0.0` is prohibited).
2. **B.2 Loopback Origin & Host Guard:** `src/proxy.ts` rejects non-loopback `Host` headers with `403`. `POST` API handlers require `Content-Type: application/json` (`415`) and reject foreign `Origin` or `Origin: null` (`403`).
3. **B.3 Bounded Input & Output:** `MAX_NETSTAT_OUTPUT_BYTES = 1_048_576`; `MAX_HISTORY_RECORDS = 500`. Process command lines are redacted via `redactSensitiveArgs()` before persistence.
4. **B.4 Offline Test Determinism:** injectable `SocketProbeAdapter` and `now` clock; Vitest excludes `.agents/**` and `.claude/**`.
5. **B.5 Atomic Persistence:** `.localpulse/state.json` writes to `.tmp.<pid>.<counter>` and renames atomically with bounded Windows `EPERM`/`EBUSY` retry (`ATOMIC_RENAME_MAX_RETRIES = 5`).
6. **B.6 Windows 11 & TypeScript Hygiene:** `strict: true`, `forceConsistentCasingInFileNames: true`, `noUncheckedIndexedAccess`, zero `any`, zero inline hex outside `src/lib/constants/theme.ts`, lowercase `/public/**` assets only, LF line endings via `.gitattributes`.

---

## Section C — Semantic Design Tokens & `/public/**` Asset Manifest

### C.1 `src/lib/constants/theme.ts` ("Obsidian SOC")

| Token | Hex | Role |
| --- | --- | --- |
| `BG_CANVAS` | `#0B0E14` | Page background |
| `BG_SURFACE` | `#11151F` | Cards and table surfaces |
| `BG_ELEVATED` | `#1A2030` | Elevated headers and active rows |
| `BORDER_SUBTLE` | `#232A3B` | Default 1px borders |
| `BORDER_STRONG` | `#39425A` | Focus rings and emphasized edges |
| `TEXT_PRIMARY` | `#E6EAF2` | Primary headings and values |
| `TEXT_SECONDARY` | `#A7B0C0` | Supporting copy |
| `TEXT_MUTED` | `#6C7689` | Timestamps and metadata |
| `ACCENT_PRIMARY` | `#4C8DFF` | Primary interactive buttons |
| `STATUS_PASS` | `#3FB950` | Safe loopback binding (`127.0.0.1`) |
| `STATUS_WARN` | `#D29922` | Unrecognized local listener |
| `STATUS_BLOCK` | `#F85149` | LAN-exposed binding (`0.0.0.0` / `::`) |
| `STATUS_INFO` | `#39C5CF` | Informational telemetry |

### C.2 `/public/**` Asset Manifest

- `/public/favicon.ico` (32×32 lowercase browser icon)
- `/public/logo-pulse.svg` (lowercase inline-safe SVG mark)

---

## Section D — TypeScript Schemas, CLI Exit Codes & Route Map

### D.1 CLI Commands & Exit Codes

```ts
export const EXIT_CODES = {
  PASS: 0,
  EXPOSED_LISTENER: 1,
  RUNTIME_ERROR: 2,
} as const;
```

- `localpulse scan [--json]` — lists active TCP listeners and flags any bound to `0.0.0.0` or `::`.
- `localpulse check <port> [--json]` — returns `0` if free or loopback-only, `1` if exposed on all interfaces, `2` on an invalid port.
- `localpulse ui [--port <number>] [--open|--no-open]` — launches the loopback dashboard on `127.0.0.1`.

### D.2 Core Interfaces (`src/types/localpulse.ts`)

```ts
export type ExposureSeverity = "SAFE_LOOPBACK" | "LAN_EXPOSED" | "CLOSED";

export interface PortListenerRecord {
  port: number;
  bindAddress: string;
  pid: number;
  processName: string;
  severity: ExposureSeverity;
}

export interface ScanSnapshot {
  id: string;
  scannedAt: string;
  listeners: PortListenerRecord[];
  exposedCount: number;
}

export interface PulseStore {
  schemaVersion: "1.0.0";
  updatedAt: string;
  snapshots: ScanSnapshot[];
}
```

### D.3 Route Map

| Route | Type | Purpose |
| --- | --- | --- |
| `/` | Page (RSC) | Simple 3-Step Check (Plain English) + Technical Listener Telemetry |
| `/listeners` | Page (RSC) | Active TCP listener table with bind-address badges |
| `/history` | Page (RSC) | Historical scan snapshots from `.localpulse/state.json` |
| `GET /api/state` | Route Handler | Returns `PulseStore` (`Cache-Control: no-store`) |
| `POST /api/scan` | Route Handler | Triggers a local listener scan (`127.0.0.1` origin-guarded) |

---

## Section E — Pass 0 Checkpoint Snapshot & Pass 1 Entry Conditions

- **Status:** Pass 0 `COMPLETE`. Zero application files exist on disk.
- **Pass 1 Entry Conditions:** confirm `http=000` on `127.0.0.1:3001`, initialize `package.json` with `npm` locked, configure TypeScript/Vitest/Playwright/ESLint, write `theme.ts`, `ports.ts`, `localpulse.ts`, and `state-store.ts`, and verify all Pass 1 gates on `127.0.0.1:3001`.
