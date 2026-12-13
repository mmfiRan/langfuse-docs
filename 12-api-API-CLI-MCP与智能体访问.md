# 12 · API、CLI、MCP 与智能体访问

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md) ｜ **下一章**：[《13 · 最佳实践与避坑手册》](13-best-practices-最佳实践与避坑手册.md)

## 本章导读

1. 本章定位：Langfuse 是一个开放数据平台
2. 鉴权与密钥：project key、org key、权限范围与过期时间
3. Public API 端点地图：写入、读取、管理三类现行端点
4. 已废弃 API 与迁移对照表
5. 通过 SDK 查询数据（`api.*` 命名空间）
6. CLI：`@langfuse/cli` 的安装、发现与常用命令
7. Langfuse MCP server：项目数据的读写通道
8. Agent Skill：给编码智能体装上 Langfuse 最佳实践
9. Halo：Langfuse 内置助手
10. 数据导出：Blob 存储、UI、PostHog、Mixpanel 与 ClickHouse
11. 管理自动化：RBAC 角色、SCIM 与 Organization API、审计日志
12. 用智能体操作 Langfuse 的推荐工作流
13. 最佳实践清单
14. 常见坑与排错

## 1. 本章定位：Langfuse 是一个开放数据平台

Langfuse 官方对自身的定位是 "designed to be open, extensible and flexible"：所有数据与功能都可以通过 API 访问，你在 Langfuse 里积累的 trace、prompt、score、dataset、experiment 都是**你的**数据，可以随时取出来驱动自定义工作流。官方给出的典型场景包括：

- 以 Langfuse 统计的 LLM 成本作为计费依据；
- 把评估分数上报到外部仪表盘；
- 基于 trace 原始导出做微调训练数据；
- 把 LLM 评估结果与数据仓库里的用户行为做关联分析。

对于"人和程序如何访问 Langfuse"，官方提供了一条清晰的决策路径：

| 你的目标 | 推荐路径 |
|---|---|
| 在终端或编码智能体里操作 Langfuse | CLI（`npx @langfuse/cli`） |
| 接入一个不能执行 shell 命令的 AI 工具 | Langfuse MCP server |
| 在 Langfuse UI 内探索数据并执行操作 | Halo（内置助手） |
| 查询聚合的成本、用量、延迟、分数指标 | Metrics API v2 |
| 取回实验运行、实验项与评估分数 | Experiments API |
| 取回行级 observation 数据 | Observations API v2 |
| 在 Python / JS/TS 里调用 API | SDK 的 `api.*` 命名空间 |
| 按计划大批量导出 | Blob Storage 导出 |
| 手工一次性导出过滤后的数据 | UI 导出 |
| 管理组织、用户、项目等资源 | Organization API / SCIM |

官方文档把 API 分为三组：

1. **项目级 API**（本章第 3 节）：在单个项目内 CRUD trace、评估、prompt 与配置；
2. **组织级 API**（本章第 11 节）：用组织级 API key 管理项目、用户（SCIM）与权限；
3. **实例管理 API**（Instance Management API）：仅在自托管环境可用，跨组织管理整个实例（详见第 11 章与官方文档）。

完整的请求/响应契约以两个机器可读来源为准：

- **API Reference**：<https://api.reference.langfuse.com>（另有 Markdown 版 `https://api.reference.langfuse.com/index.md`）；
- **OpenAPI 规范**：<https://cloud.langfuse.com/generated/api/openapi.yml>；自托管 v4.36.0+ 的每个实例在 `/api/openapi.yaml` 提供自己的规范、在 `/api/docs` 提供交互式参考（可离线内网使用）。

> 💡 写代码或让智能体生成代码前，先对照 OpenAPI 规范确认端点、参数和响应字段，不要凭示例代码推断——Langfuse 近一年的 API 变化非常大，这正是本章第 4 节存在的原因。

智能体访问体系的整体结构如下：编码智能体（Cursor、Claude Code、Windsurf 等）通过 Agent Skill、CLI 或 MCP server 三条通道操作项目；不能装工具的智能体只用 MCP server；Halo 则把同一套项目工具内置于 Langfuse UI。所有通道最终都汇到同一个 Public API。

**图 12-1：智能体访问体系总览**

```mermaid
flowchart LR
    AG["编码智能体<br/>Cursor / Claude Code / Windsurf 等"]
    SKILL["Agent Skill<br/>SKILL.md + references/"]
    CLI["Langfuse CLI<br/>npx @langfuse/cli"]
    MCP["Langfuse MCP server<br/>/api/public/mcp"]
    DMCP["Docs MCP server<br/>langfuse.com/api/mcp"]
    DOCS["官方文档与文档搜索"]
    UIH["Langfuse UI"]
    HALO["Halo 助手"]
    API["Public API<br/>/api/public/*"]
    LF["Langfuse 项目数据<br/>traces / prompts / scores / datasets"]

    AG -->|"安装"| SKILL
    SKILL -->|"教会智能体使用"| CLI
    AG -->|"可执行 shell 命令时"| CLI
    AG -->|"不能装工具时"| MCP
    AG -->|"查文档"| DMCP
    DMCP --> DOCS
    UIH --> HALO
    HALO -->|"复用同一套项目工具"| MCP
    CLI --> API
    MCP --> API
    API --> LF
```

> 🖼️ 静态图：[PNG](diagrams/12-01-agentic-access-overview.png) ｜ [SVG](diagrams/12-01-agentic-access-overview.svg)



看这张图要注意两点：其一，CLI、MCP server、Halo 三者不是三套系统，它们最终走的是同一个 Public API，鉴权用的是同一对密钥；其二，Docs MCP server 与 Langfuse MCP server 是**两个不同的服务**——前者公开无鉴权、只负责查文档，后者需要 API key、操作你的项目数据，第 7 节会展开。

## 2. 鉴权与密钥：project key、org key、权限范围与过期时间

### 2.1 两级 API key

Langfuse 的 API key 与用户不绑定，分为两级：

| Key 类型 | 前缀 | 作用范围 | 创建位置 | 管理所需权限 |
|---|---|---|---|---|
| 项目级 API key | `pk-lf-…`（public key）/ `sk-lf-…`（secret key） | 单个项目 | Project Settings → API Keys | `apiKeys:CUD`（项目 Owner 或 Admin）；Member 可查看列表 |
| 组织级 API key | `sk-lf-…` | 组织内**所有**项目，并可用于 Organization Management API 与 SCIM | Organization Settings → API Keys | `organization:CRUD_apiKeys`（组织 Owner） |

密钥的硬规则（必须记住）：

- **secret key 只在创建时显示一次**。Langfuse 只存单向哈希，丢了解也无法从 UI 或客服找回；设置页只显示 public key 和 secret 的掩码预览（`sk-lf-...1234`）。
- **没有单独的"轮换"按钮**。轮换 = 新建一把 key + 把应用切到新 key + 删除旧 key。删除立即生效，所以先切换再删除。
- 可选设置**过期时间**：默认不过期，可选 30 / 60 / 90 天、1 年或自定义日期；过期后请求被拒绝。设置页的 **Last used** 列可用来找出长期未用、可以安全删除的 key。
- 旧版权限模型创建的 key 保留原有访问；**key 的权限集合创建后不可修改**，要改就新建一把。

### 2.2 请求怎么带凭据

Public API 的基础路径是 `/api/public`，Cloud 区域基址：EU `https://cloud.langfuse.com`、US `https://us.cloud.langfuse.com`、日本 `https://jp.cloud.langfuse.com`、HIPAA `https://hipaa.cloud.langfuse.com`。

官方文档给出两种等价的鉴权形态，按你调用的端点选择：

1. **Bearer + 项目头**（docs 当前推荐写法）：把 secret key 作为 Bearer token，并把项目 ID（即 public key）放进 `langfuse-project-id` 请求头。OTLP 摄取端点使用的就是这一形态：

```bash
curl -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  https://cloud.langfuse.com/api/public/projects
```

2. **HTTP Basic Auth**（API Reference 标注的通用形态）：username 填 public key，password 填 secret key。

使用组织级 API key 时，只需 Bearer token（不传 `langfuse-project-id`，或按 Organization API 的路径约定访问）：

```bash
curl -H "Authorization: Bearer sk-lf-..." \
  https://cloud.langfuse.com/api/public/projects/{projectId}/apiKeys
```

> ⚠️ 不要在任何文档、issue、聊天里粘贴真实的 `sk-lf-` 密钥。本文所有示例中的 `sk-lf-...` 都是占位符。

### 2.3 项目级 key 的五种权限范围

创建项目 API key 时可在 **Permissions** 中选择预设集合，官方原则是"给每个集成只配它完成任务所需的最小权限"：

| 权限范围 | 访问能力 | 典型用途 |
|---|---|---|
| Full access（默认） | 项目内全部读写权限 | 需要管理 API key、成员、项目设置的管理脚本 |
| Developer | 调试 trace、构建 dataset 并从 SDK 运行实验 | 本地或云端编码环境（配合 Langfuse 开发应用） |
| Viewer | 项目数据只读 | 报表、导出、基于 Public API 的仪表盘 |
| Application | 发送 trace、获取 prompt 与 skill | 部署后的应用（SDK 或 OpenTelemetry 埋点） |
| Scores ingestion | 只能提交 score | Web 应用里的用户反馈上报 |

密钥与权限体系的全貌如图 12-2 所示。

**图 12-2：密钥与权限体系**

```mermaid
flowchart TD
    ORG["组织<br/>角色：Owner / Admin / Member / Viewer / None / AI Gateway"]
    OK["组织级 API key<br/>sk-lf-..."]
    ALLP["组织内全部项目<br/>+ Organization API 与 SCIM"]
    P1["项目 A"]
    P2["项目 B"]
    PK["项目级 API key<br/>pk-lf-... / sk-lf-..."]
    PR1["Full access：全部读写"]
    PR2["Developer：调试 trace、构建 dataset、跑实验"]
    PR3["Viewer：只读"]
    PR4["Application：发 trace、取 prompt 与 skill"]
    PR5["Scores ingestion：仅提交 score"]
    EXP["可选过期时间<br/>30 / 60 / 90 天 / 1 年 / 自定义"]

    ORG -->|"组织 Owner 创建"| OK
    OK --> ALLP
    ALLP --> P1
    ALLP --> P2
    P1 -->|"Owner / Admin 创建"| PK
    PK --> PR1
    PK --> PR2
    PK --> PR3
    PK --> PR4
    PK --> PR5
    PK --> EXP
```

> 🖼️ 静态图：[PNG](diagrams/12-02-keys-and-permissions.png) ｜ [SVG](diagrams/12-02-keys-and-permissions.svg)



看图注意：组织级 key 作用于整个组织，SDK、Public API 和 MCP server 在该组织的**每个项目**里都能用它，因此不要把它发给应用或第三方；应用与智能体一律用项目级 key，并优先选择 Developer / Viewer / Application 这类窄权限。

### 2.4 Cloud 上的限额

Langfuse Cloud 按**组织**划分资源桶（bucket），组织内所有项目与 key 共享同一桶的配额；触发限流返回 HTTP `429`，并带 `Retry-After` 响应头（以秒为单位，请以它为准做退避）。请求与响应体上限 5 MB；trace 删除接口每次 DELETE 最多 1,000 个 trace ID。

| 资源桶 | 适用端点 | Hobby | Core | Pro / Enterprise |
|---|---|---|---|---|
| Tracing（摄取） | `/ingestion`、`/otel` 批量摄取 | 1,000 req/min | 4,000 req/min | 20,000 req/min |
| Trace 数据删除 | 删除 trace/observation/score 的端点 | 50 req/day | 200 req/day | 1,000 req/day |
| Prompts | 拉取 prompt 的 GET API | 无限制 | 无限制 | 无限制 |
| Metrics API v2 | `GET /api/public/v2/metrics` | 100 req/day | 100 req/hour | 500 req/hour |
| Datasets | dataset 与 experiment 相关 API | 100 req/min | 200 req/min | 1,000 req/min |
| General API | 其余全部 Public API（含 Observations API v2） | 30 req/min | 100 req/min | 1,000 req/min |

两点容易踩的细节：**MCP server 的请求与 General API 共享同一个桶**（`/api/public/mcp` 的认证请求计入 General API 限额）；窗口是固定的——桶内第一个请求开启窗口，后续请求不延长它，小时/天限额不是滚动窗口也不对齐 UTC 整点。Enterprise 计划可联系支持申请自定义限额。自托管实例没有强制的速率限制，上限取决于基础设施容量与负载均衡配置。

## 3. Public API 端点地图（现行端点）

本节只列**现行**端点；v3 时代被废弃的读取端点见第 4 节。所有路径都相对于 `/api/public`，下文省略该前缀。

### 3.1 写入类

| 端点 | 用途 | 关键要求 |
|---|---|---|
| `POST /otel/v1/traces` | OpenTelemetry trace 摄取（OTLP/HTTP），**trace 与 observation 的唯一支持写入路径** | 头 `Authorization: Bearer <secret key>`、`langfuse-project-id: <public key>`、`x-langfuse-ingestion-version: 4`（当前 SDK 自动携带） |
| `POST /scores`（数组） | 创建 score；`DELETE /scores/{scoreId}` 删除 | 当前 API 接受 **score 数组**（单条也要包成数组）；HTTP 202 表示已受理异步处理 |
| `POST /v2/prompts`、`PATCH /v2/prompts/{name}/versions/{version}` | 创建 prompt、管理 prompt 版本 | label、chat/text 变体等字段见 API Reference |
| `GET/POST /v2/datasets`、`GET/POST /dataset-items`、`DELETE /dataset-items/{id}` | dataset 与 dataset item 管理 | 注意 dataset item 与 experiment 的关系（第 8 章） |
| `POST /media`、`GET/PATCH /media/{mediaId}` | 多模态媒体上传与元数据 | 见官方媒体文档 |
| `GET/POST /models`、`GET/PUT/DELETE /models/{id}` | 项目级模型定义（价格表） | 组织级对应 `/organizations/models` |
| `GET/POST /v2/evaluators`、`PATCH/DELETE /v2/evaluators/{evaluatorId}` | LLM-as-a-judge evaluator 管理 | 另有 `/v2/evaluators/{id}/versions` |
| `GET/POST /v2/evaluation-rules` 及单条路由 | 评估规则（evaluator 的触发规则） | — |
| `GET/POST/PATCH /score-configs` | score 配置（类型定义） | — |
| `/annotation-queues` 系列与 `/annotation-queues/{id}/items` | 标注队列管理 | — |
| `GET/POST /comments` | 评论 | — |
| `GET/PUT /llm-connections`、`DELETE /llm-connections/{id}` | 项目级 LLM 连接（供 evaluator 使用） | — |
| `GET/POST /skills` 等系列 | Skill 管理（自托管需 Langfuse v4.73.0+）：上传/获取 Agent Skill 及其版本 | CLI 的 `langfuse skills` 命令封装了它 |
| `GET/PUT /integrations/blob-storage`（+ 单条路由） | 配置 Blob Storage 导出集成 | `exportFieldGroups` 必须含 `core` |
| `POST /feedback` | 产品反馈（MCP 的 `submitFeedback` 同源） | — |
| `DELETE /traces/{traceId}`、`DELETE /traces` | 删除 trace 数据 | 每次 DELETE 最多 1,000 个 trace ID |
| `GET /health` | 健康检查（CLI 的 `--api-version auto` 借助它探测服务端版本） | — |

### 3.2 读取类

| 端点 | 用途 | 分页与要点 |
|---|---|---|
| `GET /v2/observations` | 行级 observation 数据（span、generation、event、agent、tool 等） | cursor 分页，`limit` 默认 50、最大 1,000；固定参数 + `filter` JSON 条件数组；`fields` 字段组选择；始终带 `fromStartTime` / `toStartTime` 限定时间窗 |
| `GET /v2/metrics` | 聚合分析（成本、token、延迟、量） | `query` 参数为 JSON：`view`、`metrics`、`dimensions`、`filters`、`timeDimension`、`fromTimestamp`、`toTimestamp`、`orderBy`、`config.row_limit` |
| `GET /v3/scores` | score 读取（v3） | cursor 分页默认 50、最大 100；`fields=details,subject,annotation`；`traceId`/`sessionId`/`experimentId` 三者互斥，`observationId` 必须伴随 `traceId` |
| `GET /experiments` | 列出实验运行与摘要 | **必须**带 `fromStartTime`；可按 `datasetId`、`name` 过滤 |
| `GET /experiment-items` | 实验项（输入、输出、期望输出、分数） | **必须**带 `fromStartTime`；`fields=io,scores` |
| `GET /v2/prompts`、`GET /v2/prompts/{promptName}` | prompt 列表与版本元数据 | 拉取 prompt 内容建议走 SDK 的 `get_prompt` / `prompt.get`（有缓存与回退） |
| `GET /v2/datasets`、`GET /v2/datasets/{datasetName}` | dataset 元数据 | 旧版 `GET /datasets`、`GET /datasets/{name}` 已被 v2 取代 |

**Observations API v2 的字段组**（`fields` 参数，缺省返回 `core,basic`）：`core`（必含：id、traceId、startTime、endTime、projectId、parentObservationId、type）、`basic`、`time`、`io`、`metadata`、`model`、`usage`、`prompt`、`metrics`、`trace_context`。未请求的字段组在响应里**缺省**而不是 `null`（例外：`modelId`、`inputPrice`、`outputPrice`、`totalPrice` 恒在响应中，只是未请求 `model` 组时为 `null`）；`inputPrice`/`outputPrice`/`totalPrice` 以字符串返回以保留精度；I/O 一律返回原始字符串，需要时自行解析 JSON。`expandMetadata` 可指定不截断（默认 200 字符）的 metadata 键。

**逻辑根 observation**：`isRootObservation=true` 匹配"无物理父级或被 SDK 标记为应用根"的 observation；`parentObservationId` 查询物理父子关系。应用根可能同时有非空 `parentObservationId`。想要应用入口时用前者，想遍历物理树时用后者。注意该过滤器假设每条 trace 恰有一个导出的应用根。

**过滤条件组合规则**：`filter` 数组内的所有条件以 **AND** 连接，不支持嵌套分组，也不支持跨列 OR；同列多值用单个条件的 `any of` / `none of` / `all of`；跨列 OR 只能发多个请求自行合并。`filter` 里的条件会**覆盖**同字段的固定查询参数（例如 `startTime` 条件会覆盖 `fromStartTime`/`toStartTime`）。条件结构为 `{"type","column","operator","value"}`（metadata 条件多一个 `"key"`），类型含 `string`、`stringOptions`、`arrayOptions`、`number`、`datetime`、`boolean`、`stringObject`、`numberObject`、`null`；`number` 的值必须是 JSON 数字（`0.5` 而不是 `"0.5"`）；`input`/`output` 只接受 `string` 类型的 `=` 或 `matches`，且 `contains` 等子串算子必须与一个 `=`/`matches` 条件同时出现，否则 400。非法组合一律 HTTP 400 拒绝，而不是静默忽略。

```bash
# 名字不含 "healthcheck" 的 observation（filter-bar 表达式的 API 等价物）
curl -G \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  "https://cloud.langfuse.com/api/public/v2/observations" \
  --data-urlencode 'fromStartTime=2025-12-15T00:00:00Z' \
  --data-urlencode 'toStartTime=2025-12-16T00:00:00Z' \
  --data-urlencode 'filter=[{"type":"string","column":"name","operator":"does not contain","value":"healthcheck"}]'
```

**分页统一为 cursor**：首次请求带 `limit`；响应 `meta.cursor` 存在则把它作为 `cursor` 参数传入下一页；`meta.cursor` 缺失或为 `null` 才是翻完了。注意 `limit` 只是上限——`data` 为空但 `meta.cursor` 存在时**必须**继续翻页，页长不能作为结束信号。结果固定按 `startTime` 降序。v2 没有单条 get-by-id 路由：查单条 observation 用 `id` 列的 filter 条件。

**数据新鲜度**：摄取侧只有 OTLP 端点（且带 `x-langfuse-ingestion-version: 4`，当前 SDK 自动带）写入的数据在 v2 读取端点是实时的；不带该头的旧 SDK（Python < 4.7.0 / JS < 5.4.0）或第三方 OTel exporter 的数据在 v2 端点可能延迟最多 15 分钟。其余 Public API 端点的数据可见性可能延迟约 10 分钟。正常情况下新数据在摄取后 15–30 秒内可查。

**图 12-3：Public API 端点地图（仅现行端点，路径相对 /api/public）**

```mermaid
flowchart LR
    subgraph W["写入"]
      OTEL["POST /otel/v1/traces<br/>OTLP/HTTP 摄取"]
      SCW["POST /scores<br/>DELETE /scores/{id}"]
      PRW["POST /v2/prompts<br/>PATCH .../versions/{version}"]
      DSW["/v2/datasets 与 /dataset-items"]
      OTH["models / evaluators / evaluation-rules<br/>score-configs / annotation-queues<br/>media / skills / comments"]
    end
    subgraph R["读取"]
      OBS["GET /v2/observations<br/>cursor + fields 字段组"]
      MET["GET /v2/metrics<br/>query JSON"]
      SCV3["GET /v3/scores<br/>fields=details,subject,annotation"]
      EXP["GET /experiments<br/>GET /experiment-items"]
    end
    subgraph M["管理（组织级 key）"]
      PRJ["/projects 与 /memberships"]
      SCIMR["/scim/Users 与 /scim/Groups"]
      INT["GET/PUT /integrations/blob-storage"]
    end
    KEY["API key<br/>Basic Auth 或 Bearer + langfuse-project-id"]

    KEY --> W
    KEY --> R
    KEY --> M
```

> 🖼️ 静态图：[PNG](diagrams/12-03-api-endpoint-map.png) ｜ [SVG](diagrams/12-03-api-endpoint-map.svg)



看图注意：写入类里只有 OTLP 端点是 trace/observation 的摄取通道；`POST /scores` 一直可用；管理类端点必须使用组织级 API key（本章第 11 节）。仪表盘类 REST 端点（`/unstable/dashboards` 等）仍带 `unstable` 前缀，多查询与 Markdown 组件的创建/编辑官方建议走 MCP 或 UI，REST 只管理仪表盘、布局与经典单查询组件。

## 4. 已废弃 API 与迁移对照表

Langfuse Cloud 自 2026-11-16 起**移除**了全部旧版读取端点与旧摄取路径（自托管 v4 在默认 `events_only` 写模式下同样拒绝旧摄取）。官方迁移指南（`/faq/all/deprecated-api-migration`）是逐端点映射的权威来源，下表挑最常用的端点，其余请直接查阅官方页面。

### 4.1 端点迁移对照（路径相对 /api/public）

| 已废弃 | 替代 | 备注 |
|---|---|---|
| `GET /observations`、`GET /observations/{id}` | `GET /v2/observations` | 单条查询改为 `id` 列 filter；`page` 改 `cursor`；`limit` 上限从 100 提到 1,000 |
| `GET /traces`、`GET /traces/{traceId}` | `GET /v2/observations` 按 `traceId` 分组 | 响应是 observation 行而非 trace 对象；trace 级 `totalCost` = 组内各行之和（`fields` 需含 `usage`）；无 observation 的 trace 返回一行 id 为 `t-<traceId>` 的行；trace 级 input/output 已废弃，用根 observation 的 |
| `GET /sessions`、`GET /sessions/{sessionId}` | `GET /v2/observations` 按 `sessionId` 过滤 | session = 共享 `sessionId` 的行集合；`sessionId` 是 Metrics API v2 的高基数维度 |
| `GET /metrics`、`GET /metrics/daily` | `GET /v2/metrics` | v1 的 `view: "traces"` 视图被移除：改用 `view: "observations"` + trace 级维度（`traceName`/`traceRelease`/`traceVersion`），trace 计数用 `isRootObservation = true` 过滤；`/metrics/daily` 用 `timeDimension: {"granularity":"day"}` 重建 |
| `GET /scores`、`GET /v2/scores`（含 `/{id}`） | `GET /v3/scores` | 单个类型化 `value` 字段取代 `value`/`stringValue` 并行字段；数值比较改 `valueMin`/`valueMax`；`datasetRunId` 改 `experimentId`；`userId`/`traceTags`/`filter` 参数被移除 |
| `GET /datasets/{name}/runs`、`.../runs/{runName}` | `GET /experiments`，再 `GET /experiment-items` | 按 dataset **ID**（经 `GET /v2/datasets/{datasetName}` 解析）+ `name` 查询，不再按名 |
| `GET /dataset-run-items` | `GET /experiment-items` | 两端点均**必须**带 `fromStartTime` |
| `POST /dataset-run-items` | 实验运行器 SDK（Python/JS/TS 首选），或 `POST /otel/v1/traces` + 实验 OTel 属性 | SDK v5/v6 的运行器通过 OTel 属性记录实验 |
| `DELETE /datasets/{name}/runs/{runName}` | 无直接等价：列出 experiment items 收集 trace ID，再 `DELETE /traces` | 删 trace 会连带删 observation 与 score，语义不完全等价 |
| trace/observation 事件发往 `POST /ingestion`，以及 `POST /traces`、`POST /spans`、`PATCH /spans`、`POST /generations`、`PATCH /generations`、`POST /events` | `POST /otel/v1/traces`（OTLP/HTTP） | Cloud 已于 2026-11-16 移除；自托管 v4 默认 `events_only` 写模式下不可用 |

**重要例外**：旧 SDK（Python v4 / JS v5）发往 `POST /ingestion` 的 `score-create` 事件**没有废弃**，v4 切换后仍然接受；Python SDK v5 / JS SDK v6 的 score 写入改走 `POST /scores`。所以"score 助手不用急着升级，trace 摄取必须立刻迁移"。

> ⚠️ 官方迁移页在正文中用 "(Sunset as of Nov 16, 2026)" 标注各端点的移除日期；截至本文核对时，官方文档页未系统记录 `Deprecation` / `Sunset` **响应头**的语义，编写迁移脚本时不要依赖响应头，直接以官方迁移指南为准。

### 4.2 SDK 方法迁移对照（Python v4 / JS v5 为基准；v5 / v6 已移除废弃方法）

| 领域 | Python | JS/TS |
|---|---|---|
| Observations 读取 | `api.legacy.observations_v1.get_many/.get` → `api.observations.get_many` | `api.legacy.observationsV1.getMany/.get`、`fetchObservation` → `api.observations.getMany` |
| Traces 读取 | `api.trace.list/.get` → `api.observations.get_many`（v5 中 `api.trace` 仅剩 `delete`/`delete_multiple`） | `api.trace.list/.get`、`fetchTraces`/`fetchTrace` → `api.observations.getMany` |
| Sessions 读取 | `api.sessions.list/.get` → `api.observations.get_many` 后按 `session_id` 分组 | `api.sessions.list/.get`、`fetchSessions` → `api.observations.getMany` |
| Metrics | `api.legacy.metrics_v1.metrics(query=...)` → `api.metrics.metrics(query=...)` | `api.legacy.metricsV1.metrics({query})` → `api.metrics.metrics({query})` |
| Scores 读取 | v4：`api.scores.get_many`（v2 读）→ `api.scores_v3.get_many_v3`；v5：`api.scores.get_many`（读 v3） | v5：`api.scores.getMany`（v2 读）→ `api.scoresV3.getManyV3`；v6：`api.scores.getMany`（读 v3） |
| Score 写入 | `api.legacy.score_v1.*` → `api.scores.create`（数组）与 `api.scores.delete`；`create_score()` 助手不变 | `api.legacy.scoreV1.*` → `api.scores.create` / `api.scores.delete` |
| Dataset run 读取 | `api.dataset_run_items.list`、`api.datasets.get_runs/.get_run`、`get_dataset_runs` → `api.experiments.list` / `api.experiments.list_items` | 同名驼峰方法 → `api.experiments.list` / `api.experiments.listItems` |
| Experiment 删除 | 无专用 API：`api.experiments.list_items` 收集 trace ID 后 `api.trace.delete_multiple(trace_ids=...)`（每批 ≤ 1,000） | `api.experiments.listItems` → `api.trace.deleteMultiple({ traceIds })` |

实验读取需要 Python SDK ≥ 4.13.1 / JS SDK ≥ 5.10.0；Scores v3 需要 Python ≥ 4.8.1 / JS ≥ 5.5.0。Python SDK v5 与 JS SDK v6 **不再有 `api.legacy` 命名空间**，升级 SDK 时必须同时替换这些方法（升级本身也要求服务端 ≥ v4.59.0）。

## 5. 通过 SDK 查询数据（`api.*` 命名空间）

Python 与 JS/TS SDK 都内置了一个由 OpenAPI 规范自动生成的 `api` 命名空间，把 Public API 包装成强类型方法，方法名与 REST 资源一一对应，可在编辑器里用 Intellisense 探索。异步调用在 Python 里走 `langfuse.async_api.*`。

在 Python SDK v5 / JS SDK v6（本文基线）中：

- `api.observations`：Observations API v2（`get_many` / `getMany`）；
- `api.metrics`：Metrics API v2（`metrics`）；
- `api.scores`：包含全部 score 端点——`api.scores.get_many` / `api.scores.getMany` 读 Scores API v3，另有 `create` 与 `delete`；
- `api.experiments`：实验读取（`list` / `list_items`，JS/TS 为 `list` / `listItems`）；
- 不存在 `api.legacy`；`api.scores_v3` / `api.scoresV3` 也已移除。

安装与初始化（读取用的鉴权与埋点相同，凭据来自环境变量）：

```bash
pip install langfuse        # Python SDK v5，需 Python 3.11+
npm install @langfuse/client  # JS/TS SDK v6，需 Node.js 22+
```

### 5.1 Python 示例

```python
from langfuse import get_client

langfuse = get_client()  # 凭据来自环境变量

# 取一条 trace 的行级 observation（Observations API v2）
observations = langfuse.api.observations.get_many(
    trace_id="abcdef1234",
    type="GENERATION",
    limit=100,
    fields="core,basic,usage",
)

# 聚合查询（Metrics API v2）：按模型统计总成本
query = """
{
  "view": "observations",
  "metrics": [{"measure": "totalCost", "aggregation": "sum"}],
  "dimensions": [{"field": "providedModelName"}],
  "filters": [],
  "fromTimestamp": "2025-05-01T00:00:00Z",
  "toTimestamp": "2025-05-13T00:00:00Z"
}
"""
metrics = langfuse.api.metrics.metrics(query=query)

# Scores API v3 读取
scores = langfuse.api.scores.get_many(id="ScoreId")

# session 没有专用端点：按 sessionId 过滤 observation 再在客户端分组
import json

session_observations = langfuse.api.observations.get_many(
    filter=json.dumps([
        {"type": "string", "column": "sessionId", "operator": "=", "value": "chat-session-42"},
    ]),
    fields="core,basic,io",
    limit=50,
)

# dataset 与实验相关的命名空间
# langfuse.api.datasets.* / langfuse.api.dataset_items.* / langfuse.api.experiments.*
```

### 5.2 JS/TS 示例

```ts
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

// 行级 observation（Observations API v2）
const observations = await langfuse.api.observations.getMany({
  traceId: "abcdef1234",
  type: "GENERATION",
  limit: 100,
  fields: "core,basic,usage",
});

// 聚合查询（Metrics API v2）
const query = {
  view: "observations",
  metrics: [{ measure: "totalCost", aggregation: "sum" }],
  dimensions: [{ field: "providedModelName" }],
  filters: [],
  fromTimestamp: "2025-05-01T00:00:00Z",
  toTimestamp: "2025-05-13T00:00:00Z",
};
const metrics = await langfuse.api.metrics.metrics({ query: JSON.stringify(query) });

// Scores API v3 读取
const scoresV3 = await langfuse.api.scores.getMany();

// session：按 sessionId 过滤 observation 后客户端分组
const sessionObservations = await langfuse.api.observations.getMany({
  filter: JSON.stringify([
    { type: "string", column: "sessionId", operator: "=", value: "chat-session-42" },
  ]),
  fields: "core,basic,io",
  limit: 50,
});

// dataset 与实验相关的命名空间
// langfuse.api.datasets.* / langfuse.api.datasetItems.* / langfuse.api.experiments.*
```

### 5.3 何时用 SDK、何时用别的通道

- **拉取 prompt 内容**：不要用 `api.prompts` 低层方法，用 `langfuse.get_prompt(...)`（Python）/ `langfuse.prompt.get(...)`（JS/TS），它带客户端缓存、自动重试与版本回退；
- **大规模全量导出**（如全部 trace 用于微调或入仓）：用 Blob Storage 定时导出（第 10 节），不要用 API 翻页硬拉；
- **手工过滤导出**：用 UI 的表格导出；
- **只做一次性检查**：用 CLI（下一节）最快。

> 💡 `GET /api/public/traces/{traceId}` 与 `GET /api/public/sessions/{sessionId}` 已废弃。导出单条 trace/session 的替代：UI 里 trace 详情页 **Download JSON**（`trace-<traceId>.json`，含 trace、observations 与 scores）、session 详情页的下载按钮（`session-<sessionId>.json`），或按上面的方式用 Observations API v2 拉取。

## 6. CLI：`@langfuse/cli`

CLI 把整个 Langfuse API 包装成终端命令，由 OpenAPI 规范生成，专为编码智能体与重度命令行用户设计。官方明确两点：

- **官方 npm 包是 `@langfuse/cli`**，安装后的可执行文件名是 `langfuse`。此前发布过的 npm 包 `langfuse-cli` 与它是同一个包，会同步维护到下一个大版本，官方建议从现在起改用 `@langfuse/cli`；
- **PyPI 上的 `langfuse-cli` 是第三方工具**，仓库已归档、安装的命令叫 `lf`、命令集不同、Langfuse 不维护它。不要 `pip install langfuse-cli`。

从旧 npm 包迁移：

```bash
npm uninstall --global langfuse-cli
npm install --global @langfuse/cli
# 之后仍用 langfuse 命令运行
```

### 6.1 安装与运行

```bash
# 直接运行（无需安装）
npx @langfuse/cli api <resource> <action>
# 通过 bun
bunx --bun @langfuse/cli api <resource> <action>

# 或全局安装后运行
npm i -g @langfuse/cli
langfuse api <resource> <action>
langfuse --env .env api <resource> <action>
```

也可以直接让编码智能体代劳：在提示里写 `please install @langfuse/cli`。

### 6.2 环境变量与鉴权

CLI 使用与 SDK 相同的项目 API key 对（Project settings → API Keys 创建），没有单独的 `login` 步骤。key 绑定单个项目，操作多个项目就换用对应项目的 key 对。

```bash
export LANGFUSE_PUBLIC_KEY="pk-lf-..."
export LANGFUSE_SECRET_KEY="sk-lf-..."

# 区域基址。默认 https://cloud.langfuse.com（EU）
# US: https://us.cloud.langfuse.com  日本: https://jp.cloud.langfuse.com
# HIPAA: https://hipaa.cloud.langfuse.com  自托管: 你的部署 URL
export LANGFUSE_BASE_URL="https://cloud.langfuse.com"
```

补充规则（来自 CLI 仓库文档）：

- `LANGFUSE_HOST` 也可作为基址变量；`LANGFUSE_BASE_URL` 与 `LANGFUSE_HOST` 同时存在时**前者优先**；
- CLI **不会自动读取 `.env` 文件**，要用 `langfuse --env .env ...` 显式加载；`--env` 的值优先于同名 shell 变量；
- 也可完全用命令行旗标内联：`langfuse --host https://us.cloud.langfuse.com --public-key pk-lf-... --secret-key sk-lf-... api prompts list`；
- 旗标优先级最高。

### 6.3 命令发现

CLI 自带多级帮助与机器可读的 schema，智能体不需要预先"背"命令：

```bash
langfuse api help                  # 列出全部资源
langfuse api prompts help          # prompts 资源的全部动作（等价：langfuse api help prompts）
langfuse api prompts create help   # create 动作的参数
langfuse api schema --json         # 机器可读的全量 schema
```

### 6.4 常用命令示例

```bash
# 列 observations（默认端点即 Observations API v2）
langfuse api observations list --limit 10
langfuse api observations list --trace-id <trace-id>
langfuse api observations list --limit 100 --all --max-items 5000   # 自动翻完所有页
langfuse api observations list --limit 5 --json                     # JSON 输出便于管道处理
langfuse api observations list --limit 5 --curl                     # 只打印等价 curl，不发送

# 查 metrics：先发现该资源的动作与参数
langfuse api metrics help
# GET /v2/metrics 的 query 是 URL 查询参数（JSON 字符串），等价 curl 形式：
curl -G \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  --data-urlencode 'query={"view":"observations","metrics":[{"measure":"totalCost","aggregation":"sum"}],"dimensions":[{"field":"providedModelName"}],"filters":[],"fromTimestamp":"2025-05-01T00:00:00Z","toTimestamp":"2025-05-13T00:00:00Z"}' \
  "https://cloud.langfuse.com/api/public/v2/metrics"

# 列 prompts / 取 prompt
langfuse api prompts list
langfuse api prompts get my-prompt
langfuse api prompts create --type text --name my-prompt --prompt 'Hello {{name}}'
langfuse api prompts create --type chat --name support \
  --prompt '{"role":"system","content":"be nice"}' \
  --prompt '{"role":"user","content":"{{question}}"}'

# 列 datasets 与 items
langfuse api datasets list
langfuse api dataset-items list --dataset-name my-dataset

# 列与创建 scores
langfuse api scores list --limit 20
langfuse api scores create --body-json \
  '[{"traceId":"TRACE_ID","name":"quality","value":0.9,"dataType":"NUMERIC"}]'
langfuse api scores create --body-file scores.json
```

score 创建注意：当前 API 接受**数组**（单条也包数组）；给 observation 打分时在每个对象里加 `"observationId":"OBSERVATION_ID"`；BOOLEAN 的值用数字 0/1，CATEGORICAL 用字符串；score 创建只支持 `--body-json` / `--body-file`（没有逐字段旗标）；HTTP 202 表示已受理异步处理，HTTP 207 表示部分成功，要看响应里的 accepted/rejected 计数，**不要**整批重试。

### 6.5 版本适配与退出码

自托管服务端版本落后时，CLI 可切换到与旧服务端兼容的 API 快照（仅自托管支持 v3 快照；Cloud 只有 v4+）：

```bash
# 固定快照版本
langfuse --host http://localhost:3000 --api-version 3 api traces list
langfuse --host http://localhost:3000 --api-version 3.150.0 api traces list

# 自动探测服务端版本（经 /api/public/health）
langfuse --api-version auto api prompts list
```

CLI 的失败退出码是机器可读的，智能体无需解析 stderr 即可判断失败原因：

| 退出码 | 含义 |
|---|---|
| 0 | 成功 |
| 1 | 未预期的内部错误 |
| 2 | 命令或参数错误（usage），未发请求 |
| 3 | 配置或凭据缺失/无效，未发请求 |
| 4 | 网络、DNS、TLS 或超时失败 |
| 5 | API 返回非成功 HTTP 状态（响应仍会打印） |
| 6 | 本地文件或内置契约错误 |
| 7 | API 响应无效或不一致 |

CLI 还内置 Skill 管理（`langfuse skills install|push|update`）与 `langfuse get-skill`（从 GitHub 拉取最新 Langfuse skill 全文，可直接注入智能体上下文），详见第 8 节。

> 💡 文档中提到的迁移原则：`@langfuse/cli` 至少用 **v1.1.0** 以上，才能覆盖 v4 新端点。

## 7. Langfuse MCP server：项目数据的读写通道

Langfuse MCP server（[MCP](https://modelcontextprotocol.io) 协议）让 AI 智能体直接对 Langfuse 项目做读写：配置并运行评估（evaluator、evaluation rule）、管理 score、dataset 与 experiment、管理标注队列、读取与创建 prompt、查询 observation 与 metrics。官方说明其工具近一半与评估相关。默认**读写工具都开放**；若只要只读，可在 MCP 客户端配置 allowlist 限制写操作。工具的权威清单（含输入 schema 与请求示例）在 MCP Reference：<https://mcp.reference.langfuse.com>。

**与 Docs MCP server 的区别**：这是需要 Langfuse API key、操作你项目数据的服务；而 Docs MCP server（`https://langfuse.com/api/mcp`）是公开、免登录的纯文档服务，提供 `searchLangfuseDocs`、`getLangfuseDocsPage`、`getLangfuseOverview` 等工具，底层的文档搜索也可直接作为 REST 端点使用（`https://langfuse.com/api/search-docs`）。两者可以同时接入，官方建议配合 Agent Skill 一起使用效果最好。

### 7.1 接入参数

服务为无状态（stateless）架构，各区域端点如下，传输一律是 `streamableHttp`，鉴权是 `Authorization: Bearer <secret key>`：

| 部署 | 端点 |
|---|---|
| Cloud EU | `https://cloud.langfuse.com/api/public/mcp` |
| Cloud US | `https://us.cloud.langfuse.com/api/public/mcp` |
| Cloud 日本 | `https://jp.cloud.langfuse.com/api/public/mcp` |
| Cloud HIPAA | `https://hipaa.cloud.langfuse.com/api/public/mcp` |
| 自托管 | `https://your-domain.com/api/public/mcp`（本地开发可用 `http://localhost:3000/api/public/mcp`） |

鉴权用项目 API key 的 secret key；用组织 API key 的 secret key 则可跨组织内所有项目工作。

### 7.2 客户端配置示例

**Claude Code**：

```bash
claude mcp add --transport http langfuse https://cloud.langfuse.com/api/public/mcp \
    --header "Authorization: Bearer {your-secret-key}"
```

**Codex**（`~/.codex/config.toml`）：

```toml
[mcp_servers.langfuse]
url = "https://cloud.langfuse.com/api/public/mcp"
http_headers = { "Authorization" = "Bearer {your-secret-key}" }
```

**Cursor**（`mcp.json`）：

```json
{
  "mcp": {
    "servers": {
      "langfuse": {
        "url": "https://cloud.langfuse.com/api/public/mcp",
        "headers": {
          "Authorization": "Bearer {your-secret-key}"
        }
      }
    }
  }
}
```

其他客户端按 `streamableHttp` + Bearer 头接入；不支持该传输的客户端可用 `npx mcp-remote <url>` 作为本地代理（这个用法官方是在 Docs MCP 的文档页里演示的，机制通用）。接入后让客户端"list all prompts in the project"验证——它应调用 `listPrompts` 工具返回 prompt 列表。

### 7.3 内置 Skills

MCP server 通过 [MCP Skills 扩展](https://modelcontextprotocol.io/extensions/skills/overview)（`io.modelcontextprotocol/skills`）捆绑了官方 Agent Skill（`langfuse`）与迁移 skill（`migrate-to-langfuse`）。支持 MCP skills 的客户端（Claude Code 2.1.331+）接入后自动发现并加载；自托管部署会提供与其 Langfuse 版本匹配的 skill。客户端不支持 MCP skills 时，按第 8 节从 GitHub 手动安装。

### 7.4 典型用法一：创建与维护仪表盘

MCP 是官方推荐的仪表盘自动化通道（REST 只管理仪表盘、布局与经典单查询组件；**多查询公式组件与 Markdown 组件**要用 MCP 或 UI 创建/编辑）。推荐流程：

1. 让智能体先调用 `getDashboardWidgetGuide`，取回当前组件定义 schema、可执行示例与限制（包括 breakdown 不支持时如何用多条过滤序列对比少数总体）；
2. 发现项目里的字段与实际取值，在目标时间范围内验证查询；
3. 用 `saveDashboardWidget` 保存每个图表或 Markdown 组件，用 `addDashboardPlacement` 放置到仪表盘；
4. 读回验证；编辑时取当前组件定义并把它当前的 `revision` 作为 `expectedRevision` 传入完整定义；
5. `renderWidget` 可预览未保存的定义或已有组件；支持 MCP Apps 的客户端可内联渲染图表；旧的首页 tab 卡片可用 `convertDashboardPlacement` 转换。

MCP 的组件写入全部使用当前定义格式。当 observation 命名、metadata 或埋点变化时，也可以让智能体按名字维护已有仪表盘的过滤器与公式。

### 7.5 典型用法二：observation 过滤

MCP 的 observation 工具与 v2 API 的语义一致：`listObservations` 接受可选布尔参数 `isRootObservation`（`true` 匹配逻辑根）；`getObservationFilterValues` 支持把 `isRootObservation` 作为取值列，便于与其他过滤器组合；`isRootObservation` 包含在默认返回字段里。

### 7.6 自托管注意事项

反向代理部署下，以及 Halo 的 worker 通过内部 Docker/Kubernetes 主机名调用 MCP 时，必须保留公共 `Host` 头，或设置环境变量 `LANGFUSE_MCP_ALLOWED_HOSTS` 为逗号分隔的额外主机名/origin 列表，否则 MCP 端点返回 `403`。

## 8. Agent Skill：给编码智能体装上 Langfuse 最佳实践

Agent Skill 遵循开放的 [Agent Skills 标准](https://github.com/anthropics/skills)，适用于 Claude Code、Cursor、Windsurf 等兼容智能体。官方结论很直接：**装了 skill 的编码智能体产出显著更好**，因为 skill 把 Langfuse 的最佳实践（什么样的 trace 是好 trace、如何迁移 prompt、如何用 CLI）注入了智能体的工作习惯。

skill 是一个自包含目录：入口 `SKILL.md` 描述通用规则与文档用法，`references/` 下按工作流存放参考文档（如 `cli.md`、`instrumentation.md`、`prompt-migration.md`）。加载采用渐进式披露（progressive disclosure）：frontmatter 常驻上下文让智能体知道何时相关，完整指令与参考文档按需加载，控制上下文占用。

### 8.1 安装方式

```bash
# 方式一：直接对编码智能体说
"Install the Langfuse Agent Skill from github.com/langfuse/skills."

# 方式二：经 Langfuse MCP server 自动捆绑（需客户端支持 MCP skills）
# 见第 7.3 节

# 方式三：Cursor 插件（内置该 skill）
# https://cursor.com/marketplace/langfuse

# 方式四：npm skills CLI
npx skills add langfuse/skills --skill "langfuse"
# 指定某个智能体
npx skills add langfuse/skills --skill "langfuse" --agent "<agent-id>"
```

也可手动克隆仓库并把 `skills/langfuse` 目录符号链接到智能体的 skills 目录。CLI 里对应的辅助命令是 `langfuse get-skill`（打印最新 skill 全文）与 `langfuse skills install <name>`（从 Langfuse 项目安装 Skill Management 里的 skill）。

### 8.2 它教会智能体做什么

安装后可以直接把任务说成人话，例如官方示例：

- "Show me the last 10 traces with a score below 0.5"（拉最近 10 条低于 0.5 分的 trace）；
- "Create a dataset called 'edge-cases' and add these 3 items to it"（建 dataset 并加 3 个 item）；
- "Migrate the system prompt in src/agent.ts to Langfuse prompt management"（把硬编码 prompt 迁移进 Langfuse）。

三个官方 agentic-access 页面（observability、evaluation、prompt-management）给出了一致的按能力选型：

| 智能体能力 | 推荐访问方式 |
|---|---|
| 能装工具、能执行 shell 命令 | Agent Skill + CLI |
| 不能装工具、不能执行 shell | Langfuse MCP server（含捆绑 skills） |
| 跑在脚本或 CI/CD 流水线里 | 直接用 CLI 或调 Public API |

可交给智能体的典型任务举例：在指定环境里找出报错或高延迟的 observation；跨模型与 release 对比 token/成本/延迟；列出 Issue topics 并深入其中一条；把调查结论写成 comment 或 score；找出低分 observation 加进 dataset；创建/更新 score 配置并记录分数；评审实验结果找出回归；为 observation 或整条 trace 配置 evaluator 与评估规则；创建并管理标注队列；把硬编码 prompt 迁到 Langfuse 并比较版本、改 label 上生产。

## 9. Halo：Langfuse 内置助手

Halo 是 Langfuse UI 内的助手侧栏：用自然语言探索项目数据并**经你批准**执行操作。它把与外部编码智能体相同的那套 Langfuse 项目工具（即同一个 MCP server 的工具集）带进了 UI，另外叠加文档搜索与沙箱代码执行。

| 计划 | 可用性 |
|---|---|
| Cloud（Hobby / Core / Pro / Enterprise） | 可用 |
| 自托管 | Public Beta（`>= v4.28.0`；需实例级 Langfuse AI 模型与 worker 队列消费者，见自托管配置文档） |

它能做什么（官方示例 prompt）：查数据（"Which traces had the highest latency yesterday?"）；规模化分析错误（"Fetch failed observations from the last 7 days and cluster the main errors."）；建资源（"Create a dataset from last week's failed generations."）；做监控（"Build a dashboard of error rate and p95 latency for the last 7 days."）；导航（按条件过滤并打开 traces 表）；答疑（"How do I set up an evaluator?"）。官方演示还覆盖了成本优化建议、一键建仪表盘、评估起步配置与"追查回归到过期生产 prompt 并在批准后升级版本"的完整案例。

工作机制要点：

- **审批**：改动数据或配置前暂停等待批准；"Always approve" 只在当前会话内免重复确认；Halo 受限于你当前项目里的既有权限，批准不会带来额外访问；
- **后台运行**：运行不依赖浏览器，可继续用 Langfuse 或另开对话；会话按用户与项目保存，遵循项目数据保留策略（自最后一次更新起算）；
- **隐私**：Cloud 上模型请求使用你数据区域内的 Langfuse 托管 Amazon Bedrock；自托管使用实例配置的 Langfuse AI 模型；访问范围限定当前用户与项目；
- **局限**：官方明示 Halo 可能误解问题或返回不完整结果——重要结论要人工核验，批准前要审阅拟执行的操作。

## 10. 数据导出：Blob 存储、UI、PostHog、Mixpanel 与 ClickHouse

### 10.1 导出到 Blob Storage（定时批量导出）

**可用性**：Cloud 上 Pro 需 Teams Add-on、Enterprise 可用（Hobby/Core 不可用）；自托管可用。目标存储：Amazon S3、S3 兼容存储、Google Cloud Storage、Azure Blob Storage。

| 配置项 | 取值 |
|---|---|
| 格式 | Parquet（默认）、CSV、JSON、JSONL；文本格式可 gzip（Parquet 用自身压缩） |
| 计划 | 每 20 分钟、每小时、每天或每周，每次导出一个时间窗 |
| 导出模式 | Full history（从项目最早数据起）/ From setup date / From custom date；修改会重置同步位置 |
| 字段组（observations） | 11 组：`core`（必选）、`basic`、`time`、`io`、`metadata`、`model`、`usage`、`prompt`、`metrics`、`trace_context`、`tools` |
| 字段组（scores） | 核心列恒定导出；可选 `score_metadata`、`score_provenance` |

输出目录结构（`{prefix}` 必须以 `/` 结尾）：

```text
{prefix}{project-id}/
├── observations_v2/
│   └── {timestamp}.{parquet|json|jsonl|csv}[.gz]
├── scores/
│   └── {timestamp}.{parquet|json|jsonl|csv}[.gz]
└── manifests/
    └── {timestamp}.json
```

消费侧的关键约定：

- **manifest 是"本次导出完成"的唯一信号**：Langfuse 在全部数据文件上传成功后才写 `manifests/{timestamp}.json`；上传失败不写 manifest，重跑后覆盖同名对象。消费端读 `files[]` 里的对象 key 逐一拉取（不要自行列目录、不要猜文件名），并**按 ID 去重**——相邻导出窗口共享一个包含式边界，同一条记录可能出现在两个文件里；对 Parquet 文件 `files[].rowCount` 为 `null`，需要行数就读文件元数据；
- 触发管道：订阅对象创建事件并过滤到 `{prefix}{project-id}/manifests/` 前缀（S3 Event Notifications / EventBridge、GCS Pub/Sub `OBJECT_FINALIZE`、Azure Event Grid、MinIO 与 Backblaze B2 的事件通知）；无事件能力的供应商就轮询 manifest 前缀并记录检查点；事件可能重复投递，处理必须幂等；
- Parquet 文件**不含** `input_price`、`output_price`、`total_price`，成本请用 `cost_details` 与 `total_cost`；自托管 ClickHouse < 25.11 时升级 ClickHouse 或改用文本格式（Parquet 输出不完整时可能不报错）；
- bucket 凭据最小权限：只需**写对象**（`s3:PutObject` 等），推荐再给 `s3:AbortMultipartUpload` 与 `s3:DeleteObject`；Langfuse 从不列目录也不读取 bucket，无需读权限；GCS 还要求 `storage.objects.delete`（重试覆盖需要）；Azure 用账号密钥（全账号权限，建议专用存储账户）；保存前用 **Validate** 按钮验证凭据；
- **IAM Role 认证**（Enterprise / 自托管 EE）：`PUT /integrations/blob-storage` 时 `authType` 设 `ROLE_ARN` 并给 `roleArn`；自托管还需操作员设置 `LANGFUSE_CROSS_ACCOUNT_ROLE_ARN`；
- 也可全程经 API 配置：`GET /api/public/integrations/blob-storage`、`PUT /api/public/integrations/blob-storage`（`exportFieldGroups` 必须含 `core`，省略则保持现状）。

> ⚠️ 旧版导出源（`traces/` + `observations/` 两文件、消费端 join）已废弃：Cloud 上遗留导出于 2026-11-16 自动切到增强源；自托管 v4 在默认 `events_only` 写模式后旧源停止产数。新消费端请直接处理 `observations_v2/`（每行 observation 自带 trace 上下文）与 `scores/`。

### 10.2 从 UI 导出

大多数表格支持批量导出：**表格上 applied 的过滤器会应用于导出**；前端自定义列配置不影响导出（列永远全量导出）；格式为 CSV 或 JSON。导出任务在 Project Settings → Experiments 之外的 Exports 页面跟踪，完成后可下载。需要权限：`batchExports:create` / `batchExports:read`（项目 Member 即可）。

单条 trace / session 的导出见第 5.3 节的 Download JSON。

### 10.3 导出到 PostHog / Mixpanel / ClickHouse

- **PostHog**：项目设置里配置 PostHog Hostname 与 API key。Langfuse **每小时**批量推送聚合事件与指标：每个 observation 一条 `langfuse observation` 事件、每个 score 一条 `langfuse score` 事件；身份匹配上 `user_id` 对 `$distinct_id`，可选把 PostHog session id 写进 trace metadata `trace.metadata.$posthog_session_id` 以对齐会话；PostHog 侧用 AI Metrics 模板快速建仪表盘。v4 数据模型下事件 schema 来自"Enriched observations"导出源。
- **Mixpanel**：同为每小时批量推送，事件名 `[Langfuse] Observation` 与 `[Langfuse] Score`，`user_id` 映射 `distinct_id` / `$user_id`。
- **ClickHouse（数据仓库）**：官方推荐链路是 **Blob Storage 导出（Parquet）→ ClickPipes → ClickHouse Cloud**：为 `observations_v2/*` 与 `scores/*` 两个子目录各建一个 ClickPipe（两者 schema 不同），开启持续摄取；用 `ReplacingMergeTree` 以 `updated_at` 为版本列去重，查询用 `FINAL` 或 `argMax()`；观测导出保持 `time` 字段组开启以便携带 `updated_at`。完整 setup 见 ClickHouse 官方 import 指南。

**图 12-4：数据导出路径**

```mermaid
flowchart LR
    LF["Langfuse 项目"]
    UIE["UI 表格导出<br/>CSV / JSON（人工触发）"]
    BLOB["Blob Storage 导出<br/>S3 / GCS / Azure<br/>observations_v2/ scores/ manifests/"]
    PH["PostHog<br/>langfuse observation / langfuse score 事件<br/>每小时批量"]
    MP["Mixpanel<br/>Langfuse Observation / Score 事件<br/>每小时批量"]
    EV["对象创建事件<br/>EventBridge / Pub-Sub / Event Grid"]
    PIPE["自建消费管道<br/>读 manifest，按 ID 去重"]
    CH["ClickHouse Cloud<br/>ClickPipes 持续摄取"]
    DWH["数据仓库 / BI"]

    LF --> UIE
    LF -->|"定时导出"| BLOB
    LF -->|"每小时"| PH
    LF -->|"每小时"| MP
    BLOB --> EV
    EV --> PIPE
    PIPE --> DWH
    BLOB -->|"Parquet"| CH
```

> 🖼️ 静态图：[PNG](diagrams/12-04-data-export-paths.png) ｜ [SVG](diagrams/12-04-data-export-paths.svg)



看图注意：PostHog / Mixpanel 是 Langfuse 主动推送的托管集成，不需要你写管道；Blob Storage 是唯一适合全量、可持续、可回放的路径，ClickHouse 的 ClickPipes 是它上面的一层托管搬运工；UI 导出只适合人工小批量。

## 11. 管理自动化：RBAC 角色、SCIM 与 Organization API、审计日志

### 11.1 RBAC：用户角色决定"谁能在 UI 与 API 里做什么"

角色体系建立在 Users / Organizations / Projects / Roles 之上。组织级角色：`Owner`（全部权限）、`Admin`（编辑项目设置、授予他人访问）、`Member`（查看全部指标、创建 score，不能配置项目）、`Viewer`（只读，多数配置隐藏）、`None`（组织层无默认访问，配合项目级角色使用）、`AI Gateway`（仅组织级：可调用 AI Gateway、管理自己的网关 key，无项目访问）。每个 scope 的格式是 `resource:action`（read / CUD）。

与本章直接相关的几个最低角色：

| 你想让用户能… | 最低角色 |
|---|---|
| 查看 trace、仪表盘、prompt、dataset、evaluator | 项目 `Viewer` |
| 从 UI 导出数据 | `Member`（`batchExports:create`） |
| 配置 Blob Storage 导出 | `Admin`（`integrations:CRUD`） |
| 创建 score、dataset、prompt、evaluator | `Member` |
| 创建/删除项目 API key、LLM 连接、集成 | `Admin`（`apiKeys:CUD` 等） |
| 删除 trace / 删除项目 | 删 trace：`Admin`（`traces:delete`）；删项目：`Owner` |
| 创建组织 API key、删组织、管账单 | 组织 `Owner`（`organization:CRUD_apiKeys` 等） |
| 调用 AI Gateway、自建网关 key | 组织 `AI Gateway` 或 `Member`（`gateway:invoke`） |

用户的**项目有效角色**：优先取项目级角色（Enterprise / Pro Teams Add-on / 自托管 EE 功能），否则继承组织角色；项目级 `None` 表示"不覆盖组织角色"。用户所属 Group 的角色只会**叠加**权限、不会削减。`API Keys` 不与用户绑定（见第 2 节）。

### 11.2 SCIM 与 Organization API

**可用性**：Cloud 需 Enterprise（或 Pro + Teams Add-on 的部分能力）；自托管为 Enterprise Edition。两类能力共用组织级 API key（Bearer 认证）：

- **Organization Management 端点**：`POST /api/public/projects`、`PUT/DELETE /api/public/projects/{projectId}`、`GET/POST /api/public/projects/{projectId}/apiKeys`、`DELETE /api/public/projects/{projectId}/apiKeys/{apiKeyId}`、`GET/PUT /api/public/organizations/memberships`、`PUT/DELETE /api/public/projects/{projectId}/memberships`——用于自动化"建项目、发 key、管成员"的平台化流程；
- **SCIM 2.0 端点**（base URI `/api/public/scim`）：`GET /ServiceProviderConfig`、`GET /ResourceTypes`、`GET /Schemas`、`GET/POST /Users`、`GET/PUT/PATCH/DELETE /Users/{id}`，以及 `GET/POST /Groups`、`GET/PUT/PATCH/DELETE /Groups/{id}`。用户创建默认进组织并赋 `NONE` 角色（除非带 `roles` 属性）；`roles` 大小写敏感、只取第一个值；授予/移除 `OWNER` 需全权限组织 key，且最后一个 Owner 不能被降级；SCIM 只设组织角色，项目级角色用 memberships 端点；SCIM 不设密码（配 SSO 登录，自托管需配置 `AUTH_<PROVIDER>_ALLOW_ACCOUNT_LINKING` 做账号关联）；IdP 推送 `/Groups` 时只同步组与成员，组授予什么角色仍在 Langfuse UI 里由 Owner/Admin 指派。

自托管如需跨组织管理整个实例（建组织等），另有 Instance Management API（详见第 11 章）。

### 11.3 审计日志

**可用性**：Cloud Enterprise；自托管 Enterprise Edition。审计日志记录**谁**（USER 或 API_KEY）、**何时**、在**哪个**组织/项目、做了**什么**（create/update/delete 等，更新操作捕获完整 before/after JSON 状态），可在 UI 查看（需 `auditLogs:read`，通常 Owner/Admin）并从 UI 导出。

对 API 使用者尤其重要的是**读访问审计**（read-access logging，默认关闭；组织设置开启，HIPAA 区域恒开）：

- 开启后，用户或 API key 通过受覆盖的视图、API 路由与 MCP 工具**读取** trace、observation、score、session、experiment 时都会留下访问事件（含请求参数截断到 2 KB、返回行数、返回行的 id，列表事件最多记 10,000 个 id；写访问事件先于返回数据落库，失败则读请求本身报错）；
- **覆盖面**：UI 的 trace/observation 详情与各表格；Public API 的 `GET /api/public/v2/observations`、`GET /api/public/v3/scores`、`GET /api/public/experiments`、`GET /api/public/experiment-items`；MCP 的 `getObservation`、`getScore`、`listObservations`、`listScores`、`listExperiments`、`listExperimentItems`；
- **不记录**：聚合类（count、filter options、metrics 与仪表盘，含 Metrics API 与 MCP 工具 `queryMetrics`）、prompt、dataset、comment、media、定时 blob 导出、公开 trace 的匿名查看；
- 自托管实例级开关 `LANGFUSE_AUDIT_LOG_ACCESS_EVENTS`（`org` 默认 / `enforced` / `disabled`），需 Enterprise/Government 许可证（`LANGFUSE_EE_LICENSE_KEY`）且版本 ≥ v4.82.0；反代后要设 `LANGFUSE_TRUSTED_PROXY_COUNT` 否则 UI 访问事件没有客户端 IP；自托管可直接查询 ClickHouse 的 `audit_logs` 表取得 IP、user agent、request id 等完整字段。

## 12. 用智能体操作 Langfuse 的推荐工作流

官方在 agentic-access 文档与指南《Headless Langfuse from your coding agent》里推崇的核心闭环是：**让编码智能体埋点之后，自己拉取 trace 自检，再自己建数据集跑评估**。一条可复用的端到端流程：

1. **准备通道**：给智能体装 Agent Skill（能跑 shell 就用 Skill + CLI；不能就用 MCP server），并在其环境里配好 `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` / `LANGFUSE_BASE_URL`。给智能体的 key 建议用 **Developer** 权限范围，而不是 Full access；
2. **埋点**：让智能体按 skill 里的 instrumentation 参考接入 SDK 或 OTel，然后触发一次真实请求；
3. **自检**：直接对智能体说"拉取刚才那条 trace 的 observations，检查嵌套结构、input/output、token 与成本是否齐全"。智能体经 `langfuse api observations list --trace-id <trace-id> --json`（或 MCP 的 `listObservations`）取回数据并自查——比人切到 UI 快一个数量级；
4. **迭代**：把发现的坏模式（缺 metadata、prompt 硬编码、无版本号）交回智能体修代码，重复第 2–3 步直到 trace 合格；
5. **沉淀**：让智能体把失败样例加进 dataset（"Create a dataset from last week's failed generations"）、配置 evaluator 或评估规则、把调查结论写成 score / comment；
6. **守门**：把实验与评估接到 CI/CD（见第 8 章），用 CLI 或 API 在流水线里拉取实验分数做门禁。

脚本与 CI/CD 场景不用智能体，直接用 CLI 或 Public API；批量、定时的全量导出交给 Blob Storage。这三条路径的分工就是第 1 节那张图的实际用法。

> 💡 官方明确建议：智能体在写 Langfuse 相关代码前，先读 `docs/observability/best-practices`（"What does a good trace look like?"），并对端点与参数对照 OpenAPI 规范核验，而不是照抄示例。

## 13. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 给每个集成/智能体单独发 key，并选最小权限范围（Developer / Viewer / Application / Scores ingestion） | key 权限创建后不可改，最小权限把误操作与泄露面降到最低 | RBAC 文档 API key permissions |
| 2 | 为长期集成设置 key 过期时间，并定期按 Last used 清理 | 过期 key 自动失效；Last used 列可识别可安全删除的 key | read-only-api-keys FAQ |
| 3 | 丢 key 不要找，直接新建 + 切换 + 删除旧 key | secret 只显示一次且只存哈希，删除立即生效 | lost-secret-key FAQ |
| 4 | 应用运行时用 Application/Developer 类窄权限 key；管理脚本才用 Full access | 组织级 key 在组织内所有项目都有效，绝不发给应用 | RBAC 文档 |
| 5 | 读取请求一律带 `fromStartTime`/`toStartTime` 有界时间窗，并跟随 `meta.cursor` 翻页到消失 | 无界查询慢且有遗漏风险；`data` 为空也可能还有下一页 | Observations API v2 文档 |
| 6 | 需要哪些列就用 `fields` 指定字段组 | 未请求的字段组不返回，减少传输与解析成本 | Observations API v2 / Scores v3 文档 |
| 7 | 聚合统计用 Metrics API v2，不要拉原始行自己算 | 官方明确建议聚合走 Metrics API | Public API 文档 |
| 8 | 跨列 OR 拆成多个请求合并；同列多值用 `any of`/`none of` | `filter` 条件间只有 AND，不支持嵌套与跨列 OR | public-api-filter-combination FAQ |
| 9 | 收到 429 按 `Retry-After` 退避；MCP 调用计入 General API 限额 | Cloud 限额按组织共享桶，MCP 与 General API 同桶 | api-limits FAQ |
| 10 | 消费 Blob 导出以 manifest 为完成信号、按 ID 去重、处理必须幂等 | 相邻窗口共享包含式边界，事件可能重复投递 | Blob Storage 导出文档 |
| 11 | 新导出一律选 Enriched observations（`observations_v2/`） | 旧 `traces/`+`observations/` 源已废弃并在 Cloud 移除 | Blob Storage 导出文档 |
| 12 | 全仓导出/入仓用 Blob Storage；一次性分析才翻 API 分页 | API 分页不适合大规模全量拉取 | Public API / query-via-sdk 文档 |
| 13 | 智能体首选 Skill + CLI；无 shell 能力才用 MCP；CI/CD 用 CLI 或 API | 官方 agentic-access 选型表 | agentic-access 三页 |
| 14 | 给智能体的 key 单独建、窄权限、可过期 | 智能体会执行写操作，权限要可控可撤销 | RBAC + Halo 审批模型 |
| 15 | 自托管反代调用 MCP 时保留 `Host` 头或配置 `LANGFUSE_MCP_ALLOWED_HOSTS` | 否则 MCP 端点返回 403 | MCP server 文档 |
| 16 | 大规模查询前用 `--curl` 预览 CLI 请求、用 `--json` 便于脚本解析 | 机器可读输出与 dry-run 减少误操作 | CLI 仓库文档 |

## 14. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| API 返回 404，路径是对的 | 调用了已废弃的 v1/v2 读取端点（Cloud 2026-11-16 起移除）；或自托管仍是 v3 而 SDK 默认资源调 v2 端点 | 按第 4 节对照表迁移到 `v2/observations` / `v3/scores` / `v2/metrics` / experiments；自托管 v3 用 `api.legacy.*` 资源 |
| v2 端点查不到刚写入的数据 | 旧 SDK（Python < 4.7.0 / JS < 5.4.0）或 OTel exporter 未带 `x-langfuse-ingestion-version: 4`，数据最多延迟 15 分钟 | 升级 SDK 或给 OTel exporter 加该头；其余非 OTLP 端点本身可能延迟约 10 分钟 |
| 请求报 429 | 触发 Cloud 组织级资源桶限额（注意 MCP 与 General API 同桶） | 按 `Retry-After` 头退避重试；必要时升级计划或申请自定义限额 |
| CLI 报错退出码 3 | 凭据或基址缺失/无效；或 `.env` 没被加载（CLI 不自动读 `.env`） | `--env .env` 显式加载，或 export 三个变量；注意 `LANGFUSE_BASE_URL` 优先于 `LANGFUSE_HOST` |
| CLI 报错退出码 5 | API 返回非 2xx（响应已打印） | 看打印出的响应体定位（401 鉴权、403 权限、400 参数、429 限流） |
| MCP 返回 403 | 反代未保留公共 `Host` 头（自托管） | 保留 `Host` 头或设置 `LANGFUSE_MCP_ALLOWED_HOSTS` |
| score 创建返回 207 | 批量部分成功 | 检查响应中的 accepted/rejected 计数与错误，只重试被拒部分，不要整批重发 |
| 翻页提前结束 | 把"某页 data 为空/不满"当成了结束信号 | 以 `meta.cursor` 是否存在为准；空页也可能还有后续 |
| `filter` 条件返回 400 | number 值用了字符串；`input`/`output` 单独用子串算子；非法条件组合 | number 传 JSON 数字；子串算子必须与 `=`/`matches` 同现；跨列 OR 拆多个请求 |
| Scores v3 结果与 v2 不一致 | v2 会静默丢弃 trace 已删的 score，v3 返回全部匹配行；`fromTimestamp` 改为包含、`toTimestamp` 排除 | 按 v3 语义重新校准断言与去重逻辑 |
| v3 SDK 按 id 查 observation 返回 404 | v4 数据模型为 `t-<traceId>` 合成行，v3 SDK 默认查旧表查不到 | 传 `useEventsTable=true`，或迁移到 Python SDK ≥ 4.7.0 / JS SDK ≥ 5.4.0 |
| `isRootObservation=true` 少数了 trace | 该过滤器假设每条 trace 恰有一个导出的应用根；根在别的服务里的 trace 不匹配 | 需要完整 trace 计数时按 `traceId` 分组统计 |
| 组织 API key 调不通 Organization API | 用了项目 key；或 key 非 Owner 创建/无全权限 | 改用组织级 API key（`organization:CRUD_apiKeys`）；授 OWNER 角色需全权限 key |
| Blob 导出文件有了但下游没处理 | 只盯数据文件，忽略 manifest 完成信号 | 订阅 `manifests/` 前缀的对象事件，读 `files[].key` 处理并按 ID 去重 |

## 参考来源

- [API & Data Platform Overview](https://langfuse.com/docs/api-and-data-platform/overview)
- [Public API](https://langfuse.com/docs/api-and-data-platform/features/public-api)
- [Langfuse CLI](https://langfuse.com/docs/api-and-data-platform/features/cli)
- [Langfuse CLI（GitHub 仓库文档）](https://github.com/langfuse/langfuse-cli)
- [Langfuse MCP server](https://langfuse.com/docs/api-and-data-platform/features/mcp-server)
- [Query via SDKs](https://langfuse.com/docs/api-and-data-platform/features/query-via-sdk)
- [Agent Skill](https://langfuse.com/docs/api-and-data-platform/features/agent-skill)
- [Halo](https://langfuse.com/docs/api-and-data-platform/features/halo)
- [Export to blob storage](https://langfuse.com/docs/api-and-data-platform/features/export-to-blob-storage)
- [Export Data from UI](https://langfuse.com/docs/api-and-data-platform/features/export-from-ui)
- [Langfuse docs MCP server](https://langfuse.com/docs/docs-mcp)
- [Agentic access to observability](https://langfuse.com/docs/observability/features/agentic-access)
- [Agentic access to evaluation](https://langfuse.com/docs/evaluation/more/agentic-access)
- [Agentic Prompt Management](https://langfuse.com/docs/prompt-management/features/agentic-access)
- [Role-Based Access Controls in Langfuse](https://langfuse.com/docs/administration/rbac)
- [SCIM & Organization-Key Scoped API Routes](https://langfuse.com/docs/administration/scim-and-org-api)
- [Audit Logs](https://langfuse.com/docs/administration/audit-logs)
- [Migration of deprecated APIs](https://langfuse.com/faq/all/deprecated-api-migration)
- [What are the limits to the Langfuse API?](https://langfuse.com/faq/all/api-limits)
- [How are multiple filters combined in the Langfuse API?](https://langfuse.com/faq/all/public-api-filter-combination)
- [Can I create read-only or scoped API keys?](https://langfuse.com/faq/all/read-only-api-keys)
- [Where are my Langfuse API keys?](https://langfuse.com/faq/all/where-are-langfuse-api-keys)
- [I lost my Langfuse secret key. Can I retrieve it?](https://langfuse.com/faq/all/lost-secret-key)
- [How do I export a single trace or session?](https://langfuse.com/faq/all/export-single-trace-or-session)
- [Where can I find the API reference for self-hosted Langfuse?](https://langfuse.com/faq/all/self-hosting-api-reference)
- [Why do observation lookups with the v3 SDK return 404?](https://langfuse.com/faq/all/v3-sdk-observation-lookup-404)
- [Versions & Compatibility](https://langfuse.com/docs/compatibility)
- [Langfuse v4 release note](https://langfuse.com/docs/v4)
- [Langfuse API Reference（index.md）](https://api.reference.langfuse.com/)
- [PostHog Integration](https://langfuse.com/integrations/analytics/posthog)
- [Mixpanel Integration](https://langfuse.com/integrations/analytics/mixpanel)
- [ClickHouse Data Warehouse](https://langfuse.com/integrations/clickhouse/data-warehouse)
- [MCP Reference](https://mcp.reference.langfuse.com/)
- [Langfuse Skills（GitHub）](https://github.com/langfuse/skills)
- [Skill Management Overview](https://langfuse.com/docs/skill-management/overview)
