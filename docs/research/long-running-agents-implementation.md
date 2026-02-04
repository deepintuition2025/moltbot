# Long-Running Agents Implementation & Communication

## Research Summary

This document provides a comprehensive analysis of how Moltbot implements long-running agents and the communication mechanisms used to interact with them.

---

## Table of Contents

1. [Overview](#overview)
2. [Agent Lifecycle Management](#agent-lifecycle-management)
3. [Inter-Agent Communication Patterns](#inter-agent-communication-patterns)
4. [Task/Job Orchestration](#taskjob-orchestration)
5. [Message Passing Mechanisms](#message-passing-mechanisms)
6. [Background Task Execution](#background-task-execution)
7. [Agent State Persistence](#agent-state-persistence)
8. [WebSocket & Streaming Communication](#websocket--streaming-communication)
9. [Process Spawning & Management](#process-spawning--management)
10. [Key Architectural Insights](#key-architectural-insights)
11. [File Structure Reference](#file-structure-reference)

---

## Overview

Moltbot implements a sophisticated long-running agent system with:

- **Fine-grained concurrency control** via command lanes
- **Rich inter-agent communication** with subagent registry
- **Persistent state** with atomic file operations
- **Streaming execution** with mid-run message injection
- **Background task scheduling** via cron
- **WebSocket-based real-time updates** with scope-based access
- **Resilient failover** with model fallbacks & session recovery
- **Distributed execution** with subagents and node subscriptions

---

## Agent Lifecycle Management

### Agent Execution Initialization

**Key Files:**
- `src/agents/pi-embedded-runner/run.ts`
- `src/agents/pi-embedded.ts`
- `src/auto-reply/reply/agent-runner-execution.ts`

**Core Pattern:**

Agents are initialized through `runEmbeddedPiAgent()` which:

1. Resolves model, provider, and authentication
2. Validates context windows and configuration
3. Enqueues execution in session-specific and global lanes for concurrency control
4. Handles model fallback and auth profile rotation
5. Returns an `EmbeddedPiRunResult` containing the complete execution outcome

**Execution Flow:**

```
runEmbeddedPiAgent(params: RunEmbeddedPiAgentParams)
  → enqueueSession(() => enqueueGlobal(async () => { ... }))
  → resolveModel() → validate context window
  → getApiKeyForModel() → ensureAuthProfileStore()
  → runEmbeddedAttempt() → return EmbeddedPiRunResult
```

### Active Run State Management

**Key File:** `src/agents/pi-embedded-runner/runs.ts`

**State Tracking:**

- `ACTIVE_EMBEDDED_RUNS`: `Map<string, EmbeddedPiQueueHandle>` tracks all running agents by sessionId
- `EMBEDDED_RUN_WAITERS`: `Map<string, Set<EmbeddedRunWaiter>>` manages concurrent waiters
- Lifecycle events logged via `logSessionStateChange()` with states: `"processing"`, `"idle"`

**Key Functions:**

| Function | Purpose |
|----------|---------|
| `setActiveEmbeddedRun(sessionId, handle)` | Register a running agent |
| `clearActiveEmbeddedRun(sessionId, handle)` | Clean up on completion |
| `isEmbeddedPiRunActive(sessionId)` | Query run status |
| `isEmbeddedPiRunStreaming(sessionId)` | Check if currently streaming |
| `waitForEmbeddedPiRunEnd(sessionId, timeoutMs)` | Block until completion |
| `queueEmbeddedPiMessage(sessionId, text)` | Inject messages during streaming |
| `abortEmbeddedPiRun(sessionId)` | Terminate active run |

### Session Write Locking

**Key File:** `src/agents/session-write-lock.ts`

**Purpose:** Prevent concurrent modifications to session files during execution

**Implementation:**

- File-based lock mechanism with PID tracking
- Synchronous cleanup on process termination via signal handlers
- Lock file format: `{ pid: number, createdAt: string }`
- Handles dead process detection with `process.kill(pid, 0)`
- Auto-releases stale locks

---

## Inter-Agent Communication Patterns

### Subagent Spawning & Communication

**Key Files:**
- `src/agents/tools/sessions-spawn-tool.ts`
- `src/agents/subagent-announce.ts`
- `src/agents/subagent-registry.ts`
- `src/agents/subagent-announce-queue.ts`

**Subagent Lifecycle:**

1. **Spawn Phase** (`sessions_spawn` tool):
   - Creates isolated session with unique key
   - Registers run in subagent registry
   - Optionally restricts to allowlisted agents
   - Returns background run ID immediately
   - Task execution happens asynchronously

2. **Wait & Completion Phase**:

```typescript
interface SubagentRunRecord {
  runId: string
  childSessionKey: string
  requesterSessionKey: string
  task: string
  cleanup: "delete" | "keep"
  createdAt: number
  startedAt?: number
  endedAt?: number
  outcome?: SubagentRunOutcome
  archiveAtMs?: number
  cleanupCompletedAt?: number
}
```

3. **Announcement Phase** (automatic):
   - Waits for subagent completion
   - Announces result back to requester
   - Respects delivery context (channel, account, thread)
   - Handles queue buffering with debounce

**Subagent Session Key Format:**

```
Pattern: subagent:{agentId}:{parentSessionKey}:{childId}
Example: subagent:assistant:main:abc123def456
```

### Agent-to-Agent Messaging Architecture

**Key File:** `src/agents/tools/agent-step.ts`

**Nested Agent Execution:**

```typescript
async runAgentStep(params: {
  sessionKey: string
  message: string
  extraSystemPrompt: string
  timeoutMs: number
  channel?: string
  lane?: string  // Uses AGENT_LANE_NESTED for isolation
}): Promise<string | undefined>
```

**Flow:**

1. Calls `agent.wait()` gateway method with timeout
2. Awaits completion with `waitForEmbeddedPiRunEnd()`
3. Reads result via `readLatestAssistantReply()`
4. Executes in dedicated "nested" lane for concurrency control

### Tool Message Queueing (Mid-Stream Communication)

During streaming agent execution, external actors can queue messages:

- `queueEmbeddedPiMessage(sessionId, text)`: Non-blocking message injection
- Validates streaming state, compaction state
- Enqueues in message queue for processing before stream ends
- Fails gracefully if no active run or not streaming

---

## Task/Job Orchestration

### Cron Job System

**Key Files:**
- `src/cron/service/jobs.ts`
- `src/gateway/server-cron.ts`

**Job Specification:**

```typescript
interface CronJob {
  id: string
  agentId?: string
  name: string
  description?: string
  enabled: boolean
  deleteAfterRun?: boolean
  createdAtMs: number
  updatedAtMs: number
  schedule: CronSchedule
  sessionTarget: "main" | "isolated"
  wakeMode?: "soft" | "hard"
  payload: CronPayload
  isolation?: IsolationConfig
  state: {
    nextRunAtMs?: number
    runningAtMs?: number
    lastRunAtMs?: number
    lastStatus?: "ok" | "error" | "timeout"
    lastError?: string
    lastErrorAt?: number
  }
}
```

**Schedule Types:**

| Type | Description | Example |
|------|-------------|---------|
| `"cron"` | Standard cron expressions | `"0 9 * * *"` |
| `"recurring"` | Interval-based | `{ interval: "1h" }` |
| `"at"` | One-shot execution | Specific timestamp |
| `"heartbeat"` | Agent heartbeat schedule | - |

**Payload Types:**

| Type | Purpose |
|------|---------|
| `"agentTurn"` | Run isolated agent with custom prompt |
| `"systemEvent"` | Enqueue system text for next turn |
| `"unknown"` | Generic command (payload passed as-is) |

**Stuck Run Detection:**

```
STUCK_RUN_MS = 2 * 60 * 60 * 1000  // 2 hours
If running > 2 hours: clears runningAtMs marker
```

### System Events Queue

**Key File:** `src/infra/system-events.ts`

**In-Memory, Ephemeral Queue:**

```typescript
type SystemEvent = { text: string; ts: number }
const MAX_EVENTS = 20  // per session
```

**Usage Pattern:**

1. `enqueueSystemEvent(text, { sessionKey, contextKey? })`: Add event
2. Events prepended to next prompt automatically
3. `drainSystemEvents(sessionKey)`: Retrieve and clear
4. `isSystemEventContextChanged()`: Detect context switches
5. NO persistence (intentionally ephemeral)

---

## Message Passing Mechanisms

### Gateway RPC Protocol

**Key Files:**
- `src/gateway/server-methods.ts`
- `src/gateway/server-methods/types.ts`

**Core Methods for Agent Communication:**

| Method | Purpose |
|--------|---------|
| `agent(params)` | Trigger agent execution |
| `agent.wait(runId, timeoutMs)` | Block until completion |
| `chat.send(sessionKey, message)` | Queue message |
| `chat.history(sessionKey, limit)` | Retrieve conversation |
| `sessions.send(...)` | Cross-session communication |
| `sessions.spawn(...)` | Subagent creation |

**Request-Response Pattern:**

```typescript
type GatewayRequest = {
  type: "request"
  method: string
  params: Record<string, unknown>
  id: string
}

type GatewayResponse = {
  type: "response" | "error"
  id: string
  result?: unknown
  error?: { message: string; code: number }
}
```

### WebSocket Broadcasting

**Key Files:**
- `src/gateway/server-broadcast.ts`
- `src/gateway/server/ws-connection.ts`

**Broadcast Pattern:**

```typescript
broadcast(
  event: string,
  payload: unknown,
  opts?: {
    dropIfSlow?: boolean
    stateVersion?: { presence?: number; health?: number }
  }
)
```

**Features:**

- Scope-based access control (OPERATOR_ADMIN, APPROVALS_SCOPE, PAIRING_SCOPE)
- Slow consumer detection (`bufferedAmount > MAX_BUFFERED_BYTES`)
- Drops slow clients to prevent backpressure
- Sequential numbering (`seq` field) per event
- State version tracking for client sync

**Event Types:**

| Event | Purpose |
|-------|---------|
| `"agent"` | Agent execution events (with smart filtering) |
| `"chat"` | Chat messages and reactions |
| `"health"` | System health state |
| `"presence"` | Device/node presence changes |

### Node Subscriptions & Remote Events

**Key File:** `src/gateway/server-node-subscriptions.ts`

**Subscription Model:**

```typescript
interface NodeSubscriptionManager {
  subscribe(nodeId: string, sessionKey: string): void
  unsubscribe(nodeId: string, sessionKey: string): void
  unsubscribeAll(nodeId: string): void
  sendToSession(sessionKey: string, event: string, payload: unknown): void
  sendToAllSubscribed(event: string, payload: unknown): void
  sendToAllConnected(event: string, payload: unknown): void
}
```

**Use Cases:**

- Remote iOS/Android nodes receiving voice transcripts
- Mobile app pushing agent events to node
- Voice.transcript event → system event → next prompt
- Node acknowledgment of execution

---

## Background Task Execution

### Command Lane System (Concurrency Control)

**Key Files:**
- `src/process/command-queue.ts`
- `src/process/lanes.ts`

**Lane Architecture:**

```typescript
enum CommandLane {
  Main = "main"           // Default serial execution
  Cron = "cron"           // Background cron jobs
  Subagent = "subagent"   // Spawned agents
  Nested = "nested"       // Nested agent steps
}
```

**Lane State:**

```typescript
interface LaneState {
  lane: string
  queue: QueueEntry[]
  active: number
  maxConcurrent: number   // Configurable per lane
  draining: boolean
}
```

**Concurrency Control:**

```typescript
setCommandLaneConcurrency(lane: string, maxConcurrent: number)
// Main: 1 (serialized)
// Cron: Configurable (default varies)
// Subagent: Configurable
// Nested: Configurable
```

**Queue Management:**

```typescript
enqueueCommandInLane<T>(
  lane: string,
  task: () => Promise<T>,
  opts?: {
    warnAfterMs?: number  // Default 2000ms
    onWait?: (waitMs: number, queuedAhead: number) => void
  }
): Promise<T>
```

### Announce Queue (Result Broadcasting)

**Key File:** `src/agents/subagent-announce-queue.ts`

**Per-Origin Queue Management:**

```typescript
interface AnnounceQueueItem {
  prompt: string
  summaryLine?: string
  enqueuedAt: number
  sessionKey: string
  origin?: DeliveryContext
  originKey?: string
}

interface AnnounceQueueSettings {
  mode: QueueMode              // "individual" | "collect"
  debounceMs?: number          // Default 1000
  cap?: number                 // Default 20
  dropPolicy?: QueueDropPolicy // "old" | "new" | "summarize"
}
```

**Modes:**

- `"individual"`: Send each immediately
- `"collect"`: Batch multiple results
- Debounce prevents spammy broadcasts
- Drop policy when cap exceeded

### Bash Process Registry

**Key Files:**
- `src/agents/bash-process-registry.ts`
- `src/agents/bash-tools.process.ts`

**Process Session Tracking:**

```typescript
interface ProcessSession {
  id: string
  command: string
  scopeKey?: string
  sessionKey?: string
  notifyOnExit?: boolean
  child?: ChildProcessWithoutNullStreams
  stdin?: SessionStdin
  pid?: number
  startedAt: number
  cwd?: string
  maxOutputChars: number
  totalOutputChars: number
  pendingStdout: string[]
  pendingStderr: string[]
  aggregated: string
  tail: string
  exitCode?: number | null
  exited: boolean
  truncated: boolean
  backgrounded: boolean
}
```

**Job TTL:**

```
DEFAULT_JOB_TTL_MS = 30 * 60 * 1000      // 30 minutes
MIN_JOB_TTL_MS = 60 * 1000               // 1 minute
MAX_JOB_TTL_MS = 3 * 60 * 60 * 1000      // 3 hours
Configurable via PI_BASH_JOB_TTL_MS env var
```

---

## Agent State Persistence

### Session Store Architecture

**Key File:** `src/config/sessions.ts` (and `src/config/sessions/`)

**Session Storage:**

```typescript
interface SessionEntry {
  sessionId: string
  updatedAt: number
  thinkingLevel?: ThinkLevel
  verboseLevel?: VerboseLevel
  reasoningLevel?: ReasoningLevel
  systemSent?: boolean
  sendPolicy?: string
  lastChannel?: string
  lastTo?: string
  totalTokens?: number
  inputTokens?: number
  outputTokens?: number
  cacheReadTokens?: number
  cacheWriteTokens?: number
}
```

**Storage Paths:**

```
~/.clawdbot/sessions/
├── sessions.json              // Main session store
├── sessions-metadata.json     // Extra metadata
└── agent/{agentId}/
    └── sessions/
        ├── {sessionId}.jsonl  // Agent Pi transcript
        └── {sessionId}.metadata.json
```

**Concurrent Access Pattern:**

```typescript
updateSessionStore(storePath: string, updater: (store) => void)
  → acquireSessionWriteLock()
  → readFile → parse JSON
  → call updater function
  → writeFile
  → releaseSessionWriteLock()
```

### Session Transcript Management

**Key Aspects:**

- Pi sessions (conversation history) stored in JSONL format
- One message per line (newline-delimited JSON)
- Compressed on demand via `compactEmbeddedPiSession()`
- Transcript can be reset on critical errors

**Transcript Reset Reasons:**

- Context overflow
- Compaction failure (schema validation)
- Google turn order conflicts
- High token usage

---

## WebSocket & Streaming Communication

### WebSocket Server Architecture

**Key Files:**
- `src/gateway/server-ws-runtime.ts`
- `src/gateway/server/ws-connection.ts`
- `src/gateway/server/ws-connection/message-handler.ts`

**Attachment Pattern:**

```typescript
attachGatewayWsHandlers({
  wss: WebSocketServer
  clients: Set<GatewayWsClient>
  port: number
  resolvedAuth: ResolvedGatewayAuth
  gatewayMethods: string[]
  events: string[]
  broadcast: (event, payload, opts) => void
  context: GatewayRequestContext
})
```

**Client State:**

```typescript
interface GatewayWsClient {
  socket: WebSocket
  connect: {
    id: string
    role: "operator" | "user"
    scopes?: string[]
    authorizedAt: number
    lastFrameMs: number
  }
}
```

**Handshake Process:**

1. Connection upgrade to WebSocket
2. Timeout: `getHandshakeTimeoutMs()` (configurable)
3. Client sends identify message with auth token
4. Server validates credentials
5. Client added to broadcast set
6. Frame handlers attached for method calls

### Streaming Communication

**Key Files:**
- `src/agents/pi-embedded-subscribe.ts`
- `src/agents/pi-embedded-subscribe.handlers.ts`

**Event Stream for Running Agent:**

```typescript
type EmbeddedPiSubscribeEvent =
  | { type: "message_start"; ... }
  | { type: "message_update"; delta: { type: "text_delta"; text: string } }
  | { type: "message_end"; ... }
  | { type: "tool_execution_start"; ... }
  | { type: "tool_execution_update"; ... }
  | { type: "tool_execution_end"; ... }
  | { type: "agent_start"; ... }
  | { type: "agent_end"; ... }
  | { type: "auto_compaction_start"; ... }
  | { type: "auto_compaction_end"; ... }
```

**Streaming State Machine:**

- Tracks inline code spans to avoid splitting markdown
- Detects `<think>...</think>` blocks for reasoning
- Detects `<final>...</final>` tags for output
- Emits partial text at paragraph/newline/sentence boundaries
- Supports reasoning stream (separate channel)

**Block Chunking:**

```typescript
interface BlockReplyChunking {
  minChars: number        // Minimum chunk size
  maxChars: number        // Maximum chunk size
  breakPreference: "paragraph" | "newline" | "sentence"
}
```

---

## Process Spawning & Management

### Child Process Bridge

**Key File:** `src/process/child-process-bridge.ts`

**Signal Propagation:**

```typescript
attachChildProcessBridge(child: ChildProcess, {
  signals?: NodeJS.Signals[]  // Default: SIGTERM, SIGINT, SIGHUP, SIGQUIT
  onSignal?: (signal: NodeJS.Signals) => void
}): { detach: () => void }
```

**Behavior:**

- Mirrors process signals to child
- Automatically detaches on child exit/error
- Platform-aware (Windows: SIGTERM/SIGINT/SIGBREAK)

### Spawn Utils

**Key File:** `src/process/spawn-utils.ts`

Utilities for controlled process spawning with proper signal handling.

---

## Key Architectural Insights

### Serialization & Concurrency Strategy

- **Main lane**: Strict serial execution (max=1) for stability
- **Cron lane**: Configurable parallelism for background jobs
- **Subagent lane**: Isolated spawned agents
- **Nested lane**: Tool-triggered sub-calls
- Per-lane queue with wait callbacks for UI progress

### State Consistency

- Session write locks prevent concurrent modifications
- File-based persistence with atomic writes
- Agent run context registered before execution
- Session metadata auto-updated with usage
- System events buffered in-memory (no persistence)

### Failure Resilience

- Model fallback chains on context/auth errors
- Session reset on critical failures (compaction, context)
- Stuck run detection (2-hour timeout in cron)
- Graceful degradation of slow WebSocket clients
- Subagent cleanup with optional session deletion

### Communication Patterns Summary

| Pattern | Description |
|---------|-------------|
| **Synchronous** | Direct RPC calls via `callGateway()` |
| **Asynchronous** | Subagent spawning with late announcement |
| **Streaming** | WebSocket events during execution |
| **Broadcasting** | Results pushed to all subscribed clients |
| **Queued** | Announcement queue with debounce & coalescing |

### Long-Running Operation Support

- Explicit timeout parameters on all async operations
- Heartbeat polling for offline clients
- Session persistence across restarts
- Subagent registry persisted to disk
- Cron job state saved with last run metadata

---

## File Structure Reference

### Core Agent Files

| Path | Purpose |
|------|---------|
| `src/agents/pi-embedded-runner/` | Agent execution |
| `src/agents/pi-embedded-subscribe.ts` | Streaming handling |
| `src/agents/subagent-*` | Multi-agent orchestration |
| `src/agents/bash-process-registry.ts` | Bash process tracking |

### Gateway & Communication

| Path | Purpose |
|------|---------|
| `src/gateway/server*.ts` | Server initialization & routing |
| `src/gateway/server-methods/` | RPC handlers |
| `src/gateway/server/ws-*` | WebSocket implementation |
| `src/gateway/server-broadcast.ts` | Event broadcasting |

### Task Orchestration

| Path | Purpose |
|------|---------|
| `src/process/command-queue.ts` | Lane-based concurrency |
| `src/process/lanes.ts` | Lane definitions |
| `src/cron/` | Cron job system |
| `src/auto-reply/reply/queue/` | Message queuing |

### State Management

| Path | Purpose |
|------|---------|
| `src/config/sessions/` | Session persistence |
| `src/agents/session-write-lock.ts` | Concurrent access |
| `src/infra/agent-events.ts` | Event streaming |
| `src/infra/system-events.ts` | Ephemeral queues |

### Utilities

| Path | Purpose |
|------|---------|
| `src/process/child-process-bridge.ts` | Process management |
| `src/process/spawn-utils.ts` | Spawn utilities |
| `src/infra/heartbeat-*.ts` | Periodic polling |

---

## Conclusion

Moltbot's long-running agent implementation is characterized by:

1. **Layered concurrency control** - Command lanes isolate different execution contexts
2. **Robust state management** - File-based persistence with write locks ensures consistency
3. **Flexible communication** - Multiple patterns (RPC, streaming, broadcast) for different needs
4. **Resilient execution** - Automatic failover, stuck detection, and graceful degradation
5. **Extensible architecture** - Plugin-based handlers and configurable behaviors

The system prioritizes correctness (write locks, atomic updates), observability (event streams, run contexts), and extensibility (lane-based concurrency, pluggable handlers).

---

*Research conducted: February 2026*
*Codebase: moltbot (https://github.com/deepintuition2025/moltbot)*
