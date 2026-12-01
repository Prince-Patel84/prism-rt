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
- [ ] Zero LLM calls inside `packages/executor`, `packages/blocks`, or `packages/report-compiler`
- [ ] No unauthorized edits to `packages/microkernel`
- [ ] No raw HTML/CSS UI generation and no raw CLI string concatenation
- [ ] Relevant `vitest` / `playwright` tests pass locally
- [ ] Updated `docs/` if any schema, event, or requirement changed