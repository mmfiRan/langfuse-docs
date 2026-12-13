# 03 · Tracing 埋点指南

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《02 · Quickstart 快速开始》](02-quickstart-快速开始.md) ｜ **下一章**：[《04 · Tracing 属性会话与成本》](04-tracing-属性会话与成本.md)

## 本章导读

1. 本章定位与前置条件
2. SDK 安装与初始化
3. 三种埋点方式
4. Observation 类型全景
5. 嵌套与上下文传播
6. 输入与输出：根 observation 与 Messages
7. Generation 细节
8. 属性传播 propagate_attributes()
9. 多模态与媒体
10. Log level 与错误记录
11. Agent Graphs
12. MCP 追踪
13. 性能与可靠性：后台异步、flush、采样
14. 过滤与多项目
15. 埋点自检清单
16. 最佳实践清单
17. 常见坑与排错

## 1. 本章定位与前置条件

第 02 章带你在 Langfuse 里看到了第一条 trace；本章解决"怎么把埋点做对、做全"：SDK 初始化、三种埋点方式、observation 类型、嵌套规则、输入输出、性能与排错。分工：session / user / tags / environment 与成本计算、分布式追踪的细节见[《04 · Tracing 属性会话与成本》](04-tracing-属性会话与成本.md)；框架与模型提供商集成选型见[《05 · Integrations 集成选型指南》](05-integrations-集成选型指南.md)；prompt 关联见[《06 · Prompts Prompt 与 Skill 管理》](06-prompts-Prompt与Skill管理.md)。

**版本与运行时要求**：

| 组件 | 要求 |
|---|---|
| Python SDK v5 | Python 3.11+，否则包管理器会静默安装旧的 SDK major |
| JS/TS SDK v6 | Node.js 22+（`@langfuse/otel` 标注 Node.js ≥ 22），同样会静默降级 |
| Langfuse 服务端 | Langfuse v4；自托管需 ≥ v4.59.0（SDK v5/v6 只用 v4 Public API） |
| 自托管仍是 v3 | 只能搭配 Python SDK v4 / JS/TS SDK v5 |

v4 是 **observations-first** 数据模型：trace 级属性（`user_id`、`session_id`、`tags`、`metadata`、`version`、`environment`）由 SDK 自动传播并复制到 trace 内每个 observation；整体 input/output 放在**根 observation** 上，trace 级 input/output 已废弃。Langfuse 建立在 OpenTelemetry 之上，把 OTel span 称作 observation，`span` 同时也是一种具体的 observation 类型。

凭据通过环境变量配置（Cloud 区域见[《01 · Overview 概述与核心概念》](01-overview-概述与核心概念.md)）：

```bash
filename=".env"
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="<your-project-id>"
LANGFUSE_BASE_URL="https://cloud.langfuse.com" # EU 区域；另有 US / Japan / HIPAA 区域
```

> 💡 SDK 读取的是环境变量本身，不是 `.env` 文件。Shell 中先 `set -a; . ./.env; set +a` 加载，或用 `npx tsx --env-file=.env index.ts` 注入。

**图 3-1：一条 trace 从代码到 Langfuse 界面的数据流**

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用代码
    participant SDK as Langfuse SDK
    participant Exp as 后台 exporter
    participant EP as OTLP 端点
    participant LF as Langfuse 服务端

    App->>SDK: 创建 observation / .update()
    SDK->>Exp: 入队（进程内缓冲）
    Note over App,SDK: 非阻塞：应用继续处理请求<br/>SDK 错误被捕获并记录，不影响业务
    App-->>App: 返回响应
    loop 定时或批量触发（默认 5 秒或 512 spans）
        Exp->>EP: POST /api/public/otel/v1/traces
        EP->>LF: 写入 observations 表
        LF-->>Exp: ack
    end
    alt 短生命周期程序退出前
        App->>SDK: flush() / shutdown() / forceFlush()
        SDK->>Exp: 立即清空缓冲并发送
    end
```

> 🖼️ 静态图：[PNG](diagrams/03-01-trace-data-flow.png) ｜ [SVG](diagrams/03-01-trace-data-flow.svg)



看图要点：埋点调用不立刻发网络请求，数据在后台攒批发送，"代码跑完"与"trace 出现在界面"之间有几秒级延迟；短生命周期程序必须显式 flush，否则进程退出时缓冲数据全部丢失（第 13 节）。

## 2. SDK 安装与初始化

### 2.1 Python SDK

```bash
pip install langfuse
```

客户端是单例，可在应用任意位置获取，默认读取环境变量；`auth_check()` 在启动阶段验证连通性（不要放在生产请求路径里）：

```python
from langfuse import get_client

langfuse = get_client()
langfuse.auth_check()
```

也可用 `Langfuse(public_key=..., secret_key=..., base_url=...)` 构造传参。注意：用同一个 `public_key` 创建多个 `Langfuse` 实例时单例被复用，新参数被忽略。Python SDK 在初始化客户端时自动装配 OpenTelemetry，无需手工注册 TracerProvider。常用构造参数：

| 参数 | 作用 | 详见 |
|---|---|---|
| `tracing_enabled` | 开关追踪（默认启用） | 第 13 节 |
| `sample_rate` | 采样率 0.0–1.0 | 第 13 节 |
| `flush_at` / `flush_interval` | 批量发送条数 / 间隔（秒） | 第 13 节 |
| `should_export_span` | 自定义 span 导出过滤 | 第 14 节 |
| `tracer_provider` | 使用隔离的 TracerProvider | 第 14 节 |
| `mask_otel_spans` | 导出前脱敏 | 第 14 节 |
| `debug` | 调试日志（等价 `LANGFUSE_DEBUG="True"`） | 第 17 节 |

### 2.2 JS/TS SDK

JS/TS SDK 按模块拆包，追踪最小安装（版本范围与 Langfuse SDK 的 peer dependencies 匹配）：

```bash
npm install @langfuse/tracing @langfuse/otel "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"
```

| 包 | 作用 | 环境 |
|---|---|---|
| `@langfuse/core` | 共享的核心工具、类型与日志 | Universal JS |
| `@langfuse/client` | prompts、datasets、scores 等功能的客户端 | Universal JS |
| `@langfuse/browser` | 浏览器端、仅公钥的 score 上报客户端 | Browser |
| `@langfuse/tracing` | 基于 OTel 的追踪函数（`startObservation` 等） | Universal JS |
| `@langfuse/otel` | `LangfuseSpanProcessor`，把 trace 导出到 Langfuse | Node.js ≥ 22 |
| `@langfuse/openai` | OpenAI SDK 自动追踪集成 | Universal JS |
| `@langfuse/langchain` | LangChain 的 `CallbackHandler` | Universal JS |

JS/TS 追踪建立在 OpenTelemetry 上，必须先注册 `LangfuseSpanProcessor`，推荐独立 `instrumentation.ts`：

```ts
filename="instrumentation.ts"
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

export const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor()],
});

sdk.start();
```

在应用入口**最先** import 它，让后续所有 import 都在追踪已启用时执行：

```ts
filename="index.ts"
import { sdk } from "./instrumentation"; // 必须是第一个 import
```

> ⚠️ 必须在启动"需要被追踪的逻辑"之前完成初始化，否则丢数据；`@opentelemetry/sdk-node` 需锁定 `>=0.202.0 <0.300.0`。

**Next.js**：`@vercel/otel` v2+ 可用 `registerOTel({ spanProcessors: [new LangfuseSpanProcessor()] })` 注册；v2 之前基于 OTel JS SDK v1，无法加载基于 v2 的 Langfuse 包。直接用上面的 `NodeSDK` 方式则没有版本要求。**浏览器端**不要用追踪 SDK：它用 secret key 鉴权，绝不能进浏览器或移动端——前端只通过 `@langfuse/browser` 上报 score，浏览器侧 LLM 调用请经你的后端或代理并在那里埋点。

### 2.3 启用、禁用与本地开发

- 只要设置了 API key，追踪默认**启用**；用环境变量关闭：`export LANGFUSE_TRACING_ENABLED=false`，Python 也可用构造参数 `tracing_enabled`。
- 本地开发可用 langfuse-lite（beta，本地模拟器，非生产部署方式）：`npx -y langfuse-lite serve` 后把 `LANGFUSE_BASE_URL=http://localhost:3000`、`LANGFUSE_PUBLIC_KEY=pk-lf-local`、`LANGFUSE_SECRET_KEY=sk-lf-local` 指过去，埋点代码与连 Cloud 完全一致。流程见第 02 章。

## 3. 三种埋点方式

官方原生集成（OpenAI、LangChain、Vercel AI SDK、LangGraph 等）会自动生成正确的 observation 类型与结构，能用就优先用（选型见第 05 章）。手动埋点时两个 SDK 各有三种方式，**三者完全可互操作**——装饰器创建的 observation 可以嵌进上下文管理器，手动 observation 也能与原生集成混用。

**图 3-2：埋点方式选型决策树**

```mermaid
flowchart TD
    START["开始埋点"] --> Q1{"框架或模型库<br/>有官方 Langfuse 集成吗？"}
    Q1 -->|"有"| INT["用原生集成<br/>OpenAI / LangChain / Vercel AI SDK 等<br/>见 05 章"]
    Q1 -->|"没有"| Q2{"Python 或 JS/TS 项目？"}
    Q2 -->|"是"| SDK["用 Langfuse SDK 手动埋点<br/>上下文管理器 / observe / 手动 observation<br/>见本章 3.1-3.3"]
    Q2 -->|"否"| Q3{"应用已在输出 OTel spans？"}
    Q3 -->|"已有 OTel"| EXISTING["把 Langfuse OTLP 端点<br/>接入现有管道<br/>见 05 章"]
    Q3 -->|"其它语言"| OTEL["用该语言的 OpenTelemetry SDK<br/>发到 Langfuse OTLP 端点<br/>见 05 章"]
```

> 🖼️ 静态图：[PNG](diagrams/03-02-instrumentation-decision.png) ｜ [SVG](diagrams/03-02-instrumentation-decision.svg)



看图要点：Python / JS/TS 之外的运行时（Go、Java、Rust 等）没有 Langfuse SDK，走 OpenTelemetry 通用路径，Langfuse 侧界面与数据模型完全一致。

### 3.1 上下文管理器（推荐首选）

上下文管理器创建新 observation 并在 `with` 块内把它设为 OTel 激活上下文，块内创建的所有 observation 自动成为其子节点，退出时自动结束。Python 用 `start_as_current_observation()`，`as_type` 指定类型：

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(
    as_type="span",
    name="user-request-pipeline",
    input={"user_query": "Tell me a joke"},
) as root_span:
    with propagate_attributes(user_id="user_123", session_id="session_abc"):
        with langfuse.start_as_current_observation(
            as_type="generation", name="joke-generation", model="gpt-4o"
        ) as generation:
            generation.update(output="Why did the span cross the road?")

    root_span.update(output={"final_joke": "..."})
```

JS/TS 用 `startActiveObservation()`：传入回调，新 span 在回调作用域内保持激活并自动结束，跨 `await` 边界不丢上下文：

```ts
import { startActiveObservation, startObservation } from "@langfuse/tracing";

await startActiveObservation("user-request", async (span) => {
  span.update({ input: { query: "Capital of France?" } });

  const generation = startObservation(
    "llm-call",
    { model: "gpt-4", input: [{ role: "user", content: "Capital of France?" }] },
    { asType: "generation" }
  );
  generation.update({ output: { content: "Paris." } }).end();

  span.update({ output: "Answered." });
});
```

### 3.2 装饰器 / observe 包装器

装饰器自动捕获被包函数的入参、返回值、耗时与异常，不改函数内部逻辑。Python 用 `observe()` 装饰，同步异步都支持：

```python
from langfuse import observe

@observe()
def my_data_processing_function(data, parameter):
    return {"processed_data": data, "status": "ok"}

@observe(name="llm-call", as_type="generation")
async def my_async_llm_call(prompt_text):
    return "LLM response"
```

捕获大体积输入/输出有开销，可按装饰器关闭（`capture_input=False`、`capture_output=False`），或用环境变量 `LANGFUSE_OBSERVE_DECORATOR_IO_CAPTURE_ENABLED` 全局开关。

JS/TS 的 `observe()` 是**包装函数**而非 `@` 语法装饰器：返回一个带追踪的新函数，函数内部用 `updateActiveObservation()` 更新当前 observation（拿不到引用时更新"当前激活" observation 的另一个途径是 Python 的 `langfuse.update_current_span()` / `langfuse.update_current_generation()`）：

```ts
import { observe, updateActiveObservation } from "@langfuse/tracing";

async function fetchData(source: string) {
  updateActiveObservation({ metadata: { source: "API" } });
  return { data: `some data from ${source}` };
}

const tracedFetchData = observe(fetchData, { name: "fetch-data", asType: "span" });
const result = await tracedFetchData("API");
```
装饰器嵌套时函数调用层级自动反映为 observation 层级（机制见第 5 节）。

### 3.3 手动创建 observation

需要精确控制生命周期时用手动方式，典型场景：记录与主流程并行但应归入同一 trace 的工作（如请求触发的后台任务）；observation 的开始与结束由不连续事件决定；在进入上下文块之前就要拿到对象引用。

Python 用 `start_observation()`：

```python
from langfuse import get_client

langfuse = get_client()

span = langfuse.start_observation(name="manual-span")
span.update(input="Data for side task")
child = span.start_observation(name="child-span", as_type="generation")
child.end()
span.end()
```

> ⚠️ 手动创建的 observation **必须自己调用 `.end()`**，否则在 Langfuse 里表现为不完整或缺失。`start_as_current_observation()` 配合 `with` 语句会自动结束。

手动方式的三条关键语义（Python 与 JS/TS 一致）：**不切换上下文**（主流程后续 observation 仍挂原来的激活节点）；**父子关系**取创建那一刻的激活 observation；**子节点要挂它下面时用该对象自身的方法**。官方示例展示三条语义叠加后的树形：

```python
from langfuse import get_client

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="main-operation") as main_operation_span:
    # 1. 手动 span：是 main-operation 的子节点，但不改变激活上下文
    manual_side_task = langfuse.start_observation(name="manual-side-task")
    manual_side_task.update(input="Data for side task")

    # 2. 挂到 main-operation（而非 manual-side-task）下
    with langfuse.start_as_current_observation(as_type="span", name="core-step-within-main") as core_step_span:
        core_step_span.update(output="Core step finished")

    # 3. 手动 span 可在任意时点结束
    manual_side_task.end()
    main_operation_span.update(output="Main operation finished")

# 期望结构：main-operation 下并排 manual-side-task 与 core-step-within-main
```

JS/TS 对应 `startObservation()`，子节点用返回对象的方法创建：

```ts
import { startObservation } from "@langfuse/tracing";

const span = startObservation("user-request", {
  input: { query: "What is the capital of France?" },
});

const toolCall = span.startObservation(
  "fetch-weather",
  { input: { city: "Paris" } },
  { asType: "tool" } // 默认为 span；asType 决定类型
);

toolCall.update({ output: { temperature: "15°C" } }).end();
span.update({ output: "Successfully answered user request." }).end();
```

## 4. Observation 类型全景

observation 类型决定该步骤在 trace 树里的图标、可用字段与过滤维度。框架集成自动设置类型（如 LangChain 的 `@tool` 方法自动标为 `tool`）；手动埋点用 `as_type`（Python，SDK ≥ 3.3.1）或 `asType`（JS/TS，SDK ≥ 4.0.0）。

| 类型 | 用途 | 关键字段 / 特点 | 典型场景 |
|---|---|---|---|
| `event` | 基础构件，记录离散时间点 | 无时长 | 标记某时刻发生的事 |
| `span` | 通用类型，一段时间的工作 | 时长、input/output | 请求处理、编排步骤 |
| `generation` | 一次 AI 模型调用 | `model`、`usage_details`、`cost_details`；只有它生成 trace 的 messages | LLM 补全、对话回复 |
| `agent` | 决定应用流程、在 LLM 引导下使用工具 | 编排类节点 | Agent workflow、多步推理主体 |
| `tool` | 单个动作（函数或 API 调用） | 可被 LLM-as-a-judge 按类型过滤 | 天气 API、下单函数 |
| `chain` | 应用步骤之间的衔接 | 传递上下文 | retriever → LLM 的中间环节 |
| `retriever` | 只读的数据检索步骤 | 不改变状态 | 向量库、数据库、知识源查询 |
| `evaluator` | 评估 LLM 输出的相关性/正确性/有用性 | 输出含评分与理由 | 质量校验函数 |
| `embedding` | 一次 embedding 调用 | 可含 `model`、token 用量与成本 | 文本向量化 |
| `guardrail` | 防护组件，拦截恶意内容或越狱 | 输出含拦截判定 | 内容安全检查 |

设置类型的三种位置，Python 示例：

```python
from langfuse import observe, get_client

# 1. 装饰器
@observe(as_type="agent")
def run_agent_workflow(query):
    return process_with_tools(query)

# 2. 上下文管理器
langfuse = get_client()
with langfuse.start_as_current_observation(as_type="embedding", name="embedding-generation") as obs:
    obs.update(output=model.encode(["text to embed"]))

# 3. 手动创建
transform_span = langfuse.start_observation(as_type="chain", name="transform-text")
```

```ts
// JS/TS：asType 选项，位置与 Python 一致
import { startActiveObservation } from "@langfuse/tracing";

await startActiveObservation(
  "agent-workflow",
  async (agentObservation) => {
    agentObservation.update({ input: { query: "What's the weather in Paris?" } });
    agentObservation.update({ output: await processWithTools(query) });
  },
  { asType: "agent" }
);
```

> 💡 类型直接影响功能：只有 `generation` 进入成本/token 统计并生成 messages；evaluator 与仪表盘按名字+类型定位。拿不准时：LLM 调用给 `generation`，工具给 `tool`，检索给 `retriever`，编排主体给 `agent`。

## 5. 嵌套与上下文传播

嵌套不需要手工维护父子：SDK 方法基于 OpenTelemetry 上下文传播，`start_as_current_observation` / `startActiveObservation` 创建的 observation 自动挂到"创建那一刻激活的 observation"下，异步代码里也成立。要做对的是**结构设计**，官方 best practices 给出以下硬规则。

### 5.1 一棵正确的 trace 树长什么样

- LLM 调用必须是 `generation`，**每次模型调用一个**，与工具调用交错出现。
- 工具调用（`tool`）挂在**编排它的 agent/span 之下**，与请求它的 `generation` **平级**——不要让 tool 悬在 trace 根上。
- **不要用一个大 generation 包住整个 agent loop**、只记录最终输出。那会丢失：每步工具结果之后模型做了什么决策、每步的 thinking、以及是哪次工具调用撑爆了上下文窗口（成本优化的关键线索）。
- 推理模型的 **thinking（reasoning）** 要记录在每个 generation 上——它是解释"为什么调了这个工具"的直接证据。

**图 3-3：一个 RAG/Agent 请求的正确 trace 树**

```mermaid
flowchart TD
    ROOT["user-request（根 observation，span）<br/>承载整体 input 与 output"]
    ROOT --> RET["retrieve-context（retriever）<br/>向量库检索"]
    ROOT --> GEN1["classify-intent（generation）"]
    ROOT --> AGENT["support-agent（agent，编排主体）"]
    AGENT --> GEN2["generate-response（generation）"]
    AGENT --> TOOL["lookup-order（tool）<br/>与请求它的 generation 平级"]
    AGENT --> GEN3["generate-response（generation）<br/>第二次模型调用"]
```

> 🖼️ 静态图：[PNG](diagrams/03-03-trace-tree-rag-agent.png) ｜ [SVG](diagrams/03-03-trace-tree-rag-agent.svg)



看图要点：根 observation 是树顶且承载整体 input/output；`tool` 是 `agent` 的子节点、与两次 `generation` 平级；两次模型调用是两个独立 `generation`，不是一个聚合节点。

### 5.2 多智能体 / 子代理的嵌套

官方给出两种组织方式，按"调试时想看到什么"选择。

**模式 A：每个 agent 一条 trace，session 串联。** 多个 agent 各自成 trace，用相同 `session_id` 归组、`trace_name` 区分角色（LangGraph 集成示例的做法）。适合 agent 边界清晰、想按 agent 分别分析的场景。

**模式 B：子代理并入主 trace**，得到完整调用链。要分别解决两个问题：怎么把子代理挂到主 trace 上，以及这棵树应该长什么样。

**怎么挂上去。** 子代理与主代理不在同一个上下文里时，用 `trace_context={"trace_id": ...}`（Python）或 `parentSpanContext`（JS/TS）指定归属，trace id 用 `langfuse.create_trace_id()`（Python）/ `createTraceId()`（JS/TS）生成，支持 seed 确定性生成。官方 LangGraph 嵌套示例的做法是：先 `Langfuse.create_trace_id()`，再在一个名为 `call-research-sub-agent` 的 span 上传入 `trace_context`，把子代理的运行包在这个 span 里（见[《05》](05-integrations-集成选型指南.md)第 4.1 节）。子代理会形成独立的 message 线程（见第 6 节）。

**树长什么样。** 官方 Agent Skill 的 *Multi-agent systems (subagent dispatch)* 一节给出四条规则（文档站没有单独列出这一节）：

1. **子代理自身的执行类型用 `agent`，不要用 `tool` 或 `span`。** 只记一个裸的 tool/span，会把子代理内部的结构全部藏起来；用 `agent` 才能让它在 Agent Graph 里成为独立节点。
2. **同一次子代理调用不要同时发 dispatch 和 execution 两个节点。** 既发一个 tool 类型的 dispatch span、又发一个 agent 类型的 observation，并且两者平级，等于把一件事记了两遍。拿得到子代理的实际执行，就只发 `agent` observation；只有在完全看不到子代理内部做了什么时，才退而保留一个裸 tool span。
3. **递归嵌套。** 子代理的 `agent` observation 挂在编排它的 `agent` 或 `span` 之下，与**请求它的 `generation` 平级**。在子代理内部，它自己的 generation、tool 调用和更下一层的子代理都挂在这个 `agent` observation 之下；每个 tool 或下层子代理都与请求它的 generation 平级，而不是它的子节点。
4. **给子代理起可区分的名字。** 框架常给所有子代理同一个泛化的角色名，在树和图里分不清（Agent Graph 的节点按名字合并）。框架不给名字时，按子代理实际承担的任务或角色起名，例如官方 LangGraph 示例用 `run_name` 设为 `research-sub-agent`。

**图 3-4：多智能体/子代理的嵌套规则**

```mermaid
flowchart TD
    MAIN["orchestrator-agent<br/>agent，主代理"]
    GENM["plan-next-step<br/>generation<br/>决定派发子代理"]
    SUB["research-sub-agent<br/>agent，子代理<br/>与请求它的 generation<br/>平级"]
    REPLY["compose-reply<br/>generation"]
    GENS["summarize-findings<br/>generation"]
    TOOLSUB["web-search<br/>tool"]
    SUB2["verify-sources<br/>agent，下层子代理"]
    MAIN --> GENM
    MAIN --> SUB
    MAIN --> REPLY
    SUB --> GENS
    SUB --> TOOLSUB
    SUB --> SUB2
```

> 🖼️ 静态图：[PNG](diagrams/03-04-multi-agent-nesting.png) ｜ [SVG](diagrams/03-04-multi-agent-nesting.svg)



看图要点：子代理的 `agent` observation 是主代理的子节点，与请求它的 `plan-next-step` generation 平级，而不是外面再套一层 dispatch span；子代理内部的 generation、tool 和更下一层的子代理同样互相平级。按规则 2，不要再为同一次调用额外发一个 tool 类型的“派发”节点。若改为模式 A，`research-sub-agent` 整棵子树会成为一条独立 trace，靠同一个 `session_id` 与主 trace 归到一起。

### 5.3 上下文传播的边界情况

- **手动 observation**：见 3.3 节三条语义——它不改变激活上下文，全局方法创建的后续 observation 不会挂到它下面。
- **异步代码**：优先用 SDK helper（上下文管理器、`startActiveObservation`、装饰器）而非裸 OTel 调用，避免跨 `await` 丢上下文。
- **多线程 / 多进程（Python）**：线程池场景安装 OpenTelemetry threading instrumentor（`from opentelemetry.instrumentation.threading import ThreadingInstrumentor` 后 `ThreadingInstrumentor().instrument()`）让上下文跨线程流动；多进程参照 OpenTelemetry 官方指引；跨服务/进程见第 04 章。
- **孤儿 observation**：observation 引用的父节点若从未被导出（被过滤、丢弃或未发送），它会显示在 trace 根部而非预期父节点下——确保每个被引用的父 observation 确实被导出（过滤见第 14 节）。
- **trace/observation ID**：遵循 W3C Trace Context，trace id 是 32 位小写十六进制、observation id 是 16 位；不能自定义 observation id，但可用 `create_trace_id(seed=...)`（Python）/ `createTraceId()`（JS/TS）生成确定性 trace id 关联外部系统；读取当前 id 用 `langfuse.get_current_trace_id()` / `get_current_observation_id()` 或 `getActiveTraceId()` / `getActiveSpanId()`。

## 6. 输入与输出

### 6.1 根 observation 承载整体 input/output

v4 中 trace 的 input/output **镜像根 observation**（trace 内第一个 observation）上设置的值；trace 级 input/output 字段已废弃。规则：整体请求与响应写到根 observation（或工作流 observation）；每一步自己的 input/output 写到代表该步骤的 observation 上。

根 observation 的 input/output 出现在 tracing 表、被 evaluator 读取、在 dataset 实验中跨 run 对比，值得花心思：聊天应用 input 放用户消息、output 放助手回复，而不是堆原始 JSON；原始报文放 `metadata`。

```python
from langfuse import get_client, observe

langfuse = get_client()

with langfuse.start_as_current_observation(
    as_type="span",
    name="user-request",
    input={"query": "What is the capital of France?"}  # 成为 trace input
) as root_span:
    with langfuse.start_as_current_observation(as_type="generation", name="llm-call", model="gpt-4o") as gen:
        gen.update(output="Paris is the capital of France.")
        # generation 的 input/output 与 trace 的 input/output 是两回事

    root_span.update(output={"answer": "Paris"})  # 成为 trace output
```

装饰器写法：用 `langfuse.update_current_span(input=..., output=...)` 更新当前（根）observation，即可更新 trace input/output。

```ts
import { startActiveObservation } from "@langfuse/tracing";

await startActiveObservation("my-pipeline", async (rootSpan) => {
  const result = await processRequest("What's the weather like?");

  rootSpan.update({
    input: { query: "What's the weather like?" },
    output: { response: result },
  });
});
```

注意：observation 级 evaluator 读取的是**它所评估的那条 observation** 的 input/output；若评估载荷与函数返回值不同，就要在该 observation 上显式设置（见第 07 章）。

### 6.2 Messages 视图与支持的消息格式

trace 详情页的 **Messages** 标签把该 trace 的 LLM 调用整理成系统/用户/助手/工具消息，重复历史只显示一次：

- **只有 `generation` 会产生 messages**；`tool` 的输出自动挂到对应 tool call 上。
- 多数应用每次调用都重发历史消息，Langfuse 从每个 generation 的 input 里只取**尚未显示过**的消息，再追加其 output：

```text
Generation 1  input:  User: Refund order 123.
              output: Assistant: [calls refund_order]
Tool          output: Refund succeeded.
Generation 2  input:  （重复历史不再显示）  output: Assistant: Your refund is on its way.
```

generation 的 input/output 按**消息格式**解析后以带角色标签的可读形式渲染。Langfuse 按 payload 形状自动识别，不依赖 provider 标签：

| 格式 | 覆盖范围 |
|---|---|
| OpenAI | Chat Completions / Responses API 及 OpenAI 兼容 API |
| Anthropic | Messages API |
| Google | Gemini 与 Vertex AI |
| LangChain | LangChain / LangGraph 消息 |
| Vercel AI SDK | AI SDK prompts 与 responses |
| OpenTelemetry GenAI | GenAI 语义约定（含 Microsoft Agent Framework spans） |
| Pydantic AI / Semantic Kernel / agno / koog | 各自框架的消息历史 |
| Langfuse agent plugins | 编码智能体的 Langfuse 插件消息 |

没有专属格式的 provider（如 Amazon Bedrock、Mistral、Cohere）走通用检测。所有格式归一化为带 `role`（`system` / `user` / `assistant` / `tool`）与 `parts`（`text`、`reasoning`、`tool-call`、`tool-result`、`file` 等）的消息列表。若 input/output 显示为原始 JSON，先检查是否用了受支持的消息格式。Messages 为空或不完整的三种原因：没有 generation；generation 的 input/output 为空（写到了父 span 上）；generation/tool 总数超过 1,000 或消息总量超 100 万字符（拆小 trace）。

多线程：guardrail 检查、子代理、并行 LLM 调用会让一条 trace 有多个 message 线程；generation 的 input 能接续哪个线程就加入哪个线程，否则开新线程（上下文压缩后丢弃历史的 generation 也开新线程）。深嵌套线程默认折叠，点 **Show** 展开。

> 💡 想让 session 视图回放完整对话：同一会话每条 trace 设相同 `session_id`，并在每个 generation 的 input 中忠实重复此前的角色化消息历史（system 消息单独存在不连接轮次）。session 完整设置见第 04 章。

### 6.3 thinking / reasoning

推理模型在回答或调用工具前产出 thinking（reasoning）。官方 best practices 要求**每个 generation 都记录 thinking**——它是调试"模型为什么做某个决策"的关键材料。集成通常自动捕获；手动埋点时把 reasoning 内容作为 generation 输入/输出里的 reasoning 部分写入（Messages 视图以 `reasoning` part 展示）。

## 7. Generation 细节

`generation` 是唯一承载模型调用专属信息的 observation 类型：

| 字段 | 作用 | 备注 |
|---|---|---|
| `model` | 模型名 | Langfuse 按它在模型定价表查价；名字对不上就算不出成本 |
| `model_parameters` | 生成参数（如 temperature 等） | generation 专属字段 |
| `usage_details` | token 用量：`input`、`output`、`cache_read_input_tokens` 等 | `total` 可省略，自动按分项求和 |
| `cost_details` | 显式 USD 成本，可覆盖自动计价 | 可选；省略时按模型定义推断 |
| `completion_start_time` | 首个 token 的开始时间 | 用于计算 TTFT（首 token 延迟） |
| `level` / `statusMessage` | 状态与错误信息 | 第 10 节 |

token 与成本的记账规则、模型定价管理见[《04 · Tracing 属性会话与成本》](04-tracing-属性会话与成本.md)；这里只讲埋点时要写什么。大多数集成自动填好；手动埋点示例：

```python
from langfuse import get_client

langfuse = get_client()

with langfuse.start_as_current_observation(
    as_type="generation",
    name="anthropic-completion",
    model="claude-3-opus-20240229",
    input=[{"role": "user", "content": "Hello, Claude"}]
) as generation:
    response = anthropic_client.messages.create(
        model="claude-3-opus-20240229",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello, Claude"}]
    )

    generation.update(
        output=response.content[0].text,
        usage_details={  # "total" 可省略，自动求和
            "input": response.usage.input_tokens,
            "output": response.usage.output_tokens,
            "cache_read_input_tokens": response.usage.cache_read_input_tokens
        },
        # 可选：显式写入 USD 成本；否则由 Langfuse 按模型定义推断
        cost_details={"input": 1, "cache_read_input_tokens": 0.5, "output": 1},
    )
```

```ts
import { startObservation } from "@langfuse/tracing";

const generation = startObservation(
  "llm-call",
  { model: "gpt-4", input: [{ role: "user", content: "What is the capital of France?" }] },
  { asType: "generation" }
);

// ... LLM 调用逻辑 ...

generation.update({
  usageDetails: { input: 10, output: 5, total: 15 },
  costDetails: { input: 1, output: 1, total: 2 }, // 可选；省略则按模型定义推断
  output: { content: "The capital of France is Paris." },
});

generation.end();
```

手动记录首 token 延迟（TTFT）：Python 用 `generation.update(completion_start_time=datetime.datetime.now(), ...)`；JS/TS 用 `span.update({ completionStartTime: new Date().toISOString() })`。prompt 与 trace 的关联：prompt 由 Langfuse 管理时，可把所用 prompt 版本链到 generation 上，按版本对比指标——见第 06 章。

## 8. 属性传播 propagate_attributes()

trace 级属性（`user_id`、`session_id`、`metadata`、`version`、`tags`、Python 的请求级 `environment`，另有 `trace_name` / `traceName`）经 `propagate_attributes()`（Python）/ `propagateAttributes()`（JS/TS）设置后，复制到该 trace 内**每个** observation——这是 v4 模型下各维度过滤与统计生效的前提。各属性的设计取舍见第 04 章，本节只讲"在哪里设置、如何传播"。

```python
from langfuse import get_client, propagate_attributes

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="user-workflow"):
    with propagate_attributes(
        user_id="user_123",
        session_id="session_abc",
        metadata={"experiment": "variant_a"},
        version="1.0",
        environment="staging",
        trace_name="user-workflow",
    ):
        with langfuse.start_as_current_observation(as_type="generation", name="llm-call"):
            pass
```

```ts
import { startActiveObservation, propagateAttributes, startObservation } from "@langfuse/tracing";

await startActiveObservation("user-workflow", async () => {
  await propagateAttributes(
    { userId: "user_123", sessionId: "session_abc", metadata: { experiment: "variant_a" }, version: "1.0" },
    async () => {
      const generation = startObservation("llm-call", { model: "gpt-4" }, { asType: "generation" });
      generation.end();
    }
  );
});
```

配合装饰器时在最外层被装饰函数里尽早调用（`with propagate_attributes(...)`），内层被装饰函数自动继承这些属性。

**跨服务传播**：加 `as_baggage=True`（Python）/ `asBaggage: true`（JS/TS）后，属性经 OTel baggage 随 HTTP 头传到下游服务：

```python
with propagate_attributes(user_id="user_123", session_id="session_abc", as_baggage=True):
    requests.get("https://service-b.example.com/api")
```

> ⚠️ 启用 baggage 后属性会加进**所有**出站 HTTP 头，只能传追踪所需的非敏感值。Python 中 `environment` 以 `langfuse_environment` baggage 传播，优先于下游本地的 `LANGFUSE_TRACING_ENVIRONMENT` 或客户端级 environment。

## 9. 多模态与媒体

Langfuse 完整支持文本、图片、音频及其它附件的多模态 trace，媒体可放在 observation 的 `input`、`output`、`metadata` 里。三条路径：

**1. base64 data URI（默认自动处理）**：SDK 自动从多模态 LLM 常用的 base64 data URI 中抽取媒体，上传到对象存储并在 trace 里放引用，升级到最新 SDK 即可，无需额外代码。

> 💡 大体积 base64 媒体未经 SDK 处理就到达服务端时，Langfuse 会做服务端兜底处理——但这是 fallback，官方强烈建议在客户端或 SDK 侧完成处理。

**2. 外部 URL（直接渲染）**：媒体不上传，UI 直接从源地址渲染，支持 Markdown 图片（`![Alt text](https://example.com/image.jpg)`）与 OpenAI 的 `image_url` content part 等常见格式。

**3. LangfuseMedia（自定义附件）**：媒体不是 base64、或需要更强控制时，用 `LangfuseMedia` 包一层再放进 input/output/metadata/dataset item（Python 来自 `langfuse.media`，JS/TS 来自 `@langfuse/core`）：

```python
from langfuse import get_client
from langfuse.media import LangfuseMedia

with open("static/bitcoin.pdf", "rb") as pdf_file:
    pdf_bytes = pdf_file.read()

pdf_media = LangfuseMedia(content_bytes=pdf_bytes, content_type="application/pdf")

langfuse = get_client()
with langfuse.start_as_current_observation(as_type="span", name="analyze-document") as span:
    span.update(input={"document": pdf_media}, metadata={"file_size": len(pdf_bytes)})
    # ... 处理文档 ...
    span.update(output={"summary": "This document explains Bitcoin...", "original": pdf_media})
```

JS/TS 写法：`new LangfuseMedia({ source: "bytes", contentBytes: fs.readFileSync(...), contentType: "application/pdf" })`，之后与普通值一样放进 `startObservation` 的 input 或 `update` 的 output。底层机制：上传走带内容校验（长度/类型/SHA256）的 presigned URL，按项目+类型+SHA256 去重，原内容替换为标准引用 token：

```text
@@@langfuseMedia:type={MIME_TYPE}|id={LANGFUSE_MEDIA_ID}|source={SOURCE_TYPE}@@@
```

UI 依据该 token 内联渲染；`resolve_media_references()`（Python）/ `langfuse.media.resolveReferences()`（JS/TS，`@langfuse/client`）可把引用还原为 base64 data URI，用于微调数据准备、回放或 dataset run。

**可用性须知**：

- Cloud：多模态附件当前免费，官方保留未来引入新计费维度的可能。
- 自托管：需自行配置对象存储（`LANGFUSE_S3_MEDIA_UPLOAD_*` 环境变量，S3 兼容 API 均可）；单个附件上限由 `LANGFUSE_S3_MEDIA_MAX_CONTENT_LENGTH` 控制（默认 `1000000000` 字节即 1 GB）；浏览器上传文件到 dataset item 另有 100 MB 上限。
- External S3 Media（媒体留在你自己的 S3 桶，用 `s3://<bucket>/<key>` 引用）是 **Enterprise** 功能。
- 支持格式覆盖图片（png/jpg/webp/gif 等）、音频（mp3/wav/ogg 等）、视频（mp4/webm/mov 等）、文档（pdf/docx/xlsx/pptx 等）与数据/压缩格式，完整 MIME 列表见官方 multi-modality 页面。

## 10. Log level 与错误记录

每个 observation 有 `level` 属性，取值为四个字符串之一：`DEBUG`、`DEFAULT`、`WARNING`、`ERROR`（无数值编码，API、导出与过滤器都用这些字符串；未设置存为 `DEFAULT`）。配套 `statusMessage`（Python 参数名 `status_message`）补充上下文。trace 详情页可按 level 过滤（如隐藏 DEBUG）。

```python
from langfuse import observe, get_client

langfuse = get_client()

with langfuse.start_as_current_observation(as_type="span", name="my-operation") as span:
    # 创建时设置
    with span.start_as_current_observation(
        name="potentially-risky-operation",
        level="WARNING",
        status_message="Operation may fail"
    ) as risky_span:
        # ... 执行 ...
        # 或稍后更新
        risky_span.update(level="ERROR", status_message="Operation failed with unexpected input")

# generation 同理：generation.update(level="ERROR", status_message="Model returned malformed output")
```

JS/TS 用 `updateActiveObservation({ level: "WARNING", statusMessage: "This is a warning" })` 或 `span.update({ level, statusMessage })`；拿不到引用时 Python 用 `langfuse.update_current_span(level=..., status_message=...)`。

直接经 OpenTelemetry 端点上报时，level 的推导顺序：

1. 有 `langfuse.observation.level` span 属性则用之（大小写不敏感，常用别名自动映射：`TRACE`/`VERBOSE` → `DEBUG`，`INFO`/`LOG`/`NOTICE`/`OK`/`SUCCESS` → `DEFAULT`，`WARN` → `WARNING`，`FATAL`/`CRITICAL` → `ERROR`；未知值忽略进入下一规则）；
2. 否则，OTel status 为 `ERROR` 的 span 记为 `ERROR`；
3. 否则 `DEFAULT`。

`statusMessage` 取自 `langfuse.observation.status_message` 属性，回退到 span 的 OTel status message；OTel 日志记录的 severity 字段（`SeverityNumber`、`SeverityText`）**不会**被读取。OpenAI 与 LangChain 集成会按响应/执行情况自动设置 level 与 statusMessage。

## 11. Agent Graphs

Agent Graph 是 trace 的图形视图，展示多步 agent 工作流的节点与连线。两种出现方式：trace 中只要存在 `span`、`event`、`generation` 之外类型的 observation（如 `agent`、`tool`、`retriever`、`evaluator`、`guardrail`），Langfuse 就基于 observation 时序与嵌套自动生成图；使用 LangGraph 集成时图自动出现。

同一 trace 有两种画法，用图左上角 **Aggregated / Expanded** 开关切换（选择会被记住）：

| | Aggregated（默认） | Expanded（"按实际运行"） |
|---|---|---|
| 一个节点是… | 一个**唯一的步骤名** | 一次**具体调用** |
| 重复调用 | 合并为带计数的单节点（如 `retrieve_docs (3/3)` 表示跑了 3 次） | 各自为独立节点 |
| 循环 | 画成环（边回绕） | 展开成无环 DAG，按执行顺序 |
| 阅读感受 | agent 的整体**形态** | 逐行的**实际执行** |
| 适用 | 快速把握结构与复杂度 | 跟踪/调试某次具体执行 |

两种视图没有对错：理解 agent 结构用 Aggregated，逐步走一遍某次运行用 Expanded。trace 树（Tree）、Agent Graph（Graph）与时间线（Timeline）在 trace 详情页可并列查看。

## 12. MCP 追踪

[Model Context Protocol（MCP）](https://modelcontextprotocol.io/) 应用中，MCP client 与 MCP server 默认各自产生**独立 trace**——适合需要清晰服务边界、或 client/server 由不同团队管理的场景。若想把整条请求流合成一条 trace，用 MCP 的 `_meta` 字段约定传播 OpenTelemetry 上下文（W3C Trace Context 格式），四步：

1. 在 client 侧提取当前 trace context；
2. 注入 MCP tool call 的 `_meta` 字段；
3. 在 server 侧提取并恢复该 context；
4. server 侧所有操作继承 client 的 trace context，形成从 client 到 server 再到外部 API 的连通 trace。

端到端实现（OpenAI + Exa API + Langfuse）见官方 [langfuse-examples 仓库的 mcp-tracing 示例](https://github.com/langfuse/langfuse-examples/tree/main/applications/mcp-tracing)。

> 💡 合并与分离没有标准答案：合并便于端到端排障，分离便于厘清服务边界。跨服务追踪的通用机制（trace id、baggage）见第 04 章。

## 13. 性能与可靠性：后台异步、flush、采样

### 13.1 后台异步与批量

所有集成与 SDK 都在后台排队、批量发送，批量大小由时间与数量共同决定。默认值（Python 与 JS/TS 一致，基于 OpenTelemetry batch span processor）：**每 5 秒或攒够 512 spans 发一批**，先到先发。

| 配置 | Python | JS/TS | 环境变量 |
|---|---|---|---|
| 批量条数上限 | `flush_at` | `flushAt` | `LANGFUSE_FLUSH_AT` |
| 发送间隔（秒） | `flush_interval` | `flushInterval` | `LANGFUSE_FLUSH_INTERVAL` |

```python
from langfuse import Langfuse

langfuse = Langfuse(flush_at=100, flush_interval=1)
```

JS/TS 在 `LangfuseSpanProcessor` 上配置同名选项：`new LangfuseSpanProcessor({ flushAt: 100, flushInterval: 1 })`。

可靠性承诺：请求完全异步，几乎不增加应用延迟；**SDK 自身错误被捕获并记录，不会拖垮你的应用**。`flush()` 遇网络问题会记录错误并重试该批次，从不抛异常。

### 13.2 flush：按运行形态决定要不要显式调用

| 运行形态 | 是否需要显式 flush | 做法 |
|---|---|---|
| 长生命周期（web 服务、常驻 worker） | 不需要 | 后台 exporter 持续运行，按 5 秒 / 512 spans 自动发送 |
| 短生命周期（脚本、批处理、notebook） | **必须** | 退出前 `langfuse.flush()`（Python）；JS/TS `await langfuseSpanProcessor.forceFlush()` 或 `await sdk.shutdown()` |
| Serverless（Lambda、Vercel、Cloudflare Workers） | **必须** | 见下文三种手段 |

Python：

```python
from langfuse import get_client

langfuse = get_client()
# ... 创建 traces 与 observations ...
langfuse.flush()    # 阻塞直到缓冲数据被后台线程处理完
langfuse.shutdown() # 或：flush + 等待后台线程结束；SDK 已注册 atexit 钩子，但 serverless 等
                    # atexit 不可靠的场景建议手动调用
```

JS/TS：从 OTEL 初始化文件导出 processor，在函数返回前 `forceFlush()`：

```ts
filename="instrumentation.ts"
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

// 导出 processor 以便稍后 flush；exportMode: "immediate" 为 serverless 可选
export const langfuseSpanProcessor = new LangfuseSpanProcessor({ exportMode: "immediate" });

const sdk = new NodeSDK({ spanProcessors: [langfuseSpanProcessor] });
sdk.start();
```

```ts
filename="handler.ts"
import { langfuseSpanProcessor } from "./instrumentation";

export async function handler(event, context) {
  // ... 应用逻辑 ...
  await langfuseSpanProcessor.forceFlush(); // 退出前刷新
}
```

Serverless 三种手段（可组合）：显式 flush（如上）；`waitUntil`（Vercel 与 Cloudflare Workers 支持，先返回响应、后台等 flush 完成）；`flushAt=1` 或 `exportMode: "immediate"` 让事件即发。Vercel Cloud Functions 惯用法是在 route 里用 `after` 工具调度 `forceFlush()`。注意：JS/TS 里 `LangfuseClient.flush()` 只发送待发的 **scores**，不含 tracing spans——导出 span 必须用 `await langfuseSpanProcessor.forceFlush()` 或 `await sdk.shutdown()`。

### 13.3 采样

采样在**客户端**完成，默认 `1`（全量）；设为 `0.2` 表示只收集约 20% 的 trace。采样按 **trace 级**决策：一条 trace 未被采样，其内部所有 observations 与 scores 都不发送，能显著降低高流量应用的数据量。

```python
# Python：环境变量 LANGFUSE_SAMPLE_RATE=0.5，或构造参数
from langfuse import Langfuse, get_client
import os

os.environ["LANGFUSE_SAMPLE_RATE"] = "0.5"
langfuse = get_client()  # 或：Langfuse(sample_rate=0.5) 后 get_client()
```

```ts
// JS/TS：遵循 OpenTelemetry 采样决策，在 NodeSDK 上配置 sampler
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";
import { TraceIdRatioBasedSampler } from "@opentelemetry/sdk-trace-base";

const sdk = new NodeSDK({
  sampler: new TraceIdRatioBasedSampler(0.2),
  spanProcessors: [new LangfuseSpanProcessor()],
});

sdk.start();
```

三者分工：采样控"发多少条 trace"，`LANGFUSE_TRACING_ENABLED=false` 控"发不发"，span 过滤（第 14 节）控"一条 trace 里哪些 span 发"。

## 14. 过滤与多项目

### 14.1 默认 span 过滤

SDK 只把与 LLM 相关的 span 发给 Langfuse，默认导出满足**任一**条件的 span：由 Langfuse SDK 创建（`instrumentation_scope.name == "langfuse-sdk"`）；带有至少一个 `gen_ai.*` 属性；来自已知 LLM instrumentation scope（如 `openinference.*`、`langsmith`、`haystack`、`litellm`、`agent_framework`、`strands-agents`、`vllm`、`opentelemetry.instrumentation.anthropic`）。

被过滤的 span 不出现在 UI；在 Langfuse 点开任一 observation 可查看 `metadata.scope.name`。想让新集成进入默认 allowlist，可到 [langfuse/langfuse](https://github.com/langfuse/langfuse/issues) 提 issue（附 scope 名与样本 span）。

自定义过滤用 `should_export_span`（Python）/ `shouldExportSpan`（JS/TS）。**传入自定义回调会整体替换默认过滤**；想扩展而非替换，须与内置谓词组合：

```python
from langfuse import Langfuse
from langfuse.span_filter import is_default_export_span

blocked_scopes = {"sqlalchemy", "psycopg"}

langfuse = Langfuse(
    should_export_span=lambda span: (
        (span.instrumentation_scope is None
         or span.instrumentation_scope.name not in blocked_scopes)
        and is_default_export_span(span)
    )
)
```

Python 内置谓词（`from langfuse.span_filter import ...`）：`is_default_export_span`、`is_langfuse_span`、`is_genai_span`、`is_known_llm_instrumentor`、`KNOWN_LLM_INSTRUMENTATION_SCOPE_PREFIXES`。注意 `blocked_instrumentation_scopes` 参数已在 Python SDK v5 移除，deny 规则用 `should_export_span` 表达。

```ts
filename="instrumentation.ts"
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor, ShouldExportSpan } from "@langfuse/otel";

const shouldExportSpan: ShouldExportSpan = ({ otelSpan }) =>
  otelSpan.instrumentationScope.name !== "express";

const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor({ shouldExportSpan })],
});

sdk.start();
```

JS/TS 内置谓词（来自 `@langfuse/otel`）：`isDefaultExportSpan`、`isLangfuseSpan`、`isGenAISpan`、`isKnownLLMInstrumentor`、`KNOWN_LLM_INSTRUMENTATION_SCOPE_PREFIXES`。

排查"哪些 span 被过滤了"的官方流程：开 debug 日志（Python `debug=True` / `LANGFUSE_DEBUG="True"`；JS/TS `LANGFUSE_DEBUG="true"` / `LANGFUSE_LOG_LEVEL="DEBUG"`）→ 跑应用看 dropped-span 日志与 scope 名 → 把这些 scope 组合进 allowlist → 可临时设 `should_export_span=lambda span: True`（或 `shouldExportSpan: () => true`）看全部 span 再恢复。

> ⚠️ 过滤可能破坏父子关系：滤掉父 span 而保留子 span，会出现"孤儿" observation。HTTP 请求、SQL 查询等噪音 span 的成因与修法见参考来源中的 FAQ；Python v3 / JS v4 老版本 SDK 无默认过滤，需手动配置或升级。

**脱敏**：trace 可能含 PII 或密钥时配置导出前脱敏——Python 用 `Langfuse(mask_otel_spans=...)`（对原始 OTel span 属性做稀疏 patch，含第三方 instrumentation 的 span）；JS/TS 用 `LangfuseSpanProcessor({ mask: ... })`（作用于每条 observation 的 input/output/metadata）。完整行为见官方 masking 文档。

### 14.2 隔离 TracerProvider

不想让 Langfuse 与其它观测后端（Datadog、Jaeger 等）互相看到对方的 span 时，给 Langfuse 配独立 TracerProvider（**不要**注册为全局）。隔离 provider 共享同一 OTel context，跨 provider 的父子关系仍可能产生"孤儿"，需规划好埋点结构。Python 传 `Langfuse(tracer_provider=TracerProvider())`；JS/TS 用 `setLangfuseTracerProvider(new NodeTracerProvider({ spanProcessors: [new LangfuseSpanProcessor()] }))`（`@opentelemetry/sdk-trace-node` 的 provider，不要全局注册）。

### 14.3 多项目路由

把同一应用的数据路由到不同 Langfuse 项目：

**Python（实验性）**：为每个项目初始化独立 `Langfuse` 客户端（各带 `public_key`/`secret_key`/`base_url`）；SDK 给自己创建的 span 打上 public key 属性，各 processor 按属性过滤路由。所有集成调用都要传对应 key——装饰器在最顶层被装饰函数以关键字参数传 `langfuse_public_key`（嵌套函数从执行上下文自动继承），OpenAI 集成在调用参数里传 `langfuse_public_key`，LangChain 用 `CallbackHandler(public_key=...)`。已知限制：第三方库自动产生的 OTel span 没有 Langfuse public key 属性，通过过滤的这类 span 会进入**所有**项目；官方将此模式标注为 **experimental**。

**JS/TS（两种模式）**：

- **固定项目集**（项目启动时已知，如每个环境一个项目）：注册多个 processor，各带凭据。每个 processor 终身持有自己的 exporter 与缓冲，**不要**为每个租户加一个 processor：

```ts
filename="instrumentation.ts"
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

const sdk = new NodeSDK({
  spanProcessors: [
    new LangfuseSpanProcessor({ publicKey: "<project-1-id>", secretKey: "sk-lf-secret-key-project-1" }),
    new LangfuseSpanProcessor({ publicKey: "<project-2-id>", secretKey: "sk-lf-secret-key-project-2" }),
  ],
});

sdk.start();
```

- **按请求选项目**（多租户）：每请求创建短命 `BasicTracerProvider` + 该项目凭据的 `LangfuseSpanProcessor` 放入 OTel context，用 `setLangfuseTracerProvider` 注册一个一次性的路由 provider 转发；请求结束后 provider flush、shutdown、被回收，不按租户累积。官方在 advanced-features 页面提供完整的 `withLangfuseProject` 参考实现，要点与限制：

  - 请求上下文之外启动的 span 会被丢弃（含事件回调、连接池回调；需要时用 `context.bind` 绑定）；
  - 请求结束**之后**才结束的 span 会丢失——streaming generation 与后台工作必须在回调返回前结束；
  - 第三方 OTel instrumentation 不经路由 provider，不会被路由（支持 `tracer` 选项的集成可显式传入路由 provider 的 tracer）；LangChain JS 必须设 `LANGCHAIN_CALLBACKS_BACKGROUND=false`，否则回调在共享后台队列上运行、可能记到别的请求项目里；
  - 每个 processor 都要显式传全 `publicKey`/`secretKey`/`baseUrl`（缺省回退环境变量、`baseUrl` 默认 EU 区域），传错会把数据发到错误的项目或区域；
  - 只有 tracing 被路由：scores/prompts/datasets 用的 `LangfuseClient` 要在 `withLangfuseProject` 内用同一凭据单独构造。

> 💡 高流量下每个请求至少触发一次导出请求，Langfuse API 限额按组织计——超大请求量可能触顶（见官方 API limits FAQ）。

## 15. 埋点自检清单

对照官方 best practices（What does a good trace look like?），上线前逐项过一遍：

| # | 检查项 | 怎么判断做对了 |
|---|---|---|
| 1 | trace 范围是一条自包含的工作单元 | 一次 chatbot 轮次 / 一次 agent run / 一次 pipeline 执行 = 一条 trace；多轮对话用 session 串联（每轮一条 trace），不把整个会话塞进一条 trace |
| 2 | 步骤类型正确 | LLM 调用是 `generation`（带成本、token、模型信息、生成 messages）；工具是 `tool`；检索是 `retriever`；编排主体是 `agent` |
| 3 | 嵌套反映调用结构 | tool 挂在编排它的 agent/span 下、与请求它的 generation 平级；没有悬空 tool；没有孤儿 observation |
| 4 | agent loop 没被聚合成一个大 generation | 每次模型调用一个 generation，能看到每步决策、thinking、token 与成本 |
| 5 | thinking 被记录 | 每个 generation 上能看到 reasoning 内容 |
| 6 | 命名稳定且可读 | 动词开头（`classify-intent`、`retrieve-context`）；名字无动态值（没有 `process-order-8945`）；不用模型名命名（模型是 generation 的 `model` 属性） |
| 7 | 根 observation 的 input/output 有意义 | tracing 表一眼可读：聊天应用 input=用户消息、output=助手回复；原始报文放 metadata |
| 8 | input/output 使用受支持的消息格式 | Messages 视图渲染为角色化对话，而不是原始 JSON |
| 9 | 属性已传播 | `propagate_attributes()` / `propagateAttributes()` 设置了 `user_id`、`session_id`、`tags`、`metadata` 等，每个 observation 上都有 |
| 10 | 没有噪音 span | trace 树里没有无关的 HTTP/数据库/框架内部 span；有则用 span 过滤处理 |
| 11 | 短生命周期程序有 flush | 脚本/serverless/notebook 退出前调用了 `flush()` / `shutdown()` / `forceFlush()` |
| 12 | 错误可见 | 失败步骤设置了 `level="ERROR"` 与 `statusMessage` |

## 16. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 优先用官方集成；手动埋点三种方式可互操作 | 集成自动生成正确类型与结构 | Instrumentation 页 |
| 2 | JS/TS 最先 import `instrumentation.ts`，初始化先于业务逻辑 | 后启动丢数据 | Instrumentation / SDK Overview 页 |
| 3 | 每次 LLM 调用一个 generation，与 tool 调用交错 | 聚合成一个大 generation 丢每步决策、thinking 与成本归因 | Best practices 页 |
| 4 | tool 挂在编排它的 agent/span 下，与请求它的 generation 平级 | 树能显示每步归属，tool 不悬空 | Best practices 页 |
| 5 | 名字按 API 对待：动词开头、无动态值、不含模型名 | evaluator、仪表盘、保存视图按名字定位，改名即静默失效 | Best practices 页 |
| 6 | 根 observation 设置有意义的 input/output，原始报文放 metadata | trace input/output 由根 observation 派生 | Best practices / FAQ empty-trace-input-and-output |
| 7 | generation 记录 `model`、`usage_details`，必要时 `cost_details` | 模型名决定自动计价，用量驱动 token 视图 | Best practices / token-and-cost 页 |
| 8 | 用 `propagate_attributes()` 设置 trace 级属性 | v4 属性复制到每个 observation，过滤与统计依赖它 | SDK Overview / Instrumentation 页 |
| 9 | 保留默认 span 过滤，过滤噪音 span | HTTP/DB span 增加计费单元且无分析价值 | FAQ unwanted-http-database-spans / Advanced features |
| 10 | 短生命周期程序退出前 flush | 后台批量发送，进程退出丢缓冲数据 | data-model / queuing-batching / FAQ sdk-flush-defaults |
| 11 | 高流量用采样（`sample_rate` / `LANGFUSE_SAMPLE_RATE` / OTel sampler） | trace 级采样整条丢弃，控量控噪 | Sampling 页 |
| 12 | tags 只用于创建时已知的少量独立标签 | tags 不可变、必须创建时设置；事后标签用 score | Best practices 页 |
| 13 | 敏感数据配置脱敏钩子再导出 | 防止 PII/密钥进入 Langfuse | Advanced features（masking） |
| 14 | 验证埋点用 `auth_check()` 与 debug 日志 | 尽早发现凭据、host、过滤配置问题 | SDK Troubleshooting 页 |

## 17. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| trace input/output 显示为空 | v4 中 trace input/output 由根 observation 派生；数据写到了别处或根 observation 没设置 | 把整体 input/output 用 `.update()` 写到根 observation；先看 trace 内 observations 是否有数据 |
| 界面上完全没有 trace（含认证失败） | 凭据/`LANGFUSE_BASE_URL` 配错、追踪被关闭、采样为 0、未 flush、网络问题、与既有 OTel 设置冲突 | 按顺序核对：集成 → 凭据（`LANGFUSE_PUBLIC_KEY`/`LANGFUSE_SECRET_KEY`/`LANGFUSE_BASE_URL`，启动阶段 `auth_check()`，Jupyter 重启 kernel）→ `LANGFUSE_BASE_URL` → 应用日志 → 短生命周期 flush → 网络 → `flushAt`/`flushInterval` → 既有 OTel 冲突（Sentry/Datadog/Logfire） |
| trace 出现延迟（最长 15 分钟；官方另一处 FAQ 写最长 10 分钟） | 数据经旧版 SDK 或未带 `x-langfuse-ingestion-version: 4` 的 OTel 摄取路径 | 升级到 Python SDK ≥ 4.7.0 / JS/TS SDK ≥ 5.4.0（本章基线 v5/v6），或给 exporter 加 v4 摄取头 |
| trace 树里出现 `GET /api/...`、SQL 等无关 observation | 其它 OTel instrumentation 的 span 进入导出（老 SDK 无默认过滤；auto-instrumentation 全量捕获） | 用当前 SDK 默认过滤；按 `metadata.scope.name` 用 `should_export_span` / `shouldExportSpan` 写 deny 规则 |
| observation 出现在 trace 根部而非预期父节点下（孤儿） | 它引用的父 span 被过滤、丢弃或从未发送 | 调整过滤保留父 span；确认每个被引用的父 observation 均被导出 |
| 手动 observation 不完整或缺失 | `start_observation()` / `startObservation()` 创建后未调用 `.end()` | 手动创建必须显式 `.end()`；或改用上下文管理器自动结束 |
| 手动 observation 下面没有子节点 | 手动 observation 不改变激活上下文，全局方法创建的 observation 挂到了别的父节点 | 用该对象自身的方法（`manual_span.start_observation(...)` 等）创建子节点 |
| 装饰器函数的 input/output 为空 | `LANGFUSE_OBSERVE_DECORATOR_IO_CAPTURE_ENABLED=false` 全局关闭了捕获 | 打开全局开关，或装饰器上设 `capture_input=True` / `capture_output=True`（JS/TS `captureInput` / `captureOutput`） |
| 脚本跑完没数据、偶发丢失 | 短生命周期进程在后台 exporter 发送前退出 | Python 退出前 `langfuse.flush()` 或 `langfuse.shutdown()`；JS/TS `await langfuseSpanProcessor.forceFlush()` 或 `await sdk.shutdown()`（注意 `LangfuseClient.flush()` 只发 scores） |
| Next.js / Vercel 上看不到 trace | `@vercel/otel` 低于 v2（基于 OTel JS SDK v1，无法加载 `LangfuseSpanProcessor`） | 升级 `@vercel/otel` 到 v2+ 用 `registerOTel`，或改用 `NodeSDK` 手动注册 |
| Messages 视图为空或不完整 | 没有 generation；generation 的 input/output 为空（写在父 span 上）；超过 1,000 个 generation/tool 或 100 万字符 | LLM 调用记成 generation；input/output 设在 generation 上；拆小 trace |
| session 视图对话回放不符合预期 | trace 未带相同 `session_id`，或 generation 的 input 未重复此前的角色化消息历史 | 每轮 trace 设相同 `session_id`；每个 generation input 忠实包含此前消息 + 新消息；tool call 与结果用同一 ID 对齐 |
| 想在摄取后修改 trace/observation | v4 中 trace 与 observation 不可变，重发同 id 会产生重复或不一致 | 不要重发；事后补充用 score（tags 亦不可改；score 可覆盖但需 id/name/日期级 timestamp 三者一致） |
| 自托管上传媒体失败 | 未配置对象存储或附件超大小上限 | 配置 `LANGFUSE_S3_MEDIA_UPLOAD_*`；检查 `LANGFUSE_S3_MEDIA_MAX_CONTENT_LENGTH`（默认 1 GB）；存储桶需可公开解析的主机名 |
| 排查 SDK 行为无从下手 | 默认日志级别低 | Python：`debug=True` 或 `LANGFUSE_DEBUG="True"`（logger 名 `langfuse`，默认 WARNING）；JS/TS：`LANGFUSE_DEBUG="true"` 或 `LANGFUSE_LOG_LEVEL="DEBUG"` |

## 参考来源

- [Get Started with Tracing](https://langfuse.com/docs/observability/get-started)
- [Langfuse SDKs (Overview)](https://langfuse.com/docs/observability/sdk/overview)
- [Instrumentation](https://langfuse.com/docs/observability/sdk/instrumentation)
- [Advanced Features](https://langfuse.com/docs/observability/sdk/advanced-features)
- [SDK Troubleshooting & FAQ](https://langfuse.com/docs/observability/sdk/troubleshooting-and-faq)
- [Core Concepts (Data Model)](https://langfuse.com/docs/observability/data-model)
- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Observation Types](https://langfuse.com/docs/observability/features/observation-types)
- [Agent Graphs](https://langfuse.com/docs/observability/features/agent-graphs)
- [Messages](https://langfuse.com/docs/observability/features/messages)
- [Multi-Modality and Attachments](https://langfuse.com/docs/observability/features/multi-modality)
- [Log Levels](https://langfuse.com/docs/observability/features/log-levels)
- [MCP Tracing](https://langfuse.com/docs/observability/features/mcp-tracing)
- [Event Queuing/Batching](https://langfuse.com/docs/observability/features/queuing-batching)
- [Sampling](https://langfuse.com/docs/observability/features/sampling)
- [Token and Cost Tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking)
- [Observability Troubleshooting and FAQ](https://langfuse.com/docs/observability/troubleshooting-and-faq)
- [FAQ: I do not see any traces in Langfuse](https://langfuse.com/faq/all/missing-traces)
- [FAQ: How long does it take for traces to appear in Langfuse?](https://langfuse.com/faq/all/how-long-until-traces-appear)
- [FAQ: Why are trace input and output empty?](https://langfuse.com/faq/all/empty-trace-input-and-output)
- [FAQ: Why do I see HTTP requests or database queries in my Langfuse traces?](https://langfuse.com/faq/all/unwanted-http-database-spans)
- [FAQ: How often do the Langfuse SDKs send data, and how do I change it?](https://langfuse.com/faq/all/sdk-flush-defaults)
- [FAQ: Langfuse Tracing in Serverless Functions](https://langfuse.com/faq/all/aws-lambda-and-serverless-functions)
- [FAQ: How to enable or disable Langfuse tracing?](https://langfuse.com/faq/all/enable-disable-tracing)
- [FAQ: How to update traces, observations, and scores?](https://langfuse.com/faq/all/tracing-data-updates)
- [FAQ: What values can the observation level have?](https://langfuse.com/faq/all/observation-level-values)
- [FAQ: Why is my session view not rendering the conversation I expect?](https://langfuse.com/faq/all/session-view-conversation)
- [FAQ: Working with the observations table](https://langfuse.com/faq/all/explore-observations-in-v4)
- [LangGraph Integration (multi-agent & nested agents)](https://langfuse.com/integrations/frameworks/langgraph)
- [Langfuse v4 changelog](https://langfuse.com/docs/v4)
- [langfuse-lite: Local Development](https://langfuse.com/docs/langfuse-lite)
- Langfuse Agent Skill 的内置参考文件 instrumentation.md（*Multi-agent systems (subagent dispatch)* 一节，是 5.2 节四条规则的出处）：[langfuse/skills](https://github.com/langfuse/skills)
