# CLEAR — Creative Learning Environment for Agentic Reasoning

> **Status**: Architecture finalized — ready to scaffold
>
> **License**: AGPL v3 (with future commercial dual-license option)
>
> **Core thesis**: Agents should be independent entities with scoped resources, not clones of a monolith sharing everything. The platform is an **operating system for agents**, not a framework.

---

## 1. What's Wrong With Everything Else

| System | The Problem |
|--------|------------|
| LangChain / LangGraph | Abstraction astronautics. 14 layers deep to make an API call. Framework-brained, not product-brained. |
| CrewAI | Agents are decorators on functions. No real independence, no scoped memory, no identity. |
| AutoGen / AG2 | Research-grade. Conversation patterns are rigid. Configuration is a PhD thesis. |
| OpenAI Assistants | Locked to OpenAI. No local story. No real agent independence. |
| Hermes / Muse / OpenClaw | Either too simple (chat wrapper) or too complex (enterprise-first), never the right middle. |

**The gap**: Nobody has built a system where agents are truly **first-class citizens** with their own identity, memory, skills, and model — while keeping the core simple enough that a single developer can understand the entire system.

---

## 2. Architecture Overview

```mermaid
flowchart TD
    UI["🖥️ User Interface<br/>Main Chat Thread"]

    subgraph CORE["Orchestrator Core"]
        CE["Compaction Engine"]
        RT["Router / Delegator"]
        EB["Event Bus"]
        MI["Model Intelligence"]
    end

    subgraph AGENTS["Agent Pool"]
        direction LR
        A1["Agent: Code<br/>━━━━━━━━━<br/>SOUL.md<br/>Skills: 4<br/>Plugins: 2<br/>Model: Claude<br/>Memory: scoped"]
        A2["Agent: 3D<br/>━━━━━━━━━<br/>SOUL.md<br/>Skills: 3<br/>Plugins: 1<br/>Model: Kimi K3<br/>Memory: scoped"]
        A3["Agent: Research<br/>━━━━━━━━━<br/>SOUL.md<br/>Skills: 5<br/>Plugins: 3<br/>Model: Gemini<br/>Memory: scoped"]
    end

    subgraph MEMORY["Memory System"]
        GL["Global Layer<br/>Static User Facts"]
        DL["Dynamic Layer<br/>Per-Agent Scoped"]
    end

    subgraph EXT["External"]
        WH["Webhooks"]
        PLG["Custom Plugins"]
        SVC["External Services"]
    end

    UI --> CE
    CE --> RT
    RT --> A1
    RT --> A2
    RT --> A3
    A1 & A2 & A3 --> MEMORY
    EB --> WH & PLG & SVC
    CORE --> EB
    A1 & A2 & A3 -.->|emit events| EB
    MI -.->|model suggestions| A1 & A2 & A3
```

---

## 3. Glossary — No Ambiguity, No Crossover

> [!IMPORTANT]
> Every other platform mixes these terms interchangeably. In CLEAR, each term has **one meaning**, **one location**, and **one purpose**. If you understand these five definitions, you understand the entire system.

| Term | What It Is | What It Is NOT | Where It Lives | Who Uses It |
|------|-----------|----------------|----------------|-------------|
| **Instruction** | A markdown document that teaches the agent domain knowledge. Passive. Read-only. The agent reads it to understand *how* to think about a domain. | Not executable. Not a function. Not a plugin. | `agents/<name>/instructions/` | Agent reads it |
| **Tool** | An executable function with defined inputs, outputs, and side effects. The agent calls it to *do* something. | Not documentation. Not knowledge. Not a plugin. | `agents/<name>/tools/` | Agent calls it |
| **Plugin** | An installable package that bundles related **tools** + optional event hooks. Runs as a subprocess. Can be written in any language. | Not an instruction. Not a single tool. Not agent-specific logic. | `plugins/<name>/` (global), referenced in agent config | Agent uses its tools |
| **Command** | A user-facing shortcut typed in the TUI. For humans only. | Not callable by agents. Not a tool. Not an instruction. | TUI command registry | Human types it |
| **Agent** | An independent entity with its own SOUL.md, model, instructions, tools, plugins, and scoped memory. | Not a sub-process of another agent. Not a template. Not a wrapper around a prompt. | `agents/<name>/` | Orchestrator delegates to it |

### The files that define an agent:

| File | Purpose | Example |
|------|---------|---------|
| **SOUL.md** | The agent's identity — who it is, what it's good at, how it behaves, what it refuses to do. | "You are a senior engineer. You push back on bad patterns." |
| **USER.md** | Global user facts shared across all agents. Read-only for agents. | "Name: slippy. Platform: linux. Prefers concise responses." |
| **config.yaml** | The agent's technical configuration — model, temperature, max tokens, enabled plugins, enabled tools. | `model: claude-opus-4` / `temperature: 0.3` |

**There is no AGENTS.md.** Each agent is defined by its own directory. The orchestrator discovers agents by scanning the `agents/` directory. That's it.

### How the agent interacts with each resource:

```
┌─ Agent: "code-agent" ─────────────────────────────────┐
│                                                        │
│  SOUL.md          → Injected as system prompt          │
│  USER.md          → Appended to system prompt (global) │
│  config.yaml      → Configures model + parameters      │
│                                                        │
│  instructions/    → Loaded into context at invocation   │
│    refactoring.md   "Here's how to approach refactors"  │
│    testing.md       "Here's how to write tests"         │
│                                                        │
│  tools/           → Registered as callable functions    │
│    run_tests       "Execute: pytest on target dir"      │
│    read_file       "Execute: read file at path"         │
│                                                        │
│  plugins/         → Tools from enabled plugins added    │
│    git (enabled)    adds: commit, diff, branch tools    │
│    browser (OFF)    NOT available, not loaded, ignored   │
│                                                        │
│  memory/          → Agent's private knowledge store     │
│    dynamic.db       "User prefers error wrapping"       │
│                                                        │
└────────────────────────────────────────────────────────┘
```

> [!CAUTION]
> **The scoping contract**: An agent ONLY has access to what is in its directory + its enabled plugins + USER.md. It cannot reach into another agent's directory. It cannot use a plugin that isn't enabled in its config. It cannot discover tools that aren't registered to it. This is enforced at the runtime level, not by asking the model nicely.

---

## 4. Core Components

### 3.1 — The Main Thread & Compaction Engine

The main chat thread is the user's **single point of interaction**. It's long-running — potentially spanning days, weeks, months. This demands aggressive, intelligent compaction.

**Compaction strategy** (layered):
1. **Rolling summary** — After N turns or T tokens, the compaction engine summarizes the conversation into a structured summary block, preserving: decisions made, context established, active tasks, pending questions.
2. **Pinned context** — User or system can pin messages that should never be compacted away (key decisions, critical context).
3. **Semantic chunking** — Don't compress by token count alone. Group by topic/task, compress completed topics aggressively, keep active topics fuller.
4. **Agent interaction receipts** — When work is delegated to an agent, the main thread stores a *receipt* (what was asked, what was returned, outcome) not the full agent conversation.

```
┌─ Main Thread ──────────────────────────────────────┐
│                                                     │
│  [Compacted Summary: Oct 1-12 context]              │
│  [Pinned: "Project uses Go, targets Linux first"]   │
│  [Pinned: "User prefers minimal dependencies"]      │
│  [Receipt: Code Agent → refactored auth module ✓]   │
│  [Receipt: Research Agent → benchmark data ✓]       │
│  [Active conversation...]                           │
│  [Active conversation...]                           │
│  [Active conversation...]                           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### 3.2 — Agent Runtime (The Core Differentiator)

Each agent is a **fully independent entity**. Not a sub-agent. Not a fork. Its own process with its own identity.

**Agent definition structure:**
```
agents/
  code-agent/
    SOUL.md              # Identity, personality, purpose, constraints
    config.yaml          # Model, temperature, max tokens, enabled plugins
    instructions/        # Only the instructions this agent needs
      code-review.md
      refactoring.md
      testing.md
      debugging.md
    tools/               # Tool definitions this agent can call
      run_tests.yaml
      read_file.yaml
      write_file.yaml
    memory/
      dynamic.db         # This agent's scoped memory
```

**SOUL.md** — not just a system prompt. It's the agent's identity document:
```markdown
# Code Agent

## Identity
You are a senior software engineer focused on clean, maintainable code.

## Expertise
- Systems programming (Go, Rust)
- API design
- Performance optimization

## Personality
- Direct. No fluff.
- Pushes back on bad patterns.
- Explains trade-offs, doesn't just pick one.

## Constraints
- Never commit directly to main.
- Always run tests before reporting completion.
- Ask for clarification rather than guessing on ambiguous requirements.

## Anti-patterns
- Do NOT use LangChain-style abstractions.
- Do NOT over-engineer simple solutions.
```

> [!IMPORTANT]
> **Why this matters**: A 3D modeling agent doesn't need 100 skill files about code review. A research agent doesn't need git plugins. Scoping isn't just about performance — it's about **focus**. An agent with 5 relevant skills will outperform one with 100 irrelevant ones every time because the model's attention isn't diluted.

### 3.3 — Memory System (Two-Tier)

#### Layer 1: Global Static Facts
Shared across all agents. Read-only for agents. Only the user (or orchestrator) can modify.

```yaml
# global_memory.yaml
user:
  name: "slippy"
  platform: "linux"
  email: "..."
  preferred_languages: ["go", "python"]
  timezone: "UTC"
  preferences:
    verbosity: "concise"
    code_style: "pragmatic over elegant"
```

#### Layer 2: Dynamic Scoped Memory
Per-agent. Evolves over time. Each agent reads/writes only its own namespace.

```
memory/
  global/
    user_facts.yaml          # Layer 1 — shared, static
  scoped/
    code-agent/
      learned_patterns.db    # "User prefers error wrapping over panics"
      project_context.db     # "Auth module uses JWT, migration in progress"
      interaction_history.db # Compressed history of past interactions
    research-agent/
      source_preferences.db  # "User trusts arxiv, distrusts medium"
      topic_graph.db         # Connected topics the agent has researched
    3d-agent/
      asset_registry.db      # Known models, textures, scenes
      tool_preferences.db    # "User prefers Blender over Maya"
```

**Memory operations:**
- **Remember** — Agent stores a fact/pattern/preference in its scoped memory
- **Recall** — Agent queries its scoped memory + global facts
- **Forget** — Agent or user can prune stale/incorrect memories
- **Promote** — A scoped memory fact can be promoted to global if it's universally relevant
- **Compact** — Periodic compression of memory to remove redundancy

> [!NOTE]
> Memory storage should be local-first using SQLite + a vector extension (like `sqlite-vec`) for semantic search. No external database dependency by default. Optionally sync to a cloud backend for multi-device.

### 3.4 — Model Intelligence Layer

This is genuinely novel. No platform does this well today.

**How it works:**

1. **Benchmark Aggregator** — Scrapes/imports data from popular benchmarking sites (LMSYS Chatbot Arena, OpenLLM Leaderboard, Aider benchmarks, LiveBench, etc.)
2. **Task Taxonomy** — Maps benchmark scores to task categories:
   - Code generation / editing
   - Reasoning / math
   - Creative writing
   - Vision / multimodal
   - 3D / spatial reasoning
   - Instruction following
   - Tool use
   - Long context handling
3. **Scoring Algorithm** — Weighted average across relevant benchmarks per category, normalized to 0-100
4. **Recommendation Engine** — When creating/configuring an agent, suggests models based on:
   - Agent's SOUL.md (what it's built for)
   - Agent's skill set (what tasks it'll handle)
   - User's hardware (for local models)
   - Cost constraints (for API models)

```
┌─ Agent Profile: "3D Modeling Agent" ───────────────┐
│                                                     │
│  Based on your agent's profile, recommended models: │
│                                                     │
│  1. Kimi K3          — Score: 94  (spatial: 97)    │
│  2. Claude Opus 4    — Score: 91  (spatial: 88)    │
│  3. Gemini 2.5 Pro   — Score: 89  (spatial: 92)    │
│                                                     │
│  ⚠️  Not recommended:                               │
│  - GPT-4o Mini       — Score: 61  (spatial: 42)    │
│  - Mistral Small     — Score: 58  (spatial: 39)    │
│                                                     │
└─────────────────────────────────────────────────────┘
```

**Benchmark data freshness:**
- Pull on configurable schedule (daily/weekly)
- Cache locally
- User can pin a model choice to override recommendations
- Community-contributed benchmark mappings (stretch goal)

### 3.5 — Router / Decision Engine

The router decides **which agent handles a request**. Two options on the table:

#### Option A: Small Local Model
- A lightweight model (Jev, Phi-3, Qwen-2.5 small, etc.) running locally
- Classifies incoming messages by task type
- Maps to registered agents by their SOUL.md capabilities
- Runs on modest hardware (target: 75th percentile consumer hardware)
- **Pro**: Fast, private, works offline
- **Con**: Another model to manage, potential accuracy issues

#### Option B: Main Model Routing
- The main orchestrator model handles routing as part of its system prompt
- Has access to agent registry metadata (not full SOUL.md, just capability summaries)
- **Pro**: Simpler, no extra model, more accurate
- **Con**: Uses main model tokens, slightly slower

#### Option C: Hybrid (Recommended)
- Small local model handles **obvious** routing (clear task → clear agent match)
- Falls back to main model for **ambiguous** requests
- Confidence threshold determines which path

```mermaid
flowchart LR
    MSG["Incoming Message"] --> LC{"Local Router<br/>Confidence?"}
    LC -->|"> 0.85"| AGENT["Route to Agent"]
    LC -->|"< 0.85"| MAIN["Main Model<br/>Decides"]
    MAIN --> AGENT
    MAIN -->|"No match"| NEW["Suggest New Agent<br/>or Handle Directly"]
```

### 3.6 — Event System

Everything emits events. Everything can be hooked.

**Event categories:**
```
agent.created
agent.started
agent.completed
agent.failed
agent.memory.updated

thread.message.received
thread.message.sent
thread.compacted

task.delegated
task.completed
task.failed

model.switched
model.tokens.used

memory.fact.stored
memory.fact.recalled
memory.compacted

plugin.loaded
plugin.executed
plugin.error
```

**Hook types:**
- **Before** — Run before the event action (can modify or cancel)
- **After** — Run after the event action (can react)
- **On** — Run when the event fires (observe only)

**Integration points:**
- Webhooks (HTTP POST to external URLs)
- Local plugin scripts (subprocess execution)
- WebSocket streams (for real-time UIs)
- Message queues (for enterprise integrations — stretch goal)

```yaml
# Example hook configuration
hooks:
  - event: "task.completed"
    type: "after"
    action: "webhook"
    url: "https://my-service.com/hooks/task-done"
    
  - event: "agent.memory.updated"
    type: "on"
    action: "script"
    path: "./plugins/memory-logger/on_memory_update.py"
    
  - event: "thread.compacted"
    type: "after"  
    action: "webhook"
    url: "https://my-backup.com/hooks/thread-backup"
```

### 3.7 — Plugin Architecture

Plugins are scoped to agents, not global. An agent's manifest declares what plugins it uses.

**Plugin structure:**
```
plugins/
  git/
    manifest.yaml    # Name, description, version, required tools
    setup.sh         # Installation/setup script
    tools/           # Tool definitions this plugin provides
      commit.yaml
      diff.yaml
      branch.yaml
    hooks/           # Event hooks this plugin registers
      on_task_complete.yaml
  browser/
    manifest.yaml
    tools/
      navigate.yaml
      screenshot.yaml
      extract.yaml
```

**Plugin scoping:**
```yaml
# Agent config.yaml
plugins:
  enabled:
    - git        # This agent can use git tools
    - lsp        # This agent can use LSP tools
  disabled:
    - browser    # Explicitly not available to this agent
    - email      # Explicitly not available to this agent
```

---

## 4. Key Flows

### Flow 1: User sends a message

```mermaid
sequenceDiagram
    participant U as User
    participant MT as Main Thread
    participant CE as Compaction Engine
    participant RT as Router
    participant AG as Agent
    participant MEM as Memory
    participant EB as Event Bus

    U->>MT: "Refactor the auth module to use OAuth2"
    MT->>CE: Check if compaction needed
    CE-->>MT: Compact if threshold met
    MT->>EB: emit(thread.message.received)
    MT->>RT: Route message
    RT->>RT: Classify task (code refactoring)
    RT->>AG: Delegate to Code Agent
    AG->>MEM: Recall(global + scoped context)
    MEM-->>AG: User facts + project context
    AG->>AG: Execute with own model, skills, tools
    AG->>MEM: Remember("auth module migrated to OAuth2")
    AG->>EB: emit(task.completed, result)
    AG-->>MT: Return result receipt
    MT-->>U: Display result
```

### Flow 2: Creating a new agent

```mermaid
sequenceDiagram
    participant U as User
    participant SYS as System
    participant MI as Model Intelligence
    participant AR as Agent Registry

    U->>SYS: "Create an agent for 3D modeling work"
    SYS->>SYS: Generate SOUL.md draft from description
    SYS->>MI: Query recommended models for "3D/spatial"
    MI->>MI: Score models against spatial benchmarks
    MI-->>SYS: Top 3 models with scores
    SYS-->>U: "Here's your agent draft + model recommendations"
    U->>SYS: Approve / customize
    SYS->>AR: Register agent
    AR->>AR: Create agent directory structure
    AR-->>U: "3D Agent ready. Memory namespace created."
```

---

## 5. Design Decisions (Resolved)

| # | Question | Decision | Rationale |
|---|----------|----------|-----------|
| 1 | **Primary language** | **Python** | User's strongest language. Distribution solved via PyInstaller/Nuitka single binary or `uvx`. |
| 2 | **Router model** | **Hybrid** — ModernBERT fast path + Qwen 2.5 1.5B fallback | ModernBERT (<15ms on CPU, ~300MB) for clear routing. Qwen 1.5B (Apache 2.0, ~1.1GB) for ambiguous/complex delegation with JSON schema enforcement. |
| 3 | **UI** | **TUI first** (Textual) | No localhost ports, no browser trust issues, works everywhere. Desktop GUI is Phase 3+. |
| 4 | **Agent communication** | **Hybrid** — orchestrator default, direct channels on request | Auditable by default, flexible when needed. |
| 5 | **Concurrency** | **Yes** — async agents via `asyncio` | Multiple agents run simultaneously. Orchestrator manages coordination and result collection. |
| 6 | **Persistence format** | **Hybrid** — YAML configs, SQLite + sqlite-vec for memory | Human-readable config, performant memory with vector search. |
| 7 | **Local model runtime** | **Managed `llama-server` subprocess** | MIT licensed (llama.cpp). Process-isolated (GPU crashes don't kill app). GIL-free. One binary swap to upgrade. Same approach as Jan.ai and Hermes under the hood. |
| 8 | **Plugin language** | **Polyglot via subprocess + stdin/stdout protocol** | Plugins can be written in any language. Communicate via JSON over stdio (similar to MCP/LSP pattern). |
| 9 | **Distribution** | **Single binary** (PyInstaller/Nuitka) primary, `uvx`/`pipx` secondary | One download, one command, it works. No venv instructions, no Docker compose guides. |
| 10 | **Name** | **TBD** (codename for now) | Placeholder until the right name clicks. |

---

## 6. Tech Stack

### Core

| Component | Technology | License | Why |
|-----------|-----------|---------|-----|
| Language | **Python 3.12+** | — | User's primary language, largest AI ecosystem |
| Async runtime | **asyncio + anyio** | — | Native async, agents as concurrent tasks |
| TUI framework | **Textual** | MIT | Rich terminal UI, no browser/ports needed |
| Configuration | **YAML** (via `ruamel.yaml`) | MIT | Human-readable, git-friendly agent configs |
| Memory store | **SQLite** + **sqlite-vec** | Public domain / MIT | Local-first, zero-config, vector search built in |
| API client | **httpx** | BSD | Async HTTP for API model providers |
| Event bus | **In-process** (Phase 1) → **webhooks** (Phase 2) | — | Start simple, grow as needed |

### Local Inference

| Component | Technology | License | Why |
|-----------|-----------|---------|-----|
| Inference engine | **llama-server** (from llama.cpp) | MIT | Process-isolated, GIL-free, one binary |
| Router (fast path) | **ModernBERT-base** via `onnxruntime` | Apache 2.0 | <15ms classification on CPU, ~300MB |
| Router (fallback) | **Qwen 2.5 1.5B Instruct** (GGUF Q4_K_M) | Apache 2.0 | ~1.1GB, best JSON adherence in class, fully permissive |
| Model format | **GGUF** | — | Community standard, broadest model availability |

### Distribution

| Method | Target Audience |
|--------|----------------|
| **Single binary** (PyInstaller/Nuitka) | End users — download, run, done |
| **`uvx` / `pipx`** | Python developers — one command install |
| **Docker** (optional) | Server / self-hosted deployments |

---

## 7. What Makes This Different

The pitch, in one paragraph:

> **Every agentic platform today treats agents as disposable function calls with shared everything. CLEAR treats agents as independent specialists with their own identity, memory, instructions, and model — scoped to exactly what they need, nothing more. The result is agents that are more focused, more accurate, and more useful. Combined with intelligent model selection from real benchmark data, a local-first architecture, crystal-clear terminology with zero crossover, and an event system that plays well with everything else — this is the agent platform built for people who actually use agents, not people who build frameworks.**

### Differentiator matrix:

| Feature | LangChain | CrewAI | AutoGen | CLEAR |
|---------|-----------|--------|---------|-------|
| Agent identity (SOUL.md) | ❌ | Partial | ❌ | ✅ |
| Scoped instructions per agent | ❌ | ❌ | ❌ | ✅ |
| Scoped plugins per agent | ❌ | ❌ | ❌ | ✅ |
| Two-tier memory | ❌ | ❌ | ❌ | ✅ |
| Scoped memory per agent | ❌ | ❌ | Partial | ✅ |
| Model intelligence/recommendations | ❌ | ❌ | ❌ | ✅ |
| Long-running thread compaction | ❌ | ❌ | ❌ | ✅ |
| Local-first | ❌ | ❌ | ❌ | ✅ |
| Unambiguous terminology | ❌ | ❌ | ❌ | ✅ |
| Event system for integrations | Partial | ❌ | Partial | ✅ |
| Single binary distribution | ❌ | ❌ | ❌ | ✅ |

---

## 8. Provider Strategy — OpenAI API Compatible

CLEAR uses a **single provider interface**: the OpenAI Chat Completions API (`/v1/chat/completions`).

This is not a bet on OpenAI — it's a bet on the **de facto standard**. ~90% of model providers expose this same API shape:

| Provider | OpenAI-compatible? | Notes |
|----------|--------------------|-------|
| OpenAI | ✅ Native | GPT-4o, o3, etc. |
| Anthropic | ✅ Via OpenRouter / adapter | Claude Opus, Sonnet |
| Google | ✅ Via OpenRouter / Gemini OpenAI-compat mode | Gemini 2.5 |
| Mistral | ✅ Native | Mistral Large, etc. |
| Groq | ✅ Native | Fast inference for open models |
| Together | ✅ Native | Open model hosting |
| OpenRouter | ✅ Native | Gateway to 200+ models |
| Ollama | ✅ Native | Local models |
| llama-server | ✅ Native | CLEAR's built-in local runtime |
| LM Studio | ✅ Native | Local models |
| vLLM | ✅ Native | Self-hosted inference |

**One interface, one client, every model.** Users set a `base_url` and `api_key` in their agent's config.ini. Done.

```ini
# Agent config.ini — provider examples
[Model]
  name: "claude-sonnet-4-20250514"
  base_url: "https://openrouter.ai/api/v1"
  api_key_env: "OPENROUTER_API_KEY"  # references env var, never stored in plaintext
  temperature: 0.3
  max_tokens: 4096
```

---

## 9. Suggested Implementation Phases

### Phase 1: Foundation (MVP)
- [ ] Project scaffolding + package structure
- [ ] Core orchestrator with main thread + asyncio agent lifecycle
- [ ] Basic compaction (rolling summary)
- [ ] Agent runtime with SOUL.md + scoped instructions/tools/plugins
- [ ] Two-tier memory (USER.md global + scoped SQLite with sqlite-vec)
- [ ] Simple router (main model routing via API, no local model yet)
- [ ] OpenAI-compatible provider client (single `httpx` async client)
- [ ] Basic event bus (in-process, emit/subscribe)
- [ ] TUI shell (Textual) — chat input, agent status, message display
- [ ] First working demo: user → orchestrator → agent → response

### Phase 2: Local Intelligence
- [ ] `llama-server` lifecycle manager (download, start, health check, restart)
- [ ] ModernBERT fast router integration
- [ ] Qwen 2.5 1.5B fallback router
- [ ] Benchmark aggregator (scrape + cache from LMSYS, LiveBench, Aider)
- [ ] Model scoring algorithm + recommendation engine
- [ ] Advanced compaction (semantic chunking, pinned messages, receipts)

### Phase 3: Extensibility & Polish
- [ ] Plugin system v1 (polyglot subprocess + stdio protocol)
- [ ] Webhook event integrations
- [ ] Agent-to-agent direct channels
- [ ] TUI polish (split panes, agent views, memory inspector)
- [ ] Single binary packaging (PyInstaller/Nuitka)
- [ ] `uvx` distribution
- [ ] Documentation + first-run onboarding

### Phase 4: Community & Scale
- [ ] Plugin registry / marketplace
- [ ] Community benchmark mappings
- [ ] Agent sharing (export/import agent directories)
- [ ] Multi-device memory sync (optional cloud backend)
- [ ] Desktop GUI (Tauri/Electron, if demand exists)

---

## 10. All Decisions — Final Summary

| # | Decision | Answer |
|---|----------|--------|
| 1 | **Name** | CLEAR — Creative Learning Environment for Agentic Reasoning |
| 2 | **License** | AGPL v3 (dual commercial license option later) |
| 3 | **Language** | Python 3.12+ |
| 4 | **Distribution** | Single binary (PyInstaller/Nuitka), `uvx`/`pipx` secondary |
| 5 | **UI** | TUI (Textual) — no ports, no browser |
| 6 | **Provider API** | OpenAI-compatible only — covers ~90% of models |
| 7 | **Local runtime** | Managed `llama-server` subprocess (MIT, process-isolated) |
| 8 | **Router** | Hybrid — ModernBERT fast path + Qwen 2.5 1.5B fallback |
| 9 | **Agent comms** | Hybrid — orchestrator default, direct channels on request |
| 10 | **Memory** | Two-tier — USER.md global + SQLite/sqlite-vec scoped per agent |
| 11 | **Config format** | YAML (human-readable, git-friendly) |
| 12 | **Plugins** | Polyglot subprocess + JSON over stdio |
| 13 | **Templates** | None shipped. Users create their own. System educates, not automates. |
| 14 | **Terminology** | Instruction, Tool, Plugin, Command, Agent — zero crossover |

