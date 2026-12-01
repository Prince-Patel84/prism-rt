# AGENTS.md — Coding Agent Rules & 14-Week Execution Roadmap

> **Audience:** Google Antigravity (AI Coding Agent) and the 2-student engineering team.  
> **Rule #0:** Before writing or modifying any code, read the canonical specifications in order:
> 1. `PROJECT_CONTEXT.md` (Architecture, locked TypeScript stack, repo layout)
> 2. `SRS_REQUIREMENTS.md` (FRs, NFRs, MoSCoW priorities, Constraints)
> 3. `SCHEMAS_AND_BLUEPRINTS.md` (Zod contracts, SQLite DDL, MCP v1.0, 4 Reference Blueprints)
> 4. `LAB_AND_EVALUATION.md` (Air-gapped Docker lab & evaluation benchmarks)

---

## 1. Non-Negotiable Coding Invariants

Every pull request, generated file, and refactor **MUST** obey these hard rules:

1. **Full-Stack TypeScript Strictness:** Use Node.js 22 LTS + TypeScript (`strict: true`). Never introduce Python, Go, or shell-script runtimes for core packages.
2. **Zero LLM in Execution (`CON-001`):** Never import LLM SDKs, OpenAI/Gemini/Ollama clients, or prompt builders inside `packages/executor/`, `packages/blocks/`, or `packages/report-compiler/`.
3. **Immutable Microkernel (`CON-002`):** Once `packages/microkernel/` passes Phase 1 unit tests, treat it as frozen. Blueprint promotions, new blocks, and new MCP adapters must require **0 edits** to `packages/microkernel/`.
4. **Contract-First Zod Schemas (`NFR-MNT-003`):** Define all DTOs, events, and blueprint contracts in `packages/schemas/` first. Validate all cross-module inputs at runtime with Zod.
5. **No Raw UI Code from Builder (`CON-003`):** `apps/workspace-ui/` renders exclusively from validated JSON Blueprints composed of the 5 pre-built UI Blocks (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`). Never emit raw HTML, CSS, Tailwind strings, or JS from the Builder LLM.
6. **Zero Command Injection (`NFR-SEC-004`, `CON-005`):** All MCP adapters (`packages/mcp-servers/`) must call binaries via `child_process.execFile(..., { shell: false })` with Zod-validated argument arrays. String concatenation into shell commands is strictly forbidden.
7. **Transitive Secret Taint (`FR-MK-009`):** Any DAG edge originating from `CredVault(query)` carries `SECRET_TAINT` transitively through intermediate nodes (e.g., `DataExtractor`). Never allow a tainted path to reach `HTTPClient` or `AuthTester` without an explicit `redAlertApproval: true` `ApprovalGate`.
8. **No Peer-to-Peer Worker IPC (`CON-006`) & Depth Cap = 1 (`CON-007`):** Parallel Ephemeral Workers communicate only via SQLite Blackboard append-only deltas and the Microkernel Event Bus. Workers can never spawn child workers.
9. **Zero Hallucinated Report Evidence (`NFR-OBS-001`):** Stage 1 Report Blueprints may only reference `evidenceId` keys verified in SQLite. Stage 2 Compiler injects raw artifacts from disk after verifying SHA-256 hashes.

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
3. **Static Invariant Check:** Confirm zero LLM imports in `packages/executor`, `packages/blocks`, and `packages/report-compiler`, and zero `shell: true` or `exec(` calls in `packages/mcp-servers`.
4. **UI Overflow Check (when touching `apps/workspace-ui`):** Run `npm run eval:ui` (Playwright) to confirm `scrollWidth <= clientWidth` across `1280x720` and `2560x1440`.

---

## 4. 14-Week Vertical-Slice Milestone Roadmap (2-Student Team)

To avoid building six disconnected layers horizontally, lock a working **Week 6 Vertical Slice** first, then layer autonomy, concurrency, and reporting sequentially on top of a running spine.

| Weeks | Milestone | Student A (Core & Security) | Student B (UI, Lab & Reporting) | Exit Gate |
| :--- | :--- | :--- | :--- | :--- |
| **1–2** | **Foundation & Schemas** | Init TS monorepo, `packages/schemas` (all Zod contracts), SQLite Blackboard DDL + immutability triggers. | Build `lab/` (3-container air-gapped Docker Compose + `toggle-patch.sh` + `roe-lab.json`). | `docker compose up` runs isolated; `packages/schemas` unit tests pass. |
| **3–4** | **Frozen Microkernel** | Implement Two-Layer `ScopeGate` (L3/L4 + DNS pin + L7 proxy), `EventBus`, `TaintEngine`, `ProcessGovernor`, and `DeconflictionLedger`. | Scaffold `apps/workspace-ui` (React + Vite + WebSocket RPC) and build the 5 pre-built UI Blocks (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`). | `eval:scopegate` = 100% block rate; `eval:taint` blocks direct & multi-hop exfil. |
| **5–6** | **Week 6 Vertical Slice** | Build Deterministic DAG Executor (zero LLM), `HTTPClient`, `DataExtractor`, `CredVault`, `ScopeGate`, `Iterator`, `ConditionFilter`, `ApprovalGate`. | Wire UI to Executor over WebSocket; run hardcoded **`shadow-api-discoverer`** and **`token-harvester`** against `target-pivot`. | End-to-end blueprint executes deterministically with live UI rendering and 0 LLM calls. |
| **7–8** | **MCPs, PTY & Concurrency** | Build `nmap-mcp` (`PortScanner`), `hydra-mcp` (`AuthTester`), Dockerode worker isolation (CPU/RAM caps), and `claim_status` locks. | Build isolated `node-pty` Multiplexer, `.cast` v2 recorder, `LiveTerminal` (`xterm.js`), and run **`cred-reuse-checker`** + **`live-foothold-cockpit`**. | `eval:concurrency` >= 30% speedup; `eval:isolation` survives container `SIGKILL`. |
| **9–10** | **2-LLM Orchestrator** | Build Provider Abstraction (Ollama + Cloud), Planner LLM, Builder LLM, Structured ID Handoffs, Lazy Tool Loader, and 2-Retry Circuit Breaker. | Build Intent-Level Approval Batching in `ApprovalBanner`, Ephemeral Blueprint lifecycle, and 1-Click Promote / Clean Delete. | `eval:hotplug` = 0 kernel restarts; Planner fans out Web + SSH and proposes pivot. |
| **11–12** | **Living Report & Retest** | Build Passive Evidence Recorder (`evidence/` + SHA-256 hashes), Stage 1 Storyteller Blueprint validator, and 1-Click Deterministic Retesting. | Build Stage 2 Deterministic Report Compiler (6 Report Blocks, `concepts/*.yaml`, bundled offline `asciinema-player`, 3-Mode HTML + Markdown). | `eval:report` passes offline with 0 CDN calls and `Verified Remediated` on patched target. |
| **13–14** | **Eval Suite & Defense** | Run full `tests/eval/` suite (`eval:scopegate` through `eval:report`), verify `>= 85%` core coverage, and run baseline comparison. | Polish demo flow, record backup demo video, finalize BMP report and faculty defense slides. | All 8 Section 5 BMP metrics green; ready for live faculty demo. |