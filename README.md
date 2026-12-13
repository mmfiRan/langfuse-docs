# Langfuse 完全指南（中文版）

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **规模**：13 篇正文（合计约 1.1 万行）+ 本页导航 + 52 张图

这是一套关于 **Langfuse** 的中文使用指南与最佳实践手册：从接入第一条 trace，到评估、实验、监控、Prompt 管理、AI 网关、自托管部署和 API 自动化，再到上线检查清单与 v4 迁移。全部内容逐页对照 Langfuse 官方文档整理，每篇末尾都列出了实际参考的官方页面。

## 为什么要强调“版本”

Langfuse 在 2026 年变化极大，网上大部分教程已经不适用：

- **Langfuse Cloud 自 2026-11-16 起只运行 v4**，旧版读取接口（如 `GET /api/public/traces`）和旧的写入接口（`/api/public/ingestion` 写 trace）已经**移除**，不是“废弃但仍可用”。
- 当前 SDK 是 **Python v5** 和 **JS/TS v6**，基于 OpenTelemetry。旧教程里的 `langfuse.trace()`、`start_span()`、`start_generation()` 等写法已不存在。
- v4 改成了 **observations-first** 的数据模型：trace 级的 input/output 已废弃，整体的输入输出要写在**根 observation** 上。

所以本套文档里每一段代码、每一个端点、每一个数字都以 2026-12-13 当天的官方文档为准，而不是以记忆或旧教程为准。如果你手里的资料是 2026 年年中之前写的，请先读[《01 · 概述与核心概念》](01-overview-概述与核心概念.md)的第 7 节和[《13 · 最佳实践与避坑手册》](13-best-practices-最佳实践与避坑手册.md)的第 11 节。

## 文档地图

**图 0-1：整套文档的结构（按阅读顺序分为五个阶段）**

```mermaid
flowchart LR
    subgraph G1["① 入门"]
        direction TB
        D01["01 概述与核心概念"]
        D02["02 快速开始"]
        D01 ~~~ D02
    end
    subgraph G2["② 接入与埋点"]
        direction TB
        D03["03 Tracing 埋点指南"]
        D04["04 属性、会话与成本"]
        D05["05 集成选型指南"]
        D03 ~~~ D04 ~~~ D05
    end
    subgraph G3["③ 提升质量"]
        direction TB
        D06["06 Prompt 与 Skill 管理"]
        D07["07 评估体系"]
        D08["08 数据集与实验"]
        D06 ~~~ D07 ~~~ D08
    end
    subgraph G4["④ 运营与治理"]
        direction TB
        D09["09 监控、告警与反馈闭环"]
        D10["10 AI Gateway"]
        D11["11 自托管部署与运维"]
        D09 ~~~ D10 ~~~ D11
    end
    subgraph G5["⑤ 平台与总结"]
        direction TB
        D12["12 API、CLI、MCP 与智能体访问"]
        D13["13 最佳实践与避坑手册"]
        D12 ~~~ D13
    end
    G1 --> G2
    G2 --> G3
    G3 --> G4
    G4 --> G5
```

> 🖼️ 静态图：[PNG](diagrams/00-01-doc-map.png) ｜ [SVG](diagrams/00-01-doc-map.svg)



| 编号 | 文档 | 你会学到什么 | 什么时候读 | 图 |
|---|---|---|---|---|
| 01 | [概述与核心概念](01-overview-概述与核心概念.md) | 平台全景；observation、trace、session 数据模型；10 种 observation 类型；与 OpenTelemetry 的对应关系；v4 的关键变化；AI Engineering Loop；组织、项目、角色与 API Key；术语表 | 第一次接触 Langfuse | 6 |
| 02 | [快速开始](02-quickstart-快速开始.md) | 三条上手路径（langfuse-lite、Cloud、Docker Compose）；7 种方式发出第一条 trace；在界面上确认数据；收不到 trace 的排查顺序 | 准备动手 | 2 |
| 03 | [Tracing 埋点指南](03-tracing-埋点指南.md) | SDK 初始化；三种埋点方式（Python 与 JS/TS 对照）；observation 类型与嵌套；input/output；generation 细节；多模态；Agent Graph；MCP 追踪；flush、采样、过滤；埋点自检清单 | 给应用或智能体接入追踪 | 4 |
| 04 | [Tracing 属性、会话与成本](04-tracing-属性会话与成本.md) | session、user、tags、metadata、environment、release；token 与成本计算；trace ID 与分布式追踪；脱敏；在界面和 API 里检索；数据不可变性 | 让 trace 可筛选、可算账 | 4 |
| 05 | [集成选型指南](05-integrations-集成选型指南.md) | 接入方式决策树；模型提供商与框架集成；OpenTelemetry 通用接入（含完整属性映射表与 Go 示例）；编码智能体、低代码平台、社区 SDK | 选择接入方式；非 Python/JS 项目 | 3 |
| 06 | [Prompt 与 Skill 管理](06-prompts-Prompt与Skill管理.md) | prompt 对象；变量与占位符；组合与 config；版本与 label；运行时获取、缓存与高可用；关联 trace；Playground；A/B 测试；Skill 管理；从代码迁移 prompt | 把 prompt 从代码里拿出来 | 4 |
| 07 | [评估体系](07-evaluation-评估体系.md) | score 与 score config；评估目标；六种评估方法（LLM-as-a-Judge、代码 evaluator、决策模型、标注队列、API/SDK、UI）；evaluator 与 rule；judge 校准；如何选指标 | 建立评估 | 4 |
| 08 | [数据集与实验](08-experiments-数据集与实验.md) | 数据模型；构建 dataset；SDK、UI、OpenTelemetry、远程触发四种运行方式；实验里的 evaluator；对比 baseline；CI/CD 门禁；实验数据读取与迁移 | 上线前验证改动 | 4 |
| 09 | [监控、告警与反馈闭环](09-monitoring-监控告警与反馈闭环.md) | 仪表盘；Metrics API；自定义仪表盘；告警与通知；Topics；用户反馈闭环；错误分析五步法；人工在环打分；用量与成本治理 | 上线后持续监控 | 4 |
| 10 | [AI Gateway（AI 网关）](10-gateway-AI网关.md) | 网关概念与三类密钥；管理员与用户上手；一次请求的生命周期；虚拟模型；预算；guardrail；追踪与分析；REST API；已知限制 | 统一全组织的模型调用入口 | 4 |
| 11 | [自托管部署与运维](11-self-hosting-自托管部署与运维.md) | 架构与组件；Docker Compose 与 Helm；基础设施选型；关键配置；摄取链路；扩缩容；安全加固；数据保留；v3 到 v4 升级；运维排错手册 | 自己部署或运维 | 4 |
| 12 | [API、CLI、MCP 与智能体访问](12-api-API-CLI-MCP与智能体访问.md) | 鉴权与密钥权限；Public API 端点地图；已废弃接口迁移对照；SDK 查询；CLI；MCP server；Agent Skill；Halo；数据导出；RBAC、SCIM 与审计日志 | 写脚本、做集成，或让编码智能体代劳 | 4 |
| 13 | [最佳实践与避坑手册](13-best-practices-最佳实践与避坑手册.md) | 十条总原则；追踪、多智能体、评估、数据集、Prompt、安全、成本、环境策略的最佳实践；v4 迁移检查单；上线路线图；上线前检查清单；反模式速查 | 上线前后随时查阅 | 4 |

每一篇的结构都相同：**本章导读 → 正文 → 最佳实践清单 → 常见坑与排错 → 参考来源**。时间紧的时候，直接跳到后两节也能获得大部分价值。

## 按目标阅读

| 你的目标 | 阅读顺序 |
|---|---|
| 第一次接触，想全面了解 | [01](01-overview-概述与核心概念.md) → [02](02-quickstart-快速开始.md) → [13](13-best-practices-最佳实践与避坑手册.md) 第 2 节 |
| 给应用或智能体接入追踪 | [02](02-quickstart-快速开始.md) → [03](03-tracing-埋点指南.md) → [04](04-tracing-属性会话与成本.md) → [13](13-best-practices-最佳实践与避坑手册.md) 第 3、4 节 |
| 项目用的是 Go、Java 等没有官方 SDK的语言 | [05](05-integrations-集成选型指南.md) 第 5 节（OpenTelemetry）→ [12](12-api-API-CLI-MCP与智能体访问.md)（用 API 操作 prompt、dataset、score） |
| 把 prompt 从代码里搬出来管理 | [06](06-prompts-Prompt与Skill管理.md) → [08](08-experiments-数据集与实验.md)（改完 prompt 怎么验证） |
| 建立评估体系 | [07](07-evaluation-评估体系.md) → [08](08-experiments-数据集与实验.md) → [13](13-best-practices-最佳实践与避坑手册.md) 第 5、6 节 |
| 上线后监控质量、成本、延迟 | [09](09-monitoring-监控告警与反馈闭环.md) → [04](04-tracing-属性会话与成本.md) 第 8 节（成本） |
| 集中管理模型密钥、预算和安全检查 | [10](10-gateway-AI网关.md) |
| 自己部署、运维、升级 | [11](11-self-hosting-自托管部署与运维.md) → [13](13-best-practices-最佳实践与避坑手册.md) 第 11 节 |
| 让编码智能体替我接入或操作 Langfuse | [02](02-quickstart-快速开始.md) 第 7 节 → [12](12-api-API-CLI-MCP与智能体访问.md) |
| 从 v3 迁移到 v4 | [13](13-best-practices-最佳实践与避坑手册.md) 第 11 节 → [12](12-api-API-CLI-MCP与智能体访问.md) 第 4 节 → [11](11-self-hosting-自托管部署与运维.md) 第 13 节（自托管） |
| 准备上线，做最后检查 | [13](13-best-practices-最佳实践与避坑手册.md) 第 12、13、14 节 |
| 遇到问题想快速排错 | 对应章节的「常见坑与排错」→ [13](13-best-practices-最佳实践与避坑手册.md) 第 14 节 |

## 版本基线速查

| 项目 | 当前值 | 备注 |
|---|---|---|
| Langfuse 服务端 | **v4** | Cloud 自 2026-11-16 起仅 v4；自托管 v4 自 2026-07-29 起 GA；自托管 v3 的安全补丁支持到 2027 年 1 月 |
| Python SDK | **v5** | 需要 Python 3.11+；要求 Langfuse v4（自托管 ≥ v4.59.0） |
| JS/TS SDK | **v6** | 需要 Node.js 22+；要求 Langfuse v4（自托管 ≥ v4.59.0） |
| 凭据环境变量 | `LANGFUSE_SECRET_KEY`、`LANGFUSE_PUBLIC_KEY`、`LANGFUSE_BASE_URL` | `LANGFUSE_PUBLIC_KEY` 就是项目 ID |
| Cloud 区域 | EU `cloud.langfuse.com`；US `us.cloud.langfuse.com`；JP `jp.cloud.langfuse.com`；HIPAA `hipaa.cloud.langfuse.com` | 填错区域是“有数据却看不到”的常见原因 |
| 追踪数据写入 | `POST /api/public/otel/v1/traces`（OTLP/HTTP） | 请求头：`Authorization: Bearer <secret key>`、`langfuse-project-id: <public key>`、`x-langfuse-ingestion-version: 4` |
| 读取接口 | `/api/public/v2/observations`、`/v2/metrics`、`/v3/scores`、`/experiments` | 旧的 `/traces`、`/sessions`、`/observations`、`/metrics`、`/scores` 读取接口已移除 |
| 整体 input / output | 写在**根 observation** 上 | trace 级 input/output 在 v4 已废弃 |
| SDK 批量发送 | 默认每 5 秒或每 512 个 span | 短生命周期程序退出前必须 `flush()`（JS/TS 用 `sdk.shutdown()`） |
| CLI | `npx @langfuse/cli api <resource> <action>` | 详见[《12》](12-api-API-CLI-MCP与智能体访问.md) |
| 本地开发 | `npx -y langfuse-lite serve`（beta） | 无需账号与 Docker，详见[《02》](02-quickstart-快速开始.md) |

## 阅读约定

- **术语**：Langfuse 的专有名词保留英文原词（trace、observation、generation、session、score、evaluator、dataset、experiment、prompt、label 等），首次出现时用一句话解释。完整释义见[《01》](01-overview-概述与核心概念.md)第 12 节的术语表。
- **标记**：`> 💡` 是提示，`> ⚠️` 是需要注意的坑或限制；beta、preview、企业版专属等功能状态都按官方文档如实标注。
- **代码**：官方文档同时给出 Python 和 JS/TS 写法时，两种都提供。示例里的 `sk-lf-...`、`<your-project-id>` 是占位符，请换成你自己的值。**不要把 secret key 写进前端代码或提交进仓库。**
- **图**：所有图都用 Mermaid 直接嵌在文档里，在 GitHub、VS Code、Typora、Obsidian 等支持 Mermaid 的阅读器中会直接渲染。每张图下方都附了静态图链接，对应的 PNG（2 倍清晰度）和 SVG 文件在 `diagrams/` 目录下，可以直接拷进幻灯片或其它文档。

目录结构：

```text
langfuse-docs/
├── README.md                      ← 本页
├── 01-overview-概述与核心概念.md
├── 02-quickstart-快速开始.md
├── 03-tracing-埋点指南.md
├── 04-tracing-属性会话与成本.md
├── 05-integrations-集成选型指南.md
├── 06-prompts-Prompt与Skill管理.md
├── 07-evaluation-评估体系.md
├── 08-experiments-数据集与实验.md
├── 09-monitoring-监控告警与反馈闭环.md
├── 10-gateway-AI网关.md
├── 11-self-hosting-自托管部署与运维.md
├── 12-api-API-CLI-MCP与智能体访问.md
├── 13-best-practices-最佳实践与避坑手册.md
└── diagrams/                      ← 每张图的 PNG 与 SVG
```

## 图示索引

全套文档共 52 张图，按章节顺序列在下面。PNG 适合放进文档和幻灯片，SVG 适合无限缩放查看。

<!-- diagram-index:start -->

| 图号 | 标题 | 所在章节 | 类型 | 静态图 |
|---|---|---|---|---|
| 图 0-1 | 整套文档的结构（按阅读顺序分为五个阶段） | [README](README.md) | 流程图 | [PNG](diagrams/00-01-doc-map.png) · [SVG](diagrams/00-01-doc-map.svg) |
| 图 1-1 | Langfuse 平台全景 | [01](01-overview-概述与核心概念.md) | 流程图 | [PNG](diagrams/01-01-platform-overview.png) · [SVG](diagrams/01-01-platform-overview.svg) |
| 图 1-2 | Session、Trace、Observation 的数据模型 | [01](01-overview-概述与核心概念.md) | 类图 | [PNG](diagrams/01-02-data-model.png) · [SVG](diagrams/01-02-data-model.svg) |
| 图 1-3 | 三层分组——一段对话、两轮请求、若干步骤 | [01](01-overview-概述与核心概念.md) | 流程图 | [PNG](diagrams/01-03-three-level-grouping.png) · [SVG](diagrams/01-03-three-level-grouping.svg) |
| 图 1-4 | v3 与 v4 数据模型对比 | [01](01-overview-概述与核心概念.md) | 流程图 | [PNG](diagrams/01-04-v3-vs-v4-data-model.png) · [SVG](diagrams/01-04-v3-vs-v4-data-model.svg) |
| 图 1-5 | AI Engineering Loop | [01](01-overview-概述与核心概念.md) | 流程图 | [PNG](diagrams/01-05-ai-engineering-loop.png) · [SVG](diagrams/01-05-ai-engineering-loop.svg) |
| 图 1-6 | 用户、组织、项目与 API Key 的关系 | [01](01-overview-概述与核心概念.md) | 流程图 | [PNG](diagrams/01-06-org-project-api-keys.png) · [SVG](diagrams/01-06-org-project-api-keys.svg) |
| 图 2-1 | 上手路径决策树 | [02](02-quickstart-快速开始.md) | 流程图 | [PNG](diagrams/02-01-setup-path-decision.png) · [SVG](diagrams/02-01-setup-path-decision.svg) |
| 图 2-2 | 第一条 trace 从代码到界面的旅程 | [02](02-quickstart-快速开始.md) | 时序图 | [PNG](diagrams/02-02-first-trace-journey.png) · [SVG](diagrams/02-02-first-trace-journey.svg) |
| 图 3-1 | 一条 trace 从代码到 Langfuse 界面的数据流 | [03](03-tracing-埋点指南.md) | 时序图 | [PNG](diagrams/03-01-trace-data-flow.png) · [SVG](diagrams/03-01-trace-data-flow.svg) |
| 图 3-2 | 埋点方式选型决策树 | [03](03-tracing-埋点指南.md) | 流程图 | [PNG](diagrams/03-02-instrumentation-decision.png) · [SVG](diagrams/03-02-instrumentation-decision.svg) |
| 图 3-3 | 一个 RAG/Agent 请求的正确 trace 树 | [03](03-tracing-埋点指南.md) | 流程图 | [PNG](diagrams/03-03-trace-tree-rag-agent.png) · [SVG](diagrams/03-03-trace-tree-rag-agent.svg) |
| 图 3-4 | 多智能体/子代理的嵌套规则 | [03](03-tracing-埋点指南.md) | 流程图 | [PNG](diagrams/03-04-multi-agent-nesting.png) · [SVG](diagrams/03-04-multi-agent-nesting.svg) |
| 图 4-1 | Session → Trace → Observation 的属性归属 | [04](04-tracing-属性会话与成本.md) | 类图 | [PNG](diagrams/04-01-attribute-ownership.png) · [SVG](diagrams/04-01-attribute-ownership.svg) |
| 图 4-2 | 多轮对话如何串成可读的会话 | [04](04-tracing-属性会话与成本.md) | 时序图 | [PNG](diagrams/04-02-session-conversation.png) · [SVG](diagrams/04-02-session-conversation.svg) |
| 图 4-3 | token 与成本的计算链路 | [04](04-tracing-属性会话与成本.md) | 流程图 | [PNG](diagrams/04-03-cost-calculation.png) · [SVG](diagrams/04-03-cost-calculation.svg) |
| 图 4-4 | 跨服务分布式追踪 | [04](04-tracing-属性会话与成本.md) | 流程图 | [PNG](diagrams/04-04-distributed-tracing.png) · [SVG](diagrams/04-04-distributed-tracing.svg) |
| 图 5-1 | 接入方式决策树 | [05](05-integrations-集成选型指南.md) | 流程图 | [PNG](diagrams/05-01-integration-decision.png) · [SVG](diagrams/05-01-integration-decision.svg) |
| 图 5-2 | 集成全景——应用侧、接入机制与 Langfuse | [05](05-integrations-集成选型指南.md) | 流程图 | [PNG](diagrams/05-02-integration-landscape.png) · [SVG](diagrams/05-02-integration-landscape.svg) |
| 图 5-3 | OpenTelemetry 接入时序——直连与经 Collector | [05](05-integrations-集成选型指南.md) | 时序图 | [PNG](diagrams/05-03-opentelemetry-sequence.png) · [SVG](diagrams/05-03-opentelemetry-sequence.svg) |
| 图 6-1 | Prompt 版本与 label 的生命周期 | [06](06-prompts-Prompt与Skill管理.md) | 状态图 | [PNG](diagrams/06-01-prompt-label-lifecycle.png) · [SVG](diagrams/06-01-prompt-label-lifecycle.svg) |
| 图 6-2 | 应用运行时获取 Prompt 的完整路径 | [06](06-prompts-Prompt与Skill管理.md) | 时序图 | [PNG](diagrams/06-02-prompt-fetch-path.png) · [SVG](diagrams/06-02-prompt-fetch-path.svg) |
| 图 6-3 | 用 label 做 Prompt A/B 测试 | [06](06-prompts-Prompt与Skill管理.md) | 流程图 | [PNG](diagrams/06-03-prompt-ab-test.png) · [SVG](diagrams/06-03-prompt-ab-test.svg) |
| 图 6-4 | Prompt 与 Skill 的结构和加载方式对比 | [06](06-prompts-Prompt与Skill管理.md) | 流程图 | [PNG](diagrams/06-04-prompt-vs-skill.png) · [SVG](diagrams/06-04-prompt-vs-skill.svg) |
| 图 7-1 | 评估体系全景——各评估方法产出 Score，Score 挂到不同对象 | [07](07-evaluation-评估体系.md) | 流程图 | [PNG](diagrams/07-01-evaluation-overview.png) · [SVG](diagrams/07-01-evaluation-overview.svg) |
| 图 7-2 | Score 与 ScoreConfig 数据模型 | [07](07-evaluation-评估体系.md) | 类图 | [PNG](diagrams/07-02-score-scoreconfig-model.png) · [SVG](diagrams/07-02-score-scoreconfig-model.svg) |
| 图 7-3 | evaluator + rule 给生产流量打分的执行路径 | [07](07-evaluation-评估体系.md) | 时序图 | [PNG](diagrams/07-03-evaluator-rule-execution.png) · [SVG](diagrams/07-03-evaluator-rule-execution.svg) |
| 图 7-4 | LLM-as-a-judge 校准闭环 | [07](07-evaluation-评估体系.md) | 流程图 | [PNG](diagrams/07-04-judge-calibration-loop.png) · [SVG](diagrams/07-04-judge-calibration-loop.svg) |
| 图 8-1 | Dataset / DatasetItem / DatasetRun / DatasetRunItem / Trace / Score / ScoreConfig 的关系 | [08](08-experiments-数据集与实验.md) | ER 图 | [PNG](diagrams/08-01-dataset-er-model.png) · [SVG](diagrams/08-01-dataset-er-model.svg) |
| 图 8-2 | 一次 SDK 实验运行（逐 item：task → trace → evaluator → score，结束后汇总） | [08](08-experiments-数据集与实验.md) | 时序图 | [PNG](diagrams/08-02-experiment-run-sequence.png) · [SVG](diagrams/08-02-experiment-run-sequence.svg) |
| 图 8-3 | 对比 baseline、筛出回归、人工复核的流程 | [08](08-experiments-数据集与实验.md) | 流程图 | [PNG](diagrams/08-03-baseline-comparison.png) · [SVG](diagrams/08-03-baseline-comparison.svg) |
| 图 8-4 | CI/CD 门禁（PR → 跑实验 → 与 baseline / 阈值比较 → 通过或阻止合并） | [08](08-experiments-数据集与实验.md) | 流程图 | [PNG](diagrams/08-04-ci-cd-gate.png) · [SVG](diagrams/08-04-ci-cd-gate.svg) |
| 图 9-1 | 监控体系全景（数据流从 trace 到通知） | [09](09-monitoring-监控告警与反馈闭环.md) | 流程图 | [PNG](diagrams/09-01-monitoring-overview.png) · [SVG](diagrams/09-01-monitoring-overview.svg) |
| 图 9-2 | 用户反馈闭环（信号 → score → 审查 → dataset → evaluator → 持续监控） | [09](09-monitoring-监控告警与反馈闭环.md) | 流程图 | [PNG](diagrams/09-02-feedback-loop.png) · [SVG](diagrams/09-02-feedback-loop.svg) |
| 图 9-3 | 错误分析五步法 | [09](09-monitoring-监控告警与反馈闭环.md) | 流程图 | [PNG](diagrams/09-03-error-analysis-steps.png) · [SVG](diagrams/09-03-error-analysis-steps.svg) |
| 图 9-4 | Topics 工作原理（从 trace 到 topic，live map 与 snapshot） | [09](09-monitoring-监控告警与反馈闭环.md) | 流程图 | [PNG](diagrams/09-04-topics-how-it-works.png) · [SVG](diagrams/09-04-topics-how-it-works.svg) |
| 图 10-1 | 网关架构与密钥体系 | [10](10-gateway-AI网关.md) | 流程图 | [PNG](diagrams/10-01-gateway-architecture-keys.png) · [SVG](diagrams/10-01-gateway-architecture-keys.svg) |
| 图 10-2 | 一次请求的生命周期 | [10](10-gateway-AI网关.md) | 时序图 | [PNG](diagrams/10-02-request-lifecycle.png) · [SVG](diagrams/10-02-request-lifecycle.svg) |
| 图 10-3 | 虚拟模型的加权分流与顺序回退 | [10](10-gateway-AI网关.md) | 流程图 | [PNG](diagrams/10-03-virtual-model-routing.png) · [SVG](diagrams/10-03-virtual-model-routing.svg) |
| 图 10-4 | guardrail 的 block / redact / log | [10](10-gateway-AI网关.md) | 流程图 | [PNG](diagrams/10-04-guardrail-actions.png) · [SVG](diagrams/10-04-guardrail-actions.svg) |
| 图 11-1 | 自托管部署拓扑 | [11](11-self-hosting-自托管部署与运维.md) | 流程图 | [PNG](diagrams/11-01-self-hosting-topology.png) · [SVG](diagrams/11-01-self-hosting-topology.svg) |
| 图 11-2 | 摄取链路 | [11](11-self-hosting-自托管部署与运维.md) | 时序图 | [PNG](diagrams/11-02-ingestion-pipeline.png) · [SVG](diagrams/11-02-ingestion-pipeline.svg) |
| 图 11-3 | 环境与项目策略 | [11](11-self-hosting-自托管部署与运维.md) | 流程图 | [PNG](diagrams/11-03-environment-strategy.png) · [SVG](diagrams/11-03-environment-strategy.svg) |
| 图 11-4 | v3 → v4 升级流程 | [11](11-self-hosting-自托管部署与运维.md) | 流程图 | [PNG](diagrams/11-04-v3-to-v4-upgrade.png) · [SVG](diagrams/11-04-v3-to-v4-upgrade.svg) |
| 图 12-1 | 智能体访问体系总览 | [12](12-api-API-CLI-MCP与智能体访问.md) | 流程图 | [PNG](diagrams/12-01-agentic-access-overview.png) · [SVG](diagrams/12-01-agentic-access-overview.svg) |
| 图 12-2 | 密钥与权限体系 | [12](12-api-API-CLI-MCP与智能体访问.md) | 流程图 | [PNG](diagrams/12-02-keys-and-permissions.png) · [SVG](diagrams/12-02-keys-and-permissions.svg) |
| 图 12-3 | Public API 端点地图（仅现行端点，路径相对 /api/public） | [12](12-api-API-CLI-MCP与智能体访问.md) | 流程图 | [PNG](diagrams/12-03-api-endpoint-map.png) · [SVG](diagrams/12-03-api-endpoint-map.svg) |
| 图 12-4 | 数据导出路径 | [12](12-api-API-CLI-MCP与智能体访问.md) | 流程图 | [PNG](diagrams/12-04-data-export-paths.png) · [SVG](diagrams/12-04-data-export-paths.svg) |
| 图 13-1 | trace 质量自检闭环 | [13](13-best-practices-最佳实践与避坑手册.md) | 流程图 | [PNG](diagrams/13-01-trace-quality-loop.png) · [SVG](diagrams/13-01-trace-quality-loop.svg) |
| 图 13-2 | 两种环境管理方式 | [13](13-best-practices-最佳实践与避坑手册.md) | 流程图 | [PNG](diagrams/13-02-environment-management.png) · [SVG](diagrams/13-02-environment-management.svg) |
| 图 13-3 | v4 项目迁移三步 | [13](13-best-practices-最佳实践与避坑手册.md) | 流程图 | [PNG](diagrams/13-03-v4-migration-steps.png) · [SVG](diagrams/13-03-v4-migration-steps.svg) |
| 图 13-4 | 建议的上线节奏 | [13](13-best-practices-最佳实践与避坑手册.md) | 流程图 | [PNG](diagrams/13-04-rollout-plan.png) · [SVG](diagrams/13-04-rollout-plan.svg) |

<!-- diagram-index:end -->

## 这套文档是怎么整理的，边界在哪

**来源。** 只使用 Langfuse 官方材料：官方文档（langfuse.com/docs）、官方 FAQ、官方 Academy 与指南、官方 API 参考，以及官方 [Agent Skill](https://github.com/langfuse/skills) 内置的工作流规范。每篇末尾的「参考来源」列出的是该篇**实际使用**的页面。

**核对过程。**

1. 逐页抓取官方文档的 Markdown 版本，通读后再按主题重组，而不是凭记忆撰写。
2. 文中所有代码示例里的 API 名、参数名、包名、环境变量和 HTTP 路径，逐一与官方文档做整词比对。
3. 每一篇都经过一轮独立的事实核查：逐条对照源页面检查数字、默认值、版本要求、功能可用范围和过时表述。
4. 全部 52 张图都经过渲染验证，并逐张检查了版式。

**需要知道的边界。**

- **以官方文档为准，文档没写的不写。** 个别官方页面之间彼此不一致的地方，文中如实标注而不是擅自取舍，例如：旧 SDK 数据的可见延迟（一处 FAQ 写最长 10 分钟，兼容性页和另一处 FAQ 写最长 15 分钟）、Skill 管理是否仍为 beta、`AUTH_SESSION_MAX_AGE` 的默认值。
- **不含界面截图。** 官方页面上的截图和操作视频没有转载，需要看界面时请通过各篇「参考来源」里的链接访问官方页面。
- **价格、限额和套餐会变。** 文中数字是 2026-12-13 的快照，做预算或容量决策前请到官方定价页复核。
- **《05》的 Go 示例不是官方示例。** Langfuse 官方文档只提供了 OpenTelemetry 导出器配置片段，没有完整的 Go 业务示例；该示例的 span 属性部分按官方属性映射表编写，文中已明确标注。
- **“上线路线图”是建议而非官方规定。** 《13》第 12 节的节奏是综合官方各页最佳实践整理出的建议。

**如何更新。** Langfuse 迭代很快。如果距离核对日期已经较久，建议先看 [官方 Changelog](https://langfuse.com/changelog)，再重点复核《01》第 11 节的版本基线和《13》第 11 节的迁移检查单。官方文档的任何页面都可以在 URL 后加 `.md` 获取 Markdown 版本，全部页面的索引在 [llms.txt](https://langfuse.com/llms.txt)。

## 官方资源

| 资源 | 地址 |
|---|---|
| 官方文档 | https://langfuse.com/docs |
| 文档总索引（Markdown） | https://langfuse.com/llms.txt |
| 更新日志 | https://langfuse.com/changelog |
| 路线图 | https://langfuse.com/docs/roadmap |
| 开源仓库 | https://github.com/langfuse/langfuse |
| Public API 参考 | https://api.reference.langfuse.com |
| OpenAPI 描述文件 | https://cloud.langfuse.com/generated/api/openapi.yml |
| Python SDK 参考 | https://python.reference.langfuse.com |
| JS/TS SDK 参考 | https://js.reference.langfuse.com |
| 官方 Agent Skill | https://github.com/langfuse/skills |
| 文档 MCP server 说明 | https://langfuse.com/docs/docs-mcp |
| 可交互的示例项目 | https://langfuse.com/docs/demo |
| 注册 Langfuse Cloud | https://cloud.langfuse.com/auth/sign-up |
| 云端定价 / 自托管定价 | https://langfuse.com/pricing · https://langfuse.com/pricing-self-host |
| 问题反馈与讨论 | https://github.com/orgs/langfuse/discussions |
| 文档纠错 | https://github.com/langfuse/langfuse-docs/issues |
