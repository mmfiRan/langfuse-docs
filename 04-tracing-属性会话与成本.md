# 04 · Tracing 属性、会话与成本

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md) ｜ **下一章**：[《05 · Integrations 集成选型指南》](05-integrations-集成选型指南.md)

## 本章导读

1. 本章定位：v4 observations-first 模型下，属性到底存在哪里
2. 属性总览与传播机制
3. Sessions：把多轮对话串起来
4. Users：按用户看成本与质量
5. Tags 与 Metadata：怎么选、怎么用
6. Environments：区分生产与测试数据
7. Releases 与 Versioning：度量每次变更
8. Token 与成本追踪
9. Trace ID 与分布式追踪
10. 脱敏（Masking）
11. 在界面与 API 里检索
12. 数据不可变性与事后更正
13. 最佳实践清单
14. 常见坑与排错

## 1. 本章定位：属性到底存在哪里

[第 3 章](03-tracing-埋点指南.md)讲的是"怎么把 observation（观测记录）记下来"；本章讲的是"怎么给它们加上可检索、可聚合的维度，并把成本算清楚"。Langfuse 把 OpenTelemetry span 称作 observation；一条 trace（一条请求或一次操作的完整记录）就是共享同一个 `trace_id` 的全部 observation。

v4 数据模型是 **observations-first** 的，这直接决定了属性存放的位置：

- Langfuse 服务端只维护**一张 observations 表**。每一行 = 一个 observation 自己的数据（`input`、`output`、`type`、`name`、耗时等）**加上一份 trace 级属性的拷贝**（`user_id`、`session_id`、`tags`、`metadata`、`version`、`release`、`environment`）。SDK 会自动完成传播与复制，这让"按用户算成本""按会话过滤"这类查询不需要跨表 join。
- 整体 `input`/`output` 放在**根 observation**（没有父级的顶层 observation）上；trace 级 input/output 在 v4 已废弃，UI 里 trace 列表展示的输入输出就是根 observation 的。打开 Observations 表时，Langfuse 对使用 Python SDK ≥ 4.7.0 / JS/TS SDK ≥ 5.4.0（或带 `x-langfuse-ingestion-version: 4` 头的 OTel 导出）的项目，默认应用 `Is Root Observation = true` 过滤，先看到应用入口，再逐层下钻。

**图 4-1：Session → Trace → Observation 的属性归属**

```mermaid
classDiagram
    direction LR
    Session "1" o-- "n" Trace
    Trace "1" o-- "n" Observation
    Observation <|-- Generation

    class Session {
        +session_id
        +environment
    }
    class Trace {
        +trace_id
        +trace_name
    }
    class Observation {
        +id
        +trace_id
        +parent_observation_id
        +type
        +name
        +input
        +output
        +metadata
        +version
        +user_id
        +session_id
        +tags
        +environment
    }
    class Generation {
        +model
        +model_parameters
        +usage_details
        +cost_details
    }
```

> 🖼️ 静态图：[PNG](diagrams/04-01-attribute-ownership.png) ｜ [SVG](diagrams/04-01-attribute-ownership.svg)



看这张图要注意两点：Observation 上的 `user_id`、`session_id`、`tags`、`environment` 不是每个 observation 单独设置的，而是 trace 级属性被 SDK 复制到每一行；`model`、`usage_details`（token 用量）、`cost_details`（美元成本）只存在于 type 为 `generation` 或 `embedding` 的 observation 上，是第 8 节成本计算的原料。

## 2. 属性总览与传播机制

### 2.1 属性一览

| 属性 | 含义 | 可变性（摄取后） | 如何设置 | 典型用途 |
|---|---|---|---|---|
| `session_id` | 把同一次用户交互的多个 trace 分组为 session（会话） | 不可更新 | `propagate_attributes(session_id=...)` / `propagateAttributes({ sessionId: ... })` | 会话回放、会话级评估 |
| `user_id` | 触发该 trace 的终端用户标识（用户名、邮箱或任意唯一 ID） | 不可更新 | `propagate_attributes(user_id=...)` / `propagateAttributes({ userId: ... })` | 用户视图、按用户拆分成本与质量 |
| `tags` | 字符串标签集合，每个标签最长 200 字符，超长会被丢弃 | 不可变，必须在创建时设置，UI 里不能事后增改 | `propagate_attributes(tags=[...])` / `propagateAttributes({ tags: [...] })` | 按功能、API 端点、工作流过滤与分组 |
| `metadata` | 键值对，承载任意结构化上下文 | 不可更新 | `propagate_attributes(metadata={...})` 或单个 observation 的 `.update(metadata=...)` | 请求上下文、评估上下文、检索上下文、原始载荷 |
| `environment` | 部署环境（如 `production`、`staging`、`development`） | 环境一旦创建即持久存在，UI 不能删除或改名 | `LANGFUSE_TRACING_ENVIRONMENT`、客户端构造参数、Python 亦可用 `propagate_attributes(environment=...)` | 隔离生产与测试数据，跨环境对比 |
| `release` | 应用整体版本，常用语义化版本号或 git commit hash | 不可更新 | 客户端构造参数 `release=...`、环境变量 `LANGFUSE_RELEASE`、主流平台自动识别 | 解释"为什么指标在部署后变化" |
| `version` | 单个 observation（同一 `name`）的组件版本 | 不可更新 | `propagate_attributes(version=...)` 或创建 observation 时传 `version` 参数 | 对某条链路 / prompt 的 A/B 对比 |
| `model` / `usage_details` / `cost_details` | 仅 `generation` 与 `embedding` 有：模型名、token 用量、美元成本 | 不可更新 | 创建 generation 时传参，或之后 `.update(...)` 补写（仍在摄取前） | 成本计算与拆分（见第 8 节） |

> ⚠️ 上表"不可更新"指数据已被 Langfuse 摄取之后。trace/observation 在摄取后不可变，重发同 `id` 的事件不会可靠地覆盖旧数据（详见第 12 节）；只有 score 可以按规则覆盖。

### 2.2 统一入口：propagate_attributes / propagateAttributes

Python 与 JS/TS 都通过一个上下文传播函数一次性设置 trace 级属性。Python 用 `propagate_attributes()`，JS/TS 用 `propagateAttributes()`。放在请求处理的最外层，嵌套的所有 observation 自动继承。

**Python SDK**

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="user-workflow"):
    with propagate_attributes(
        user_id="user_123", session_id="session_abc",
        metadata={"experiment": "variant_a"}, version="1.0",
        environment="staging",  # Python SDK 中是第一等环境字段，映射到 langfuse.environment
        trace_name="user-workflow",
    ):
        with langfuse.start_as_current_observation(as_type="generation", name="llm-call"):
            pass  # 这个 generation 自动带上上面全部属性
```

配合 `@observe()` 装饰器时，在函数体开头调用 `propagate_attributes(...)`，内层 `@observe` 函数自动继承这些属性。

**JS/TS SDK**

```ts
import { startActiveObservation, propagateAttributes, startObservation } from "@langfuse/tracing";

await startActiveObservation("user-workflow", async () => {
  await propagateAttributes(
    {
      userId: "user_123",
      sessionId: "session_abc",
      metadata: { experiment: "variant_a", env: "prod" },
      version: "1.0",
      tags: ["checkout"],
      traceName: "user-workflow",
    },
    async () => {
      const generation = startObservation("llm-call", { model: "gpt-4" }, { asType: "generation" });
      generation.end();
    }
  );
});
```

要点：

- Python SDK 的 `environment` 参数映射到第一等字段 `langfuse.environment`，而不是塞进 trace metadata；JS/TS SDK 的 `propagateAttributes` 不含 `environment`，环境要在 `LangfuseSpanProcessor({ environment: ... })` 或 `LANGFUSE_TRACING_ENVIRONMENT` 里配置（见第 6 节）。
- 也可以只给单个 observation 加 metadata，不影响子级：Python 用 `root_span.update(metadata=...)` 或 `langfuse.update_current_span(metadata=...)`；JS/TS 用 `span.update({ metadata: ... })` 或 `updateActiveObservation({ metadata: ... })`（第 5.2 节有示例）。
- 这些属性属于"摄取前"数据：一旦 trace 被摄取，就不能再补（第 12 节），所以传播代码要尽量靠近请求入口。

## 3. Sessions：把多轮对话串起来

session（会话）把属于同一次用户交互的多个 trace 分到一组。典型场景：聊天应用里"每轮用户消息产生一个 trace，整段对话是一个 session"。会话视图提供 session replay（从头到尾回放整段交互），还可以发布公开链接、加书签、给整个 session 打 score 做人工评估。

### 3.1 设置 session_id

`session_id` 可以是任意小于 200 字符的 US-ASCII 字符串；超过 200 字符会被直接丢弃。所有带同一 `session_id` 的 observation（连同它们所属的 trace）会被归到同一会话。

**Python SDK**

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="process-chat-message"):
    with propagate_attributes(session_id="chat-session-123"):
        with langfuse.start_as_current_observation(
            as_type="generation", name="generate-response", model="gpt-4o"
        ):
            pass  # 该 generation 自动带 session_id
```

`@observe()` 装饰器场景同样在函数体开头调用 `propagate_attributes(session_id=...)`。

**JS/TS SDK**

```ts
import { startActiveObservation, propagateAttributes } from "@langfuse/tracing";

await startActiveObservation("context-manager", async (span) => {
  span.update({ input: { query: "What is the capital of France?" } });

  await propagateAttributes({ sessionId: "session-123" }, async () => {
    // 这里创建的所有 observation 自动带 sessionId
  });
});
```

框架集成同样走这条路：LangChain（Python）在 `propagate_attributes(session_id=...)` 作用域内调用 `chain.invoke(..., config={"callbacks": [handler]})`；LangChain（JS/TS）在 `propagateAttributes({ sessionId: ... }, ...)` 内传入 `CallbackHandler`；Flowise 集成会自动把 Flowise 的 chatId 映射为 Langfuse 的 sessionId（要求 Flowise 1.4.10 以上）。

### 3.2 如何让会话视图"可读"

很多旧教程只写"设置 session_id 就行"，结果会话视图里只有一堆散落的 trace。要让 session replay 像一段对话，官方文档要求同时做到三件事：

1. **分组轮次**：同一段对话里的每个 trace 都设置相同的 `session_id`。
2. **重复对话历史**：每个 generation 的 input/output 都写成带角色的消息列表（`system`、`user`、`assistant`、`tool`）；后续 generation 的 input 要**原样带上之前的消息**，再追加新的用户消息。Langfuse 就是靠"历史在相邻 generation 间重复"来把轮次衔接起来的。要保持与模型实际看到的输入一致，诊断类内容放进 metadata。**只有 system 消息不能串联轮次**——不变的 system prompt 在消息视图里只显示一次。
3. **tool call 与结果按 ID 配对**：给每次工具调用分配唯一 ID，并在结果中带上同一 ID，会话回放才能把工具调用和它的结果对齐。

**图 4-2：多轮对话如何串成可读的会话**

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant App as 应用端
    participant LF as Langfuse 会话视图

    Note over U,LF: 同一 session_id=S，每轮用户消息各产生一个 trace
    U->>App: 第 1 轮消息 M1
    App->>LF: trace A（session_id=S）：<br/>generation input=[system, user M1]<br/>output=assistant 调用工具 call_id=tc_1
    App->>LF: tool observation：call_id=tc_1 的结果
    U->>App: 第 2 轮消息 M2
    App->>LF: trace B（session_id=S）：<br/>generation input=[system, M1, assistant+tc_1,<br/>tool 结果, user M2]（历史原样重复）
    LF->>LF: 去掉重复历史、按 call_id 配对工具结果，<br/>system 只显示一次，串成完整对话
```

> 🖼️ 静态图：[PNG](diagrams/04-02-session-conversation.png) ｜ [SVG](diagrams/04-02-session-conversation.svg)



这张图的关键在最后一步：Langfuse 的 Messages 机制会把每个 generation input 里重复出现的历史消息去重（只保留第一次出现），再依次追加每次的输出，因此"重复历史"不会造成重复展示，反而是串联会话的必要条件。只有 `generation` 类型的 observation 会产生消息；`tool` observation 通过匹配的 call ID 把结果挂到对应调用上。如果 generation 的输入输出没有用受支持的消息格式（OpenAI、Anthropic、Google、LangChain、Vercel AI SDK、OTel GenAI 等，Langfuse 按载荷形状自动识别），会话视图就退化成原始 JSON。

### 3.3 会话上还能做什么

可以通过 SDK 或 API 给 session 整体添加 score（会话级评分，常用于用户反馈、审核、会话级 QA），也可以在 UI 里直接打分；会话还能发布为公开链接（匿名可看）或加书签（公开分享开关见第 11.3 节）。

## 4. Users：按用户看成本与质量

`user_id` 是可选属性，但设置它之后才能回答"哪个用户花费最高""某用户的输出质量如何""某个用户的使用模式长什么样"。Python 侧写法与第 3 节相同，把 `session_id` 换成 `user_id` 即可；JS/TS 侧用 `propagateAttributes({ userId: ... })`。

用户视图提供两级信息：**用户列表**（所有被追踪用户的总览，可按 token 用量、trace 数、用户反馈排序筛选）与**单个用户页**（该用户的 observations、tokens、cost 合计，全部 trace，以及 Scores 标签页里的每条评分）。可以深度链接直达某个用户页：`https://<hostname>/project/{projectId}/users/{userId}`。要程序化地按用户聚合成本、token、trace 数，用 Metrics API（见[《09 · Monitoring 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)）或自定义仪表盘。

> 💡 `user_id` 是自由字符串，建议用系统内稳定的用户主键或哈希，而不是会变化的邮箱。它决定用户视图能否把同一人归到一行。

## 5. Tags 与 Metadata：怎么选、怎么用

tags（标签）和 metadata（元数据）都能帮你过滤 observation，但结构和聚合行为不同。官方文档对新建埋点的建议是：**结构化属性优先用 metadata；tags 只用于少量、稳定、相互独立的标签**。

| 维度 | Metadata | Tags |
|---|---|---|
| 结构 | 有名字的键值对 | 一组字符串标签 |
| 示例 | `{"workflow": "checkout", "customer_id": "123"}` | `["billing", "priority"]` |
| 适用场景 | 有明确名值的属性，包括标识符与请求上下文 | 同时属于多个类别的"成员资格" |
| 设计考量 | 一个字段的取值可能非常多（高基数），某些聚合开销大 | 标签可以重叠，按标签拆分与求和更难解读 |

有专属字段的信息就别用这两者：环境用 `environment`、用户用 `user_id`、会话用 `session_id`。

### 5.1 Tags 的规则与设置

- tags 是字符串，每个最长 200 字符，超长的标签会被丢弃；一个 observation 可以有多个 tags。**tags 不可变，必须在创建时设置**，摄取后不能在 UI 里追加或修改——事后的判断结果（例如 LLM-as-a-judge 的结论）应该用 score 而不是 tags 记录。
- trace 内所有 observation 的 tags 全集会被自动聚合，附加到 trace 对象上，所以在 trace 表里也能按 tag 过滤。

**Python SDK**

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="my-operation") as root_span:
    with propagate_attributes(tags=["tag-1", "tag-2"]):
        # 作用域内创建的所有 observation 自动带这两个 tags
        with root_span.start_as_current_observation(as_type="generation", name="llm-call", model="gpt-4o"):
            pass
```

**JS/TS SDK**

```ts
import { propagateAttributes } from "@langfuse/tracing";

await propagateAttributes({ tags: ["tag-1", "tag-2"] }, async () => {
  // 作用域内的 observation 自动带 tags
});
```

不加外层 observation 时也有兜底写法：Python 的 OpenAI 集成可在 `create(...)` 调用里传 `metadata={"langfuse_tags": [...]}`；LangChain（JS/TS）可在 `CallbackHandler({ tags: [...] })` 构造参数或 `chain.invoke` 的 config 里传。

### 5.2 Metadata 的规则与设置

- **传播的 metadata**（`propagate_attributes(metadata={...})`）：Python SDK v5 / JS/TS SDK v6 配合 Langfuse v4.59.0+ 时，值可以是字符串、数字、布尔、列表或对象，嵌套对象会变成可过滤的点路径（如 `a.b`），两个键映射到同一点路径时先到先得；每个值序列化成 JSON 后不得超过 200 字符（字符串因此最多约 198 字符），超长值被丢弃并告警，顶层 `null`/`None` 同样被丢弃；旧版（Python SDK v4 / JS/TS SDK v5）只接受不超过 200 字符的字符串值；键建议使用字母数字字符。**单个 observation** 的 metadata 用 `.update(metadata=...)`，只作用于该 observation。metadata 值以字符串存储，能解析成数字的值支持 `=`、`>`、`<`、`>=`、`<=` 数值比较（UI 与 Observations API 皆可），布尔按文本过滤。

```python
# Python：单点设置
with langfuse.start_as_current_observation(as_type="span", name="process-request") as root_span:
    root_span.update(metadata={"stage": "parsing"})          # 只属于这个 observation
    langfuse.update_current_span(metadata={"stage": "parsing"})  # 或经当前上下文更新
```

### 5.3 metadata 的五类典型用法

官方最佳实践给出的分类，可以直接照着落地：

1. **评估上下文**：ground truth、预期行为等 LLM-as-a-judge evaluator 需要但又不属于 input/output 的信息；evaluator 的变量映射可以直接引用 metadata 字段。
2. **请求上下文**：内部 request ID、处理请求的 API 路由或应用版本、生效的实验变体 / feature flag——用于关联内部系统、按灰度过滤。
3. **检索上下文**：RAG 步骤的数据源、召回 chunk 数、查询的索引——排查"为什么检索质量差"时必备。
4. **原始载荷**：会把 input/output 撑爆、但偶尔调试需要的完整请求/响应对象。
5. **标注上下文**：人工复核时给标注员的补充信息。

> 💡 选字段前先想清楚两件事：**过滤**（"看客户 123 的记录"）和**分组**（"每个客户的成本"）是两回事；metadata 支持过滤不代表支持任意维度的仪表盘拆分，做报表前先确认 Custom dashboards 与 Metrics API 支持的维度。另外高基数字段（如 customer_id）用 metadata 而不是为每个取值造一个 tag。

## 6. Environments：区分生产与测试数据

environment（环境）用来把不同部署上下文（production、staging、development）的 trace、observation、score 放在同一个 project 里区分开，从而：开发与生产数据互不污染、按环境过滤分析、跨环境复用 dataset 和 prompt。该属性同时存在于 trace、observation、score、session 上。

### 6.1 如何设置

优先级：客户端初始化参数 > `LANGFUSE_TRACING_ENVIRONMENT` 环境变量；两者都没设时默认环境为 `default`。

```bash
# 推荐：环境变量（Python 与 JS/TS 通用）
export LANGFUSE_TRACING_ENVIRONMENT=production
```

**Python SDK（构造参数）**：`from langfuse import Langfuse; langfuse = Langfuse(environment="production")`。

**JS/TS SDK（SpanProcessor 参数）**

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor({ environment: "production" })],
});
sdk.start();
```

**Python SDK（请求级环境）**：当环境属于请求而不是服务进程时（例如一个共享 LLM 代理同时接开发、staging、生产流量），在 `propagate_attributes` 里传播：`with propagate_attributes(environment="staging"): ...`——该作用域内的 observation 归入 staging。

**OpenTelemetry 属性**（不用 Langfuse SDK 时）：`langfuse.environment`、`deployment.environment.name` 或 `deployment.environment` 任一均可；全局设置可用 `OTEL_RESOURCE_ATTRIBUTES`，例如 `os.environ["OTEL_RESOURCE_ATTRIBUTES"] = "langfuse.environment=staging"`。

### 6.2 命名约束与管理行为

- 命名必须匹配正则 `^(?!langfuse)[a-z0-9-_]+$`，最长 40 字符：不能以 "langfuse" 开头，只能用小写字母、数字、连字符、下划线。
- 环境在第一次以某个 `environment` 值摄取数据时自动创建，**持久存在**，目前不能在 UI 里删除或改名。

### 6.3 界面里的默认过滤行为

UI 顶部导航栏有环境过滤器（Env filter），它**作用于所有视图**：选定 `production` 后，首页图表、Tracing、评估等页面都只显示该环境数据；过滤侧栏里也可以对单个表格单独按 Environment 过滤（"Only"）。

### 6.4 内置环境还是独立项目？

官方 FAQ 的建议：团队可以共享访问所有环境时，用内置 Environments（推荐）——prompt、dataset、evaluator 等配置在项目内自动共享，无需同步；需要按环境做不同 RBAC（如生产数据只限少数人访问）时，用多个 project（可放在同一 organization 下），代价是要靠 GitHub 集成或 Prompt Management API 在项目间同步 prompt 与配置。

> ⚠️ 注意 `production` / `staging` / `development` 只是约定俗成的名字，不是内置枚举；不设置任何环境时数据落在 `default`。上线前统一命名，否则仪表盘按环境过滤时会漏数据。

## 7. Releases 与 Versioning：度量每次变更

Langfuse 用两个属性把"我改了什么"与"指标变化"关联起来，支持在生产环境跑 A/B 实验、解释指标随时间的变化（例如"为什么这条链路的延迟升高了"）。

| | Release | Version |
|---|---|---|
| 作用范围 | 整个应用 | 同名（`name`）的单个 observation |
| 典型取值 | 语义化版本号或 git commit hash | 组件版本，如 `1.0` |
| 使用时机 | 部署了新的应用构建 | 改了某个 prompt、chain 或 generation |

两者的值都会显示在 trace 与 observation 上，可以按它们过滤以隔离某次部署或组件变更，在 analytics 中对比成本、延迟与质量。

### 7.1 设置 release

SDK 按以下顺序确定 release：① SDK 初始化参数 → ② 环境变量 → ③ 主流部署平台的自动识别（Vercel、Heroku、Netlify 等，官方仓库维护了对应的环境变量列表）。

**Python SDK**

```python
from langfuse import Langfuse

langfuse = Langfuse(release="v2.1.24")
```

**环境变量（含 JS/TS，适合 CI/CD）**：`LANGFUSE_RELEASE="<release_tag>"`（例如 git sha）。

### 7.2 设置 version

`version` 可以加到所有 observation 类型上。对同一 `name` 的 observation 记录不同 `version`，就能在 analytics 里对比某条具体链路的新旧版本指标——这是 A/B 测试 prompt 或模型的落点（prompt 版本 A/B 的细节见[《06 · Prompts 与 Skill 管理》](06-prompts-Prompt与Skill管理.md)）。

**Python SDK（作用域传播）**

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="process-data") as span:
    with propagate_attributes(version="1.0"):
        with span.start_as_current_observation(as_type="generation", name="guess-countries", model="gpt-4o"):
            pass  # version="1.0"

# 单个 observation 也可以直接传 version 参数：
# langfuse.start_as_current_observation(as_type="span", name="process-data", version="1.0")
```

**JS/TS SDK**

```ts
import { startActiveObservation, propagateAttributes, startObservation } from "@langfuse/tracing";

await startActiveObservation("process-data", async (span) => {
  await propagateAttributes({ version: "1.0" }, async () => {
    const generation = startObservation("guess-countries", { model: "gpt-4" }, { asType: "generation" });
    generation.end(); // version="1.0"
  });
});

// 或只给单个 observation 设置
const generation = startObservation("guess-countries", { model: "gpt-4" }, { asType: "generation" });
generation.update({ version: "1.0" });
generation.end();
```

## 8. Token 与成本追踪

Langfuse 会记录每一次 LLM 调用的用量与成本。对多数用户来说这是开箱即用的：Langfuse 内置了 OpenAI、Anthropic、Google 等热门模型的价格，大多数集成会自动捕获用量与成本。要让它工作，成本数据必须挂在正确的位置——`generation`（及 `embedding`）类型的 observation 上。

### 8.1 两份账本：usage_details 与 cost_details

每个 generation 按**用量类型**（usage type，例如 `input`、`output`，以及不同提供商的 `cached_tokens`、`audio_tokens` 等）记录两组数字：

- **usage_details**：每种用量类型的消耗单位数（通常就是 token 数）。用量必须被摄取。
- **cost_details**：每种用量类型的美元成本。成本可以摄取，也可以推断。

成本的两个来源，**摄取的优先于推断的**：

1. **Ingested**：把提供商响应里的成本（或用量）随 SDK/API/集成发上来；
2. **Inferred**：Langfuse 用 generation 的 `model` 参数去匹配**模型价格表**里的模型定义（按用量类型存单价），再乘以用量得出成本。

**图 4-3：token 与成本的计算链路**

```mermaid
flowchart TB
    GEN["generation 或 embedding<br/>带 model 名称<br/>与 usage_details<br/>可选：直接带 cost_details"]
    HAS{"带了<br/>cost_details？"}
    MATCH["模型价格表：按 Project、<br/>Organization、Langfuse<br/>内置的优先级匹配模型定义"]
    CALC["再选择 pricing tier<br/>cost = usage 乘以单价<br/>按 usage type 分项计算"]
    AGG["聚合消费<br/>按模型、用户、功能拆分：<br/>仪表盘、Metrics API、告警"]

    GEN --> HAS
    HAS -->|"是：直接采用摄取值"| AGG
    HAS -->|"否"| MATCH
    MATCH -->|"条件不命中则用默认档"| CALC
    CALC --> AGG
```

> 🖼️ 静态图：[PNG](diagrams/04-03-cost-calculation.png) ｜ [SVG](diagrams/04-03-cost-calculation.svg)



看图要注意：`usage_details` 是前提。**Langfuse 已不再从输入输出文本估算 token 数**（2026-11-06 官方公告退役 tokenization，因为文本估算对思考模型和缓存计价不准确）——没有摄取用量也没有摄取成本时，不会有任何成本。

### 8.2 模型价格表与匹配规则

- 内置模型定义随 Langfuse 版本发布，官方每天跑一次自动化审计，对照提供商文档更新价格、计价档位和新模型。**Langfuse Cloud 每次发布都带最新价格；自托管部署要用当前版本自带的价格，升级后才会更新**。改价只影响之后摄取的 generation，已存储的数据保留摄取时算出的成本。
- 在 **Project Settings > Models** 管理模型定义，可以给项目加自定义模型（自托管、微调模型必备），也可以在 **Organization Settings > Models** 定义组织级模型，所有项目默认继承；也可用 Models API 编程管理：`GET/POST /api/public/models`、`GET/PUT/DELETE /api/public/models/{id}`（`scope` 为 `PROJECT`/`ORGANIZATION`/`LANGFUSE`，这里只能改 PROJECT 级，组织级用 Organization Models API）。
- 匹配规则：Langfuse 用 generation 的 `model` 值与每个模型定义的 **match pattern**（Postgres 正则）匹配，优先级为 **Project > Organization > Langfuse 内置**。级别优先于特异性——项目级的宽模式 `(?i)^gpt-4o` 会连 `gpt-4o-mini` 一起截走，即使内置定义能精确匹配它。同级别冲突时，开始日期最新的赢（无日期的最后），再比最近更新。**不跨定义回退**：只从赢家的定价档里取价，该档没有覆盖的用量类型保持无价。

### 8.3 Pricing tiers（阶梯定价）

部分提供商按上下文长度或请求属性计价（例如 Anthropic Claude Sonnet 4.5 与 Google Gemini 2.5 Pro 在输入超过 200K token 后涨价；OpenAI Fast mode 按 `service_tier` 收溢价）。每个模型可以配多个 pricing tier，每个 tier 有：Name（名称）、Priority（评估顺序，0 保留给默认档）、Conditions（条件）、Prices（该档单价）。计算成本时按优先级逐个评估条件（不含默认档），第一个满足的生效；都不满足则用默认档。条件来源有三种：

| 来源 | 匹配方式 |
|---|---|
| Usage details | 用正则匹配 usage_details 键，求和后与 `gt`/`gte`/`lt`/`lte`/`eq`/`neq` 比较，可控制大小写敏感 |
| Model parameters | 顶层模型参数键与一个或多个精确值比较 |
| Metadata | 顶层 metadata 键与一个或多个精确值比较 |

多个条件同时存在时必须全部满足。模型参数与 metadata 只支持顶层键和原始值（字符串、数字、布尔，均按字符串比较），不支持嵌套路径。

### 8.4 usage_details 的互斥桶约定

Langfuse 把 `usage_details` 的每个键当作**互不重叠的桶**：每个 token 只能计在一个键里。`input` 不含任何 `input_*` 的量（如 `input_cached_tokens`），`output` 不含任何 `output_*` 的量（如 `output_reasoning_tokens`）；`total` 是各桶之和，不是桶本身，不传时自动求和。

- 有些提供商的计数是**包含式**的（如 OpenAI 的 `prompt_tokens` 已包含缓存命中）。必须先换算成互斥桶再存：OpenAI 风格响应 17,903 个 prompt tokens（其中 17,817 缓存命中）、188 个 completion tokens 应存成 `input: 86`、`input_cached_tokens: 17817`、`output: 188`、`total: 18091`。桶重叠会导致用量与推断成本翻倍。
- Langfuse 集成与 SDK 包装器自动完成规范化；OTel 的 `gen_ai.usage.*` / `llm.token_count.*` 会把缓存读写从 `input` 中扣除；**OpenAI usage schema 兼容**：直接传 `prompt_tokens`、`completion_tokens`、`prompt_tokens_details.*` 等字段也可以，Langfuse 会做映射与扣除，但识别严格——usage 对象必须只含 OpenAI 用量字段，多一个额外的键（比如某些网关附加的 `cost`）就不再按该 schema 处理，而是原样按扁平键存储。

### 8.5 手动摄取用量与成本

**Python SDK**

```python
from langfuse import get_client
import anthropic

langfuse = get_client()
anthropic_client = anthropic.Anthropic()

with langfuse.start_as_current_observation(
    as_type="generation", name="anthropic-completion", model="claude-3-opus-20240229",
    input=[{"role": "user", "content": "Hello, Claude"}]
) as generation:
    response = anthropic_client.messages.create(
        model="claude-3-opus-20240229", max_tokens=1024,
        messages=[{"role": "user", "content": "Hello, Claude"}]
    )
    generation.update(
        output=response.content[0].text,
        usage_details={
            "input": response.usage.input_tokens,
            "output": response.usage.output_tokens,
            "cache_read_input_tokens": response.usage.cache_read_input_tokens,
            # "total": int,  # 不传则自动求和
        },
        # 可选：直接摄取美元成本；不传则走模型定义推断
        cost_details={"input": 1, "cache_read_input_tokens": 0.5, "output": 1},
    )
```

**JS/TS SDK**

```ts
import { startObservation } from "@langfuse/tracing";

const generation = startObservation(
  "llm-call",
  { model: "gpt-4", input: [{ role: "user", content: "What is the capital of France?" }] },
  { asType: "generation" }
);

// ... LLM 调用 ...

generation.update({
  usageDetails: {
    input: 10, output: 5, cache_read_input_tokens: 2,
    total: 17, // 可选，不传则自动求和
  },
  costDetails: {
    // 可选；省略则按模型定义推断
    input: 1, output: 1, cache_read_input_tokens: 0.5, total: 2.5,
  },
  output: { content: "The capital of France is Paris." },
});

generation.end();
```

`@observe(as_type="generation")`、上下文管理器、`observe()` 包装器同样支持：Python 里经 `langfuse.update_current_generation(usage_details=..., cost_details=...)` 更新，JS/TS 里用 `updateActiveObservation({ usageDetails, costDetails }, { asType: "generation" })`。

### 8.6 按模型、用户、功能拆分成本

用量与成本就位后，可以用**自定义仪表盘**按模型、tags、用户监控成本，用**告警（Alerts）**在花费超过阈值时自动通知，用 **Metrics API** 按应用类型、用户、tags 检索聚合的用量与成本，用于分析、计费、限流（接口细节见[《09 · Monitoring 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)）。

拆分的维度来自第 2 节的属性：`model` 在 generation 上、用户看 `user_id`、"功能"用 tags 或 metadata（如 `workflow=checkout`）。OpenRouter、LiteLLM 等网关集成可以直接捕获网关返回的成本信息。

### 8.7 成本排错速查

generation 头部的 `usage not submitted` / `no cost` 警告会说明缺什么，悬停可见指向模型设置与摄取指南的链接。没有成本时按顺序检查：

1. 用量或成本必须存在——没有用量就无法推断成本；
2. `model` 值必须匹配某个模型定义的 match pattern；
3. 模型定义的变更只作用于**新** generation；
4. 只有 `generation` 与 `embedding` 承载用量与成本，其他类型不会有。

> ⚠️ 注意区分两笔账：LLM 成本（本节）和 Langfuse Cloud 自身的账单（按摄取的 trace、observation、score、facet 结果计费）不是一回事。降低后者靠减少低价值 observation、抽样、调低 Topics 采样，详见官方 FAQ 与[《13 · Best Practices 最佳实践与避坑手册》](13-best-practices-最佳实践与避坑手册.md)。

## 9. Trace ID 与分布式追踪

trace ID 是跟随请求在系统间流转的唯一标识。Langfuse 默认生成随机的 32 位十六进制 trace ID 和 16 位十六进制 observation ID，遵循 **W3C Trace Context** 标准（trace ID 32 字符小写十六进制、observation ID 16 字符小写十六进制）。不能给 observation 指定任意 ID，但 trace ID 可以自定义或确定性地生成。

### 9.1 生成与读取 trace ID

**Python SDK**

```python
from langfuse import get_client, Langfuse

langfuse = get_client()

# 用外部 ID 派生确定性 trace ID：同一种子得到同一 ID
deterministic_trace_id = langfuse.create_trace_id(seed="req_12345")

with langfuse.start_as_current_observation(as_type="span", name="my-op") as current_op:
    trace_id = langfuse.get_current_trace_id()
    observation_id = langfuse.get_current_observation_id()
    # 也可以直接读 observation.trace_id / observation.id
```

**JS/TS SDK**

```ts
import { createTraceId, startObservation, getActiveTraceId, getActiveSpanId } from "@langfuse/tracing";

const langfuseTraceId = await createTraceId("support-ticket-54321");

await startObservation("run", async (span) => {
  const traceId = getActiveTraceId(); // 当前 observation ID 用 getActiveSpanId()
});
```

### 9.2 自定义 trace ID 与跨服务链接

**Python SDK：`trace_context` 参数**（可接到已有 trace 树）

```python
with langfuse.start_as_current_observation(
    as_type="span", name="process-downstream-task",
    trace_context={
        "trace_id": "abcdef1234567890abcdef1234567890",  # 必须 32 个十六进制字符
        "parent_span_id": "fedcba0987654321",            # 可选，16 个十六进制字符
    },
):
    pass
```

**JS/TS SDK：`parentSpanContext` 参数**（设定 traceId 时必须同时给一个合法的 16 位十六进制 parent spanId，该父 span 不必真实存在，仅用于 ID 继承；`traceFlags: 1` 表示采样）

```ts
import { createTraceId, startObservation } from "@langfuse/tracing";

const langfuseTraceId = await createTraceId("support-ticket-54321");

const rootSpan = startObservation(
  "process-ticket",
  {},
  { parentSpanContext: { traceId: langfuseTraceId, spanId: "0123456789abcdef", traceFlags: 1 } }
);
```

注意：设置 `parentSpanContext` 会让新 span 脱离当前活动上下文（不再继承现有父级）；之后用同一 seed 再次 `createTraceId(...)` 就能还原同一 trace ID 用于打分或查询。

**图 4-4：跨服务分布式追踪**

```mermaid
flowchart LR
    APP["服务 A<br/>start_as_current_observation<br/>根 observation"]
    SVC["服务 B（下游服务）"]
    GW["共享 LLM 代理"]
    O1["observation（服务 A 内步骤）"]
    O2["observation（服务 B 内步骤）"]
    GEN["generation<br/>model + usage_details"]
    TRACE["Langfuse trace<br/>全部 observation 共享同一 trace_id"]

    APP --> O1
    APP -->|"OTel context 随 HTTP 头传播<br/>（propagate_attributes as_baggage）"| SVC
    SVC --> O2
    APP --> GW
    GW --> GEN
    O1 --> TRACE
    O2 --> TRACE
    GEN --> TRACE
```

> 🖼️ 静态图：[PNG](diagrams/04-04-distributed-tracing.png) ｜ [SVG](diagrams/04-04-distributed-tracing.svg)



这张图的核心是中间那条边：只要 trace context（W3C `traceparent` 头）与属性（baggage）随 HTTP 请求传下去，多个服务产生的 observation 就会自动落进同一棵 trace 树。跨服务传播用 `as_baggage`（JS/TS 为 `asBaggage`）：属性经 OpenTelemetry baggage 随出站 HTTP 头发送。Python 中 `environment` 也会以 `langfuse_environment` baggage 传播，并**优先于**下游服务的本地 `LANGFUSE_TRACING_ENVIRONMENT` 或客户端级环境。

**Python SDK**

```python
from langfuse import get_client, propagate_attributes
import requests

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="api-request"):
    with propagate_attributes(
        user_id="user_123",
        session_id="session_abc",
        environment="staging",
        as_baggage=True,
    ):
        requests.get("https://service-b.example.com/api")
```

**JS/TS SDK**

```ts
import { propagateAttributes, startActiveObservation } from "@langfuse/tracing";

await startActiveObservation("api-request", async () => {
  await propagateAttributes(
    { userId: "user_123", sessionId: "session_abc", asBaggage: true },
    async () => {
      await fetch("https://service-b.example.com/api");
    }
  );
});
```

> ⚠️ 开启 baggage 传播后，属性会加到**所有**出站 HTTP 头上。只传播非敏感的值；不要把内部密钥或个人数据放进去。

如果你的需求只是"把多个 trace 归为一组对话"，那是 session（第 3 节）的事；跨服务归并到**同一个** trace 才用本节的方法。

### 9.3 与已有 OpenTelemetry 体系共存

Langfuse SDK 默认把 span processor 挂在**全局 TracerProvider** 上——所有 OTel 工具共享这个入口，每个 processor 都会看到每个 span，靠各自的过滤器决定导出什么。Langfuse 默认只导出三类 span：Langfuse SDK 自己的（`langfuse-sdk`）、带 `gen_ai.*` 属性的、以及已知 LLM instrumentation scope 的 span。常见三种策略：

1. **共享 provider（推荐）**：把 `LangfuseSpanProcessor` 加进现有 provider，与其他 APM 并存；用 `should_export_span`（Python，可配合 `from langfuse.span_filter import is_default_export_span`）/ `shouldExportSpan`（JS/TS，全量覆盖，可与 `isDefaultExportSpan` 组合）收窄进入 Langfuse 的范围。注意：Python SDK v5 已移除旧的 `blocked_instrumentation_scopes` 参数，改用 `should_export_span` 表达拒绝规则。
2. **隔离 provider**：Langfuse 用独立 TracerProvider，与其他工具完全分开。Python：`Langfuse(tracer_provider=TracerProvider())`（不要注册为全局）；JS/TS：`setLangfuseTracerProvider(provider)`。代价是两边不共享父子关系，被过滤掉父 span 时子 span 会成为孤儿；无论哪种方案，滤掉作为父级的 span（如 fastapi 框架 span）都会让子 observation 显示为断开的根，可接受、改精细过滤，或用 `propagate_attributes` 显式补上关键 trace 属性。

与 **Sentry** 共存：JS SDK v8+ / Python SDK v3+ 的 `Sentry.init()` 会自动初始化 OTel 并占用全局 provider。最简单做法是关闭 Sentry 的 OTEL 设置（JS：`Sentry.init({ skipOpenTelemetrySetup: true })` 且不设 `tracesSampleRate`；Python `sentry_sdk` v2.x 默认不用 OTel，无需特殊配置）。若要共享分布式 trace，需禁用 Sentry 自动 OTel 后手工搭共享 provider（`SentrySampler` + `SentrySpanProcessor` + `LangfuseSpanProcessor`）——此时 Sentry 的采样率与入站 `sentry-trace` 头会连带影响 Langfuse，必要时用 `context.with(ROOT_CONTEXT, ...)`（JS）让某段代码脱离上游 trace。调试这类冲突先开 `LANGFUSE_DEBUG`（JS 亦可用 `LANGFUSE_LOG_LEVEL=debug`）。

### 9.4 拿到 trace URL

**Python SDK**

```python
with langfuse.start_as_current_observation(as_type="span", name="process-request") as span:
    trace_url = langfuse.get_trace_url()                       # 当前 trace
    trace_url = langfuse.get_trace_url(trace_id=trace_id)      # 或按 ID 构造
```

**JS/TS SDK**：`import { LangfuseClient } from "@langfuse/client"` 后用 `await langfuse.getTraceUrl(rootSpan.traceId)` 获取。

把 URL 写进应用日志或返回给前端，是排错时最快定位入口。trace 默认仅项目成员可见，可设为 public 生成免登录分享链接：Python `langfuse.set_current_trace_as_public()` 或 `span.set_trace_as_public()`；JS/TS `rootSpan.setTraceAsPublic()`。组织所有者/管理员可以整体关闭公开分享（Cloud：Hobby/Core 不可关、Pro 需 Teams Add-on、Enterprise 可用；自托管为 Enterprise Edition 功能，也可用 `LANGFUSE_DISABLE_PUBLIC_SHARING` 对所有组织关闭）。

## 10. 脱敏（Masking）

脱敏的目的是在 trace 数据离开应用之前抹掉敏感信息（PII、密钥、卡号等），以满足 GDPR、HIPAA、PCI DSS 等合规要求。Langfuse 提供"SDK 侧"与"服务端"两条互补路径。

### 10.1 SDK 侧配置

**Python SDK**：新项目优先用 `mask_otel_spans` 构造参数——它在导出阶段对原始 OpenTelemetry span 属性生效，能覆盖 Langfuse SDK 与第三方 instrumentation 产生的所有 span，且运行在 Langfuse 媒体处理之后。旧的 `mask` 参数（在 SDK 属性创建时同步执行，只覆盖经 Langfuse SDK API 设置的数据）仅作兼容保留。

```python
from typing import Optional
from langfuse import Langfuse
from langfuse.types import MaskOtelSpansParams, MaskOtelSpansResult, OtelSpanPatch

def mask_otel_spans(*, params: MaskOtelSpansParams) -> Optional[MaskOtelSpansResult]:
    patches = {}
    for identifier, span in params.spans.items():
        if span.instrumentation_scope_name == "openai":
            patches[identifier] = OtelSpanPatch(
                delete_attributes=("gen_ai.prompt.0.content", "gen_ai.completion.0.content"),
                set_attributes={"masking.applied": True},
            )
    return MaskOtelSpansResult(span_patches=patches)

langfuse = Langfuse(mask_otel_spans=mask_otel_spans)
```

行为要点：钩子按导出批次收到只读快照，返回稀疏补丁（只列需要改的 span）；`delete_attributes` 先执行、`set_attributes` 后执行；metadata 属性（`langfuse.observation.metadata.<key>` 等）的值是 JSON 编码的，替换时要 `json.dumps()` 回去；钩子抛异常会丢弃整批导出，单个非法补丁只丢对应 span；只影响本客户端导出的副本。保持函数快速、确定性——慢脱敏会堵住导出队列。

**JS/TS SDK**：给 `LangfuseSpanProcessor` 传 `mask` 函数，它作用于每个 observation 的 `input`、`output`、`metadata`，入参 `{ data }` 是属性值的 JSON 字符串：

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

const spanProcessor = new LangfuseSpanProcessor({
  mask: ({ data }) =>
    data.replace(/\b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b/g, "***MASKED_CREDIT_CARD***"),
});

const sdk = new NodeSDK({ spanProcessors: [spanProcessor] });
sdk.start();
```

**纯 OpenTelemetry 管线**：在应用内避免记录敏感属性，或在 OTel Collector 里用 attributes / redaction / transform processor 集中脱敏（filter processor 会丢掉整个 span，慎用）。

**媒体数据**：SDK 会自动把 base64 编码的媒体从 input/output 中提取出来、单独上传为 Langfuse Media 并在 trace 里放引用；`mask_otel_spans` 在媒体处理之后运行。官方文档未说明有专门的"媒体内容脱敏"配置；不想让媒体进入 Langfuse 就不要发送，已入库的媒体可经数据保留（Data Retention）或数据删除（Data Deletion）清理。

### 10.2 服务端摄取脱敏（自托管 Enterprise Edition）

自托管管理员可配置一个 HTTP 回调，在数据写入 ClickHouse 之前统一脱敏，作为绕过客户端脱敏时的最后防线。核心配置在 Langfuse Worker 容器：`LANGFUSE_INGESTION_MASKING_CALLBACK_URL`（启用）、`LANGFUSE_INGESTION_MASKING_CALLBACK_TIMEOUT_MS`（默认 500）、`LANGFUSE_INGESTION_MASKING_CALLBACK_FAIL_CLOSED`（默认 `false`，即失败不拦截）、`LANGFUSE_INGESTION_MASKING_MAX_RETRIES`（默认 1）；Web 容器可配 `LANGFUSE_INGESTION_MASKING_PROPAGATED_HEADERS` 转发指定请求头。脱敏在 worker 中异步执行，事件落库前会先暂存在 blob storage。部署细节与安全权衡见[《11 · Self-hosting 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)。

## 11. 在界面与 API 里检索

### 11.1 Observations 表与保存视图

v4 的 Observations 表一行就是一个操作。官方工作法是"过滤 + 保存视图，而不是滚动"：常用过滤配方包括 `type = generation` 看所有 LLM 调用、`type = generation` 按成本倒序看最贵调用、按 `user_id` + `level = ERROR` 看某用户报错、按 `session_id` 看某会话、`Is Root Observation = true` 看应用入口等，存成 saved views 一键直达。

### 11.2 过滤搜索条与全文检索

过滤搜索条（Filter search bar）在 Traces / Observations 表上方，用一行 `field:value` 表达式替代侧栏拼装，与侧栏共享同一份过滤状态，查询会序列化进 URL 方便分享。语法要点（依赖 v4 数据模型；Langfuse Cloud 自 2026-11-16 起已全量运行 v4，可直接使用；自托管升级到 v4 后可用）：

- 比较符：`latency:>2`、`cost:>=0.01`、`startTime:>2026-06-01`；
- 通配符与精确匹配：`name:*checkout*`、`name:checkout`（默认包含）、`name:=checkout`；取反用 `-environment:production`；单字段多值用 `level:(ERROR OR WARNING)`、`tags:(billing AND urgent)`；
- 点路径与分数：`metadata.region:eu`、`metadata.latency_ms:>200`、`scores.accuracy:>0.8`（`scores.*` 按名称匹配任意层级的 score）；空值检查 `has:endTime` / `-has:endTime`；
- 字段别名：`env`、`user`、`session`、`model`、`cost`、`tokens`、`tags`、`status`、`ttft`、`tps` 等；
- 裸词全文检索：`refund failed` 跨 id、name、input、output 搜索，可用 `output:"refund failed"` 限定范围。

全文检索基于 ClickHouse 文本索引，按词匹配（`error` 不会命中 `errors`），多词按连续短语匹配，input/output 上不区分大小写。Observations API v2（`GET /api/public/v2/observations`）提供对应的 `matches` 操作符；metadata 上的 `matches` 区分大小写；在 input/output 上单独用 `contains`/`starts with`/`ends with` 会返回 400，必须同时带 `=` 或 `matches` 条件。

搜索条旁的 **Ask AI** 按钮（beta，默认关闭，需组织所有者或管理员在 AI 功能设置中启用）可用自然语言生成过滤条件。

### 11.3 限额与分享

Cloud API 有平台级限制需要知道：请求/响应体上限 5 MB；追踪摄取按组织限速（Hobby 1,000 req/min、Core 4,000 req/min、Pro/Enterprise 20,000 req/min）；General API 桶（含 Observations API v2 与 MCP）为 30 / 100 / 1,000 req/min；Metrics API v2 为 100 req/day / 100 req/hour / 500 req/hour。超限返回 `429` 并带 `Retry-After` 头。自托管无硬限制，取决于基础设施容量。trace URL 与公开分享见第 9.4 节。

## 12. 数据不可变性与事后更正

Langfuse 把 trace 和 observation 视为**不可变**数据：摄取之后即定稿，不能可靠更新。**不要**通过重发同 `id` 事件来"更新"。v4 的读取路径不做可靠去重，重发同 `id` 的结果取决于 start time：

- **start time 不同**：两条记录都保留为重复，会虚增指标（如 Metrics API 的 `sum(totalCost)`）、搞乱仪表盘与导出；
- **start time 相同**：静默保留最后**处理**的那条——可能是较早、不完整的导出，而不是你最后发的那条。

摄取前在请求处理过程中构建 trace（比如用 `.update()` 补 output、结束前 `flush()`）是正常且受支持的用法；不可变约束只针对已持久化的数据。

事后要补充信息，走两条正路：

1. **score**：推荐方式。评估、标注或其他信息可以随时加到 trace、observation、session、dataset run 上（score 的完整用法见[《07 · Evaluation 评估体系》](07-evaluation-评估体系.md)）。score 自身可覆盖：重发的 score 只有在 `id`、`name`、`timestamp`（按日粒度）三者完全一致时才覆盖原记录，否则生成新记录；官方建议用稳定幂等键（如 `trace_id-score_name`）并重发完整 payload。30 天内按 `id` 部分合并的旧行为已废弃，不要依赖。
2. **UI 操作**：书签与公开发布可以随时改；tags 不可变，UI 里不能补。

> ⚠️ "属性能在 SDK 里随时 `.update()`"和"数据能事后修改"是两回事：`.update()` 只在摄取前生效，这是旧教程最容易误导的地方。

## 13. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 在请求入口用 `propagate_attributes` / `propagateAttributes` 一次性设置 `user_id`、`session_id`、tags、metadata | trace 级属性靠 SDK 传播复制到每个 observation，摄取后不能补设 | 官方 instrumentation 文档 Add attributes 一节 |
| 2 | 聊天应用"每轮一个 trace、每段对话一个 session"，并重复对话历史、给工具调用配唯一 ID | 会话回放靠重复历史衔接轮次，靠 call ID 配对工具结果；system 消息不能串联 | Best practices：session-trace |
| 3 | 结构化属性用 metadata，少量稳定标签才用 tags；专属信息用 environment / user_id / session_id | tags 不可变且标签可重叠，metadata 保结构；专属字段语义更强 | Tags / Metadata 文档选择指南 |
| 4 | 用 tags/metadata 做业务维度前，先确认仪表盘与 Metrics API 支持的分组维度与基数 | 过滤支持不等于分组支持，高基数字段聚合开销大 | Tags：filtering vs grouping |
| 5 | 为不同部署上下文设置 environment，命名统一且匹配 `^(?!langfuse)[a-z0-9-_]+$` | 测试数据不污染生产仪表盘，环境过滤器跨视图生效 | Environments 文档与最佳实践 |
| 6 | `release` 在 CI/CD 里用 `LANGFUSE_RELEASE` 注入；组件级 A/B 用 `version` | release 解释部署级变化，version 对比同名链路的新旧版本 | Releases & Versioning 文档 |
| 7 | 保证 generation 带 `model` 与互斥桶的 `usage_details`；自定义模型在模型定义里配价 | Langfuse 不再估算 token；模型名匹配不上就无成本 | Token & Cost Tracking 文档 |
| 8 | 记录每次工具调用与模型调用的 generation（不要把整个 agent 循环包进一个 generation） | 才能逐步看到 token、成本与决策，定位"哪个调用烧掉了上下文窗口" | Best practices：agent loop |
| 9 | 涉及敏感数据时在 SDK 侧配置脱敏（Python 首选 `mask_otel_spans`） | 数据离开应用之前抹掉，任何后端都拿不到明文 | Masking 文档 |
| 10 | 跨服务共用一个 trace 时传 W3C trace context，仅传播非敏感 baggage 属性 | 多服务的 observation 归并为一棵树；baggage 会进所有出站请求头 | Trace IDs 文档与安全警告 |
| 11 | 事后补充评估用 score，不要重发同 `id` 的 trace/observation | v4 读取路径不保证去重，重发会产生重复或被旧数据覆盖 | FAQ：tracing-data-updates |
| 12 | 用 saved views 固化高频过滤（root observations、`type=generation`、按 user/session） | v4 观测表行数多，过滤加视图比滚动高效 | FAQ：explore-observations-in-v4 |

## 14. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 会话视图只有散落 trace，串不成对话 | 只设了 `session_id`，generation 没有重复历史或消息格式不受支持 | 每个 generation 的 input 按角色重复历史消息，工具调用与结果带同一 ID；确认用的是受支持的消息格式 |
| `session_id` / tags 在 Langfuse 里缺失 | 值超过长度限制（均 200 字符，超限直接丢弃） | 缩短 ID 与标签 |
| 仪表盘把测试流量算进生产指标 | 未设置 environment 或命名不一致（落进 `default`） | 部署环境注入 `LANGFUSE_TRACING_ENVIRONMENT`；共享代理用 `propagate_attributes(environment=..., as_baggage=True)` |
| generation 显示 `usage not submitted` / `no cost` | 没摄取用量，或 `model` 不匹配任何模型定义 | 用能捕获用量的集成，或手动传 `usage_details`；为自定义模型添加模型定义 |
| 成本数字翻倍 | `usage_details` 桶重叠（如 `input` 里包含了缓存 token） | 按互斥桶存储：包含式计数先扣除再存 |
| 改了模型价格，历史数据成本没变 | 定价变更只作用于新摄取的 generation | 官方行为如此；需要重算时导出后自行计算或重发（注意不可变性风险） |
| 新数据要等一段时间才出现（最长 15 分钟；官方此处的 FAQ 写作最长 10 分钟） | 用了旧版 SDK，或 OpenTelemetry 直发未带 `x-langfuse-ingestion-version: 4` 头 | 升级到 Python SDK ≥ 4.7.0 / JS/TS SDK ≥ 5.4.0，或为导出器配置该头 |
| 重发同 `id` 的 trace 后指标变高或数据回退 | v4 不做可靠去重：start time 不同留重复，相同留最后处理的版本 | 不要重发；补充信息一律用 score |
| 想事后给 trace 加标签或改 metadata，发现改不了 | trace/observation 摄取后不可变，tags 必须创建时设置 | 事后信息用 score；需要分类的判断提前放到创建时 |
| 接入 Sentry 后 Langfuse 无 trace 或 trace 数骤减 | Sentry 自动初始化 OTel 占用全局 provider；共享 provider 时其采样率与 `sentry-trace` 头影响 Langfuse | JS 用 `skipOpenTelemetrySetup: true`；或按官方指南搭共享/隔离 provider |
| Langfuse 里混入大量 HTTP/数据库 span（计费随之上涨） | 自定义导出过滤比默认更宽松，或第三方 span 命中默认 LLM 规则 | 用 `should_export_span` / `shouldExportSpan` 按 instrumentation scope 收窄 |
| metadata 过滤生效但仪表盘不能按它分组 | metadata 过滤不等于支持任意 metadata 拆分维度 | 报表改用受支持的维度（模型、用户、tags 等），或核对 Custom dashboards / Metrics API 的维度支持 |
| 打开 baggage 后下游服务收到了意外头信息 | `as_baggage` 会把属性加进所有出站 HTTP 头 | 只放非敏感值；敏感上下文走请求体或本地配置 |

## 参考来源

- [Observability Data Model](https://langfuse.com/docs/observability/data-model)
- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Langfuse SDKs (Python & JS/TS)](https://langfuse.com/docs/observability/sdk/overview)
- [Instrumentation](https://langfuse.com/docs/observability/sdk/instrumentation)
- [Sessions](https://langfuse.com/docs/observability/features/sessions)
- [User Tracking](https://langfuse.com/docs/observability/features/users)
- [Tags](https://langfuse.com/docs/observability/features/tags)
- [Metadata](https://langfuse.com/docs/observability/features/metadata)
- [Environments](https://langfuse.com/docs/observability/features/environments)
- [Releases & Versioning](https://langfuse.com/docs/observability/features/releases-and-versioning)
- [Model Usage & Cost Tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking)
- [Trace IDs & Distributed Tracing](https://langfuse.com/docs/observability/features/trace-ids-and-distributed-tracing)
- [Masking](https://langfuse.com/docs/observability/features/masking)
- [Messages](https://langfuse.com/docs/observability/features/messages)
- [Filter Search Bar](https://langfuse.com/docs/observability/features/filter-search-bar)
- [Full-Text Search](https://langfuse.com/docs/observability/features/full-text-search)
- [Trace URLs](https://langfuse.com/docs/observability/features/url)
- [Multi-Modality](https://langfuse.com/docs/observability/features/multi-modality)
- [Data Masking (self-hosted)](https://langfuse.com/self-hosting/security/data-masking)
- [Glossary](https://langfuse.com/docs/glossary)
- [FAQ: Why is my session view not rendering the conversation I expect to see?](https://langfuse.com/faq/all/session-view-conversation)
- [FAQ: How do I track LLM cost and tokens in Langfuse?](https://langfuse.com/faq/all/costs-tokens-langfuse)
- [FAQ: How to manage different environments in Langfuse?](https://langfuse.com/faq/all/managing-different-environments)
- [FAQ: How to update traces, observations, and scores?](https://langfuse.com/faq/all/tracing-data-updates)
- [FAQ: What are scores in Langfuse and when should I use them?](https://langfuse.com/faq/all/what-are-scores)
- [FAQ: How do I work with the observations table in Langfuse v4?](https://langfuse.com/faq/all/explore-observations-in-v4)
- [FAQ: Using Langfuse with an Existing OpenTelemetry Setup](https://langfuse.com/faq/all/existing-otel-setup)
- [FAQ: Using Langfuse with Sentry](https://langfuse.com/faq/all/existing-sentry-setup)
- [FAQ: What are the limits to the Langfuse API?](https://langfuse.com/faq/all/api-limits)
- [FAQ: How do I cut my Langfuse Cloud bill?](https://langfuse.com/faq/all/cutting-costs)
