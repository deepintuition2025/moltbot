# Moltbot Long-Term Memory Implementation Research Report

**Date:** January 28, 2026
**Repository:** https://github.com/moltbot/moltbot.git
**Documentation:** https://docs.molt.bot/concepts/context

---

## Executive Summary

Moltbot implements a sophisticated multi-layered memory architecture that combines:
1. **Session Persistence** - Conversation history stored in JSONL files
2. **Context Pruning** - In-memory optimization to stay within token limits
3. **Auto-Compaction** - Summarization of old conversations
4. **Memory Flush** - Pre-compaction knowledge capture
5. **Long-Term Memory** - Vector-indexed markdown files for semantic search

The key insight: **Context ≠ Memory**. Context is the temporary window sent to the model; memory is durable knowledge stored on disk and searchable across sessions.

---

## 1. CONCEPTUAL ARCHITECTURE

### 1.1 Three-Tier Memory Model

**Tier 1: Session Transcript (Persistent)**
- JSONL files storing complete conversation history
- Located at: `~/.clawdbot/agents/<agentId>/sessions/<sessionId>.jsonl`
- Never automatically deleted, only modified during compaction
- Each line is a JSON record with type: "message" or "session"

**Tier 2: Context Window (Transient)**
- What gets sent to the model for each request
- Bounded by model's token limit (e.g., 200K tokens)
- Dynamically constructed from: system prompt + session history + current request
- Subject to pruning (in-memory only) to fit within limits

**Tier 3: Long-Term Memory (Indexed)**
- Markdown files: `MEMORY.md` and `memory/YYYY-MM-DD.md`
- Vector embeddings stored in SQLite for semantic search
- Accessible via `memory_search` and `memory_get` tools
- Survives session resets and compactions

### 1.2 Key Distinction

From the documentation:
> "Context is *not the same thing* as 'memory': memory can be stored on disk and reloaded later; context is what's inside the model's current window."

---

## 2. SESSION MANAGEMENT

### 2.1 Session Entry Structure

**Core Files:**
- `src/config/sessions/types.ts` - Type definitions
- `src/config/sessions/store.ts` - Persistence and caching
- `src/gateway/session-utils.ts` - Utilities

**Session Entry Schema:**
```typescript
SessionEntry {
  // Identity
  sessionId: string (UUID)
  sessionFile: string (path to JSONL)
  updatedAt: number (timestamp)

  // Token Tracking
  totalTokens: number
  inputTokens: number
  outputTokens: number
  contextTokens: number

  // Compaction Tracking
  compactionCount: number
  memoryFlushAt: number (compaction count when flush occurred)
  memoryFlushCompactionCount: number

  // Routing
  channel: string (telegram, discord, cli)
  subject: string (user identifier)
  groupId?: string
  groupChannel?: string
  space?: string
  origin?: string
  deliveryContext?: object

  // Configuration
  modelOverride?: string
  providerOverride?: string
  thinkingLevel?: string
  verboseLevel?: string
  reasoningLevel?: string
  sendPolicy?: string

  // Metadata
  label?: string
  displayName?: string
  skillsSnapshot?: object
  systemPromptReport?: object
  spawnedBy?: string (parent session key)
}
```

### 2.2 Session Key Format

Sessions are identified by composite keys:

- **Direct chats:** `agent:<agentId>:<mainKey>` (default: "main")
- **Group chats:** `agent:<agentId>:<channel>:group:<id>`
- **Channel messages:** `agent:<agentId>:<channel>:channel:<id>`
- **Cron jobs:** `cron:<job.id>`
- **Webhooks:** `hook:<uuid>`

DM scope options:
- `per-peer`: One session per user across all channels
- `per-channel-peer`: One session per user per channel
- `per-account-channel-peer`: One session per account per channel per user

### 2.3 Session Storage

**Metadata Store:**
- Location: `~/.clawdbot/agents/<agentId>/sessions/sessions.json`
- Maps `sessionKey -> SessionEntry`
- TTL cache: 45-second in-memory cache (configurable)
- File mtime checked to invalidate stale cache

**Session Files:**
- Location: `~/.clawdbot/agents/<agentId>/sessions/<sessionId>.jsonl`
- Format: JSON Lines (one JSON object per line)
- Telegram topics: `<sessionId>-topic-<threadId>.jsonl`
- Managed by `SessionManager` from `@mariozechner/pi-coding-agent`

### 2.4 Session Lifecycle

**Reset Policy:**
- Daily reset at 4 AM gateway host time (default)
- Idle-based reset (configurable per session type)
- Per-channel overrides take precedence
- Commands: `/new` or `/reset` fork to new session ID

**Freshness Evaluation:**
- `evaluateSessionFreshness()` checks against most recent reset time
- Compares session `updatedAt` timestamp to reset boundaries
- Creates new session if stale

---

## 3. CONTEXT PRUNING

### 3.1 Architecture

**Core Files:**
- `src/agents/pi-extensions/context-pruning/pruner.ts` - Pruning algorithm
- `src/agents/pi-extensions/context-pruning/settings.ts` - Configuration
- `src/agents/pi-extensions/context-pruning/extension.ts` - Event hook

**Key Principle:** Pruning is **in-memory only** and **per-request**. It does NOT modify the session JSONL transcript.

### 3.2 Pruning Algorithm

**Token Estimation:**
- Character-based heuristic: 1 token ≈ 4 characters
- Images estimated at ~8,000 characters each
- Tool calls serialized to JSON for sizing

**Phase 1: Soft Trimming**
- **Trigger:** Context usage > 30% of window (default `softTrimRatio: 0.3`)
- **Action:** Truncate tool result messages (not images)
- **Method:** Keep first N + last N characters (default: 1,500 + 1,500)
- **Note appended:** `[Tool result trimmed: kept first X chars and last Y chars...]`

**Phase 2: Hard Clearing**
- **Trigger:** Context usage > 50% of window (default `hardClearRatio: 0.5`)
- **Condition:** Total prunable tool chars > 50,000 (default `minPrunableToolChars`)
- **Action:** Replace eligible tool results with placeholder
- **Placeholder:** `[Old tool result content cleared]`

**Protection Rules:**
- Keeps last 3 assistant messages intact (default `keepLastAssistants: 3`)
- Protects everything before first user message (bootstrap safety)
- Skips image-containing tool results
- Respects tool allow/deny patterns

### 3.3 Configuration

```typescript
{
  mode: "cache-ttl",              // Only active mode
  ttlMs: 300000,                  // 5-minute cache TTL
  keepLastAssistants: 3,          // Protect last N assistant messages
  softTrimRatio: 0.3,             // Trigger at 30% window
  hardClearRatio: 0.5,            // Trigger at 50% window
  minPrunableToolChars: 50000,    // Min tool chars to enable hard-clear

  tools: {
    allow?: string[],             // Glob patterns for tools to prune
    deny?: string[]               // Glob patterns for tools to never prune
  },

  softTrim: {
    maxChars: 4000,               // Only trim if result > this
    headChars: 1500,              // Keep first N chars
    tailChars: 1500               // Keep last N chars
  },

  hardClear: {
    enabled: true,                // Enable hard clearing
    placeholder: "[Old tool result content cleared]"
  }
}
```

### 3.4 Execution Flow

**Event Hook:**
- Extension listens on `context` event (fires before every model request)
- Checks TTL: only prunes if time since `lastCacheTouchAt` > TTL
- Updates `lastCacheTouchAt` timestamp when pruning occurs
- Returns modified message array or `undefined` if no changes

**Cache TTL Mode:**
- Default: 5-minute TTL between pruning operations
- Prevents excessive pruning on rapid-fire requests
- Balances context optimization with processing overhead

---

## 4. AUTO-COMPACTION (SUMMARIZATION)

### 4.1 Architecture

**Core Files:**
- `src/agents/compaction.ts` - Compaction logic and chunking
- `src/agents/pi-extensions/compaction-safeguard.ts` - Runtime validation

**Purpose:** Summarize old conversation history when approaching context limit, creating a durable summary that persists in the session transcript.

### 4.2 Trigger Conditions

**Threshold Calculation:**
```
threshold = contextWindow - reserveTokensFloor - softThresholdTokens
```

- **contextWindow:** Model's max tokens (e.g., 200,000 for Claude Sonnet)
- **reserveTokensFloor:** Safety buffer (default: 20,000 tokens)
- **softThresholdTokens:** Memory flush buffer (default: 4,000 tokens)

**Example:** For 200K context window:
- Compaction threshold: 200,000 - 20,000 - 4,000 = 176,000 tokens
- When session reaches ~176K tokens, compaction triggers

### 4.3 Compaction Process

**Step 1: Message Chunking**

Two chunking strategies:

1. **Token Share Split:** `splitMessagesByTokenShare(messages, numChunks)`
   - Divides messages into equal token-sized chunks
   - Default: 2 chunks (older half + newer half)

2. **Max Token Chunks:** `chunkMessagesByMaxTokens(messages, maxTokens)`
   - Creates chunks not exceeding token limit
   - Adaptive chunk ratio based on average message size

**Step 2: Summary Generation**

- Uses `generateSummary()` from `@mariozechner/pi-coding-agent`
- Prompt emphasizes: preserve decisions, TODOs, constraints, key facts
- If multiple chunks, merges partial summaries with `MERGE_SUMMARIES_INSTRUCTIONS`
- Fallback: `"No prior history."` if generation fails

**Step 3: Persistence**

- Summary stored as synthetic message in session JSONL
- Replaces old message range in transcript
- Future requests load summary + recent messages
- Session entry's `compactionCount` incremented

### 4.4 Safety Features

**Compaction Safeguard Extension:**
- Validates model context window availability
- Checks token estimation accuracy
- Prevents unintended re-compaction loops
- Reports errors if compaction repeatedly fails

**Multi-Chunk Merging:**
- If initial chunking produces summaries still too large
- Second-pass merging consolidates partial summaries
- Ensures final summary fits within context budget

---

## 5. MEMORY FLUSH (PRE-COMPACTION)

### 5.1 Architecture

**Core Files:**
- `src/auto-reply/reply/memory-flush.ts` - Flush configuration and triggers
- `src/agents/tools/memory-tool.ts` - Memory tool definitions

**Purpose:** Run a silent agentic turn before compaction to capture durable memories to disk.

### 5.2 Trigger Conditions

**When Memory Flush Fires:**
1. Session token count > compaction threshold
2. Workspace is writable (not sandboxed with `workspaceAccess: "ro"`)
3. Once per compaction cycle (tracked by `memoryFlushCompactionCount`)

**Threshold:**
```
threshold = contextWindow - reserveTokensFloor - softThresholdTokens
```
- Default `softThresholdTokens: 4000` provides room for the flush turn

### 5.3 Silent Turn Execution

**System Prompt:**
```
Session nearing compaction. Store durable memories now.
```

**User Prompt:**
```
Write any lasting notes to memory/YYYY-MM-DD.md;
reply with NO_REPLY if nothing to store.
```

**Behavior:**
- Model executes with access to file tools
- Can write to `memory/YYYY-MM-DD.md` (append-only)
- Replies with `NO_REPLY` token → no user-visible message
- Flush completion updates `memoryFlushCompactionCount`

### 5.4 Configuration

```json5
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,
        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000,
          prompt: "Write lasting notes to memory/YYYY-MM-DD.md...",
          systemPrompt: "Session near auto-compaction; capture durable memories to disk."
        }
      }
    }
  }
}
```

**Key Insight:** This mechanism ensures important context isn't lost during compaction. The model proactively extracts key decisions, facts, and TODOs before old messages are summarized.

---

## 6. LONG-TERM MEMORY (VECTOR-INDEXED)

### 6.1 Architecture

**Core Files:**
- `src/memory/memory-schema.ts` - SQLite schema for embeddings
- `src/memory/session-files.ts` - Session transcript extraction
- `src/agents/memory-search.ts` - Memory search configuration
- `docs/concepts/memory.md` - Full documentation

**Purpose:** Persistent, searchable knowledge base independent of session context limits.

### 6.2 Memory Files

**1. MEMORY.md**
- **Purpose:** Curated long-term memory (decisions, preferences, durable facts)
- **Loading:** Only in main/private sessions (not group contexts)
- **Path:** Workspace-relative
- **Use Case:** High-value persistent knowledge

**2. memory/YYYY-MM-DD.md**
- **Purpose:** Daily log (append-only)
- **Loading:** Today + yesterday loaded at session start
- **Path:** Workspace-relative
- **Use Case:** Temporal event tracking

**3. Extra Paths**
- **Purpose:** Additional markdown files/directories to index
- **Path:** Absolute or workspace-relative
- **Use Case:** Project-specific docs, notes, codebases

### 6.3 Vector Index Infrastructure

**SQLite Database:**
- **Location:** `~/.clawdbot/memory/<agentId>.sqlite`
- **Schema:**
  - `meta`: version, metadata
  - `files`: path, hash, mtime, size, source
  - `chunks`: text, embedding, line ranges, hash
  - `embedding_cache`: cached provider embeddings

**Chunking Strategy:**
- Default: 400 tokens per chunk with 80-token overlap
- Extracts and normalizes session text (user/assistant dialogue)
- Builds chunk-level embeddings for semantic search
- Preserves line ranges for snippet extraction

### 6.4 Embedding Providers

**Auto-Selection (Default):**
1. Local model (if configured and exists)
2. OpenAI (if API key available)
3. Gemini (if API key available)
4. Disabled otherwise

**Batch Indexing (OpenAI/Gemini):**
- Enabled by default for cost/speed optimization
- Uses Batch API with discounted pricing
- Configurable: concurrency (default: 2), poll interval, timeout
- Async processing with status tracking

**Local Embeddings:**
- Uses `node-llama-cpp` with GGUF models
- Default model: `hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf`
- Size: ~600 MB, auto-downloads on first use
- Fully offline, no API calls

### 6.5 Hybrid Search (Vector + BM25)

**Search Modes:**

1. **Vector Search:**
   - Semantic matching via cosine similarity
   - Example: "Mac Studio" matches "the gateway machine"
   - Captures meaning, not just keywords

2. **BM25 (Full-Text Search):**
   - SQLite FTS5 for keyword matching
   - Example: exact IDs, code symbols, rare terms
   - Fast, deterministic

**Scoring:**
```
finalScore = vectorWeight * vectorScore + textWeight * textScore
```
- Default weights: 70% vector, 30% text
- Configurable per search

**Vector Acceleration:**
- Optional `sqlite-vec` extension for fast distance queries
- Falls back to in-process cosine similarity if unavailable
- Significant performance boost for large indexes

### 6.6 Memory Tools

**1. memory_search**

**Parameters:**
- `query`: Search string (semantic)
- `maxResults`: Max snippets to return (default: varies)
- `minScore`: Score threshold (0-1)
- `sources`: "memory" | "sessions" | "both" (experimental)

**Returns:**
```typescript
{
  snippets: [
    {
      content: string,          // ~700 chars max
      filePath: string,
      fromLine: number,
      toLine: number,
      score: number,            // 0-1
      provider: string,         // "openai" | "gemini" | "local"
    }
  ]
}
```

**Behavior:**
- Searches MEMORY.md + memory/*.md by default
- Optionally searches session transcripts (if `experimental.sessionMemory` enabled)
- Returns ranked snippets with context

**2. memory_get**

**Parameters:**
- `path`: File path (workspace-relative)
- `from`: Start line (optional)
- `lines`: Line count (optional)

**Returns:**
Full file content or specified line range.

**Restrictions:**
- Only works with memory files (MEMORY.md, memory/*.md, extraPaths)
- Prevents arbitrary file access

### 6.7 Session Memory Search (Experimental)

**Feature Flag:** `experimental.sessionMemory: true`

**Functionality:**
- Indexes session transcripts alongside memory files
- Enables semantic search across all conversations
- Delta-based async syncing (triggers: 100 KB or 50 messages)

**Storage:**
- Session logs isolated per agent
- Path: `~/.clawdbot/agents/<agentId>/sessions/*.jsonl`

**Use Case:** Search across all past conversations for forgotten context.

### 6.8 Embedding Cache

**Purpose:** Avoid re-embedding unchanged text

**Mechanism:**
- Stores chunk embeddings in SQLite
- Tracks provider/model/endpoint fingerprint
- Auto-reindexes if provider/model/chunking changes

**Benefits:**
- Faster indexing on subsequent runs
- Reduced API costs
- Incremental updates

---

## 7. SESSION TOOLS (AGENT-ACCESSIBLE)

### 7.1 Available Tools

**1. sessions_list**

**File:** `src/agents/tools/sessions-list-tool.ts`

**Parameters:**
- `kinds`: Filter by session type (array)
- `limit`: Max sessions to return
- `activeMinutes`: Filter by recent activity
- `messageLimit`: Truncate message history

**Returns:** Session metadata, message counts, model info

**Visibility:** Respects sandbox rules (spawned-only if restricted)

**2. sessions_spawn**

**File:** `src/agents/tools/sessions-spawn-tool.ts`

**Parameters:**
- `task`: Task description (required)
- `label`: Human-readable label
- `agentId`: Target agent ID
- `model`: Model override
- `thinkingLevel`: Thinking level override
- `timeout`: Max execution time
- `cleanupPolicy`: "always" | "never" | "on-success"

**Behavior:**
- Spawns background sub-agent session
- Executes task autonomously
- Announces result back to parent session

**3. sessions_send**

**Parameters:**
- `sessionKey`: Target session key
- `message`: Message content

**Behavior:**
- Sends message to another session
- Routes through gateway for visibility control

**4. session_status**

**Returns:**
- Current session token usage
- Thinking/verbose levels
- Compaction count
- Model info

### 7.2 Agent-to-Agent Policy

**Configuration:** `cfg.tools.agentToAgent`

**Control:**
- `allow`: Glob patterns for agents that can communicate
- Example: `["agent:*"]` allows all agents

**Enforcement:** `createAgentToAgentPolicy()` validates session access

**Use Case:** Multi-agent orchestration, delegation, spawning

---

## 8. IMPLEMENTATION DETAILS

### 8.1 Context Window Lookup

**Source:** Provider catalog (`src/providers/`)

**Fallback:** `DEFAULT_CONTEXT_TOKENS = 200000`

**Per-Session Storage:** Context window stored in `SessionEntry` for reference

**Models Supported:**
- Claude Sonnet 4.5: 200K tokens
- Claude Opus 4.5: 200K tokens
- GPT-4 Turbo: 128K tokens
- Gemini 2.0 Flash: 1M tokens

### 8.2 Token Tracking

**Fields in SessionEntry:**
- `inputTokens`: Cumulative input tokens
- `outputTokens`: Cumulative output tokens
- `totalTokens`: Sum of input + output
- `contextTokens`: Current context window usage

**Update Timing:** After each completion

**Usage:** Triggers compaction and memory flush thresholds

### 8.3 Session Cache

**TTL:** 45 seconds (default)

**Mechanism:**
- In-memory cache: `sessionKey -> { entry, mtime, cachedAt }`
- File mtime checked to invalidate stale entries
- Cache miss: read from `sessions.json`

**Benefits:**
- Reduces filesystem reads during high-volume operations
- Maintains consistency via mtime checking

### 8.4 Delivery Context Normalization

**Purpose:** Preserve routing information for session replies

**Fields:**
- `channel`: Source channel (telegram, discord, cli)
- `to`: Target identifier (chat ID, user ID)
- `accountId`: Account/bot identifier
- `threadId`: Thread/topic identifier

**Fallback Fields:**
- `lastChannel`, `lastTo`, `lastAccountId`, `lastThreadId`
- Used when current delivery context unavailable

**Usage:** UIs and routing display session origin

### 8.5 Spawned Session Tracking

**Field:** `spawnedBy` in SessionEntry

**Value:** Parent session key

**Purpose:**
- Sandbox mode restricts session visibility to spawned children
- Tool `sessionToolsVisibility` config enforces access control

**Use Case:** Isolated sub-agent execution

---

## 9. SUMMARY DIAGRAM

```
┌─────────────────────────────────────────────────────────────┐
│                      User Request                           │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  Context Event (pre-request)                                │
│  ├─ Context Pruning Extension                               │
│  │  ├─ Check TTL (5min cache)                               │
│  │  ├─ Estimate token usage                                 │
│  │  ├─ Phase 1: Soft-trim tool results (>30% window)        │
│  │  ├─ Phase 2: Hard-clear tool results (>50% window)       │
│  │  └─ Return modified messages (in-memory only)            │
│  └─ Continue with pruned context                            │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  Process Request                                            │
│  ├─ Load session JSONL transcript                           │
│  ├─ Build context: system prompt + history + current msg    │
│  ├─ Send to model                                           │
│  └─ Receive completion                                      │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  Post-Request Token Check                                   │
│  ├─ Update session: totalTokens, inputTokens, outputTokens  │
│  ├─ Check: tokens > compaction threshold?                   │
│  │  threshold = contextWindow - 20K - 4K                    │
│  └─ If YES → Trigger Memory Flush + Compaction              │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼ (if threshold exceeded)
┌─────────────────────────────────────────────────────────────┐
│  Memory Flush (Pre-Compaction)                              │
│  ├─ Check: workspace writable?                              │
│  ├─ Check: first flush this compaction cycle?               │
│  ├─ If YES:                                                 │
│  │  ├─ Silent turn: "Session near compaction, store notes"  │
│  │  ├─ Model writes to memory/YYYY-MM-DD.md                 │
│  │  ├─ Model replies "NO_REPLY" (invisible to user)         │
│  │  └─ Update memoryFlushCompactionCount                    │
│  └─ Continue to compaction                                  │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  Auto-Compaction                                            │
│  ├─ Split messages into chunks (e.g., 2 halves)             │
│  ├─ Generate summary for each chunk                         │
│  ├─ Merge summaries if needed                               │
│  ├─ Write summary to session JSONL (replaces old messages)  │
│  ├─ Update compactionCount                                  │
│  └─ Retry request with compacted context                    │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│  Long-Term Memory (Background)                              │
│  ├─ Indexed Files:                                          │
│  │  ├─ MEMORY.md (curated knowledge)                        │
│  │  ├─ memory/YYYY-MM-DD.md (daily logs)                    │
│  │  └─ Extra paths (project docs)                           │
│  ├─ Chunking: 400 tokens, 80-token overlap                  │
│  ├─ Embeddings: OpenAI/Gemini/Local                         │
│  ├─ Storage: ~/.clawdbot/memory/<agentId>.sqlite            │
│  └─ Search: Hybrid vector + BM25                            │
│                                                             │
│  Agent Tools:                                               │
│  ├─ memory_search(query) → ranked snippets                  │
│  └─ memory_get(path, from, lines) → file content            │
└─────────────────────────────────────────────────────────────┘

```

---

## 10. KEY INSIGHTS

### 10.1 Context vs. Memory

**Context (Transient):**
- What the model sees in current request
- Bounded by token limits
- Pruned/compacted dynamically
- Not durable across resets

**Memory (Persistent):**
- Stored on disk (JSONL, Markdown, SQLite)
- Searchable semantically
- Survives resets and compactions
- Explicitly managed

### 10.2 Layered Optimization

Moltbot uses a cascade of optimizations:

1. **Context Pruning** (immediate, in-memory)
   - Trims tool results to fit current request
   - TTL-based caching prevents over-pruning

2. **Auto-Compaction** (periodic, persisted)
   - Summarizes old messages when near limit
   - Preserves key facts, decisions, TODOs

3. **Memory Flush** (pre-compaction, proactive)
   - Model extracts important knowledge before summarization
   - Ensures no critical context lost

4. **Long-Term Memory** (indexed, semantic)
   - Vector search for recall across sessions
   - Hybrid BM25 + vector for best results

### 10.3 Design Philosophy

**Non-Destructive:**
- Pruning doesn't modify session transcript
- Compaction preserves summaries in JSONL
- Memory files are append-only by convention

**Agent-Driven:**
- Model decides what to store in memory (via flush)
- Model queries memory when needed (via tools)
- No automatic extraction rules

**Multi-Modal Search:**
- Vector embeddings: semantic similarity
- BM25 full-text: exact keywords
- Combined: best of both worlds

**Scalability:**
- TTL caching reduces filesystem pressure
- Batch embeddings reduce API costs
- Local embeddings enable offline operation

---

## 11. USE CASES

### 11.1 Long Conversation Management

**Scenario:** User has 50K+ token conversation over weeks

**Solution:**
1. Context pruning keeps recent messages visible
2. Auto-compaction summarizes old messages periodically
3. Memory flush captures key decisions before summarization
4. Long-term memory allows semantic search across all history

**Result:** Conversation never "forgets" important context

### 11.2 Multi-Session Knowledge Sharing

**Scenario:** User works on multiple projects, wants shared knowledge

**Solution:**
1. Curated facts stored in MEMORY.md
2. Daily logs in memory/YYYY-MM-DD.md
3. Vector index spans all memory files
4. memory_search tool accessible across all sessions

**Result:** Knowledge from Project A available in Project B

### 11.3 Spawned Agent Coordination

**Scenario:** Main agent spawns sub-agents for parallel tasks

**Solution:**
1. Parent uses sessions_spawn tool
2. Sub-agents execute in isolated sessions
3. Results announced back to parent
4. Session visibility controlled by policy

**Result:** Scalable multi-agent orchestration

### 11.4 Offline Operation

**Scenario:** User wants privacy, no API calls

**Solution:**
1. Local embeddings (embeddinggemma-300M)
2. SQLite storage (no external DB)
3. Fully offline semantic search

**Result:** Complete memory system without cloud dependencies

---

## 12. CONFIGURATION REFERENCE

### 12.1 Session Configuration

```json5
{
  agents: {
    defaults: {
      // Session reset timing
      resetAt: "04:00",           // Daily reset time (gateway host timezone)
      resetByType: {
        dm: "daily",              // Direct message reset policy
        group: "idle",            // Group chat reset policy
        thread: "idle"            // Thread reset policy
      },
      resetByChannel: {
        telegram: "daily",        // Per-channel override
        discord: "idle"
      },

      // Session key scoping
      dmScope: "per-channel-peer" // "per-peer" | "per-channel-peer" | "per-account-channel-peer"
    }
  }
}
```

### 12.2 Context Pruning Configuration

```json5
{
  agents: {
    defaults: {
      extensions: {
        contextPruning: {
          mode: "cache-ttl",
          ttlMs: 300000,           // 5 minutes
          keepLastAssistants: 3,
          softTrimRatio: 0.3,
          hardClearRatio: 0.5,
          minPrunableToolChars: 50000,

          tools: {
            allow: ["*"],          // All tools prunable
            deny: []               // No exceptions
          },

          softTrim: {
            maxChars: 4000,
            headChars: 1500,
            tailChars: 1500
          },

          hardClear: {
            enabled: true,
            placeholder: "[Old tool result content cleared]"
          }
        }
      }
    }
  }
}
```

### 12.3 Compaction Configuration

```json5
{
  agents: {
    defaults: {
      compaction: {
        reserveTokensFloor: 20000,

        memoryFlush: {
          enabled: true,
          softThresholdTokens: 4000,
          prompt: "Write lasting notes to memory/YYYY-MM-DD.md before compaction...",
          systemPrompt: "Session approaching auto-compaction. Store durable memories to disk."
        }
      }
    }
  }
}
```

### 12.4 Memory Configuration

```json5
{
  agents: {
    defaults: {
      memory: {
        // Memory files to index
        files: [
          "MEMORY.md",
          "memory"               // Directory: all .md files
        ],
        extraPaths: [
          "/absolute/path/to/docs",
          "workspace-relative/notes"
        ],

        // Embedding provider
        embedding: {
          provider: "auto",      // "auto" | "openai" | "gemini" | "local" | "disabled"

          // OpenAI config
          openai: {
            apiKey: "sk-...",
            model: "text-embedding-3-small",
            batchMode: true,
            concurrency: 2,
            pollIntervalMs: 60000,
            timeoutMs: 3600000
          },

          // Gemini config
          gemini: {
            apiKey: "...",
            model: "text-embedding-004",
            batchMode: true,
            concurrency: 2,
            pollIntervalMs: 60000,
            timeoutMs: 3600000
          },

          // Local config
          local: {
            modelPath: "hf:ggml-org/embeddinggemma-300M-GGUF/embeddinggemma-300M-Q8_0.gguf",
            cachePath: "~/.cache/moltbot/models"
          }
        },

        // Chunking
        chunkSize: 400,          // Tokens per chunk
        chunkOverlap: 80,        // Overlapping tokens

        // Search
        search: {
          vectorWeight: 0.7,     // 70% vector score
          textWeight: 0.3,       // 30% BM25 score
          sources: "memory",     // "memory" | "sessions" | "both"
        },

        // Experimental
        experimental: {
          sessionMemory: false   // Index session transcripts
        },

        // Vector acceleration
        sqliteVec: {
          extensionPath: "/path/to/sqlite-vec.so"  // Optional
        }
      }
    }
  }
}
```

### 12.5 Session Tools Configuration

```json5
{
  tools: {
    agentToAgent: {
      allow: ["agent:*"]         // Glob patterns for agent communication
    },
    sessionToolsVisibility: "all" // "all" | "spawned-only"
  }
}
```

---

## 13. PERFORMANCE CONSIDERATIONS

### 13.1 Token Estimation Accuracy

**Challenge:** Character-based heuristic (1 token ≈ 4 chars) is approximate

**Impact:**
- May trigger pruning/compaction earlier or later than ideal
- Tool results with code/JSON have different ratios

**Mitigation:** Compaction safeguard validates post-compaction context fits

### 13.2 Embedding Costs

**OpenAI Pricing (text-embedding-3-small):**
- Standard: $0.02 per 1M tokens
- Batch mode: ~50% discount
- 10MB memory files ≈ $0.01-0.05

**Gemini Pricing (text-embedding-004):**
- Free tier: 1,500 requests/day
- Paid: $0.00003 per 1K characters

**Local Embeddings:**
- One-time download: ~600 MB
- CPU-based: ~10-50 chunks/sec (varies by hardware)
- No ongoing costs

### 13.3 SQLite Performance

**Index Size:**
- 1MB markdown ≈ 10,000 chunks
- 10,000 chunks × 768-dim embeddings ≈ 30 MB SQLite DB

**Query Speed:**
- Without sqlite-vec: ~10-100ms for 10K chunks
- With sqlite-vec: ~1-10ms for 10K chunks

**Recommendation:** Use sqlite-vec extension for >1K chunks

### 13.4 Session Cache TTL

**Trade-off:**
- Shorter TTL (10s): More filesystem reads, fresher data
- Longer TTL (60s): Fewer reads, potential staleness

**Default (45s):** Balances consistency and performance

---

## 14. FUTURE DIRECTIONS

Based on codebase exploration, potential areas for enhancement:

### 14.1 Multi-Modal Memory

**Current:** Text-only embeddings
**Future:** Image, audio, video embeddings
**Use Case:** Visual memory search ("screenshot of error dialog")

### 14.2 Memory Graphs

**Current:** Flat chunk embeddings
**Future:** Knowledge graph (entities, relations)
**Use Case:** "Show me all conversations about Project X"

### 14.3 Adaptive Pruning

**Current:** Fixed ratios (30% soft, 50% hard)
**Future:** ML-based importance scoring
**Use Case:** Keep critical tool results, prune redundant ones

### 14.4 Cross-Agent Memory

**Current:** Per-agent memory indexes
**Future:** Shared memory pools with access control
**Use Case:** Team of agents with shared knowledge base

### 14.5 Incremental Compaction

**Current:** Full history summarization on threshold
**Future:** Rolling window compaction
**Use Case:** Smoother performance, no large summarization pauses

---

## 15. CONCLUSION

Moltbot's long-term memory implementation represents a sophisticated, multi-layered approach to context management:

1. **Session Persistence** provides durable conversation history
2. **Context Pruning** optimizes in-memory token usage without data loss
3. **Auto-Compaction** summarizes old conversations to free context space
4. **Memory Flush** proactively captures knowledge before compaction
5. **Long-Term Memory** enables semantic search across all sessions and documents

The architecture balances:
- **Performance** (TTL caching, batch embeddings, vector acceleration)
- **Cost** (local embeddings option, batch discounts)
- **Privacy** (fully offline operation possible)
- **Scalability** (multi-agent support, spawned sessions)
- **Durability** (non-destructive operations, persistent indexes)

Key insight: **Context is ephemeral, memory is durable.** By separating these concerns, Moltbot can maintain indefinite conversation continuity while respecting model token limits.

---

## APPENDIX: File Structure Reference

```
~/.clawdbot/
├── agents/
│   └── <agentId>/
│       ├── sessions/
│       │   ├── sessions.json          # Session metadata store
│       │   ├── <sessionId>.jsonl      # Session transcript
│       │   └── <sessionId>-topic-<threadId>.jsonl  # Telegram topics
│       └── memory/
│           └── <agentId>.sqlite       # Vector index + embeddings
│
└── cache/
    └── models/
        └── embeddinggemma-300M-Q8_0.gguf  # Local embedding model

<workspace>/
├── MEMORY.md                          # Curated long-term memory
└── memory/
    ├── 2026-01-28.md                  # Today's log
    └── 2026-01-27.md                  # Yesterday's log
```

---

**Report generated:** January 28, 2026
**Codebase version:** Latest from https://github.com/moltbot/moltbot.git
**Research methodology:** Documentation review + codebase exploration (Explore agent)
