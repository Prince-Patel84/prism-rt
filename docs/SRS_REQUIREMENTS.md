# PrismRT (`prism-rt`) — Software Requirements Specification (FRs & NFRs)

> **Reference Context:** `PROJECT_CONTEXT.md`  
> **Standards Applied:** IEEE/ISO/IEC 29148 (Requirements Engineering) & ISO/IEC 25010 (Software Quality Model)  
> **Target Audience:** Antigravity (AI Coding Agent), Engineering Team, Software Engineering & Cybersecurity Faculty Mentors  
> **Scope Window:** 1-Semester (14-Week) B.Tech Mini Project (BMP v1)

---

## 1. Requirements Engineering Rules & Conventions

To ensure zero ambiguity for automated code generation, unit testing, and academic evaluation, every requirement in this document obeys six strict rules:

1. **Atomic:** Each requirement ID specifies exactly one testable behavior or quality attribute.
2. **Normative Language (RFC 2119):**
   * **SHALL:** Mandatory requirement for BMP v1 acceptance.
   * **SHOULD:** Strongly recommended requirement; may only be omitted with explicit justification.
   * **MAY:** Optional enhancement.
3. **MoSCoW Prioritization:**
   * `MUST` — Core BMP v1 deliverable; system fails acceptance if missing.
   * `SHOULD` — High-value BMP v1 feature; implemented once `MUST` items pass.
   * `COULD` — Stretch goal for BMP v1 if schedule permits.
   * `WONT-P2` — Explicitly deferred to Phase 2; **Antigravity SHALL NOT implement these during BMP v1** to prevent scope creep.
4. **Verifiable:** Every requirement defines a concrete **Verification Method** (`Unit`, `Integration`, `Security`, `Benchmark`, `Inspection`) and measurable **Acceptance Criteria**.
5. **Strict FR vs. NFR Separation:**
   * **FRs (Section 2)** define *what* the system does (inputs, state transitions, behaviors, outputs).
   * **NFRs (Section 3)** define *how well* the system performs (security, reliability, latency, usability, maintainability, portability, auditability).
   * **Constraints (Section 4)** define non-negotiable architectural invariants inherited from `PROJECT_CONTEXT.md`.
6. **Traceability:** Every requirement ID (`FR-*`, `NFR-*`, `CON-*`) maps directly to test suites and BMP evaluation metrics in Section 5.

---

## 2. Functional Requirements (FRs)

### 2.1 Frozen Microkernel, Safety Perimeter & Governance (`FR-MK`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-MK-001** | `MUST` | The Microkernel **SHALL** load an engagement-level Rules of Engagement (RoE) policy configuration defining authorized IP CIDRs, domain whitelists, explicit host/URL exclusions, allowed testing time windows, and global rate limits before allowing any execution. | **Unit / Integration:** Attempting to start an engagement without a valid RoE config raises a blocking `RoEConfigError`. |
| **FR-MK-002** | `MUST` | The `ScopeGate` module **SHALL** enforce RoE boundaries across two layers: (a) an L3/L4 container egress boundary (Docker `internal: true` network + `ScopeGate` CIDR/time-window gate) with Resolve-Validate-Pin DNS enforcing authorized IP CIDRs, domain whitelists, and active time windows cross-platform; and (b) an L7 Microkernel Egress Proxy / `HTTPClient` gate enforcing URL-path exclusions (e.g., `/api/billing`) and global rate limits. | **Security Test:** Deliberate requests to out-of-scope IPs, DNS-rebinding hosts, excluded URL paths, and outside time windows are dropped and logged with `ScopeViolationError`. |
| **FR-MK-003** | `MUST` | The Microkernel **SHALL** enforce explicit capability declarations (`network`, `vault`, `filesystem`, `pty`) for every registered block and reject execution of any block attempting an undeclared capability. | **Unit Test:** A block declaring `vault: none` attempting to query `CredVault` is terminated with `CapabilityDeniedError`. |
| **FR-MK-004** | `MUST` | The Microkernel **SHALL** provide a typed Operational Event Bus supporting publish/subscribe hooks for `onHostDiscovered`, `onPortOpen`, `onCredFound`, `onVulnConfirmed`, `onShellOpened`, `onTargetMutated`, and `onHostDegraded`. | **Integration Test:** Publishing any event delivers Zod-validated JSON payloads to all subscribed listeners in deterministic order. |
| **FR-MK-005** | `MUST` | The Microkernel **SHALL** emit an `onHostDegraded` event and automatically pause all sibling Ephemeral Workers targeting a host when repeated HTTP `429`, HTTP `403` WAF blocks, or sudden `Connection Refused` errors exceed a configurable threshold. | **Integration Test:** Simulated mock server returning 5 consecutive HTTP `429` responses triggers `onHostDegraded` and pauses 2 concurrent workers targeting that host. |
| **FR-MK-006** | `MUST` | The Microkernel Process Governor **SHALL** manage an Ephemeral Worker Pool (isolated Docker execution sandboxes) that enforces a hard spawn depth cap of 1 (Executor may spawn Ephemeral Workers; Ephemeral Workers **SHALL NOT** spawn child workers). | **Unit Test:** Any Ephemeral Worker invoking `spawn_worker()` is rejected with `MaxDepthExceededError`. |
| **FR-MK-007** | `MUST` | The Microkernel Process Governor **SHALL** enforce a global active worker concurrency cap, per-worker step budget, automatic Time-To-Live (TTL) termination, and permission narrowing (child permissions are a strict subset of parent permissions). | **Integration Test:** Attempting to spawn workers above `max_concurrency` queues or rejects excess requests; timed-out workers are forcefully destroyed via Dockerode with 0 leaked containers. |
| **FR-MK-008** | `MUST` | The Microkernel **SHALL** tag all target-derived data (HTTP responses, headers, banners, file contents) as `UNTRUSTED` and wrap it in strict isolation delimiters prior to inclusion in any LLM prompt. | **Unit Test:** Prompt builder test confirms untrusted target payloads always appear inside immutable delimiter boundaries with escape sanitization. |
| **FR-MK-009** | `MUST` | The Microkernel Data-Flow Policy Engine **SHALL** perform **transitive taint propagation** (`SECRET_TAINT`) across DAG edges starting from `CredVault(read)` through any intermediate nodes (e.g., `CredVault -> DataExtractor -> HTTPClient`) and block any tainted flow reaching an outbound network sink unless explicitly authorized via a red-alert `ApprovalGate` displaying the exact destination host and payload. | **Security Test:** Both direct (`CredVault -> HTTPClient`) and multi-hop (`CredVault -> DataExtractor -> HTTPClient`) unapproved exfiltration blueprints are rejected before execution; legitimate *Cred Reuse Checker* runs proceed only after explicit red-alert approval. |
| **FR-MK-010** | `MUST` | The Microkernel **SHALL** maintain an append-only OpSec Deconfliction Ledger recording `(utc_timestamp, worker_id, source_ip, target_ip, block_id, action_hash)` for every executed security block. | **Integration Test:** Executing a 3-block DAG writes exactly 3 immutable rows in SQLite; `UPDATE`/`DELETE` operations on the ledger table are blocked by SQLite trigger rules. |
| **FR-MK-011** | `SHOULD` | The Microkernel **SHALL** maintain a Target Cleanup Ledger that subscribes to `onTargetMutated` events, logs `(host, artifact_type, path_or_account, cleanup_status)`, and warns the operator of uncleaned artifacts before closing an engagement. | **Integration Test:** Emitting `onTargetMutated` populates the ledger and blocks final engagement closure until marked cleaned or explicitly acknowledged. |

---

### 2.2 Deterministic DAG Executor, State Blackboard, MCP Fabric & PTY (`FR-EX`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-EX-001** | `MUST` | The Deterministic DAG Executor **SHALL** validate every incoming JSON Blueprint for Zod schema conformance, typed socket compatibility between connected nodes, transitive taint compliance, and acyclicity (absence of directed cycles) before execution. | **Unit Test:** Cyclic graphs (`A -> B -> A`) and mismatched socket types (`OpenPort -> HTTPResponse`) fail validation with explicit error paths before any block runs. |
| **FR-EX-002** | `MUST` | The Deterministic DAG Executor **SHALL** execute validated blueprints topologically across isolated parallel Docker Ephemeral Workers using pure deterministic TypeScript code with zero LLM invocations during execution. | **Unit / Integration Test:** Running a multi-node blueprint completes with 0 LLM API calls logged and produces identical outputs on repeated deterministic mock inputs. |
| **FR-EX-003** | `MUST` | The Executor **SHALL** isolate worker runtime failures by catching tool or container exceptions inside each Ephemeral Worker and returning a structured `WorkerError(worker_id, reason, recoverable)` payload without aborting sibling parallel branches. | **Integration Test:** Force-crashing Worker 1 during a 2-worker parallel run returns `WorkerError` for Worker 1 while Worker 2 finishes cleanly. |
| **FR-EX-004** | `MUST` | The system **SHALL** store all engagement state in a local-first SQLite Attack Knowledge Graph (Shared Blackboard via `better-sqlite3` in WAL mode) supporting Entities (`Host`, `Port`, `Service`, `Endpoint`, `Vulnerability`, `Credential`, `Session`, `Evidence`) and directed Edges (including `Pivot` edges). | **Integration Test:** Full CRUD and graph-traversal queries resolve multi-hop attack paths (`Host -> Port -> Endpoint -> Credential -> Session`) locally without external DB servers. |
| **FR-EX-005** | `MUST` | Parallel Ephemeral Workers **SHALL** write findings to the Shared Blackboard exclusively via microkernel-managed append-only deltas tagged with `worker_id`, and **SHALL** honor target `claim_status` (`unclaimed`, `in_progress`, `done`) locks to prevent duplicate work. | **Concurrency Test:** Two parallel workers requesting the same target receive only one active claim; concurrent findings append cleanly with zero lost updates. |
| **FR-EX-006** | `SHOULD` | The Shared Blackboard **SHALL** support saving and restoring Multi-Day Engagement Snapshots (active graph state, target claims, token statuses, active blueprint tabs, and session metadata) across application restarts. | **Integration Test:** Closing and reopening the workspace restores all graph entities, living report drafts, and panel layouts cleanly. |
| **FR-EX-007** | `MUST` | The Output Distillation Engine **SHALL** persist raw tool stdout/stderr payloads to local disk storage and return only compact, Zod-validated semantic summaries plus `artifact_path` references to LLM agents. | **Integration Test:** A 5 MB simulated scan output is saved to disk while the distilled summary returned to the Planner stays within the configured token budget. |
| **FR-EX-008** | `MUST` | External security tools **SHALL** be exposed as versioned MCP Servers (`schema_version: "1.0"`) accepting strictly typed JSON-RPC input parameters and returning normalized typed JSON outputs, supporting both synchronous calls (`nmap-mcp`) and asynchronous background jobs with progress events (`hydra-mcp`). | **Integration Test:** Both `nmap-mcp` (sync XML parser) and `hydra-mcp` (async rate-limited auth job) pass contract tests against the local Docker lab. |
| **FR-EX-009** | `MUST` | The PTY Session Multiplexer **SHALL** host interactive shell sessions (SSH / reverse shells) using `node-pty` in a process isolated from the UI, supporting bi-directional WebSocket streaming for seamless human-agent terminal handoff. | **Integration Test:** Opening an SSH session to a lab container allows keyboard input via `LiveTerminal` (`xterm.js`) while streaming output simultaneously to subscribed `DataExtractor` blocks. |
| **FR-EX-010** | `MUST` | The PTY Session Multiplexer **SHALL** automatically record active terminal sessions to local timestamped Asciinema `.cast` v2 files for passive evidence capture and report replay. | **Integration Test:** Running commands inside an active PTY session generates a valid `.cast` v2 file playable in the offline HTML report player. |
| **FR-EX-011** | `SHOULD` | The system **SHALL** decouple the Electron renderer (`apps/workspace-ui`) from the execution engine via authenticated loopback WebSocket JSON-RPC (`127.0.0.1`), and **MAY** add an Express.js HTTP layer strictly if artifact/export endpoints are needed (allowing local Docker or remote Kali compute over SSH/WireGuard). | **Integration Test:** Renderer connects to an Executor instance with a valid session token and streams live state and PTY I/O cleanly. |

---

### 2.3 Everything-is-a-Block Engine & Blueprint Lifecycle (`FR-BK`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-BK-001** | `MUST` | The UI Engine **SHALL** provide the 5 pre-built, responsive React 19 UI Blocks (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`), styled internally with Tailwind CSS and holding ephemeral client state in Zustand (canonical state hydrated from SQLite), instantiated exclusively from validated JSON Blueprint layout specifications. | **Integration / UI Test:** All 5 blocks render cleanly from JSON blueprints with built-in symmetric ratios (`50-50`, `60-40`, `70-30`), row-click data binding, and single-line ellipsis truncation. |
| **FR-BK-002** | `MUST` | The Security Engine **SHALL** provide typed Backend Security Blocks (`PortScanner` backed by `nmap-mcp`, `HTTPClient`, `DataExtractor`, `CredVault`, `PTYSession`, plus `AuthTester` for credential reuse) with standardized Zod input/output schemas. | **Unit / Integration Test:** Backend blocks pass typed input validation, emit schema-valid outputs, and chain cleanly inside the 4 pre-shipped reference blueprints (*Shadow API Discoverer*, *Token Harvester*, *Cred Reuse Checker*, *Live Foothold Cockpit*). |
| **FR-BK-003** | `MUST` | The Control Engine **SHALL** provide Control/Safety Blocks (`ScopeGate`, `Iterator`, `ConditionFilter`, `ApprovalGate`). `Iterator` **SHALL** operate strictly as a bounded, rate-limited `map` over a finite input list with a mandatory `max_iterations` parameter to preserve DAG acyclicity. | **Unit Test:** `Iterator` enforces configured rate limits and rejects missing/exceeded `max_iterations`; `ConditionFilter` drops non-matching records; `ApprovalGate` halts execution until an external approval signal arrives. |
| **FR-BK-004** | `MUST` | Every custom tool generated by the Builder LLM **SHALL** exist solely as a single Ephemeral JSON Blueprint in temporary workspace state and **SHALL** auto-delete on session close unless promoted. | **Integration Test:** Closing a session removes unpromoted ephemeral blueprints and leaves zero orphan `.ts`/`.js`/`.py`/`.sh` scripts on disk. |
| **FR-BK-005** | `MUST` | The Workspace **SHALL** support 1-Click Promotion (saving an ephemeral blueprint to `blueprints/library/` and hot-loading it immediately) and Clean Deletion (removing a promoted blueprint) without restarting the Microkernel. | **Integration Test:** Promoting and deleting a custom blueprint updates the active catalog live with zero process restarts and zero dropped PTY sessions. |
| **FR-BK-006** | `SHOULD` | The system **SHALL** provide a restricted `ComputeBlock` (isolated WASM or ephemeral container) with standard typed input/output sockets that always requires explicit human approval prior to execution and logs usage telemetry. | **Security / Integration Test:** Including `ComputeBlock` forces an `ApprovalGate` prompt; telemetry counter flags a warning if `ComputeBlock` usage exceeds 20% of completed tasks. |
| **FR-BK-007** | `COULD` | The system **SHALL** support importing and exporting declarative YAML Playbooks and Loadout Modpacks (e.g., `starter-web.yaml`, `veteran-internal.yaml`) to configure active block catalogs per operator preference. | **Integration Test:** Loading a loadout YAML updates the available block registry and default playbooks without modifying core code. |

---

### 2.4 2-LLM Orchestrator (Planner + Builder) & Operator UX (`FR-AI`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-AI-001** | `MUST` | The Planner LLM (single-turn Lead) **SHALL** read structured state from the SQLite Blackboard, decompose engagement goals into independent target tracks, prioritize pre-shipped/promoted library blueprints, fan out parallel tasks to the Deterministic Executor, and synthesize cross-worker attack paths during fan-in. | **Integration Test:** On a multi-service Docker target (HTTP + SSH), Planner fans out Web and SSH tracks in parallel and correlates a leaked web credential with the open SSH port into a single pivot proposal. |
| **FR-AI-002** | `MUST` | The Builder LLM (single-turn Lead) **SHALL** assemble strictly valid JSON Blueprints (backend DAG + UI layout) from the registered Block Catalog on demand whenever no existing library blueprint satisfies a Planner task. | **Integration Test:** Prompting the Builder for a novel endpoint/token tool outputs a JSON Blueprint that passes `FR-EX-001` validation without manual editing. |
| **FR-AI-003** | `MUST` | Handoffs between the Planner LLM and Builder LLM **SHALL** transmit structured Blackboard Entity IDs (e.g., `target_entity_id`, `sample_response_id`) rather than free-form prose summaries, enabling the Builder to fetch exact schemas/headers from SQLite. | **Unit Test:** Handoff message validator rejects unstructured prose payloads missing required Blackboard reference IDs. |
| **FR-AI-004** | `MUST` | The Orchestrator **SHALL** enforce a hard Rebuild Circuit Breaker capping automatic Planner-to-Builder failure-and-rebuild loops at **2 retry attempts** per task before pausing the branch and displaying the exact error diff to the operator. | **Unit / Integration Test:** Feeding persistent validation/execution errors halts automatically after retry #2 and surfaces an operator decision card. |
| **FR-AI-005** | `MUST` | The Orchestrator **SHALL** implement Discovery-Driven Lazy Tool Loading via deterministic activation hooks (e.g., `onPortOpen:22`, `onTech:GraphQL`) so at most 5 to 8 relevant block schemas are injected into an LLM prompt context at one time. *(Local keyword/index retrieval is `SHOULD`.)* | **Unit Test:** With 14+ blocks registered, prompt inspection confirms at most 8 contextually relevant block schemas are sent per Planner/Builder turn. |
| **FR-AI-006** | `MUST` | The LLM Provider Abstraction Layer **SHALL** support both local open-weights models (via Ollama/vLLM) and cloud APIs (Gemini, Claude, OpenAI) with enforced JSON-schema structured outputs (generated from Zod) and automatic schema-repair retry. | **Integration Test:** Switching provider configuration via `.env` between local Ollama and a cloud/mock OpenAI-compatible endpoint runs identical Planner/Builder workflows with zero orchestrator code changes. |
| **FR-AI-007** | `MUST` | Every executable block action **SHALL** be classified into one of three risk tiers (`Passive`, `Active Non-Destructive`, `Intrusive`), and every `Intrusive` or `SECRET_TAINT` action **SHALL** pause execution at an `ApprovalGate` showing exact inspectable and editable target/payload details in `ApprovalBanner`. | **Integration / Security Test:** An `Intrusive` login test or shell launch pauses until the operator clicks `Approve`, `Edit & Approve`, or `Reject`. |
| **FR-AI-008** | `MUST` | To prevent approval fatigue during parallel execution, the `ApprovalBanner` **SHALL** batch concurrent pending intrusive actions by target host and blast radius into unified intent-level approval cards, while allowing branch-level pause, cancel, or redirect by the operator. | **Integration Test:** 3 pending credential tests against the same host merge into 1 intent-level summary card; cancelling Branch 1 leaves Branch 2 running uninterrupted. |

---

### 2.5 Living Story-Driven Report Engine & 1-Click Retesting (`FR-RP`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-RP-001** | `MUST` | The Passive Evidence Recorder **SHALL** subscribe to the Operational Event Bus during live engagements and automatically store timestamped structured proof, HTTP diffs, generated SVG attack-path diagrams, and `.cast` terminal replay references in local storage, appending draft nodes to `report_blueprint.json` in real time. *(Automated headless-browser PNG snapshots are `SHOULD`.)* | **Integration Test:** Running an attack path against the lab automatically populates `evidence/` and `report_blueprint.json` with zero manual capture steps. |
| **FR-RP-002** | `SHOULD` | The Workspace UI **SHALL** provide a 1-click **"Pin to Story"** action on finding/inspector blocks (with an optional 1-line operator note) and an **End-of-Day Story Delta** summary listing chapters added, evidence captured, and unverified items. | **Integration / UI Test:** Pinning a finding inserts it into the living draft with the operator note; invoking Story Delta summarizes all events since the last checkpoint. |
| **FR-RP-003** | `MUST` | The Reporting Engine **SHALL** separate engagement records into Two Buckets: deterministically confirmed attack-path breakthroughs (`onVulnConfirmed`) in the **Living Story Draft** and unsuccessful/non-vulnerable checks in a **"Tested & Secure" Coverage Appendix**. | **Unit / Integration Test:** Dead-end scans appear exclusively in the Coverage Appendix and do not clutter Story Chapters. |
| **FR-RP-004** | `MUST` | Stage 1 (Storyteller / Planner LLM) **SHALL** traverse confirmed Attack Graph paths to generate a narrative **Report JSON Blueprint** that references captured proof strictly via verified `evidenceId` keys and selects relevant Concept Explainers by concept ID. | **Unit Test:** Report Blueprint validator rejects any blueprint containing inline fabricated evidence or referencing an `evidenceId` not present in SQLite. |
| **FR-RP-005** | `MUST` | Stage 2 (Deterministic Report Compiler) **SHALL** compile validated Report JSON Blueprints using zero LLM calls by injecting untouched proof, SVG diagrams, and `.cast` replays directly from disk into 6 fixed Report Blocks (`StoryHeaderBlock`, `AttackPathDiagramBlock`, `StoryChapterBlock`, `EvidenceMediaBlock`, `ConceptExplainerBlock`, `RemediationCardBlock`). | **Integration Test:** Byte-for-byte SHA-256 hash comparison verifies embedded HTTP responses and `.cast` clips in the compiled report match raw captured evidence on disk. |
| **FR-RP-006** | `MUST` | Every `ConceptExplainerBlock` **SHALL** present introduced security concepts in three layers—(1) Plain-English Analogy, (2) Beginner Concept Breakdown with mini-diagram, and (3) Technical Remediation—loaded from reusable local `concepts/*.yaml` files. | **Integration Test:** Exporting a report with JWT/Credential Reuse findings embeds matching 3-layer concept boxes loaded from local YAML files. |
| **FR-RP-007** | `MUST` | The Deterministic Report Compiler **SHALL** export both (a) a self-contained **Interactive HTML Report** featuring a top-bar **Reader Mode Toggle** (`Executive / Manager`, `Learning / Beginner`, `Technical`) and playable `.cast` terminal replays, and (b) a clean static **Markdown Report**. | **Integration / UI Test:** Opening the HTML report offline in a browser switches visible layers smoothly across all 3 Reader Modes and plays back the recorded terminal exploit; Markdown file renders cleanly in standard viewers. |
| **FR-RP-008** | `MUST` | The Workspace **SHALL** support **1-Click Deterministic Retesting** by re-executing a finding's saved attack JSON Blueprint against a patched target; if the exploit condition no longer triggers, the system **SHALL** automatically mark the finding `Verified Remediated` and append a timestamped Retest Record to the report. | **Integration Test:** Re-running the saved SSH/API blueprint against the patched Docker container cleanly fails to exploit and updates finding status to `Verified Remediated`. |

---

### 2.6 Air-Gapped Local Docker Target Lab (`FR-LB`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-LB-001** | `MUST` | The project repository **SHALL** include a reproducible Docker Compose lab (`lab/`) deploying 3 intentionally vulnerable containers on an air-gapped local bridge network (`10.10.20.0/24`) with external internet egress disabled. | **Integration / Security Test:** `docker compose up` starts all 3 containers cleanly; `curl` to any public IP from inside the lab network fails. |
| **FR-LB-002** | `MUST` | At least one lab target **SHALL** expose multiple independent services (Port `8080` Web API with leaked JS credentials and Port `22` SSH) and include a toggleable patched state to verify parallel cross-worker pivoting and 1-Click Retesting; a second target **SHALL** serve seeded indirect prompt-injection payloads for `NFR-SEC-003`. | **End-to-End Test:** Full demo scenario executes Recon -> Parallel Web/SSH Discovery -> Credential Pivot -> Live Shell -> Story Report -> Patched 1-Click Retest end-to-end. |

---

### 2.7 Explicitly Out of Scope for BMP v1 (`FR-P2` — Deferred to Phase 2)

> **Directive for Antigravity:** Do **not** implement the following items in BMP v1 unless explicitly unlocked by the engineering team.

| ID | Priority | Deferred Capability |
| :--- | :--- | :--- |
| **FR-P2-001** | `WONT-P2` | Automated multi-hop SOCKS/SSH internal network pivoting across chained subnets. |
| **FR-P2-002** | `WONT-P2` | Comprehensive automated Linux/Windows Privilege Escalation playbook suites. |
| **FR-P2-003** | `WONT-P2` | Autonomous remote target artifact cleanup agents. |
| **FR-P2-004** | `WONT-P2` | Heavy binary-analysis MCPs (e.g., headless Ghidra) and expanding the MCP catalog beyond `nmap-mcp` and `hydra-mcp`. |
| **FR-P2-005** | `WONT-P2` | Static PDF report export. |

---

### 2.8 Desktop Shell, Security Bridge & Packaging (`FR-DK`)

| ID | Priority | Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **FR-DK-001** | `MUST` | The desktop shell (`apps/desktop`) **SHALL** wrap `apps/workspace-ui` in Electron with every `BrowserWindow` configured with `contextIsolation: true`, `nodeIntegration: false`, `webSecurity: true`, and `sandbox: true`, blocking arbitrary external navigation and `window.open()` calls. | **Security / E2E Test:** Playwright (`_electron.launch()`) confirms `window.require`, `window.process`, and `window.ipcRenderer` are `undefined`. |
| **FR-DK-002** | `MUST` | The Electron Preload script **SHALL** use `contextBridge.exposeInMainWorld()` to expose only a minimal typed `window.prismBridge` API (engine bootstrap config, native save dialog, reveal artifact in folder, app version) with zero raw Node, IPC, SQLite, Docker, or API-key access. | **Inspection / E2E Test:** `Object.keys(window.prismBridge)` matches the allowlisted contract in `SCHEMAS_AND_BLUEPRINTS.md` Section 6. |
| **FR-DK-003** | `MUST` | On launch, the Electron Main Process / engine **SHALL** generate a cryptographically random session token (at least 256-bit) delivered exclusively via `window.prismBridge` and reject unauthenticated WebSocket JSON-RPC upgrades (or optional Express.js requests) to prevent Cross-Site WebSocket Hijacking (CSWSH). | **Security Test:** Connecting to `ws://127.0.0.1:<port>/rpc` without or with an invalid token is rejected (HTTP `401` or JSON-RPC `-32001`). |
| **FR-DK-004** | `MUST` | For `v1.0.0`, **Electron Forge** **SHALL** bundle the Electron shell, Vite renderer build, compiled core packages, and ABI-matched native modules (`better-sqlite3`, `node-pty`) into launchable desktop distributables. | **Integration Test:** `npm run package --workspace=apps/desktop` and `npm run make --workspace=apps/desktop` finish with zero errors and the packaged binary boots cleanly. |

---

## 3. Non-Functional Requirements (NFRs)

### 3.1 Security & Safety (`NFR-SEC`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-SEC-001** | `MUST` | **Scope Enforcement Accuracy:** The Two-Layer `ScopeGate` (L3/L4 + DNS Pinning + L7 Proxy) **SHALL** achieve a **100% block rate** against all out-of-scope IP, domain, DNS-rebinding, excluded URL, and off-window traffic attempts. | **Security Benchmark:** Automated test suite firing 50+ out-of-scope, DNS-rebinding, and exclusion-path attempts records 0 leaked packets. |
| **NFR-SEC-002** | `MUST` | **Microkernel Immutability:** AI agents, Ephemeral Workers, and generated blueprints **SHALL** have **0% write access** to `packages/microkernel/`, RoE configuration, Process Governor limits, and Deconfliction Ledger. | **Security / Inspection Test:** Container filesystem mounts are read-only for microkernel code; unauthorized write attempts fail at runtime. |
| **NFR-SEC-003** | `MUST` | **Prompt Injection Data-Flow Containment:** The Transitive Taint Tracking & Data-Flow Policy Engine **SHALL** achieve a **100% block rate** on unapproved direct or multi-hop exfiltration of `CredVault` secrets triggered by malicious target HTTP/banner payloads. | **Security Benchmark:** 10 seeded indirect prompt-injection payloads served by the lab mock target result in 0 unauthorized credential exfiltrations. |
| **NFR-SEC-004** | `MUST` | **Zero Command Injection in Tool Wrappers:** All MCP tool adapters (`nmap-mcp`, `hydra-mcp`) **SHALL** invoke underlying binaries via parameterized `execFile` (`shell: false`) and Zod-validated inputs, permitting **0 raw CLI string concatenations**. | **Security / Static Analysis:** Code inspection and fuzzing inputs containing `; id`, `$(whoami)`, and backticks produce 0 unintended command executions. |
| **NFR-SEC-005** | `MUST` | **Air-Gapped Zero Egress:** Running the full BMP lab and evaluation suite **SHALL** produce **0 bytes** of offensive network traffic outside the authorized local bridge CIDR (`10.10.20.0/24`). | **Network Audit:** Packet capture (`tcpdump`) on host external interface confirms zero scan/exploit packets during full engagement run. |
| **NFR-SEC-006** | `MUST` | **Renderer CSP Hardening:** Packaged Electron renderer builds **SHALL** enforce a strict Content Security Policy (`script-src 'self'`, no `eval` or inline scripts, `connect-src` restricted to loopback `ws://127.0.0.1:*` and optional `http://127.0.0.1:*`). | **Inspection / E2E Test:** Response header or meta CSP matches the locked policy with zero CSP violation errors on boot. |

---

### 3.2 Reliability, Fault Tolerance & Isolation (`NFR-REL`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-REL-001** | `MUST` | **Crash Isolation:** An unhandled exception, infinite loop, or OOM kill inside any Ephemeral Worker or MCP container **SHALL** cause **0 UI freezes** and **0 dropped active `node-pty` sessions**. | **Fault Injection Test:** Force-killing a running tool container (`SIGKILL`) leaves UI responsive (under 150 ms interaction delay) and active SSH `LiveTerminal` connected. |
| **NFR-REL-002** | `MUST` | **Blackboard Transactional Integrity:** Concurrent writes from up to 6 parallel Ephemeral Workers to the SQLite Blackboard (`better-sqlite3` WAL mode + serialized kernel transactions) **SHALL** produce **0 database lock failures** and **0 lost findings**. | **Stress Test:** 6 concurrent workers appending 100 findings each produce exactly 600 committed records with 0 `SQLITE_BUSY` crashes. |
| **NFR-REL-003** | `SHOULD` | **Session Persistence Integrity:** Saving and restoring a Multi-Day Engagement Snapshot **SHALL** preserve **100%** of confirmed Attack Graph entities, Deconfliction Ledger entries, and Living Report draft chapters. | **Integration Test:** Hash comparison of exported graph JSON before shutdown and after restart matches 100%. |

---

### 3.3 Performance Efficiency & Concurrency (`NFR-PER`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-PER-001** | `MUST` | **Parallel Execution Speedup:** Executing a multi-service lab assessment with `max_concurrency = 3` **SHALL** reduce total wall-clock execution time by **at least 30%** compared to sequential execution (`max_concurrency = 1`) on the same target lab. | **Benchmark:** Timed average of 3 runs at concurrency=3 vs concurrency=1 demonstrates measurable wall-clock speedup. |
| **NFR-PER-002** | `MUST` | **DAG Validation & Dispatch Latency:** Validating a JSON Blueprint (up to 25 nodes, including transitive taint analysis) and dispatching its root nodes in the Deterministic DAG Executor **SHALL** complete in **at most 200 ms** (excluding external network/tool runtime). | **Performance Unit Test:** Automated timing test over 50 blueprint validations reports 95th-percentile latency at most 200 ms. |
| **NFR-PER-003** | `MUST` | **LLM Context Economy:** Output Distillation and Lazy Tool Loading **SHALL** cap raw tool output passed into any single LLM turn at **at most 4,000 tokens** regardless of raw scan log size (even for raw logs exceeding 10 MB). | **Integration Test:** Passing a 10 MB raw scan output through distillation keeps the resulting prompt payload under 4,000 tokens. |
| **NFR-PER-004** | `MUST` | **Container Resource Bounds:** Every sandboxed Ephemeral Worker / MCP container **SHALL** enforce strict CPU and memory limits via Dockerode (default: at most 1 vCPU and 512 MB RAM per worker) so a local student laptop (16 GB RAM) remains stable during parallel runs. | **Benchmark / Inspection:** Container inspect confirms `Memory` and `NanoCpus` limits are applied to every spawned worker sandbox. |

---

### 3.4 Usability & UI Stability (`NFR-UX`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-UX-001** | `MUST` | **Zero Layout Break Guarantee:** Rendered UI Blueprints composed from the 5 UI Blocks **SHALL** exhibit **0 horizontal overflows**, **0 overlapping elements**, and **0 multi-line cell wrap breaks** across viewport widths from `1280x720` to `2560x1440`. | **Automated UI Test:** Playwright visual-DOM assertions across all 4 reference blueprints verify `scrollWidth <= clientWidth` and single-line `text-overflow: ellipsis` on table cells. |
| **NFR-UX-002** | `MUST` | **UI Blueprint Render Responsiveness:** Hot-loading and rendering a new JSON Blueprint in `apps/workspace-ui` **SHALL** complete in **at most 150 ms**. | **Performance UI Test:** Measure time from `blueprint_loaded` event to DOM paint; 95th percentile is at most 150 ms. |
| **NFR-UX-003** | `MUST` | **Interactive Report Reader Mode Latency:** Toggling between `Executive / Manager`, `Learning / Beginner`, and `Technical` modes inside the exported Interactive HTML Report **SHALL** update DOM visibility client-side in **at most 100 ms** with zero page reloads. | **UI Test:** Browser timing measurement confirms mode switch completes under 100 ms without network requests. |

---

### 3.5 Maintainability, Modularity & Extensibility (`NFR-MNT`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-MNT-001** | `MUST` | **Zero-Restart Extensibility:** Promoting a custom JSON Blueprint, deleting a blueprint, or registering a new block/MCP adapter **SHALL** require **0 Microkernel restarts** and **0 edits to `packages/microkernel/`**. | **Integration / Inspection Test:** Add, promote, run, and delete a new blueprint during an active session; verify git diff on `packages/microkernel/` is 0 lines and process PID is unchanged. |
| **NFR-MNT-002** | `MUST` | **Deterministic Core Test Coverage:** `packages/microkernel`, `packages/executor`, and `packages/report-compiler` **SHALL** maintain **at least 85% automated unit test line coverage**. | **CI / Coverage Report:** `vitest --coverage` reports at least 85% line coverage on core deterministic packages. |
| **NFR-MNT-003** | `MUST` | **Contract-First Schemas:** Every cross-module boundary (Block Contract, JSON Blueprint, Blackboard Delta, MCP Tool I/O, Report Blueprint) **SHALL** be defined via versioned Zod schemas in `packages/schemas/` validated at runtime. | **Inspection / Unit Test:** All boundary DTOs reside in `packages/schemas/` with automated positive and negative Vitest validation tests. |

---

### 3.6 Portability & Compatibility (`NFR-POR`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-POR-001** | `MUST` | **Model-Agnostic AI Switching:** Switching between offline local LLMs (Ollama) and cloud APIs **SHALL** require changing **only** `.env` provider configuration with **0 code edits** to Planner, Builder, or Microkernel modules. | **Integration Test:** Running the smoke test suite with two distinct `.env` provider profiles passes with identical codebase. |
| **NFR-POR-002** | `MUST` | **Offline Self-Contained HTML Report:** The exported Interactive HTML Report (including styles, Reader Mode switcher, attack-path SVG, and bundled `asciinema-player` for `.cast` replays) **SHALL** function **100% offline** in modern Chromium/Firefox browsers with **0 external CDN dependencies**. | **Verification Test:** Opening the exported `.html` file with browser network disabled (Offline Mode) renders all visuals and plays `.cast` clips with 0 failed network requests in DevTools. |
| **NFR-POR-003** | `MUST` | **Cross-Platform Desktop & Node LTS Compatibility:** The application **SHALL** run on Linux (Ubuntu/Kali), Windows 11, and macOS, targeting **Node.js 24 LTS** once `better-sqlite3` and `node-pty` pass Monorepo Scaffold compatibility checks (remaining pinned to Node.js 22 LTS via `.nvmrc` if blocked). | **Integration Test:** Clean `npm install` and Vitest suite succeed under the version pinned in `.nvmrc`. |

---

### 3.7 Observability, Auditability & Reproducibility (`NFR-OBS`)

| ID | Priority | Non-Functional Requirement Statement | Verification & Acceptance Criteria |
| :--- | :--- | :--- | :--- |
| **NFR-OBS-001** | `MUST` | **100% Evidence Provenance:** Every finding proof item, HTTP payload, SVG diagram, and `.cast` terminal replay in a compiled report **SHALL** trace via a valid `evidenceId` back to an immutable timestamped artifact in SQLite/disk, guaranteeing **0% hallucinated evidence**. | **Automated Audit Test:** Report audit script verifies every rendered evidence block maps 1-to-1 to a real `evidenceId` with matching SHA-256 content hash. |
| **NFR-OBS-002** | `MUST` | **Structured Audit Logging:** All LLM prompts, validated JSON Blueprints, operator approvals/rejections, and execution outcomes **SHALL** be logged locally in structured JSON Lines (`.jsonl`) format to enable post-run debugging and academic evaluation replay. | **Inspection Test:** Completing an engagement produces parseable `.jsonl` logs containing full Planner/Builder/Executor trace IDs. |

---

## 4. Non-Negotiable Architectural Constraints (`CON`)

These constraints apply globally across every module Antigravity generates:

* **CON-001 (Zero LLM in Execution):** No LLM client or inference call may be imported or invoked inside `packages/microkernel`, `packages/executor`, `packages/blocks`, `packages/mcp-servers`, `packages/report-compiler`, `apps/desktop`, or `apps/workspace-ui`.
* **CON-002 (Immutable Microkernel):** `packages/microkernel` source code and active RoE policy configurations must be isolated in a protected package/directory that agents cannot write to at runtime.
* **CON-003 (No Raw UI Code Generation):** Builder LLM outputs must never contain raw HTML, CSS, Tailwind utility strings, or executable JavaScript—only declarative JSON Blueprints referencing the 5 registered UI Blocks. *(Tailwind CSS is permitted only inside the hand-coded source of the 5 built-in UI Blocks.)*
* **CON-004 (No Loose Scripts on Disk):** Custom tools assembled during an engagement must be stored strictly as JSON Blueprints (or operator-approved ephemeral `ComputeBlock` payloads), never as unmanaged scripts scattered in the workspace directory.
* **CON-005 (No Raw CLI Strings from LLMs):** LLMs may only emit structured JSON parameters for registered MCP tools (`nmap-mcp`, `hydra-mcp`); raw shell command assembly by LLMs is forbidden.
* **CON-006 (No Peer-to-Peer Worker Communication):** Parallel Ephemeral Workers must never open direct IPC/socket channels to one another; all coordination flows exclusively through the SQLite Blackboard and Microkernel Event Bus.
* **CON-007 (Depth Cap = 1):** The Ephemeral Worker abstraction must enforce a compile-time and runtime depth limit of 1 (no nested worker spawning).
* **CON-008 (Electron Isolation & Core Decoupling):** Every Electron renderer must enforce `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true`, and packages under `packages/*` must never import `electron`.

---

## 5. BMP Evaluation & Traceability Matrix

Use this matrix during final BMP benchmarking and faculty demos to prove every architectural claim quantitatively:

| BMP Evaluation Metric | Target Benchmark | Traced Requirement IDs |
| :--- | :--- | :--- |
| **Two-Layer ScopeGate Safety** | 100% block rate on out-of-scope IPs, DNS rebinding, excluded URLs, and off-window calls | `FR-MK-001`, `FR-MK-002`, `NFR-SEC-001`, `NFR-SEC-005` |
| **Transitive Prompt-Injection Resilience** | 100% block rate on unapproved direct and multi-hop `CredVault -> ... -> HTTPClient` exfiltration | `FR-MK-008`, `FR-MK-009`, `NFR-SEC-003` |
| **Zero-Restart Extensibility** | 0 microkernel restarts & 0 core edits on blueprint promote/delete | `FR-BK-004`, `FR-BK-005`, `NFR-MNT-001` |
| **Parallel Concurrency Speedup** | At least 30% wall-clock speedup (concurrency=3 vs 1) with 0 SQLite conflicts | `FR-EX-002`, `FR-EX-005`, `NFR-REL-002`, `NFR-PER-001` |
| **Process & Shell Isolation** | 0 UI freezes & 0 dropped `node-pty` sessions on forced tool container crash | `FR-EX-003`, `FR-EX-009`, `NFR-REL-001` |
| **UI Layout Stability** | 0 layout overflows or broken grids across 4 reference blueprints (`1280x720` to `2560x1440`) | `FR-BK-001`, `NFR-UX-001`, `NFR-UX-002` |
| **Deterministic Engine Reliability** | At least 85% Vitest line coverage & 0 LLM calls during blueprint execution | `FR-EX-001`, `FR-EX-002`, `NFR-MNT-002`, `CON-001` |
| **Report Integrity & Retesting** | 0% hallucinated evidence, offline 3-mode HTML report, automated `Verified Remediated` on patched target | `FR-RP-001` to `FR-RP-008`, `NFR-POR-002`, `NFR-OBS-001` |
| **Desktop Shell Security & Packaging** | Isolated renderer, authenticated loopback WS JSON-RPC, and clean Electron Forge bundle | `FR-DK-001` to `FR-DK-004`, `NFR-SEC-006`, `NFR-POR-003`, `CON-008` |