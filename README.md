# TopMat_Agent

[English README](README_EN.md) | 中文版

**TopMat_Agent** 是一套面向工业材料研发场景的 **多 Agent 智能体协同编排框架与应用平台** (v0.3.x)。

## 架构愿景 (v0.3)
本项目致力于解决材料研发中“超长上下文、多专业领域、重度工具依赖、人机协同链条长”的挑战，通过 **Unified Agent + Modular Skills** 架构实现能力的渐进披露与高效执行。

## 核心分层
- **应用前端 (Frontend)**: 基于 React 19 的统一交互入口，提供多 Agent 切换、流式会话、工具结果可视化卡片及人机审批（HITL）中心。
- **通用运行时 (packages/matagent-runtime)**: 核心底座，提供与 LangGraph Platform 兼容的 SSE 协议栈、分布式会话管理、多认证适配及可观测性。
- **编排与技能 (services/*)**: 
    - **Orchestration**: 基于 LangGraph 实现的复杂拓扑（如铝合金多专家模式）。
    - **Skills**: 基于 Deep Agents 协议的原子化策略（如硬质合金技能插件模式），支持 `SKILL.md` 动态加载。

## 当前包含的 Agent
| Agent ID | 业务领域 | 默认端口 | 编排模式 | 核心技术 |
| :--- | :--- | :--- | :--- | :--- |
| `aluminum_alloy` | **铝合金设计** | `8081` | Multi-Expert Router | ONNX 预测, Calphad 计算, MCP 工具集成 |
| `cemented_carbide` | **硬质合金涂层** | `8084` | Deep Agents Skills | Milvus RAG, PVD/TopPhi 模拟, 寿命预测 |
| `poc_echo` | **沙盒验证** | `8083` | Minimalist | 文件系统安全沙盒, 协议连通性验证 |

## 核心架构

### 1. 前端

- 目录：`frontend/`
- 技术栈：React 19、Vite、React Router、Zustand
- 核心目录划分（按产品功能域）：
  - `core/auth/`：认证与 Token 逻辑
  - `core/config/`：项目配置与 Agent 环境常量
  - `core/transport/`：HTTP 网络传输底层
  - `core/protocol/`：与后端对齐的类型契约（Events、Messages、HITL）
  - `core/stream/`：SSE 流解析与会话气泡归约
  - `core/session/`：会话生命周期与历史管理
  - `core/registry/`：UI 组件与工具执行插件注册表
  - `features/chat/bubbles/`：独立的会话气泡微组件
  - `plugins/`：业务 Agent 专属可视化面板与多语言转换
- 职责：
  - 承载多项目的隔离会话 UI 与线程管理
  - 提供插件化架构（`plugins/*`）以解耦具体 Agent 的业务组件
  - 完全业务无关的核心底座（`core/`）

### 2. 通用运行时

- 目录：`packages/matagent-runtime`
- 职责：
  - 统一 REST/SSE 协议
  - 鉴权适配（如 Supabase、FerrisKey、开发模式）
  - `RunOrchestrator` 执行图并推送事件
  - `ThreadService` 管理线程与历史

### 3. 前端 SDK（占位 workspace）

- 目录：`packages/frontend-sdk`，包名：`@matagent/sdk`
- **当前仅为占位**：无业务代码；正式 SDK 计划在 `frontend` 稳定后从 `frontend/src/core` 抽取。
- 接入与协议参考请直接使用应用内 `frontend/src/core/*`。

### 4. 业务 Agent 服务

- 目录：`services/*`
- 职责：
  - 自定义 Prompt、Tool、LangGraph 或 Deep Agents 图
  - 独立环境变量与外部依赖

## 仓库结构

```text
TopMat_Agent/
├── frontend/                      # 前端应用
│   ├── package.json
│   └── src/
│       ├── components/           # 布局、顶栏等
│       ├── core/                 # 认证、状态、注册表
│       ├── features/             # 聊天、结果面板
│       ├── pages/                # 工作区、登录、回调
│       ├── plugins/              # 工具结果卡片（如涂层 RAG）
│       ├── shared/               # API、hooks、类型
│       └── main.tsx
├── packages/
│   ├── matagent-runtime/         # Python 通用运行时
│   └── frontend-sdk/             # @matagent/sdk 占位（待从 frontend 抽取）
├── services/
│   ├── aluminum-alloy/           # 铝合金 Agent
│   └── cemented-carbide/            # 硬质合金涂层 Agent
├── packages/matops/              # 运维 CLI + 智能告警 + 对话排障 Bot
├── docs/                         # 配置与路由说明等
├── nginx/                        # 反向代理示例配置
├── infra.env                     # 共享基础设施变量（与各服务 .env 配合）
├── infra.env.example             # infra 模板
├── docker-compose.mvp.yml        # 编排示例
└── README.md
```

## 开发前准备

### 环境要求

- Windows + PowerShell
- Conda 环境：`agent`
- Python 3.11+
- Node.js 18+

### 关键说明

- 所有 Python 相关命令都应在 `agent` conda 环境内执行。
- 根目录 `package.json` 使用 npm workspaces 管理 `frontend` 与 `packages/frontend-sdk`（后者为占位包）。
- `cemented-carbide` 依赖仓库内的 `matagent-runtime`，首次开发请先安装本地运行时包。
- 下文路径以**仓库根目录**（含 `package.json` 与 `frontend/`）为当前工作目录。

## 安装依赖

### 1. 前端 workspace

在仓库根目录执行：

```powershell
npm install
```

### 2. Python 运行时与服务

在仓库根目录执行：

```powershell
conda activate agent

pip install -e ".\packages\matagent-runtime[all]"
pip install -e ".\services\aluminum-alloy"
pip install -e ".\services\cemented-carbide"
```

新增服务后，在仓库根目录再执行一次（将路径换成你的服务目录）：

```powershell
pip install -e ".\services\<你的服务名>"
```
## 文档索引 (Documentation Index)

本项目采用多级文档架构，建议按需查阅：

| 维度 | 文档入口 | 核心内容 |
| :--- | :--- | :--- |
| **项目大局** | [根目录 README](README.md) | 仓库规范、环境管理、多服务协调 |
| **框架底座** | [matagent-runtime README](packages/matagent-runtime/README.md) | API 依赖、SSE 协议、认证、配置加载 |
| **运维工具** | [matops README](packages/matops/README.md) | 故障诊断、系统观测、数据校验、**告警值守**、远端运维 CLI |
| **可观测性** | [观测运维完整规范](docs/可观测性/14_观测运维完整规范.md) | 事件埋点、数据契约、matops CLI、告警体系规范（**P5/P0/P1 已完成**）|
| **接入指南** | [框架集成指南.md](packages/matagent-runtime/docs/框架集成指南.md) | FastAPI 装配、Lifespan、`ThreadService` 隔离机制 |
| **Agent 开发** | [DeepAgent使用指南.md](packages/matagent-runtime/docs/DeepAgent使用指南与示例.md) | **Deep Agents** 架构、文件后端与 Skills 实战 |
| **流式协议** | [流式状态协议规范.md](packages/matagent-runtime/docs/流式状态协议规范.md) | SSE 流格式、中断处理、状态机同步方案 |
| **业务示例** | [aluminum-alloy README](services/aluminum-alloy/README.md) | 铝合金 Agent 旗舰实现（计算、仿真、IDME） |
| **最佳实践** | [cemented-carbide README](services/cemented-carbide/README.md) | **推荐**：基于 Skills 架构的渐进式开发模板 |

---

## 开发者指南 (Developer Guide)

### 开发模式选型
| 模式 | 参考服务 | 适用场景 |
| :--- | :--- | :--- |
| **Skills 模式** | `cemented-carbide` | **推荐模式**。单节点 Unified Agent，通过 `SKILL.md` 渐进式加载专家知识，结构简单，维护成本低。 |
| **Multi-Expert 模式** | `aluminum-alloy` | 复杂业务流。需显式控制多个专家子图跳转、多阶段状态变更或复杂路由逻辑。 |

### 1. 约定与命名
| 项 | 说明 |
| --- | --- |
| `agent_id` | 写在 `agent.yaml`，**必须与**前端 `frontend/src/constants/projects.ts` 里对应项目的 `id` 完全一致。 |
| 端口 | `agent.yaml` 的 `port` 与本服务 `run.py` 保持一致，避免冲突（如 8081, 8084）。 |
| 线程表 | `ThreadService` 使用 `agent_id` 隔离会话。PostgREST 返回值约定见 [RUNTIME_DOCS](packages/matagent-runtime/README.md)。 |

### 2. 目录与 Python 包 (示例布局)
```text
services/my-agent/
├── agent.yaml              # 静态配置（UI、路由、HITL 唯一事实源）
├── pyproject.toml          # 依赖（至少 matagent-runtime[all]）
├── run.py                  # Uvicorn 启动入口
└── app/
    ├── main.py             # FastAPI：HTTP Stack 与 Lifespan 组装
    └── agents/
        ├── builder.py      # 图构建：create_deep_agent + Skills 路由
        ├── prompts/        # Markdown 提示词 (与节点/技能名对齐)
        ├── skills/         # 领域专家策略 (SKILL.md)
        └── tools/          # 业务 Tool 实现
```

### 3. `agent.yaml` 核心配置 (Single Source of Truth)
`agent.yaml` 决定了前端 UI 布局与后端中断策略。

```yaml
agent_id: my_agent
name: 业务 Agent 名
version: "0.3.0"
port: 8085

orchestration:
  pattern: deep_agents_skills    # 模式选型
  restore_hints:
    agent_source: tool_config
    interrupt_source: inline

business_domains:
  - id: analysis
    label: 性能分析
    type: tool_group
    icon: flask
    tools: [predict_tool, simulate_tool]
    hitl_tools: [simulate_tool]
```

### 4. 图编排 (Orchestration - 基于 Deep Agents v0.5+)
项目已全面升级为 **Unified Deep Agent + Skills 插件架构**（参考 `services/aluminum-alloy/app/agents/builder.py`）。

**拓扑概要 (Unified Skills Pattern)**：
```text
       ┌─────────── (恢复执行 / Resume) ──────────┐
       │                                       │
START ─┴─► [Deep Agent Loop] ──────────────────┤
                │                              │
                ├─► 加载技能 (Load Skills) ──────┤
                ├─► 调用工具 (Call Tools) ───────┤
                └─► 人机审批 (HITL Interrupt) ──┘──► END
```

**核心设计原则**：
- **统一入口**：使用 `create_deep_agent` 消除多节点跳转决策损耗。
- **技能加载**：通过虚拟路径 `/skills/` 渐进式加载领域知识，保持 Prompt 精简。
- **会话隔离**：`CompositeBackend` 确保结果数据按 `thread_id` 天然隔离。
- **配置驱动**：从 `agent.yaml` 动态读取 `hitl_tools` 控制审批流。

### 5. 状态与提示词（参考 `state.py`、`prompts/`）

**状态（`state.py`）**  
Agent 使用 **`MessagesState`** 或其子类。新 Agent 应只把「跨节点协作必需」的字段放在父图状态中，避免重复存储可推导信息。业务结果建议通过 `ResultCard` 机制在前端渲染，而非全部塞入 State。

**提示词（`prompts/*.md`）**  
建议将 System Prompt 抽取为 Markdown 文件，例如：
- `thinker.md` — 路由策略、输出约束
- `responder.md` — 无工具轻量回复设定

**节点实现（`nodes.py`）**  
- **路由器**：组合 `SystemMessage` + 截断历史（`_safe_slice_messages`），返回 `Command(goto=...)`。
- **子图**：使用 `create_agent` 配合 `_load_prompt` 加载设定。
- **契约**：与前端协作的结构化模型放在 `contracts.py`。

### 6. `main.py` 生命周期要点

以 **`services/cemented-carbide/app/main.py`** 为权威模板：

1. **入口引导**：在文件最顶部调用 `matagent_env.configure_windows_selector_event_loop()` 和 `load_agent_service_env()`。
2. **Lifespan 工厂**：使用 `create_agent_service_lifespan(AgentServiceLifespanSpec(...))` 自动处理预热、Checkpointer、图编译与依赖注入。
3. **HTTP 栈**：调用 `setup_agent_service_http_stack(app, agent_id=...)` 挂载 SSE、Thread REST、认证与日志中间件。
4. **健康检查**：`/health` 统一返回 `standard_health_payload`，包含 Graph 状态与版本。

### 7. `run.py` 示例

端口与 `agent.yaml` 中 `port` 保持一致（避免硬编码）：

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

### 8. `pyproject.toml` 依赖

在 `[project]` 中声明包名与 Python 版本，**至少**依赖本地运行时（开发时用可编辑安装）：

```toml
[project]
name = "example-agent"
requires-python = ">=3.11"
dependencies = [
    "matagent-runtime[all]",
    # 按需补充：langchain-openai、向量库客户端等
]
```

仓库根目录执行：`pip install -e ".\services\example-agent"`。

### 9. 环境变量

- **共享**：继续在仓库根目录维护 `infra.env`（Supabase、数据库、鉴权等），无需在每个新 Agent 重复抄写（见 [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)）。
- **本服务**：在 `services/example-agent/.env` 写 LLM Key、业务回调等；同时维护 `.env.example` 供他人复制。

### 10. 接入前端

1. 打开 `frontend/src/constants/projects.ts`，在 `PROJECTS` 数组中**追加**一项，`id` 必须等于 `agent.yaml` 的 `agent_id`：

```typescript
{
  id: "example_agent",
  label: "示例 Agent",
  baseUrl: import.meta.env.VITE_EXAMPLE_AGENT_API_URL ?? "",
  icon: "sparkles",
  description: "简短说明",
  welcomeDescription: "欢迎语",
  examplePrompts: ["示例问题一", "示例问题二"],
},
```

2. 在 `frontend/.env` 与 `frontend/.env.example` 中增加例如：

```text
VITE_EXAMPLE_AGENT_API_URL=http://127.0.0.1:8083
```

3. **开发环境路由**：当前 Vite 默认将同源 `/api`、`/health` 代理到主 Agent 端口（通常是铝合金 8081）；**第二个及以后的 Agent** 通常像硬质合金一样配置**独立 `baseUrl`**。

4. （可选）若新工具有自定义结果 UI，在 `frontend/src/plugins/` 增加组件，并在 `core/registry/result-card.ts` 中完成工具名与组件的绑定（参考 `RagKnowledgeCard.tsx`）。

默认进入前端时选中的项目由 `frontend/src/constants/projects.ts` 的 `DEFAULT_PROJECT_ID`（及环境变量 `VITE_AGENT_ID`）决定，需要可把默认值改为新 Agent 的 `id`。

### 11. 自检清单

- [ ] `GET http://127.0.0.1:<port>/health` 返回 JSON 且 `status` 为 `ok`
- [ ] `agent_id` 与前端 `PROJECTS[].id` 一致
- [ ] 前端切换至该项目后，会话与流式接口指向正确 `baseUrl`
- [ ] `matagent_env.load_agent_service_env` 在 `main.py` 最顶部执行（等价于正确加载 `infra.env` + 本服务 `.env`）
- [ ] `agent.yaml` 含 `runtime:`，且 `main.py` 使用 `create_agent_service_lifespan` + `setup_agent_service_http_stack`
- [ ] （LangGraph 多节点）`business_domains[].id` 与图中**对外节点名或工具组名一致**；`skip_task_nodes` 与 `agent.yaml` / 运行时配置一致
- [ ] （提示词）`prompts/*.md` 文件名与 `_load_prompt("...")` 参数一致，编码为 UTF-8
- [ ] 需要上线时补充 Dockerfile、Compose/Nginx 片段（与现有服务并列）

### 12. 进一步阅读

- 运行时 API 与扩展点：[packages/matagent-runtime/README.md](./packages/matagent-runtime/README.md)
- 硬质合金服务字段与 RAG 说明：[services/cemented-carbide/README.md](./services/cemented-carbide/README.md)
- 铝合金图与节点实现：`services/aluminum-alloy/app/agents/builder.py`、`nodes.py`、`state.py`、`prompts/`

## 环境变量

- **根目录 `infra.env`**：Supabase、数据库、鉴权提供方等共享配置；各服务启动前会按约定加载（详见 [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)）。
- **`frontend/.env`**：Vite 变量；可参考 `frontend/.env.example`。
- **`services/aluminum-alloy/.env`**、**`services/cemented-carbide/.env`**：各服务业务配置（LLM、MCP、Milvus 等）；模板见对应目录下 `.env.example`。

前端常见变量包括：

- `VITE_API_URL`、`VITE_ALUMINUM_ALLOY_API_URL`、`VITE_CEMENTED_CARBIDE_API_URL`（多 Agent 直连或留空走开发代理）
- `VITE_SUPABASE_URL`、`VITE_SUPABASE_ANON_KEY`
- `VITE_AUTH_PROVIDER`（如 `supabase` / `ferriskey` / `both`）

硬质合金服务字段说明见 [services/cemented-carbide/README.md](./services/cemented-carbide/README.md)。

## 启动开发环境

建议同时打开多个 PowerShell 窗口，在对应子目录执行（先 `conda activate agent`）。

### 1. 铝合金服务

```powershell
cd .\services\aluminum-alloy
conda activate agent
python run.py
```

默认地址：`http://127.0.0.1:8081`

### 2. 硬质合金服务

```powershell
cd .\services\cemented-carbide
conda activate agent
python run.py
```

默认地址：`http://127.0.0.1:8084`

### 3. 前端

```powershell
cd .\frontend
npm run dev
```

默认地址：`http://localhost:5174`

开发环境下，未显式配置 `VITE_*_API_URL` 时，`/api` 与 `/health` 由 Vite 代理到默认铝合金端口；硬质合金等需配置完整 URL 或见 [docs/ROUTING.md](./docs/ROUTING.md)。

## 前端项目切换

- 顶栏项目切换器在 `aluminum_alloy` 与 `cemented_carbide` 之间切换当前 Agent。
- 聊天区与线程列表随当前项目使用对应 API；工具结果卡片由插件注册。
- 硬质合金 Agent 示例：`search_coating_knowledge` → `frontend/src/plugins/cemented-carbide/cards/RagKnowledgeCard.tsx`

## 通用接口约定

各 Agent 服务对外暴露统一协议，便于前端切换后端：

- `GET /` — 服务架构与元信息
- `GET /health` — 健康检查（含图加载状态与 DB 连通性）
- `GET /api/agents/{agent_id}` — 暴露 `agent.yaml` 中的 UI 元数据
- `POST /api/threads` — 创建会话线程
- `GET /api/threads` — 获取用户历史线程列表
- `GET /api/threads/{thread_id}/history` — 获取单线程全量消息历史
- `POST /api/threads/{thread_id}/runs/stream` — **核心接口**：触发流式执行或恢复执行 (resume)

路由由 `matagent-runtime` 提供，服务侧在 lifespan 中调用 `set_dependencies(..., app=app)` 将图、`RunOrchestrator`、`ThreadService` 挂到 `app.state`（详见 `packages/matagent-runtime/docs/FRAMEWORK_INTEGRATION.md`）。

## 文档索引

### 根级与运维

- [docs/CONFIGURATION.md](./docs/CONFIGURATION.md)
- [docs/ROUTING.md](./docs/ROUTING.md)
- [packages/README.md](./packages/README.md)
- [packages/matops/README.md](./packages/matops/README.md)
- [packages/matagent-runtime/README.md](./packages/matagent-runtime/README.md)
- [packages/frontend-sdk/README.md](./packages/frontend-sdk/README.md)（`@matagent/sdk` 占位说明）
- [docs/可观测性/14_观测运维完整规范.md](./docs/可观测性/14_观测运维完整规范.md)

### 服务文档

- [services/cemented-carbide/README.md](./services/cemented-carbide/README.md)
