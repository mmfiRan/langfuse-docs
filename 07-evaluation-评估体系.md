# 07 · 评估体系

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《06 · Prompt 与 Skill 管理》](06-prompts-Prompt与Skill管理.md) ｜ **下一章**：[《08 · 数据集与实验》](08-experiments-数据集与实验.md)

## 本章导读

1. 本章定位：在线评估与离线评估如何配合
2. 核心概念：Score、评估方法、评估目标、Evaluator 与 Rule
3. Score 数据模型与 Score Config
4. 评估目标：observation 级与 trace 级（v4 重大变化）
5. 六种评估方法逐一讲解
6. Evaluator 与 Rule 的配置流程（生产流量）
7. LLM-as-a-Judge 校准
8. 如何选择评估指标
9. Score 分析
10. 最佳实践清单
11. 常见坑与排错
12. 参考来源

---

## 1. 本章定位：在线评估与离线评估如何配合

评估（evaluation）是对 LLM 应用行为做**可重复检查**的手段：用数据代替猜测，在发布之前发现回归。Langfuse 把评估放进它的 AI Engineering Loop（AI 工程闭环）里：trace → 监控 → 建数据集 → 实验 → 评估，部署后再回到 trace，循环往复。

Langfuse 有两类评估目标（evaluation target）：

| 目标 | 别名 | 做什么 | 典型问题 |
|---|---|---|---|
| **评估生产流量**（evaluating production traffic） | online evaluation，在线评估 | 对真实生产请求持续打分 | "线上质量趋势如何？这次发布有没有让质量下滑？" |
| **评估实验**（evaluating experiments） | offline evaluation，离线评估 | 部署前把改动跑在固定 dataset 上并打分 | "新 prompt / 新模型比现在的好吗？会不会打破不能坏的东西？" |

两者的定位不同：**实验评估用于比较**——分数的作用是判断"新版本是否优于当前版本"；**生产评估用于观察趋势**——没有对照物，分数的作用是随时间监控。二者不互斥：同一个指标既可以放进实验，也可以挂到生产流量上。

两者如何配合（官方推荐的工作方式）：

1. 生产环境持续 trace + 监控（见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)与[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)）。
2. 在线评估给真实流量打分；当真实流量暴露出数据集没覆盖的失败模式，**把这些例子加进 dataset**，让以后的实验能抓住它们。
3. 开发时在 dataset 上跑实验，迭代到分数足够好再部署；部署后闭环重新开始。

本章讲清在线评估这一侧的全部构件（Score、evaluator、rule、校准）；离线评估的 dataset、实验运行、对比与 CI 门禁在[《08 · 数据集与实验》](08-experiments-数据集与实验.md)展开。两者共用的 evaluator-and-rule 模型在本章第 2、6 节讲透，读 08 章之前建议先读完本章。

---

## 2. 核心概念：Score、评估方法、评估目标、Evaluator 与 Rule

### 2.1 Score

**Score** 是 Langfuse 存放评估结果的通用数据对象。无论评估来自人工标注、LLM judge、确定性代码检查，还是终端用户反馈，结果一律存为 score。每个 score 有：

- 一个 **name**（如 `correctness`、`helpfulness`）；
- 一个 **value**；
- 一个 **data type**：`NUMERIC`、`CATEGORICAL`、`BOOLEAN`、`TEXT`（见第 3 节）；
- 可选 **comment**（存放理由、评审备注等上下文）。

Score 可以挂到 trace、observation、session 或 dataset run 上，最常见的是挂到 trace 上评估一次端到端交互。

### 2.2 评估方法（evaluation methods）

评估方法指"分数从哪来"。Langfuse 支持六种：

| 方法 | 做什么 | 适用场景 |
|---|---|---|
| **LLM-as-a-Judge** | 用 LLM 对输出打分并给出理由 | 需要语言理解的主观判断（语气、忠实度、有帮助程度），可规模化 |
| **决策模型 evaluator**（decision models） | 向决策模型提出类型化问题，写回结构化结论 | 高频分类、rubric 等级、yes/no 判断；不需要书面理由时比 judge 便宜 |
| **代码 evaluator**（code evaluators） | 在 Langfuse 里运行 Python 或 TypeScript 逻辑 | 确定性检查：schema 校验、精确匹配、自定义业务规则 |
| **Annotation Queues** | 把成批数据路由给评审人，按统一 schema 打分 | 建立人工基准（ground truth）、系统性标注、校准 judge |
| **Scores via UI** | 评审人直接在单条数据或实验结果上加 score | 检查单条 trace / 实验运行时的抽查 |
| **Scores via API/SDK** | 从你自己的应用、管道或 CI 写入 score | 用户反馈、内联 guardrail、外部或自定义评估框架 |

前三种是 **managed evaluator**（Langfuse 托管执行），后三种不经过 evaluator。

### 2.3 评估目标与 scope

对两类评估目标（生产流量、实验），你都要选择 **scope**：评 **trace** 还是评 **observation**：

| Scope | 生产流量 | 实验 |
|---|---|---|
| **Trace** | 对线上一次完整请求 / agent 运行打分 | 对每个 dataset item 的端到端运行打分 |
| **Observation** | 对一个步骤（LLM 调用、检索、工具调用）打分，可用实时或历史数据 | 对实验运行里的单个步骤打分 |

Managed evaluator 在 trace scope 下读 trace 的 **messages**（由 trace 内 `generation` observation 组装而成的对话消息）；在 observation scope 下读该 observation 的 input、output、metadata 和 tool calls。scope 在测试 evaluator 时选定，**创建后固定**。

### 2.4 Evaluator 与 Rule

Managed evaluator 在生产流量和实验上使用同一套 **evaluator-and-rule** 模型（因为两者写入同一个 observations 数据模型）：

| 概念 | 角色 |
|---|---|
| **Evaluator** | 可复用的评分定义（judge prompt、类型化问题或代码），带 score 输出定义和默认变量映射。通过 rule 自动运行，或通过 batch evaluation 按需运行。 |
| **Rule** | 过滤器（filter）+ 采样率（sampling rate），匹配进来的 observation 或 trace，触发一个或多个 evaluator。 |

Rule 在两类工作流下的区别：

- **生产流量**：过滤进来的 observation / trace（例如按 observation 的 type、name，trace 属性的 environment、tags、metadata），并设置采样率控制量与成本。
- **实验**：过滤实验运行产生的 observation（例如按 dataset、experiment name、experiment item 的根 observation）。在 dataset 或实验上选择 managed evaluator 时，Langfuse 会创建一条**作用于该 dataset、100% 采样**的 observation rule，新运行自动被打分。

一条 rule 可以触发多个 evaluator；一个 evaluator 可以跨 rule 复用，同时服务生产流量和实验。不同 rule 匹配的数据形状不同时，可以在该 rule 的 assignment 上覆盖 evaluator 的默认变量映射。

### 2.5 Batch evaluation 与 backfill

- **Batch evaluation（批量评估）**：对已摄取的一批历史 observation 补跑 evaluator。入口是 Tracing 表格 → 按时间和条件过滤 → 勾选行 → **Actions → Evaluate** → 选择 evaluator。产生的 score 挂在被选中的 observation 上。适合用历史数据试跑新 evaluator、重跑失败的评估。
- **Backfill（回填）**：对已摄取的历史 observation 补跑 evaluator，让历史数据也有分数可看。LLM-as-a-Judge 文档把 **"Also run on past observations"** 列为比单次 batch evaluation 覆盖面更大的历史回填入口。

> 💡 Observation 级 evaluator 才能用于 batch evaluation 与 prompt 实验；trace rule 不参与 batch evaluation（官方文档只把 observation evaluator 列为这两种场景的适用对象）。

**图 7-1：评估体系全景——各评估方法产出 Score，Score 挂到不同对象**

```mermaid
flowchart LR
  JUDGE["LLM-as-a-Judge evaluator"]
  DECI["决策模型 evaluator"]
  CODE["代码 evaluator"]
  SDK["API / SDK 自定义评估管道"]
  MANU["UI 手动打分 / Annotation Queue"]
  SCORE["Score（评估结果）"]
  TRACE["trace"]
  OBS["observation"]
  SESS["session"]
  RUN["dataset run（实验运行）"]
  JUDGE --> SCORE
  DECI --> SCORE
  CODE --> SCORE
  SDK --> SCORE
  MANU --> SCORE
  SCORE -->|"traceId"| TRACE
  SCORE -->|"observationId"| OBS
  SCORE -->|"sessionId"| SESS
  SCORE -->|"datasetRunId"| RUN
```

> 🖼️ 静态图：[PNG](diagrams/07-01-evaluation-overview.png) ｜ [SVG](diagrams/07-01-evaluation-overview.svg)



看这张图要注意：五条产线最终都汇聚到同一个 Score 对象——不管分数是谁打的，下游的分析（Score Analytics、仪表盘、告警、实验对比）用的是同一套接口；每个 Score 只挂到 trace / observation / session / dataset run 四类对象中的一个。

---

## 3. Score 数据模型与 Score Config

### 3.1 Score 对象

Score 对象的字段（完整定义见 Scores Data Model 与 API/SDK 参考）：

| 属性 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | 是 | 唯一标识，SDK 自动生成；也可作为幂等键用于更新 score |
| `name` | string | 是 | score 名，如 `user_feedback`、`hallucination_eval` |
| `value` | number | 否 | 数值。numeric / boolean 必有；categorical 可选；text 不用 |
| `stringValue` | string | 否 | 字符串值。用于 categorical、boolean 的字符串等价形式和 text |
| `dataType` | string | 否 | `NUMERIC` / `CATEGORICAL` / `BOOLEAN` / `TEXT`；提供 `configId` 时自动取 config 的类型 |
| `source` | string | 是 | 分数来源，自动设置：`API`（API/SDK 写入）、`EVAL`（managed evaluator）、`ANNOTATION`（人工标注） |
| `comment` | string | 否 | 评估备注：用户反馈原文、judge 的 reasoning、内部说明 |
| `traceId` / `observationId` / `sessionId` / `datasetRunId` | string | 否 | 四选一，决定 score 挂到哪类对象 |
| `configId` | string | 否 | 关联的 Score Config，强制 score 符合特定 schema |

关键约束：

- 每个 Score **恰好引用** Trace、Observation、Session、DatasetRun 中的一个。
- 给 observation 打分时（SDK/API），必须同时提供 observation ID 和对应的 trace ID。
- 手动按 `trace_id` 写入 score 时**不需要等 trace 先创建**：score 会先出现在 scores 表，等相同 `trace_id` 的 trace 创建后自动关联。

各层级 score 的典型用途：

| 层级 | 用途 |
|---|---|
| Trace | 评估单次交互（最常见） |
| Observation | 评估 trace 内的单个步骤（LLM 调用、检索等） |
| Session | 跨多次交互的整体评估 |
| Dataset Run | 实验运行的整体表现分 |

### 3.2 四种数据类型

| 类型 | 取值 | 适用场景 |
|---|---|---|
| `NUMERIC` | 浮点数（如 `0.9`） | 连续判断：准确率、相关性、相似度 |
| `CATEGORICAL` | 预定义类别中的字符串（如 `"correct"`、`"partially correct"`） | 离散分类，且取值集合事先已知 |
| `BOOLEAN` | `0` 或 `1`（通过 v3 scores API 读取时返回 boolean） | 通过 / 不通过的检查：幻觉检测、格式校验 |
| `TEXT` | 自由字符串（1–500 字符） | 开放式标注：评审备注、定性反馈；常用于正式量化前的 open coding |

> ⚠️ TEXT score 是定性的、无法有意义地聚合比较，因此**不支持**用于实验（experiments）、LLM-as-a-Judge 和 Score Analytics。

### 3.3 Score Config

Score Config（score config）用于把团队的打分 schema 标准化，保证 score 一致、可比较。它包含：

- **Score name**；
- **Data type**：`NUMERIC`、`CATEGORICAL`、`BOOLEAN`、`TEXT`；
- **取值约束**：numeric 的 min/max、categorical 的类别列表、text 的 1–500 字符限制。

提供 `configId` 写入 score 时，Langfuse 按以下规则校验：

- score name 必须等于 config 的 name；
- data type（若显式提供）必须与 config 一致；未提供时自动按 config 推断；
- `NUMERIC`：值必须在 config 的 min/max 范围内（未设置则为 -∞ / +∞）；
- `CATEGORICAL`：值必须映射到 config 定义的类别之一；
- `BOOLEAN`：值必须是 `0` 或 `1`；
- `TEXT`：非空、不超过 500 字符。

管理规则（官方 FAQ）：

- Score config 在 **Project Settings → Scores / Evaluation** 创建；也可通过 API 创建。
- 更新 config **不影响已有 score 数据**；新建 score 必须符合当时的 config schema，更新已有 score 时必须符合更新时的 schema。
- 不再使用的 config 可**归档**（archived），归档后不能再被人工标注选用；可随时恢复。归档 config 关联的 score 仍会展示，也可删除。
- 使用人工标注（UI 打分、Annotation Queue）**必须**先有 score config；API/SDK 写入 score 时 config 是可选的。

> 💡 官方的说法并不完全一致：数据模型页和 FAQ 页开头都写 score config 是 immutable（不可变，只能归档），而 FAQ 页后面又给出了 "Update score config" 的小节。上面关于更新的规则取自该小节。

### 3.4 Score 与 tags 的区别

| | Scores | Tags |
|---|---|---|
| **目的** | 度量某件事**做得怎么样** | 描述某件事**是什么** |
| **数据** | numeric / categorical / boolean / text 值 | 简单字符串标签 |
| **写入时机** | 任何时候都能加，包括 trace 创建很久之后 | 只能在打点时设置，之后不可改 |
| **用途** | 质量度量、分析、实验 | 过滤、分组、组织 |

经验法则：打点时就已经知道的类别（哪个功能、哪个 API 端点触发的 trace）用 tag；事后才需要分类或评估的，用 score。

**图 7-2：Score 与 ScoreConfig 数据模型**

```mermaid
classDiagram
direction LR
    class Score {
        id
        name
        value
        stringValue
        dataType
        source
        comment
        configId
    }
    class ScoreConfig {
        id
        name
        dataType
        isArchived
        minValue
        maxValue
        categories
        description
    }
    class Trace
    class Observation
    class Session
    class DatasetRun
    Score --> Trace: traceId
    Score --> Observation: observationId
    Score --> Session: sessionId
    Score --> DatasetRun: datasetRunId
    Score --> ScoreConfig: configId
```

> 🖼️ 静态图：[PNG](diagrams/07-02-score-scoreconfig-model.png) ｜ [SVG](diagrams/07-02-score-scoreconfig-model.svg)



看这张图要注意：`Score` 对四个宿主对象的引用互斥（一个 score 只能挂一处），而 `configId` 是可选的软约束——不挂 config 的 score 依然合法，只是类型和取值不受校验。

---

## 4. 评估目标：observation 级与 trace 级（v4 重大变化）

这是 v4 里评估体系最大的变化点，务必理解清楚。

### 4.1 v4 的定位方式：按 observation 找目标

v4 是 **observations-first** 数据模型：trace 不再是独立存储的记录，而是共享同一 trace ID 的 observation 的逻辑分组；整体 input/output 放在**根 observation** 上（trace 级 input/output 已废弃）。因此 v4 的 evaluator 定位评估对象的方式是：

- **Observation 级**：按 observation 的 **name / type / filter**（如 `type = GENERATION`、`name = llm-call`、metadata、trace 属性如 tags）匹配 observation。observation evaluator **只看被匹配到的那个 observation**，看不到它的兄弟或子 observation。想评整条 trace 又不想用 trace rule？可以过滤 **Is Root Observation** 并把整体输入输出记录在根 observation 上。
- **Trace 级（trace evaluations，beta）**：rule 的 `target` 设为 `trace`。filter 可以按 trace 属性（trace name、user ID、session ID、tags）或 observation 属性（name、type、model、metadata）组合——Langfuse 对 trace 内**每个** observation 检查过滤器，只要有至少一个 observation 满足全部 filter，该 trace 即匹配。例如 filter `Name = guardrail` 且 `Provided Model Name = gpt-5`，只匹配 guardrail 步骤本身用 gpt-5 的 trace。

两种 rule 的触发时机不同：

- observation rule：**每条**匹配的 observation 都被评估（N 条匹配 → N 个 score）。
- trace rule：trace **停止接收 observation** 之后评估一次（默认等最后一条 observation 到达后 10 分钟；可在 rule 的 filter 步骤里改 **Idle time**，范围 60–3600 秒，对该项目所有 trace rule 生效）。无论多少 observation 匹配，整条 trace 只打一次分。

### 4.2 legacy trace evaluator 已移除，如何迁移

v3 时代的 **trace 级 LLM-as-a-Judge evaluator**（读取 trace.input / trace.output 的那种）随 v4 一起被废弃：

- Langfuse Cloud 上，它们在 v4 切换日 **2026-11-16** 起停止产出结果；自托管升级 v4 时也必须迁移。
- v3 的旧配置无法直接改造（稳定版 Evaluation Rules API 能读出 legacy `trace` 和 `dataset` 规则供检查，也可以停用 / 删除，但其它设置不能改）。
- 迁移入口：点击 **Evaluation** 导航项进入升级界面，按项目推荐走 **Halo 应用内升级**（Cloud）或 **编码助手**（配置改动较大或自托管）路径；助手会给出建议的 observation 过滤器、变量映射，并核对 score 数量与位置。过渡期间可暂时保留旧 evaluator 对照。

迁移要点：

- v4 中 trace 的 input/output 大多已由根 observation 携带，升级后的 evaluator 通常指向该 observation。重映射时默认过滤器是 `isRootObservation = true`（匹配逻辑根，包括 SDK 显式标记为应用根的 observation），要和 name / type 过滤器一起审视。
- **score 位置与数量会变**：trace 级 evaluator 每条匹配 trace 出一个 score；observation 级 evaluator 每条匹配 observation 出一个 score。若一条 trace 内有 3 个 observation 匹配 filter，升级后会产生 3 个 score——想保持每 trace 一个，用 name / type / Is Root Observation 收窄过滤器。
- **SDK 过渡**：升级 SDK 后 trace 级 input/output 不再自动写入。在过渡期继续用已废弃的 trace I/O 方法给旧 evaluator 喂数据——Python 的 `set_current_trace_io()` 或 `span.set_trace_io()`，JS/TS 的 `setActiveTraceIO()` 或 `span.setTraceIO()`；**Python SDK v5 与 JS/TS SDK v6 已移除这些方法**，trace 的 input/output 直接取自根 observation。

> 💡 新建 evaluator 一律从 observation 级（或 v4 的 trace evaluations）开始，不要参照旧教程再建 trace.input/trace.output 式 evaluator。要评整条 trace，用 **trace evaluations（beta）**——它读的是 trace 的 messages，而不是 trace.input / trace.output。

### 4.3 trace evaluations（beta）的版本与数据要求

trace rule 只对 Langfuse 直接写入 v4 数据模型的 trace 生效（OTEL 端点 `/api/public/otel`）：

- Langfuse SDK：Python v4+ / JS/TS v5+（自动直写）；observation 级 evaluator 只要求 OTel 版 SDK（Python v3+ / JS/TS v4+）。
- 直连 OTEL：携带头 `x-langfuse-ingestion-version: 4`；2026-08-11 及之后创建的组织不需要该头。
- 自托管：写模式决定哪些 trace 直写；默认 `events_only` 模式下所有 OTEL trace（含 Python SDK v3 / JS v4 产生的）都直写。

trace 评估读 trace 的 **messages**（由 `generation` observation 组装）：trace 没有 messages、或 messages 总长超过 100 万字符，会被直接跳过；测试面板分别显示 "This trace cannot be evaluated" / "This trace is too large to evaluate"。另外 trace 内 `generation` 与 tool observation 超过 1,000 条时，Messages 标签页与 evaluator 测试预览只取前 1,000 条（定时 trace 评估不受此条限制，只受消息总长限制）。

### 4.4 实验 scope 上的评估目标

在实验里，同一个 evaluator-and-rule 模型作用于实验运行产生的 observation：在 dataset 或实验上选择 managed evaluator 时创建 observation rule（scoped 到该 dataset、100% 采样），代码 evaluator 还能通过 `ctx.experiment` 读到 dataset item 的 expected output 与 metadata（见 5.2 节）。实验侧的完整流程（运行实验、对比 baseline、CI 门禁）见[《08 · 数据集与实验》](08-experiments-数据集与实验.md)。

---

## 5. 六种评估方法逐一讲解

### 5.1 LLM-as-a-Judge

LLM-as-a-Judge 用一个 LLM（"judge"）去评估另一个 LLM 应用的输出。核心做法：把输入、应用输出和评分 rubric 一起交给 judge 模型，让它产出 score 和 reasoning。它兼具人类判断的细腻度和自动化评估的可扩展性，官方文档指出强力模型（GPT-5 级）在许多质量维度上与人工评估者的一致率约为 80–90%，接近人与人之间的标注一致率。

一次典型的 judge prompt 包含四部分：

1. **评估标准（rubric）**——定义什么是"好"（如"答案事实错误给 1 分，完全准确且有出处给 5 分"）；
2. **输入上下文**——原始用户请求；
3. **待评输出**——应用的回答；
4. **可选参照**——ground truth 或期望输出。

score 类型可选 numeric（如 0–1 的 helpfulness）、categorical（如 `correct` / `partially_correct` / `incorrect`，可允许多选类别）或 boolean（如"用户是否在表达不满""是否超出范围"）。**TEXT score 不受支持**。

**搭建步骤**（UI 流程，见官方 Evaluate Production Traffic 指南）：

1. **配置 LLM connection**（Settings → LLM Connections；LLM connection 仅 Cloud Enterprise 档与自托管 Enterprise Edition 提供，Hobby / Core / Pro 不可用）。evaluator 默认用项目默认模型，也可为单个 evaluator 指定专用模型；更换项目默认模型时，所有使用它的 evaluator 都会切到新模型。
2. **创建 evaluator**：Evaluators 页 → **New evaluator** → 从零开始选 **LLM-as-a-judge**，或选 Langfuse 模板（模板会预填一个可编辑的副本，不影响原模板）。
3. **定义 evaluator**：选模型；编写带 `{{variables}}` 的 judge prompt（如 `{{input}}`、`{{output}}`、`{{ground_truth}}`）；选 score 类型，categorical 需定义允许的类别。
4. **选择 scope 并过滤样本**：右侧 **Evaluate** 下选 Observations 或 Traces，过滤出有代表性的样本（见第 4 节）。
5. **映射变量**：observation scope 下把每个 prompt 变量点击映射到 observation 的 input / output / metadata / tool calls（若要在 prompt 实验中使用，还应映射 Expected Output 与 Experiment Item Metadata）；trace scope 下变量映射到 trace 的 messages——空白 evaluator 自带一个已读取 messages 的 `{{messages}}` 变量。
6. **测试**：选一条样本运行，检查 score 与 reasoning，迭代模型 / prompt / score 定义 / 映射。
7. **保存**：保存后可把测试用的过滤器一键转成 rule（rule 沿用测试时的 scope），或挂到已有 rule；也可以不建 rule——observation evaluator 不建 rule 也能用于 batch evaluation 和 prompt 实验。

#### Judge prompt 的角色与多模态

judge prompt 是一组按序发送的消息（turn），每个 turn 有角色；被评数据**只**通过映射的 `{{variables}}` 进入 prompt：

| 角色 | 用途 | 示例 |
|---|---|---|
| **System** | 稳定的评估指令、rubric 与约束；必须放在最前 | `You are a strict evaluator. Check whether the answer is grounded.` |
| **User** | 评估任务与变化的数据（经映射变量） | `Evaluate {{output}} against {{ground_truth}}.` |
| **Assistant** | few-shot 示例，或后续 User turn 之前的上一轮回复 | `The answer is not grounded because it contradicts the reference text.` |

不需要凑齐所有角色，单个 User turn 即可构成简单 evaluator。

多模态：evaluator 可以给含图片、音频、文档等媒体（Langfuse media）的 observation 打分——把 `{{input}}` / `{{output}}` 之类变量映射到含媒体引用的字段，Langfuse 解析引用后把附件连同文本一起发给 judge 模型（要求所选模型与提供商支持该媒体类型；无法发送时 evaluator 报错）。自托管可用 `LANGFUSE_EVALUATOR_MEDIA_*` 环境变量配置媒体投送与附件大小上限。

#### 多线程（multi-threaded）agent

observation evaluator 在单线程与多线程应用里行为一致（总是评单个步骤）。trace evaluator 读 trace 内**每一条 thread**（按 thread 开始顺序编号，从 `[0]` 起）：trace 变量默认读第一条 thread（映射形如 `$[0].messages`），可在映射里改选 `[1]`、`[*]`（全部）、`last` 等条目。API 里取最后一条 thread 用 `$[-1:].messages`——`$[-1]` 这种负索引会被拒绝。

#### evaluator 在哪里运行

LLM-as-a-Judge evaluator 由 Langfuse **worker** 执行：从队列取出匹配的 observation / trace → 渲染评估 prompt → 经项目的 LLM connection 调用模型 → 写回 score。**不在你的应用里、也不在浏览器里运行**。自托管时是 worker 容器（不是 web 容器、也不是你的应用）需要能访问 LLM 提供商或网关，且 LLM connection 的 SSRF 白名单变量适用于这次调用。可用 `LANGFUSE_LLM_AS_JUDGE_EXECUTION_WORKER_CONCURRENCY`（默认 `5`）扩展执行队列并发；旧版评估队列用 `LANGFUSE_EVAL_EXECUTION_WORKER_CONCURRENCY`。Langfuse Cloud 上 evaluator 跑在 Langfuse 自己的基础设施里。

#### 调试、重试与失败重跑

- 每次执行都会生成一条**完整 trace**：在 Tracing 表格按 `environment = langfuse-llm-as-a-judge` 过滤即可看到执行 trace（这是内部环境，默认视图隐藏），里面能查渲染后的 prompt、模型响应、token 用量与错误。Evaluators 页的 **View executions** 也能进入。
- 执行状态：**Completed**（成功）、**Error**（失败且不再自动重试）、**Delayed**（遇到可重试的提供商错误，等待计划中的重试）、**Pending**（排队中）。
- 重试机制：提供商返回可重试错误（如 Azure OpenAI 的限流 429）时，默认在 **120 分钟窗口内最多追加 4 次排队重试**（名义目标约为第 5、43、82、120 分钟，每次延迟有 ±20% 抖动；不是指数退避）。一次 429 还会让该模型在 LLM connection 上**暂停**所有使用它的评估，暂停时长取提供商 `retry-after`（5 秒–5 分钟；缺省 60 秒）。重试次数与窗口可分别在 worker 上用 `LANGFUSE_LLM_AS_JUDGE_QUEUE_RETRY_MAX_ATTEMPTS`、`LANGFUSE_LLM_AS_JUDGE_QUEUE_RETRY_MAX_AGE_SECONDS` 调整（部署级设置，Cloud 无按项目控制）。凭据 / 账单 / 模型不存在等永久错误不走此计划，可能直接暂停 evaluator（如 `insufficient_quota` 的 429 属终态）。
- 保存时校验：保存 evaluator 时 Langfuse 会用其结构化输出定义向所选模型发一次短测试请求，失败则报 `Model configuration not valid for evaluation.`——常见原因是模型或前置代理不支持结构化输出（JSON schema，错误信息常提到 `response_format`），或模型名 / API key / base URL 不对。
- 失败重跑：先解决提供商配额或配置问题 → 若 evaluator 被暂停需**重新激活** → 回到 Tracing 表格选中受影响的原始业务 trace → **Actions → Evaluate** 做 batch evaluation。**重跑要用原始业务数据，不要跑 judge 自己的执行 trace**；batch evaluation 可以给已有 score 的 observation 再打分，选数据要谨慎。
- Langfuse 不提供 managed evaluator 的每分钟请求数限制或定时执行表；控制量与成本靠 rule 的 filter 与采样。典型单次评估成本约 $0.01–0.10（官方 FAQ 数字，取决于 judge 模型与输入大小）。

#### 程序化创建（API / MCP）

Evaluators 与 Evaluation Rules 都有稳定的公开 API，便于版本化管理、跨项目复制与自动化：

- **Evaluator** 定义"怎么评"：judge prompt、`{{variables}}`、默认变量映射、结构化输出定义（numeric / boolean / categorical）、可选模型配置。每次更新定义产生新版本，启用的 rule 自动使用最新版本。
- **Evaluation Rule** 定义"评谁"：filter、采样率、一个或多个 evaluator assignment（assignment 可覆盖默认映射）。observation rule 支持布尔过滤器 `isRootObservation`（`=` / `<>` 运算符）。

创建 trace rule（`target` 默认 `observation`，**创建后不可改**）的请求体示例：

```json
{
  "name": "Task completion",
  "target": "trace",
  "enabled": true,
  "filter": [
    {
      "type": "stringOptions",
      "column": "traceName",
      "operator": "any of",
      "value": ["support-agent"]
    }
  ],
  "evaluatorAssignments": [
    {
      "evaluatorId": "<evaluator-id>",
      "variableMapping": [
        { "variable": "messages", "source": "threads", "jsonPath": "$[0].messages" }
      ]
    }
  ]
}
```

trace rule 上**每个变量都必须读 `threads`**（trace messages）——Langfuse 不会替你补这个映射；trace rule 接受的 filter 列与运算符比 observation rule 少。Langfuse MCP server 的 evaluator / rule 工具使用同样的 `target` 与 `threads` 名称，用 `testEvaluator` 且不传 `observationId` 即可在整条 trace 上测试。

### 5.2 代码 evaluator（code evaluators）

代码 evaluator 在 Langfuse 里运行你写的 Python 或 TypeScript `evaluate` 函数，返回一个或多个 score。适合**确定性、客观**的检查：精确匹配、正则校验、JSON 可解析性、schema 校验、关键词检查、工具调用检查、自定义业务规则。需要语义判断（有帮助程度、语气、答案质量）时应该改用 LLM-as-a-Judge。

所有付费计划与自托管均可用，但注意两条环境约束：

- **自托管必须配置 code evaluator dispatcher**（`LANGFUSE_CODE_EVAL_DISPATCHER`，web 与 worker 两个容器都要设），否则保存或运行时报 `Code eval dispatcher is not configured`。可选值：`aws-lambda`（Python + TypeScript，跑在 AWS Lambda）、`external`（Python + TypeScript 或 `LANGFUSE_CODE_EVAL_EXTERNAL_LANGUAGES` 指定的子集，发给你自己运维的 HTTP 执行器，带签名请求）、`insecure-local`（仅 TypeScript/JavaScript，跑在 worker 进程内，非沙箱，只在所有能建 evaluator 的用户都可信时使用）。开源版可用，无需 license key。
- **数据必须是 OTel 版 SDK 摄取的**：Python SDK v3+ 或 JS/TS SDK v4+；trace evaluator 另需 Python v4+ / JS v5+。

**搭建流程**与 LLM-as-a-Judge 一致（创建 → 定义 evaluate 函数 → 选 scope 过滤样本 → 测试 → 保存建 rule）。与 judge 的最大区别：**没有变量映射步骤**——代码直接从 `ctx` 读数据。

**函数契约**：Langfuse 传入 `EvaluationContext`，期望返回带一个或多个 score 的 `EvaluationResult`。

Observation scope 的 Python 上下文与最小示例：

```python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class EvaluationContext:
    observation: Any | None = None   # observation rule 才有：含 input / output / metadata / tool_calls
    experiment: Any | None = None    # 仅在实验上运行时存在
    trace: Any | None = None         # trace rule 才有：含 threads（见下文 TraceContext）
    target_type: str = "observation" # "trace" 表示 trace rule，"observation" 表示其余


@dataclass
class Score:
    value: int | float | str | bool
    name: str
    data_type: str | None = None   # NUMERIC / CATEGORICAL / BOOLEAN / TEXT
    comment: str | None = None
    config_id: str | None = None
    metadata: dict[str, Any] | None = None


@dataclass
class EvaluationResult:
    scores: list[Score]


def evaluate(ctx: EvaluationContext) -> EvaluationResult:
    output_present = ctx.observation.output is not None

    return EvaluationResult(
        scores=[
            Score(
                name="Output present",
                value=output_present,
                data_type="BOOLEAN",
                comment="Observation output is present."
                if output_present
                else "Observation output is missing.",
                metadata={"rule": "output_present"},
            )
        ]
    )
```

`ctx` 的字段（Python / TypeScript 对应名）：

| 字段 | 说明 |
|---|---|
| `ctx.observation.input` / `output` / `metadata` | 被 evaluator 选中的 observation 的输入、输出、metadata |
| `ctx.observation.tool_calls`（TS：`toolCalls`） | 有序工具调用列表，元素含 `id`、`name`、`arguments`、`type`、`index`；合法 JSON 参数会被解析 |
| `ctx.experiment.item_expected_output`（TS：`itemExpectedOutput`） | 实验里 dataset item 的期望输出 |
| `ctx.experiment.item_metadata`（TS：`itemMetadata`） | 实验里 dataset item 的 metadata |
| `ctx.target_type`（TS：`targetType`） | `"trace"` 表示 trace rule，`"observation"` 表示 observation rule 与实验 |

Trace scope 读 trace 的 messages（按 thread 分组）：

```python
@dataclass
class TraceContext:
    threads: list[dict[str, Any]] = field(default_factory=list)


def evaluate(ctx: EvaluationContext) -> EvaluationResult:
    """评估一条 trace 的 messages，返回一个或多个 Langfuse score。"""
    message_count = sum(len(thread["messages"]) for thread in ctx.trace.threads)

    return EvaluationResult(
        scores=[
            Score(
                name="Message count",
                value=message_count,
                data_type="NUMERIC",
                comment="Messages across all threads of the trace.",
            )
        ]
    )
```

TypeScript 侧（trace scope，类型形参收窄 ctx）：

```ts
function evaluate(ctx: EvaluationContext<"trace">): EvaluationResult {
  const messageCount = ctx.trace.threads.reduce(
    (count, thread) => count + thread.messages.length,
    0,
  );

  return {
    scores: [
      {
        name: "Message count",
        value: messageCount,
        dataType: "NUMERIC",
        comment: "Messages across all threads of the trace.",
      },
    ],
  };
}
```

messages 的消息结构：每条消息有 `role`（`system` / `user` / `assistant` / `tool`）与 `parts`（`text`、`reasoning`、`tool-call`、`tool-result`、`file`、`data`、`custom`；Python 中 threads、messages、parts 是同键字典）。

**一个 evaluator 同时评 observation 与 trace**：按 target 类型分支（trace scope 下 `ctx.observation` 与 `ctx.experiment` 均未设置，只写 observation 的代码在 trace 上必然失败）：

```python
def evaluate(ctx: EvaluationContext) -> EvaluationResult:
    """按运行它的 rule 类型分别评 observation 或 trace。"""
    if ctx.target_type == "trace":
        has_answer = any(
            message["role"] == "assistant"
            for thread in ctx.trace.threads
            for message in thread["messages"]
        )
    else:
        has_answer = ctx.observation.output is not None

    return EvaluationResult(
        scores=[Score(name="Has answer", value=has_answer,
                      data_type="BOOLEAN",
                      comment=f"Scored one {ctx.target_type}.")]
    )
```

TypeScript 把函数类型标注为 `evaluate(ctx: EvaluationContext<"observation" | "trace">)`，`ctx.targetType === "trace"` 的分支检查会收窄类型。

**运行时约束**（官方数据）：

| 约束 | 限制 / 说明 |
|---|---|
| 语言 | Python 或 TypeScript；自托管下 Python 需要 `aws-lambda` 或 `external` dispatcher，`insecure-local` 仅支持 TS/JS |
| TS 语法 | 只能用可擦除（erasable）TypeScript 语法：类型标注和 interface 可以，enum、namespace、decorator、参数属性不行 |
| 依赖 | 仅语言标准库，**不支持第三方包**（需要第三方库就把逻辑放到自己基础设施里跑，再用 Scores via API/SDK 回写） |
| 网络 | **无网络出口**；所需数据必须都在 observation / experiment 上下文里 |
| 运行时长 | 必须 2 秒内完成 |
| 返回 | 至少返回一个 score |
| 源码大小 | < 256 KB |
| 派发负载 | 源码 + 所选变量 < 5.5 MB |
| 结果大小 | < 256 KB |

调试：每次执行同样生成一条 trace，按 `environment = langfuse-code-eval` 过滤（内部环境，默认视图隐藏），可看输入输出、实验上下文、延迟、日志与错误。超时通常意味着 2 秒内做不完或在尝试访问网络（网络请求被禁，可能表现为超时）。代码 evaluator 也可经稳定公开 API 创建（evaluator 端点接受 `type: "code"`）。

---

### 5.3 决策模型 evaluator（decision models）

决策模型 evaluator 让一个**决策模型**（decision model）对 observation 或 trace 回答**类型化问题**，而不是生成自由文本；每个问题写回一个 score。它比 LLM-as-a-Judge 便宜，适合不需要书面理由的高频判断；需要读"为什么失败"时用 judge，确定性检查用代码 evaluator。

三种问题类型与 score 的对应：

| 问题类型 | 产生的 Langfuse score | 示例 |
|---|---|---|
| **Choice** | categorical score，值为所选选项 | "这张工单该给哪个团队？" → `billing` / `technical` / `sales` |
| **Score** | numeric score，取期望等级 `0` 到 `levels - 1` | "顾客有多沮丧？" → `0` 平静 … `3` 愤怒 |
| **Yes / no** | numeric score，值为 `0` 到 `1` 的 `P(true)` | "这条消息在要求退款吗？" → `0.93` |

> 💡 Yes / no 的结果是**真值概率**而非硬标签，存为 0–1 的 numeric score 以保留校准信息；阈值在过滤或告警时再定（如 `>= 0.7`）。需要布尔就用两个选项的 Choice 问题。

搭建步骤：配好带决策模型的 LLM connection（Settings → LLM Connections）→ Evaluators 页 **New evaluator** → **Start from scratch** 选 **Decision model**，选连接与模型 → 按标准逐题添加问题（每题独立选类型、写指令、定义允许答案、命名 score；一次调用回答全部问题）→ 选 scope（trace scope 的 state 只有一个 `messages` 键读 trace messages）→ 映射输入 → 用样本测试（面板显示每题的概率分布、置信度与预估成本，Raw output 可看提供商请求）→ 保存建 rule。

实践要求与限制：

- 每个问题保持**原子性**：一题一个决策。"答案既正确又礼貌吗？"要拆成两题（同一次调用里跑）。
- 限制：每个 evaluator 1–50 个问题；Choice 每题 2–255 个取值唯一的选项；Score 2–10 个有序等级。
- 输入与问题经所选 connection 发给提供商，注意提供商条款与数据脱敏（masking）；输入大小与拒答行为取决于提供商。
- 提供商指引见官方 FAQ：Google AI Studio、OpenAI、System One 兼容模型、TypeSafe Jev。
- 实验、batch evaluation、API 创建（`type: "decision_model"`，Yes / no 在 API 里的类型为 `boolean`；trace rule 上 `messages` 键映射到 `threads` 源）都支持。
- 调试：每次运行在内部环境 `langfuse-llm-as-a-judge` 生成名为 `Execute evaluator: <evaluator name>` 的执行 trace；概率与置信度存放在 **score metadata**（提供商返回时），不在 score 值里。

### 5.4 人工标注：Annotation Queues

Annotation Queue 是给领域专家用的手动评估方法：按统一 schema 给 trace、observation 或 session 加 score 和评论。用途：人工探索应用结果、让领域专家给一部分数据打标、添加修正输出（corrections，记录模型"本应生成什么"）、以及为 judge 校准提供人工基准。

搭建与使用：

1. **创建 queue**：Human Annotation 页 → **New queue** → 选择该 queue 要用的 **Score Configs**（必选，queue 必须有 score config 定义打分维度）→ 命名、描述（可选）、指派用户（可选）。
2. **加入数据**：只接受 **trace、observation、session** 三种对象。批量：在 Tracing / Observations / Sessions 表格勾选 → **Actions → Add to queue** → 选 queue；单个：点 **Annotate** 下拉选 queue。**dataset item 不能直接进 queue**——想评审某个 dataset 的输出，先在它上面跑实验，实验产生的每个 item 都是带 observation 的 trace，从 observations 表选中后加进 queue 即可。
3. **处理 queue**：逐条在 Annotate 卡片上按维度打分 → **Complete + next** 进入下一条。
4. **键盘操作**：`→` / `←` 切换条目，`↑` / `↓` 移动 score 字段，`1`–`9` 选 categorical / boolean 字段的第 N 个选项，`Enter` 提交或展开下拉，`Esc` 离开文本框，`Cmd`/`Ctrl` + `Enter` 完成并前进，`?` 打开快捷键表。score 字段快捷键在 trace / observation / session 页的 Annotate 抽屉里同样可用。
5. **API 管理**：Annotation Queues 可通过公开 API（`/api/public/annotation-queues`）管理，便于自动化标注流程或自建标注工具。

### 5.5 通过 API / SDK 写入 score（scores via API/SDK）

当你的应用、管道或 CI 自己算出分数时，用 SDK 或 REST API 把 score 写进 Langfuse，挂到 trace、observation、session 或 dataset run 上。典型场景：用户反馈（点赞 / 点踩、星级）、guardrail 结果、外部评估框架、自定义评估管道。

**Python SDK（v5）**——三种写法：

```python
from langfuse import get_client

langfuse = get_client()

# 方法 1：底层方法
langfuse.create_score(
    name="correctness",
    value=0.9,
    trace_id="trace_id_here",
    observation_id="observation_id_here",  # 可选
    data_type="NUMERIC",                   # 可选，不填会推断
    comment="Factually correct",           # 可选
)

# 方法 2：在上下文里给当前 observation / 当前 trace 打分
with langfuse.start_as_current_observation(as_type="span", name="my-operation") as span:
    span.score(name="correctness", value=0.9, data_type="NUMERIC",
               comment="Factually correct")
    span.score_trace(name="overall_quality", value=0.95, data_type="NUMERIC")

# 方法 3：经当前上下文打分（无需持有对象引用）
with langfuse.start_as_current_observation(as_type="span", name="my-operation"):
    langfuse.score_current_span(name="correctness", value=0.9,
                                data_type="NUMERIC", comment="Factually correct")
    langfuse.score_current_trace(name="overall_quality", value=0.95,
                                 data_type="NUMERIC")
```

**JS/TS SDK（v6）**：

```ts
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

langfuse.score.create({
  id: "unique_id", // 可选，可作幂等键用于后续更新
  traceId: message.traceId,
  observationId: message.generationId, // 可选
  name: "correctness",
  value: 0.9,
  dataType: "NUMERIC", // 可选，不填会推断
  comment: "Factually correct",
});

// 短生命周期环境必须 flush
await langfuse.flush();
```

**REST API**（批量请求体是数组）：

```bash
curl -X POST https://cloud.langfuse.com/api/public/scores \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "traceId": "trace_id_here",
      "observationId": "observation_id_here",
      "name": "correctness",
      "value": 0.9,
      "dataType": "NUMERIC",
      "comment": "Factually correct"
    }
  ]'
```

**session 级 score**：只传 `session_id` / `sessionId`（不传 traceId / observationId），用于评整段会话。

**浏览器端写入**：score 在前端产生（点赞、星级等用户反馈）时用 `@langfuse/browser`：

```bash
npm install @langfuse/browser
```

```ts
import { LangfuseBrowserClient } from "@langfuse/browser";

const langfuse = new LangfuseBrowserClient({
  publicKey: process.env.NEXT_PUBLIC_LANGFUSE_PUBLIC_KEY!,
  baseUrl: process.env.NEXT_PUBLIC_LANGFUSE_BASE_URL, // 可选，默认 https://cloud.langfuse.com
});

await langfuse.score({
  traceId: message.traceId,
  observationId: message.generationId, // 可选
  id: `user-feedback-${message.traceId}`, // 可选，幂等键
  name: "user-feedback",
  value: 1, // 1 正面，0 负面
  dataType: "BOOLEAN",
  comment: "Helpful answer", // 可选
});
```

浏览器 SDK 每条 score 立即发送到 `POST /api/public/scores`（JS/TS SDK v5 及更早版本走摄取 API），成功后返回 `{ id }`，**不需要 flush()**。应给浏览器使用一个只带 **Scores ingestion 权限**的专用 API key。

各数据类型的取值要求（SDK 与 API 一致）：

| 类型 | value 要求 |
|---|---|
| `NUMERIC` | float |
| `CATEGORICAL` | 字符串 |
| `BOOLEAN` | float `0` / `1`；**必须显式传 `data_type="BOOLEAN"`**，否则数值会被推断为 NUMERIC |
| `TEXT` | 字符串，1–500 字符 |

高级规则：

- **推断**：不传 `dataType` 时会自动推断（字符串 → CATEGORICAL 或 TEXT，数值 → NUMERIC；提供 `configId` 时按 config 推断）。categorical 若提供了 config，会同时生成数值映射。
- **防重复 / 更新**：同名 score 允许在同一 trace 上重复（用于追踪演变或多条用户反馈）。score 由 `id`、`name`、日期（`toDate(timestamp)`）三元组标识——三者**全部**一致才会覆盖旧值，只 id 相同不够，任何差异都会产生新 score。要覆盖就创建稳定的幂等键（如 `trace_id-score_name`，Python 传 `score_id`，JS 传 `id`），并保持 name 与 timestamp 不变。**不要发部分字段更新**指望服务端合并——该行为已废弃并将移除，始终发送完整 score。
- **SDK API 形态变化**：从 Python SDK v5 / JS SDK v6 起，`api.scores.create` 接收 score **列表**，读取改用 `api.scores.get_many` / `api.scores.getMany`。

### 5.6 在 UI 手动打分（scores via UI）

团队成员直接在 trace / observation / session 详情页打分，是多人协作的人工评估方式；更大批量走 Annotation Queues。价值在于：多人多专业背景交叉复核、用统一 score config 保证口径一致、以及为其它 score 提供人工基准、从生产日志里精选高质量数据。

流程：先在 Project Settings → Scores / Evaluation 建 **Score Config**（UI 打分的前置条件）→ 在详情页点 **Annotate** → 选择要用的 score configs → 填值（可加 comment，自动保存）→ 在详情页 **Scores** 标签查看。

实验结果同样可以人工标注：在 UI 或 SDK 跑完实验后，从实验 compare 视图直接 annotate 每个 item（保留输入、输出与自动评分的上下文），汇总指标随人工分数实时更新——这常常是"把实验答案交给 QA 团队评审"的落点。

---

## 6. Evaluator 与 Rule 的配置流程（生产流量）

把前面所有方法串成一条可上线的路径。managed evaluator（LLM-as-a-Judge、决策模型、代码 evaluator）的 UI 流程完全一致：

1. **前置**：埋点侧保证 observation 命名稳定、类型正确、所需字段齐全（见第 11 节与[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)）；LLM-as-a-Judge 与决策模型还需 LLM connection（Enterprise 功能，见 5.1 节）。
2. **创建 evaluator**：Evaluators 页 → **New evaluator** → 选模板或从零开始，按 5.1–5.3 节各自步骤定义。
3. **选 scope 并过滤样本**：右侧 **Evaluate** 下选 Observations 或 Traces（scope 创建后固定），过滤出有代表性的生产数据。
4. **映射变量 / 编写 ctx 读取逻辑**：judge 与决策模型做变量映射；代码 evaluator 在 `ctx` 里读数据。
5. **在样本上测试并迭代**：跑单条样本，核对 score、reasoning / 概率分布、数据形状，直到结果符合预期。
6. **保存并挂 rule**：保存后把测试用的过滤器转成 rule，或挂到已有 rule。rule = filter + 采样率 + 一个或多个 evaluator。保存对话框会展示过去 7 天的匹配量；LLM-as-a-Judge 还会显示预估成本——嫌贵就调低采样率。需要回填时选择 "Also run on past observations"。
7. **验证**：新进来的匹配 observation / trace 开始收到 score。打开一条被打分的 observation / trace 检查值与 judge 理由；再在 Score Analytics 或自定义仪表盘里确认指标走势（见第 9 节与《09 · 监控告警与反馈闭环》）。

**图 7-3：evaluator + rule 给生产流量打分的执行路径**

```mermaid
sequenceDiagram
  autonumber
  participant App as 应用服务
  participant LF as Langfuse（摄取与规则）
  participant Worker as Worker（执行 evaluator）
  participant LLM as LLM 连接（判官模型）
  App->>LF: OTLP 摄取 observation（含 input/output/metadata）
  LF->>LF: 规则检查 filter 与采样率
  alt 命中 filter 且采样命中
    LF->>Worker: 评估任务入队（scope 已在创建时固定）
    Worker->>LLM: 渲染 judge prompt 并调用模型
    LLM-->>Worker: 返回结构化 score 与 reasoning
    Worker->>LF: 写入 score（source=EVAL）
  else 未命中 filter 或未命中采样
    Note over LF: 不评估，不产生 score
  end
  Note over App,Worker: trace rule 则等 trace 停止接收 observation 后评估一次
```

> 🖼️ 静态图：[PNG](diagrams/07-03-evaluator-rule-execution.png) ｜ [SVG](diagrams/07-03-evaluator-rule-execution.svg)



看这张图要注意：评估发生在 Langfuse 的 worker 上而不是你的应用里；每次执行都会留一条 `langfuse-llm-as-a-judge`（代码 evaluator 为 `langfuse-code-eval`）环境的执行 trace，且 Langfuse **从不评估自己 evaluator 产生的 trace**，不会出现评估套评估的放大。

成本控制三板斧（官方建议）：用采样只评一部分流量；优先评关键 observation 而不是整条 trace；简单评估选便宜的 judge 模型。配合 evaluator 级告警（evaluator 页 → **Add alert**）：score 阈值告警对 numeric / boolean 默认按 1 天平均值、categorical 按 1 天计数（代码 evaluator 取第一个非 text 的 score 输出）；cost 阈值告警盯单个 judge evaluator 或全部 evaluator 的花费。evaluator 测试运行的消耗会自动排除。告警通道与配置详见[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)。

---

## 7. LLM-as-a-Judge 校准

Judge 就是你写的一个 prompt，而 prompt 在被验证之前和其它任何 prompt 一样不可信。**Judge 校准（judge calibration）**回答一个问题：它打分的方式和你打分的方式一致吗？

### 7.1 校准的基本原理

- 建一个**校准数据集**：一批场景（dataset item），每个 item 包含待评内容和你期望 judge 给出的 label（ground truth）。
- 把要测的 judge prompt 存进 Prompt Management（想与生产 prompt 隔离，可放 `evaluator-prompts/` 之类的文件夹或独立项目）。
- 校准运行本质上是一次 **Langfuse 实验**：对每个 dataset item 执行 judge prompt，得到两个 label——judge 给的分和你的期望分——然后对比一致率。一致率越高，judge 与你的判断越对齐。
- 官方 Langfuse Agent Skill 内置了 judge-calibration 工作流：simple 模式报一个准确率（judge 与你一致的百分比）；advanced 模式报完整混淆矩阵（precision、recall、F1、TPR、TNR），适合类别极不均衡或高风险自动化场景。
- 每个类别都要至少覆盖一次：假设故障率只有 10%，一个永远回 pass 的 judge 也能达到 90% 一致率——这不能说明它是好 judge。

### 7.2 校准流程

**图 7-4：LLM-as-a-judge 校准闭环**

```mermaid
flowchart TD
  A["标注 10–50 个真实样本（人工给 label）"] --> B["建校准数据集：item = 场景 + 期望 label"]
  B --> C["把 judge prompt 存入 Prompt Management"]
  C --> D["跑校准实验：judge 对每个 item 打分"]
  D --> E["对比预测与 ground truth：一致率 / 混淆矩阵"]
  E --> F{"一致率达标？"}
  F -->|"否，逐条分析不一致案例"| G["针对性修改 judge prompt（rubric / 示例）"]
  G --> D
  F -->|"是"| H["批准上线：evaluator + rule 挂到生产流量"]
  H --> I["持续抽查：Annotation Queue 人工标注，Score Analytics 对比"]
```

> 🖼️ 静态图：[PNG](diagrams/07-04-judge-calibration-loop.png) ｜ [SVG](diagrams/07-04-judge-calibration-loop.svg)



看这张图要注意：校准不是一次性的门禁，最后一个节点是持续动作——judge 上线后仍要定期抽查它与人工标注的一致率，防止漂移和 Goodhart 现象（见第 8 节）。

落地步骤（对应官方 calibration 指南）：

1. **建 ground-truth dataset**：例如 `escalated-not-escalated-scenarios`，每个 item 放一段客服对话和期望 label（`escalated` / `not_escalated`）。
2. **把 judge prompt 加入 Prompt Management**。
3. **让带 Langfuse skill 的编码 agent 执行校准**（skill 底层用 Langfuse CLI，读取 `LANGFUSE_PUBLIC_KEY`、`LANGFUSE_SECRET_KEY`、`LANGFUSE_BASE_URL`）：它会先问你要 simple 还是 advanced 模式，然后用 Experiments SDK 写脚本跑实验（run 出现在 Experiments UI，每个 dataset item 一条含 judge 输出的 trace），最后返回校准报告。
4. **迭代 prompt**：报告会给出不一致案例的原文、你的 label 与 judge 的理由。按案例改 judge prompt（可手动改，也可让 agent 借助 CLI 直接改），重跑校准。官方示例中一次 35 条数据、单个 FN 的校准给出这样的结论：指标过硬且偏向"不误报"即可上线，但依赖"抓住每一次升级"的决策要先解决规则冲突再重跑确认。
5. **上线后持续验证**：让评审人在 Annotation Queue 里对生产流量的样本打分，然后在 Score Analytics 里对比人工分与 judge 分。

上线后的一致率度量不需要自建脚本：**Score Analytics 的 Human vs AI agreement**（下一节）直接给 Cohen's Kappa、F1 和混淆矩阵。

## 8. 如何选择评估指标

不知道该评什么时，先别搭 evaluator。Langfuse Academy 的两页指南（Choosing what to evaluate、Writing good evaluators）给出了一套可直接照做的流程。

### 8.1 三种角色的指标

| 角色 | 回答的问题 | 典型来源 |
|---|---|---|
| **Goal metrics** | 我们要构建的东西质量在提升吗？ | 错误分析、产品目标 |
| **Guardrails** | 有没有退步到"绝对不能坏"的东西？ | 需求、合规、历史事故 |
| **Operational metrics** | 花了多少钱、每小时多少请求？ | Tracing 免费获得 |

好的配置是三者混用；**指标越少越好**——每个指标都意味着一个要运行和维护的 evaluator / dataset，而且"当一切都重要时，就没有东西重要"。指标集是活文档：定期人工抽看 trace，发现评估没覆盖的新失败模式，也淘汰不再重要的指标。

### 8.2 指标候选从哪来

1. **观察到的失败（主要来源）**：走结构化的 error analysis 流程。原则：**为发现的错误写 evaluator，不要为想象中的错误写 evaluator**。现成的指标目录（幻觉、毒性、helpfulness）适合探索，但要按你的产品失败方式裁剪。
2. **目标与硬约束**：合规、安全、格式契约从第一天就要有 evaluator——它们通常是 guardrail。

从零起步的做法（官方建议）：先用两个通用 score 引导——一个描述"发生了什么、哪里不对"的自由文本 note，一个整体 pass/fail；读 30–50 条 trace，把 note 聚类成命名的失败类别，再为每类建一个 boolean score。这就是 error analysis。

### 8.3 哪些候选值得留

- **一次性修复 vs 泛化问题**：一个 prompt 改动就能解决的失败（输出不是合法 JSON、日期格式错、在纯文本渠道用了 markdown、机器人没声明自己是 AI），改掉就好，**不要留指标**；只有当 prompt 改动解决不了、需要长期跟踪失败模式时才保留指标（如答案是否被检索上下文支持、是否真的回答了用户请求、agent 是否选对工具并传对参数）。
- **每个指标绑定一个决策**：对每个候选问"这个指标动了我要做什么——阻止部署？回滚 prompt？立项调查？"没有行动变化的指标就是噪声（官方举的反例：会话长度双向波动无法单独行动；OpenAI 收据处理案例中商户名提取错误率 85% 但与审计决策无关，遂停止跟踪）。
- **算预算**：代码 evaluator 几乎免费；决策模型每次调用花钱但通常远低于 judge，且一次调用答多题；LLM-as-a-judge 又贵又难维护。不重要又贵的指标直接砍。

### 8.4 如何写一个好的 evaluator

- **优先确定性**：如果被评估的东西在系统里可见（写了行、关了工单、下了单），或能和事先保存的期望输出比对，就用代码 evaluator——毫秒级、近零成本、同样输入永远同样结论。"验证的不对称性"：很多事产出难、校验便宜，一旦有人准备了期望输出，之后每次评估都是廉价的确定性检查。
- **决策模型 vs judge**：可能答案事先已知、下游只需要结论（仪表盘、告警、过滤）→ 决策模型，便宜到可以全量评生产流量；需要读失败原因、标准需要多步推理 → LLM-as-a-judge。
- **不要造"上帝 evaluator"**：一个 judge 同时评准确性、语气、完整度（1–10 分）会得到一个不知道该修什么的分数。一个失败模式一个 evaluator；模型型 evaluator 越窄越容易做准。多个互斥结果用**一个** categorical evaluator 选一个标签（`resolved` / `abandoned` / `handed_off`），不要搞多选或一堆重叠的二元指标。
- **看行动而不看台词**：agent 可以说"您的 200 美元退款已处理"而退款根本不存在。能查状态就查状态（退款表），Anthropic 的规则：**评估环境里的结果，而不是 transcript 里的声明**。
- **输出优先二元或类别**：pass/fail 可精确统计抓漏与误报（这是后续验证的基础），而"7 分对不对"无从检验；量表连人都不稳定，模型还有"幸运数字"偏好（如 GPT-3.5 偏爱 7）。
- **写 judge prompt 前先标注真实案例**：标准是靠批改案例学出来的（criteria drift）。取 10–20 个真实案例逐个标注并写一句理由，通常足够撑起一个稳健的 judge；做过 error analysis 的话材料已经有了。
- **Judge prompt 按"新同事能照着得出同样结论"的标准写**，五段式：① 上下文（应用做什么、领域知识）；② 一条精确的标准，包括要忽略什么（"回复必须只陈述上下文中存在的事实；编造具体时间 / 价格 / 可租状态即 fail；忽略格式问题"）；③ 2–4 个带理由的标注示例（pass 与 fail 混合；这一段是可选的，任务简单时可以省略）；④ **先写理由再下结论**（reasoning-first 可测量地提高 judge 准确率，理由也是你不同意结论时第一要看的东西）；⑤ 给 judge 明确的出路（信息不足时答 `unknown` 而不是猜）。
- **用留下的标注案例验证 judge**：这正是第 7 节的校准流程；偶尔你会发现自己当初的 label 才是错的——这也是校准的产出之一。

## 9. Score 分析

Score Analytics（当前为 **beta**）提供零配置的分数分析：项目导航 **Scores → Analytics** 标签。

- **单 score 分析**：统计卡（总数、mean/mode、标准差）、Distribution 图、Trend Over Time 趋势图；支持 Traces / Observations / Sessions / Dataset Run Items 四类对象与任意时间范围。
- **双 score 对比**（必须同数据类型）：matched 数量（挂在同一父对象上的配对）、相关系数（Pearson / Spearman）、误差（MAE / RMSE，numeric）、一致率（Cohen's Kappa、F1、Overall Agreement，categorical / boolean），以及热力图——对角线强 = 一致性好，反对角线 = 负相关，散乱 = 低对齐。
- **典型用法**：验证两个 judge（如 GPT-4 vs Gemini）是否一致；**人工标注 vs AI 评估一致率**（`quality-CATEGORICAL-ANNOTATION` vs `quality-CATEGORICAL-EVAL`，Kappa 0.85 即"几乎完全一致"；一致率低就回第 7 节重新校准）；负相关发现（用工具越多次幻觉越少）；评估覆盖率（matched 远小于单个计数说明覆盖有缺口）；发布前后质量回归。
- **限制**：最多同时比较两个 score；只能同类型比较；查询预期超过 10 万条 score 时自动随机采样（有可见提示，可用时间范围或对象类型过滤收窄）。

TEXT score 因无法聚合比较而**不受** Score Analytics 支持。需要自定义指标、复杂对比或对外监控时，用自定义仪表盘与 Metrics API——详见[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)；程序化读取 score 的 API 见[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)。

## 10. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 打点时已知的类别用 tag，事后评估用 score | tag 创建后不可改；score 可随时加且可聚合 | Scores overview |
| 2 | 能确定性判断就不用模型型 evaluator | 代码 evaluator 近零成本、毫秒级、结论可复现 | Writing good evaluators |
| 3 | 一个失败模式一个 evaluator，输出优先二元 / 类别 | 窄 evaluator 更容易做准；pass/fail 可被统计验证，量表不可 | Writing good evaluators |
| 4 | 评环境里的结果，不评 transcript 里的声明 | agent 会声称已执行而实际未执行 | Writing good evaluators |
| 5 | 写 judge prompt 前先标注 10–20 个真实案例 | 标准是批改案例学出来的（criteria drift） | Writing good evaluators |
| 6 | judge 上线前先校准，且每类结果至少覆盖一次 | 全 pass 的 judge 也能有 90% 表面一致率 | LLM-as-a-judge、calibration 指南 |
| 7 | 为观察到的失败写 evaluator，不为想象中的失败写 | 指标目录是通用质量，未必匹配你的失败方式 | Choosing what to evaluate |
| 8 | 每个指标绑定一个决策（拦部署 / 回滚 / 立调查） | 无行动变化的指标是噪声 | Choosing what to evaluate |
| 9 | observation 命名当 API 对待：动词开头、无动态值、不嵌模型名 | 改名会让 evaluator / 仪表盘 / 保存的过滤器静默失效 | Observability best practices |
| 10 | 用 rule 的 filter + 采样控制 judge 量与成本 | 官方不提供每分钟限流或定时执行表；量控靠 rule 的 filter 与采样 | LLM-as-a-Judge、Evaluate Production Traffic |
| 11 | judge 模型必须支持结构化输出（JSON schema） | 保存时校验不通过会报 Model configuration not valid for evaluation | LLM-as-a-Judge |
| 12 | 决策模型每题只问一个决策 | 多决策一题会互相干扰；一次调用仍可答多题 | Decision model evaluators |
| 13 | 用 `propagate_attributes()` 把 tags / userId 等传播到 observation | evaluator 按 observation 上的属性过滤，不会回查父 trace | observation-eval-not-executing FAQ |
| 14 | 给可能重复写入的 score 设置稳定幂等键（`id` + 固定 name + 日期） | 三元组全匹配才覆盖，否则产生重复 score | Scores via API/SDK |
| 15 | BOOLEAN score 显式传 `data_type="BOOLEAN"` | 数值默认会被推断成 NUMERIC | Scores via API/SDK |
| 16 | 浏览器反馈用 `@langfuse/browser` + 仅 Scores ingestion 权限的专用 key | 最小权限；前端不应持有 secret key | Scores via API/SDK、RBAC |
| 17 | 人工标注前先建 Score Config，团队统一打分口径 | UI 标注与 Annotation Queue 的硬前置；保证分数可比较 | Scores via UI、manage-score-configs FAQ |
| 18 | 代码 evaluator 保持确定性、无网络、2 秒内完成 | 运行时禁第三方库与网络，超时即失败 | Code evaluators runtime constraints |
| 19 | 长会话一条 trace 一轮 / 一任务，用 session 串起来 | 超 1,000 条 generation 或 100 万字符 messages 的 trace 会被 trace 评估跳过 | trace-has-no-messages FAQ |
| 20 | 从 v3 迁移时新建 evaluator 一律 observation 级（或 v4 trace evaluations） | legacy trace evaluator 在 Cloud 已随 v4 切换停止产出 | llm-as-a-judge-migration FAQ |
| 21 | 重跑失败评估用原始业务数据，不跑 evaluator 自己的执行 trace | batch evaluation 可对已有 score 的对象重复打分，选错数据会污染 | LLM-as-a-Judge（rerun failed evaluations） |
| 22 | 指标集保持精简并定期修剪 | 每个指标都有运行维护成本；长期 100% 的 score 不再携带信息 | Choosing what to evaluate |

## 11. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| Observation evaluator 挂了 rule 但不出分 | 数据不是 OTel 版 SDK 摄取（Python v2 / JS v3 或 legacy `/api/public/ingestion`） | 换 Python v3+ / JS v4+ SDK 或直连 OTEL；自定义管道按迁移指南发 `/api/public/otel` |
| rule 显示有匹配但 evaluator 报错 | trace 级属性（tags / userId / metadata）只写在 trace 上，observation 上没有 | 在代码里用 `propagate_attributes()` / `propagateAttributes()` 提前传播，再建 rule |
| rule 完全无匹配且无报错 | filter 与实际数据不符：observation name 不精确、type 选错（LLM 调用应为 `GENERATION`）、tag / metadata 值不精确 | 打开 rule 检查匹配样本；到 UI 里核对 observation 的真实 name / type / 属性值 |
| evaluator 报错而不是打分 | 变量映射引用了 observation 上不存在的字段（所有映射都是必填） | 用 rule 匹配的样本测试 evaluator；收紧 filter 或改映射到必然存在的字段 |
| judge evaluator 显示 blocked / 不运行 | LLM connection 的 key 失效，或模型不支持结构化输出 | Settings → LLM Connections 检查 key 与模型；修复后重新激活 evaluator |
| 保存 evaluator 报 `Model configuration not valid for evaluation.` | 模型或前置代理不支持结构化输出 / 模型名不存在 / key 或 base URL 错误 | 换支持 JSON schema 的模型或绕过剥参数的代理；按提供商错误文本修连接 |
| 大量执行处于 Delayed / Error | 判官模型限流（429）或配额耗尽 | 等待计划内重试；配额类错误先恢复配额，再重新激活 evaluator 并 batch evaluation 重跑受影响数据 |
| trace rule 不出分 | trace 仍在接收 observation（默认等 10 分钟）；或采样率太低；或 trace 无 messages | 了解 Idle time 机制（可改 60–3600 秒）；核对采样；给 LLM 调用记 `generation` 并写 input/output |
| trace 测试面板显示 `This trace cannot be evaluated` | trace 没有 messages：没有 generation、generation 的 input/output 为空（写到了父 span 上）、或超过 1,000 条 generation/tool observation | 按 messages FAQ 修复埋点；超大 trace 拆分成多 trace + session |
| 自托管代码 evaluator 报 `Code eval dispatcher is not configured` | 生产构建下 `LANGFUSE_CODE_EVAL_DISPATCHER` 无默认值 | 在 web 与 worker 两个容器上设置 dispatcher（`aws-lambda` / `external` / `insecure-local`）并重启 |
| 代码 evaluator 超时 | 逻辑超 2 秒或尝试访问网络 | 去掉网络调用与重循环；减小所选 input/output/metadata；需要第三方库就移到自己的管道 + Scores via API/SDK |
| 出现意外的重复 score | 同名重复写入是默认行为；或幂等键三元组未全部匹配 | 用稳定 `id`（Python `score_id`）+ 固定 name + 同日时间戳；发送完整 score 而非部分更新 |
| v3 升级后旧 trace evaluator 全部停摆 | Cloud 上旧评估自 2026-11-16 起停止产出结果；或升级 SDK 后 trace input/output 不再自动写入 | 按 Evaluation 页升级向导迁移到 observation 级；过渡期用 `set_current_trace_io()` 等废弃方法喂数（SDK v5/v6 已移除，需尽快迁移） |
| 升级后同一指标分数数量翻倍 | observation 级 evaluator 对每条匹配 observation 各出一个 score | 用 name / type / `isRootObservation = true` 收窄过滤器，恢复每 trace 一个 score |
| 想把 dataset item 加进 Annotation Queue 加不进去 | queue 只收 trace / observation / session | 先在该 dataset 上跑实验，再把实验运行的 observation 加进 queue |
| Score Analytics 数字对不上全量 | 超过 10 万条 score 时自动采样 | 看采样提示；用时间范围或对象类型过滤收窄分析 |

## 参考来源

- [Evaluation Overview](https://langfuse.com/docs/evaluation/overview)
- [Evaluation Core Concepts](https://langfuse.com/docs/evaluation/core-concepts)
- [Evaluate Production Traffic](https://langfuse.com/docs/evaluation/get-started/evaluate-production-traffic)
- [Evaluate Experiments](https://langfuse.com/docs/evaluation/get-started/evaluate-experiments)
- [LLM-as-a-Judge](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge)
- [Code evaluators](https://langfuse.com/docs/evaluation/evaluation-methods/code-evaluators)
- [Decision model evaluators](https://langfuse.com/docs/evaluation/evaluation-methods/decision-models)
- [Annotation Queues](https://langfuse.com/docs/evaluation/evaluation-methods/annotation-queues)
- [Scores via API/SDK](https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk)
- [Manual Scores via UI](https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-ui)
- [Scores Overview](https://langfuse.com/docs/evaluation/scores/overview)
- [Scores Data Model](https://langfuse.com/docs/evaluation/scores/data-model)
- [Score Analytics](https://langfuse.com/docs/evaluation/scores/score-analytics)
- [Evaluation Troubleshooting and FAQ](https://langfuse.com/docs/evaluation/more/troubleshooting-and-faq)
- [LLM Connections](https://langfuse.com/docs/administration/llm-connection)
- [How to calibrate your LLM-as-a-judge with the Langfuse skill](https://langfuse.com/guides/llm-as-a-judge-calibration-skill)
- [Choosing what to evaluate](https://langfuse.com/academy/evaluate/choosing-what-to-evaluate)
- [Writing good evaluators](https://langfuse.com/academy/evaluate/writing-evaluators)
- [Upgrade trace-level evaluators](https://langfuse.com/faq/all/llm-as-a-judge-migration)
- [Why is my observation-level evaluator not executing?](https://langfuse.com/faq/all/observation-eval-not-executing)
- [Why is my trace evaluator not running?](https://langfuse.com/faq/all/trace-evaluation-not-running)
- [Why does my trace have no messages?](https://langfuse.com/faq/all/trace-has-no-messages)
- [How to use Langfuse-hosted Evaluators on Dataset Runs?](https://langfuse.com/faq/all/langfuse-evaluators-on-dataset-runs)
- [Can I add dataset items to an annotation queue?](https://langfuse.com/faq/all/dataset-items-annotation-queue)
- [How to create and manage Score Configs](https://langfuse.com/faq/all/manage-score-configs)
- [What are scores in Langfuse and when should I use them?](https://langfuse.com/faq/all/what-are-scores)
- [Why do code evaluators fail with "Code eval dispatcher is not configured"?](https://langfuse.com/faq/all/code-eval-dispatcher-not-configured)
- [Langfuse v4 is live（changelog）](https://langfuse.com/docs/v4)
- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Langfuse Glossary](https://langfuse.com/docs/glossary)
