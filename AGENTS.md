# AGENTS.md — Coding Agent Rules & 14-Week Execution Roadmap

> **Audience:** Google Antigravity (AI Coding Agent) and the 2-student engineering team.  
> **Rule #0:** Before writing or modifying any code, read the canonical specifications in order:
> 1. `docs/PROJECT_CONTEXT.md` (Architecture, locked TypeScript stack, repo layout)
> 2. `docs/SRS_REQUIREMENTS.md` (FRs, NFRs, MoSCoW priorities, Constraints)
> 3. `docs/SCHEMAS_AND_BLUEPRINTS.md` (Zod contracts, SQLite DDL, MCP v1.0, 4 Reference Blueprints)
> 4. `docs/LAB_AND_EVALUATION.md` (Air-gapped Docker lab & evaluation benchmarks)
> 5. `docs/BMP_V1_MASTER_PLAN.md` (Electron desktop handoff plan, milestone status, LLM billing & Git workflow)

---

## 1. Non-Negotiable Coding Invariants

Every pull request, generated file, and refactor **MUST** obey these hard rules:

1. **Full-Stack TypeScript Strictness:** Target Node.js 24 LTS + TypeScript (`strict: true`); keep `.nvmrc` at `22` until `better-sqlite3` and `node-pty` pass Node 24 checks in the Monorepo Scaffold task. Never introduce Python, Go, or shell-script runtimes for core packages.
2. **Zero LLM in Execution (`CON-001`):** Never import LLM SDKs, OpenAI/Gemini/Claude/Ollama clients, or prompt builders inside `packages/microkernel/`, `packages/executor/`, `packages/blocks/`, `packages/mcp-servers/`, `packages/report-compiler/`, `apps/desktop/`, or `apps/workspace-ui/`.
3. **Immutable Microkernel (`CON-002`):** Once `packages/microkernel/` passes its core unit tests (`ScopeGate`, `EventBus`, `TaintEngine`, `UNTRUSTED` delimiter sanitizer, `ProcessGovernor`, and Ledgers), treat it as frozen. Blueprint promotions, new blocks, and new MCP adapters must require **0 edits** to `packages/microkernel/`.
4. **Contract-First Zod Schemas (`NFR-MNT-003`):** Define all DTOs, events, and blueprint contracts in `packages/schemas/` first. Validate all cross-module inputs at runtime with Zod.
5. **No Raw UI Code from Builder (`CON-003`):** `apps/workspace-ui/` (React 19 + Vite + Tailwind CSS + Zustand) renders exclusively from validated JSON Blueprints composed of the 5 pre-built UI Blocks (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`). Tailwind CSS is only for styling those 5 hand-coded blocks internally—never emit raw HTML, CSS, Tailwind strings, or JS from the Builder LLM.
6. **Zero Command Injection (`NFR-SEC-004`, `CON-005`):** All MCP adapters (`packages/mcp-servers/`) must call binaries via `child_process.execFile(..., { shell: false })` with Zod-validated argument arrays. String concatenation into shell commands is strictly forbidden.
7. **Transitive Secret Taint (`FR-MK-009`):** Any DAG edge originating from `CredVault(query)` carries `SECRET_TAINT` transitively through intermediate nodes (e.g., `DataExtractor`). Never allow a tainted path to reach `HTTPClient` or `AuthTester` without an explicit `redAlertApproval: true` `ApprovalGate`.
8. **No Peer-to-Peer Worker IPC (`CON-006`) & Depth Cap = 1 (`CON-007`):** Parallel Ephemeral Workers communicate only via SQLite Blackboard append-only deltas and the Microkernel Event Bus. Workers can never spawn child workers.
9. **Zero Hallucinated Report Evidence (`NFR-OBS-001`):** Stage 1 Report Blueprints may only reference `evidenceId` keys verified in SQLite. Stage 2 Compiler injects raw artifacts from disk after verifying SHA-256 hashes.
10. **Electron Isolation & Core Decoupling (`CON-008`, `FR-DK-001` to `FR-DK-003`):** Every Electron `BrowserWindow` must enforce `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`. Expose only a typed `window.prismBridge` via Preload `contextBridge`, authenticate loopback WebSocket JSON-RPC (and optional Express.js) with a per-launch session token, and never import `electron` inside `packages/*`.
11. **Phased Electron & Native Addon ABI:** Keep `apps/desktop/` as a minimal placeholder during `v0.1.0`; install Electron and Electron Forge starting in `v0.2.0` and rebuild `better-sqlite3` and `node-pty` against Electron's ABI.
12. **SHA-256 Git & CI Hygiene:** Preserve `GIT_DEFAULT_HASH: sha256` and `@v7` action pins in `.github/workflows/*.yml`. Never commit `.env`, `out/`, `.vite/`, `.webpack/`, or `*.asar`.

---

## 2. Explicit "Do Not Implement" List (`WONT-P2`)

Do **not** spend time or tokens building any of the following during BMP v1 unless explicitly unlocked by the team:
* Automated multi-hop SOCKS/SSH internal subnet pivoting (`FR-P2-001`).
* Automated Linux/Windows Privilege Escalation playbooks (`FR-P2-002`).
* Autonomous remote target artifact cleanup agents (`FR-P2-003`).
* Heavy binary-analysis MCPs like headless Ghidra or any MCP beyond `nmap-mcp` and `hydra-mcp` (`FR-P2-004`).
* Static PDF report export (`FR-P2-005`).

---

## 3. Verification Checklist Before Completing Any Task

Before marking a feature or milestone complete, run and verify:
1. **Type Check:** `npm run typecheck` passes with 0 errors across all workspace packages.
2. **Unit & Coverage Tests:** `npm run test` passes, maintaining `>= 85%` line coverage on `packages/microkernel`, `packages/executor`, and `packages/report-compiler`.
3. **Static Invariant Check:** Confirm zero LLM imports outside `packages/orchestrator/`, zero `electron` imports inside `packages/*`, and zero `shell: true` or `exec(` calls in `packages/mcp-servers/`.
4. **UI & Desktop Check (when touching `apps/`):** Run `npm run eval:ui` and `npm run eval:desktop` (Playwright `_electron.launch()`) to confirm `scrollWidth <= clientWidth` across `1280x720` and `2560x1440`, authenticated loopback WebSocket JSON-RPC, and `contextIsolation: true` / `nodeIntegration: false` / `sandbox: true`.
5. **Desktop Packaging Check (for desktop shell changes / `v1.0.0`):** Confirm Electron Forge `package` and `make` finish without native addon `NODE_MODULE_VERSION` errors.

---

## 4. 14-Week Vertical-Slice Milestone Roadmap (2-Student Team)

To avoid building six disconnected layers horizontally, lock a working **Week 6 Vertical Slice** first, then layer autonomy, concurrency, and reporting sequentially on top of a running spine.

| Weeks | Milestone | Track A — `@Prince-Patel84` (Core, Executor, Desktop Shell, MCPs & Lab) | Track B — `@Vishwa7399` (Schemas, Blocks, AI, UI & Reporting) | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **1–2** | **Foundation & Schemas** | SQLite Blackboard DDL & triggers (`packages/microkernel`, dual-reviewed), and `lab/` (3-container air-gapped Docker Compose + `toggle-patch.sh` + `roe-lab.json`). | Co-init TS monorepo (`apps/desktop/` placeholder + Node 24 LTS native-addon check), implement shared Zod contracts in `packages/schemas` (incl. JSON-RPC 2.0 & terminal schemas, dual-reviewed) with unit tests, and set up starter `blueprints/library/` and `concepts/` folders. | `docker compose up` runs isolated; `packages/schemas` and SQLite trigger unit tests pass. |
| **3–4** | **Frozen Microkernel & Desktop Shell** | Implement Two-Layer `ScopeGate` (L3/L4 + DNS pin + L7 proxy), `EventBus`, `TaintEngine`, `UNTRUSTED` delimiter sanitizer, `ProcessGovernor`, `DeconflictionLedger`, and `CleanupLedger` (`packages/microkernel`, dual-reviewed), plus scaffold `apps/desktop` (Electron Main + Preload `contextBridge` + Forge, dual-reviewed). | Scaffold `apps/workspace-ui` (React 19 + Vite + Tailwind + Zustand + WebSocket JSON-RPC) with the 5 UI Blocks. | `eval:scopegate` = 100% block rate; `eval:taint` blocks direct & multi-hop exfil; isolated Electron window boots. |
| **5–6** | **Week 6 Vertical Slice** | Build Deterministic DAG Executor (zero LLM) and authenticated loopback WebSocket JSON-RPC engine server (plus optional Express.js only if needed) in `packages/executor`. | Build native runtime blocks in `packages/blocks` (`HTTPClient`, `DataExtractor`, `CredVault`, `ScopeGate`, `Iterator`, `ConditionFilter`, `ApprovalGate`), wire UI to Executor over WebSocket JSON-RPC, and author hardcoded **`shadow-api-discoverer`** and **`token-harvester`** in `blueprints/library/`. | End-to-end blueprint executes deterministically inside Electron with live UI rendering and 0 LLM calls. |
| **7–8** | **MCPs, PTY & Concurrency** | Build `nmap-mcp` and `hydra-mcp` (`packages/mcp-servers`), Dockerode worker isolation (CPU/RAM caps), `claim_status` locks, and isolated `node-pty` Multiplexer + `.cast` v2 recorder (`packages/executor`). | Build `PortScanner`, `AuthTester`, and `PTYSession` block wrappers (`packages/blocks`), wire `LiveTerminal` (`xterm.js` in `apps/workspace-ui`), and author **`cred-reuse-checker`** + **`live-foothold-cockpit`** in `blueprints/library/`. | `eval:concurrency` >= 30% speedup; `eval:isolation` survives container `SIGKILL`. |
| **9–10** | **2-LLM Orchestrator & Approval UX** | Build Output Distillation (`packages/executor`), engine-side branch pause/cancel, approval-gate batch hooks, hot-reload trigger, Multi-Day Engagement Snapshots, and Playwright `_electron.launch()` desktop security harness (`eval:desktop`). | Build `packages/orchestrator` (Provider Abstraction for `mock`/`ollama`/`gemini`/`openai`/`anthropic` + `ProviderRefusalError` fallback, Planner & Builder LLMs, Structured ID Handoffs, Lazy Tool Loader, 2-Retry Circuit Breaker), Intent-Level Approval Batching in `ApprovalBanner`, 1-Click Promote / Clean Delete, and `eval:ui` overflow checks. | `eval:hotplug` = 0 kernel restarts; Planner fans out Web + SSH and proposes pivot. |
| **11–12** | **Living Report & Retest** | Build Passive Evidence `evidence/` disk persistence with SHA-256 hashing hooks and **1-Click Deterministic Retesting** replay flow (`packages/executor`). | Build Stage 1 Storyteller Blueprint validator (`packages/orchestrator`), Stage 2 Deterministic Report Compiler (`packages/report-compiler`: 6 Report Blocks, `concepts/*.yaml`, bundled offline `asciinema-player`, 3-Mode HTML + Markdown), and wire Electron's native Save dialog. | `eval:report` passes offline with 0 CDN calls and `Verified Remediated` on patched target. |
| **13–14** | **Eval Suite & Defense** | Package cross-platform installers with Electron Forge (`apps/desktop`, dual-reviewed), run core `tests/eval/` suites (`eval:scopegate`, `eval:taint`, `eval:concurrency`, `eval:isolation`, `eval:coverage`, `eval:desktop`), and run baseline comparison. | Polish UI/reporting demo flow, run `eval:hotplug`, `eval:ui`, and `eval:report`, record backup demo video, and finalize BMP report and defense slides. | All 9 Section 5 BMP metrics green; installable app ready for live faculty demo. |