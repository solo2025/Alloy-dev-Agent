# TopMat Agent

**TopMat Agent** is a multi-agent intelligent orchestration framework and application platform for industrial materials R&D scenarios (v0.3.x).

## Architecture Vision (v0.3)

This project addresses the challenges of "ultra-long context, multi-disciplinary domains, heavy tool dependencies, and long human-in-the-loop chains" in materials research. It achieves progressive capability disclosure and efficient execution through a **Unified Agent + Modular Skills** architecture.

## Core Layers

- **Application Frontend**: A unified interaction portal built on React 19, providing multi-agent switching, streaming conversations, tool result visualization cards, and human-in-the-loop (HITL) approval center.
- **Universal Runtime (`packages/matagent-runtime`)**: The core foundation providing SSE protocol stack compatible with LangGraph Platform, distributed session management, multi-authentication adaptation, and observability.
- **Orchestration & Skills (`services/*`)**:
  - **Orchestration**: Complex topologies implemented based on LangGraph (e.g., aluminum alloy multi-expert mode).
  - **Skills**: Atomic strategies based on the Deep Agents protocol (e.g., cemented carbide skill plugin mode), supporting dynamic `SKILL.md` loading.

## Included Agents

| Agent ID | Domain | Default Port | Orchestration | Core Tech |
| :--- | :--- | :--- | :--- | :--- |
| `aluminum_alloy` | **Aluminum Alloy Design** | `8081` | Multi-Expert Router | ONNX prediction, Calphad computation, MCP tool integration |
| `cemented_carbide` | **Cemented Carbide Coating** | `8084` | Deep Agents Skills | Milvus RAG, PVD/TopPhi simulation, lifetime prediction |
| `poc_echo` | **Sandbox Validation** | `8083` | Minimalist | File system security sandbox, protocol connectivity verification |

## Core Architecture

### 1. Frontend

- Directory: `frontend/`
- Tech Stack: React 19, Vite, React Router, Zustand
- Core directory structure (by product functional domain):
  - `core/auth/`: Authentication and token logic
  - `core/config/`: Project configuration and agent environment constants
  - `core/transport/`: HTTP network transport layer
  - `core/protocol/`: Type contracts aligned with backend (Events, Messages, HITL)
  - `core/stream/`: SSE stream parsing and session bubble reduction
  - `core/session/`: Session lifecycle and history management
  - `core/registry/`: UI component and tool execution plugin registry
  - `features/chat/bubbles/`: Independent session bubble micro-components
  - `plugins/`: Business agent exclusive visualization panels and multilingual conversion
- Responsibilities:
  - Carries isolated session UI and thread management for multiple projects
  - Provides plugin architecture (`plugins/*`) to decouple specific agent business components
  - Completely business-agnostic core foundation (`core/`)

### 2. Universal Runtime

- Directory: `packages/matagent-runtime`
- Responsibilities:
  - Unified REST/SSE protocol
  - Authentication adaptation (e.g., Supabase, FerrisKey, dev mode)
  - `RunOrchestrator` executes graphs and pushes events
  - `ThreadService` manages threads and history

### 3. Frontend SDK (Placeholder Workspace)

- Directory: `packages/frontend-sdk`, package name: `@matagent/sdk`
- **Currently just a placeholder**: No business code; the formal SDK is planned to be extracted from `frontend/src/core` after the frontend stabilizes.
- For integration and protocol references, please directly use the in-app `frontend/src/core/*`.

### 4. Business Agent Services

- Directory: `services/*`
- Responsibilities:
  - Custom Prompts, Tools, LangGraph or Deep Agents graphs
  - Independent environment variables and external dependencies

## Repository Structure

```text
TopMat_Agent/
├── frontend/                      # Frontend application
│   ├── package.json
│   └── src/
│       ├── components/           # Layout, header, etc.
│       ├── core/                 # Auth, state, registry
│       ├── features/             # Chat, result panels
│       ├── pages/                # Workspace, login, callbacks
│       ├── plugins/              # Tool result cards (e.g., coating RAG)
│       ├── shared/               # API, hooks, types
│       └── main.tsx
├── packages/
│   ├── matagent-runtime/         # Python universal runtime
│   └── frontend-sdk/             # @matagent/sdk placeholder (to be extracted from frontend)
├── services/
│   ├── aluminum-alloy/           # Aluminum alloy agent
│   └── cemented-carbide/         # Cemented carbide coating agent
├── packages/matops/              # Ops CLI + intelligent alerting + conversational troubleshooting bot
├── docs/                         # Configuration and routing docs
├── nginx/                        # Reverse proxy example configuration
├── infra.env                     # Shared infrastructure variables (works with each service .env)
├── infra.env.example             # infra template
├── docker-compose.mvp.yml        # Orchestration example
└── README.md
```

## Prerequisites

### Environment Requirements

- Windows + PowerShell
- Conda environment: `agent`
- Python 3.11+
- Node.js 18+

### Key Notes

- All Python-related commands should be executed within the `agent` conda environment.
- Root `package.json` uses npm workspaces to manage `frontend` and `packages/frontend-sdk` (the latter is a placeholder package).
- `cemented-carbide` depends on the in-repo `matagent-runtime`; please install the local runtime package first before initial development.
- Paths below use the **repository root** (containing `package.json` and `frontend/`) as the current working directory.

## Installation

### 1. Frontend Workspace

Execute in the repository root:

```powershell
npm install
```

### 2. Python Runtime & Services

Execute in the repository root:

```powershell
conda activate agent

pip install -e ".\packages\matagent-runtime[all]"
pip install -e ".\services\aluminum-alloy"
pip install -e ".\services\cemented-carbide"
```

After adding a new service, execute again in the repository root (replace the path with your service directory):

```powershell
pip install -e ".\services\<your-service-name>"
```

## Documentation Index

This project adopts a multi-level documentation architecture. Please consult as needed:

| Dimension | Document Entry | Core Content |
| :--- | :--- | :--- |
| **Project Overview** | [Root README](README.md) | Repository conventions, environment management, multi-service coordination |
| **Framework Foundation** | [matagent-runtime README](packages/matagent-runtime/README.md) | API dependencies, SSE protocol, authentication, configuration loading |
| **Ops Tools** | [matops README](packages/matops/README.md) | Fault diagnosis, system observation, data validation, **alerting**, remote ops CLI |
| **Observability** | [Observability Full Specification](docs/可观测性/14_观测运维完整规范.md) | Event tracking, data contracts, matops CLI, alerting system specification |
| **Integration Guide** | [Framework Integration Guide](packages/matagent-runtime/docs/框架集成指南.md) | FastAPI assembly, Lifespan, `ThreadService` isolation mechanism |
| **Agent Development** | [DeepAgent Guide](packages/matagent-runtime/docs/DeepAgent使用指南与示例.md) | **Deep Agents** architecture, file backend and Skills实战 |
| **Streaming Protocol** | [Streaming State Protocol](packages/matagent-runtime/docs/流式状态协议规范.md) | SSE stream format, interruption handling, state machine sync |
| **Business Examples** | [aluminum-alloy README](services/aluminum-alloy/README.md) | Aluminum alloy agent flagship implementation (computation, simulation, IDME) |
| **Best Practices** | [cemented-carbide README](services/cemented-carbide/README.md) | **Recommended**: Progressive development template based on Skills architecture |

---

## Developer Guide

### Development Mode Selection

| Mode | Reference Service | Applicable Scenario |
| :--- | :--- | :--- |
| **Skills Mode** | `cemented-carbide` | **Recommended mode**. Single-node Unified Agent, progressively loads expert knowledge through `SKILL.md`, simple structure, low maintenance cost. |
| **Multi-Expert Mode** | `aluminum-alloy` | Complex business flows. Requires explicit control over multiple expert sub-graph jumps, multi-stage state changes, or complex routing logic. |

### 1. Conventions & Naming

| Item | Description |
| --- | --- |
| `agent_id` | Written in `agent.yaml`, **must exactly match** the `id` of the corresponding project in `frontend/src/constants/projects.ts`. |
| Port | `agent.yaml`'s `port` must be consistent with this service's `run.py` to avoid conflicts (e.g., 8081, 8084). |
| Thread Table | `ThreadService` uses `agent_id` to isolate sessions. PostgREST return value conventions see [RUNTIME_DOCS](packages/matagent-runtime/README.md). |

### 2. Directory & Python Package (Example Layout)

```text
services/my-agent/
├── agent.yaml              # Static configuration (UI, routing, HITL single source of truth)
├── pyproject.toml          # Dependencies (at least matagent-runtime[all])
├── run.py                  # Uvicorn entry point
└── app/
    ├── main.py             # FastAPI: HTTP Stack and Lifespan assembly
    └── agents/
        ├── builder.py      # Graph building: create_deep_agent + Skills routing
        ├── prompts/        # Markdown prompts (aligned with node/skill names)
        ├── skills/         # Domain expert strategies (SKILL.md)
        └── tools/          # Business Tool implementations
```

### 3. `agent.yaml` Core Configuration (Single Source of Truth)

`agent.yaml` determines frontend UI layout and backend interruption strategy.

```yaml
agent_id: my_agent
name: Business Agent Name
version: "0.3.0"
port: 8085

orchestration:
  pattern: deep_agents_skills    # Mode selection
  restore_hints:
    agent_source: tool_config
    interrupt_source: inline

business_domains:
  - id: analysis
    label: Performance Analysis
    type: tool_group
    icon: flask
    tools: [predict_tool, simulate_tool]
    hitl_tools: [simulate_tool]
```

### 4. Graph Orchestration (Orchestration - Based on Deep Agents v0.5+)

The project has been fully upgraded to **Unified Deep Agent + Skills Plugin Architecture** (refer to `services/aluminum-alloy/app/agents/builder.py`).

**Topology Overview (Unified Skills Pattern)**:

```text
       ┌─────────── (Resume Execution) ──────────┐
       │                                       │
START ─┴─► [Deep Agent Loop] ──────────────────┤
                │                              │
                ├─► Load Skills ────────────────┤
                ├─► Call Tools ─────────────────┤
                └─► HITL Interrupt ─────────────┘──► END
```

**Core Design Principles**:
- **Unified Entry**: Use `create_deep_agent` to eliminate multi-node jump decision overhead.
- **Skill Loading**: Progressively load domain knowledge through virtual paths `/skills/`, keeping prompts concise.
- **Session Isolation**: `CompositeBackend` ensures result data is naturally isolated by `thread_id`.
- **Configuration-Driven**: Dynamically reads `hitl_tools` from `agent.yaml` to control approval flows.

### 5. State & Prompts (refer to `state.py`, `prompts/`)

**State (`state.py`)**
Agent uses **`MessagesState`** or its subclasses. New agents should only place fields "necessary for cross-node collaboration" in the parent graph state, avoiding duplicate storage of derivable information. Business results are recommended to be rendered on the frontend through the `ResultCard` mechanism, rather than stuffing everything into State.

**Prompts (`prompts/*.md`)**
It is recommended to extract System Prompts as Markdown files, for example:
- `thinker.md` — Routing strategy, output constraints
- `responder.md` — Lightweight reply settings without tools

**Node Implementation (`nodes.py`)**
- **Router**: Combines `SystemMessage` + truncated history (`_safe_slice_messages`), returns `Command(goto=...)`.
- **Sub-graph**: Uses `create_agent` with `_load_prompt` to load settings.
- **Contracts**: Structured models for frontend collaboration placed in `contracts.py`.

### 6. `main.py` Lifecycle Essentials

Take **`services/cemented-carbide/app/main.py`** as the authoritative template:

1. **Entry Bootstrapping**: Call `matagent_env.configure_windows_selector_event_loop()` and `load_agent_service_env()` at the very top of the file.
2. **Lifespan Factory**: Use `create_agent_service_lifespan(AgentServiceLifespanSpec(...))` to automatically handle warmup, Checkpointer, graph compilation, and dependency injection.
3. **HTTP Stack**: Call `setup_agent_service_http_stack(app, agent_id=...)` to mount SSE, Thread REST, authentication, and logging middleware.
4. **Health Check**: `/health` uniformly returns `standard_health_payload`, containing Graph status and version.

### 7. `run.py` Example

Keep port consistent with `port` in `agent.yaml` (avoid hardcoding):

```python
import sys
import asyncio

if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

import uvicorn
from pathlib import Path
from matagent_runtime import load_agent_config

if __name__ == "__main__":
    cfg = load_agent_config(Path(__file__).parent / "agent.yaml")
    uvicorn.run("app.main:app", host="0.0.0.0", port=cfg.port, reload=True)
```

### 8. `pyproject.toml` Dependencies

Declare package name and Python version in `[project]`, **at least** depend on the local runtime (use editable install during development):

```toml
[project]
name = "example-agent"
requires-python = ">=3.11"
dependencies = [
    "matagent-runtime[all]",
    # Add as needed: langchain-openai, vector database clients, etc.
]
```

Execute in repository root: `pip install -e ".\services\example-agent"`.

### 9. Environment Variables

- **Shared**: Continue maintaining `infra.env` in the repository root (Supabase, database, authentication provider, etc.), no need to duplicate in each new agent (see [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)).
- **This Service**: Write LLM Key, business callbacks, etc. in `services/example-agent/.env`; also maintain `.env.example` for others to copy.

### 10. Frontend Integration

1. Open `frontend/src/constants/projects.ts`, **append** an item to the `PROJECTS` array, `id` must equal `agent.yaml`'s `agent_id`:

```typescript
{
  id: "example_agent",
  label: "Example Agent",
  baseUrl: import.meta.env.VITE_EXAMPLE_AGENT_API_URL ?? "",
  icon: "sparkles",
  description: "Short description",
  welcomeDescription: "Welcome message",
  examplePrompts: ["Example question one", "Example question two"],
},
```

2. Add to `frontend/.env` and `frontend/.env.example`, for example:

```text
VITE_EXAMPLE_AGENT_API_URL=http://127.0.0.1:8083
```

3. **Development Environment Routing**: Currently Vite by default proxies same-origin `/api`, `/health` to the main agent port (usually aluminum alloy 8081); **second and subsequent agents** usually configure **independent `baseUrl`** like cemented carbide, or configure full URL.

4. (Optional) If new tools have custom result UIs, add components in `frontend/src/plugins/` and complete tool name to component binding in `core/registry/result-card.ts` (refer to `RagKnowledgeCard.tsx`).

The default project selected when entering the frontend is determined by `DEFAULT_PROJECT_ID` in `frontend/src/constants/projects.ts` (and environment variable `VITE_AGENT_ID`), you can change the default to the new agent's `id` if needed.

### 11. Self-Checklist

- [ ] `GET http://127.0.0.1:<port>/health` returns JSON and `status` is `ok`
- [ ] `agent_id` matches frontend `PROJECTS[].id`
- [ ] After frontend switches to this project, sessions and streaming interfaces point to the correct `baseUrl`
- [ ] `matagent_env.load_agent_service_env` is executed at the top of `main.py` (equivalent to correctly loading `infra.env` + this service `.env`)
- [ ] `agent.yaml` contains `runtime:`, and `main.py` uses `create_agent_service_lifespan` + `setup_agent_service_http_stack`
- [ ] (LangGraph multi-node) `business_domains[].id` matches **external node names or tool group names** in the graph; `skip_task_nodes` matches `agent.yaml` / runtime configuration
- [ ] (Prompts) `prompts/*.md` filenames match `_load_prompt("...")` parameters, encoded as UTF-8
- [ ] When ready for deployment, add Dockerfile, Compose/Nginx snippets (parallel to existing services)

### 12. Further Reading

- Runtime API and extension points: [packages/matagent-runtime/README.md](./packages/matagent-runtime/README.md)
- Cemented carbide service fields and RAG notes: [services/cemented-carbide/README.md](./services/cemented-carbide/README.md)
- Aluminum alloy graph and node implementation: `services/aluminum-alloy/app/agents/builder.py`, `nodes.py`, `state.py`, `prompts/`

## Environment Variables

- **Root `infra.env`**: Shared infrastructure configuration (Supabase, database, auth provider, etc.); each service loads according to conventions before startup (see [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)).
- **`frontend/.env`**: Vite variables; refer to `frontend/.env.example`.
- **`services/aluminum-alloy/.env`**, **`services/cemented-carbide/.env`**: Individual service business configuration (LLM, MCP, Milvus, etc.); templates are in corresponding `.env.example` files.

Common frontend variables include:

- `VITE_API_URL`, `VITE_ALUMINUM_ALLOY_API_URL`, `VITE_CEMENTED_CARBIDE_API_URL` (multi-agent direct connection or leave empty for dev proxy)
- `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`
- `VITE_AUTH_PROVIDER` (e.g., `supabase` / `ferriskey` / `both`)

For cemented carbide service field descriptions, see [services/cemented-carbide/README.md](./services/cemented-carbide/README.md).

## Starting Development Environment

It is recommended to open multiple PowerShell windows and execute in corresponding subdirectories (first `conda activate agent`).

### 1. Aluminum Alloy Service

```powershell
cd .\services\aluminum-alloy
conda activate agent
python run.py
```

Default address: `http://127.0.0.1:8081`

### 2. Cemented Carbide Service

```powershell
cd .\services\cemented-carbide
conda activate agent
python run.py
```

Default address: `http://127.0.0.1:8084`

### 3. Frontend

```powershell
cd .\frontend
npm run dev
```

Default address: `http://localhost:5174`

In development environment, when `VITE_*_API_URL` is not explicitly configured, `/api` and `/health` are proxied by Vite to the default aluminum alloy port; cemented carbide and others need full URL configuration or see [docs/ROUTING.md](./docs/ROUTING.md).

## Frontend Project Switching

- The top bar project switcher toggles the current agent between `aluminum_alloy` and `cemented_carbide`.
- Chat area and thread list use corresponding APIs for the current project; tool result cards are registered by plugins.
- Cemented carbide agent example: `search_coating_knowledge` → `frontend/src/plugins/cemented-carbide/cards/RagKnowledgeCard.tsx`

## Common API Conventions

Each agent service exposes a unified protocol for frontend switching:

- `GET /` — Service architecture and metadata
- `GET /health` — Health check (includes graph loading status and DB connectivity)
- `GET /api/agents/{agent_id}` — Exposes UI metadata from `agent.yaml`
- `POST /api/threads` — Create conversation thread
- `GET /api/threads` — Get user history thread list
- `GET /api/threads/{thread_id}/history` — Get full message history of a thread
- `POST /api/threads/{thread_id}/runs/stream` — **Core interface**: Trigger streaming execution or resume execution

Routing is provided by `matagent-runtime`; the service side calls `set_dependencies(..., app=app)` in lifespan to mount graph, `RunOrchestrator`, `ThreadService` to `app.state` (see `packages/matagent-runtime/docs/FRAMEWORK_INTEGRATION.md`).

## Documentation Index

### Root & Operations

- [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)
- [docs/ROUTING.md](./docs/ROUTING.md)
- [packages/README.md](./packages/README.md)
- [packages/matops/README.md](./packages/matops/README.md)
- [packages/matagent-runtime/README.md](./packages/matagent-runtime/README.md)
- [packages/frontend-sdk/README.md](./packages/frontend-sdk/README.md) (`@matagent/sdk` placeholder description)
- [docs/可观测性/14_观测运维完整规范.md](./docs/可观测性/14_观测运维完整规范.md)

### Service Documentation

- [services/cemented-carbide/README.md](./services/cemented-carbide/README.md)
