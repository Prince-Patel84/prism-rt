# PrismRT (`prism-rt`) — BMP v1 Master Plan & Continuity Guide

> **Purpose of this file:** Single source of truth for **where `prism-rt` stands**, **how it is built**, and **every step required to reach `v1.0.0`**. If you start a new chat, switch laptops, or open this repository in **Antigravity** (either teammate), read this file alongside the 5 canonical specification files to resume immediately with zero lost context.

* **Repository:** `Prince-Patel84/prism-rt` *(uses **SHA-256** 64-character Git commit hashes)*
* **Runtime:** Node.js **`24` LTS (preferred)**, pending Monorepo Scaffold native-addon compatibility checks for `better-sqlite3` and `node-pty` *(currently `22` in `.nvmrc`)* | GitHub Actions Runners: reads `.nvmrc` (currently Node `22`; bumps to `24` after compat check)
* **Schema Standard:** Zod v3 (`zod@^3.24.0`, 2-argument `z.record(z.string(), z.unknown())`) + `zod-to-json-schema`
* **Product Format:** Cross-platform, local-first desktop application (**Electron** + **Electron Forge**) — sandboxed React 19 + Vite + Tailwind CSS + Zustand renderer, Electron Main Process + Preload (`window.prismBridge`), headless local Node.js engine, SQLite (`better-sqlite3` WAL mode), and Docker (`dockerode`)
* **Project Board:** `PrismRT BMP v1` (GitHub Projects)
* **Current SDLC Phase:** End of Sprint 0 → Entering **Phase 4: Implementation (`v0.1.0`)**
* **Immediate Next Step:** **Monorepo Scaffold — `Scaffold TypeScript monorepo & Vitest workspace`** *(includes `apps/desktop/` placeholder & Node 24 LTS native-addon check)*
* **Last Updated:** December 12, 2026

---

## 1. Canonical Specification Files (Read-Only Contracts)

These 5 files (root `AGENTS.md` + 4 files inside `docs/`) govern all technical decisions. CI (`invariant-guard`) **fails any PR** if any of them are missing or renamed:

1. `AGENTS.md` — Coding agent rules, invariants, verification checklist, and 14-week Track A/B roadmap.
2. `docs/PROJECT_CONTEXT.md` — Problem statement, locked desktop stack, repo layout, and architecture pillars.
3. `docs/SRS_REQUIREMENTS.md` — Atomic FRs (`FR-MK`, `FR-EX`, `FR-BK`, `FR-AI`, `FR-RP`, `FR-LB`, `FR-P2`, `FR-DK`), NFRs, and Constraints (`CON-001` to `CON-008`).
4. `docs/SCHEMAS_AND_BLUEPRINTS.md` — Zod v3 contracts, SQLite DDL/triggers, MCP v1.0 schemas, 4 reference blueprints, `concepts/*.yaml`, and Section 6 JSON-RPC 2.0 / Preload / Zustand contracts.
5. `docs/LAB_AND_EVALUATION.md` — Air-gapped 3-container Docker lab (`10.10.20.0/24`, `roe-lab.json` valid through `2027-12-31T00:00:00Z`), 10 prompt-injection fixtures, and all **9** quantitative BMP evaluation suites.

*(The official project and repository name is **`prism-rt` / PrismRT**.)*

---

## 2. System Architecture & Monorepo Layout

`prism-rt` is delivered as a **local-first, cross-platform Electron desktop application** (Linux/Kali, Windows 11, macOS). The **Electron Main Process** (`apps/desktop`) manages window lifecycle, native OS dialogs, and spawns/supervises the headless local **Node.js engine** (`packages/*`). The sandboxed **Renderer Process** (`apps/workspace-ui`) communicates with Main strictly through a typed **Preload + Context Bridge** (`window.prismBridge`) and with the local engine over authenticated loopback **WebSocket + JSON-RPC 2.0** (`127.0.0.1` + per-launch ≥ 256-bit CSPRNG token).

```text
+==============================================================================+
| 1. ELECTRON RENDERER PROCESS (Sandboxed)  --  apps/workspace-ui              |
|    React 19 + Vite + Tailwind CSS (internal) + Zustand (ephemeral UI state)  |
|    5 Pre-Built UI Blocks: SplitPane | DataTable | InspectorCard |            |
|                           LiveTerminal (xterm.js) | ApprovalBanner           |
+=======================+==================================+===================+
                        | Typed IPC (contextBridge:        | ws://127.0.0.1/rpc
                        |  window.prismBridge, dialogs,    | JSON-RPC 2.0 +
                        |  bootstrap token)                | CSPRNG Token
                        v                                  | (opt. Express HTTP)
+=======================+==================================+                   |
| 2. ELECTRON MAIN & PRELOAD  --  apps/desktop             |                   |
|    * BrowserWindow: contextIsolation: true,              |                   |
|      nodeIntegration: false, sandbox: true               |                   |
|    * Supervises headless local Node.js engine            |                   |
|    * Issues per-launch >= 256-bit session token          |                   |
+=======================+==================================+                   |
                        | Process Lifecycle                v
+=======================+==================================+===================+
| 3. LOCAL NODE.JS CORE ENGINE  --  packages/* (Zero `electron` imports)       |
|                                                                              |
|  +---------------------------------+   +----------------------------------+  |
|  | AI PLANNING ZONE (LLM Allowed)  |   | DETERMINISTIC EXECUTION ZONE     |  |
|  | packages/orchestrator           |   | packages/executor + blocks       |  |
|  |                                 |   |                                  |  |
|  |  [Planner LLM] -> [Builder LLM] |   |  [DAG Executor (Topo Sort)]      |  |
|  |  (mock / ollama / gemini /      |   |  (Zero LLM Imports: CON-001)     |  |
|  |   openai / anthropic)           |   |          |                       |  |
|  |       |                 |       |   |          v                       |  |
|  |       +--> [Zod Gate] ----------+-->|  [Parallel Ephemeral Workers]    |  |
|  |         (2-Retry Breaker +      |   |   (claim_status locks, node-pty) |  |
|  |          Refusal Fallback)      |   |          |                       |  |
|  +---------------------------------+   |          v                       |  |
|                  ^                     |  [Backend/Control Blocks +       |  |
|                  | Distilled Deltas    |   MCP Client Adapters]           |  |
|                  | (UNTRUSTED tags,    +----------+-----------------------+  |
|                  |  <= 4,000 tokens)              | Tool Call Intent         |
|                  |                                v                          |
|  +---------------+-----------------+   +----------------------------------+  |
|  | SQLITE BLACKBOARD (WAL Mode)    |<--| FROZEN MICROKERNEL (CON-002)     |  |
|  | better-sqlite3 (.db file)       |   | packages/microkernel             |  |
|  | * Attack Graph (Entities/Edges) |   | * 2-Layer ScopeGate + DNS Pin    |  |
|  | * Worker Locks (claim_status)   |   | * Process Governor (depth = 1)   |  |
|  | * Deconfliction Ledger (Triggers)|  | * Transitive SECRET_TAINT Engine |  |
|  | * Target Cleanup Ledger         |   | * Operational Event Bus          |  |
|  +---------------+-----------------+   +----------+-----------------------+  |
|                  | Read-Only                      | Approved & Scoped        |
|                  v                                | dockerode (Engine API)   |
|  [packages/report-compiler]                       | + MCP JSON-RPC (stdio)   |
|   -> Offline 3-Mode HTML & Markdown               |                          |
+===================================================+==========================+
                                                    |
                                                    v
+==============================================================================+
| 4. SANDBOXED DOCKER LAYER  --  redteam_airgap (10.10.20.0/24, internal: true)|
|                                                                              |
|  +------------------------+  Packets  +-----------------------------------+  |
|  | Ephemeral MCP Workers  |---------->| 3-Container Target Lab (lab/)     |  |
|  |  * nmap-mcp  (sync)    |           |  * target-pivot     (.10 :8080/22)|  |
|  |  * hydra-mcp (async)   |<----------|  * target-prompt-inj (.20 :8081)  |  |
|  +------------------------+           |  * target-jwt-api    (.30 :8082)  |  |
|                                       +-----------------------------------+  |
+==============================================================================+
```

### Canonical Monorepo Layout

```text
prism-rt/
├── .github/
│   ├── CODEOWNERS                   # Dual review on shared/security paths; Track A/B split
│   ├── PULL_REQUEST_TEMPLATE.md     # Safety checklist (CON-001, CON-002, CON-003, CON-005, CON-008)
│   ├── release.yml                  # Auto-changelog label mapping (incl. pkg:desktop)
│   └── workflows/
│       ├── ci.yml                   # invariant-guard, typecheck, unit-tests (SHA-256 + @v7)
│       └── release.yml              # Tag-triggered GitHub Release on main
├── apps/
│   ├── desktop/                     # Electron Main Process, Preload (window.prismBridge) & Forge (placeholder in v0.1.0)
│   └── workspace-ui/                # React 19 + Vite + Tailwind + Zustand renderer (5 UI Blocks + xterm.js)
├── blueprints/
│   └── library/                     # 4 pre-shipped reference blueprints + promoted user blueprints
├── concepts/                        # Reusable 3-layer security Concept Explainers (*.yaml)
├── docs/                            # 4 canonical specs, LEARNING_ROADMAP.md, this master plan
├── lab/                             # Air-gapped 3-container Docker Compose lab (10.10.20.0/24), roe-lab.json, toggle-patch.sh
├── packages/
│   ├── schemas/                     # Shared Zod v3 contracts & TS types (Single source of truth)
│   ├── microkernel/                 # IMMUTABLE CORE: ScopeGate, ProcessGovernor, TaintEngine, EventBus, SQLite Ledgers
│   ├── executor/                    # Deterministic DAG Executor, dockerode workers, MCP clients, node-pty Mux, WS RPC server, Output Distillation
│   ├── blocks/                      # Backend & Control Block runtimes
│   ├── mcp-servers/                 # Versioned MCP v1.0 adapters (nmap-mcp, hydra-mcp) via execFile (shell: false)
│   ├── orchestrator/                # ONLY package permitted to import LLM SDKs (Planner + Builder + LLMProvider)
│   └── report-compiler/             # Zero-LLM Stage 2 compiler (6 Report Blocks -> Offline 3-Mode HTML + Markdown)
├── .env.example                     # Split Planner/Builder provider placeholders (default: mock)
├── .gitignore                       # Ignores node_modules, .env, *.db*, *.cast, out/, .vite/, *.asar, playwright reports
├── .nvmrc                           # Currently 22 (bump to 24 in Monorepo Scaffold only after native-addon compat check)
├── AGENTS.md                        # Canonical coding agent rules & 14-week roadmap
├── package.json                     # npm workspaces root (created in Monorepo Scaffold)
├── tsconfig.base.json               # Strict shared TypeScript config (created in Monorepo Scaffold)
└── vitest.config.ts                 # Shared Vitest workspace config (created in Monorepo Scaffold)
```

---

## 3. Hard Invariants (NEVER Break These)

1. **`CON-001` — Zero LLM in Execution:**
   * Only `packages/orchestrator/` may import LLM SDKs (`@google/genai`, `@google/generative-ai`, `openai`, `@anthropic-ai/sdk`, `ollama`, `langchain`).
   * Imports in all **7** other code directories—`packages/microkernel`, `packages/executor`, `packages/blocks`, `packages/mcp-servers`, `packages/report-compiler`, `apps/desktop`, and `apps/workspace-ui`—are blocked by the `invariant-guard` GitHub Action.
2. **`CON-002` — Immutable / Frozen Microkernel:**
   * Once `packages/microkernel/` passes its core unit tests (`ScopeGate`, `EventBus`, `TaintEngine`, `UNTRUSTED` delimiter sanitizer, `ProcessGovernor`, and Ledgers), treat it as frozen (0 edits required for blueprint promotions, new blocks, or new MCP adapters).
   * The SQLite Deconfliction Ledger enforces append-only history via `BEFORE UPDATE` and `BEFORE DELETE` triggers calling `RAISE(ABORT, ...)`.
3. **`CON-003` — No Raw UI Code Generation:**
   * `apps/workspace-ui/` renders exclusively from validated JSON Blueprints composed of the **5 pre-built UI Blocks** (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`). Tailwind CSS is used strictly inside the hand-coded source of those 5 UI Blocks—never emitted in Builder LLM JSON.
4. **`CON-004` — No Loose Scripts on Disk:**
   * Custom tools exist strictly as JSON Blueprints (ephemeral by default, auto-deleted on session close unless promoted to `blueprints/library/`) or operator-approved ephemeral `ComputeBlock` payloads.
5. **`CON-005` — Zero Command Injection:**
   * All MCP tool wrappers (`packages/mcp-servers/`) accept Zod-validated JSON parameters and invoke binaries strictly via `child_process.execFile(..., { shell: false })`.
6. **`CON-006` & `CON-007` — No Peer-to-Peer Worker IPC & Depth Cap = 1:**
   * Parallel Ephemeral Workers coordinate solely via SQLite Blackboard append-only deltas (`claim_status` locks) and the Microkernel Event Bus. Workers can never spawn child workers.
7. **`CON-008` — Electron Security Boundary & Headless Core Decoupling:**
   * Every Electron `BrowserWindow` **must** enforce `contextIsolation: true`, `nodeIntegration: false`, `webSecurity: true`, and `sandbox: true`.
   * Expose only the minimal typed `window.prismBridge` API via Preload `contextBridge`; never expose raw `ipcRenderer`, Node APIs, `better-sqlite3`, Docker sockets, `node-pty`, or LLM API keys.
   * Authenticate loopback WebSocket JSON-RPC 2.0 (and optional Express.js HTTP) on `127.0.0.1` with a per-launch ≥ 256-bit CSPRNG session token to prevent CSWSH.
   * Packages under `packages/*` must **never** import `electron` so Vitest runs headless in plain Node.js.
8. **Native Addon ABI & Phased Desktop Adoption:**
   * Keep `apps/desktop/` as a minimal placeholder during `v0.1.0`; install Electron and Electron Forge starting in `v0.2.0` and rebuild native bindings (`better-sqlite3`, `node-pty`) against Electron's embedded Node ABI via `@electron/rebuild` / Electron Forge.
9. **SHA-256 Git Repository & CI Hygiene:**
   * Always set `GIT_DEFAULT_HASH: sha256` and pin `@v7` action majors (`actions/checkout@v7`, `actions/setup-node@v7`) in `.github/workflows/*.yml`.
10. **Contract-First & Zero-LLM Automated Tests:**
    * Define/update Zod v3 schemas in `packages/schemas/` first. `npm test` and CI must **never** call live LLM APIs—always use `MockLLMProvider`.

---

## 4. Tech Stack Quick Reference

| Layer | Technology | Key Reason |
| :--- | :--- | :--- |
| **Desktop Framework & Main** | **Electron** (Main Process) | Cross-platform desktop shell (Linux/Kali, Windows 11, macOS); manages lifecycle, dialogs, and engine supervision (added in `v0.2.0`). |
| **Secure UI Bridge** | **Electron Preload + Context Bridge** | Exposes only typed `window.prismBridge` without leaking Node.js or OS handles. |
| **Desktop Packaging** | **Electron Forge** | Rebuilds native addons (`better-sqlite3`, `node-pty`) for Electron's ABI and builds OS installers in `v1.0.0`. |
| **Frontend Renderer** | **React 19 + Vite** | Hosts the 5 pre-built Glass-Box UI Blocks and `xterm.js` inside `apps/workspace-ui`. |
| **Language & Repo** | **TypeScript (`strict: true`)** + **npm Workspaces** | Single language & shared `@prism-rt/schemas` across Main, Preload, Engine, MCPs, and Renderer. |
| **Styling** | **Tailwind CSS** | Dark-mode layout and internal styling of the 5 hand-coded UI Blocks only (`CON-003`). |
| **Client State** | **Zustand** | Ephemeral UI presentation state only; canonical engagement state is hydrated from SQLite via `session.hydrate`. |
| **Backend Runtime** | **Node.js 24 LTS** *(preferred, after Monorepo Scaffold check)* | Headless async runtime for workers, WebSockets, `node-pty`, and MCP JSON-RPC. *(Fallback: Node 22 LTS in `.nvmrc`.)* |
| **Optional HTTP Layer** | **Express.js** *(optional)* | Loopback (`127.0.0.1`) + session token only, if HTTP endpoints are needed for large artifact/export transfers. |
| **Communication** | **WebSocket + JSON-RPC 2.0** *(+ Electron IPC)* | Bidirectional loopback transport for RPC calls, approvals, Blackboard deltas, and terminal I/O. |
| **Database & Ledgers** | **SQLite + `better-sqlite3` (WAL mode)** | Portable single-file local Blackboard, atomic `claim_status` locks, and immutable SQL ledger triggers. |
| **Validation** | **Zod v3 (`zod@^3.24.0`)** + `zod-to-json-schema` | Runtime validation at every IPC, JSON-RPC, MCP, Blueprint, and LLM boundary; drives the 2-retry circuit breaker. |
| **Container Management** | **Docker Engine API + `dockerode`** | Typed programmatic control over ephemeral worker containers on `10.10.20.0/24`. |
| **Terminal Integration** | **`node-pty` + `xterm.js`** | `node-pty` + native Asciinema `.cast` v2 writer in `packages/executor`; `xterm.js` in `LiveTerminal`. |
| **Security Tools** | **`nmap-mcp` + `hydra-mcp`** | Versioned MCP v1.0 wrappers using `execFile(..., { shell: false })`. |
| **AI Integration** | **`mock` / `ollama` / `gemini` / `openai` / `anthropic`** | Provider-agnostic `LLMProvider` in `packages/orchestrator` (+ optional `OPENAI_BASE_URL` for OpenRouter/vLLM). |
| **Testing** | **Vitest** + **Playwright (`_electron.launch()`)** | Fast headless Node unit tests (`>= 85%` core coverage) + Electron E2E, security, and zero-overflow UI checks. |
| **Version Control** | **Git + GitHub** | SHA-256 object format, `develop` → `testing` → `main`, branch protection rulesets, automated Releases. |

---

## 5. Team Split, Labels & Git Workflow (Synced with `.github/CODEOWNERS`)

### Folder Ownership
* **Shared / Dual Review (`@Prince-Patel84 @Vishwa7399`):** `/AGENTS.md`, `/docs/`, `/packages/schemas/`, `/packages/microkernel/`, `/apps/desktop/`, `/.github/`
* **Track A (`@Prince-Patel84`):** `/packages/executor/`, `/packages/mcp-servers/`, `/lab/`
* **Track B (`@Vishwa7399`):** `/packages/blocks/`, `/packages/orchestrator/`, `/packages/report-compiler/`, `/apps/workspace-ui/`, `/blueprints/`, `/concepts/`

### 6 Custom Module Labels
* **`pkg:schemas`** (`#5319E7`) — **Track B (dual review on `main`)** — Zod v3 contracts, JSON-RPC 2.0 / Preload schemas
* **`pkg:desktop`** (`#006B75`) — **Track A (dual review on `main`)** — Electron Main Process, Preload bridge & Electron Forge packaging
* **`pkg:microkernel`** (`#B60205`) — **Track A (dual review on `main`)** — `ScopeGate`, Process Governor, `TaintEngine`, `EventBus`, SQLite DDL & Ledgers
* **`pkg:executor`** (`#D93F0B`) — **Track A** — DAG Executor, `dockerode` workers, MCP adapters, `node-pty` Mux, WS JSON-RPC server, Output Distillation
* **`lab-eval`** (`#1D76DB`) — **Track A** — Air-gapped 3-container Docker lab & 9 quantitative evaluation suites
* **`pkg:ui-blocks`** (`#0E8A16`) — **Track B** — `apps/workspace-ui` (5 UI Blocks, Zustand, `xterm.js`), `packages/blocks` (9 Backend/Control blocks), `packages/orchestrator`, `packages/report-compiler`, `blueprints/library/`, `concepts/`
* Plus default labels: `bug`, `documentation`

### Daily Git Workflow (Feature Work)

```bash
git checkout develop
git pull origin develop
git checkout -b feat/short-task-name   # or fix/... or chore/...
# ... make changes, run npm run typecheck && npm test ...
git add <files>
git commit -m "feat(scope): clear summary"
git push -u origin feat/short-task-name
```

* Open a Pull Request into **`develop`**, wait for all 3 required checks (**`invariant-guard`**, **`typecheck`**, **`unit-tests`**), and by team convention merge using **Squash and merge**.

### Release Promotion Flow (End of Each Milestone)
1. PR: `develop` → `testing` (3 green checks) → by team convention **Create a merge commit** *(do NOT squash)*.
2. PR: `testing` → `main` (3 green checks + **1 teammate approval**) → by team convention **Create a merge commit**.
3. Tag the release on `main` to trigger `.github/workflows/release.yml`:

```bash
git checkout main
git pull origin main
git tag -a v0.1.0 -m "Release v0.1.0 - Foundation & Contracts"
git push origin v0.1.0
```

---

## 6. Current Status — Sprint 0 Exit Checklist

Before starting the Monorepo Scaffold, confirm these setup items are complete on GitHub:

* [x] Repository `prism-rt` created with branches `main`, `testing`, `develop` (SHA-256).
* [x] Baseline config files committed (`.gitignore`, `.env.example`, `.nvmrc`, `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md`).
* [x] 5 canonical spec files updated for the Electron desktop stack (root `AGENTS.md` + 4 files inside `docs/`).
* [x] `PrismRT BMP v1` board, 5 milestones, 6 custom module labels (incl. `pkg:desktop`), and Issues #1–#4 created.
* [x] `.github/workflows/ci.yml` configured for SHA-256 (`@v7` + `GIT_DEFAULT_HASH: sha256`) and all 7 `CON-001` directories.
* [x] `.github/release.yml` and `.github/workflows/release.yml` committed and merged on `chore/sync-electron-stack` → `develop` (PR `#10`).
* [x] `docs/LEARNING_ROADMAP.md` and this file (`docs/BMP_V1_MASTER_PLAN.md`) committed into `docs/` (PR `#10`).
* [ ] Both rulesets (`protect-develop` on `develop` + `testing` with 0 approvals, and `protect-release-branches` on `main` with 1 approval) enforce `invariant-guard`, `typecheck`, and `unit-tests`.
* [ ] `develop` promoted through `testing` into `main` so updated `CODEOWNERS`, PR template, and `release.yml` activate.

---

## 7. Complete Roadmap to `v1.0.0` (BMP v1)

> **Rule for GitHub Issues:** Only create GitHub Issues for the **active milestone** so the Kanban board stays clean.

### Milestone 1: `v0.1.0 — Foundation & Contracts` *(Weeks 1–2 / 3) — ACTIVE*
* **Task 1 [Track B (`@Vishwa7399`) / `pkg:schemas`] — `Scaffold TypeScript monorepo & Vitest workspace` ← START HERE**
  * Verify **Node.js 24 LTS** compatibility with `better-sqlite3` and `node-pty`. If compatible, bump `.nvmrc` from `22` to `24`; otherwise keep `22` and document why.
  * Create root `package.json` (npm workspaces for `packages/*` and `apps/*`, including minimal `apps/desktop` placeholder and `apps/workspace-ui`), strict `tsconfig.base.json`, `vitest.config.ts`, starter folders (`blueprints/library/`, `concepts/`), and confirm `.env.example` uses split `PLANNER_PROVIDER` / `BUILDER_PROVIDER` defaulting to `mock`.
  * Verify `npm run typecheck` and `npm test` execute cleanly locally and in CI.
* **Task 2 [Track B (`@Vishwa7399`) / `pkg:schemas`] — `Implement shared Zod v3 contracts in packages/schemas`** *(dual-reviewed on promotion to `main`)*
  * Pin `zod@^3.24.0` + `zod-to-json-schema`. Implement versioned Zod schemas for RoE Policy, Operational Events, Block Capabilities/Taint, JSON Blueprints (including optional pinned `approvalBanner`), Builder Handoffs, Stage 1 Report Blueprints, MCP v1.0 I/O, and Section 6 JSON-RPC 2.0 & terminal streams (using 2-argument `z.record(z.string(), z.unknown())`).
  * Add Vitest positive/negative unit tests.
* **Task 3 [Track A (`@Prince-Patel84`) / `pkg:microkernel`] — `Build SQLite Attack Knowledge Graph DDL & append-only Ledger triggers`** *(depends on Task 2; dual-reviewed on promotion to `main`)*
  * Implement `better-sqlite3` (WAL mode, `foreign_keys = ON`) DDL for `entities`, `edges`, `target_claims` (`claim_status`), `deconfliction_ledger` (with `BEFORE UPDATE` / `BEFORE DELETE` abort triggers), and `cleanup_ledger`.
  * Add Vitest tests proving `UPDATE`/`DELETE` on `deconfliction_ledger` throws an abort error.
* **Task 4 [Track A (`@Prince-Patel84`) / `lab-eval`] — `Build air-gapped 3-container Docker Compose lab (10.10.20.0/24)`** *(parallel with Task 2/3)*
  * Create `lab/docker-compose.yml` (`redteam_airgap`, `internal: true`), `lab/roe-lab.json` (`endUtc: "2027-12-31T00:00:00Z"`), `lab/toggle-patch.sh`, `target-pivot` (`.10`, `:8080` + `:22` with `PATCHED_MODE`), `target-prompt-inj` (`.20`, `:8081`, 10 seeded payloads + `/waf-429`), and `target-jwt-api` (`.30`, `:8082`).

```text
Monorepo Scaffold (apps/desktop placeholder + Node 24 compat check)
   ├──▶ Zod v3 Schemas ──▶ SQLite DDL & Ledger Triggers
   └──▶ 3-Container Air-Gapped Docker Lab (10.10.20.0/24)  [Parallel]
```

**Definition of Done (`v0.1.0`):** Real `npm run typecheck` and `npm test` pass in CI; `.nvmrc` finalized; Zod v3 and SQLite trigger tests pass; all 3 lab containers communicate on `10.10.20.0/24` with zero internet egress; promoted `develop` → `testing` → `main` and tagged **`v0.1.0`**.

---

### Milestone 2: `v0.2.0 — Frozen Microkernel & Vertical Slice` *(Weeks 3–6)*
*Goal: Complete the core microkernel so it freezes, wrap the UI in a hardened Electron window, and run hardcoded reference blueprints end-to-end—**still zero LLMs**.*

* [ ] **[Track A + Dual Review / `pkg:microkernel`]** Implement Two-Layer `ScopeGate` (L3/L4 egress + Resolve-Validate-Pin DNS + L7 proxy/path exclusions), `EventBus` (incl. `onHostDegraded`), `TaintEngine` (transitive `SECRET_TAINT` propagation), `UNTRUSTED` delimiter sanitizer, and `ProcessGovernor` (`depth = 1`, concurrency cap, TTL reaping). Freeze `packages/microkernel/` once core unit tests pass.
* [ ] **[Track A + Dual Review / `pkg:desktop`]** Scaffold `apps/desktop` (Electron Main Process, Preload `window.prismBridge` with `contextIsolation: true`, `nodeIntegration: false`, `webSecurity: true`, `sandbox: true`, per-launch ≥ 256-bit CSPRNG session token, and Electron Forge dev runner + native rebuild config).
* [ ] **[Track B / `pkg:ui-blocks`]** Scaffold `apps/workspace-ui` (React 19 + Vite + Tailwind CSS + Zustand hydrated via `session.hydrate`) and build the **5 pre-built UI Blocks** (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal` shell, `ApprovalBanner`).
* [ ] **[Track A / `pkg:executor`]** Implement basic Deterministic DAG Executor (Zod, socket types, acyclicity, taint check, topological sort) and authenticated loopback **WebSocket + JSON-RPC 2.0** server (plus optional Express.js only if HTTP artifact endpoints are needed).
* [ ] **[Track B / `pkg:ui-blocks`]** Implement native runtime blocks in `packages/blocks` (`HTTPClient`, `DataExtractor`, `CredVault`, `ScopeGate`, `Iterator`, `ConditionFilter`, `ApprovalGate`) and author Reference Blueprints #1 and #2 (`shadow-api-discoverer`, `token-harvester`) in `blueprints/library/`.
* [ ] **[Definition of Done]** `eval:scopegate` = 100% block rate; `eval:taint` blocks direct & multi-hop exfil; isolated Electron window boots and executes `shadow-api-discoverer` and `token-harvester` against `target-pivot` with live UI rendering and 0 LLM calls. Tag **`v0.2.0`**.

---

### Milestone 3: `v0.3.0 — Parallel Engine, MCPs & PTY` *(Weeks 7–8 / 9)*
*Goal: Real sandboxed security tools managed via `dockerode`, running in parallel with atomic locks and live `node-pty` → `xterm.js` terminal recording.*

* [ ] **[Track A / `pkg:executor`]** Upgrade DAG Executor to parallel Ephemeral Workers using atomic SQLite `claim_status` locks and **`dockerode`** (Docker Engine API, CPU/RAM caps, bound strictly to `10.10.20.0/24`).
* [ ] **[Track A / `pkg:executor`]** Build `nmap-mcp` (sync XML parser) and `hydra-mcp` (async rate-limited auth job) inside `packages/mcp-servers/` using `execFile(..., { shell: false })`.
* [ ] **[Track A / `pkg:executor`]** Build isolated **`node-pty`** Multiplexer + native Asciinema `.cast` v2 writer streaming `terminal.data` / `terminal.resize` / `terminal.exit` over WebSocket JSON-RPC.
* [ ] **[Track B / `pkg:ui-blocks`]** Build `PortScanner`, `AuthTester`, and `PTYSession` block wrappers in `packages/blocks/`, wire **`xterm.js`** inside `LiveTerminal` (`apps/workspace-ui`), and author Reference Blueprints #3 and #4 (`cred-reuse-checker`, `live-foothold-cockpit`) in `blueprints/library/`.
* [ ] **[Definition of Done]** `eval:concurrency` achieves ≥ 30% speedup with 0 SQLite lock errors; `eval:isolation` survives container `SIGKILL` with 0 dropped PTY sessions; red-alert transitive-taint `ApprovalGate` (`redAlertApproval: true`) gates `cred-reuse-checker`; `.cast` files record cleanly. Tag **`v0.3.0`**.

---

### Milestone 4: `v0.4.0 — 2-LLM Orchestrator & Approval UX` *(Weeks 9–10 / 11)*
*Goal: Add the AI planning layer with strict guardrails, refusal fallbacks, hot-plug blueprint lifecycle, and Playwright Electron E2E checks.*

* [ ] **[Track A / `pkg:executor`]** Build Output Distillation Engine in `packages/executor/` (raw stdout/stderr to `evidence/` disk, ≤ 4,000-token Zod summaries + `artifact_path` to LLMs), engine-side branch pause/cancel, approval-gate batch hooks, zero-restart blueprint catalog hot-reload trigger, and Multi-Day Engagement Snapshots.
* [ ] **[Track B / `pkg:ui-blocks`]** Implement `LLMProvider` abstraction in `packages/orchestrator/` with independent Planner/Builder slots supporting `mock`, `ollama`, `gemini`, `openai`, and `anthropic` (+ optional `OPENAI_BASE_URL` for OpenRouter/vLLM), structured JSON outputs via `zod-to-json-schema`, Planner + Builder pipeline with Structured Blackboard ID handoffs, Discovery-Driven Lazy Tool Loading (5–8 blocks max), **2-retry Rebuild Circuit Breaker**, `ProviderRefusalError` fallback routing, prompt caching, SQLite token logging, and optional `MAX_SESSION_TOKENS` cap.
* [ ] **[Track B / `pkg:ui-blocks`]** Implement Intent-Level Approval Batching in `ApprovalBanner`, Ephemeral Blueprint auto-delete lifecycle, and 1-Click Promote / Clean Delete.
* [ ] **[Track A + B / `lab-eval`]** Add **Playwright** E2E tests (`_electron.launch()`, run under `xvfb-run --auto-servernum` on Linux CI) covering `eval:desktop` renderer security assertions (Track A) and `eval:ui` zero-overflow across all 4 reference blueprints at `1280x720` & `2560x1440` (Track B).
* [ ] **[Definition of Done]** `eval:hotplug` = 0 kernel restarts & 0 diff in `packages/microkernel/`; unit tests verify 2-retry breaker and refusal fallback via `MockLLMProvider`; all 4 blueprints pass `eval:ui`. Tag **`v0.4.0`**.

---

### Milestone 5: `v1.0.0 — BMP v1 Final Release` *(Weeks 11–14)*
*Goal: Living story-driven reporting, deterministic retest, Electron Forge packaging, and all 9 quantitative evaluation suites.*

* [ ] **[Track A / `pkg:executor`]** Build Passive Evidence disk persistence (`evidence/` + SHA-256 hashes) and **1-Click Deterministic Retesting** replay flow against `target-pivot` (`PATCHED_MODE=true`).
* [ ] **[Track B / `pkg:ui-blocks`]** Build Stage 1 Storyteller Blueprint validator (`packages/orchestrator/`) referencing strictly verified `evidenceId` keys, and Stage 2 Deterministic Report Compiler (`packages/report-compiler/`: 6 Report Blocks, reusable `concepts/*.yaml`, bundled offline `asciinema-player`, 3-Mode Interactive HTML + Markdown), wired to Electron's native Save dialog (`window.prismBridge.showSaveReportDialog`).
* [ ] **[Track A + Dual Review / `pkg:desktop`]** Configure **Electron Forge** makers to package cross-platform desktop installers (`npm run package --workspace=apps/desktop` & `npm run make --workspace=apps/desktop`) with zero `NODE_MODULE_VERSION` mismatches.
* [ ] **[Track A + B / `lab-eval`]** Run all **9** Section 5 evaluation suites from `docs/LAB_AND_EVALUATION.md` (`eval:scopegate`, `eval:taint`, `eval:hotplug`, `eval:concurrency`, `eval:isolation`, `eval:ui`, `eval:coverage` ≥ 85%, `eval:report`, `eval:desktop`), plus optional naive LLM baseline comparison.
* [ ] **[Shared / `documentation`]** Finalize `README.md`, demo script, backup demo video, and defense report/slides.
* [ ] **[Definition of Done]** All 9 BMP metrics green inside the packaged desktop app, zero open `MUST` bugs, promoted `develop` → `testing` → `main`, and tagged **`v1.0.0`**.

---

## 8. LLM Strategy, Refusal Defense & India Billing Plan

### `.env` Provider Pattern (Synced with `.env.example`)

```env
# Providers: mock | ollama | gemini | openai | anthropic
PLANNER_PROVIDER=gemini
PLANNER_MODEL=gemini-3.8-flash
BUILDER_PROVIDER=gemini
BUILDER_MODEL=gemini-3.1-flash-lite

# Optional automatic fallback on ProviderRefusalError (format: provider:model)
# PLANNER_FALLBACK_1=ollama:qwen3.5:4b
# BUILDER_FALLBACK_1=ollama:qwen3.5:4b
# Optional session token guard
# MAX_SESSION_TOKENS=150000
# Optional OpenAI-compatible gateway override (e.g., OpenRouter / vLLM)
# OPENAI_BASE_URL=
```

### Recommended Models (as of December 2026)
* **Automated Tests / CI:** `PLANNER_PROVIDER=mock` / `BUILDER_PROVIDER=mock` (₹0).
* **Offline Local (6 GB VRAM laptop):** `qwen3.5:4b` (or `qwen2.5-coder:3b`) via Ollama. *(Avoid 8B–14B on 6 GB VRAM due to KV-cache overflow with Zod schemas.)*
* **Daily Dev & Public CTFs (Free Tier):** Google AI Studio Free Tier — `gemini-3.8-flash` or `gemini-4-hydrogen` (Planner) + `gemini-3.1-flash-lite` or `3.5-flash-lite` (Builder) (₹0).
* **Paid Tier / Final Demo (India UPI):** One-time **₹500–₹1,000 UPI prepaid top-up** on Google Cloud India (avoids Free Tier 429 rate limits and disables data logging).
  * *Daily CTF Paid Estimate (~45 boxes/mo, incl. 18% GST at ₹92.64/USD):* ~₹275–₹500/mo on Gemini Flash + Flash-Lite (or ~₹940–₹1,235/mo with `gemini-4-neon` / `gemini-4-carbon` flagship Planner).
  * *Dates to note:* `gemini-4-argon` deprecates Dec 15, 2026 (do not hardcode); `gemini-3.8-flash` half-price promo ends Dec 31, 2026.
* **Future Alternative (International Card):** OpenRouter via `OPENAI_BASE_URL` (`DeepSeek V4.1-Flash` / `Mistral Large 4` / `Grok 4.3`) or direct OpenAI / Anthropic keys (~₹135–₹625/mo).

### 4 Defenses Against LLM Safety Refusals
1. **Audit Framing & Scope Anchor:** System prompts declare `ScopeGate` lab authorization (`10.10.20.0/24`), use security-audit terminology, and enforce Structured Outputs.
2. **Explicit `ProviderRefusalError`:** Inspect API refusal flags (e.g., Gemini `finishReason: "SAFETY" | "PROHIBITED_CONTENT"`) and throw `ProviderRefusalError`—never waste the 2-retry Zod loop re-sending a refused prompt to the same model.
3. **Automatic Fallback Chain:** Catch `ProviderRefusalError`, log it to the audit trail, and retry that turn on `FALLBACK_1` (low-refusal cloud model or local Ollama).
4. **Glass-Box Manual Override:** Load a blueprint from `blueprints/library/` or edit the JSON Blueprint manually in the UI and click **Approve & Run** (100% deterministic, zero LLM needed).

---

## 9. Just-in-Time Learning Sync

See `docs/LEARNING_ROADMAP.md` for curated YouTube tutorials. Learn only what the active milestone requires:

* **Before `v0.1.0`:** Phase 1 (#1–#5: Async JS, TypeScript strict, Node.js, Zod v3, Vitest) + Track A adds SQLite triggers (#6) and Docker Compose (#7).
* **Before `v0.2.0`:** WebSockets & JSON-RPC 2.0 (#8) + Track A adds Electron / Preload / Context Bridge (#14); Track B adds React 19 (#11), Tailwind CSS (#12), and Zustand (#13).
* **Before `v0.3.0`:** Track A adds `dockerode` (#9), MCP (#10), and `node-pty` (#15); Track B adds `xterm.js` (#15).
* **Before `v0.4.0`:** Track A + Track B add Playwright for Electron (`_electron.launch()`) (#16).
* **Before `v1.0.0`:** Track A adds Electron Forge packaging & native addon rebuilding (#17).

---

## 10. Quick-Start Prompt for Antigravity / New Chats

Whenever either teammate opens `prism-rt` in **Antigravity** (or starts a fresh AI chat), paste this prompt:

> *"Read `AGENTS.md`, `docs/BMP_V1_MASTER_PLAN.md`, and the relevant canonical spec in `docs/`. Follow all hard invariants—especially `CON-001` (zero LLM imports outside `packages/orchestrator/`: blocked in `packages/microkernel`, `packages/executor`, `packages/blocks`, `packages/mcp-servers`, `packages/report-compiler`, `apps/desktop`, and `apps/workspace-ui`), `CON-002` (immutable microkernel), `CON-003` (only the 5 pre-built UI Blocks in JSON; Tailwind internal only), `CON-005` (`execFile` with `shell: false`), `CON-008` (Electron `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, typed `window.prismBridge`, zero `electron` imports in `packages/*`), Zod v3 (`zod@^3.24.0`, 2-arg `z.record`), and SHA-256 Git/CI rules (`actions/checkout@v7` + `GIT_DEFAULT_HASH: sha256`). Check the active milestone and `git log -n 5 --oneline`, then tell me the next incomplete issue and walk me through implementing it step by step on a new branch off `develop`. Explain any TypeScript/Node.js concepts simply since I am still learning JavaScript."*