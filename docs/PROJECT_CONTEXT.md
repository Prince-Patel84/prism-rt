# PrismRT (`prism-rt`) — Project Context & Architecture Specification

> **Document Role:** Single source of truth for **PrismRT** architecture, locked technology stack, repository layout, and non-negotiable invariants.  
> **Companion Specs:** `SRS_REQUIREMENTS.md`, `SCHEMAS_AND_BLUEPRINTS.md`, `LAB_AND_EVALUATION.md`, `AGENTS.md`  
> **Academic Scope:** 1-Semester (14-Week) B.Tech Mini Project (BMP v1), 2-student engineering team, advised by Software Engineering and Cybersecurity faculty mentors.

---

## 1. Executive Vision & Problem Statement

### The Core Problem
Traditional penetration testing relies on manual CLI juggling, brittle throwaway scripts, scattered terminal windows, and painful post-engagement report writing. Conversely, naive "AI hacking agents" that keep an LLM inside the execution loop—generating raw shell strings or raw UI code—suffer from command hallucinations, broken layouts, scope violations, prompt-injection hijacks, high token burn, and non-reproducible results.

### The Core Solution
**PrismRT (`prism-rt`)** is a local-first, self-evolving offensive cybersecurity workspace built on a **"Frozen Core + Everything-is-a-Block"** architecture. Inspired by:
- **VS Code Extension Host:** Process isolation and discovery-driven lazy activation.
- **Minecraft (Forge + Redstone):** Reactive event hooks and typed composable blocks.
- **Obsidian:** Local-first SQLite knowledge graph as the single source of truth.
- **Burp Suite:** Glass-box visibility where operators inspect, edit, and approve intrusive actions before execution.

Instead of emitting raw shell commands, loose Python scripts, or raw HTML/CSS, AI agents assemble **validated JSON Blueprints** out of pre-built UI blocks and strictly typed Security/Control blocks, executed deterministically by a zero-LLM engine.

---

## 2. Locked Technology Stack & Monorepo Layout

| Layer | Locked Choice | Why |
| :--- | :--- | :--- |
| **Desktop Framework & Main Process** | Electron (Main Process) | Cross-platform local desktop shell managing window lifecycle and loopback engine startup (introduced in `v0.2.0`) |
| **Secure UI Bridge** | Electron Preload + Context Bridge | Exposes a minimal typed `window.prismBridge` API without leaking Node.js, IPC, SQLite, or Docker handles to the UI |
| **Desktop Packaging** | Electron Forge | Rebuilds native addons (`better-sqlite3`, `node-pty`) for Electron's ABI and creates OS installers in `v1.0.0` |
| **Runtime & Language** | Node.js (target: 24 LTS after dependency check; fallback 22 LTS) + TypeScript (`strict: true`) | Unified language across Microkernel, Executor, UI, and Report Compiler (`.nvmrc` stays `22` until the Monorepo Scaffold task verifies native addons) |
| **Schemas & Contracts** | Zod (`packages/schemas`) + `zod-to-json-schema` | Single source of truth for runtime validation and LLM structured output schemas |
| **Blackboard & Ledgers** | SQLite via `better-sqlite3` (WAL mode) | Local-first, zero external DB servers, fast serialized transactions |
| **Worker Sandboxing** | Docker Engine API (`dockerode`) | Isolated target containers on local bridge `10.10.20.0/24` with strict CPU/RAM caps |
| **Interactive Shells** | `node-pty` (isolated process) + `xterm.js` (UI) | Keeps SSH/reverse shells alive across UI or tool container crashes |
| **Terminal Recording** | Native Asciinema `.cast` v2 writer + bundled `asciinema-player` | Kilobyte-sized replays embedded offline in HTML reports with zero CDN calls |
| **Workspace UI** | React 19 + Vite + Tailwind CSS + Zustand | Sandboxed Electron renderer; Tailwind styles the 5 built-in UI Blocks internally and Zustand holds ephemeral UI state hydrated from SQLite |
| **Communication & Optional HTTP** | WebSocket + JSON-RPC 2.0 (Express.js optional) | Loopback (`127.0.0.1`) bidirectional RPC secured by a per-launch session token; supports remote Kali compute over SSH/WireGuard. Add Express.js only if HTTP artifact endpoints are needed |
| **LLM Provider Layer** | Provider-agnostic adapter (Ollama/vLLM + Gemini/OpenAI/Claude + `mock`) | Config-only switching via `.env` with enforced JSON schema outputs |
| **Testing & Verification** | Vitest (`@vitest/coverage-v8`) + Playwright (`_electron.launch()`) | At least 85% core deterministic coverage + automated desktop E2E and zero-overflow UI checks |
| **Version Control** | Git + GitHub (SHA-256 repo format) | Protected `develop` -> `testing` -> `main` flow with CI invariant checks and automated Releases |

### Canonical Repository Structure
```text
prism-rt/
├── packages/
│   ├── schemas/             # Shared Zod contracts (Blueprints, Events, Blackboard, MCP v1.0, JSON-RPC, Reports)
│   ├── microkernel/         # IMMUTABLE CORE (ScopeGate, ProcessGovernor, TaintEngine, EventBus, Ledgers)
│   ├── executor/            # Deterministic DAG Executor (zero LLM) + Docker Worker Manager + PTY Mux
│   ├── blocks/              # Backend & Control block runtimes + Output Distillation
│   ├── mcp-servers/         # Versioned MCP v1.0 adapters (nmap-mcp, hydra-mcp) using execFile
│   ├── orchestrator/        # 2-LLM Orchestrator (Planner + Builder), Lazy Loader, Provider Layer
│   └── report-compiler/     # Zero-LLM Stage 2 Compiler (6 Report Blocks -> Offline HTML + Markdown)
├── apps/
│   ├── desktop/             # Electron Main Process, Preload + Context Bridge, Electron Forge (placeholder in v0.1.0)
│   └── workspace-ui/        # React 19 + Vite + Tailwind + Zustand Glass-Box UI (5 UI Blocks + xterm.js)
├── blueprints/
│   └── library/             # 4 Pre-Shipped Permanent Reference Blueprints + promoted user blueprints
├── concepts/                # Reusable 3-layer security Concept Explainers (*.yaml)
├── lab/                     # Air-gapped 3-container Docker Compose lab + patched-state toggle
└── docs/                    # PROJECT_CONTEXT.md, SRS_REQUIREMENTS.md, SCHEMAS_AND_BLUEPRINTS.md, etc.
```

---

## 3. Core System Architecture

The system operates on a **2-LLM Orchestrator + Deterministic DAG Executor** model sitting above an immutable **Frozen Microkernel**.

> **Terminology Rule:** Planner and Builder are single-turn LLM Leads (no nested LLM sub-workers in BMP v1). The term **Ephemeral Worker** refers strictly to an isolated, short-lived Docker/sandbox execution worker managed by the Executor and governed by the Microkernel (Depth Cap = 1).

```text
            Operator -> Electron Desktop Shell (apps/desktop: Main + Preload)
                         │ Typed IPC (contextBridge)
                         └── apps/workspace-ui (React 19 + Vite + Tailwind + Zustand)
                                           │ WebSocket JSON-RPC (127.0.0.1 + token)
                                           │
                                           ▼
                     ┌───────────────────────────────────────────┐
                     │           1. PLANNER LLM (Lead)           │
                     │ Strategy, Prioritization, Graph Synthesis │
                     │     (Selects existing library blueprint   │
                     │      OR delegates novel gap to Builder)   │
                     └───────────┬───────────────────┬───────────┘
        "Need novel blueprint"   │                   │  "Execute blueprint"
        (Structured SQLite IDs)  │                   │  (Validated JSON DAG)
                                 ▼                   ▼
              ┌─────────────────────────┐   ┌─────────────────────────────────┐
              │   2. BUILDER LLM (Lead) │   │ 3. DETERMINISTIC DAG EXECUTOR   │
              │ Assembles JSON UI+Logic │   │           (ZERO LLM)            │
              │ Blueprints on Demand    │   │ Runs DAGs across isolated       │
              │ (2-Retry Circuit Break) │   │ parallel Ephemeral Workers/MCPs │
              └────────────┬────────────┘   └────────────────┬────────────────┘
                           │                                 │
                           └───────────────┬─────────────────┘
                                           ▼
┌────────────────────────────────────────────────────────────────────────────────┐
│                      FROZEN MICROKERNEL (Immutable Core)                       │
│ [2-Layer ScopeGate + DNS Pin] [Process Governor (Depth=1)] [Transitive Taint]  │
│ [Operational Event Bus + onHostDegraded Breaker] [Deconfliction & Cleanup Logs]│
└──────────────────────────────────────────┬─────────────────────────────────────┘
                                           │
         ┌─────────────────────────────────┼─────────────────────────────────┐
         ▼                                 ▼                                 ▼
┌─────────────────────┐         ┌─────────────────────┐         ┌─────────────────────┐
│  SQLite Blackboard  │         │  PTY Multiplexer &  │         │   Living Report     │
│ (Attack Knowledge   │         │  Sandboxed MCP Tool │         │   Blueprint Engine  │
│  Graph + Snapshots) │         │  Runners (Docker)   │         │ (Auto-Evidence +    │
│                     │         │                     │         │  Concept Explainers)│
└─────────────────────┘         └─────────────────────┘         └─────────────────────┘
```

---

## 4. Architectural Pillars & Design Decisions

### Pillar 1: The Frozen Microkernel & Deterministic Safety Perimeter
The microkernel (`packages/microkernel`) is **strictly immutable**—AI agents and workers have zero write access to it. All safety guarantees are enforced deterministically in code, never solely via LLM prompts.

1. **Two-Layer RoE `ScopeGate` & DNS IP Pinning:**
   - **Layer 3/4 (Container Network Egress & CIDR Gate):** Docker's `internal: true` bridge network (`redteam_airgap`) + `ScopeGate` in-process CIDR/time-window checks restrict worker sandboxes strictly to authorized RoE IP CIDRs and active engagement time windows (cross-platform across Windows 11, macOS, and Linux without brittle host OS firewall manipulation).
   - **Resolve-Validate-Pin DNS:** Every hostname lookup is resolved once inside `ScopeGate`, verified against the RoE CIDR allowlist and domain whitelist, and pinned to that validated IP for the outbound socket (eliminating DNS rebinding attacks).
   - **Layer 7 (Microkernel Egress Proxy / `HTTPClient` Gate):** All HTTP/HTTPS traffic from `HTTPClient` and web blocks routes through a local microkernel gate that enforces URL-path exclusions (e.g., `/api/billing`), global rate limits, and consecutive HTTP `429`/`403` monitoring.
2. **Process & Sandbox Isolation:**
   - Every target worker and MCP tool runs inside an isolated Docker container with strict CPU/RAM ceilings (default: at most 1 vCPU, 512 MB RAM). Crashed tools never freeze the UI or drop active `node-pty` shells.
3. **Microkernel Process Governor (Concurrency Safety):**
   - **Hard Depth Cap = 1:** Only the Executor (at Planner direction) spawns Ephemeral Workers; Ephemeral Workers **cannot** spawn child workers.
   - **Pool Cap, Budgets & Narrowing:** Enforces a global active worker cap (default 3–6), per-worker step budget, automatic TTL reaping (zero leaked containers), and strict permission narrowing.
4. **Least-Privilege Block Capabilities:**
   - Every block declares explicit capabilities (`network`, `vault`, `filesystem`, `pty`). Attempting any undeclared capability fails immediately with `CapabilityDeniedError`.
5. **Standardized Operational Event Bus & Host Health Circuit Breaker:**
   - Emits typed camelCase lifecycle events: `onHostDiscovered`, `onPortOpen`, `onCredFound`, `onVulnConfirmed`, `onShellOpened`, `onTargetMutated`, and `onHostDegraded`.
   - Repeated HTTP `429`, HTTP `403` WAF blocks, or sudden `Connection Refused` errors emit `onHostDegraded` and automatically pause all sibling workers targeting that host.
6. **Indirect Prompt Injection Defense (Untrusted Delimiters + Transitive Taint Tracking):**
   - All target-derived text (HTTP bodies, headers, banners) is tagged `UNTRUSTED` and wrapped in sanitized delimiter blocks before entering any LLM prompt.
   - **Transitive Data-Flow Policy:** The kernel propagates a `SECRET_TAINT` label across DAG edges from `CredVault(read)` through any intermediate transformation nodes (e.g., `CredVault -> DataExtractor -> HTTPClient`). Any tainted path reaching an outbound network sink is blocked prior to execution unless explicitly approved via a red-alert `ApprovalGate` displaying the exact destination host and payload.
7. **OpSec Deconfliction & Target Cleanup Ledgers:**
   - **Deconfliction Ledger:** Append-only SQLite audit log (`utc_timestamp`, `worker_id`, `source_ip`, `target_ip`, `block_id`, `action_hash`) protected by SQLite triggers blocking `UPDATE`/`DELETE`.
   - **Cleanup Ledger:** Subscribes to `onTargetMutated` to track uploaded artifacts or modified configs and warns the operator before engagement close.

---

### Pillar 2: 2-LLM Orchestration + Deterministic DAG Executor
We intentionally **exclude LLMs from the execution loop**.

- **Planner LLM:** Reads the SQLite Blackboard, decomposes engagement goals into independent target tracks, selects pre-shipped or promoted blueprints first, fans out parallel workers, and synthesizes cross-worker attack paths during fan-in.
- **Builder LLM:** Invoked **only** when no existing library blueprint satisfies a Planner task. Assembles a schema-valid JSON Blueprint (backend DAG + UI layout) from the registered Block Catalog.
- **Deterministic DAG Executor (Zero LLM):** Validates schema conformance, socket types, acyclicity, and transitive taint rules, then executes blueprints topologically across isolated parallel Ephemeral Workers with zero LLM API calls.
- **Structured Blackboard ID Handoffs:** Planner-to-Builder messages pass exact SQLite Entity IDs (e.g., `target_entity_id`, `sample_response_id`) rather than prose summaries.
- **Rebuild Circuit Breaker:** Automatic Planner-to-Builder failure/rebuild loops are hard-capped at **2 retries** before pausing and displaying the exact error diff to the operator.
- **Discovery-Driven Lazy Tool Loading:** Deterministic event activation hooks (e.g., `onPortOpen:22`, `onTech:GraphQL`) keep at most 5–8 relevant block schemas in LLM prompt context.

---

### Pillar 3: "Everything-is-a-Block" Engine & Built-in vs. MCP Boundary
No AI-generated HTML, CSS, or loose scripts on disk. Every custom tool is a single validated JSON Blueprint.

#### Built-in Blocks vs. External MCP Tools
- **Native Runtime Blocks** (`HTTPClient`, `DataExtractor`, `CredVault`, `PTYSession`, plus all 4 Control Blocks) execute directly inside the deterministic TypeScript block runtime with zero external CLI invocations.
- **MCP-Backed Security Blocks** wrap external CLI tools behind versioned MCP Servers (`schema_version: "1.0"`) using parameterized `execFile` (`shell: false`). In BMP v1:
  - `PortScanner` delegates to **`nmap-mcp`** (synchronous XML-parsed scans).
  - `AuthTester` (credential-reuse backend) delegates to **`hydra-mcp`** (asynchronous rate-limited auth jobs emitting progress events).
- LLMs never generate CLI flags or raw shell strings; they emit strictly typed JSON parameters validated against the block/MCP schema.

#### Starter Block Catalog
1. **Pixel-Perfect UI Blocks (5):** Built-in responsive ratios and single-line `ellipsis` truncation:
   - `SplitPane` (`50-50`, `60-40`, `70-30`)
   - `DataTable` (sortable, row-click binding)
   - `InspectorCard` (formatted HTTP/JSON/KV viewer)
   - `LiveTerminal` (`xterm.js` bound to `PTYSession`)
   - `ApprovalBanner` (pinned top bar with Approve / Edit & Approve / Reject)
2. **Typed Backend Security Blocks:**
   - `PortScanner` (backed by `nmap-mcp`)
   - `HTTPClient` (routed through L7 `ScopeGate`)
   - `DataExtractor` (`regex` | `jsonpath` | `jwt_decode`)
   - `CredVault` (`save` | `query`, emits `SECRET_TAINT` on read)
   - `PTYSession` (SSH / shell session bound to `node-pty` + `.cast` recorder)
   - `AuthTester` (backed by `hydra-mcp` / `HTTPClient`)
3. **Control & Safety Blocks:**
   - `ScopeGate` (declarative RoE checkpoint)
   - `Iterator` (bounded rate-limited `map` over a finite list with mandatory `max_iterations` — preserves strict DAG acyclicity)
   - `ConditionFilter` (deterministic branching and exploit verification gate)
   - `ApprovalGate` (pauses execution for `Intrusive` or `SECRET_TAINT` actions)

#### 4 Pre-Shipped Permanent Reference Blueprints
Shipped in `blueprints/library/` to keep the Builder LLM off the common path and serve as UI/integration test fixtures (full DAG/UI schemas defined in `SCHEMAS_AND_BLUEPRINTS.md`):
1. **Shadow API Discoverer:** Discovers unindexed web endpoints from JS bundles/responses and displays them in a `SplitPane` (`DataTable` + `InspectorCard`).
2. **Token Harvester:** Extracts JWTs, API keys, and leaked credentials from responses via `DataExtractor` and saves verified hits to `CredVault`.
3. **Cred Reuse Checker:** Queries `CredVault` (triggering red-alert transitive-taint `ApprovalGate`) and tests credential reuse against discovered services (e.g., SSH or admin login) via `Iterator` + `ConditionFilter`.
4. **Live Foothold Cockpit:** Opens an operator-approved `PTYSession` in `LiveTerminal` alongside an `InspectorCard` of host state while passively recording a `.cast` file.

#### Blueprint Lifecycle & Restricted Escape Hatch
- **Ephemeral by default** (auto-deleted on session close), **1-Click Promote** (hot-loaded into `blueprints/library/` with zero kernel restart), and **Clean Delete**.
- **Restricted `ComputeBlock` (`SHOULD`):** Isolated WASM/ephemeral container escape hatch requiring explicit operator approval; telemetry warns if usage exceeds 20% of tasks.

---

### Pillar 4: Execution Fabric, Blackboard & Glass-Box UX
- **SQLite Attack Knowledge Graph (Shared Blackboard):** Stores Entities (`Host`, `Port`, `Service`, `Endpoint`, `Vulnerability`, `Credential`, `Session`, `Evidence`) and Edges (`Pivot`). Parallel workers write exclusively via microkernel-managed append-only deltas tagged with `worker_id` and respect `claim_status` (`unclaimed`, `in_progress`, `done`) locks. Supports **Multi-Day Engagement Snapshots**.
- **Output Distillation Engine:** Writes raw multi-megabyte tool stdout/stderr to local artifact storage and passes only compact, schema-validated summaries (at most 4,000 tokens) plus `artifact_path` references to LLMs.
- **Local UI / Remote Compute Split:** Frontend connects over WebSocket JSON-RPC so the Executor can run locally in Docker or on a remote Kali host over SSH/WireGuard.
- **Risk-Tiered Intent-Level Approval Batching:** Actions are classified as `Passive`, `Active Non-Destructive`, or `Intrusive`. Concurrent pending intrusive actions targeting the same host/blast radius batch into one inspectable, editable `ApprovalBanner` card, with independent per-branch pause/cancel controls.

---

### Pillar 5: Living Story-Driven Report Engine & 1-Click Retesting
1. **Continuous Passive Evidence Capture (Zero LLM):** Subscribes to the Event Bus to persist structured HTTP diffs, generated SVG attack-path diagrams, and `.cast` terminal replays automatically into `evidence/` and `report_blueprint.json`. Includes 1-click **"Pin to Story"** and **End-of-Day Story Delta** (`SHOULD`).
2. **Two-Bucket Tracking:** Deterministically confirmed breakthroughs (passing `ConditionFilter` / `onVulnConfirmed`) enter the **Living Story Draft**; unsuccessful checks go to the **"Tested & Secure" Coverage Appendix**.
3. **2-Stage Zero-Hallucination Reporting:**
   - **Stage 1 (Storyteller / Planner LLM):** Walks confirmed Attack Graph paths to produce a `Report JSON Blueprint` referencing proof strictly by `evidenceId` and selecting concept IDs.
   - **Stage 2 (Deterministic Report Compiler):** Zero-LLM compiler injecting untouched disk artifacts (verified by SHA-256 hash) into **6 fixed Report Blocks**: `StoryHeaderBlock`, `AttackPathDiagramBlock`, `StoryChapterBlock`, `EvidenceMediaBlock`, `ConceptExplainerBlock`, `RemediationCardBlock`.
4. **3-Layer Concept Explainers & Export Formats:**
   - Reusable `concepts/*.yaml` entries explain concepts across three layers: (1) Plain-English Analogy, (2) Beginner Breakdown + Mini-Diagram, (3) Technical Remediation.
   - Exports **1 Self-Contained Offline Interactive HTML Report** (zero CDN dependencies, instant client-side Reader Mode toggle: `Executive / Manager`, `Learning / Beginner`, `Technical`, plus embedded playable `.cast` terminal replays) and **1 Static Markdown Report**.
5. **1-Click Deterministic Retesting:** Re-executes a finding's saved attack JSON Blueprint against a patched target; if the exploit condition no longer passes, automatically marks the finding `Verified Remediated` and appends a timestamped Retest Record.

---

## 5. BMP v1 Scope Boundaries (14-Week Semester)

### Air-Gapped Local Lab (`lab/`)
- 3 intentionally vulnerable Docker containers on an isolated bridge network (`10.10.20.0/24`) with internet egress disabled.
- Includes a multi-service pivot target (Port `8080` Web API with leaked JS credentials + Port `22` SSH) with a toggleable patched state for 1-Click Retesting, plus a mock prompt-injection server for `NFR-SEC-003` testing.

### Explicitly Deferred to Phase 2 (`WONT-P2`)
- Automated multi-hop SOCKS/SSH internal subnet pivoting.
- Automated Linux/Windows Privilege Escalation playbook suites.
- Autonomous remote target artifact cleanup agents.
- Heavy binary-analysis MCPs (e.g., headless Ghidra) and expanding the MCP catalog beyond Nmap + Hydra.
- Static PDF report generation (optional post-v1 export).

---

## 6. Non-Negotiable Architectural Invariants

1. **Zero LLM in Execution:** No LLM client may be imported or invoked inside `packages/microkernel`, `packages/executor`, `packages/blocks`, `packages/mcp-servers`, `packages/report-compiler`, `apps/desktop`, or `apps/workspace-ui`.
2. **Immutable Microkernel:** Agents and generated blueprints have zero write access to `packages/microkernel` or active RoE policies.
3. **No Raw UI Code Generation:** Builder outputs must contain only validated JSON Blueprints referencing the 5 UI Blocks—never raw HTML, CSS, Tailwind strings, or JavaScript. *(Tailwind CSS is used strictly inside the hand-coded implementations of those 5 UI Blocks, never emitted in Builder JSON.)*
4. **No Loose Scripts on Disk:** Custom tools exist strictly as JSON Blueprints (or operator-approved ephemeral `ComputeBlock` payloads).
5. **No Raw CLI Strings from LLMs:** External tools (`nmap-mcp`, `hydra-mcp`) accept strictly typed JSON parameters and invoke binaries via parameterized `execFile` (`shell: false`).
6. **No Peer-to-Peer Worker Chatter:** Parallel Ephemeral Workers coordinate exclusively through SQLite Blackboard append-only deltas and the Microkernel Event Bus.
7. **Hard Depth Cap = 1:** Ephemeral Workers can never spawn child workers.
8. **Transitive Secret Taint & Zero Hallucinated Proof:** `SECRET_TAINT` propagates across multi-hop DAG edges; Report LLMs may only reference verified `evidenceId` keys.
9. **Electron Security Boundary:** Every `BrowserWindow` must enforce `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`. Expose only a typed `window.prismBridge` via Preload `contextBridge`; never pass raw `ipcRenderer`, Node APIs, SQLite, Docker sockets, or LLM API keys to the renderer.
10. **Headless Core & Native Addon ABI:** Packages under `packages/*` must never import `electron`. Keep core logic runnable under plain Node.js for Vitest, and rebuild native modules (`better-sqlite3`, `node-pty`) via Electron Forge when running or packaging `apps/desktop`.