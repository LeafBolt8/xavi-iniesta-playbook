# `<project-name>` — Status

Current pass: **Pass `<n>` — `<STATUS>`** (`<theme>`).
Next pass: **Pass `<n+1>` — `NOT STARTED`** (`127.0.0.1:300<n+1>`).
Package manager: `<npm>`. Repository root: `C:\Projects\<project-name>`.

Status values are exactly `NOT STARTED`, `IN PROGRESS`, `COMPLETE`, or `SUPERSEDED`.

---

## 1. Roadmap and Port Allocation

| Pass | Port | Theme | Primary deliverables | Exit gate |
| --- | --- | --- | --- | --- |
| 0 | — | Foundation (docs only) | Git LF repo, verified skills in `.agents/skills/`, `.gitattributes`, `ARCHITECTHANDOFF.md`, `HANDOFF.md`, `STATUS.md`, `PRD.md` | Zero forbidden markers; Sections A–E present; `http=000` on the first pass port |
| 1 | `127.0.0.1:3001` | `<theme>` | `<deliverables>` | `<gates>`; `http=000` after teardown |
| 2 | `127.0.0.1:3002` | `<theme>` | `<deliverables>` | `<gates>`; `http=000` on 3001–3002 |
| 3 | `127.0.0.1:3003` | `<theme>` | `<deliverables>` | `<gates>`; `http=000` on 3001–3003 |
| N | `127.0.0.1:300N` | `<theme>` | `<deliverables>` | `<gates>`; `http=000` on every retired port |

Future rows are living backlog items: reorder, split, merge, or drop them freely after testing a completed pass. Never rewrite a `COMPLETE` row — append a decimal patch pass instead.

---

## 2. Pass Log

### 2.1 Main passes

| Pass | Date | Status | Evidence |
| --- | --- | --- | --- |
| 0 | `<date>` | `<STATUS>` | `<git init on main, LF enforced, skills verified, foundation files written, http=000>` |
| 1 | `<date>` | `<STATUS>` | `<verbatim gate results>` |
| 2 | `<date>` | `<STATUS>` | `<verbatim gate results>` |
| 3 | `<date>` | `<STATUS>` | `<verbatim gate results>` |
| N | `<date>` | `<STATUS>` | `<verbatim gate results>` |

### 2.2 Decimal patch passes

| Pass | Date | Parent pass | Status | Evidence |
| --- | --- | --- | --- | --- |
| `<n.1>` | `<date>` | `<n>` | `<STATUS>` | `<failing reproduction test, then gate results>` |

---

## 3. Verification Evidence

Paste verbatim terminal output per pass, newest last. Keep only the current pass plus the last two passes here; archive older blocks to `PASS_ARCHIVE.md`.

```text
=== PASS <n> GATE SUMMARY ===
pwd: <verbatim path>
git status --porcelain: <verbatim output, must be clean before the next pass>
npx tsc --noEmit: exit <code>
npm test: exit <code>, <passed> passed / <failed> failed
npm run lint: exit <code>
npm run build: exit <code>
npx playwright test: exit <code>, <passed> passed / <failed> failed
.tmp-* sweep: <no files found>
curl http://127.0.0.1:300<n>: http=000
git commit: <sha> <subject>
```
