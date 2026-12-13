# 01 · 概述与核心概念

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[README · 文档地图与阅读路线](README.md) ｜ **下一章**：[02 · 快速开始](02-quickstart-快速开始.md)

## 本章导读

1. Langfuse 是什么，解决什么问题
2. 平台全景：一张图看懂数据怎么流
3. 平台能力一览
4. 核心数据模型：observation、trace、session
5. Observation 的 10 种类型
6. 与 OpenTelemetry 的对应关系
7. v4 的关键变化：observations-first
8. AI Engineering Loop：Langfuse 在工作流里的位置
9. 组织结构：Organization、Project、角色与 API Key
10. 三种运行形态：Cloud、自托管、langfuse-lite
11. 版本与兼容基线
12. 术语表
13. 使用 Langfuse 应有的心智模型（最佳实践清单）
14. 新手最容易误解的 8 件事（常见坑与排错）

---

## 1. Langfuse 是什么

Langfuse 是一个**开源的 AI 工程平台**（open-source AI engineering platform，[GitHub](https://github.com/langfuse/langfuse)），帮助团队协作地调试、分析和迭代 AI agent 应用。它不是一个单点工具，而是把 LLM 应用从开发到上线后需要的几件事原生集成在一起：追踪（tracing）、评估（evaluation）、数据集与实验、Prompt 管理，以及把模型调用收口到统一入口的 AI Gateway。

**为什么需要它。** 生成式 AI 系统天生是非确定性的，没有可观测性工具，调试基本靠猜。LLM 应用最重要的可观测性手段是**应用追踪**（application tracing）：对每个请求做结构化记录——发给模型的确切 prompt、模型的回复、token 用量、延迟，以及中间的工具调用和检索步骤。这些记录同时也是评估工作的原材料：你在生产环境里采到的 trace，就是之后拿去建数据集、跑实验的样本。

**它的几个基本取向：**

- **基于 OpenTelemetry。** Langfuse 建立在 [OpenTelemetry](https://opentelemetry.io/) 这个开放标准之上，所以你不会被锁死在 Langfuse 专有 SDK 上，也可以把同一份 trace 同时发往多个后端（比如 Langfuse 管 LLM 可观测性、Datadog 管基础设施）。
- **开放且可自托管。** 核心平台 MIT 许可，所有数据和功能都通过 Public API 开放。
- **为生产环境优化。** SDK 在后台异步发送追踪数据，几乎不给应用增加延迟；SDK 内部的错误会被捕获并记录日志，不会拖垮你的应用。

## 2. 平台全景：一张图看懂数据怎么流

**图 1-1：Langfuse 平台全景**

```mermaid
flowchart LR
    subgraph SG_APP["① 你的应用与智能体"]
        APP["LLM 应用或 Agent"] --> FW["框架与模型 SDK<br/>LangChain、OpenAI、Vercel AI SDK 等"]
    end

    subgraph SG_PATH["② 接入路径，四选一或多选"]
        SDK["原生 SDK<br/>Python v5 或 JS-TS v6"]
        INT["100+ 官方集成"]
        OTEL["OpenTelemetry<br/>OTLP over HTTP"]
        GW["AI Gateway<br/>可选"]
    end

    subgraph SG_PLATFORM["③ Langfuse 服务端"]
        direction TB
        WEB["Web 与 API<br/>统一入口<br/>接收数据、提供界面"] -->|"异步任务入队"| WORKER["Worker<br/>后台异步处理"]
        WORKER -->|"处理并写入"| STORE["存储层<br/>Postgres、ClickHouse、Redis、Blob"]
    end

    subgraph SG_FEATURE["④ 你在界面上使用的功能"]
        direction TB
        TR["Tracing<br/>Trace、Session<br/>Agent Graph"] ~~~ MON["监控<br/>仪表盘、告警<br/>Topics"]
        MON ~~~ EV["评估<br/>Score、Evaluator<br/>标注队列"]
        EV ~~~ EXP["实验<br/>Dataset、实验对比<br/>CI 门禁"]
        EXP ~~~ PM["Prompt 与 Skill 管理"]
    end

    FW --> SDK
    FW --> INT
    FW --> OTEL
    FW --> GW
    SDK --> SG_PLATFORM
    INT --> SG_PLATFORM
    OTEL --> SG_PLATFORM
    GW --> SG_PLATFORM
    SG_PLATFORM --> SG_FEATURE
```

> 🖼️ 静态图：[PNG](diagrams/01-01-platform-overview.png) ｜ [SVG](diagrams/01-01-platform-overview.svg)



读这张图要注意四点：

1. **接入路径是可插拔的。** 你可以用原生 SDK 手动埋点，用官方集成自动采集，用任意语言的 OpenTelemetry SDK 直发，或者让流量走 AI Gateway（把模型 SDK 的 base URL 指向网关）而不改一行业务代码。四条路径最终都落到同一套数据模型上，选型方法见[《05 · 集成选型指南》](05-integrations-集成选型指南.md)。
2. **服务端画的是摄取管道。** Web 与 API 收到数据后把任务交给 Worker 异步处理并写入存储层；实际部署里 Web 与 Worker 都会直接读写存储层，界面查询由 Web 直接读存储。
3. **所有功能共享同一份数据。** Tracing、监控、评估、实验不是四个独立产品，它们读的都是同一张 observation 表。trace 结构设计得好不好，直接决定后面评估、仪表盘和实验能不能用起来。
4. **Prompt 管理是唯一一条方向相反的链路。** 追踪数据从应用流向 Langfuse，而 prompt 是存在 Langfuse 里、由应用在运行时拉取的——所以修改 prompt 不需要重新部署应用。

## 3. 平台能力一览

| 能力 | 解决的问题 | 关键词 | 详见 |
|---|---|---|---|
| **AI Observability（追踪）** | 看清应用内部到底发生了什么：每一次 LLM 调用、工具调用、检索步骤、token 与成本 | trace、observation、session、Agent Graph | [03](03-tracing-埋点指南.md)、[04](04-tracing-属性会话与成本.md)、[05](05-integrations-集成选型指南.md) |
| **Evaluation（评估）** | 持续衡量输出质量：生产流量在线打分，发布前离线验证 | score、LLM-as-a-judge、代码 evaluator、annotation queue | [07](07-evaluation-评估体系.md) |
| **Experiments & Datasets（实验与数据集）** | 改 prompt、换模型、改代码之前，先在固定数据集上量化对比 | dataset、experiment、baseline、CI 门禁 | [08](08-experiments-数据集与实验.md) |
| **Monitoring（监控）** | 把 trace 变成趋势和告警，把用户反馈收回来 | 仪表盘、Metrics API、alerts、Topics、用户反馈 | [09](09-monitoring-监控告警与反馈闭环.md) |
| **Prompt & Skill Management** | 把 prompt 和 agent skill 从代码里拿出来，版本化、打 label、不发版就能迭代 | version、label、Playground、A/B | [06](06-prompts-Prompt与Skill管理.md) |
| **AI Gateway** | 给全组织一个统一的模型调用入口：集中保管供应商密钥、按人按 key 管预算、集中批准可用模型 | gateway key、provider connection、budget、guardrail | [10](10-gateway-AI网关.md) |
| **开放数据平台** | 所有数据和功能都能编程访问，编码智能体可以代替你操作 | Public API、CLI、MCP、Agent Skill | [12](12-api-API-CLI-MCP与智能体访问.md) |
| **自托管** | 数据留在自己的基础设施里 | Docker Compose、Kubernetes Helm | [11](11-self-hosting-自托管部署与运维.md) |

> 💡 **功能状态备注**：官方页面之间的口径并不完全一致，这里如实标注。**Skill Management** 在官方文档总览页和 v4 索引页标为 beta，而各功能专页与 2026-11-03 的 changelog 按正式功能描述（自托管需要 v4.73.0 及以上）；**AI Gateway** 同样只在 v4 索引页标为 beta，各功能页与定价页未再单独标注。分别见[《06》](06-prompts-Prompt与Skill管理.md)第 13 节和[《10》](10-gateway-AI网关.md)第 1 节。

## 4. 核心数据模型：observation、trace、session

Langfuse 用三个层层包含的概念来组织数据。**这是整套文档里最重要的一节**，后面所有功能都建立在这三个概念之上。

### 4.1 三个概念

| 概念 | 定义 | 举例 |
|---|---|---|
| **observation** | 应用里的单个步骤：LLM 调用、工具调用、检索步骤等。可以嵌套以反映应用结构。Langfuse 把 OpenTelemetry 的 span 称作 observation；`span` 同时也是一种具体的 observation 类型 | 一次向量检索、一次模型调用 |
| **trace** | 一次请求或操作，例如聊天机器人从用户提问到给出回答的一轮交互。它是所有共享同一个 `trace_id` 的 observation 的逻辑分组 | 一轮对话、一次 agent 运行、一次流水线执行 |
| **session** | 可选的更高一层分组，把属于同一次用户交互的多个 trace 归到一起 | 一段多轮对话 |

**图 1-2：Session、Trace、Observation 的数据模型**

```mermaid
classDiagram
    direction LR
    class Session {
        +string session_id
    }
    class Trace {
        +string trace_id
        +string name
        +string user_id
        +string release
        +string version
        +string environment
        +list~string~ tags
        +json metadata
    }
    class Observation {
        +string id
        +string trace_id
        +string parent_observation_id
        +string type
        +string name
        +string level
        +datetime start_time
        +datetime end_time
        +json input
        +json output
        +json metadata
    }
    class Generation {
        +string model
        +json model_parameters
        +json usage_details
        +json cost_details
    }
    Session "1" o-- "n" Trace : session_id
    Trace "1" *-- "n" Observation : trace_id
    Observation "1" o-- "n" Observation : parent_observation_id
    Observation <|-- Generation : type = generation
```

> 🖼️ 静态图：[PNG](diagrams/01-02-data-model.png) ｜ [SVG](diagrams/01-02-data-model.svg)



字段名以 Python SDK 的写法（snake_case）为例，JS/TS SDK 与 API 里对应的是 camelCase（如 `traceId`、`sessionId`）。图中 `Generation` 是 `type = generation` 的 observation，它比普通 observation 多出模型、用量和成本相关的字段。

图中把 `user_id`、`tags`、`release`、`version`、`environment`、`metadata` 画在 `Trace` 上，表示的是**概念上的归属**：它们描述整条 trace，在埋点时按 trace 级属性设置。在 v4 的存储里，SDK 会把它们**复制到这条 trace 的每个 observation 上**（见下一小节）。

**图 1-3：三层分组——一段对话、两轮请求、若干步骤**

```mermaid
flowchart TD
    S["Session<br/>一段多轮对话"]
    T1["Trace 1<br/>第 1 轮：用户消息到回复"]
    T2["Trace 2<br/>第 2 轮：用户消息到回复"]
    O1["observation：retrieve-context<br/>type = retriever"]
    O2["observation：generate-response<br/>type = generation"]
    O3["observation：generate-response<br/>type = generation"]
    S --> T1
    S --> T2
    T1 --> O1
    T1 --> O2
    T2 --> O3
```

> 🖼️ 静态图：[PNG](diagrams/01-03-three-level-grouping.png) ｜ [SVG](diagrams/01-03-three-level-grouping.svg)



这张图对应聊天机器人的推荐做法：**一轮对话一个 trace，一段对话一个 session**。因为事先无法知道对话什么时候结束，按轮拆分能让 trace 保持小巧，在 session 视图里也容易导航。

### 4.2 v4 里属性存在哪里

在 v4 的数据模型中，`user_id`、`session_id`、`tags`、`metadata` 这类 **trace 级属性并不是单独存在 trace 记录上，而是复制在该 trace 内的每一个 observation 上**，SDK 会自动传播。可以理解为：Langfuse 只有一张 observation 表，每一行既包含 observation 自己的数据，也包含一份 trace 级属性的副本。这样做的好处是查询和聚合都很快，不需要在读取时做 join。

由此带来一个实践上的要求：**trace 级属性要在创建根 observation 时就设好**（或者用属性传播显式传播），否则这个 trace 里的子 observation 就没有这些属性，按用户、会话、标签做筛选和分摊成本时都会漏数据。详见[《04 · Tracing 属性、会话与成本》](04-tracing-属性会话与成本.md)。

### 4.3 一条 trace 的范围怎么定

一条 trace 代表应用中**一个自包含的工作单元**。典型的例子：

- 聊天机器人的一轮交互（用户发消息 → 应用检索上下文 → 调用 LLM → 返回回复）
- 一次 agent 运行（agent 接到任务 → 推理 → 调用工具 → 产出结果）
- 一次流水线执行（文档进来 → 切块 → 向量化 → 入库）

如果这些单元会连续发生（多轮对话、多个 agent run 汇总成一份报告），就用 session 把它们串起来。

## 5. Observation 的 10 种类型

给 observation 设置正确的类型，才能用上按类型的筛选、统计和 Agent Graph。官方定义的 10 种类型：

| 类型 | 含义 | 典型场景 |
|---|---|---|
| `event` | 基础构件，用来追踪 trace 里的离散事件（时间点） | 记录“缓存命中”这类瞬间发生的事 |
| `span` | 通用类型，表示 trace 中一段有耗时的工作单元 | 大多数非 LLM 操作的默认类型 |
| `generation` | 记录 AI 模型的生成，包含 prompt、token 用量和成本 | LLM 调用，最常用 |
| `agent` | 决定应用流程的部分，可以在 LLM 的引导下使用工具 | 多步推理与工具编排的智能体 |
| `tool` | 执行某个动作的单个操作，如函数或 API 调用 | 调天气 API、查数据库 |
| `chain` | 不同应用步骤之间的链接，比如把上下文从 retriever 传给 LLM | 串联多个步骤的流程 |
| `retriever` | 只做查找、不改变状态的数据检索步骤 | 调用向量库、数据库、知识源 |
| `evaluator` | 评估 LLM 输出相关性、正确性、有用性的函数 | LLM-as-a-judge 或自定义评分函数 |
| `embedding` | 调用 LLM 生成 embedding，可包含模型、token 用量和成本 | 文本向量化 |
| `guardrail` | 防御恶意内容或越狱（jailbreak）的组件 | 内容安全检查 |

**怎么设置：**

- 框架集成会自动设置类型。例如在 LangChain 里给方法标上 `@tool`，Langfuse 里对应的 observation 类型自动就是 `tool`。
- 手动埋点时，在创建 observation 的时候用 `as_type`（Python）或 `asType`（JS/TS）参数指定。Python SDK 需要 `version>=3.3.1`，JS/TS SDK 需要 `version>=4.0.0`（当前基线版本都满足）。

各种埋点写法的完整示例见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)。

## 6. 与 OpenTelemetry 的对应关系

Langfuse 的 SDK 建立在 OpenTelemetry 之上，两套概念是这样对应的：

| OpenTelemetry | Langfuse | 说明 |
|---|---|---|
| OTel Trace | Langfuse Trace | 二者共享同一个 ID；OTel trace 由根 span 定义，本身没有独立的开始和结束时间 |
| OTel Span | Observation | Langfuse 的 observation 就是带 Langfuse 语义的 OTel span |
| Span 层级（Context Propagation） | observation 嵌套 | OpenTelemetry 自动传播当前 trace 和 span 的上下文，新 span 自动成为当前活动 span 的子节点 |
| Span attributes | observation 属性与 trace 级属性 | 通过特定的 OTel span attribute 设置，并可传播给所有子 observation |

两种传播要区分清楚：

- **上下文传播（context propagation）**由 OpenTelemetry 自动完成，决定的是**父子关系**。即使你调用的是一个没被 Langfuse 埋点的第三方库，只要它用了 OpenTelemetry，它产生的 span 也会自动出现在你的 trace 树里。
- **属性传播（attribute propagation）**需要你显式调用 `propagate_attributes()`（Python）/ `propagateAttributes()`（JS/TS），决定的是 `user_id`、`session_id`、`metadata`、`version`、`tags`（以及 Python SDK 里请求级的 `environment`）这些 trace 级属性是否下发到所有子 observation。

另外两个在 v4 中很关键的约定：

- **整体的 input 和 output 放在根 observation 上。** trace 级的 input/output 在 v4 已废弃。
- **数据是后台批量发送的。** SDK 不会在创建事件的那一刻同步上报，而是在本地排队、由后台 exporter 定时或按批量大小发送。长生命周期服务（Web 服务器、API）不用操心；但脚本、Serverless 函数、Notebook 这类**短生命周期程序必须在退出前调用 `flush()`**，否则缓冲区里的数据会丢。默认每 5 秒或每攒够 512 个 span 发送一次。

## 7. v4 的关键变化：observations-first

如果你看过 2026 年年中之前的 Langfuse 教程，这一节值得认真读。Langfuse v4 于 2026-07-29 起对自托管正式发布（GA），Langfuse Cloud 自 **2026-11-16 起只运行 v4**，旧版 API、功能和摄取路径当天全部移除。

**图 1-4：v3 与 v4 数据模型对比**

```mermaid
flowchart LR
    subgraph SG_V3["v3：两张表，查询时 join"]
        T3["traces 表<br/>可变，会被更新"]
        O3["observations 表<br/>可变，会被更新"]
        Q3["查询：join 加去重<br/>数据量大时变慢"]
        T3 --> Q3
        O3 --> Q3
    end
    subgraph SG_V4["v4：一张宽表，只追加"]
        SDK4["SDK 把 trace 级属性<br/>写到每个 observation"]
        O4["observations 表<br/>不可变，append-only"]
        Q4["查询：一次扫描<br/>无需 join 与去重"]
        SDK4 --> O4
        O4 --> Q4
    end
```

> 🖼️ 静态图：[PNG](diagrams/01-04-v3-vs-v4-data-model.png) ｜ [SVG](diagrams/01-04-v3-vs-v4-data-model.svg)



**变了什么：**

- **一张反范式（denormalized）的 observation 表**取代了「traces 表 + observations 表在查询时 join」。每个完成的 observation 只写一次，写入一张不可变、只追加的表。官方给出的效果是：大项目首次加载表格从秒级降到毫秒级，长时间范围的仪表盘在大项目里至少快 10 倍。
- **Python SDK 4.7.0 及以上、JS/TS SDK 5.4.0 及以上**会在数据摄取前把 `user_id`、`session_id` 等 trace 级属性加到每个 observation 上，数据实时可见。仍基于 OpenTelemetry 但低于这些版本的 SDK（Python v3、低于 4.7.0 的 v4，JS/TS v4、低于 5.4.0 的 v5）还能发数据，但可能延迟最长 15 分钟才可见（官方另一处 FAQ 与 OpenTelemetry 接入页写作最长 10 分钟）；仍走旧批量摄取接口的 Python SDK v2 与 JS/TS SDK v3 及更早版本则已经无法写入 trace。
- **trace 不再是一条带有自己 input/output 的独立记录。** trace 级 input/output 已废弃，改为写在根 observation 或工作流 observation 上。
- **读取 API 换代。** 旧的 `GET /api/public/traces`、`/sessions`、`/observations`、`/metrics`、`/scores` 已在 Cloud 移除，改用 Observations API v2、Metrics API v2、Scores API v3 和 Experiments API。
- **写入路径换代。** 发往 `POST /api/public/ingestion` 的 trace 与 observation 事件已不再接受，改用 OTLP/HTTP 的 `POST /api/public/otel/v1/traces`（或直接升级 SDK）。只有 score-create 事件仍然可用。
- **评估器换代。** 旧的 trace 级 LLM-as-a-judge evaluator 已移除，改为针对 observation 的 evaluator；新的 trace evaluations（v4）目前是 beta。

自托管用户没有强制切换日期（v3 的安全补丁支持到 2027 年 1 月），迁移步骤见[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)；项目级的迁移检查单见[《13 · 最佳实践与避坑手册》](13-best-practices-最佳实践与避坑手册.md)。

## 8. AI Engineering Loop：Langfuse 在工作流里的位置

**图 1-5：AI Engineering Loop**

```mermaid
flowchart TB
    subgraph B_DEV["开发环境"]
        direction LR
        D["Build datasets<br/>构建数据集"] --> E["Experiment<br/>改 prompt、换模型<br/>改代码"]
        E --> V["Evaluate<br/>LLM-as-a-judge<br/>人工标注"]
        V -->|"未达标，继续迭代"| E
        V -->|"达标"| R["Deploy<br/>发布新版本"]
    end
    subgraph A_PROD["生产环境"]
        direction LR
        P["Trace<br/>记录每一次请求"] --> M["Monitor<br/>仪表盘、评分、告警"]
    end
    A_PROD -->|"监控发现的问题与有价值的样本"| B_DEV
    B_DEV -->|"部署上线，产生新的 trace"| A_PROD
```

> 🖼️ 静态图：[PNG](diagrams/01-05-ai-engineering-loop.png) ｜ [SVG](diagrams/01-05-ai-engineering-loop.svg)



这是官方总结的工作方式，也是本套文档章节顺序的依据：

- **生产环境**里，追踪并监控你的应用，监控发现什么就直接在什么上迭代。
- **开发环境**里，先构建数据集，然后做实验和评估，反复迭代直到这个改动足够好，再部署。
- 部署之后，新的 trace 又进来，循环重新开始。

如果暂时没有精力把整条链路搭完，官方建议的起点是：**先把 tracing 做扎实，然后打开 Topics 自动聚类**（通常是最容易、价值最高的第一步），之后再逐步补上评分、数据集和实验。

## 9. 组织结构：Organization、Project、角色与 API Key

**图 1-6：用户、组织、项目与 API Key 的关系**

```mermaid
flowchart TD
    U["User<br/>通过界面登录"]
    ORG["Organization<br/>计费、SSO、成员"]
    P["Project<br/>数据隔离与访问控制的基本单位"]
    E1["environment = production"]
    E2["environment = staging"]
    E3["environment = development"]
    K["API Keys<br/>pk-lf-… 与 sk-lf-…"]
    U -->|"组织角色"| ORG
    U -.->|"可选：项目角色"| P
    ORG -->|"一对多"| P
    P --> E1
    P --> E2
    P --> E3
    K -->|"多对一，不属于任何用户"| P
```

> 🖼️ 静态图：[PNG](diagrams/01-06-org-project-api-keys.png) ｜ [SVG](diagrams/01-06-org-project-api-keys.svg)



- **Organization** 是顶层实体，包含若干 Project，负责计费、团队成员和 SSO 配置。
- **Project** 把 Langfuse 的数据归组，是做细粒度访问控制的基本单位。每个 Project 有自己的 API Key、prompt、dataset 和 evaluator。
- **Environment** 是 Project 内部的一个属性（如 `production`、`staging`），用来区分不同部署上下文的数据，而不是一个独立的容器。

**角色（Roles）：**

| 角色 | 权限 |
|---|---|
| `Owner` | 拥有全部权限 |
| `Admin` | 可以编辑项目设置并给其他用户授权 |
| `Member` | 可以查看所有指标、创建 score，但不能配置项目 |
| `Viewer` | 对项目和组织只读，大部分配置被隐藏 |
| `None` | 对组织没有默认访问权，用于只应该访问单个项目的用户 |
| `AI Gateway`（仅组织级） | 可以调用 AI Gateway、管理自己的 gateway key、查看自己用量的分析，无权访问项目或其它组织设置 |

用户默认在组织层面被赋予角色；需要更细粒度控制时，可以再赋予项目级角色。项目级角色是付费增值功能：Hobby 与 Core 不可用，Pro 需要 Teams add-on，Enterprise 可用，自托管为 Enterprise Edition。

**API Key：**

- **Project API Key**（`pk-lf-…` / `sk-lf-…`）作用于单个项目，在 **Project Settings → API Keys** 创建，不属于任何用户。
- **Organization API Key** 作用于整个组织，在该组织下的所有项目中都可配合 SDK、Public API 与 MCP server 使用，并用于 Organization Management API（含 SCIM）。
- 创建 Project API Key 时可以限定权限：`Full access`（默认）、`Developer`（调试 trace、建数据集、跑实验）、`Viewer`（只读）、`Application`（发 trace、取 prompt 和 skill）、`Scores ingestion`（只能提交 score）。**权限在创建后不可修改**，要换权限就新建一把 Key。
- **Secret key 只在创建时显示一次。** Langfuse 只保存它的单向哈希，丢了只能新建一把再删掉旧的。先让应用切到新 Key，再删旧 Key，因为删除立即生效。

## 10. 三种运行形态：Cloud、自托管、langfuse-lite

| 形态 | 适合谁 | 你要负责什么 | 注意事项 |
|---|---|---|---|
| **Langfuse Cloud** | 不想运维基础设施的团队；已有免费档 | 只管 SDK 版本和调用的 API | 区域有 EU、US、Japan、HIPAA（HIPAA 区域仅 Enterprise 档可选）；免费档 Hobby 每月含 5 万 units、30 天数据访问、2 个用户；付费档按用量计费，每个 trace、observation、score 和 facet result 计 1 个 unit |
| **自托管** | 数据必须留在自己基础设施里的团队 | 部署、升级、备份、扩缩容、安全加固 | 核心功能 MIT 许可、免费、不限用量；需要 Postgres、ClickHouse、Redis/Valkey、Blob 存储；企业版与政府版为付费增值 |
| **langfuse-lite**（beta） | 本地开发和编码智能体的沙箱 | 无 | 单进程加一个 SQLite 文件，无账号、无 Docker；无鉴权、单租户、不做安全加固、不适合负载；不包含 Prompt 管理、Langfuse 内运行的 evaluator、仪表盘与 Metrics API、访问控制、媒体与标注队列 |

三种形态下**埋点代码完全相同**，只有凭据和 base URL 不同。快速上手见[《02 · 快速开始》](02-quickstart-快速开始.md)。

## 11. 版本与兼容基线

| 组件 | 当前 GA 版本 | 运行要求 | 备注 |
|---|---|---|---|
| Langfuse 服务端 | **v4** | — | Cloud 自 2026-11-16 起仅 v4；自托管 v4 自 2026-07-29 起 GA；自托管 v3 的安全补丁支持到 2027 年 1 月 |
| Python SDK | **v5** | Python 3.11+ | 自 v3 起基于 OpenTelemetry；要求 Langfuse v4（自托管 ≥ v4.59.0） |
| JS/TS SDK | **v6** | Node.js 22+ | 自 v4 起基于 OpenTelemetry；要求 Langfuse v4（自托管 ≥ v4.59.0） |
| 其它语言 | — | 任意 OpenTelemetry SDK | 通过 Langfuse 的 OTel 端点接入 |

兼容性规则：Langfuse 服务端的每个大版本以支持各语言**当前和上一个** SDK 大版本为目标。v4 对更老的 SDK 不再向后兼容。

| 你的部署 | 应该用什么 |
|---|---|
| Langfuse Cloud | Python SDK v5 或 v4；JS/TS SDK v6 或 v5。Python SDK v3/v2 与 JS/TS SDK v4/v3/v2 已标记废弃，各自的 v1 已不再支持 |
| 自托管 v4.59.0 及以上 | 同上 |
| 自托管 v4 但低于 4.59.0 | Python SDK v4 或 JS/TS SDK v5 |
| 自托管 v3 | Python SDK v4 或 JS/TS SDK v5，并尽快规划升级 |

运行时版本不够时，包管理器会**悄悄装上一个旧的大版本而不报任何提示**，这是「代码明明没问题却收不到 trace」的常见原因之一。

## 12. 术语表

本套文档统一保留英文原词。下表按主题分组，释义取自官方 Glossary 及相关官方文档。

**追踪相关**

| 术语 | 释义 |
|---|---|
| **Trace** | LLM 应用中的一次请求或操作，包含嵌套的 observation |
| **Observation** | trace 内的单个步骤，可以是 span、generation、event、tool 等类型，可嵌套 |
| **Span** | 表示 trace 中一段工作单元耗时的 observation 类型，是大多数操作的默认类型 |
| **Generation** | 记录 AI 模型输出的 observation 类型，包含 prompt、补全、token 用量和成本 |
| **Instrumentation（埋点）** | 往应用里加入记录其行为的代码的过程 |
| **Flush** | 把缓冲的追踪数据发送给 Langfuse 服务端的过程；短生命周期程序至关重要 |
| **Session** | 把属于同一次用户交互的多个 trace 归组的方式，常用于多轮对话 |
| **User Tracking** | 通过 userId 把 trace 关联到用户，实现按用户的分析、成本追踪和筛选 |
| **Tags** | 用来给 trace 和 observation 分类和筛选的灵活标签 |
| **Environment** | 按部署上下文（production、staging、development）组织 trace、observation 和 score |
| **Agent Graph** | 把复杂 agent 工作流可视化为图，展示 trace 内 observation 的流转 |
| **Topics** | 按 facet 对 trace 做摘要、做 embedding 并把相似的 trace 聚成命名的 topic；live map 持续跟踪，snapshot 只分析一次 |
| **Facet** | Topics 对每条 trace 回答的一个问题，如 Intent、Sentiment、Outcome、Issues |
| **Pulse** | observation 表上方的一排紧凑的离群值图，呈现数量、成本、延迟随时间的尖峰 |
| **Release / Version** | 应用版本与组件变更的标记，用于比较实验（如 A/B 测试）的效果 |

**评估相关**

| 术语 | 释义 |
|---|---|
| **Score** | 人工标注或自动评估的输出，可为数值、分类、布尔或文本，挂在 trace、observation、session 或实验运行上 |
| **Score Config** | 定义某种 score 如何计算和解释的配置，包括数据类型、取值约束和分类 |
| **Evaluation Method** | 对 trace、observation、session 或实验运行打分的函数 |
| **Evaluator** | 也称 Scorer、Grader、Judge：给实验结果打分的函数；同时也是一种 observation 类型 |
| **Rule** | 用过滤条件和采样率选出流入的 observation，并触发一个或多个 evaluator 给它们打分的配置 |
| **Backfill** | 把 evaluator 挂到 rule 上时，对近期历史 observation 回溯执行 |
| **Batch Evaluation** | 在数据摄取之后，对选定的历史 observation 集中打分 |
| **LLM-as-a-Judge** | 用一个 LLM 按自定义标准给你的应用输出打分的评估方法 |
| **Code Evaluator** | 在 Langfuse 里运行 Python 或 TypeScript 代码、不调用 LLM 就能确定性打分的 evaluator |
| **Annotation Queue** | 让领域专家审查 trace 并添加 score 和评论的人工评估流程 |
| **Evaluating Production Traffic** | 也称在线评估：持续给生产 trace 打分 |
| **Evaluating Experiments** | 也称离线评估：部署前在固定数据集上测试应用 |

**数据集与实验相关**

| 术语 | 释义 |
|---|---|
| **Dataset** | 用于测试和基准测试的测试用例集合 |
| **Dataset Item** | dataset 里的单个测试用例，包含 input，可选 expected output |
| **Dataset Experiment / Dataset Run** | 用你的应用执行一个 dataset 的过程，会把 dataset item 和对应的 trace 关联起来 |
| **Task** | 实验中处理 dataset item 的函数，即你要测试的那部分应用代码 |
| **Baseline** | 经过审查、用来与候选运行对比的那个实验运行 |

**Prompt 与 Skill 相关**

| 术语 | 释义 |
|---|---|
| **Prompt Management** | 系统化地存储、版本化和获取 prompt，把 prompt 更新和代码部署解耦 |
| **Text Prompt** | 由单个字符串构成的 prompt |
| **Chat Prompt** | 由一组带角色（system、user、assistant）的消息构成的 prompt |
| **Prompt Variables** | prompt 里在运行时动态填充的占位符 |
| **Prompt Label** | 赋给某个 prompt 版本的标签，如 production、staging，用于在 SDK 或 API 中按 label 获取 |
| **Protected Prompt Label** | 限制只有 Owner 和 Admin 才能把某些 label（如 production）加到新版本上 |
| **Skill** | 存在 Langfuse 里的、带版本的 agent 指令集合：一个 SKILL.md 加可选的附属文件 |
| **Playground** | 不写代码就直接测试、迭代和比较不同 prompt 与模型的地方 |
| **LLM Connection** | 让 Langfuse 能调用 LLM 的 API key 配置，供 Playground、实验、LLM-as-a-judge 和决策模型 evaluator 使用 |

**平台与访问相关**

| 术语 | 释义 |
|---|---|
| **Organization** | 顶层实体，包含项目，管理计费、团队成员和 SSO |
| **Project** | 组织内把所有 Langfuse 数据归组的容器 |
| **RBAC** | 基于角色的访问控制 |
| **Public API** | 提供访问全部 Langfuse 数据和功能的 REST API |
| **Langfuse CLI** | 封装 Public API 的命令行工具 |
| **MCP Server** | 让 AI 工具读写 Langfuse 项目数据的 Model Context Protocol 服务 |
| **Langfuse Agent Skill** | Langfuse 发布的 skill，教编码智能体如何使用 Langfuse；和你在 Langfuse 里存储、版本化的 skill 不是一回事 |
| **Agentic Access** | AI 智能体通过 Agent Skill、CLI 或 MCP server 使用 Langfuse 的方式 |
| **Halo** | Langfuse 的助手，用自然语言查询项目数据和文档 |
| **langfuse-lite** | Langfuse 的本地模拟器，单进程加一个 SQLite 文件 |
| **Billable Unit** | Langfuse Cloud 的用量计量单位；每个 trace、observation、score 和 facet result 计一个 |
| **Alert** | 基于阈值的通知：成本、延迟或 evaluator score 等指标越界时，通过 Slack、GitHub Action 或 webhook 通知 |
| **Custom Dashboards** | 可自定义的分析仪表盘，支持多种图表、过滤和多级聚合 |
| **Metrics API** | 自定义维度、指标、过滤和时间粒度的分析查询接口 |

**AI Gateway 相关**

| 术语 | 释义 |
|---|---|
| **AI Gateway** | 位于你的应用和模型供应商之间的 Langfuse 服务：客户端用 gateway key 发请求，网关把它路由到某个 provider connection |
| **Gateway Key** | 客户端用来向 AI Gateway 证明身份的 key；user key 属于个人，service account key 属于组织、供 CI 和共享服务使用 |
| **Provider Connection** | 为整个组织存一次、只供 AI Gateway 使用的模型供应商凭据；连接名是 gateway 模型 ID 的前缀 |
| **Budget** | 对 gateway key、用户、组织组或整个组织设的美元支出上限，达到后网关拒绝新请求 |
| **Gateway Guardrail** | 检查模型请求和响应、对 PII、密钥、prompt 注入等执行阻断、脱敏或记录的网关规则 |
| **Model Definition** | 保存某个 LLM 模型定价信息的配置，使 Langfuse 能根据 token 用量自动计算成本 |

## 13. 使用 Langfuse 应有的心智模型（最佳实践清单）

| # | 心智模型 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 把 trace 结构当成 API 来设计 | evaluator 按名字和类型定位 observation，仪表盘按名字聚合，保存的视图也引用名字；名字一改，这些引用会**悄悄失效** | [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices) |
| 2 | 一轮对话一个 trace，一段对话一个 session | 每轮一个 trace 让数据保持小巧、便于导航；session 负责串联 | 同上 |
| 3 | 整体 input/output 写在根 observation 上 | v4 里 trace 级 input/output 已废弃；根 observation 的值会显示在表格里、被 evaluator 读取、在实验中跨运行比较 | 同上与 [Why are trace input and output empty?](https://langfuse.com/faq/all/empty-trace-input-and-output) |
| 4 | trace 级属性要尽早设置 | v4 把这些属性复制到每个 observation 上，设置晚了子节点就没有，筛选和成本分摊会漏 | [Core Concepts](https://langfuse.com/docs/observability/data-model) |
| 5 | 有官方集成就优先用集成 | 集成会自动设置模型名、token 和 observation 类型，代码更少、上下文更全 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 6 | 测试数据用 environment 隔开 | 否则本地和测试的 trace 会污染生产环境的仪表盘和评估 | 同上 |
| 7 | 短生命周期程序退出前必须 flush | 后台批量发送意味着进程提前结束就会丢数据 | [Core Concepts · Background Processing](https://langfuse.com/docs/observability/data-model#background-processing) |
| 8 | 先追踪，再评估，再实验 | 官方的工作顺序是 Trace → Monitor → Build datasets → Experiment → Evaluate；监控发现的问题就是实验的输入 | [Langfuse Overview](https://langfuse.com/docs) |

## 14. 新手最容易误解的 8 件事（常见坑与排错）

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 照着旧教程写了 `langfuse.trace()`、`start_span()` 等旧写法 | 这些 API 在基于 OpenTelemetry 的新 SDK 中已不存在，官方说明新旧 API 不向后兼容 | 使用 `start_as_current_observation()` / `start_observation()`（Python）或 `startActiveObservation()` / `startObservation()`（JS/TS），见[《03》](03-tracing-埋点指南.md) |
| 调 `GET /api/public/traces` 返回 404 | 该端点已在 Cloud 于 2026-11-16 移除 | 改用 `GET /api/public/v2/observations`，见[《12》](12-api-API-CLI-MCP与智能体访问.md) |
| 界面上 trace 的 input/output 是空的，以为数据丢了 | v4 里 trace 不再是带 input/output 的独立记录 | 看该 trace 里的 observation；新埋点把值写在根 observation 上 |
| 观测表里行数比以前的 traces 表多很多 | v4 中每个操作都是 observation 表里的一行，trace 只是共享 `trace_id` 的那些行 | 用过滤和保存的视图来工作，而不是靠滚动；用 Python SDK 4.7.0 及以上或 JS/TS SDK 5.4.0 及以上摄取的项目，打开观测表时默认已加 `Is Root Observation = true` 过滤 |
| 数据要等好几分钟才出现 | 用了低于 Python 4.7.0 / JS-TS 5.4.0 的 SDK，或 OpenTelemetry 导出没带 `x-langfuse-ingestion-version: 4` 请求头 | 升级 SDK，或在 exporter 上设置该请求头 |
| 明明 Python 是 3.10 / Node 是 20，`pip install langfuse` 也成功了，但行为不对 | 包管理器在运行时版本不够时会悄悄安装旧的大版本 | 升级到 Python 3.11+ / Node.js 22+ |
| 想重发同一条事件来「更新」trace | v4 中已摄取的 trace 和 observation 是不可变的；重发会造成重复或被旧数据覆盖 | 用 score 来附加评估和标注信息，不要重发 |
| 把 secret key 放进了前端代码 | 追踪 SDK 用 secret key 鉴权，绝不能出现在浏览器或移动端 | 浏览器端只用 `@langfuse/browser`（只需 public key）提交 score；LLM 调用放到后端并追踪后端 |

## 参考来源

- [Langfuse Overview](https://langfuse.com/docs)
- [AI Observability & Application Tracing](https://langfuse.com/docs/observability/overview)
- [Core Concepts（Observability Data Model）](https://langfuse.com/docs/observability/data-model)
- [Observation Types](https://langfuse.com/docs/observability/features/observation-types)
- [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview)
- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Langfuse v4 is live](https://langfuse.com/changelog/2026-08-17-langfuse-v4)
- [Versions & Compatibility](https://langfuse.com/docs/compatibility)
- [How do I work with the observations table in Langfuse v4?](https://langfuse.com/faq/all/explore-observations-in-v4)
- [How do I check whether I am on Langfuse v4?](https://langfuse.com/faq/all/check-if-on-langfuse-v4)
- [Local development with langfuse-lite](https://langfuse.com/docs/langfuse-lite)
- [Docker Compose Deployment (Self-Hosted)](https://langfuse.com/self-hosting/deployment/docker-compose)
- [Access Control (RBAC)](https://langfuse.com/docs/administration/rbac)
- [Pricing](https://langfuse.com/pricing)
- [Self-Hosted Pricing](https://langfuse.com/pricing-self-host)
- [Glossary](https://langfuse.com/docs/glossary)
- [How often do the Langfuse SDKs send data, and how do I change it?](https://langfuse.com/faq/all/sdk-flush-defaults)
- [How do I update traces, observations, and scores?](https://langfuse.com/faq/all/tracing-data-updates)
