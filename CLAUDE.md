# MatAgent 项目手册

> 本文档是项目信息的**唯一总入口**。它不叙述具体内容——只定义每一类信息的权威位置。
>
> **信息分类原则**：
> - 一类信息只有一处权威源。在别处提到时用链接指向它，不重复。
> - `.claude/rules/` = Agent 编码约束（给 Claude 看的运行时规则）。
> - `docs/` = 人类读者需要理解的设计决策、规范、操作指南。
> - 运维工具的命令语法和排查 SOP 属于 skill，不在此重复。

---

## 0. 编码约束 (.claude/rules)

Agent 工作时自动加载。内容为规则，不是叙述文档。

| 文件 | 约束域 |
|------|--------|
| `.claude/rules/01-architecture.md` | 分层职责、开发原则、注册机制、数据校验 |
| `.claude/rules/02-shell-windows.md` | Shell 执行规范（Git Bash + UTF-8） |
| `.claude/rules/03-git-commit.md` | Git 提交规范（中文 Conventional Commits） |
| `.claude/rules/04-langchain-lde.md` | LangChain/LangGraph 编码验证规则 |
| `.claude/rules/05-topology.md` | 项目静态地图：分层、容器端口、路由、路径索引 |
| `.claude/rules/06-tools-reference.md` | 可用工具目录 + 决策矩阵（matops/MCP/docker 全覆盖） |

---

## 1. 项目架构与设计

| 文档 | 内容 | 时效 |
|------|------|------|
| `docs/architecture/路由与通信协议规范.md` | NGINX 路由设计、为什么不用 Python 网关、环境差异 | ⚠️ 有旧引用 |
| `docs/architecture/认证体系.md` | auth provider 命名空间、策略注册、错误码 | ✅ 最新 |
| `docs/architecture/工具结果与HITL契约.md` | ToolResult/ToolError 统一格式、中断恢复语义 | ✅ 最新 |
| `docs/architecture/多模态消息处理规范.md` | 图片/文件上传处理流程 | ✅ 最新 |

---

## 2. Agent 开发

| 文档 | 内容 | 时效 |
|------|------|------|
| `docs/development/材料Agent注册方案.md` | 多 Agent 注册机制与多端点架构规划 | ⚠️ 草案 v0.2 |
| `docs/development/对话UI架构重构记录.md` | 前端对话面板架构演变（历史记录） | ✅ 稳定 |
| `docs/development/TopMatAgent框架层Skill架构开发计划.md` | 三层开发框架规范（v3.3） | ✅ 最新 |
| `docs/development/TopMatAgent框架层Skill架构演进方案.md` | 工具命名空间隔离、数据链契约演进 | ✅ 设计方案 |
| `docs/development/TopMatAgent_6月核心架构与Skill生态开发计划.md` | 6月份核心架构与生态计划 | ✅ 最新 |

---

## 3. 运维与排查

| 文档 | 内容 | 时效 |
|------|------|------|
| `docs/operations/公司内网部署说明.md` | 服务器信息、Docker Registry、发布流程 | ✅ 最新 |
| `docs/operations/coding-agent-runbook.md` | 锚点字段、标准排查流程 | ✅ 最新 |
| `docs/operations/华为云部署与数据迁移指南.md` | 华为云 Docker、Supabase 数据迁移与 JWT 对齐 | ✅ 最新 |
| `docs/operations/华为云服务器运维与管理手册.md` | 华为云生产环境日常运维、健康检查、容器日志排查 | ✅ 最新 |
| `docs/operations/局部热重载与极速部署优化指南.md` | 高效开发与日常增量部署优化建议（热更新、Git 增量发布） | ✅ 最新 |
| `docs/operations/可观测性/14_观测运维完整规范.md` | v1.2 观测运维权威规范（1874 行） | ✅ 最新 |
| `docs/operations/可观测性/19_工作移交记录.md` | 告警 Bot 最新部署状态与架构 | ✅ 最新 |
| `docs/operations/可观测性/README.md` | 可观测性子目录索引 | — |

---

## 4. 部署配置（代码即文档）

以下文件本身就是权威源，不需要额外叙述文档：

| 文件 | 用途 |
|------|------|
| `docker-compose.mvp.yml` | MatAgent 核心容器组 |
| `docker-compose.alert.yml` | 告警 Bot 独立容器 |
| `nginx/nginx.conf` | 网关路由（仓库 = 权威源，COPY 进镜像） |
| `infra.env.example` | 共享基础设施配置模板 |
| `deploy.env.example` | 部署变量模板 |
| `services/*/agent.yaml` | 每个 Agent 的运行时配置（端口、工具、HITL） |

---

## 5. 产品与竞品

| 文档 | 内容 | 时效 |
|------|------|------|
| `docs/product/铝合金平台产品介绍.md` | 铝合金 Agent 产品说明 | ✅ 稳定 |
| `docs/product/硬质合金涂层平台产品介绍.md` | 硬质合金 Agent 产品说明 | ✅ 稳定 |
| `docs/product/硬质合金展会销售手册.md` | 展会用销售材料 | ✅ 稳定 |
| `docs/research/` 整个目录 | 竞品分析报告、产品边界规划、战略决策文档 | — |

---

## 6. 其他技术参考

| 文档 | 内容 | 时效 |
|------|------|------|
| `docs/reference/ai_agent_architecture_patterns.md` | Agent 架构参考模式（通用） | ✅ 稳定 |
| `docs/reference/traceops-vs-langsmith-scope.md` | 观测系统职责划分 | ✅ 稳定 |
| `docs/reference/CalphaMesh/` | CalphaMesh API 与 PHAD 规范 | ✅ 稳定 |
| `docs/reference/contracts/` | 数据契约 JSON Schema | ✅ 稳定 |

---

## 7. 运行时文档（package 内嵌）

| 文档 | 内容 | 时效 |
|------|------|------|
| `packages/matagent-runtime/docs/框架集成指南.md` | FastAPI 装配、Lifespan、ThreadService 隔离 | ✅ 最新 |
| `packages/matagent-runtime/docs/DeepAgent使用指南与示例.md` | Deep Agents 架构、Skills 实战 | ✅ 最新 |
| `packages/matagent-runtime/docs/流式状态协议规范.md` | SSE 流格式、中断处理、状态机同步 | ✅ 最新 |
| `packages/matagent-runtime/docs/检查点生命周期.md` | Checkpoint 状态流转 | ✅ 最新 |
| `packages/matagent-runtime/docs/设计目标与非目标.md` | 架构决策记录 | ✅ 最新 |
| `packages/matagent-runtime/docs/配置与上下文.md` | 环境变量、配置加载机制 | ✅ 最新 |
| `packages/matagent-runtime/docs/可观测性数据底座边界.md` | 可观测性数据范围与边界 | ✅ 最新 |
| `packages/matagent-runtime/docs/运行状态机说明.md` | Run 生命周期 | ✅ 最新 |
| `packages/matagent-runtime/docs/流式传输模式.md` | Transport 层流式策略 | ✅ 最新 |
| `packages/matagent-runtime/docs/流事件到SSE映射规范.md` | 事件类型→SSE 映射 | ✅ 最新 |
| `packages/matagent-runtime/docs/HTTP与SSE通信协议_V1.md` | 底层协议定义 | ✅ 最新 |
| `packages/matagent-runtime/docs/生产环境流式场景处理.md` | 生产部署要点 | ✅ 最新 |
| `packages/matagent-runtime/docs/使用说明.md` | 本地运行指南 | ✅ 最新 |
| `packages/matagent-runtime/README.md` | Runtime 包说明 | ✅ 稳定 |
| `packages/matops/README.md` | matops CLI 设计概览 | ✅ 稳定 |
| `packages/frontend-sdk/README.md` | SDK 占位说明 | ✅ 稳定 |
| `packages/README.md` | packages/ 目录说明 | ✅ 稳定 |

> 这些文档附属于各自 package，不迁入 docs/ 以避免破坏代码引用路径。

---

## 8. Agent 服务内嵌文档

| 文档 | 内容 | 时效 |
|------|------|------|
| `services/aluminum-alloy/README.md` | 铝合金 Agent 旗舰实现 | ✅ 最新 |
| `services/cemented-carbide/README.md` | 硬质合金推荐模板 | ✅ 最新 |
| `services/ppt-master-agent/README.md` | PPT Agent 说明 | ✅ 最新 |
| `services/ppt-master-agent/设计决策记录.md` | PPT Agent 设计决策 | ✅ 最新 |
| `services/poc-echo-agent/README.md` | 沙盒验证 Agent | ✅ 最新 |
| `services/multi_agent_orchestration_guide.md` | 多 Agent 编排指南 | ✅ 最新 |
| `services/cemented-carbide/app/tool_life/TOOL_LIFE_CALCULATION.md` | 刀具寿命计算逻辑 | ✅ 最新 |

---

## 9. 部署脚本与迁移

| 文件/目录 | 内容 | 时效 |
|-----------|------|------|
| `scripts/test_alerts.py` | 告警链路测试 | ✅ 稳定 |
| `migrations/` | 数据库 SQL 迁移文件 | ✅ 稳定 |

---

## 维护约定

- 新建文档前，先确认它属于上述 9 个分类中的哪一个。如果哪类都不属于，先在这里新增分类并写明理由。
- 索引项失效时（文档改名/移动/废弃），同步更新本文件。
- `.claude/rules/` 下的文件禁止引用 `docs/` 下的主观意见和计划类内容——它只包含可被检查工具机械验证的陈述。
- 生成物（Agent 运行时的 `reports/`、`logs/`、`workspace/` 等）不是文档，不应出现在本文档索引中。

---

## 文档审计日志

| 日期 | 审计范围 | 结论 |
|------|---------|------|
| 2026-06-02 | `docs/architecture/` 全 4 篇 | `路由与通信协议规范.md` 含过时引用（coating-agent→cemented-carbide/ppt-master），其余 3 篇与代码一致 |
| 2026-06-02 | `docs/development/` 全 5 篇 | `材料Agent注册方案.md` 为草案 v0.2；其余 4 篇最新 |
| 2026-06-02 | `docs/operations/可观测性/` 全 10 篇 | 7 篇已归档到 archive/，保留 14 号（权威规范）、19 号（工作移交）、README。19 号重复章节已修复 |
| 2026-06-02 | `packages/matagent-runtime/docs/` 全 15 篇 | 删除 2 篇已废弃文档（TraceOps、可观测性数据规范），其余 13 篇与代码一致 |
| 2026-06-02 | CLAUDE.md 索引验证 | 所有逐篇索引的路径真实存在（53 个）；目录级索引覆盖 archive/、contracts/、CalphaMesh/、research/ 下的文件；全部索引补全时效标记；删除 scripts/verify_all.py 死链接 |
| 2026-06-10 | 华为云迁移与运维文档 | 增补了《华为云部署与数据迁移指南.md》与《华为云服务器运维与管理手册.md》至“运维与排查”索引中，完成新老数据库增量用户数据同步；新增了日常开发增量部署优化建议《局部热重载与极速部署优化指南.md》 |
| 2026-06-11 | 运维与日常开发文档 | 补齐《局部热重载与极速部署优化指南.md》物理文件；更新《公司内网部署说明.md》顶部警告声明，对齐华为云最新生产状态；更新 PPT Master 的 README 部署部分 |
| 2026-06-14 | 全局部署与脚本清理 | 清理 scripts 目录下废弃的老旧日志检视及部署脚本（包括 git_deploy.sh、mat_inspect.py 等），全面转向以 matops 为核心的局部滚动更新与远程指令下发。更新了对应的三篇运维手册和 CLAUDE.md 索引。 |

