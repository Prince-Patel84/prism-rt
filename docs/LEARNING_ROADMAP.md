# PrismRT (`prism-rt`) — Zero-to-Hero Learning Roadmap (Electron Desktop Stack)

This guide is designed for developers starting with **basic JavaScript**. If you follow these tutorials **just-in-time** by milestone, you will be able to read, debug, and understand every single line of code across the entire `prism-rt` desktop monorepo—whether written by you, your teammate, or Antigravity.

> **How to use this with your teammate:**
>
> * **Phase 1 (Shared Foundation):** **Both** of you should complete this first. It unlocks `packages/schemas` and lets you review each other's Pull Requests.
> * **Phase 2 (Track A — Core Engine, Desktop Shell & Lab):** Focus here if you own `packages/microkernel`, `packages/executor`, `packages/mcp-servers`, `apps/desktop`, and `lab/`.
> * **Phase 3 (Track B — UI, Blocks, AI & Reporting):** Focus here if you own `apps/workspace-ui`, `packages/blocks`, `packages/orchestrator`, and `packages/report-compiler`.

---

## Phase 1: Shared Foundation (Both Teammates) — *Before `v0.1.0`*

### 1. Modern & Asynchronous JavaScript
Because `prism-rt` manages Docker containers (`dockerode`), network scans, WebSocket streams, and LLM API calls, almost every function is asynchronous.

* **Concepts to master:** `import`/`export` (ES Modules), destructuring, arrow functions, `Promises`, `async`/`await`, and `try`/`catch` error handling.
* **Where it appears in `prism-rt`:** Everywhere across all `apps/*` and `packages/*`.
* **YouTube Tutorials:**
  * [Asynchronous JavaScript Course – Async/Await, Promises, Callbacks, Fetch API (freeCodeCamp.org — 2h 11m)](http://www.youtube.com/watch?v=OFpqvaJ3QYg)
  * *Quick refresher:* [Asynchronous JavaScript in ~10 Minutes (James Q Quick — 14m)](http://www.youtube.com/watch?v=670f71LTWpM)
  * *Hindi option:* [Master Asynchronous JavaScript: Callbacks, Promises & Async/Await (Coder's Gyan — 47m)](http://www.youtube.com/watch?v=2pHQdjgSVUk)

### 2. TypeScript (Strict Mode)
`prism-rt` is a 100% TypeScript monorepo. TypeScript adds strict data types to JavaScript so bugs get caught before your code even runs.

* **Concepts to master:** Basic types, `interface` vs `type`, Union types (`"IDLE" | "RUNNING" | "FAILED"`), Generics (`<T>`), `unknown` vs `any`, and `tsconfig.json`.
* **Where it appears in `prism-rt`:** Every `.ts` and `.tsx` file.
* **YouTube Tutorials:**
  * [TypeScript Crash Course: Everything You Need To Know (Traversy Media — 22m)](http://www.youtube.com/watch?v=NNS4a9_nY44)
  * [TypeScript Tutorial for Beginners (Programming with Mosh — 1h 4m)](http://www.youtube.com/watch?v=d56mG7DezGs)
  * *Hindi deep-dive:* [TypeScript Course in 1 Shot in Hindi (Chai aur Code — 4h 37m)](http://www.youtube.com/watch?v=kvP6hDXWy88)

### 3. Node.js (Runtime & Backend Basics)
Node.js runs our local core engine (targeting **Node.js 24 LTS**, after native-addon compatibility checks in the Monorepo Scaffold task) completely headless so it works inside Electron and plain Vitest.

* **Concepts to master:** `package.json` & npm workspaces, `fs` (file system), `path`, environment variables (`.env`), streams, and `child_process`. *(Optional: basic **Express.js** routing if we enable loopback HTTP artifact downloads.)*
* **Where it appears in `prism-rt`:** Root monorepo, `packages/executor`, `packages/microkernel`, and `packages/mcp-servers`.
* **YouTube Tutorials:**
  * [Node.js Ultimate Beginner’s Guide in 7 Easy Steps (Fireship — 16m)](http://www.youtube.com/watch?v=ENrzD9HAZK4)
  * [Node.js Crash Course (Traversy Media — 2h 6m)](http://www.youtube.com/watch?v=32M1al-Y6Ag)

### 4. Zod (Runtime Schema Validation)
TypeScript checks types *before* running; **Zod** checks data *while* running. Every JSON Blueprint, JSON-RPC 2.0 frame, IPC payload, MCP tool output, and UI block contract is validated with Zod so bad AI output or malformed messages never crash the app.

* **Concepts to master:** `z.object()`, `z.string()`, `z.enum()`, `z.union()`, `.parse()` vs `.safeParse()`, and `z.infer<typeof MySchema>`.
* **Where it appears in `prism-rt`:** `packages/schemas` (`@prism-rt/schemas`, pinned to `zod@^3.24.0` — the contract for the entire project).
* **YouTube Tutorials:**
  * [Learn Zod In 30 Minutes (Web Dev Simplified — 31m)](http://www.youtube.com/watch?v=L6BE-U3oy80)
  * [Master Zod in Just 30 Minutes (Jan Marshal — 34m)](http://www.youtube.com/watch?v=f-4-k1CP6wA)

### 5. Unit Testing with Vitest
Your GitHub Actions CI runs `npm test` on every Pull Request. Knowing Vitest lets you test `ScopeGate`, Zod schemas, SQLite triggers, and `MockLLMProvider` in milliseconds without launching Electron.

* **Concepts to master:** `describe()`, `it()` / `test()`, `expect()`, assertions (`.toBe()`, `.toEqual()`, `.toThrow()`), and mocking functions (`vi.fn()`).
* **Where it appears in `prism-rt`:** `*.test.ts` files across `packages/*`.
* **YouTube Tutorials:**
  * [Vitest Crash Course (MasterDotDev / WebDevSimplified — 40m)](http://www.youtube.com/watch?v=qtm3wjM2eGI)
  * [Unit Testing (Vitest) Tutorial #1 - What is Unit Testing? (Net Ninja — 10m)](http://www.youtube.com/watch?v=XdDZKeM5_pQ)
  * [Unit Testing (Vitest) Tutorial #11 - Mock Functions (Net Ninja — 12m)](http://www.youtube.com/watch?v=uX5SF94RBNI)

---

## Phase 2: Track A — Core Engine, Sandboxes & Lab

### 6. SQLite & Relational Databases — *Before `v0.1.0` (SQLite DDL)*
`prism-rt` uses a single local SQLite database (`better-sqlite3` in WAL mode) as its **Attack Knowledge Graph (Blackboard)** and **Append-Only Ledger**.

* **Concepts to master:** `CREATE TABLE`, `PRIMARY KEY`, `FOREIGN KEY`, `INSERT`, `SELECT`, `UPDATE`, `JOIN`, **SQL Triggers** (`BEFORE UPDATE` / `BEFORE DELETE` → `RAISE(ABORT)`), and **WAL (Write-Ahead Logging)** mode.
* **Where it appears in `prism-rt`:** `packages/microkernel` and `packages/schemas`.
* **YouTube Tutorials:**
  * [SQLite Introduction - Beginners Guide to SQL and Databases (Caleb Curry — 22m)](http://www.youtube.com/watch?v=8Xyn8R9eKB8)
  * [SQLite Tutorial for Beginners in 1 Hour (TutorialBrain — 1h 1m)](http://www.youtube.com/watch?v=GMHK-0TKRVk)
  * *Hindi option:* [Complete SQLite Tutorial in Hindi (Satyarth Programming Hub — 1h 24m)](http://www.youtube.com/watch?v=cfAadV5K1vE)

### 7. Docker & Docker Compose — *Before `v0.1.0` (Docker Lab)*
Your vulnerable target lab (`10.10.20.0/24`) and your disposable tool worker sandboxes run inside Docker containers with zero internet egress.

* **Concepts to master:** `Dockerfile`, Images vs Containers, `docker-compose.yml`, Bridge Networks & Subnets, Port Mapping, Volumes, and `internal: true` (air-gapped networks).
* **Where it appears in `prism-rt`:** `lab/docker-compose.yml` and `packages/executor`.
* **YouTube Tutorials:**
  * [The Only Docker Tutorial You Need To Get Started (The Coding Sloth — 12m)](http://www.youtube.com/watch?v=DQdB7wFEygo)
  * [Ultimate Docker Compose Tutorial (TechWorld with Nana — 1h 3m)](http://www.youtube.com/watch?v=SXwC9fSwct8)
  * *Hindi option:* [Docker Tutorial for Beginners - Complete One Shot (Apna College — 2h 6m)](http://www.youtube.com/watch?v=exmSJpJvIPs)

### 8. WebSockets & JSON-RPC 2.0 *(Shared with Track B)* — *Before `v0.2.0`*
`prism-rt` uses a single loopback **WebSocket** (`ws://127.0.0.1:<port>/rpc`) carrying strict **JSON-RPC 2.0** messages (`id`, `method`, `params`, `result` / `error`) for blueprint runs, approvals, Blackboard deltas, and terminal streams.

* **Concepts to master:** HTTP upgrade handshake, persistent bidirectional connections, sending/parsing JSON frames, per-launch bearer token authentication (preventing CSWSH), and JSON-RPC 2.0 requests vs. notifications.
* **Where it appears in `prism-rt`:** Local engine RPC server and `apps/workspace-ui` client.
* **YouTube Tutorials:**
  * [WebSockets in 100 Seconds & Beyond with Socket.io (Fireship — 9m)](http://www.youtube.com/watch?v=1BfCnjr_Vjg)
  * [WebSocket in NodeJS | Socket.IO - Real Time Messaging (Piyush Garg — 32m)](http://www.youtube.com/watch?v=UUddpbgPEJM)
  * *Hindi concept guide:* [What is WebSocket? Why is it used & how is it different from HTTP? (Apna College — 16m)](http://www.youtube.com/watch?v=favi7avxIag)
  * [JSON-RPC Explained in 4 Minutes (Requests, Errors, Batches & IDs) (Kuls Tech — 4m)](http://www.youtube.com/watch?v=WEp6b5mfnuI)
  * *(Note: These tutorials demonstrate concepts with `socket.io`; in `prism-rt`, we use standard WebSockets with Zod-validated JSON-RPC 2.0 envelopes.)*

### 9. Docker Engine API & `dockerode` — *Before `v0.3.0`*
In production code, `packages/executor` never builds raw `docker run ...` shell strings. It controls disposable tool containers programmatically via **`dockerode`** so `ScopeGate` can enforce strict network binding and automatic teardown.

* **Concepts to master:** Connecting to the Docker socket (`/var/run/docker.sock` or Windows named pipe), creating/starting ephemeral containers, attaching to a specific internal network, reading stdout/stderr streams, timeouts, and forced removal.
* **Where it appears in `prism-rt`:** `packages/executor`.
* **YouTube Tutorials:**
  * [I Built a Smart Auto-Destroying Docker Sandbox in Node.js | Part 1 (Techy Mishraji — 15m)](http://www.youtube.com/watch?v=CnyV9OmR2Cs)
  * [Creating a WebSocket Proxy to Interact with Docker Containers using dockerode (vlogommentary — 3m)](http://www.youtube.com/watch?v=pdUHKCJ3I7U)

### 10. Model Context Protocol (MCP) — *Before `v0.3.0`*
Instead of letting AI agents type raw shell commands, `prism-rt` wraps `nmap` and `hydra` inside typed **MCP Servers** that accept strict JSON inputs and return structured JSON outputs.

* **Concepts to master:** MCP Architecture (Host, Client, Server), Tools, Resources, and JSON-RPC over `stdio`.
* **Where it appears in `prism-rt`:** `packages/mcp-servers` (`nmap-mcp`, `hydra-mcp`) and `packages/executor`.
* **YouTube Tutorials:**
  * [Model Context Protocol (MCP) Explained for Beginners (KodeKloud — 24m)](http://www.youtube.com/watch?v=E2DEHOEbzks)
  * [MCP Tutorial: Build Your First MCP Server and Client from Scratch (KodeKloud — 40m)](http://www.youtube.com/watch?v=RhTiAOGwbYE)

---

## Phase 3: Track B — Electron Desktop Shell, UI & Testing

### 11. React 19 + Vite with TypeScript — *Before `v0.2.0`*
Your "Glass-Box" renderer (`apps/workspace-ui`) and its 5 pre-built UI blocks (`SplitPane`, `DataTable`, `InspectorCard`, `LiveTerminal`, `ApprovalBanner`) are built with React 19, Vite, and TypeScript.

* **Concepts to master:** Components, typed Props, `useState`, `useEffect`, conditional rendering, rendering lists (`.map()`), event handling, and Vite dev/build basics.
* **Where it appears in `prism-rt`:** `apps/workspace-ui` *(while `packages/blocks` holds the backend security and control block runtimes)*.
* **YouTube Tutorials:**
  * [TypeScript in React - Full Tutorial (freeCodeCamp.org — 52m)](http://www.youtube.com/watch?v=aJP1AbZSqz8)
  * [React & TypeScript - Course for Beginners (freeCodeCamp.org — 1h 33m)](http://www.youtube.com/watch?v=FJDVKeh7RJI)
  * *Hindi option:* [Crash Course on TypeScript with React (Chai aur Code — 44m)](http://www.youtube.com/watch?v=-AXlZw6Gatw)

### 12. Tailwind CSS — *Before `v0.2.0`*
Tailwind styles the dark-mode split-pane shell and the 5 hand-coded UI blocks internally to prevent layout overflow *(per `CON-003`, Builder LLM JSON never emits raw Tailwind classes)*.

* **Concepts to master:** Utility classes, Flexbox & CSS Grid, spacing/sizing, overflow handling (`overflow-hidden`, `min-w-0`), dark-mode styling, and responsive pane layouts.
* **Where it appears in `prism-rt`:** `apps/workspace-ui`.
* **YouTube Tutorials:**
  * [Tailwind in 100 Seconds (Fireship — 2m)](http://www.youtube.com/watch?v=mr15Xzb1Ook)
  * [Tailwind CSS v4 Full Course 2026 | Master Tailwind in One Hour (JavaScript Mastery — 54m)](http://www.youtube.com/watch?v=6biMWgD6_JY)
  * *Hindi option:* [Tailwind CSS in one Video | Sigma Web Development Course - Tutorial #98 (CodeWithHarry — 34m)](http://www.youtube.com/watch?v=-g969furGik)

### 13. Zustand (Client State Management) — *Before `v0.2.0`*
Zustand manages ephemeral UI state (active split panes, selected graph nodes, approval drawer queue, and Zod-validated snapshots hydrated from SQLite via JSON-RPC).

* **Concepts to master:** `create<StoreType>()`, selectors (to avoid unnecessary re-renders), updating nested state immutably, and keeping canonical data in SQLite (not `localStorage`).
* **Where it appears in `prism-rt`:** `apps/workspace-ui/src/stores/`.
* **YouTube Tutorials:**
  * [Zustand - Complete Tutorial (Cosden Solutions — 19m)](http://www.youtube.com/watch?v=_ngCLZ5Iz-0)
  * [Zustand React State Management Course (Simple Redux Alternative) (freeCodeCamp.org — 1h 15m)](http://www.youtube.com/watch?v=fZPgBnL2x-Q)
  * *Quick option:* [React state management crash course | Zustand (Hitesh Choudhary — 20m)](http://www.youtube.com/watch?v=KCr-UNsM3vA)

### 14. Electron, Preload & Context Bridge — *Before `v0.2.0`*
Electron wraps `apps/workspace-ui` into a cross-platform desktop app. Security depends on strict separation between the **Main Process** (OS access) and the **Renderer Process** (sandboxed React UI).

* **Concepts to master:** Main Process vs. Renderer Process lifecycle, `BrowserWindow` hardening (`contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`), **Preload scripts**, `contextBridge.exposeInMainWorld()` (our typed `window.prismBridge`), and native Save dialogs.
* **Where it appears in `prism-rt`:** `apps/desktop`.
* **YouTube Tutorials:**
  * [Electron JS in 100 Seconds (Fireship — 2m)](http://www.youtube.com/watch?v=m3OjWNFREJo)
  * [Electron Course - Code Desktop Applications (inc. React and Typescript) (freeCodeCamp.org — 3h 33m)](http://www.youtube.com/watch?v=fP-371MN0Ck)
  * [09 - Making IPC Type Safe | Build Desktop Apps with Electron JS, Vite & React (Programmer Area — 19m)](http://www.youtube.com/watch?v=nAcDjVXw2Zk)

### 15. `node-pty` + `xterm.js` (Interactive Terminal & Replay) — *Before `v0.3.0`*
On the backend, **`node-pty`** runs controlled pseudo-terminal sessions and records asciinema `.cast` logs. In the renderer, **`xterm.js`** draws a real terminal inside React fed by `terminal.data` WebSocket frames.

* **Concepts to master:** Spawning a PTY process, piping output chunks over WebSockets, syncing terminal `cols`/`rows` resize events (`terminal.resize`), and mounting `xterm.js` cleanly inside a React `useEffect` hook.
* **Where it appears in `prism-rt`:** `packages/executor` (`node-pty`) and `apps/workspace-ui` (`xterm.js`).
* **YouTube Tutorials:**
  * [How to create a Terminal inside your browser (Suryansh Anand — 17m)](http://www.youtube.com/watch?v=0lK4lqzT-fI)
  * [CovalenceConf 2019: Electron - Inside the Shell (Electron Userland — 30m)](http://www.youtube.com/watch?v=-byUH8zGIZM)

### 16. End-to-End Testing with Playwright (for Electron) — *Before `v0.4.0`*
Playwright launches the real Electron desktop app (`_electron.launch()`) to verify renderer isolation (`window.require === undefined`), `ApprovalBanner` flows, live `xterm.js` output, and **zero layout overflow** across all 4 reference blueprints.

* **Concepts to master:** Locators (`getByRole`, `getByText`), assertions (`expect(locator).toBeVisible()`), clicking/typing, launching Electron via `_electron.launch()`, and checking viewport bounding boxes.
* **Where it appears in `prism-rt`:** E2E test suites for `apps/desktop` and `apps/workspace-ui`.
* **YouTube Tutorials:**
  * [React Testing with Playwright (Complete Tutorial) (Cosden Solutions — 33m)](http://www.youtube.com/watch?v=3NW0Mz943_E)
  * [Playwright TypeScript | Getting Started (Automation Step by Step — 40m)](http://www.youtube.com/watch?v=mF9hS9hvej8)
  * [How to E2E Test Your Electron Desktop App with Playwright (vlogize — 2m)](http://www.youtube.com/watch?v=cMOoolzN5jk)

### 17. Desktop Packaging with Electron Forge — *Before `v1.0.0`*
**Electron Forge** bundles your Electron shell, built Vite renderer, compiled Node engine, and native C++ addons (`better-sqlite3`, `node-pty` rebuilt via `@electron/rebuild`) into cross-platform installers.

* **Concepts to master:** `forge.config.ts`, `package` vs. `make` scripts, platform makers (Squirrel/`.exe`, `.deb`, `.zip`/`.dmg`), and native module ABI rebuilding (avoiding `NODE_MODULE_VERSION` mismatch errors).
* **Where it appears in `prism-rt`:** `apps/desktop`.
* **YouTube Tutorials:**
  * [Create a Desktop App with Electron, React, and Vite Using Electron Forge (Piko Can Fly — 9m)](http://www.youtube.com/watch?v=XmSQtyPjbxY)
  * [Create an Installer for an Electron App using Electron Forge! (Israel Quiroz — 16m)](http://www.youtube.com/watch?v=8e4Kg8trNGo)

---

## Phase 4: PrismRT Architecture Concepts (Quick Mental Models)

You don't need full courses for these—just understand what each term means when you see it in `docs/` or in code:

1. **Deterministic DAG Execution (`packages/executor`):** A **DAG** (Directed Acyclic Graph) is a flowchart of steps where Step B waits for Step A to finish, with no infinite loops. *Deterministic* means plain TypeScript runs the JSON Blueprint—**zero AI/LLM calls** during execution (`CON-001`).
2. **Frozen Microkernel & `ScopeGate` (`packages/microkernel`):** The immutable security core (`CON-002`). Every `dockerode` launch or MCP tool call passes through `ScopeGate` (L3/L4 IP/CIDR allowlist for `10.10.20.0/24` + L7/tool-policy check) before executing.
3. **Electron Security Boundary (`apps/desktop`):** Never trust the renderer process with raw OS access. Keeping `contextIsolation: true`, `nodeIntegration: false`, and `sandbox: true` (`CON-008`) ensures even if a UI block ever rendered untrusted content, it cannot reach Node.js, SQLite, Docker, or your API keys.
4. **CSWSH & Per-Launch Session Token:** Because the local engine listens on a loopback WebSocket (`ws://127.0.0.1:<port>/rpc`), Electron generates a random 256-bit token at startup and hands it to React via `window.prismBridge`. Any random website open in Chrome that tries to connect to your localhost port gets rejected immediately.
5. **Transitive Taint Tracking (`SECRET_TAINT`):** Any DAG edge reading from `CredVault(query)` carries a `SECRET_TAINT` label transitively through intermediate nodes (such as `DataExtractor`) and **blocks** outbound network sinks before execution unless authorized via a red-alert `ApprovalGate` (`redAlertApproval: true`) showing the exact destination and payload. *(Target-derived input is separately wrapped in `UNTRUSTED` prompt delimiters.)*
6. **Native Addon ABI:** Packages like `better-sqlite3` and `node-pty` compile C++ code for a specific Node.js version. That's why we verify Node 24 compatibility in the Monorepo Scaffold task and let Electron Forge rebuild them for Electron's embedded Node version starting in `v0.2.0`.

---

## Recommended Study Strategy (So You Don't Get Stuck in "Tutorial Hell")

1. **Right now (`v0.1.0`):** Only watch **Phase 1 (Sections 1–5)** (~4–5 hours total). Track A adds **SQLite (#6)** and **Docker Compose (#7)** right before the SQLite DDL and Docker Lab tasks. That is everything you need to start coding.
2. **Weeks 4–6 (`v0.2.0`):** Watch **WebSockets (#8)**; Track A adds **Electron (#14)** and Track B adds **React (#11)**, **Tailwind (#12)**, and **Zustand (#13)**.
3. **Weeks 7–9 (`v0.3.0`):** Track A watches **`dockerode` (#9)**, **MCP (#10)**, and the `node-pty` side of **#15**; Track B watches the `xterm.js` side of **#15**.
4. **Weeks 10–14 (`v0.4.0`–`v1.0.0`):** Both watch **Playwright (#16)** right before E2E tests, and Track A watches **Electron Forge (#17)** right before final packaging.
5. **Use Antigravity as a tutor, not just a code writer:** Whenever Antigravity generates a file, highlight any block you don't recognize and ask: *"Explain this function line by line like I only know basic JavaScript."* Never merge a PR you cannot explain to your teammate.