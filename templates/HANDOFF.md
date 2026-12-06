# `<project-name>` — Handoff

Read `ARCHITECTHANDOFF.md` first. This file is the cold-start operational runbook for Iniesta (Freebuff / Claude Code), holding Windows 11 terminal rules, storage invariants, port teardown checks, and chronological pass logs so any fresh executor session can resume seamlessly.

---

## 1. Environment & Storage Rules

| Item | Value |
| --- | --- |
| Repository root | `C:\Projects\<project-name>` |
| Shell | Git Bash on Windows 11 (POSIX commands, forward-slash paths) |
| Package manager | `<npm>` only (never create `pnpm-lock.yaml`, `yarn.lock`, or `bun.lockb`) |
| Node.js / npm / Git | `<node-version>` / `<npm-version>` / `<git-version>` |
| Persistent state | `<state file path>` (`schemaVersion: "<x.y.z>"`, gitignored, atomic rename) |
| Line endings | LF enforced via `.gitattributes` (`core.autocrlf=false`, `core.eol=lf`) |

---

## 2. Windows 11 Hygiene Rules

1. Bind all servers exclusively to `127.0.0.1` — never `0.0.0.0` (avoids Windows Defender Firewall prompts and LAN exposure).
2. Keep every filename under `/public/**` strictly lowercase and reference it with exact case.
3. Pass `shell: false` to all `execFileSync` / `spawn` calls — never interpolate paths into shell strings.
4. Write persistent JSON to `.tmp.<pid>.<counter>` and rename atomically; remove any stray `.tmp-*` artifacts before finishing a pass.
5. Verify port teardown at the end of every pass (`http=000`).

---

## 3. Sequential Dev Port Table

| Pass | URL | Teardown verification command | Expected |
| --- | --- | --- | --- |
| 1 | `http://127.0.0.1:3001` | `curl -s -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:3001` | `http=000` |
| 2 | `http://127.0.0.1:3002` | `curl -s -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:3002` | `http=000` |
| 3 | `http://127.0.0.1:3003` | `curl -s -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:3003` | `http=000` |
| 4 | `http://127.0.0.1:3004` | `curl -s -o /dev/null -w "http=%{http_code}\n" http://127.0.0.1:3004` | `http=000` |

Every new pass appends its own row and retires the previous port. A decimal patch pass (Pass X.1) takes the next unused sequential port.

---

## 4. 2-Strike Rule

If any command or gate fails twice consecutively, stop immediately and report:

1. Exact command run, unmodified.
2. Exit code.
3. Verbatim stdout and stderr.
4. Every file touched on disk.

Wait for Xavi's ruling before attempting a third command.

---

## 5. Pass 0 Execution Log

- Prepared repository root `C:\Projects\<project-name>` and initialized Git on `main` with `core.autocrlf=false` and `core.eol=lf`.
- Installed the selected skill bundle into `.agents/skills/` (and `.claude/skills/`) with `DISABLE_TELEMETRY=1` and `--copy`; recorded the verified inventory in `ARCHITECTHANDOFF.md` A.3.
- Authored `.gitattributes`, `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, and `PRD.md` with zero application scaffold.
- Verified zero unfinished markers, zero `.tmp-*` files, and `http=000` on the first pass port.

---

## 6. Per-Pass Execution Log

Append one entry per completed pass, newest last. Keep only the current pass plus the last two passes here; archive older entries to `PASS_ARCHIVE.md`.

### Pass `<n>` — `<date>`

- Commands run: `<verbatim commands>`.
- Gate results: `<exit codes and counts>`.
- Files created or changed: `<paths>`.
- Port teardown: `<curl result for this pass's port>`.
