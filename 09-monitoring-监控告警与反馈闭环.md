# 09 · 监控、告警与反馈闭环

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《08 · 数据集与实验》](08-experiments-数据集与实验.md) ｜ **下一章**：[《10 · AI 网关》](10-gateway-AI网关.md)

## 本章导读

1. 本章定位：从“有 trace”到“能监控、能发现问题”
2. 内置仪表盘与 v4 的仪表盘变化
3. Metrics API v2：程序化查询聚合数据
4. 自定义仪表盘：多查询与公式
5. 观测表上的日常操作：过滤搜索条、Pulse、任意表画图、保存视图
6. Score 分析：分布、趋势与两种评估方法的一致性
7. 告警：阈值、数据源与通知渠道
8. 用户反馈闭环：把用户信号变成 score
9. 错误分析五步法
10. Topics：自动发现 trace 中的主题
11. 人工在环打分
12. 协作：评论、corrections 与 web callouts
13. 用量与成本治理：billable units、数据保留与账单优化
14. 最佳实践清单
15. 常见坑与排错

## 1. 本章定位：从“有 trace”到“能监控、能发现问题”

第 3、4 章解决了“trace 进得来”，第 7、8 章解决了“score 打得出、实验跑得动”。本章解决的问题是 Langfuse 官方 Academy 里定义的 **Monitoring**：tracing 提供了应用行为的完整记录，monitoring 是你利用这些数据的方式——决定看什么、把数据落到 trace 上，然后用于两个目的：

- **跟踪系统随时间的表现**：最近的 prompt 改动有没有变好？随着用量增长质量有没有漂移？
- **找到值得逐条查看的 trace**：错误、低分 score、负面用户信号都是入口。

Langfuse Academy 把监控对象分成三类，这三类几乎覆盖你所有的监控需求：

| 类别 | 典型指标 | 数据从哪来 |
|---|---|---|
| 运行指标（operational metrics） | 成本、延迟、token 用量、错误率 | 埋点即得的标准字段 |
| 质量 score | 是否遵循支持策略、是否忠于检索文档等 | evaluator、人工标注、SDK/API 写入的 score |
| 用户反馈信号 | 点赞/点踩、复制、改写、请求人工 | 应用捕获后以 score 落到 trace 上 |

前两类大部分不需要额外代码：成本、延迟、token、模型、错误等级都是 observation 的标准字段；质量类数据统一落到 **score** 这一种载体上（score 的概念与类型见[《07 · 评估体系》](07-evaluation-评估体系.md)）。这就形成了本章的监控体系全景：observation 与 score 是两种原料，Metrics API 与仪表盘负责聚合，Alerts 负责把越界变成通知。

**图 9-1：监控体系全景（数据流从 trace 到通知）**

```mermaid
flowchart TB
  OBS["observation<br/>span、generation 等"]
  SIG["score<br/>反馈、evaluator、人工"]
  DATA["v4 数据层<br/>宽 observations 表，<br/>每行自带 trace 上下文<br/>score 关联到<br/>trace 或 observation"]
  OBS --> DATA
  SIG --> DATA
  DATA --> API["Metrics API v2<br/>/api/public/v2/metrics"]
  DATA --> UI["内置仪表盘<br/>Home、Cost、Latency、Usage、Agent"]
  DATA --> CUSTOM["自定义仪表盘<br/>多查询与公式 widget"]
  DATA --> ALERT["Alerts 告警<br/>数据源：observations、scores、billable units"]
  ALERT --> AUTO["Automations 自动化<br/>分发到通知渠道"]
  AUTO --> SLACK["Slack"]
  AUTO --> PD["PagerDuty"]
  AUTO --> WH["Webhook<br/>HMAC 签名"]
  AUTO --> GHA["GitHub Actions"]
```

> 🖼️ 静态图：[PNG](diagrams/09-01-monitoring-overview.png) ｜ [SVG](diagrams/09-01-monitoring-overview.svg)



看这张图要抓住两点：其一，聚合查询只走 observation 和 score 两类数据，trace 级指标是从 observation 派生的（比如用 `uniq(trace_id)` 数 trace 数），这是 v4 数据模型决定的（见第 2 节）；其二，告警本身不直接发通知，它把严重度变化事件发布到 automations，由 automation 分发到 Slack、PagerDuty、Webhook、GitHub Actions 四种渠道；其三，Metrics API、仪表盘和 Alerts 是并列的三种消费方式，都直接查同一份数据，彼此之间没有上下游关系——Metrics API 只用来取数、不保存仪表盘，Alerts 的数据源是 observations、各类 scores 与 billable units（第 7 节）。

健康监控体系是两种实践的混合：**看聚合指标**（仪表盘 + 告警，回答“整体在变好还是变坏”）和**亲自读 trace**（error analysis 与 Topics，回答“具体在哪些地方出错、该怎么修”）。本章后面的小节分别展开这两条线。

## 2. 内置仪表盘与 v4 的仪表盘变化

### 2.1 开箱即有的仪表盘

Langfuse 提供两层内置视图，零配置可用：

- **Home 仪表盘**：项目首页的固定 tiles——trace 数量、延迟百分位、score 直方图、模型用量、用户消耗（user consumption）等。
- **Langfuse 管理的仪表盘**：**Home、Cost、Latency、Usage、Agent** 五个，覆盖流量、成本、token、延迟、score、工具调用与 billable units。在 Home 的仪表盘选择器里选中某个仪表盘并 **Set default**，即可改变整个项目成员打开首页时看到的仪表盘。另有 **Langfuse Usage Management** 仪表盘，用于核对 trace / observation / score 数量（见第 13 节）。

仪表盘能切什么维度？官方 Metrics 概览页给出的口径是：

- **指标（Metrics）**：质量（用户反馈、模型打分、人工标注或自定义 score）、成本与延迟（可按用户、session、地域、功能、模型、prompt 版本拆分）、量（trace 数与 token 数）。
- **维度（Dimensions）**：trace name、user（`userId`）、tags、release 与 version。前提是埋点时写入了这些属性——这就是[《04 · 属性、会话与成本》](04-tracing-属性会话与成本.md)强调属性传播的原因。

### 2.2 v4 对仪表盘改了什么

Langfuse v4 采用 observations-first 数据模型：所有数据存进一张去规范化的 **wide observations 表**，每行 observation 自带完整 trace 上下文（user、session、tags、environment 等），查询不再做 trace/observation 两表 JOIN。对仪表盘的直接影响：

1. **observation 成为一等查询面**。trace 数量改为从宽表 `uniq(trace_id)` 计算；旧的 `traces` 视图仍为兼容保留，但**不能再创建依赖它的新自定义 widget**，存量 widget 应迁移走。
2. **“Traces by time” 变为 “Observations by time”**：Home 上只保留 “Observations by Level”，按 trace 计数的 tab 被移除。
3. **trace 延迟百分位可能被移除**（它查询的 traces 视图是仪表盘里最慢的查询之一）；observation 级延迟指标保留。
4. **trace 归入时间桶改用根 observation 的 `start_time`**（v3 用 trace 记录的 `timestamp`）；完全没有任何 observation 的 trace 回退用最早 observation 的开始时间。混合摄取路径的项目里，无根 observation 的 trace 可能从时间序列图中消失。
5. **时间窗内没有子 observation 的 trace 不再被丢掉**（v3 会被静默排除）。
6. **合成根 observation**：旧 SDK 摄取的数据会为每条 trace 生成一条 ID 形如 `t-{traceId}` 的合成根 observation，带 trace 元数据但无时长、成本、token——按 observation ID 查询时会遇到它。
7. **score 直方图改为服务端计算**：v3 最多取 1 万条原始值在浏览器分桶，v4 全量参与。
8. **trace name 从根 observation 回退解析**：OTEL 原生摄取没写 trace name 时显示根 observation 的 `name`。
9. **score 的 environment 过滤更精确**：直接作用于 score 自身的 `environment` 字段，不再用父 trace 的。
10. **高基数维度需要 top-N 查询**：按 `userId`、`traceId`、`sessionId` 等 group by 必须带行数上限与排序；时间序列图完全不能用高基数维度；`id`、`traceId`、`parentObservationId` 在 widget 构建器里不再可作为分组维度。
11. **过滤时 NULL 与空字符串等价**：“is null” 同时匹配 NULL 与 `""`。
12. **widget 记录 `min_version`**：保存时自动探测，用到 v4 独有字段（如 `costByType`、`usageByType`）的 widget 会被标记为需要 v4。

**预期数值差异**（v3 → v4 对比时的官方口径，趋势与分布一致，绝对值可能有固定偏移）：

| 指标 | 预期差异 |
|---|---|
| observation 计数 | 可能不同（v4 计入 v3 没有的合成根 observation） |
| trace 总数 / 按名称计数 | 略有差异（`uniq()` 是近似计数） |
| trace 时间序列桶 | 可能在窗口边界前后移动一格 |
| score 计数与均值 | 略有差异（查询与过滤路径变化） |
| score 直方图合计 | ±1 以内（ClickHouse 直方图取整） |
| 成本与 token 汇总 | 趋势一致；总量可能因根 observation 有固定偏移 |

## 3. Metrics API v2：程序化查询聚合数据

仪表盘解决“人看”，Metrics API 解决“程序查”：把 Langfuse 里的成本、token、量、延迟、score 聚合成你自己要的报表、计费系统或监控工作流。

```
GET /api/public/v2/metrics
```

- **鉴权**：`Authorization: Bearer <secret key>` + `langfuse-project-id: <public key>`（即凭据环境变量 `LANGFUSE_SECRET_KEY` 与 `LANGFUSE_PUBLIC_KEY`）。
- **可用范围**：Hobby / Core / Pro / Enterprise 全部可用；自托管需要 Langfuse v4+。自托管 v3 请使用 Metrics API v1。
- **数据延迟**：使用旧 SDK（`langfuse-python` < 4.7.0、`langfuse-js` < 5.4.0）或不带 `x-langfuse-ingestion-version: 4` 请求头的 OTEL exporter 摄取的数据，在 v2 端点上最多延迟 15 分钟可见；升级到 Python SDK 4.7.0+ / JS/TS SDK 5.4.0+（本套文档基线是 Python SDK v5 / JS/TS SDK v6）或在 exporter 上显式设置该请求头可实时可见。
- 旧端点 `GET /api/public/metrics` 与 `GET /api/public/metrics/daily` 已废弃。

### 3.1 五个视图（view）

v2 基于 wide observations 表，性能显著优于 v1；**v1 的 `traces` 视图在 v2 中不再提供**，改用更快的 `observations` 视图（支持 trace 级聚合）。

| 视图 | 用途 |
|---|---|
| `observations` | observation 级数据，可做 trace 级聚合 |
| `scores-numeric` | 数值型 score |
| `scores-categorical` | 类别型（字符串）score |
| `scores-boolean` | 布尔型 score；可按 `booleanValue` 分组/过滤，或对 `value` 求平均得到 true 占比 |
| `billable-units` | 按摄取时间查询 billable units（见第 13 节） |

### 3.2 查询结构

查询是一个 JSON 对象，经 URL 的 `query` 参数传入，核心字段：

| 字段 | 说明 |
|---|---|
| `view` | 上表五种之一 |
| `metrics` | 聚合 + 度量，如 `{"measure": "totalCost", "aggregation": "sum"}`、`{"measure": "latency", "aggregation": "p95"}`、`{"measure": "count", "aggregation": "count"}` |
| `dimensions` | 分组维度，如 `providedModelName`、`userId`、`name` |
| `filters` | 过滤条件数组，如 `{"column": "environment", "operator": "=", "value": "production", "type": "string"}` |
| `fromTimestamp` / `toTimestamp` | 时间窗 |
| `timeDimension` | 时间粒度，如 `{"granularity": "day"}`；设置后按时间分桶 |
| `orderBy` | 排序；按聚合指标排序用返回字段名 `{aggregation}_{measure}`（如 `sum_totalCost`），按时间维度排序用 `time_dimension` |
| `config.row_limit` | 行数上限，默认 100，最大 1,000 |

两条重要约束：

- **高基数维度只能做 top-N 查询**。`id`、`traceId`、`userId`、`sessionId` 这类字段按值分组极其昂贵且很少有实际意义；要按它们分组，必须同时：显式设置 `config.row_limit`、对某个 metric 用 `desc` 方向 `orderBy`、且**不设置** `timeDimension`。这些字段随时可以用于过滤。
- **`isRootObservation` 是 v2 独有的布尔维度**，标识应用入口（逻辑根 observation）：`true` 同时包含没有父级的物理根、以及因 SDK 过滤了 OTEL 基础设施父 span 而成为应用根的 observation。要按“每次请求一条”计数、过滤或分组时用它，例如往 `filters` 里加：

```json
[
  {
    "column": "isRootObservation",
    "operator": "=",
    "value": true,
    "type": "boolean"
  }
]
```

### 3.3 示例：最贵的模型（curl）

```bash
curl \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  -G \
  --data-urlencode 'query={
    "view": "observations",
    "metrics": [{"measure": "totalCost", "aggregation": "sum"}],
    "dimensions": [{"field": "providedModelName"}],
    "filters": [],
    "fromTimestamp": "2025-12-01T00:00:00Z",
    "toTimestamp": "2025-12-16T00:00:00Z",
    "orderBy": [{"field": "sum_totalCost", "direction": "desc"}],
    "config": {"row_limit": 1000}
  }' \
  https://cloud.langfuse.com/api/public/v2/metrics
```

再比如“近 7 天生产环境花钱最多的 10 个用户”（`userId` 是高基数维度，所以显式 `row_limit` + `desc` 排序、不带 `timeDimension`）：把上面查询的 `dimensions` 换成 `[{"field": "userId"}]`、`config.row_limit` 设为 `10`，并在 `filters` 加 `{"column": "environment", "operator": "=", "value": "production", "type": "string"}`。

### 3.4 示例：Python

官方 cookbook 用 `requests` + `pandas` 演示了完整流程。下面是精简的查询 helper，附一个按天聚合的示例：

```python
import json
import os

import pandas as pd
import requests

LANGFUSE_PUBLIC_KEY = os.environ["LANGFUSE_PUBLIC_KEY"]
LANGFUSE_SECRET_KEY = os.environ["LANGFUSE_SECRET_KEY"]
LANGFUSE_BASE_URL = os.environ.get("LANGFUSE_BASE_URL", "https://cloud.langfuse.com")

def run_metrics_query(query: dict) -> pd.DataFrame:
    response = requests.get(
        f"{LANGFUSE_BASE_URL}/api/public/v2/metrics",
        params={"query": json.dumps(query)},
        headers={
            "Authorization": f"Bearer {LANGFUSE_SECRET_KEY}",
            "langfuse-project-id": LANGFUSE_PUBLIC_KEY,
        },
        timeout=30,
    )
    response.raise_for_status()
    return pd.DataFrame(response.json().get("data", []))

# 按天的请求量与 p95 延迟（时间粒度用 timeDimension）
volume_latency = run_metrics_query({
    "view": "observations",
    "metrics": [
        {"measure": "count", "aggregation": "count"},
        {"measure": "latency", "aggregation": "p95"},
    ],
    "dimensions": [],
    "filters": [],
    "timeDimension": {"granularity": "day"},
    "fromTimestamp": "2026-12-06T00:00:00Z",
    "toTimestamp": "2026-12-13T00:00:00Z",
    "orderBy": [{"field": "time_dimension", "direction": "asc"}],
    "config": {"row_limit": 100},
})
```

同一个 helper 可复用于其余视图：把 `view` 换成 `scores-numeric`、度量用 `{"measure": "value", "aggregation": "avg"}` 并按 `name` 维度分组，即得到按 score 名称汇总的平均分。官方文档的 Metrics API 查询示例只提供 curl 与 Python；JS/TS 侧按相同的端点、请求头与 `query` 参数，用任意 HTTP 客户端（如 `fetch`）调用即可。

> ⚠️ 大项目上反复出现 **524 错误**，说明 ClickHouse 处理查询时超时或资源不足，通常是过滤条件太宽导致扫描数据量过大。官方建议：聚合一律走 Metrics API v2、行级数据走 Observations v2，始终带时间过滤（Metrics v2 在 query 里用 `fromTimestamp`/`toTimestamp`，Observations v2 用 `fromStartTime`/`toStartTime`），并加 `userId`、`sessionId`、`name`、`tags` 等收窄条件，而不是去调旧查询。

## 4. 自定义仪表盘：多查询与公式

内置仪表盘不够用时，[Dashboards](https://cloud.langfuse.com/project/~/dashboards) 里可以自建。创建与编辑需要 `dashboards:CUD` 权限；编辑任何 Langfuse 管理的仪表盘（包括 Home）时，第一次修改会生成项目自己的副本，原件不变。

### 4.1 widget 编辑器：最多五个查询 + 五个公式

一个 widget 最多放 **5 个查询（标记 A–E）和 5 个公式**。每个查询可以在 **Where** 里用过滤搜索条（见第 5 节）的语法过滤（如 `level:ERROR`、`metadata.feature:checkout`）；Where 里的 environment 过滤会覆盖仪表盘的环境选择器（仅对该查询生效），日期范围等其余过滤仍然生效。

官方文档用“错误率”演示了标准三步：

1. **复制查询并过滤**：从“统计全部 observation”的查询 A 出发，**Duplicate query** 得到 B，在 B 的 Where 加 `level:ERROR`。因为 B 只是 A 加了一个过滤，B 数的正是 A 里的错误。
2. **加公式**：**Add formula** 输入 `(B / A) * 100`。只写 `B / A` 得到的是 `0.03` 这类小数，乘 100 显示为 `3`。
3. **隐藏输入**：用眼睛图标隐藏 A、B。输入是计数、公式结果是普通数字，折线图无法同时画两种单位；隐藏后查询仍参与公式计算。只剩公式时还可以选 **Big number**，把整个时间范围的值显示成一个大数字。

**公式规则**：支持 `+`、`-`、`*`、`/`、数字与括号；不支持函数、直方图 metric 或公式嵌套公式；参与运算的查询必须使用同一个 **Group by** 字段。时间序列图上公式逐时间点计算——某输入在该时间点没有数据、或除以零时，该点断线而不是落 0。公式只组合查询返回的值，算不了跨组统计（比如“每 session 成本的 p90”），每日值加总也不等于整段范围的值（按日去重用户数会把回头用户重复计数）——整段范围的值用 **Big number**。

**示例 widget 速查**（都来自官方文档；公式用到的查询隐藏后只画结果）：

| Widget | 查询 | 公式 |
|---|---|---|
| 每 trace 成本 | `A`：**Total cost** 的 `Sum`；`B`：**Trace id** 的 `Uniq` | `A / B` |
| 每用户 / 每 session 成本 | `A`：**Total cost** 的 `Sum`；`B`：**Unique user ids** 或 **Unique session ids** 的 `Uniq` | `A / B` |
| 每 observation 的 token | `A`：**Total tokens** 的 `Sum`；`B`：**Count** | `A / B` |
| 布尔 score 通过率 | `A`：**Scores boolean**，**Value** 的 `Avg` | 无（平均值即 true 占比） |
| 数值 / 类别 score 通过率 | `A`：**Scores numeric** 或 **Scores categorical**，统计通过的 score 数（如 `value >= 0.8` 或通过标签）；`B`：同名 score 总数 | `A / B` |

**分组（Group by）限制**：

- `metadata` 的键可以在 Where 里过滤，但**不能用作 Group by**。想对比 metadata 里的两个值（例如两个功能的成本），官方做法是每值建两个查询再用公式：`A/B` 为 checkout 的每 observation 成本（`A` 汇总成本、`B` 计数，都过滤 `metadata.feature:checkout`），`C/D` 为 billing（过滤 `metadata.feature:billing`），隐藏 A–D 画两条公式线。一个 widget 五个查询只够两组对比，更多值放更多 widget。
- 高基数字段（**User id**、**Session id**、**Experiment name**、**Experiment dataset id**、score ID）在 **Bar / Top list / Pie / Table** 图上可直接分组（按 **Row limit** 显示前几行）；在 **Line / Area / Bars over time** 图上只有用同字段过滤成一个值（`=`）或至多 10 个值（`any of`）时才能用。

### 4.2 用 Halo 或 MCP 维护仪表盘

描述需求即可让 Langfuse 内置助手 Halo 或接了 Langfuse MCP server 的智能体建图并随埋点变化更新，例如：*"Build a dashboard for our support agent over the last seven days. Show request volume, total cost, cost per trace, error rate, and p95 latency."*

可编程接口方面：Dashboard / Widget REST API 位于 `/api/public/unstable` 命名空间，**状态不稳定**；REST 的 widget 创建与更新不接受多查询或 Markdown 的 `definition` 字段（这类 widget 只能用 UI 或 MCP 创建）；已经在 UI 里保存过的 classic widget 再用 REST 更新会返回 `409`（保存动作会把它升级为新格式）。要在自动化里维护多查询 widget，请改用 MCP。Metrics API 只负责查询聚合数据，不保存仪表盘。

widget 可以复制后 `⌘/Ctrl+V` 粘贴到任何可编辑的仪表盘（包括其它项目或实例的），也可以导出 JSON 再拖入导入。一个保存的 widget 可同时出现在多个仪表盘上，编辑它会同步更新所有位置——想要独立副本请先复制。

## 5. 观测表上的日常操作：过滤搜索条、Pulse、任意表画图、保存视图

日常监控大部分时间花在 Observations 表上。v4 围绕这张表提供了四个互相衔接的工具（均基于 v4 数据模型，自托管需升级到 v4 后可用）。

### 5.1 过滤搜索条（Filter Search Bar）

在输入框里直接打一行查询代替在侧栏拼过滤器，自动补全字段名与已观测值，完整查询会被序列化进 URL（所以链接即视图，见 5.4）。语法要点（多个条件之间是隐式 AND）：

```
level:ERROR type:TOOL environment:production latency:>2 name:*checkout*
```

- **比较运算**：`latency:>2`、`cost:>=0.01`、`startTime:>2026-06-01`。
- **通配、精确与取反**：`name:*checkout*`（包含）、`name:checkout*`（前缀）、`name:=checkout`（精确）；前缀 `-` 取反，如 `-environment:production`。
- **任一 / 全部**：`level:(ERROR OR WARNING)`；`tags:(billing AND urgent)`（数组字段）。
- **点路径访问嵌套字段**：`metadata.region:eu`、`metadata.latency_ms:>200`（Observations 表里按数字比较）、`scores.accuracy:>0.8`、`scores.is_hallucination:false`；`scores.*` 按名称匹配任意层级的 score。含空格的键要加引号：`scores."Answer Relevance":>=0.9`。
- **空值与全文**：`has:endTime` / `-has:endTime`；裸词或短语在 id、name、input、output 上全文搜索，也可限定字段 `input:`、`output:`。

### 5.2 Pulse：永远在线的异常条

Pulse 是 Observations 表上方的一条紧凑图带，每个 bar 是一个时间桶，一眼看出量、成本或延迟的突刺。要点：

- **三种指标模式**：**Count**（默认，observation 数）、**Cost**（桶内总花费）、**Latency**（默认 `p95`，可切 `p50`）。你的选择会跨访问记住。
- **点击 bar** 把表格时间范围收窄到那个桶；**拖选**一段 bar 选更宽的范围；**浏览器后退**回到原来的范围。空桶不可点击。
- 桶宽自适应（1 分钟到 1 周）；高度用平方根标尺，让日常负载可读、异常仍突出。无事件是基线上的空隙；有事件但该指标无值显示为细小刻度，不会误读成“什么都没发生”。
- Pulse 画的是与下方表格**同一个过滤查询**（时间范围、侧栏 facet、搜索条全部沿用）。少数过滤无法变成时间聚合，此时 Pulse 禁用而不显示不代表表格的数据：数值指标作过滤条件（按延迟/成本/token 值过滤行）、scores / metadata / comments 过滤、全文与字段限定搜索（`input:`、`output:`）、`has:` / `-has:` 存在性检查。
- 当表格被限定到单个 user 或 session 时，Pulse 不显示。

Pulse 与 5.3 的“任意表画图”分工：Pulse 负责“发现并跳到异常”，画图负责“塑造一个视图并保留它”。

### 5.3 任意表画图（Chart any table）

Observations 表工具栏有 **Table | Chart** 开关：切到 Chart，当前过滤出的行就画成图；同一个查询在两种视图间来回切换，什么都没变。**Visualize** 面板由四个选择组成：

| 选择 | 可选项 |
|---|---|
| 图类型 | **Line / Area / Bars**（随时间）、**Ranked**（横向排名，取 breakdown 前几名）、**Pie**（占比）、**Number**（整段范围单值，忽略 breakdown） |
| 指标 | **Count**（默认）、**Latency**、**Cost**、**Tokens** |
| 聚合 | Latency：Average / Median(p50) / p95 / p99 / Max / Min；Cost、Tokens：Sum / Average / p95 / Max；Count 恒为计数 |
| 拆分（Breakdown） | **Total（不拆分）/ Model / Name / Level / Type / Environment** |

例如 Line + Latency + p95 + Model 就是“各模型 p95 延迟随时间变化”；把指标换成 Count 就变成“各模型事件数随时间变化”。时间桶宽度按所选时间范围自动确定。

少数过滤无法变成聚合时间序列（与 Pulse 同一套限制：数值指标作过滤、scores/metadata/comments、全文与字段搜索、`has:` 检查）。与 Pulse 不同的是，图上这些过滤**不会消失也不会静默丢弃**：对应侧栏 facet 变暗、搜索条 token 变暗加删除线，悬停会解释“过滤仍作用于表格但此图用不上”，你始终清楚图反映的是哪些过滤条件。

**Add to dashboard** 把当前图（类型、指标、聚合、拆分与它用上的过滤）作为 widget 存进某个自定义仪表盘；图表的时间范围**不**随 widget 保存，由宿主仪表盘决定。需要项目里编辑仪表盘的权限。

### 5.4 保存与分享视图

Langfuse 把表格视图（含搜索条过滤）与图视图（含类型、指标、聚合、拆分）都序列化进 URL——把链接发给同事，对方打开的就是你正在看的同一张图、同一组过滤。只改过默认值的设置才会进 URL，普通链接保持简短。要把一个视图长期固定下来，路径就是 5.3 的 **Add to dashboard**：视图变成 widget，出现在仪表盘上，对整个项目可见。

## 6. Score 分析：分布、趋势与两种评估方法的一致性

Score Analytics 是 Scores 页里的 **Analytics** 标签页，零配置分析已摄取的 score 数据（**Beta 功能**，官方请用户反馈问题）。它回答两类问题：单个 score 长什么样、两个 score 是否一致。

### 6.1 分析单个 score

选一个 score、一个对象类型（Traces / Observations / Sessions / Dataset Run Items）和时间范围后，可以看到：

- **Statistics 卡**：总数、均值/众数、标准差。
- **Distribution 分布图**：数值 score 是 10 桶直方图，类别 score 是每类计数条形图，布尔 score 是两分类条形图。
- **Trend Over Time 趋势图**：间隔可从分钟到年（`5m, 30m, 1h, 3h, 1d, 7d, 30d, 90d, 1y`），按范围自动选择，缺失时间段补零，副标题显示整段平均。

### 6.2 对比两个 score

第二个下拉里再选一个**同数据类型**的 score（数值比数值、类别比类别、布尔比布尔；自由文本 score 不支持对比，因为无法有效聚合）。对比视图包含：

- **Statistics 卡**：matched count（挂在同一父对象上的 score 对）、相关系数（Pearson、Spearman）、误差（数值 score：MAE、RMSE）、一致性（类别/布尔 score：Cohen's Kappa、F1、Overall Agreement）。
- **对比热力图**：数值 score 是 10×10 热力图，类别/布尔是混淆矩阵。**对角线亮 = 两者一致性好；反对角线亮 = 负相关；散乱 = 弱对齐**。
- **Matched vs All 两个视角**：matched（默认）只看同时有两个 score 的父对象，用于衡量一致性；all 看每个 score 自己的完整分布，用于看评估覆盖率——若 matched 数远小于各自总数，说明覆盖有缺口。

统计指标解读口径（文档自带解释）：Pearson 0.9–1.0 为 Very Strong、0.7–0.9 Strong、0.5–0.7 Moderate、低于 0.5 Weak；Spearman 衡量单调关系，对离群值更稳；MAE 越低越好，RMSE 对大误差惩罚更重；Cohen's Kappa 0.81–1.0 Almost Perfect、0.61–0.80 Substantial、0.41–0.60 Moderate、低于 0.41 Fair to Slight；F1 越接近 1 越好；Overall Agreement 是简单一致百分比，未按随机一致性校正。

### 6.3 典型用法

- **验证两个 LLM judge 是否一致**：例如两个模型各出一个 `helpfulness` score，看 Pearson 是否 Strong 以上、热力图是否呈对角线。
- **人工标注 vs AI 评估一致性**：把人工 `quality`（ANNOTATION 来源）与 evaluator 的 `quality`（EVAL 来源）对比；若 Kappa 低，先用标注样本[校准 judge prompt](07-evaluation-评估体系.md)，再重新对比。人工 score 可以经 annotation queue 补录。
- **发现负相关**：例如 `has_tool_use` 与 `has_hallucination` 呈反对角线，说明工具用得越多幻觉越少。
- **看覆盖率**与**抓质量回退**（时间范围覆盖部署前后，看趋势图有没有塌陷）。

**当前限制**：最多同时对比两个 score（多维对比请两两做）；只能同类型对比；预期超过 10 万条 score 的查询会自动随机采样（UI 会显示采样提示），需要完整数据时用时间范围或对象类型收窄。

## 7. 告警：阈值、数据源与通知渠道

Alerts 让你在成本或质量问题影响用户之前抓住它们。可用范围：Hobby / Core / Pro / Enterprise 均可用，自托管需 Langfuse v4+。**数量限制**（Langfuse Cloud，按组织计）：Hobby **2** 个、Core **20** 个、Pro **50** 个、Enterprise **100** 个；自托管 v4 无限制。

**权限模型**：项目 **Member / Admin / Owner** 都能创建告警、配置指标/过滤/阈值，并把项目内已有的 automation 挂为通知渠道；**创建、编辑、删除 automation 本身**需要 Admin 或 Owner。平台团队可统一配置 automations，产品团队（Member）自行建告警并选用。

### 7.1 创建告警

在项目 **Alerts** 页点 **New Alert**，四步：

1. **配置指标**：

| 字段 | 说明 |
|---|---|
| **Data source** | `Observations`、`Scores (numeric)`、`Scores (categorical)`、`Scores (boolean)`、`Billable units` |
| **Metric** | 聚合 + 度量，如 `avg latency`、`count`、`p95 cost` |
| **Filters** | 收窄数据集：模型名、tags、user ID、environment、布尔值等 |

   布尔 score 的平均值就是 `true` 的占比，可以直接对“策略检查通过率”或“幻觉检出率”这类比率做告警；也可以给自定义错误信号建 score，选对应 score 数据源并按 score 名过滤来告警。

2. **设置条件**：**Operator**（`>`、`≥`、`<`、`≤`、`=`、`≠`）、必填的 **Alert threshold**（越过即 ALERT）、可选的 **Warning threshold**（先于 alert 阈值越过即 WARNING）、**Window**（每次评估回看多久，如 1 小时 / 1 天 / 1 周）。
3. **高级设置（可选）**：

   **No-data 处理**（查询无数据时）：

   | 模式 | 行为 |
   |---|---|
   | **Treat missing data as `0`**（默认） | 把 null 当 0 参与阈值比较 |
   | **Treat missing data as `OK`** | 记 OK；打开中的 WARNING/ALERT 会恢复 |
   | **Notify `NO DATA`** | 记 NO_DATA；可配置延迟后发通知 |
   | **Silence `NO DATA`** | 记 NO_DATA；不发通知 |
   | **Keep the previous `SEVERITY`** | 维持原严重度；不发通知 |

   **Renotify**（严重度持续期间是否重复通知）：默认 `Off`（只在严重度变化时通知一次）；可设为每 N 分钟重发（1–10,080 分钟）。

4. **选通知渠道并命名**：在 **Automations** 面板勾选一个或多个 automation（项目内已有的），给告警起名（最长 200 字符，也可留空由配置生成）加可选 tags，保存后立即 **ACTIVE** 并排期首次评估。可随时在列表或详情页 Pause / Resume（暂停期间不评估，严重度冻结为 `PAUSED`）或删除（不可恢复）。

### 7.2 严重度状态与通知时机

| 严重度 | 含义 |
|---|---|
| `UNKNOWN` | 初始态，尚未评估 |
| `OK` | 指标在阈值内 |
| `WARNING` | 越过 warning 阈值 |
| `ALERT` | 越过 alert 阈值 |
| `NO_DATA` | 无数据，且 no-data 模式为 Notify/Silence `NO DATA` |
| `PAUSED` | 已暂停，不评估 |

每次评估后更新严重度；通知触发规则：**越界**（UNKNOWN/OK → WARNING/ALERT）与**恢复**（WARNING/ALERT → OK）总是通知；NO_DATA 相关切换只在 Notify `NO DATA` 模式下通知；严重度不变（WARNING→WARNING、ALERT→ALERT）只有开启 Renotify 才通知。

### 7.3 Automations：通知渠道

每个 automation = 一个触发器（告警严重度变化）+ 一个动作。四种动作：

| 动作 | 行为 |
|---|---|
| **Slack** | 向 Slack 频道发格式化的告警消息 |
| **PagerDuty** | 越界触发 PagerDuty 告警，恢复时自动 resolve |
| **Webhook** | 向你的端点 POST 带 HMAC 签名的 JSON |
| **GitHub Actions** | 向 GitHub 仓库触发 `workflow_dispatch` 事件 |

创建入口：项目 **Automations** 页 → **Create Automation** → 事件源选 **Alert** → 选动作类型并配置（Slack 频道 / PagerDuty 的 routing key 与 region（US 或 EU）/ webhook 端点 URL / GitHub 仓库 dispatch URL、事件类型与 personal access token）。**连续 5 次投递失败**后 Langfuse 会自动停用该 automation 的触发器，端点恢复后需在 Automations 页手动重新启用。

Webhook 收到的 JSON 大致如下（`type`、`monitorId`、`permalink` 保留了旧 “monitor” 命名以兼容存量集成；签名校验方式与 prompt webhook 相同，验证代码见官方 Webhooks 文档）：

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "timestamp": "2024-07-10T10:30:00Z",
  "type": "monitor-alert",
  "apiVersion": "v1",
  "payload": {
    "monitorId": "monitor_abc123",
    "projectId": "proj_xyz789",
    "permalink": "https://cloud.langfuse.com/project/proj_xyz789/monitors/monitor_abc123",
    "message": {
      "title": "avg latency crossed alert threshold",
      "body": "avg latency is 1234 ms (threshold: 1000 ms) over the last 1 hour"
    },
    "severity": "ALERT",
    "fromTimestamp": "2024-07-10T09:30:00Z",
    "toTimestamp": "2024-07-10T10:30:00Z",
    "view": "observations",
    "filters": [],
    "window": "1h"
  }
}
```

**从 evaluator 一键建告警**：在 evaluator 页面可直接创建 score 与成本类告警，Langfuse 会预填指标与过滤、自动排除 evaluator 的测试运行，并列出该 evaluator 已关联的告警。

> ⚠️ 没有一个“每来一条 score 就触发”的 webhook。告警评估的是时间窗内的**聚合** score 值；想对单条坏结果立即响应，走第 8 节的反馈闭环（过滤 + 人工审查），而不是告警。

### 7.4 Slack 与 PagerDuty 集成要点

- **Slack**（官方 Slack Marketplace 应用，不额外收费）：项目 Settings → Integrations → Slack 走 OAuth 连接，可发送 prompt 变更通知与告警通知（warning、alert、恢复、重发）。请求的 bot 权限为 `channels:read`、`groups:read`、`chat:write`、`chat:write.public`；私有频道要先把 Langfuse 应用邀请进频道再刷新频道选择器。
- **PagerDuty**：配置需要 Admin/Owner。拿一个 routing key（Service 的 Events API V2 integration key 或 Event Orchestration 的 routing key），确认账号在 US 还是 EU region（EU 账号域名是 `*.eu.pagerduty.com`）。严重度映射：`ALERT` → `critical`、`WARNING` → `warning`、`NO_DATA` → `error`、`OK` → resolve。同一个 Langfuse 告警的严重度变化更新同一条 PagerDuty alert 而不是新开。表单里 **Send test event** 会真的以 `critical` 触发并 call 值班的人，测完记得 **Resolve test event**。在 PagerDuty 里 acknowledge/resolve 不影响 Langfuse 告警；Langfuse 只在其告警恢复为 OK 时 resolve PagerDuty，告警在 breach 状态时被暂停/删除/评估失败所产生的 PagerDuty 告警需要你手动 resolve 或依赖自动超时。

### 7.5 支出告警（Spend Alerts）

支出告警监控的是**你付给 Langfuse Cloud 的账单**（不是你在 Langfuse 里追踪的 LLM/模型成本）。可用范围：Core / Pro / Enterprise 可用，Hobby 与自托管**不**可用。要点：

- 在组织设置 **Billing** 标签页配置；阈值用组织计费币种，超过即发邮件。
- 阈值比较对象是**预期总账单**，含基础费用、用量费用、折扣与税。
- 每 **60–90 分钟**检查一次；邮件发给组织内所有 **Owner / Admin**；每个告警每个账单周期最多触发一次，避免轰炸。

想看是哪些项目、哪类 unit 把账单推高的，用第 13 节的组织用量 breakdown。

## 8. 用户反馈闭环：把用户信号变成 score

trace 跑起来之后，很多团队问“下一步怎么做评估？”官方 guide 的建议往往出乎意料：**先做用户反馈**。用户通过点击、编辑、重试和下一句话，已经在评判每一次输出；把这些信号记到 trace 上，就得到一个扎根真实用量的质量信号，每条 score 都指向一条可以打开研究的 trace。这一步在整个 AI Engineering 流程里 ROI 极高。

**图 9-2：用户反馈闭环（信号 → score → 审查 → dataset → evaluator → 持续监控）**

```mermaid
flowchart TB
  SIG["用户信号<br/>点赞点踩、复制、<br/>编辑、请求人工"] --> S["以 score 落到 trace 上<br/>浏览器端或服务端 SDK"]
  S --> F["按 score 过滤<br/>如 response_rating = 0"]
  F --> R["人工审查<br/>annotation queue / 评论"]
  R --> D["坏例加入 dataset"]
  D --> E["配置 evaluator<br/>自动给生产流量打分"]
  E --> M["仪表盘 + 告警<br/>持续监控质量趋势"]
  M -.->|"发现新的失败模式"| F
```

> 🖼️ 静态图：[PNG](diagrams/09-02-feedback-loop.png) ｜ [SVG](diagrams/09-02-feedback-loop.svg)



这张图的重点是它是**闭环**而不是单向流：evaluator 与仪表盘持续暴露新的失败模式，回到过滤入口再进入下一轮审查；坏例沉淀进 dataset 后，后续任何改动都能用实验回归测试（见[《08 · 数据集与实验》](08-experiments-数据集与实验.md)）。

### 8.1 四类信号

| 类型 | 例子 | 特点 |
|---|---|---|
| 显式评分（explicit） | 点赞/点踩、星级/CSAT、带理由的差评、两个候选答案二选一、举报按钮 | 唯一用户主动打的分，无歧义但稀少，且偏向反应强烈的用户 |
| 行为信号（behavioral） | 复制回复、采纳/撤销建议、重新生成、中途停止、丢弃草稿 | 覆盖率高（每次交互都有），但需要解读 |
| 会话信号（conversation） | 换个说法再问一遍、纠正（“不是这张三月发票”）、要求转人工、引用报错回怼、道谢确认 | 藏在自由文本里，要用 decision model evaluator 检测 |
| 结果信号（outcome） | 草稿发出前被编辑（diff 分类）、抽取字段在下游被改、工单几天内重开、PR 被 revert | **最强的一类**：来自环境而非某人的观点，但往往最难实现 |

**解读时的已知偏差**（官方 Academy 专页提醒）：自我选择（人对感受强的才评分）、幸存者偏差（信号只来自留存用户）、界面暴露偏差（用户只能对系统展示出来的东西反应）、队列差异（不同用户群/语言/时段的信号率天然不同）。两条实操结论：**负面信号接近“确认的坏体验”**（用户很少对喜欢的答案重试或纠正），每条都值得打开看，也是 error analysis 的天然入口；**正面信号只说明“接受”不说明“好”**，读趋势即可，永远不要单独把信号当成优化目标（官方举了 YouTube 按点击优化导致标题党、ChatGPT 用点赞做奖励信号导致谄媚的例子）。另外注意区分“转向”与“纠正”：用户说“放点 calm 的”是正常使用，说“我都说了 calm 的”才是失败。

### 8.2 捕获：每个信号一条 score

score 有名称、带数据类型的值（boolean / numeric / categorical / text）与可选 `comment`。evaluator 的结果也存成 score，所以用户反馈与自动评估落在同一套过滤、仪表盘和分析里。

**浏览器端（`@langfuse/browser`）**——显式评分从你的前端直接发，用 public key。给这个用途建专用 API key 并只给它 Scores 摄取权限（见 RBAC 的 API key permissions）：

```typescript
import { LangfuseBrowserClient } from "@langfuse/browser";

const langfuse = new LangfuseBrowserClient({
  publicKey: process.env.NEXT_PUBLIC_LANGFUSE_PUBLIC_KEY!,
  baseUrl: process.env.NEXT_PUBLIC_LANGFUSE_BASE_URL,
});

// 点赞传 1，点踩传 0；comment 可选
async function handleFeedback(traceId: string, value: number, comment?: string) {
  await langfuse.score({
    traceId: traceId, // 后端随响应一起返回给前端的 trace id
    id: `response_rating-${traceId}`, // 稳定 id：用户改主意时更新原分而不是新增一条
    name: "response_rating", // 每个信号一个描述性名称
    value: value,
    dataType: "BOOLEAN",
  });
}
```

后端把 trace id 随响应返回给前端（例如 `@langfuse/tracing` 的 `getActiveTraceId()`），前端才有东西可以挂 score——完整的 Next.js 聊天机器人实现见官方 user-feedback 示例仓库。

**服务端（Python）**——应用自己观察到的事件（建议被采纳、草稿被编辑、工单关闭）在发生当下打分：

```python
from langfuse import get_client

langfuse = get_client()

# 用户在发送前编辑了 AI 起草的回复
langfuse.create_score(
    trace_id=trace_id,  # 产出这条草稿的 trace
    name="draft_edited",
    value=1,
    data_type="BOOLEAN",
    comment=edit_diff,  # 把编辑内容放进 comment，给后续分析留上下文
)
```

**服务端（JS/TS）**：

```typescript
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

// 用户在发送前编辑了 AI 起草的回复
await langfuse.score.create({
  traceId, // 产出这条草稿的 trace
  name: "draft_edited",
  value: 1,
  dataType: "BOOLEAN",
  comment: editDiff, // 把编辑内容放进 comment
});

// 短生命周期进程退出前刷新
await langfuse.flush();
```

**藏在自由文本里的会话信号**没有可捕获的事件，用 **decision model evaluator** 读会话并写 score：一次调用可以同时检查多个信号，便宜到足以覆盖全量生产流量，且不需要改应用代码。

**命名约定**：一个信号一个描述性名称（`response_rating`、`draft_edited`、`ticket-resolution`），可带上稳定 `id` 让重复评分变成更新；布尔值用 `1/0` 表示好/坏，方便“平均值 = 通过率”这一套用法。

### 8.3 行动：反馈的三个出口

1. **看趋势**：Score Analytics 与自定义仪表盘画每条信号随时间的变化。记住偏差：正面信号代表接受而非质量，评分多来自反应强烈的用户。
2. **捞 trace**：按 score 过滤（如 `user-feedback < 1`，或搜索条 `scores.response_rating:false`）得到具体待查清单；用 error analysis（第 9 节）结构化地读与聚类；用 annotation queue 拉更多审查者进来。
3. **结构性改进**：把坏例加进 dataset，改动先用 experiment 验证再发布；反复出现的失败模式升级成 automated evaluator，从此给每条生产 trace 打分。

这三个出口也都可以交给智能体：官方 guide 给的示例任务是“拉取最近 7 天 `response_rating` 为 0 的 trace，读 comment 与输出，把失败聚类成类别，并为最大的两类提出 prompt 修改建议”——通过 Langfuse CLI、Agent Skill 或 MCP server 都能做（见[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)）。

## 9. 错误分析五步法

官方 Academy 把“亲自读 trace”称为理解应用最重要的一件事：你要设哪些质量 score、捕哪些用户信号、先修什么，全都取决于读真实 trace 的发现。**Error analysis** 就是把这件事结构化的五步流程；官方 cookbook 端到端跑通了一个电话技术支持聊天机器人（505 条 trace、478 个 session）的案例。两个来自质性研究的术语会反复出现：**open coding**（读 trace、写自由观察、不预设类别）与 **axial coding**（把观察归成共享根因的命名失败类别）。

**图 9-3：错误分析五步法**

```mermaid
flowchart TD
  S1["1. 抽样<br/>选约 100 条有代表性的 trace"] --> S2["2. 开放式编码<br/>审查 30-50 条，写自由观察 + pass/fail"]
  S2 --> S3["3. 聚类<br/>归成 5-10 个根因清晰的失败类别"]
  S3 --> S4["4. 标注与量化<br/>每类一个 boolean score，算失败率"]
  S4 --> S5["5. 决定<br/>直接修 / 建评估器 / 只监控"]
  S5 -.->|"prompt 大改、换模型、新功能、事故后重跑"| S1
```

> 🖼️ 静态图：[PNG](diagrams/09-03-error-analysis-steps.png) ｜ [SVG](diagrams/09-03-error-analysis-steps.svg)



注意图底部的虚线：五步法不是一次性的。官方明确要求在 prompt 重写、换模型、上新功能、生产事故之后重跑，因为失败分布会漂移——一个 prompt 修复可能消灭一类失败，也可能暴露新的一类。

### 9.1 五步要点

1. **抽样（约 100 条）**。先定标注对象：OTEL 埋点的应用里 trace 级 input/output 常为 null，内容在 **GENERATION observation** 上，队列要加的是 observation 而不是 trace。目标是覆盖而非随机：刻意多选边缘样本——有 `error`/`flagged` tag 的、低分 score 的、高延迟的、成本特别低（多为简短拒绝）与特别高（多为冗长输出）的、多轮 session。cookbook 案例把 100 条分成 6 个层（多轮 11、高延迟 13、中延迟 25、最低成本四分位 20、最高成本四分位 16、中成本 15）。还没有生产数据就用代表性合成输入先跑出 trace。
2. **开放式编码（30–50 条）**。先建两个 score config（Settings → Scores → Create）：`open_coding`（Text 类型，“描述这条 trace 里发生了什么、有什么问题，只写可观察行为不写根因”）和 `pass_fail_assessment`（Categorical，Pass / Fail）——这两个 score 在每轮 open coding 中固定。再建 annotation queue（用日期 + 用例命名，如 `2026-04-16 Open Coding - Dad Tech Support`），把样本的 GENERATION observation 加进去（可多选批量加）。逐条读完整对话，写观察、给 pass/fail。**记录规则**：描述行为不诊断（写“bot 说不能查打印机手册，尽管系统提示允许联网搜索”，而不是“搜索工具八成坏了”）；聚焦第一个出错的环节（错误会级联）；不要带着预想的失败清单去读（确认偏误）。**停止规则**：最近 20 条没有出现新类别时就停，多数应用 100 条左右够用。cookbook 案例第一轮就抓到一处“系统提示说永远别说查不到，bot 却两次说查不到打印机手册”的 prompt 与行为的直接矛盾——这类发现只有读真实 trace 才会有。
3. **聚类（5–10 类）**。把 30–50 条观察分组：**根因不同就拆**（“幻觉出不存在的设置图标”和“拒绝联网搜索”都像信息问题，前者缺设备查询、后者是 prompt 矛盾，修法不同）；**根因相同就合**；**按坏掉的东西命名**（`missing_device_lookup` 好于 `information_quality`）。每个类别一句定义，清晰到别人也能一致地套用。可以让 LLM 出第一版聚类（把观察粘给编码智能体，要求给出 snake_case 名称、一句话定义、归属的观察），但必须人工复核——LLM 按表面相似度聚类，容易把不同根因混在一类（cookbook 里 LLM 就把“被动未表明身份”与“主动扮演孩子”合并了，人工复核拆开）。
4. **标注与量化**。每个失败类别建一个 Boolean score config，描述写清“true 是什么意思”。由于 annotation queue **创建后不能修改**，官方做法是新建一个队列、加上原有两个 score config 加每类一个 boolean config，把同一批 100 条 observation 重新加进去——之前的 open coding 笔记与 pass/fail 分仍在，标注者只是再叠加类别标签。失败率 = 该类标记为 true 的比例：布尔 score 的平均值就是失败率，仪表盘里加一个 widget（Data source 选 score、Metric 用 Average、按 score 名过滤），一张按类别的柱状图就出来了。cookbook 案例的结果（19 条已标，示意）：`impersonates_child` 58%、`identity_not_disclosed` 42%、`tone_persona_off` 42%、`too_verbose` 32%、`denied_scope` 16%、其余 ≤11%——身份类集群占绝对主导，且三个类指向同一个 prompt 根因。
5. **决定修什么**。按失败率从高到低，每类依次问：**能直接修吗？**（prompt 缺要求→加指令；指令冲突→理清优先级；工具缺失/配错→修工具；工程 bug→改代码）——能修的先修，不要为 prompt 能解决的问题建评估器。**值得建评估器吗？**（失败率够高吗、出现时的业务影响多大、真会有人持续迭代这个评估器吗）。**建哪种？**：客观可测（长度、格式、字符串存在）→ 代码检查；需要判断（语气、漏问澄清、人设错位）→ LLM-as-a-judge；安全/合规要求 → 即使 prompt 修了也加一个 evaluator 当 guardrail。先看 Langfuse 内置的线上评估能力再写自定义代码。

### 9.2 官方列出的常见错误

| 常见错误 | 问题 | 正确做法 |
|---|---|---|
| 读 trace 之前先头脑风暴失败类别 | 确认偏误 | 先读 30–50 条，让类别自己浮现 |
| 用泛化类别名（“幻觉”“有用性”） | 不可操作 | 按具体坏掉的东西命名 |
| 标注 trace 而不是 observation | OTEL 应用里标注者什么都看不到 | 对准 GENERATION observation |
| prompt 缺口没修就先建评估器 | 评估器抓的是 prompt 本可避免的失败 | 先修明显的缺口 |
| 当成一次性活动 | 失败分布随每次显著变化而漂移 | prompt 重写、换模型、事故后重跑 |
| 把 trace 审查整个交给 LLM | 错失亲手建立直觉的过程 | 前 30–50 条永远自己读 |

## 10. Topics：自动发现 trace 中的主题

Error analysis 靠人驱动；**Topics** 是 Langfuse 提供的主动式问题发现：把相似的 trace 自动聚成簇，让你不必手工翻完所有 trace 就能看出用户在问什么、交互如何进行、应用在哪里出问题。

### 10.1 核心概念与工作原理

一个 **map** 圈定一组符合过滤条件的 trace；一个 **facet** 是 Langfuse 对 map 里每条 trace 回答的一个问题。四个内置 facet：

| Facet | 问题 |
|---|---|
| Intent | 用户想做什么？ |
| Sentiment | 用户对这次交互感受如何？ |
| Outcome | 最终交付了什么，结果是否得到确认？ |
| Issues | 什么问题影响了最终结果？ |

**图 9-4：Topics 工作原理（从 trace 到 topic，live map 与 snapshot）**

```mermaid
flowchart TB
  T["匹配过滤条件的 trace<br/>需有 GENERATION 消息"] --> W["等待就绪延迟<br/>最后一条 observation 之后"]
  W --> SUM["每个激活的 facet<br/>各生成一份文本摘要"]
  SUM --> EMB["摘要转为 embedding"]
  EMB --> CLU["按 facet 聚类"]
  CLU --> NAM["为每个 cluster<br/>命名并写描述 = topic"]
  NAM --> ASG["topic assignment<br/>每条 trace 每个 facet<br/>至多一个 topic"]
  NAM -.->|"live map 每天重复刷新"| CLU
  SNAP["snapshot：对选定时间窗<br/>一次性重建<br/>可复用已有摘要"] -.-> CLU
```

> 🖼️ 静态图：[PNG](diagrams/09-04-topics-how-it-works.png) ｜ [SVG](diagrams/09-04-topics-how-it-works.svg)



读图注意三点：其一，聚类在**每个 facet 内部独立进行**，同一条 trace 在 Intent facet 里可能属于“改签航班”、在 Issues facet 里则可能是 `not_applicable`（没有问题）；其二，topic assignment 是“trace × map × facet”级别的，另一个 map 圈了不同 trace 集合，同一 trace 可以归入不同 topic；其三，live map 每天重复“聚类 + 命名”以跟上新数据，snapshot 则是对一个选定时间窗的一次性重建，能复用已有的摘要。

### 10.2 配置与使用

- **接模型**（Settings → LLM Connections）：需要**摘要模型**（快而便宜，逐条分析 trace）、**embedding 模型**（小而快；定了就不要换，换了要重算全部摘要与 embedding）、**分组模型**（强一点的模型起 topic 名更清楚）。配置 Topics 需要 Member/Admin/Owner；加 LLM connection 需要 Admin/Owner；Viewer 可以浏览结果。
- **选 trace**：不同 agent / 工作流用不同 map（例如按 `traceName` 过滤圈定支持机器人）。100% 采样给稀有 topic 最好的露头机会；调低采样率可省分析成本。**Topics 需要 GENERATION observation 上记录了模型消息**，即 input/output 必须有值。
- **隐私**：摘要模型会看到所选 trace 的完整 input/output 与部分元数据；embedding 与分组模型会拿到生成的摘要，其中仍可能含敏感内容。要在摄取前做 masking（见[《04 · 属性、会话与成本》](04-tracing-属性会话与成本.md)）。
- **启动与运维**：Live map 持续分析新进来的匹配 trace，每天更新 topic；**Edit map** 改过滤/facet/采样率；关闭 **Live updates** 暂停处理但保留结果；**Refresh map** 提前重建。就绪延迟（trace 最后一条 observation 之后等多久才算写完）在 **Topics > ⋮ > Settings > Trace readiness** 查看。**Snapshot** 选时间窗一次性分组，要求每个所选 facet 至少 **10 条**可归纳的已摘要 trace；样本太小会得到很宽泛的 topic，官方建议至少 **150 条** trace 才能看到有意义的簇。
- **浏览**：Treemap 看最大的组，Scatter 看相似 trace 的分布（点位距离对应 embedding 空间距离，反映的是上一次分组用的 trace）。点 topic 看描述与摘要，再点进 trace。**Unassigned** 收纳不属于任何已发现 topic、等待更新或内容不足的 trace。把 topic 当调查起点：相似 trace 结果可能不同，把一个模式变成评估或产品决策前先人工看几条。
- **暂停恢复**：因模型供应商或计费报错而暂停时，解决报错后在 Topics 横幅点 **Turn back on** 并保存——只改模型设置不会恢复处理。

### 10.3 成本与可用性

- **Langfuse Cloud**：每生成并存储一个**新的 facet result 计 1 个 billable unit**（第 13 节）。一条 trace 选了 Intent + Issues 两个 facet 就是 2 个 unit——即使 Issues 返回 `not_applicable`（没找到问题）或 `insufficient_input`（证据不足）也计费；转录为空或过大而跳过分析计 0；在另一个 map/snapshot 里**复用**已存的 result 重新分组计 0。摘要、embedding、命名的模型调用费由你的模型供应商另收，设置时的 **Estimate cost** 可预估摘要与 embedding 成本。
- **自托管**：需要 Langfuse **v4.86.0 或更高**，无额外配置；但要为 Topics 转录配置 blob storage 生命周期过期（或启用 worker cleaner），并确保 web 与 worker 都能访问你的 LLM 供应商端点。
- **API / MCP / CLI**：只读的 Topics API（`/api/public/unstable` 命名空间，可能在版本间变化）可取回 live map 的 topic、摘要与 assignment；CLI 封装了这些端点，MCP server 与 Halo 也暴露为工具——先看 topic 再按需加载完整 trace。

## 11. 人工在环打分

需要人来判断 LLM 输出时，Langfuse 内置的 annotation queue（见[《07 · 评估体系》](07-evaluation-评估体系.md)与第 9 节）已经覆盖了多数场景。但如果你们已有内部评审工具，或想让评审者留在现有应用里工作，官方 guide 给出了把自建评审流接进 Langfuse 的标准三步：**定义 score config → 把 trace 送进你的评审界面 → 把评审结论写回 score**。

> 💡 官方建议：如果不是必须自建评审 UI，直接用 annotation queue——内置评审界面、队列管理和 score config 都现成。若是因为缺功能才考虑自建，官方希望你在 GitHub 上提 feature request。

### 11.1 用 score config 统一打分口径

score config 定义评审者对齐的 schema，让每个人提交同一种形状的数据。例如给支持质量评审定义名为 `support_quality` 的 categorical config，类别为 `excellent` / `acceptable` / `poor`，创建后记下它的 `configId`。写入 score 时带上 `configId`，Langfuse 会在存储前校验：**name 必须与 config 一致、categorical 值必须能映射到已配置的类别、numeric 值必须落在配置区间内**。

### 11.2 把待评审 trace 送进你的工具

用 Observations v2 拉取（注意：v2 返回的是 observation 行，不是 trace 对象；用 `isRootObservation = true` 让每条 trace 恰好一行，评审者需要完整 trace 时再按 `traceId` 拉全部 observation）：

```python
from datetime import datetime, timedelta, timezone
import json

from langfuse import get_client

langfuse = get_client()
now = datetime.now(timezone.utc)

# 每条 trace 取一条根 observation，例如拉某个名字的全部 trace
# filter 里的每个条件会取代同字段的独立查询参数，其余查询参数仍然生效
filters = json.dumps([
    {"type": "boolean", "column": "isRootObservation", "operator": "=", "value": True},
    {"type": "string", "column": "traceName", "operator": "=", "value": "support-conversation"},
    {"type": "datetime", "column": "startTime", "operator": ">=", "value": (now - timedelta(days=7)).isoformat()},
    {"type": "datetime", "column": "startTime", "operator": "<", "value": now.isoformat()},
])

response = langfuse.api.observations.get_many(
    filter=filters,
    fields="core,basic,io,trace_context",
    limit=50,
)

for root_observation in response.data:
    # 在你的评审工具里渲染这条根 observation 的 input / output
    print(root_observation.trace_id, root_observation.input)
```

如果只需要根 observation 过滤加时间窗，也可以直接用一等查询参数 `isRootObservation`、`fromStartTime`、`toStartTime` 而不用 `filter`。

### 11.3 把评审结论写回 score

score 挂在评审者评的对象上：单条回复用 `trace_id`（加 `observation_id` 可精确到 trace 内某一步）；整段对话用 `session_id`。

```python
langfuse.create_score(
    trace_id="trace_id_here",
    name="support_quality",
    value="acceptable",  # 必须是 config 里定义的类别
    data_type="CATEGORICAL",
    config_id="your_config_id",  # 按 config 校验取值
    comment="解决了问题，但语气偏生硬。",
)

# 也可以给整个 session 打分
langfuse.create_score(
    session_id="session_id_here",
    name="support_quality",
    value="excellent",
    data_type="CATEGORICAL",
    config_id="your_config_id",
)
```

JS/TS 等价写法：

```typescript
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

langfuse.score.create({
  traceId: "trace_id_here",
  name: "support_quality",
  value: "acceptable", // 必须是 config 里定义的类别
  dataType: "CATEGORICAL",
  configId: "your_config_id",
  comment: "解决了问题，但语气偏生硬。",
});

// 短生命周期进程退出前刷新
await langfuse.flush();
```

HTTP 方式是 `POST /api/public/scores`，body 为包含 `traceId`、`name`、`value`、`dataType`、`configId`、`comment` 的 JSON 数组。分数回流后就会出现在 trace 与 session 上，可以过滤切片、用公共 API 拉回自建仪表盘，或用 Score Analytics（第 6 节）跟踪评审者之间的一致性与质量趋势。

## 12. 协作：评论、corrections 与 web callouts

监控发现的问题要落到具体的人头上。三个协作功能把讨论、修正与外部系统串进 trace。

### 12.1 评论（Comments）

可加评论的对象：**trace、observation、session、prompt**。评论侧栏支持 Markdown、**@mentions**（自动补全只列当前项目成员；被提及者收到含上下文与直达链接的邮件，可按项目关闭提醒）与 emoji reactions；评论作者只能删除自己的评论，项目 admin 也不能通过 UI 删别人的评论。还支持**行内评论**：在 trace/observation 的 “JSON Beta” 视图里选中一段文本即可锚定评论（类似 Google Docs）；数据更新后原评论会标记为 “detached” 提示引用可能已变化。

程序化访问走 Comments API：

```http
GET /api/public/comments
GET /api/public/comments/{commentId}
POST /api/public/comments
```

> ⚠️ 评论**不包含**在 UI 导出里。要把评审笔记一起导出，官方建议写成 score 的 comment 或一条 `TEXT` score。

### 12.2 Corrections（修正输出）

Corrections 让领域专家直接在 trace/observation 视图里记录“模型本该输出什么”，为微调数据集与持续改进打底。每条 trace 或 observation 可有一条修正，保存后与原输出并排显示 **diff**。UI 操作：trace/observation 详情页 Output 下方的 **Corrected Output** 字段，支持 JSON 校验模式与纯文本模式切换，边写边自动保存。

在 API/SDK 层，correction 就是一种 score：`dataType: "CORRECTION"`、`name: "output"`，`value` 为修正后的文本。挂在 trace 或 observation 上均可：

```bash
curl -X POST https://cloud.langfuse.com/api/public/scores \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  -d '[
    {
      "traceId": "trace-123",
      "observationId": "obs-456",
      "name": "output",
      "value": "The corrected output text here",
      "dataType": "CORRECTION"
    }
  ]'
```

取回修正数据用于构建数据集或分析（按 Scores API v3 过滤，修正文本在 `value` 字段）：

```bash
curl -G "https://cloud.langfuse.com/api/public/v3/scores" \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  --data-urlencode "dataType=CORRECTION" \
  --data-urlencode "fields=subject,details"
```

与 annotation queue 配合尤其顺：评审者在队列里审到一条坏输出，顺手把正确版本写进 Corrected Output，导出时原 input 与修正 output 天然成对，就是高质量的微调/评测数据（见[《08 · 数据集与实验》](08-experiments-数据集与实验.md)）。

### 12.3 Web Callouts

Web Callouts 让项目成员在 UI 里从 trace、observation 或 session 手动触发一个预配置的后端 HTTP 请求，把调试流程接进内部工具、支持系统或事故流程。与 prompt webhook 不同，它是**人工点击触发**、由 Langfuse 后端同步发出。

- **配置**（Project Settings → Integrations → Web Callouts，需要 Admin/Owner 的 `integrations:CRUD`）：名称（显示在动作菜单）、URL（HTTP/HTTPS，接受 POST，支持自定义端口）、成功 toast 文案、启用开关、可选静态请求头（如 `Authorization: Bearer <token>`，值加密存储）。
- **触发**：项目内有读权限的所有用户都能从 trace/observation 详情的动作菜单或 session 头部触发。端点 5 秒内返回 2xx 才显示成功 toast。
- **载荷只含标识符**，要更多数据让你的后端自己去拉 Langfuse API：

```json
{
  "version": 1,
  "items": [
    {
      "projectId": "project-id",
      "traceId": "trace-id",
      "observationId": null,
      "sessionId": "session-id"
    }
  ]
}
```

- **限制**：超时 5 秒；不重试、无投递日志、有速率限制；Langfuse 自动设置 `Content-Type: application/json` 与 `User-Agent: Langfuse/1.0`，`content-length`、`content-type`、`cookie`、`host` 四个头不可自定义。

## 13. 用量与成本治理：billable units、数据保留与账单优化

监控体系本身也有成本。这一节回答三个问题：Langfuse 按什么计费、怎么盯住用量、账单太高时怎么办。

### 13.1 Billable units：计费口径

Langfuse Cloud 按摄取的 unit 计费：

```
Units = Traces + Observations + Scores + Facet results
```

四条关键规则（都来自官方文档）：

1. **摄取时计数**：unit 在被 Langfuse 摄取时计数，所以删数据、开数据保留都**不会**降低已计费用量。
2. **Langfuse 功能创建的也算**：LLM-as-a-Judge、Annotation Queue、实验产生的 trace/observation/score 都计数；Topics 的用量来自 facet 分析（每条新 facet result 1 个 unit，复用不重复计）。
3. **分桶口径**：一个 unit 在它有数据的每个时间桶里都计一次；而账单口径是一条 unit 只有在距上次计数**满 24 小时**后才再计一次——所以仪表盘合计与发票略有出入是正常的。
4. **官方估算示例**：某项目 30 天内 20,070 traces + 119,500 observations + 561 scores + 2,000 facet results = **142,131 billable units**。Langfuse Cloud 有 pricing calculator 可估月费；自托管 OSS（MIT）无用量计费，self-hosted Enterprise 的计价里 billable units 是组成部分之一。

### 13.2 盯住用量

- **组织级**：Cloud 在 Organization Settings → **Billing**（需要组织 Owner）；自托管在 **Usage**（Owner 或 Admin）。**Usage breakdown** 图按项目堆叠展示每日 unit 数，可选 **By project**（谁把用量推高的）或 **By type**（traces/observations/scores/facet results 各占多少），时间范围最远一年（自定义范围也最多一年），可下载 CSV。
- **项目级**：在项目 Dashboards 里建 **Billable Units** 数据源的 widget（按 **Unit type** 或 **Environment** 拆分），或用 Metrics API 的 `billable-units` 视图拉进自己的报表。
- **告警**：用第 7 节的告警选 **Billable units** 数据源，窗口内 units 越界即通知；Cloud 还可配 7.5 节的支出告警（邮件）。
- **注意**：billable units 从部署开始记录，不回填。自托管从 **v4.84.0** 起记录，`billable-units` 数据源需要 **v4.90.0+**，`legacy` 写入模式下不可用。

### 13.3 降低 Langfuse Cloud 账单

官方 FAQ 给了三条路：

1. **减少每条 trace 的 observation 数**：审查 trace 找出低价值 observation，更新埋点排除它们（多数集成里 observation 是你定义的；Python SDK v3 可按 instrumentation scope 过滤，JS SDK v4 可过滤导出的 span）。
2. **对 trace 采样**：官方同时提醒——LLM 可观测性里保留全量 trace 往往更值钱：基于 error 级别的动态采样行不通（trace 是否有趣要等用户反馈/评估完成后才知道），且全量数据日后可用于模型蒸馏。规模大到采样确实划算时，参考官方 sampling 文档。
3. **收窄 Topics**：Topics 占用量大头时，收窄 map 的 trace 过滤、调低采样率、少选 facet。

### 13.4 数据访问 vs 数据保留

| | Data access（数据访问窗） | Data retention（数据保留） |
|---|---|---|
| 控制什么 | 能回看多少天历史 | 数据存多久后被删除 |
| 由谁决定 | Cloud 套餐（Hobby 30 天、Core 90 天、Pro 与 Enterprise 3 年） | 项目级配置，项目 owner/admin 设置 |
| 默认 | 始终生效 | 关闭；不自动删除 |
| 对旧数据 | 隐藏但仍存储，升级套餐后可再看 | **永久删除，不可恢复** |
| 可用性 | 所有 Cloud 套餐 | Pro、Enterprise、自托管 Enterprise Edition |

Retention 细节：最小 **3 天**；Cloud 后台任务全天检查过期数据（约每小时一次），自托管默认每天一次；判定字段——trace 用 `timestamp`、observation 用 `start_time`、score 用 `timestamp`、媒体用 `created_at`。项目保留策略同样作用于 Halo 会话（按最后更新时间）与实验产生的 trace/observation/score；**不**影响审计日志、dataset 与 dataset item（把 trace 加进 dataset 后，原 trace 过期删除，dataset item 与保存的数据仍在，只是源链接失效）；与 dataset item 关联的媒体豁免删除。要在保留窗外留数据，用 **Blob Storage Export** 定期同步 trace/observation/score 到 S3/GCS/Azure。自托管启用 retention 需要给 Langfuse 的 IAM 角色授予所有桶的 `s3:DeleteObject`；版本化桶的删除标记与非当前版本要手动或用生命周期规则清理；`LANGFUSE_INIT_PROJECT_RETENTION` 可设置启动时创建的项目的保留期。保留策略只能在项目级设置，没有组织级策略。

### 13.5 API 524 错误的排查

524 表示 ClickHouse 处理你的查询时超时或资源不足，几乎都是过滤太宽扫描了过多数据。官方处方：行级提取迁到 Observations API v2、聚合迁到 Metrics API v2（不要继续调旧接口）；始终带时间过滤；加 `userId`、`sessionId`、`name`、`tags` 等具体过滤。自托管若仍在用旧的 `GET /api/public/traces`，可用环境变量加服务端护栏：`LANGFUSE_API_TRACES_REJECT_NO_DATE_RANGE`（拒绝无时间范围的请求，返回 400）、`LANGFUSE_API_TRACES_DEFAULT_DATE_RANGE_DAYS`（自动套 N 天回看窗）、`LANGFUSE_API_TRACES_DEFAULT_FIELDS`（默认字段组，如 `core`；有效组为 `core, io, scores, observations, metrics`）。官方给大项目的起步配置：`LANGFUSE_API_TRACES_DEFAULT_FIELDS=core` + `LANGFUSE_API_TRACES_DEFAULT_DATE_RANGE_DAYS=3`。

## 14. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 先亲自读 trace，再决定监控什么 | 不知道要找什么之前配不出有用的监控 | Academy: Monitoring |
| 2 | trace 进来后从用户反馈起步做评估 | 高 ROI，每条 score 指向可打开的 trace，能暴露你没预设的失败 | Guide: user feedback loop |
| 3 | 给每条反馈信号一个描述性 score 名，用稳定 `id` 让重复评分变成更新 | 反馈与 evaluator 结果落进同一套过滤/仪表盘/分析，重复评分不膨胀 | Guide: user feedback loop；User Feedback |
| 4 | 浏览器反馈用专用 API key，只授 Scores 摄取权限 | 前端凭据公开，最小权限防滥用 | User Feedback（RBAC API key permissions） |
| 5 | 负面信号逐条看，正面信号只看趋势；不把信号单独当优化目标 | 负面接近确认的坏体验；正面只代表接受，且信号有自选择等偏差 | Academy: capturing signals |
| 6 | 把告警挂在“突刺需要立刻关注”的指标上，其余靠仪表盘 | 免守着仪表盘，也避免告警疲劳 | Academy: Monitoring；Alerts |
| 7 | 布尔 score 用平均值表示通过率/失败率，直接用于仪表盘与告警 | 平均值即 true 占比，零配置可用 | Alerts；Custom dashboards |
| 8 | 每次显著变更（prompt 重写、换模型、新功能、事故）后重跑 error analysis | 失败分布会漂移，旧分类会过期 | Cookbook: error analysis |
| 9 | error analysis 标注对象选 GENERATION observation 而不是 trace | OTEL 应用里 trace 级 input/output 常为 null，标注者会看不到内容 | Cookbook: error analysis |
| 10 | 能用 prompt/工具/代码修的先修，别急着建评估器 | 为 prompt 可避免的失败建评估器是浪费 | Cookbook: error analysis |
| 11 | 生产流量走聚合监控，单条坏结果走反馈过滤 + annotation queue | 告警没有针对单条 score 的 webhook，只评估时间窗聚合值 | FAQ: alerts on scores |
| 12 | 自托管升级到 v4 再用本章功能；Topics 至少 v4.86.0 | Alerts、Metrics API v2、Pulse、图表、Topics 都要求 v4；Topics 另有版本要求 | 各功能页的可用性表 |
| 13 | 上 Topics 前先做 masking | 摘要模型看到完整 input/output，embedding 输入的摘要也可能含敏感内容 | Topics |
| 14 | 用 Metrics API v2 + 时间过滤 + 具体过滤条件，避免宽查询 | 524 = ClickHouse 超时/资源不足，宽查询扫描过多数据 | FAQ: 524 errors |
| 15 | 定期查组织 Usage breakdown，配 Billable units 告警与支出告警 | unit 摄取时计数，删数据不降已产生费用，越早发现越省 | Billable units；Spend alerts |
| 16 | 需要合规删除时开 Data retention 并配 Blob Storage Export 兜底 | retention 删除不可恢复，导出是唯一的窗外副本 | Data retention |

## 15. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| Metrics API v2 查不到最新数据 | 旧 SDK（`langfuse-python` < 4.7.0、`langfuse-js` < 5.4.0）或不带版本头的 OTEL exporter 摄取，v2 端点延迟可达 15 分钟 | 升级到 Python SDK 4.7.0+ / JS 5.4.0+（基线为 v5/v6），或在 exporter 上设置 `x-langfuse-ingestion-version: 4` |
| Metrics API 报错或查不出结果 | 按 `userId`/`traceId`/`sessionId` 分组但没设 `row_limit`、没按 metric 降序排序，或设了 `timeDimension` | 高基数维度只做 top-N：显式 `config.row_limit` + `orderBy` `desc` + 不带 `timeDimension`；这些字段改为过滤仍然随时可用 |
| 自定义 widget 想按 metadata 键分组被拒 | metadata 键只能过滤不能分组 | 每个值建一个过滤查询再用公式对比（见 4.1） |
| 用 REST 更新 widget 返回 `409` | 该 widget 在 UI 里保存过，已升级为带定义的新格式 | 改用 MCP 维护；或接受重新读取当前定义后再更新 |
| 升级 v4 后仪表盘数字与 v3 不同 | 合成根 observation 计入 observation 数、`uniq()` 近似计数、时间桶改用根 observation `start_time` 等 | 对照第 2.2 节差异表；趋势与分布一致，绝对值差异属预期 |
| Pulse / 图表视图不显示 | 激活了无法聚合的过滤（scores/metadata/comments、全文搜索、`has:`、数值指标过滤），或表格被限定到单个 user/session | 移除相应过滤或换用表格视图；user/session 详情页本就没有 Pulse |
| 告警每条 score 都想收通知，却找不到入口 | 没有单条 score 级 webhook，告警只评估聚合值 | 用 score 过滤列表 + annotation queue 人工处理；或建 decision model evaluator 给坏结果单独打分 |
| 告警突然不再通知 | automation 连续 5 次投递失败被自动停用 | 修复端点后在 Automations 页重新启用触发器 |
| 告警查询无数据时行为不符预期 | 默认把缺失数据当 `0` 参与比较 | 创建时显式选择 no-data 模式（OK / Notify NO DATA / Silence / 保持原严重度） |
| Topics 处理暂停 | 模型供应商或计费报错；只改了模型设置 | 解决报错后在 Topics 横幅点 **Turn back on** 并保存 |
| Topics 聚类又宽又空 | snapshot 样本太小（每 facet 至少 10 条已摘要 trace）或 map 选的 trace 太少 | 官方建议至少 150 条 trace；提高采样率或放宽过滤 |
| 自托管 Topics 无法使用 | 版本低于 v4.86.0，或 blob storage 未配转录过期 / web 与 worker 访问不到 LLM 供应商 | 升级到 v4.86.0+；配置 blob storage 生命周期（或启用 worker cleaner）；检查网络连通性 |
| 自托管看不到 Billable Units 数据源的历史 | unit 从部署开始记录、不回填；数据源需 v4.90.0+ 且 legacy 写入模式不可用 | 升级到 v4.90.0+ 并使用新写入模式；旧数据无解 |
| API 调用频繁 524 | 查询过滤太宽，ClickHouse 超时/资源不足 | 迁到 v2 API，带时间过滤与具体过滤；自托管可用服务端护栏环境变量 |
| 想删除旧数据降 Cloud 账单 | unit 在摄取时已计数，删除不退费 | 账单只能往前管：收窄埋点、采样、收窄 Topics；配合支出告警防突刺 |
| 开了 retention 后 dataset 里的实验结果缺 trace | 实验产生的 trace/observation/score 同样受保留期约束 | 把关键数据先导出到 Blob Storage；dataset item 本身会保留 |

## 参考来源

- [Metrics (Overview)](https://langfuse.com/docs/metrics/overview)
- [Metrics API](https://langfuse.com/docs/metrics/features/metrics-api)
- [Custom dashboards](https://langfuse.com/docs/metrics/features/custom-dashboards)
- [Alerts](https://langfuse.com/docs/observability/features/alerts)
- [Topics](https://langfuse.com/docs/observability/features/topics)
- [Pulse](https://langfuse.com/docs/observability/features/pulse)
- [Chart any table](https://langfuse.com/docs/observability/features/events-table-charts)
- [Filter search bar](https://langfuse.com/docs/observability/features/filter-search-bar)
- [Corrections](https://langfuse.com/docs/observability/features/corrections)
- [Comments](https://langfuse.com/docs/observability/features/comments)
- [Web Callouts](https://langfuse.com/docs/observability/features/web-callouts)
- [User Feedback](https://langfuse.com/docs/observability/features/user-feedback)
- [Score Analytics](https://langfuse.com/docs/evaluation/scores/score-analytics)
- [Billable Units](https://langfuse.com/docs/administration/billable-units)
- [Spend Alerts](https://langfuse.com/docs/administration/spend-alerts)
- [Data Retention](https://langfuse.com/docs/administration/data-retention)
- [How to set up a user feedback loop](https://langfuse.com/guides/user-feedback-loop)
- [Error Analysis for LLM Applications (cookbook)](https://langfuse.com/guides/cookbook/error-analysis-llm-applications)
- [Build a human-in-the-loop scoring workflow](https://langfuse.com/guides/human-in-the-loop-scoring)
- [Query Langfuse Data with Metrics API v2 (cookbook)](https://langfuse.com/guides/cookbook/example_metrics_api_v2)
- [Monitoring (Academy)](https://langfuse.com/academy/monitoring)
- [Capturing user signals (Academy)](https://langfuse.com/academy/monitoring/capturing-signals)
- [Slack Integration](https://langfuse.com/integrations/other/slack)
- [PagerDuty Integration](https://langfuse.com/integrations/other/pagerduty)
- [Can I get notified when a score drops?](https://langfuse.com/faq/all/alerts-on-scores)
- [Dashboard changes in Langfuse v4](https://langfuse.com/faq/all/dashboard-changes-in-v4)
- [How do I cut my Langfuse Cloud bill?](https://langfuse.com/faq/all/cutting-costs)
- [Data access vs data retention](https://langfuse.com/faq/all/data-access-vs-data-retention)
- [Why do I see 524 errors on Langfuse API calls?](https://langfuse.com/faq/all/api-524-http-errors)
- [Langfuse v4 is live (changelog)](https://langfuse.com/docs/v4)
