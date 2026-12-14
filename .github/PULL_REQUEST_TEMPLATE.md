## What Changed
<!-- 1–2 sentences explaining what this PR builds or fixes -->

## Linked Issue
Closes #

## Type of Change
- [ ] `feat` — New feature or block
- [ ] `fix` — Bug fix
- [ ] `chore` / `docs` — Config, CI, or documentation update
- [ ] `release` — Branch promotion (`develop` -> `testing` or `testing` -> `main`)

## PrismRT Architecture & Safety Checklist
- [ ] Correct base branch selected (`develop` for daily work, `testing` for QA, `main` for releases)
- [ ] Zero LLM imports/calls outside `packages/orchestrator` (`CON-001`)
- [ ] No unauthorized edits to `packages/microkernel` (`CON-002`)
- [ ] Electron changes preserve `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`, and `packages/*` contains zero `electron` imports (`CON-008`)
- [ ] No raw HTML/CSS UI generation from Builder LLM (Tailwind used only inside the 5 built-in UI blocks) and no raw CLI string concatenation (`CON-003`, `CON-005`)
- [ ] Relevant `vitest` / `playwright` tests pass locally
- [ ] Updated `docs/` if any schema, event, or requirement changed