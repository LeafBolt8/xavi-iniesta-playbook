# `<project-name>` — Product Requirements Document

> Product vision for both agents. `PRD.md` is written and locked during Pass 0 and is the source of truth for scope: if a requirement is not here, it does not get built.

## 1. Problem Statement

`<Who has the problem, in which situation, and what goes wrong today. Quantify the pain where possible and name the workaround people currently use.>`

## 2. Non-Goals

- `<Explicitly out of scope, so no pass silently expands into it.>`
- `<Out of scope: for example cloud telemetry, external accounts, runtime LLM calls, or remote scanning.>`
- `<Out of scope for this version, deferred to a named future pass.>`

## 3. Target Personas

1. **`<Persona name>` (`<label such as non-technical user>`):** `<what they want, in their own words, and what they must never have to learn>`
2. **`<Persona name>` (`<label such as technical or security-conscious>`):** `<what scriptable or exact behavior they need, including exit codes or output formats>`

## 4. Functional Requirements

- **FR-1 `<Short name>:`** `<observable behavior, inputs, outputs, and limits>`
- **FR-2 `<Short name>:`** `<observable behavior, inputs, outputs, and limits>`
- **FR-3 `<Short name>:`** `<observable behavior, inputs, outputs, and limits>`

## 5. Security & Performance Requirements

- `<Binding, origin, and host constraints; authentication and redaction rules>`
- `<Latency or resource budgets with the constant name that holds each threshold>`
- `<Styling and asset constraints, for example zero raw hex literals outside the token file>`

## 6. Acceptance Criteria

Each criterion must be measurable by a gate command that Iniesta pastes back verbatim.

- **AC-1:** `<command>` exits `<code>` when `<condition>`, and `<code>` when `<other condition>`.
- **AC-2:** All unit, typecheck, lint, production build, and end-to-end gates pass with zero errors and confirmed port teardown (`http=000`).
- **AC-3:** `<user-visible outcome verified in a browser or terminal, including the exact route or command>`
