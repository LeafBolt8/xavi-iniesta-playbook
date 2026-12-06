# LocalPulse — Product Requirements Document

> **Illustrative sample only.** LocalPulse is a fictional project used to show the shape of a real PRD. Do not carry its domain into a real build unless you explicitly want that project.

## 1. Problem Statement

Developers running local AI agents, dev servers, and preview tools on Windows 11 frequently leave services bound to `0.0.0.0` (exposing local dashboards to untrusted Wi-Fi/LAN networks) or lose track of orphaned background processes holding ports `3000`–`3010` open. Existing tools like raw `netstat` output dense numeric columns that non-technical "vibe-coders" cannot easily interpret.

## 2. Non-Goals

- No cloud telemetry, external accounts, or background Windows kernel drivers.
- No runtime LLM calls — every bind-address classification is 100% deterministic.
- No remote network scanning of external hosts; inspection is strictly limited to local machine sockets.

## 3. Target Personas

1. **Non-Technical Vibe-Coder:** wants a 1-click local dashboard with plain-English answers (*"Is any local app accidentally exposed to public Wi-Fi?"*) and zero networking jargon.
2. **Security-Conscious Developer:** needs a scriptable CLI (`localpulse scan --json`) with deterministic exit codes (`0` clean, `1` LAN-exposed, `2` error) for pre-flight checks.

## 4. Functional Requirements

- **FR-1 Deterministic Socket Audit:** parse Windows TCP listeners without shell interpolation (`shell: false`) and classify each listener as `SAFE_LOOPBACK` (`127.0.0.1` / `::1`) or `LAN_EXPOSED` (`0.0.0.0` / `::`).
- **FR-2 Dual-Layer Local Dashboard:** present a plain-English 3-step summary at the top of `/` for beginners, separated from a detailed technical table (`PID`, bind address, process name) below.
- **FR-3 Atomic Local Persistence:** persist up to `500` snapshots in `.localpulse/state.json` via atomic temp-file rename.

## 5. Security & Performance Requirements

- Loopback-only HTTP binding (`127.0.0.1`) with `Host` and `Origin` verification (`403` on foreign origins).
- Offline CLI scan execution under `50 ms` using injected test adapters.
- Zero raw hex literals outside `src/lib/constants/theme.ts`.

## 6. Acceptance Criteria

- `localpulse scan --json` exits `0` when all listeners are loopback-only and `1` when any listener binds `0.0.0.0`.
- All unit, typecheck, lint, production build, and Playwright desktop/mobile E2E gates pass with zero errors and confirmed port teardown (`http=000`).
