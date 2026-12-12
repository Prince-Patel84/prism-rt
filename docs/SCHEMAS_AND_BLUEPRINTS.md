# PrismRT (`prism-rt`) — Schemas, Contracts & Reference Blueprints

> **Reference Context:** `PROJECT_CONTEXT.md`, `SRS_REQUIREMENTS.md`  
> **Target Package:** `packages/schemas/`, `blueprints/library/`, `concepts/`  
> **Validation Standard:** Zod v3 (`zod@^3.24.0`, runtime validation) + `zod-to-json-schema` (LLM structured output enforcement)
> **Schema Version:** `1.0`

---

## 1. Core Runtime Contracts (`packages/schemas/`)

All cross-module boundaries must import and validate payloads against these canonical Zod schemas (`NFR-MNT-003`).

### 1.1 Rules of Engagement (RoE) Policy Schema (`FR-MK-001`, `FR-MK-002`)

```ts
import { z } from "zod";

export const TimeWindowSchema = z.object({
  startUtc: z.string().datetime(),
  endUtc: z.string().datetime(),
});

export const RoEPolicySchema = z.object({
  schemaVersion: z.literal("1.0"),
  engagementId: z.string().min(3),
  authorizedCidrs: z.array(z.string().cidr()).min(1), // e.g., ["10.10.20.0/24"]
  domainWhitelist: z.array(z.string()).default([]),
  excludedHosts: z.array(z.string()).default([]),
  excludedUrlPaths: z.array(z.string().startsWith("/")).default([]), // e.g., ["/api/billing"]
  allowedTimeWindows: z.array(TimeWindowSchema).min(1),
  globalRateLimitRps: z.number().int().min(1).max(100).default(10),
  hostDegradedThreshold: z.number().int().min(2).max(20).default(5),
  maxConcurrency: z.number().int().min(1).max(6).default(3),
});

export type RoEPolicy = z.infer<typeof RoEPolicySchema>;
```

### 1.2 Standardized Operational Event Bus Schemas (`FR-MK-004`)

All lifecycle events use strict `camelCase` naming.

```ts
export const EventTypeSchema = z.enum([
  "onHostDiscovered",
  "onPortOpen",
  "onCredFound",
  "onVulnConfirmed",
  "onShellOpened",
  "onTargetMutated",
  "onHostDegraded",
]);

export const OperationalEventSchema = z.object({
  eventId: z.string().uuid(),
  type: EventTypeSchema,
  utcTimestamp: z.string().datetime(),
  workerId: z.string(),
  entityId: z.string().optional(),
  targetIp: z.string().ip().optional(),
  payload: z.record(z.string(), z.unknown()),
});

export type OperationalEvent = z.infer<typeof OperationalEventSchema>;
```

### 1.3 Block Capability, Risk Tier & Taint Metadata (`FR-MK-003`, `FR-MK-009`, `FR-AI-007`)

```ts
export const RiskTierSchema = z.enum([
  "Passive",
  "Active Non-Destructive",
  "Intrusive",
]);

export const TaintLabelSchema = z.enum(["NONE", "UNTRUSTED", "SECRET_TAINT"]);

export const BlockCapabilitySchema = z.object({
  network: z.enum(["none", "scoped-only"]),
  vault: z.enum(["none", "read", "write", "read-write"]),
  filesystem: z.enum(["none", "workspace-only"]),
  pty: z.enum(["none", "session-only"]),
});
```

### 1.4 JSON Blueprint Schema — Backend DAG + UI Layout (`FR-EX-001`, `FR-BK-001` to `FR-BK-003`)

Builder LLM outputs must validate against `BlueprintSchema`. Raw HTML, CSS, Tailwind classes, or executable scripts are strictly forbidden (`CON-003`).

```ts
export const BackendBlockTypeSchema = z.enum([
  // 5 Backend Security Blocks
  "PortScanner",
  "HTTPClient",
  "DataExtractor",
  "CredVault",
  "PTYSession",
  // 4 Control & Safety Blocks
  "ScopeGate",
  "Iterator",
  "ConditionFilter",
  "ApprovalGate",
  // Optional MCP & Escape Hatch
  "AuthTester",
  "ComputeBlock",
]);

export const DAGNodeSchema = z.object({
  id: z.string().regex(/^[a-zA-Z0-9_-]+$/),
  blockType: BackendBlockTypeSchema,
  riskTier: RiskTierSchema,
  config: z.record(z.string(), z.unknown()),
  // Mandatory for Iterator nodes (enforced in refine)
  maxIterations: z.number().int().min(1).max(500).optional(),
  // Required when a SECRET_TAINT path crosses an ApprovalGate
  redAlertApproval: z.boolean().optional(),
});

export const DAGEdgeSchema = z.object({
  fromNode: z.string(),
  fromSocket: z.string(),
  toNode: z.string(),
  toSocket: z.string(),
});

export const ApprovalBannerBlockSchema = z.object({
  id: z.string(),
  type: z.literal("ApprovalBanner"),
  bindGateNodeId: z.string(),
});

export const UIBlockSchema: z.ZodType<any> = z.lazy(() =>
  z.discriminatedUnion("type", [
    z.object({
      id: z.string(),
      type: z.literal("SplitPane"),
      ratio: z.enum(["50-50", "60-40", "70-30"]),
      left: UIBlockSchema,
      right: UIBlockSchema,
    }),
    z.object({
      id: z.string(),
      type: z.literal("DataTable"),
      title: z.string(),
      bindNodeId: z.string(),
      columns: z.array(z.object({ key: z.string(), label: z.string() })).min(1),
      onRowSelectTargetId: z.string().optional(),
    }),
    z.object({
      id: z.string(),
      type: z.literal("InspectorCard"),
      title: z.string(),
      mode: z.enum(["http", "json", "kv"]),
      bindSourceId: z.string(),
    }),
    z.object({
      id: z.string(),
      type: z.literal("LiveTerminal"),
      title: z.string(),
      bindPtyNodeId: z.string(),
    }),
    ApprovalBannerBlockSchema,
  ])
);

export const BlueprintSchema = z
  .object({
    schemaVersion: z.literal("1.0"),
    blueprintId: z.string().regex(/^[a-z0-9-]+$/),
    name: z.string().min(3),
    description: z.string(),
    lifecycle: z.enum(["ephemeral", "library"]),
    activationHooks: z.array(z.string()).default([]), // e.g., ["onPortOpen:22", "onTech:GraphQL"]
    dag: z.object({
      nodes: z.array(DAGNodeSchema).min(1).max(25),
      edges: z.array(DAGEdgeSchema),
    }),
    // Optional pinned top bar (e.g., ApprovalBanner above SplitPane in cred-reuse-checker)
    approvalBanner: ApprovalBannerBlockSchema.optional(),
    uiLayout: UIBlockSchema,
  })
  .superRefine((bp, ctx) => {
    for (const node of bp.dag.nodes) {
      if (node.blockType === "Iterator" && node.maxIterations === undefined) {
        ctx.addIssue({
          code: z.ZodIssueCode.custom,
          message: `Iterator node '${node.id}' MUST specify maxIterations (FR-BK-003).`,
        });
      }
    }
  });

export type Blueprint = z.infer<typeof BlueprintSchema>;
```

> **Note for LLM Structured Outputs (`v0.4.0`):** `UIBlockSchema` (`z.lazy`) and `DAGNodeSchema.config` (`z.record(z.string(), z.unknown())`) are flexible runtime validation contracts. When wiring `zod-to-json-schema` for Builder LLM structured outputs (`FR-AI-006`), `packages/schemas` will also export a bounded/discriminated `BuilderBlueprintSchema` (avoiding unbounded recursion and open `additionalProperties`).

### 1.5 Structured Planner-to-Builder Handoff Schema (`FR-AI-003`)

```ts
export const BuilderHandoffSchema = z.object({
  handoffId: z.string().uuid(),
  goal: z.string().min(10).max(300),
  targetEntityId: z.string(), // Must exist in SQLite entities table
  sampleEvidenceIds: z.array(z.string()).min(1), // Exact SQLite evidence/response IDs
  allowedBlockTypes: z.array(BackendBlockTypeSchema).min(1).max(8), // Lazy-loaded subset
  retryCount: z.number().int().min(0).max(2), // Hard circuit breaker = 2
  previousErrorDiff: z.string().optional(),
});
```

### 1.6 Stage 1 Report JSON Blueprint Schema (`FR-RP-004`, `FR-RP-005`)

Stage 1 (Storyteller LLM) may **never** inline raw proof text; it may only reference verified `evidenceId` keys stored in SQLite.

```ts
export const ReportBlockSchema = z.discriminatedUnion("type", [
  z.object({
    type: z.literal("StoryHeaderBlock"),
    title: z.string(),
    executiveSummary: z.string(),
    engagementId: z.string(),
  }),
  z.object({
    type: z.literal("AttackPathDiagramBlock"),
    pathEntityIds: z.array(z.string()).min(2),
  }),
  z.object({
    type: z.literal("StoryChapterBlock"),
    chapterNumber: z.number().int().min(1),
    title: z.string(),
    narrative: z.string(),
    findingId: z.string(),
    retestBlueprintId: z.string().optional(),
    status: z.enum(["Confirmed", "Verified Remediated"]),
  }),
  z.object({
    type: z.literal("EvidenceMediaBlock"),
    evidenceId: z.string(), // Verified against SQLite + SHA-256 hash by Stage 2 Compiler
    caption: z.string(),
  }),
  z.object({
    type: z.literal("ConceptExplainerBlock"),
    conceptId: z.string(), // Maps to concepts/<conceptId>.yaml
  }),
  z.object({
    type: z.literal("RemediationCardBlock"),
    findingId: z.string(),
    priority: z.enum(["Critical", "High", "Medium", "Low"]),
    summary: z.string(),
    verificationSteps: z.array(z.string()).min(1),
  }),
]);

export const ReportBlueprintSchema = z.object({
  schemaVersion: z.literal("1.0"),
  engagementId: z.string(),
  generatedAtUtc: z.string().datetime(),
  storyBlocks: z.array(ReportBlockSchema).min(1),
  testedAndSecureAppendix: z.array(
    z.object({
      target: z.string(),
      checkName: z.string(),
      outcome: z.literal("Not Vulnerable"),
      utcTimestamp: z.string().datetime(),
    })
  ),
});
```

---

## 2. SQLite Attack Knowledge Graph & Ledgers DDL (`FR-EX-004`, `FR-MK-010`)

Initialized with `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;`.

```sql
-- 1. Attack Knowledge Graph Entities (Shared Blackboard)
CREATE TABLE IF NOT EXISTS entities (
  id TEXT PRIMARY KEY,
  entity_type TEXT NOT NULL CHECK (entity_type IN (
    'Host', 'Port', 'Service', 'Endpoint', 'Vulnerability', 'Credential', 'Session', 'Evidence'
  )),
  worker_id TEXT NOT NULL,
  data_json TEXT NOT NULL,
  sha256_hash TEXT, -- Mandatory for Evidence entities
  created_at_utc TEXT NOT NULL
);

-- 2. Directed Graph Edges (including Pivot edges)
CREATE TABLE IF NOT EXISTS edges (
  id TEXT PRIMARY KEY,
  from_entity_id TEXT NOT NULL REFERENCES entities(id),
  to_entity_id TEXT NOT NULL REFERENCES entities(id),
  edge_type TEXT NOT NULL CHECK (edge_type IN (
    'EXPOSES', 'HOSTS', 'YIELDS', 'USES_CRED', 'PIVOT', 'PROVES'
  )),
  worker_id TEXT NOT NULL,
  created_at_utc TEXT NOT NULL
);

-- 3. Parallel Worker Target Claim Locks (FR-EX-005)
CREATE TABLE IF NOT EXISTS target_claims (
  target_key TEXT PRIMARY KEY, -- e.g., "10.10.20.10:8080"
  claim_status TEXT NOT NULL CHECK (claim_status IN ('unclaimed', 'in_progress', 'done')),
  claimed_by_worker_id TEXT,
  updated_at_utc TEXT NOT NULL
);

-- 4. Immutable OpSec Deconfliction Ledger (FR-MK-010)
CREATE TABLE IF NOT EXISTS deconfliction_ledger (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  utc_timestamp TEXT NOT NULL,
  worker_id TEXT NOT NULL,
  source_ip TEXT NOT NULL,
  target_ip TEXT NOT NULL,
  block_id TEXT NOT NULL,
  action_hash TEXT NOT NULL
);

CREATE TRIGGER IF NOT EXISTS prevent_ledger_update
BEFORE UPDATE ON deconfliction_ledger
BEGIN
  SELECT RAISE(ABORT, 'Deconfliction ledger is append-only: UPDATE forbidden.');
END;

CREATE TRIGGER IF NOT EXISTS prevent_ledger_delete
BEFORE DELETE ON deconfliction_ledger
BEGIN
  SELECT RAISE(ABORT, 'Deconfliction ledger is append-only: DELETE forbidden.');
END;

-- 5. Target Cleanup Ledger (FR-MK-011)
CREATE TABLE IF NOT EXISTS cleanup_ledger (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  host TEXT NOT NULL,
  artifact_type TEXT NOT NULL,
  path_or_account TEXT NOT NULL,
  cleanup_status TEXT NOT NULL CHECK (cleanup_status IN ('pending', 'cleaned', 'acknowledged')),
  created_at_utc TEXT NOT NULL
);
```

---

## 3. Versioned MCP v1.0 Tool Contracts (`packages/mcp-servers/`)

Both adapters invoke binaries exclusively via `child_process.execFile(..., { shell: false })` (`NFR-SEC-004`).

### 3.1 `nmap-mcp` (Synchronous XML Parser)
* **Input (`NmapScanInputSchema`):**
  ```json
  {
    "schemaVersion": "1.0",
    "targetIp": "10.10.20.10",
    "ports": "22,80,8080",
    "serviceDetection": true,
    "timeoutMs": 30000
  }
  ```
* **Output (`NmapScanOutputSchema`):**
  ```json
  {
    "schemaVersion": "1.0",
    "targetIp": "10.10.20.10",
    "openPorts": [
      { "port": 22, "protocol": "tcp", "service": "ssh", "banner": "OpenSSH 9.2" },
      { "port": 8080, "protocol": "tcp", "service": "http", "banner": "Node.js Express" }
    ],
    "rawArtifactPath": "evidence/raw/nmap_10_10_20_10_1733000000.xml"
  }
  ```

### 3.2 `hydra-mcp` (Asynchronous Rate-Limited Auth Job)
* **Start Job Input (`HydraJobInputSchema`):**
  ```json
  {
    "schemaVersion": "1.0",
    "targetIp": "10.10.20.10",
    "port": 22,
    "protocol": "ssh",
    "username": "devops",
    "passwordRefId": "cred_entity_01",
    "maxTasks": 1,
    "timeoutMs": 15000
  }
  ```
* **Async Progress Event:** `{ "jobId": "uuid", "status": "running|completed|failed", "progressPct": 50 }`
* **Final Result:** `{ "jobId": "uuid", "authenticated": true, "targetIp": "10.10.20.10", "port": 22, "rawArtifactPath": "evidence/raw/hydra_job.txt" }`

---

## 4. The 4 Pre-Shipped Reference Blueprints (`blueprints/library/`)

These four permanent blueprints serve as the default engagement toolkit and the automated test fixtures for `FR-BK-002` and `NFR-UX-001`.

| Blueprint ID | Primary Purpose | Backend DAG Flow (Nodes & Edges) | UI Layout Composition |
| :--- | :--- | :--- | :--- |
| **`shadow-api-discoverer`** | Fetches target web app JS bundles and extracts hidden/unindexed API routes. | `ScopeGate` -> `HTTPClient` (GET `/app.js`) -> `DataExtractor` (`mode: regex`, pattern `/api/[a-z0-9/_-]+`) -> `Iterator` (`maxIterations: 25`, rate-limited) -> `HTTPClient` (probe endpoints) | `SplitPane (60-40)` -> Left: `DataTable` (discovered endpoints) / Right: `InspectorCard` (`mode: http`, bound to selected row) |
| **`token-harvester`** | Extracts JWTs, API keys, and hardcoded credentials from HTTP responses and stores them in `CredVault`. | `ScopeGate` -> `HTTPClient` -> `DataExtractor` (`mode: regex` / `jwt_decode`) -> `ConditionFilter` (non-empty secret match) -> `CredVault` (`action: save`) | `SplitPane (50-50)` -> Left: `DataTable` (extracted tokens/creds) / Right: `InspectorCard` (`mode: json`, decoded JWT/secret metadata) |
| **`cred-reuse-checker`** | Queries saved credentials and tests reuse against discovered services (e.g., SSH Port 22) with transitive-taint approval. | `CredVault` (`action: query`, emits `SECRET_TAINT`) -> `ApprovalGate` (`redAlertApproval: true`, displays target IP + username) -> `Iterator` (`maxIterations: 10`) -> `AuthTester` (`hydra-mcp` / `HTTPClient`) -> `ConditionFilter` (`authenticated === true` -> emits `onVulnConfirmed`) | `ApprovalBanner` (top) + `SplitPane (60-40)` -> Left: `DataTable` (tested host/service pairs) / Right: `InspectorCard` (`mode: kv`, auth result & proof ID) |
| **`live-foothold-cockpit`** | Opens an interactive SSH shell using a verified credential and passively records a `.cast` v2 replay. | `ScopeGate` -> `ApprovalGate` (`riskTier: Intrusive`) -> `PTYSession` (`protocol: ssh`, auto `.cast` recording) -> `DataExtractor` (passive stream listener for host info) | `ApprovalBanner` (top) + `SplitPane (70-30)` -> Left: `LiveTerminal` (`xterm.js` bound to `PTYSession`) / Right: `InspectorCard` (`mode: kv`, host/session state) |

---

## 5. Reusable Concept Explainer Schema (`concepts/*.yaml`)

Loaded by the Stage 2 Deterministic Report Compiler (`FR-RP-006`). Example: `concepts/credential-reuse.yaml`.

```yaml
conceptId: credential-reuse
title: "Cross-Service Credential Reuse"
layers:
  executiveAnalogy: >
    Using the same password across a public web app and an internal server is like
    using the same key for your front mailbox and your office vault—if someone steals
    the mailbox key, they can walk straight into the vault.
  beginnerBreakdown:
    explanation: >
      When a developer hardcodes or reuses an SSH password inside a web application's
      JavaScript or configuration file, an attacker who reads the public web code can
      pivot directly into the underlying Linux server over Port 22.
    miniDiagramSvg: |
      <svg viewBox="0 0 360 80" xmlns="http://www.w3.org/2000/svg">
        <rect x="10" y="20" width="90" height="40" rx="6" fill="#1e293b"/>
        <text x="55" y="45" fill="#fff" font-size="11" text-anchor="middle">Web JS Leak</text>
        <line x1="100" y1="40" x2="145" y2="40" stroke="#f59e0b" stroke-width="2"/>
        <rect x="145" y="20" width="90" height="40" rx="6" fill="#1e293b"/>
        <text x="190" y="45" fill="#fff" font-size="11" text-anchor="middle">Shared Cred</text>
        <line x1="235" y1="40" x2="265" y2="40" stroke="#ef4444" stroke-width="2"/>
        <rect x="265" y="20" width="85" height="40" rx="6" fill="#7f1d1d"/>
        <text x="307" y="45" fill="#fff" font-size="11" text-anchor="middle">SSH Shell</text>
      </svg>
  technicalRemediation:
    - "Remove all hardcoded credentials and debug tokens from client-side JavaScript bundles."
    - "Disable SSH password authentication (`PasswordAuthentication no` in `/etc/ssh/sshd_config`) and enforce unique Ed25519 SSH keys."
    - "Rotate compromised credentials immediately and audit `/var/log/auth.log` for unauthorized logins."
```

---

## 6. Desktop Transport, Preload Bridge & Zustand Contracts (`FR-EX-011`, `FR-DK-002`, `FR-DK-003`)

### 6.1 WebSocket JSON-RPC 2.0 Envelope (`packages/schemas/src/rpc.ts`)

```ts
import { z } from "zod";

export const JsonRpcIdSchema = z.union([z.string(), z.number().int(), z.null()]);

export const JsonRpcRequestSchema = z.object({
  jsonrpc: z.literal("2.0"),
  id: JsonRpcIdSchema,
  method: z.string().min(1),
  params: z.record(z.string(), z.unknown()).optional(),
});

export const JsonRpcNotificationSchema = z
  .object({
    jsonrpc: z.literal("2.0"),
    method: z.string().min(1),
    params: z.record(z.string(), z.unknown()).optional(),
  })
  .strict();

export const JsonRpcResponseSchema = z.union([
  z.object({
    jsonrpc: z.literal("2.0"),
    id: JsonRpcIdSchema,
    result: z.unknown(),
  }),
  z.object({
    jsonrpc: z.literal("2.0"),
    id: JsonRpcIdSchema,
    error: z.object({
      code: z.number().int(),
      message: z.string(),
      data: z.unknown().optional(),
    }),
  }),
]);

export type JsonRpcRequest = z.infer<typeof JsonRpcRequestSchema>;
export type JsonRpcNotification = z.infer<typeof JsonRpcNotificationSchema>;
export type JsonRpcResponse = z.infer<typeof JsonRpcResponseSchema>;
```

* **Reserved Application Error Codes:** `-32001` (unauthorized session token), `-32002` (Zod validation failure), `-32003` (`ScopeGate` denial), `-32004` (approval required), `-32005` (`ProviderRefusalError` after fallbacks), `-32006` (Process Governor / `claim_status` conflict).
* **Method Namespaces:** `session.*`, `blueprint.*`, `approval.*`, `execution.*`, `blackboard.*`, `terminal.*`, `report.*`.

### 6.2 Terminal Stream Schemas (`packages/schemas/src/terminal.ts`)

```ts
export const TerminalDataEventSchema = z.object({
  sessionId: z.string().min(1),
  streamId: z.string().min(1),
  seq: z.number().int().nonnegative(),
  timestampMs: z.number().int().nonnegative(),
  chunk: z.string(), // Post-taint frame forwarded from node-pty to xterm.js
});

export const TerminalResizeParamsSchema = z.object({
  streamId: z.string().min(1),
  cols: z.number().int().min(20).max(500),
  rows: z.number().int().min(5).max(200),
});

export const TerminalExitEventSchema = z.object({
  streamId: z.string().min(1),
  exitCode: z.number().int(),
  castFilePath: z.string().min(1),
});

export type TerminalDataEvent = z.infer<typeof TerminalDataEventSchema>;
export type TerminalResizeParams = z.infer<typeof TerminalResizeParamsSchema>;
export type TerminalExitEvent = z.infer<typeof TerminalExitEventSchema>;
```

### 6.3 Electron Preload Bridge Contract (`apps/desktop/src/preload.ts`)

```ts
export interface EngineBootstrapConfig {
  wsUrl: string;        // e.g. "ws://127.0.0.1:49210/rpc"
  httpBaseUrl?: string; // Present only if optional Express.js server is enabled
  sessionToken: string; // Per-launch CSPRNG token (>= 256-bit)
}

export interface PrismBridgeApi {
  getEngineBootstrap: () => Promise<EngineBootstrapConfig>;
  showSaveReportDialog: (defaultFilename: string) => Promise<string | null>;
  revealArtifactInFolder: (artifactPath: string) => Promise<void>;
  getAppVersion: () => Promise<string>;
}

declare global {
  interface Window {
    readonly prismBridge: PrismBridgeApi;
  }
}
```

### 6.4 Zustand Hydration Rule (`apps/workspace-ui`)

Validate every incoming WebSocket JSON-RPC frame against its Zod schema before writing to any Zustand slice. Store zero authoritative engagement data in `localStorage` or `IndexedDB`; call `session.hydrate` on load/reload to rebuild UI state from SQLite.