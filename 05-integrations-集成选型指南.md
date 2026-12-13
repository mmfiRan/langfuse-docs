# 05 · 集成选型指南

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《04 · Tracing 属性、会话与成本》](04-tracing-属性会话与成本.md) ｜ **下一章**：[《06 · Prompt 与 Skill 管理》](06-prompts-Prompt与Skill管理.md)

## 本章导读

1. 选型决策树——先看图，确定你的应用该走哪条接入路径
2. 接入路径总览——drop-in 包装、框架集成、通用 OpenTelemetry、LLM 网关四类机制的取舍
3. 模型提供商接入——OpenAI、Anthropic、Gemini、DeepSeek、Ollama、vLLM 等
4. 框架集成——LangChain / LangGraph、Vercel AI SDK、LlamaIndex、CrewAI、Pydantic AI、OpenAI Agents SDK、Google ADK、Mastra、LiteLLM SDK 等
5. OpenTelemetry 通用接入——端点与鉴权、完整属性映射表、Go 示例、Collector 转发、已有 OTel 体系并存、迁移到 v4
6. 编码智能体追踪——Claude Code、Codex、Cursor、GitHub Copilot 等
7. 低代码 / 无代码平台——Dify、Flowise、Langflow、Ragflow、OpenWebUI、n8n 等
8. 第三方 LLM 网关——LiteLLM Proxy、OpenRouter 等
9. 其它语言与社区 SDK——Go / Java / C# / Ruby / Rust / PHP 等
10. 选型建议与常见坑——重复埋点、import 顺序、OTel 版本范围、flush 时机
11. 最佳实践清单
12. 常见坑与排错

---

## 1. 选型决策树

**图 5-1：接入方式决策树**

```mermaid
flowchart TD
    START["要接入 Langfuse 的应用"] --> Q1{"开发方式?"}
    Q1 -->|"Python 或 JS/TS 自研代码"| Q2{"依赖哪些库?"}
    Q1 -->|"其它语言 Go/Java/C#/Ruby 等"| OTLP["通用 OpenTelemetry 接入<br/>见本章第 5 节"]
    Q1 -->|"低代码平台搭建"| NC{"平台有原生集成吗?"}
    Q2 -->|"直接用 OpenAI SDK"| DROPIN["drop-in 包装<br/>Python 换 import / JS 用 observeOpenAI"]
    Q2 -->|"LangChain / LlamaIndex / CrewAI 等框架"| FW["框架集成<br/>CallbackHandler 或 OTel instrumentor"]
    Q2 -->|"混用多种库或需要精细控制"| SDK["Langfuse SDK 手工埋点<br/>见《03 · Tracing 埋点指南》"]
    Q2 -->|"调用统一走网关"| GW["在网关侧接入<br/>LiteLLM Proxy / OpenRouter Broadcast"]
    NC -->|"有原生集成"| NCP["平台设置页填入 API keys 即可"]
    NC -->|"没有原生集成"| NCW["网关转发或社区方案"]
    OTLP --> COLQ{"已有 OTel Collector?"}
    COLQ -->|"是"| COL["Collector 增加 otlphttp/langfuse exporter"]
    COLQ -->|"否"| DIRECT["OTel SDK 直连 Langfuse OTLP 端点"]
```

> 🖼️ 静态图：[PNG](diagrams/05-01-integration-decision.png) ｜ [SVG](diagrams/05-01-integration-decision.svg)



看这张图要注意两点："Langfuse SDK 手工埋点"不是集成的替代品，而是与任何集成叠加使用的底座（用 SDK 包住业务函数，让框架 span 挂进同一 trace）；四类路径最终都汇到同一个摄取端点，之后切换集成不需要迁移数据。

---

## 2. 接入路径总览

Langfuse 构建在 OpenTelemetry 之上：Python / JS/TS SDK 是官方推荐入口，其它语言走 OTel 端点，100 多个"集成"是针对具体库与平台的预制方案。

**图 5-2：集成全景——应用侧、接入机制与 Langfuse**

```mermaid
flowchart LR
    subgraph APPSIDE["应用侧"]
        PROV["模型 SDK<br/>OpenAI / Anthropic / Gemini / DeepSeek"]
        INFER["推理服务<br/>Ollama / vLLM"]
        FW["框架<br/>LangChain / LlamaIndex / CrewAI / Vercel AI SDK 等"]
        AGENT["编码智能体<br/>Claude Code / Codex / Cursor / Copilot"]
        LC["低代码平台<br/>Dify / Flowise / Langflow / Ragflow"]
    end
    subgraph MECH["接入机制"]
        WRAP["drop-in 包装"]
        CB["callback / instrumentor / hooks"]
        OTEL["OpenTelemetry OTLP/HTTP"]
        GW["LLM 网关转发"]
    end
    LF["Langfuse<br/>OTLP 端点 /api/public/otel"]
    PROV --> WRAP
    PROV --> CB
    INFER --> OTEL
    FW --> CB
    FW --> OTEL
    AGENT --> OTEL
    AGENT --> CB
    LC --> CB
    LC --> GW
    WRAP --> LF
    CB --> LF
    OTEL --> LF
    GW --> LF
```

> 🖼️ 静态图：[PNG](diagrams/05-02-integration-landscape.png) ｜ [SVG](diagrams/05-02-integration-landscape.svg)



这张图的核心信息：无论从哪条边进来，数据最终都以 OTLP/HTTP span 形式到达同一个端点，再由属性映射（第 5.2 节）转成 Langfuse 数据模型。因此"选集成"实质上是在选"谁替你生成 span、生成得有多细"。

| 接入路径 | 典型形态 | 适用场景 | 需要改动的代码量 | 能捕获到的信息 |
|---|---|---|---|---|
| drop-in 包装 | Python 换一个 import；JS 用 `observeOpenAI()` 包一层客户端 | 已经直接调用 OpenAI / OpenAI 兼容 API | 几乎为零（1-2 行） | 每次 LLM 调用的 input/output、模型、token、成本、延迟、错误 |
| 框架集成（callback / instrumentor） | LangChain 传 `CallbackHandler`；LlamaIndex、CrewAI 等装 OpenInference instrumentor | 用了框架，想让框架内部步骤自动入 trace | 安装包 + 初始化几行 | 框架每一步：agent 回合、工具调用、检索、LLM 调用 |
| 通用 OpenTelemetry | OTel SDK 直连 OTLP 端点，或 Collector 转发 | 非 Python/JS 语言；已有 OTel 体系；服务端无法装 Langfuse SDK | 配置环境变量或 Collector，属性按映射表设置 | 你设置的 span：按属性映射呈现为 generation / span / tool 等 |
| LLM 网关转发 | LiteLLM Proxy 的 `langfuse_otel` callback；OpenRouter Broadcast | 所有流量已经过网关，或完全不想改应用代码 | 只改网关配置 | 经过网关的每次模型调用（应用内非 LLM 步骤不可见） |

> 💡 选择的基本原则：**谁离 LLM 调用最近，谁的数据最全**。网关侧只能看到网关收发的请求；框架集成能看到框架内部的每一步；drop-in 包装只看到模型调用本身。关键逻辑在应用代码里时，用 Langfuse SDK 手工埋点补上外层 span（见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)）。

---

## 3. 模型提供商接入

凭据一律通过环境变量提供（SDK 读取环境变量，而不是 `.env` 文件本身）。提供商集成只有两种形态：**drop-in 包装**与 **OTel instrumentation**；提供 OpenAI 兼容 API 的服务（DeepSeek、Ollama、Anthropic 兼容端点、各类网关）还可直接复用 OpenAI drop-in，只改 `base_url`。

```bash
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="<your-project-id>"
LANGFUSE_BASE_URL="https://cloud.langfuse.com" # EU 区域
# 其它区域：US https://us.cloud.langfuse.com、Japan https://jp.cloud.langfuse.com、HIPAA https://hipaa.cloud.langfuse.com
```

### 3.1 OpenAI（Python）：drop-in 替换

要求 OpenAI Python SDK >= 1.0.0，支持同步、异步、流式与函数调用。`pip install langfuse openai` 后把 import 从 `openai` 换成 `langfuse.openai`，其余代码零改动，Azure OpenAI 同样支持：

```python
# 原：import openai（也可 from langfuse.openai import OpenAI, AsyncOpenAI, AzureOpenAI, AsyncAzureOpenAI）
from langfuse.openai import openai

completion = openai.chat.completions.create(
    name="test-chat",              # Langfuse 中 generation 的名称
    model="gpt-4o",
    messages=[
        {"role": "system", "content": "你是一个精确的计算器，只输出计算结果。"},
        {"role": "user", "content": "1 + 1 = "},
    ],
    metadata={                      # 通过 metadata 设置 trace 属性
        "langfuse_session_id": "session_123",
        "langfuse_user_id": "user_456",
        "langfuse_tags": ["calculator"],
        "someMetadataKey": "someValue",   # 普通照常作为 metadata
    },
)
```

要点：

- 此集成默认**每次 OpenAI 调用创建一个独立 trace**；要用 `@observe()` 或 `start_as_current_observation` 包住外层逻辑，把多次调用编成一条 trace（第 03 章详述）。
- 流式响应要拿到 token 用量，需传 `stream_options={"include_usage": True}`；`openai>=1.92.0` 的 `client.chat.completions.parse(...)`（Structured Output）已被完整包装。
- **Assistants API 不被自动埋点**（其状态在 OpenAI 服务端），需用 `@observe()` 手工包住调用，见第 12 节排错表。
- 短生命周期程序退出前调用 `get_client().flush()`，否则后台队列里的事件会丢失。也可用代码属性配置：`openai.langfuse_public_key`、`openai.langfuse_secret_key`、`openai.langfuse_enabled`（设 `False` 关闭）。

### 3.2 OpenAI（JS/TS）：observeOpenAI 包装

JS 侧的形态不同：`@langfuse/openai` 提供 `observeOpenAI()` 包装函数，但数据导出依赖你先初始化 OpenTelemetry（`LangfuseSpanProcessor`）。要求 OpenAI JS SDK >= 4.0.0、Node.js 22+，安装 `npm install @langfuse/openai openai @langfuse/otel "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"`：

```ts
// instrumentation.ts —— 必须是第一个 import；Chat Completions 与 Responses API 都会被记录
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";
import OpenAI from "openai";
import { observeOpenAI } from "@langfuse/openai";

const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor()],
});
sdk.start();

const openai = observeOpenAI(new OpenAI());
const res = await openai.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "system", content: "给我讲一个关于狗的故事。" }],
  max_tokens: 300,
});
```

`observeOpenAI` 的第二个参数 `langfuseConfig` 支持 `generationName`、`generationMetadata`、`sessionId`、`userId`、`tags`、`langfusePrompt`（关联 Langfuse 管理的 prompt，见第 06 章）。要把多次调用归入一条 trace，用 `@langfuse/tracing` 的 `startActiveObservation` + `propagateAttributes` 包住调用；短生命周期程序用 `await langfuseSpanProcessor.forceFlush()` 刷出事件。

### 3.3 OpenAI 兼容服务：改 base_url 复用 drop-in

只要服务端兼容 OpenAI Chat Completions API，就用 Langfuse 包装的 OpenAI 客户端指向它的 `base_url`，无需任何专用集成。文档中明确给出的示例：

| 服务 | base_url | 备注与出处 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com` | 配 `DEEPSEEK_API_KEY`，model 用 `deepseek-chat` |
| Ollama（本地） | `http://localhost:11434/v1` | `api_key="ollama"`（必填但不校验），model 用 `llama3.1` 等 |
| Anthropic 兼容端点 | `https://api.anthropic.com/v1/` | 用 Anthropic 的 API key，model 用 `claude-haiku-4-5` 等 |
| LiteLLM Proxy | `http://0.0.0.0:4000`（默认端口） | 详见第 8 节 |
| OpenRouter | `https://openrouter.ai/api/v1` | 可加 `extra_body={"usage": {"include": True}}` 记录 OpenRouter 返回的成本 |

以 Ollama 为例（Python，DeepSeek 把 `base_url` 换成 `https://api.deepseek.com` 并配 `DEEPSEEK_API_KEY` 即可）：

```python
from langfuse.openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # 必填，但 Ollama 不校验
)

response = client.chat.completions.create(
    model="llama3.1",
    messages=[
        {"role": "system", "content": "你是一个乐于助人的助手。"},
        {"role": "user", "content": "谁第一个踏上了月球？"},
    ],
)
```

以 DeepSeek 为例：`client = OpenAI(base_url="https://api.deepseek.com", api_key=os.getenv("DEEPSEEK_API_KEY"))`，然后照常调用 `chat.completions.create(model="deepseek-chat", ...)`。

### 3.4 Anthropic：OTel instrumentation

Anthropic 没有官方 Langfuse drop-in；官方文档推荐两条路，第一条是 **Python 的 `opentelemetry-instrumentation-anthropic`**（`pip install anthropic openai langfuse opentelemetry-instrumentation-anthropic`，包装 Anthropic SDK 调用、发送 OTel span）：

```python
from opentelemetry.instrumentation.anthropic import AnthropicInstrumentor

AnthropicInstrumentor().instrument()

# 之后照常调用 Anthropic SDK，例如：
# client.messages.create(model="claude-haiku-4-5", max_tokens=1000, system="...", messages=[...])
```

第二条是上文 3.3 的 OpenAI 兼容端点方式。JS/TS 侧没有 Python 那样的 Anthropic 官方 instrumentor，文档给的是 **OpenInference 的 `@arizeai/openinference-instrumentation-anthropic`**（`npm install @anthropic-ai/sdk @arizeai/openinference-instrumentation-anthropic @langfuse/otel @opentelemetry/sdk-node`），需要手动挂接到 Anthropic 类，并放宽 `LangfuseSpanProcessor` 的默认导出过滤：

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor, isDefaultExportSpan } from "@langfuse/otel";
import { AnthropicInstrumentation } from "@arizeai/openinference-instrumentation-anthropic";
import Anthropic from "@anthropic-ai/sdk";

const instrumentation = new AnthropicInstrumentation();
instrumentation.manuallyInstrument(Anthropic);

const sdk = new NodeSDK({
  spanProcessors: [
    new LangfuseSpanProcessor({
      // 默认过滤器之外，放行 OpenInference instrumentor 产生的 span
      shouldExportSpan: ({ otelSpan }) =>
        isDefaultExportSpan(otelSpan) ||
        otelSpan.instrumentationScope.name ===
          "@arizeai/openinference-instrumentation-anthropic",
    }),
  ],
  instrumentations: [instrumentation],
});
sdk.start();
```

### 3.5 Google Gemini：OpenInference instrumentor

Gemini 通过统一的 Google GenAI SDK 调用（同时覆盖 Gemini API 与 Vertex AI），Python 侧用 OpenInference 的 `openinference-instrumentation-google-genai`（`pip install google-genai langfuse openinference-instrumentation-google-genai`）：

```python
from openinference.instrumentation.google_genai import GoogleGenAIInstrumentor

GoogleGenAIInstrumentor().instrument()

# 之后照常使用 Google GenAI SDK：
# from google import genai
# client = genai.Client()  # 读取 GOOGLE_API_KEY 或 ADC 凭据
# client.models.generate_content(model="gemini-2.5-flash", contents="什么是 Langfuse？")
```

### 3.6 Ollama 与 vLLM：自托管推理服务

- **Ollama**：它提供 OpenAI 兼容 API，直接走 3.3 的 base_url 方式即可；也可以经 LangChain / LlamaIndex 集成调用。
- **vLLM**：自带 OpenTelemetry 支持，走 OTel 端点。给 `LLM` 构造器传 `otlp_traces_endpoint`，并设置协议为 `http/protobuf`（Langfuse 不支持 gRPC）：

```python
import os

os.environ.setdefault("OTEL_EXPORTER_OTLP_TRACES_PROTOCOL", "http/protobuf")
os.environ.setdefault("OTEL_SERVICE_NAME", "vllm")

from vllm import LLM, SamplingParams

llm = LLM(
    model="facebook/opt-125m",
    otlp_traces_endpoint="https://cloud.langfuse.com/api/public/otel/v1/traces",  # 或自托管地址
    disable_log_stats=False,
)

out = llm.generate(["用一句话介绍柏林。"], SamplingParams(max_tokens=32))
```

> ⚠️ vLLM 的 OTel 导出目前**只包含 token 用量与延迟指标**，不包含 LLM 的 input/output。要记录完整的提示与回答，需要用 Langfuse SDK 在调用侧另建 trace 补齐（官方文档原文注明的限制）。

### 3.7 模型提供商接入一览

| 提供商 | 语言 | 接入机制 | 安装 / 初始化要点 | 备注 |
|---|---|---|---|---|
| OpenAI / Azure OpenAI | Python | drop-in | `pip install langfuse openai`，`from langfuse.openai import openai` | 要求 openai>=1.0.0；Assistants API 除外 |
| OpenAI | JS/TS | 包装函数 | `@langfuse/openai` + `observeOpenAI(new OpenAI())`，需先启动 `LangfuseSpanProcessor` | 要求 openai>=4.0.0；Chat Completions 与 Responses API |
| Anthropic | Python | OTel instrumentor | `opentelemetry-instrumentation-anthropic`，`AnthropicInstrumentor().instrument()` | 也可走 OpenAI 兼容端点 |
| Anthropic | JS/TS | OTel instrumentor | `@arizeai/openinference-instrumentation-anthropic`，`manuallyInstrument(Anthropic)` | 需自定义 `shouldExportSpan` 放行其 scope |
| Google Gemini / Vertex AI | Python | OTel instrumentor | `openinference-instrumentation-google-genai`，`GoogleGenAIInstrumentor().instrument()` | 统一走 Google GenAI SDK |
| DeepSeek | Python/JS | OpenAI 兼容 | drop-in + `base_url="https://api.deepseek.com"` | 官方 cookbook 页面 |
| Ollama | Python/JS | OpenAI 兼容 | drop-in + `base_url="http://localhost:11434/v1"` | api_key 任意非空值 |
| vLLM | 服务端 | 内置 OTel | `LLM(otlp_traces_endpoint=...)`，协议 `http/protobuf` | 仅 token/延迟，无 input/output |
| Amazon Bedrock | Python | 见集成页 | `/integrations/model-providers/amazon-bedrock` | Bedrock Agents 另有专页 |
| Cohere / Groq / Mistral / Hugging Face / Qwen / xAI Grok / Z.ai 等 | Python/JS | 多为 OpenAI 兼容 | 参见 `/integrations/model-providers/` 下各页 | 与本表第一类同构 |

---

## 4. 框架集成

框架集成有两类机制，取决于框架自身提供了哪种扩展点：

1. **Callback 机制**（LangChain / LangGraph）：Langfuse 实现 LangChain 的 `CallbackHandler`，挂在每次 invoke 的 `config` 里。
2. **OpenTelemetry instrumentation**（其余绝大多数框架）：框架或 OpenInference 提供 instrumentor，把框架内部操作翻译成 OTel span；Langfuse SDK 默认就会导出带 `gen_ai.*` 属性或来自已知 LLM instrumentation scope 的 span。

### 4.1 LangChain 与 LangGraph（Python + JS/TS）

LangGraph 复用 LangChain 的集成：同一个 `CallbackHandler`，同样挂在 `config={"callbacks": [...]}` 里，无需 LangSmith。

**Python**（Python SDK v5 要求 `langchain-core>=1`；`pip install langfuse langchain langchain_openai langgraph`）：

```python
from langfuse import get_client
from langfuse.langchain import CallbackHandler

langfuse = get_client()
langfuse_handler = CallbackHandler()

response = chain.invoke(
    {"topic": "cats"},
    config={"callbacks": [langfuse_handler]},  # LangChain 与 LangGraph 写法相同
)
```

动态设置 trace 属性最简单的方式：把 `langfuse_user_id`、`langfuse_session_id`、`langfuse_tags` 放进 invoke 的 `metadata`（Python），或在 `CallbackHandler` 构造时传 `sessionId` / `userId` / `tags`（JS，见下）。

**JS/TS**（`@langfuse/langchain` v6 要求 `@langchain/core@^1`，同样要先初始化 `LangfuseSpanProcessor`）：

```ts
import { CallbackHandler } from "@langfuse/langchain";

const langfuseHandler = new CallbackHandler({
  sessionId: "user-session-123",
  userId: "user-abc",
  tags: ["langchain-test"],
});

await agent.invoke(
  { messages: [{ role: "user", content: "旧金山天气如何？" }] },
  { callbacks: [langfuseHandler] },
);
```

进阶要点：

- 用 `@observe()` / `startActiveObservation` 包住外层逻辑，callback handler 会自动继承当前 trace 上下文，框架 span 挂进同一条 trace；`propagate_attributes` / `propagateAttributes` 负责把 `user_id`、`session_id`、`tags` 传播到所有子 observation。
- 自定义运行名称：LangChain 侧用 `with_config({"run_name": "..."})` 或给模型类传 `name` 参数（如 `ChatOpenAI(name="generate-rating")`），Langfuse 会采用该名称。
- 拿 trace ID：`langfuse_handler.last_trace_id`（并发复用同一 handler 时需注意）；要外部指定 trace ID，用 `Langfuse.create_trace_id(seed=...)` 生成后经 `trace_context={"trace_id": ...}` 传入。
- JS serverless 环境（Lambda、Cloud Functions）：LangChain > 0.3.0 的回调是后台执行的，需设置 `LANGCHAIN_CALLBACKS_BACKGROUND=false` 或 `await awaitAllCallbacks()`。
- Azure OpenAI：给 `AzureChatOpenAI` 显式传 `model` 参数，否则 Langfuse 解析不到模型名。
- 短生命周期程序：Python `get_client().shutdown()` 或 `get_client().flush()`；JS `await langfuseHandler.shutdownAsync()`。

### 4.2 Vercel AI SDK

Vercel AI SDK 内建 OpenTelemetry telemetry，集成即"注册 Langfuse span processor + 注册 Langfuse telemetry integration"。

**AI SDK 7**（`@langfuse/vercel-ai-sdk`，要求 Node.js 22+，AI SDK 7 默认开启 telemetry；安装 `npm install ai @ai-sdk/openai @langfuse/vercel-ai-sdk @langfuse/otel "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"`）：

```ts
// instrumentation.ts
import { registerTelemetry } from "ai";
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";
import { LangfuseVercelAiSdkIntegration } from "@langfuse/vercel-ai-sdk";

const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor()],
});
sdk.start();

registerTelemetry(new LangfuseVercelAiSdkIntegration());
```

```ts
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

const { text } = await generateText({
  model: openai("gpt-5.1"),
  prompt: "今天天气怎么样？",
  telemetry: {
    functionId: "weather-chat",   // 命名这次调用；isEnabled: false 可对单次调用关闭
  },
});
```

**AI SDK v6（旧版路径）**：不装 `@langfuse/vercel-ai-sdk`，改为在每次调用上显式开启 `experimental_telemetry: { isEnabled: true }`；要关联 Langfuse prompt，在 `experimental_telemetry.metadata` 里传 `langfusePrompt: prompt.toJSON()`。

**Next.js**：`@vercel/otel` v2 起支持经 `registerOTel` 注册 `LangfuseSpanProcessor`；或直接用上面的 `NodeSDK` 方式，无版本要求。Serverless 部署记得用 `forceFlush()` 保证 trace 在函数退出前发出。

### 4.3 LlamaIndex、CrewAI、Pydantic AI、OpenAI Agents SDK、Google ADK、Mastra

这些框架的接入都是"装 instrumentor + 初始化 + 正常跑"，差异只在安装的包和初始化函数。以下给出每个框架的最小初始化片段（Python 侧都需要先按第 2 节设置环境变量并 `get_client()`）：

```python
# LlamaIndex：OpenInference instrumentor（pip install openinference-instrumentation-llama-index llama-index）
from openinference.instrumentation.llama_index import LlamaIndexInstrumentor
LlamaIndexInstrumentor().instrument()

# CrewAI：OpenInference instrumentor（pip install openinference-instrumentation-crewai）
from openinference.instrumentation.crewai import CrewAIInstrumentor
CrewAIInstrumentor().instrument(skip_dep_check=True, use_event_listener=True)

# Pydantic AI：框架内建 OTel，无需第三方包（pip install pydantic-ai）
from pydantic_ai.agent import Agent
Agent.instrument_all()

# OpenAI Agents SDK（Python）：OpenInference instrumentor（pip install openinference-instrumentation-openai-agents）
from openinference.instrumentation.openai_agents import OpenAIAgentsInstrumentor
OpenAIAgentsInstrumentor().instrument()

# Google ADK（Python）：OpenInference instrumentor（pip install "google-adk>=2" openinference-instrumentation-google-adk）
from openinference.instrumentation.google_adk import GoogleADKInstrumentor
GoogleADKInstrumentor().instrument()
```

OpenAI Agents SDK 的 JS/TS 版走与 3.4 Anthropic JS 相同的模式：`npm install @openai/agents @arizeai/openinference-instrumentation-openai-agents`，`new OpenAIAgentsInstrumentation().manuallyInstrument(agents)`，并在 `shouldExportSpan` 里放行 instrumentation scope `"@arizeai/openinference-instrumentation-openai-agents"`。

```ts
// Mastra（TypeScript）：官方 @mastra/langfuse 包，注册 LangfuseExporter
import { Mastra } from "@mastra/core";
import { LangfuseExporter } from "@mastra/langfuse";

export const mastra = new Mastra({
  agents: { /* ... */ },
  observability: {
    configs: {
      langfuse: {
        serviceName: "my-service",
        exporters: [
          new LangfuseExporter({
            publicKey: process.env.LANGFUSE_PUBLIC_KEY!,
            secretKey: process.env.LANGFUSE_SECRET_KEY!,
            baseUrl: process.env.LANGFUSE_BASE_URL,
          }),
        ],
      },
    },
  },
});
```

```python
# LiteLLM SDK：直接在代码里启用 langfuse_otel 回调
# pip install litellm opentelemetry-api opentelemetry-sdk opentelemetry-exporter-otlp
import os, litellm

os.environ.setdefault("LANGFUSE_PUBLIC_KEY", "<your-project-id>")
os.environ.setdefault("LANGFUSE_SECRET_KEY", "sk-lf-...")
# 区域（默认 US）：os.environ.setdefault("LANGFUSE_OTEL_HOST", "https://cloud.langfuse.com")  # EU

litellm.callbacks = ["langfuse_otel"]  # 之后照常调用 litellm.completion(...)
```

注意两个坑：

- **Google ADK**：同步的 `runner.run()` 在后台线程执行，OTel 上下文传不过去，`propagate_attributes` 设置的 trace 名称/标签会丢失；要用异步的 `runner.run_async()`。ADK 会自动把 `runner.run()` 的 `user_id` / `session_id` 映射为 Langfuse 的 user 与 session。
- **OpenAI Agents SDK 的 grouping**：框架自己的 `trace(...)` 上下文管理器可以把多次 `Runner.run` 归到同一顶层 span，Langfuse 中呈现为一棵完整的 trace 树。

### 4.4 框架集成一览

索引中真实存在的框架集成页（URL 前缀均为 `/integrations/frameworks/`）：

| 框架 | 语言 | 接入机制 | 集成页 | 备注 |
|---|---|---|---|---|
| LangChain | Python + JS/TS | CallbackHandler | langchain | Python v5 要求 langchain-core>=1；JS v6 要求 @langchain/core@^1 |
| LangGraph | Python | CallbackHandler（复用 LangChain） | langgraph | 传 `config={"callbacks": [...]}` |
| LangChain DeepAgents / LlamaIndex Workflows | Python | CallbackHandler / OTel | langchain-deepagents / llamaindex-workflows |  |
| LlamaIndex | Python | OTel instrumentor | llamaindex | `LlamaIndexInstrumentor` |
| Vercel AI SDK | JS/TS | 内建 telemetry + Langfuse 集成 | vercel-ai-sdk | AI SDK 7 用 `registerTelemetry`；v6 用 `experimental_telemetry` |
| CrewAI | Python | OTel instrumentor | crewai | `CrewAIInstrumentor` |
| Pydantic AI | Python | 框架内建 OTel | pydantic-ai | `Agent.instrument_all()` |
| OpenAI Agents SDK | Python + JS/TS | OTel instrumentor | openai-agents / openai-agents-js | JS 需 `manuallyInstrument` + 放行 scope |
| Google ADK | Python + Java | OTel instrumentor | google-adk / google-adk-java | Python 用 `run_async`；Java 有专页 |
| Mastra | TypeScript | 官方 exporter | mastra | `@mastra/langfuse` 的 `LangfuseExporter` |
| LiteLLM（SDK 形态） | Python | 内建 callback | litellm-sdk | `litellm.callbacks = ["langfuse_otel"]` |
| AutoGen / AG2 / Semantic Kernel / Haystack / DSPy / Instructor / smolagents / Strands 等 | Python 为主 | OTel | autogen / ag2 / semantic-kernel / haystack / dspy / instructor / smolagents / strands-agents | 多经 OpenLIT / OpenLLMetry / OpenInference；见 OTel 页对比表 |
| Amazon Bedrock AgentCore | Python | OTel（ADOT 注意事项） | amazon-agentcore | 见 5.6 节 ADOT |
| Claude Agent SDK | Python + JS/TS | OTel | claude-agent-sdk / claude-agent-sdk-js |  |
| Microsoft Agent Framework / Agno / BeeAI / Mirascope / eve / Flue / Inferable | Python 等 | OTel | microsoft-agent-framework / agno-agents / beeai / mirascope / eve / flue / inferable |  |
| LiveKit Agents / Pipecat | Python | OTel | livekit / pipecat | 语音场景 |
| Temporal / Restate / Koog / Swiftide | 多语言 / JVM / Rust | OTel | temporal / restate / koog / swiftide | 工作流与持久化执行场景 |
| Spring AI / Quarkus LangChain4j / Embabel | Java | OTel | spring-ai / quarkus-langchain4j / embabel | Java 生态 |
| VoltAgent / TanStack AI / mcp-use | TypeScript | OTel | voltagent / tanstack-ai / mcp-use |  |
| IBM watsonx Orchestrate ADK | — | OTel | watsonx-orchestrate |  |
| Ragas | Python | 评估桥接 | ragas | 用 Ragas 指标在 Langfuse 实验上打分（细节见第 08 章） |

---

## 5. OpenTelemetry 通用接入

这一节是本篇的技术核心：所有集成最终都走到这里。如果你的语言没有官方 SDK（Go、Java、C#、Ruby……），或者公司里已经有 OpenTelemetry 体系，这一节就是你的接入说明书。

### 5.1 端点与鉴权

Langfuse 在 `/api/public/otel` 接收 OTLP **over HTTP**（`HTTP/JSON` 与 `HTTP/protobuf` 皆可；**gRPC 不支持**）。按信号拆分的环境变量使用 `/api/public/otel/v1/traces` 路径。鉴权用两条请求头：secret key 作 Bearer token，project id（即 public key）放 `langfuse-project-id` 头。

```bash
OTEL_EXPORTER_OTLP_ENDPOINT="https://cloud.langfuse.com/api/public/otel" # EU 区域
# US: https://us.cloud.langfuse.com/api/public/otel
# Japan: https://jp.cloud.langfuse.com/api/public/otel
# HIPAA: https://hipaa.cloud.langfuse.com/api/public/otel
# 自托管: http://localhost:3000/api/public/otel（>= v3.22.0）
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer sk-lf-...,langfuse-project-id=<your-project-id>,x-langfuse-ingestion-version=4"

# 按信号拆分的配置（例如 Collector 或 vLLM）改用：
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="https://cloud.langfuse.com/api/public/otel/v1/traces"
OTEL_EXPORTER_OTLP_TRACES_HEADERS="Authorization=Bearer sk-lf-...,langfuse-project-id=<your-project-id>,x-langfuse-ingestion-version=4"
```

> ⚠️ **必须带 `x-langfuse-ingestion-version: 4` 头**。直连 OTel 的数据如果没有这个头，在 v4 数据模型与 Observations/Metrics v2 API 上可能**延迟最长 15 分钟**才可见（官方另一处 FAQ 写作最长 10 分钟）；带上则实时可见。上面的环境变量示例都已包含该头。

**图 5-3：OpenTelemetry 接入时序——直连与经 Collector**

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用 / OTel SDK
    participant Col as OTel Collector（可选）
    participant LF as Langfuse OTLP 端点
    App->>App: 创建 span，设置 langfuse.* / gen_ai.* 属性
    alt 直连
        App->>LF: POST /api/public/otel/v1/traces（OTLP/HTTP）
    else 经 Collector
        App->>Col: OTLP 上报（gRPC 或 HTTP 均可）
        Col->>LF: POST /api/public/otel（otlphttp exporter）
    end
    Note over LF: Authorization: Bearer secret key<br/>langfuse-project-id: public key<br/>x-langfuse-ingestion-version: 4
    LF->>LF: 属性映射到 Langfuse 数据模型
    LF-->>App: 200，span 存为 observation
```

> 🖼️ 静态图：[PNG](diagrams/05-03-opentelemetry-sequence.png) ｜ [SVG](diagrams/05-03-opentelemetry-sequence.svg)



看这张图要注意：gRPC 只允许出现在"应用到 Collector"这一段；Collector 往 Langfuse 出口必须用 `otlphttp`。另一个细节是 curl 也能直接扮演"应用"角色——用一条 `POST /api/public/otel/v1/traces` 加上三个鉴权头就能写入一条最小 trace（完整示例见官方 get-started 页）。

### 5.2 属性映射表（完整转载）

Langfuse 的映射遵循 OpenTelemetry GenAI 语义约定，同时提供优先级更高的 `langfuse.*` 命名空间（**手写埋点时推荐直接用 `langfuse.*`**）。属性分两层：trace 级属性在 trace 内**任意 span** 上设置都生效；observation 级属性只作用于所在 span。

**表 5-1：trace 级属性映射**

| Langfuse 字段 | 映射自 OTel 属性 |
|---|---|
| `name` | `langfuse.trace.name`（string）；或根 span 的 span 名称 |
| `userId` | `langfuse.user.id`（string）；或 `user.id`（string） |
| `sessionId` | `langfuse.session.id`（string）；或 `session.id`（string）；或 `gen_ai.conversation.id`（string）。多个同时设置时按此顺序取第一个 |
| `release` | `langfuse.release`（string） |
| `public` | `langfuse.trace.public`（boolean），标记 trace 可通过 URL 公开分享 |
| `tags` | `langfuse.trace.tags`（string 数组） |
| `metadata` | `langfuse.trace.metadata.*`（string，映射为顶层 metadata 键）；以及根 span 的 observation metadata |
| `input`（v4 已废弃） | `langfuse.trace.input`（string）；以及根 span 的 observation input。v4 请改用根 observation 的 input |
| `output`（v4 已废弃） | `langfuse.trace.output`（string）；以及根 span 的 observation output。v4 请改用根 observation 的 output |
| `version` | 根 span 上映射为 version 的属性（`langfuse.version`） |
| `environment` | 根 span 上映射为 environment 的属性（`langfuse.environment` 等，见表 5-2） |

**表 5-2：observation 级属性映射**

| Langfuse 字段 | 映射自 OTel 属性 |
|---|---|
| `type`（observation 类型） | `langfuse.observation.type`：可取 `"span"`、`"generation"`、`"event"`、`"embedding"`、`"agent"`、`"tool"`、`"chain"`、`"retriever"`、`"guardrail"`、`"evaluator"`。未设置或无法识别时：先按其它约定（如 `gen_ai.operation.name`）推断，再按 model 属性推断为 `generation`，最后回落为 `"span"`。合法的显式类型总是优先于 model 推断 |
| `level` | `langfuse.observation.level`：`"DEBUG"`、`"DEFAULT"`、`"WARNING"`、`"ERROR"`，默认 `"DEFAULT"`；也会从 `span.status.code` 推断 |
| `statusMessage` | `langfuse.observation.status_message`（string）；或从 `span.status.message` 推断 |
| `metadata` | `langfuse.observation.metadata.*`（string） |
| `input` | `langfuse.observation.input`（JSON 字符串）；或 `gen_ai.prompt`；或 `input.value`（OpenInference）；或 `mlflow.spanInputs`（MLflow）；或 `gen_ai.tool.call.arguments`（GenAI tool span，仅在未设置其它 input 属性时使用） |
| `output` | `langfuse.observation.output`（JSON 字符串）；或 `gen_ai.completion`；或 `output.value`（OpenInference）；或 `mlflow.spanOutputs`（MLflow）；或 `gen_ai.tool.call.result`（同上优先级规则） |
| `model`（仅 generation） | `langfuse.observation.model.name`；或 `gen_ai.request.model`；或 `gen_ai.response.model`；或 `llm.model_name`；或 `model` |
| `modelParameters`（仅 generation） | `langfuse.observation.model.parameters`（JSON 字符串）；或 `gen_ai.request.*`；或 `llm.invocation_parameters.*` |
| `usage`（仅 generation） | `langfuse.observation.usage_details`（JSON 字符串）；或 `gen_ai.usage.*`；或 `llm.token_count.*` |
| `cost`（仅 generation） | `langfuse.observation.cost_details`（JSON 字符串）；或 `gen_ai.usage.cost`（写入 `total` 键） |
| `prompt`（仅 generation） | `langfuse.observation.prompt.name` 或 `langfuse.prompt.name`（string）；`langfuse.observation.prompt.version` 或 `langfuse.prompt.version`（integer） |
| `completionStartTime`（仅 generation） | `langfuse.observation.completion_start_time`（ISO 8601 日期字符串） |
| `version` | `langfuse.version`（string） |
| `environment` | `langfuse.environment`；或 `deployment.environment`；或 `deployment.environment.name` |

**metadata 的三类去向**（这条规则决定你的自定义属性能否在 Langfuse 里被过滤查询）：

| OTel 属性类型 | 在 Langfuse 中的位置 | 示例 |
|---|---|---|
| 显式 metadata 映射 | `metadata` 顶层键（**可过滤**） | `langfuse.trace.metadata.customer_tier` → `metadata.customer_tier` |
| 未映射的 OTel 属性 | `metadata.attributes`（兜底容器，**不可直接过滤**） | `http.method` → `metadata.attributes.http.method` |
| Resource 属性 | `metadata.resourceAttributes` | `service.name` → `metadata.resourceAttributes.service.name` |

> ⚠️ **保留键段**：属性键中包含 `__proto__`、`constructor` 或 `prototype` 作为路径段的（如 `gen_ai.prompt.__proto__.foo`）会在摄取时被静默丢弃——这是防原型污染的安全措施。发现属性"消失"时先检查键名。

**摄取时的自动改写**（Langfuse 不拒绝不完整的 span，而是改写）：无法识别的 observation type 不会被拒绝而是按优先级回落；`startTimeUnixNano` / `endTimeUnixNano` 缺失或不可解析时，用另一端补齐（时长为零），两端都缺则都取摄取时间——所以每个 span 都应带上两个时间戳。

### 5.3 用 Go 直连：最小示例

Langfuse 官方没有 Go SDK。官方文档（多语言指南）的 Go 接入方式：用标准 OTel Go SDK + `otlptracehttp` 导出器，通过环境变量指向 Langfuse；带 `gen_ai.*` 属性的 span 呈现为 generation，其它 span 成为普通 observation；Go 的自动 LLM instrumentation 可用 OpenLIT。

**图和示例中出现的每个 `langfuse.*` 属性键都逐字取自 5.2 节映射表。** 环境变量与 5.1 相同（`otlptracehttp.New(ctx)` 会自动读取 `OTEL_EXPORTER_OTLP_*`）。

```go
// 依赖：go.opentelemetry.io/otel、.../exporters/otlp/otlptrace/otlptracehttp、.../sdk/trace
exp, err := otlptracehttp.New(ctx) // 读取 OTEL_EXPORTER_OTLP_* 环境变量
if err != nil {
    log.Fatal(err)
}
tp := trace.NewTracerProvider(trace.WithBatcher(exp))
otel.SetTracerProvider(tp)
defer tp.Shutdown(ctx) // 短生命周期程序必须 Shutdown，否则最后一批 span 不会发出
```

> ⚠️ Langfuse 官方文档未提供完整的 Go 业务示例（仅有上述导出器配置片段）。以下 span 属性部分按官方 OpenTelemetry 属性映射表编写，请以 OpenTelemetry Go 官方文档与该映射表为准。

```go
var tracer = otel.Tracer("my-llm-app")

func chatCompletion(ctx context.Context) error {
    ctx, span := tracer.Start(ctx, "chat-completion")
    defer span.End()

    span.SetAttributes(
        // observation 级属性（键逐字来自映射表）：
        attribute.String("langfuse.observation.type", "generation"),
        attribute.String("langfuse.observation.input", `{"role":"user","content":"用一句话介绍柏林"}`),
        attribute.String("langfuse.observation.output", `{"role":"assistant","content":"柏林是德国首都。"}`),
        attribute.String("langfuse.observation.model.name", "gpt-4o"),
        attribute.Int64("gen_ai.usage.input_tokens", 12),
        attribute.Int64("gen_ai.usage.output_tokens", 8),
        // trace 级属性：
        attribute.String("user.id", "user-123"),
        attribute.String("gen_ai.conversation.id", "session-456"),
        attribute.String("langfuse.trace.name", "chat-request"),
        attribute.String("langfuse.trace.metadata.feature", "weather"),
    )

    // ... 调用模型提供商 ...
    return nil
}
```

验证方法（官方多语言指南）：发一条 trace 并显式 flush，打开 Langfuse 确认该调用呈现为**带 token 数的 generation** 而非普通 span；有 span 但缺 token / input / output 时，几乎都是属性名与映射表"差一点"，逐一对照表 5-1 / 5-2。

### 5.4 经 OpenTelemetry Collector 转发

Collector 适合三类场景：应用内网无法直连 Langfuse；要把同一份 trace 同时发给 Langfuse 与 APM；要在出口做统一采样与过滤。出口 exporter 用 `otlphttp`，headers 三件套必带：

```yaml
receivers:
  otlp:
    protocols:
    grpc:
      endpoint: 0.0.0.0:4317
    http:
      endpoint: 0.0.0.0:4318

processors:
  batch:
  memory_limiter:
    limit_mib: 1500
    spike_limit_mib: 512
    check_interval: 5s

exporters:
  otlphttp/langfuse:
    endpoint: "https://cloud.langfuse.com/api/public/otel" # EU 区域；其余区域同 5.1
    headers:
      Authorization: "Bearer sk-lf-..."
      langfuse-project-id: "<your-project-id>"
      x-langfuse-ingestion-version: "4"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlphttp/langfuse]
```

**过滤只发 LLM 相关 span**：用 `filterprocessor` 按 span 属性筛选。下例只转发 `gen_ai.system` 为 `openai` 的 span。片段只摘出了新增的 processor 和改动后的 pipeline，请合并进上一段完整配置（`receivers` 与 `exporters` 沿用上面定义的 `otlp` 和 `otlphttp/langfuse`），单独复制这一段会因引用未定义的 exporter 而无法启动：

```yaml
processors:
  filter/openaisystem:
    error_mode: ignore
    traces:
      span:
        - 'attributes["gen_ai.system"] != "openai"'

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [filter/openaisystem]
      exporters: [otlphttp/langfuse]
```

> ⚠️ 过滤发生在 span 级，激进过滤会产生不完整 trace；**Langfuse 需要收到根 span 才能正确建 trace**——确认过滤器不会把根 span 滤掉而只留下子 span。

### 5.5 把 trace 属性传播到所有 span

Langfuse 的过滤与聚合越来越多地作用在 **observation 级**。要让 `userId`、`sessionId`、`metadata`、`version`、`release`、`tags`、`trace_name` 可靠地按 observation 过滤，这些属性必须出现在 trace 内**每个 span** 上，而不是只在根 span。官方推荐 OpenTelemetry Baggage + `BaggageSpanProcessor`：trace 开始处把属性写入 baggage，处理器自动复制到后续所有 span。Python 用 `opentelemetry-processor-baggage`，JS 用 `@opentelemetry/baggage-span-processor`。

> ⚠️ Baggage 会随请求头跨服务传播到第三方。**不要把敏感信息（密码、密钥、个人数据）放进 baggage。**

使用 Langfuse SDK 时可改用更简单的 `propagate_attributes()`（Python）/ `propagateAttributes()`（TS），SDK 会自动完成传播（见第 04 章）。

### 5.6 已有 OpenTelemetry 体系如何并存

OpenTelemetry 中**每个应用只有一个全局 TracerProvider**，挂在它上面的**每个 span processor 都会看到每一个 span**，导不导出由各自的过滤器决定。与 Sentry、Datadog、Logfire 等的冲突几乎都源于此：谁先初始化、谁接管了全局 provider。两类解法：

| 方案 | 做法 | 适用 | 代价 |
|---|---|---|---|
| A：共享 provider | 自建 `TracerProvider`，同时挂 `LangfuseSpanProcessor` 与其它工具的 processor/exporter | 想要统一分布式追踪；APM 看全部、Langfuse 只看 LLM（默认过滤器已保证） | 无，span 层级完整 |
| B：隔离 provider | 只给 Langfuse 建独立 provider，不注册为全局 | 不想 Langfuse span 流入 APM；只要 LLM trace | 跨 provider 的 span 不共享父子关系，可能出现孤立项 |

方案 A（Python，JS 用 `NodeSDK` 的 `spanProcessors` 数组挂多个 processor 同理）：

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from langfuse.opentelemetry import LangfuseSpanProcessor

provider = TracerProvider()
provider.add_span_processor(LangfuseSpanProcessor())          # 默认只导出 Langfuse + GenAI/LLM span
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="https://your-apm-endpoint.com/v1/traces")))
trace.set_tracer_provider(provider)
```

方案 B：Python 传 `Langfuse(tracer_provider=TracerProvider())`（不要注册为全局）；JS 建 `NodeTracerProvider({ spanProcessors: [new LangfuseSpanProcessor()] })` 后用 `@langfuse/tracing` 的 `setLangfuseTracerProvider(...)` 注册为 Langfuse 专用。

- **出现基础设施 span（HTTP/DB）**：进 Langfuse 的每个 span 都计费。默认过滤器只导出 Langfuse SDK span、带 `gen_ai.*` 属性的 span 和已知 LLM instrumentation scope；若你自定义了更宽松的 `should_export_span` / `shouldExportSpan`，可用黑名单收紧（如排除 `fastapi`、`sqlalchemy`、`express`、`pg` 等 scope）。过滤掉父 span 会让子 span 变成孤儿——这是取舍，不是 bug。
- **Sentry**：JS SDK v8+ 与 Python SDK v3+ 在 `Sentry.init()` 时自动初始化 OTEL 并接管全局 provider。不需要 Sentry 性能追踪时，JS 传 `skipOpenTelemetrySetup: true` 互不干扰；要共存用方案 A/B。Python `sentry_sdk` v2.x 默认不用 OTEL，通常无需特殊配置。
- **AWS Bedrock AgentCore（ADOT）**：运行时自动注入 ADOT，会让 LangChain CallbackHandler 等"本地正常、上线失灵"。解法是禁用 ADOT、改用自己的 OTEL exporter 直连 Langfuse，并过滤 `/ping`、`/health` 健康检查 span。Pydantic Logfire 会脱敏含 "session"/"token" 字样的值，需配自定义 scrubbing 回调保留 Langfuse ID。

### 5.7 不支持的 OTel 信号：logs、metrics、span links

| 信号 | 支持情况 |
|---|---|
| Traces（span、属性、事件） | 支持，`/api/public/otel/v1/traces`，HTTP 的 JSON/protobuf |
| Metrics | 不支持。`/api/public/otel/v1/metrics` 接受请求以免 exporter 报错，但数据被丢弃 |
| Logs | 不支持，没有 logs 端点 |
| Span links | 不支持，摄取时忽略，UI 不展示 |

logs / metrics 官方建议交给 ClickStack（ClickHouse 的开源观测栈）等支持全信号的后端，与 Langfuse 并行导出（见 `/integrations/clickhouse/observability`）。

### 5.8 从旧摄取方式迁移到 v4

| 现状 | 迁移动作 |
|---|---|
| 自定义事件发往 `POST /api/public/ingestion` | Cloud 已于 2026-11-16 移除该端点的 trace/observation 写入（score-create 仍可用）。改为在本地组装完整 OTel span、结束时一次性导出；**不要**把每个旧 API 请求翻译成一次单独的 OTel 导出，也不要"先 create 再 update"——重复导出同一 span ID 会产生重复 observation 或被静默保留旧版本 |
| OTel 但没带 `x-langfuse-ingestion-version: 4` | 加上该头即可启用 v4 路径，但**仅加头不够**：还需完成下面两条 span 格式审计 |
| trace 上下文只在根 span 上 | v4 直接查 observation。把 `langfuse.user.id`/`user.id`、`langfuse.session.id`/`session.id`/`gen_ai.conversation.id`、`langfuse.trace.name`、`langfuse.trace.tags`、`langfuse.trace.metadata.<key>`、`langfuse.version`、`langfuse.release`、`langfuse.environment` 复制到每个需要过滤/聚合的 span（用 5.5 的 Baggage 模式） |
| 使用 `langfuse.trace.input` / `langfuse.trace.output` | trace 级 input/output 在 v4 已废弃。把整体请求/响应放到**根 observation** 的 `langfuse.observation.input` / `langfuse.observation.output`；trace 级属性仅为兼容 trace 级 LLM-as-a-judge 评估器而保留（应尽快迁移评估器到 observation 级） |

切换前用一条 canary trace 验证（根 span + 一个 generation + 一个子 span）：三条 observation 实时可见、层级与时间正确、根 observation 带整体 input/output、过滤属性出现在每个 observation 上。不要把同一批 span 用新旧两条路写进同一个项目——会在 v4 里产生重复。

---

## 6. 编码智能体追踪

| 智能体 | 机制 | 安装 / 配置要点 | 能看到什么 |
|---|---|---|---|
| Claude Code | 官方 Observability Plugin（hooks，Stop hook 读取 transcript） | `claude plugin marketplace add langfuse/Claude-Observability-Plugin` + `claude plugin install langfuse-observability@langfuse-observability`；需 Python 3.9+ 与 `pip install "langfuse>=4.0,<5"`；secret key 存入 OS keychain；按项目在 `.claude/settings.json` 中 opt-in | 用户输入、助手回复、工具调用及输入输出、session 分组、耗时 |
| OpenAI Codex | 官方 Codex Plugin（hooks） | `codex plugin marketplace add langfuse/codex-observability-plugin`，`codex plugin add tracing@codex-observability-plugin`，`~/.codex/config.toml` 开 `[features] hooks = true`；需 Node.js 22+、Codex 0.143+；用 `TRACE_TO_LANGFUSE="true"` + keys 或 `~/.codex/langfuse.json` 开启 | 每回合模型调用、系统提示、工具调用、子智能体、token（含缓存与 reasoning）、`skill:<name>` 标签 |
| Cursor | 官方 Cursor 插件（hooks，读取 transcript） | Cursor Marketplace 装 "Langfuse Observability"，或 `npm install -g @langfuse/cursor-observability-plugin` 后 `langfuse-cursor-hook setup ...`；配置写入 `~/.cursor/langfuse.json`（publicKey/secretKey/baseUrl）；需 Node.js 22+、Langfuse v4 | 每回合 `Cursor Turn`、LLM 生成、Shell/Read/Write 等工具调用、Task 子智能体、token 与成本 |
| GitHub Copilot | Copilot 原生 OpenTelemetry 导出，指向 Langfuse OTLP 端点 | VS Code `settings.json`：`github.copilot.chat.otel.enabled=true`、`otlpEndpoint` 指向 `/api/public/otel`、`exporterType: "otlp-http"`；鉴权头只能经 `OTEL_EXPORTER_OTLP_HEADERS` 环境变量传入；CLI 用 `COPILOT_OTEL_ENABLED=true` | `invoke_agent` / `chat` / `execute_tool` span、token、会话与 git 上下文。默认**不含**提示与回答内容，需显式开启 capture（`github.copilot.chat.otel.captureContent` / `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`）；其 metrics/events 导出会被 Langfuse 忽略（见 5.7） |

索引中另有 Kiro、Kiro CLI、OpenCode、Pi、Augment Code 等智能体专页与各家的 AI Gateway 变体（`/integrations/developer-tools/`）。

## 7. 低代码 / 无代码平台

| 平台 | 集成方式 | 配置位置 | 备注 |
|---|---|---|---|
| Dify | 原生 | Dify 应用的 `Monitoring` 设置 → `Third-party LLMOps provider` 填 Langfuse keys | 映射：`user`→userId、`message_id`→trace_id、`conversation_id`→sessionId、应用/模型类型→tags；另有社区维护的 Prompt Management 插件 |
| Flowise | 原生 | Flowise 凭据中配 Langfuse keys | `chatId`→sessionId（需 Flowise 1.4.10+）；API 可经 `overrideConfig.analytics.langFuse.userId` 传 userId |
| Langflow | 原生（langflow >= 1.0.17） | 环境变量 `LANGFUSE_SECRET_KEY`、`LANGFUSE_PUBLIC_KEY`、`LANGFUSE_HOST` | LangChain 类流程自动入 trace |
| Ragflow | 原生（Ragflow >= 0.3.0） | Ragflow API 设置底部填 Langfuse keys（需先配置 LLM） | UI 运行、定时任务、API 调用均生效 |
| OpenWebUI | Pipelines Filter Pipeline | 部署 open-webui/pipelines 容器，在 Admin Panel 安装 `langfuse_v3_filter_pipeline.py` 并填 keys | 流式下要拿 token 用量需在模型设置勾选 "Usage" 能力 |
| n8n | **无原生追踪集成** | 官方仅提供 Prompt Management 节点；追踪可走 OpenRouter Broadcast，或社区节点 `rorubyy/n8n-nodes-openai-langfuse`、`rwb-truelime/n8n-langfuse-shipper`（经 OTEL 上报执行数据） | GitHub discussion 仍在征集原生集成 |
| ElevenLabs / LobeChat / Vapi / Goose / Langdock / Zapier 等 | 见 `/integrations/no-code/` 各页 | — | ElevenLabs、LobeChat、Vapi 走 OTel/原生导出；Zapier 用 Public API |

低代码平台的共同限制：trace 粒度由平台决定，无法在平台内部再加自定义 span；需要更细粒度时，把该环节改为自研服务并按第 3-5 节接入。

## 8. 第三方 LLM 网关

| 网关 | 接入方式 | 要点 |
|---|---|---|
| LiteLLM Proxy | `config.yaml` 加 `langfuse_otel` 回调 | 区域由 `LANGFUSE_OTEL_HOST` 决定（默认 US，EU 为 `https://cloud.langfuse.com`）；见下方配置 |
| OpenRouter | Broadcast（无代码）或 OpenAI 包装客户端 | Broadcast 在 OpenRouter 设置里填 Langfuse keys，全量自动上报但拿不到自定义 metadata 与嵌套 trace；SDK 方式 `base_url="https://openrouter.ai/api/v1"`，`extra_body={"usage": {"include": True}}` 带回成本 |
| Helicone / Portkey / TrueFoundry / Vercel AI Gateway / Kong AI plugin / Anannas / Azure API Management | 多为"OpenAI SDK drop-in 指向网关"或"网关原生 OTel 导出" | 各有专页（`/integrations/gateways/`）；Langfuse 自家 AI Gateway 见第 10 章 |

网关侧接入一次即可覆盖所有应用、不改业务代码，代价是只能看到"经过网关的模型调用"。LiteLLM Proxy 配置（`litellm_config.yaml`）：

```yaml
# litellm_config.yaml
model_list:
  - model_name: gpt-5.1
    litellm_params:
      model: gpt-5.1
litellm_settings:
  callbacks: ["langfuse_otel"]
```

> ⚠️ 若启用 LiteLLM 的 OpenTelemetry v2（`LITELLM_OTEL_V2=true`），必须同时设 `LITELLM_OTEL_LANGFUSE_SPAN_SCOPE=llm_only`，否则 callback 会把代理的每一个 span（HTTP、鉴权、Postgres、Redis、健康检查等）都发往 Langfuse，observation 数量乃至账单可能上升一个数量级以上。

## 9. 其它语言与社区 SDK

Langfuse 只维护 Python 与 JS/TS SDK。其它语言官方推荐路径是 **OpenTelemetry SDK 直连**（见第 5 节）：Go、Java、.NET、Rust、Ruby、PHP、Erlang/Elixir、C++、Swift、Kotlin/Java（JetBrains Tracy）等官方 OTel SDK 都可把 OTLP/HTTP 指向 Langfuse；带 `gen_ai.*` 属性的 span 自动呈现为 generation。多语言服务可发往同一项目，服务间传播 W3C `traceparent` 即可串成分布式 trace。

社区维护（非官方）SDK 列表来自 [langfuse/langfuse-examples](https://github.com/langfuse/langfuse-examples) README 的 "Community-maintained SDKs" 部分（质量与时效不一，生产环境优先评估 OTel 路线，社区 SDK 能力是否齐全需自行验证）：

| 语言 | 仓库 |
|---|---|
| Go | [henomis/langfuse-go](https://github.com/henomis/langfuse-go)、[wepala/langfuse-go](https://github.com/wepala/langfuse-go)、[oiime/langfuse-go](https://github.com/oiime/langfuse-go) |
| Rust | [adolfousier/langfuse-rust](https://github.com/adolfousier/langfuse-rust) |
| Ruby | [ai-firstly/langfuse-ruby](https://github.com/ai-firstly/langfuse-ruby)、[simplepractice/langfuse-ruby](https://github.com/simplepractice/langfuse-ruby) |
| JVM / Java | [kpavlov/langfuse-jvm](https://github.com/kpavlov/langfuse-jvm) |
| .NET | [lukaszzborek/Langfuse-dotnet](https://github.com/lukaszzborek/Langfuse-dotnet) |
| PHP / Laravel | [janzaba/langfuse-php](https://github.com/janzaba/langfuse-php)、[axyr/laravel-langfuse](https://github.com/axyr/laravel-langfuse) |
| Elixir | [workera-ai/langfuse_sdk](https://github.com/workera-ai/langfuse_sdk) |

## 10. 选型建议与常见坑

1. **同一个 LLM 调用只选一种接入机制。** 多套机制同时开启时，同一调用会被不同 instrumentation 各自记录成 observation（每个进 Langfuse 的 span 都是计费单元）。用了 LangChain callback 就不必再给底层 OpenAI 客户端套 drop-in；网关侧已开 LiteLLM 上报时，客户端包装只用于补 trace 结构。
2. **JS/TS 一切以 OTel 初始化为先。** `instrumentation.ts` 必须是入口文件的第一个 import；`sdk.start()` 要在需要追踪的逻辑初始化之前执行，否则丢数据。版本上钉住 `@opentelemetry/sdk-node@>=0.202.0 <0.300.0`（Langfuse peer dependencies 的支持范围）。Python 侧 SDK 初始化时自动装配 OTel，默认只导出 Langfuse + GenAI/LLM span，导出行为用 `should_export_span` 定制（旧的 `blocked_instrumentation_scopes` 参数在 Python SDK v5 已移除）。
3. **短生命周期程序必须 flush/shutdown。** Python：`langfuse.flush()` 或 `get_client().shutdown()`；JS：`sdk.shutdown()` 或 `await langfuseSpanProcessor.forceFlush()`；Go：`defer tp.Shutdown(ctx)`。后台队列的事件不 flush 就丢。
4. **实验与评估尽量走 SDK；OTel 直连时用 experiment 属性。** 直连 OTel 也能把 trace 归入 Langfuse 实验：Baggage 设 `langfuse.experiment.id` / `langfuse.experiment.name` / `langfuse.experiment.dataset.id`，每个 item 一条 trace、root span 带上 `langfuse.experiment.item.*`（细节见第 08 章）。
5. **浏览器端只发 score，不发 trace。** 服务端 SDK 用 secret key，绝不能进前端；前端用 `@langfuse/browser` 仅上报用户反馈等 score，LLM 调用要在后端或受控代理里追踪。
6. **跨系统集成先想清楚 trace 属性从哪来。** 无论选哪条路径，`user_id` / `session_id` / `tags` 的赋值点决定了第 04 章的会话与用户分析能不能用起来；直连 OTel 时尤其注意 5.5 的全 span 传播要求。

## 11. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 按"决策树"先定路径，再查对应集成页 | 避免装了集成却不匹配实际调用链 | 本章第 1-2 节 |
| 2 | JS 先 import `instrumentation.ts`、先 `sdk.start()` 再跑业务 | 初始化顺序错会导致丢数据 | get-started / OpenAI JS 页 |
| 3 | 直连 OTel 必带 `x-langfuse-ingestion-version: 4` | 缺头时数据最多延迟 15 分钟可见 | OpenTelemetry 页 |
| 4 | 手写 OTel 埋点用 `langfuse.*` 属性 | 优先级高于通用约定；metadata 才能落到可过滤的顶层键 | 属性映射表 |
| 5 | 用 `langfuse.trace.metadata.<key>` / `langfuse.observation.metadata.<key>` 而非裸 OTel 属性 | 裸属性进 `metadata.attributes` 兜底容器，不可过滤 | 属性映射表 |
| 6 | trace 属性传播到每个 span（Baggage 或 SDK 辅助） | 过滤与聚合发生在 observation 级 | OpenTelemetry 页 5.5 |
| 7 | 短生命周期程序 flush / shutdown / `tp.Shutdown` | 后台队列未刷出即退出会丢事件 | 各集成页 Troubleshooting |
| 8 | 流式 OpenAI 调用设 `stream_options={"include_usage": True}` | 否则拿不到 token 用量 | OpenAI Python 页 |
| 9 | 与其它 OTel 工具共存时明确"共享 provider 或隔离 provider" | 全局 TracerProvider 上所有 processor 看到所有 span | existing-otel-setup FAQ |
| 10 | 收紧导出过滤，别让 HTTP/DB span 进 Langfuse | 每个 span 都计费 | existing-otel-setup FAQ |
| 11 | LiteLLM OTel v2 加 `LITELLM_OTEL_LANGFUSE_SPAN_SCOPE=llm_only` | 否则全代理 span 入库，账单放大 | LiteLLM Proxy 页 |
| 12 | vLLM 场景用 Langfuse SDK 补 input/output | vLLM 只导出 token 与延迟 | vLLM 页 |

## 12. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| Langfuse 里没有任何 trace | 其它工具（如 Sentry）先初始化并接管了全局 TracerProvider | 按调试步骤确认 provider 归属（`LANGFUSE_DEBUG=true` / `LANGFUSE_LOG_LEVEL="DEBUG"`）；改用共享或隔离 provider 方案 |
| trace 出现但缺 token / 成本 | usage 属性不在 span 上、命名不匹配、或 span 关闭后才追加 | 对照映射表检查 `gen_ai.usage.*` / `langfuse.observation.usage_details`；流式 OpenAI 加 `include_usage` |
| trace 的 input/output 为空 | v4 把整体输入输出放在根 observation；trace 级已废弃 | 在根 span 上设 `langfuse.observation.input` / `langfuse.observation.output` |
| Langfuse 里混入 HTTP、数据库 span | OTel auto-instrumentation 的 span 流入了默认之外的过滤器 | 用 `should_export_span` / `shouldExportSpan` 黑名单收紧 scope |
| trace 变成孤立的碎片 | 父 span 被过滤器滤掉（常见于滤掉 fastapi 等根 span） | 放行根 span 或接受孤立项；trace 级数据改为显式设置 |
| 数据延迟最多 15 分钟 | 直连 OTel 未带 `x-langfuse-ingestion-version: 4` | 在 headers（或 `OTEL_EXPORTER_OTLP_TRACES_HEADERS`）中加上该头 |
| OTLP 连接失败或自托管 4xx | Langfuse 不支持 gRPC；OTel 端点自 v3.22.0 引入且持续改进 | exporter 协议改 `http/protobuf` 或 `http/json`（Java agent 显式设 `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`）；自托管升级到最新版本 |
| 某些属性"消失" | 键名含 `__proto__` / `constructor` / `prototype` 段被安全丢弃；或 unrecognized type 被改写 | 检查键名；type 用映射表列出的十个合法值 |
| OpenAI Assistants API 无 trace | 该 API 有服务端状态，drop-in 不自动埋点 | 用 `@observe()`（Python）手工包住调用（JS 官方暂无示例） |
| LangChain trace 名是泛化的 "LangGraph" 等 | 未设置 run 名称与 trace 属性 | `with_config({"run_name": ...})`、invoke 的 `metadata.langfuse_*`，或外层 `@observe()` + `propagate_attributes` |
| ADK 的 trace 名称/标签丢失 | 同步 `runner.run()` 在后台线程执行，OTel 上下文传不过去 | 改用 `runner.run_async()` |
| Copilot trace 有结构但没内容 | 内容捕获默认关闭 | VS Code 开 `captureContent`，CLI 设 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`（注意数据留存合规） |
| 部署到 Bedrock AgentCore 后本地好好的集成失灵 | 运行时注入的 ADOT 接管了 OTEL | 禁用 ADOT，改用自己的 OTEL exporter 直连 Langfuse，并过滤健康检查 span |

## 参考来源

- [Integrations](https://langfuse.com/integrations)
- [OpenTelemetry (OTEL) for LLM Observability](https://langfuse.com/integrations/native/opentelemetry)
- [Migrate custom ingestion to Langfuse v4](https://langfuse.com/integrations/native/opentelemetry/migration-to-v4)
- [Ingest experiment spans with OpenTelemetry](https://langfuse.com/integrations/native/opentelemetry/experiments)
- [Use Langfuse from Go, Java, C#, and Ruby via OpenTelemetry](https://langfuse.com/resources/engineering/opentelemetry-languages)
- [Observability for OpenAI SDK (Python)](https://langfuse.com/integrations/model-providers/openai-py)
- [Observability for OpenAI SDK (JS/TS)](https://langfuse.com/integrations/model-providers/openai-js)
- [Observability for Anthropic (Python)](https://langfuse.com/integrations/model-providers/anthropic)
- [Observability for Anthropic JS/TS](https://langfuse.com/integrations/model-providers/anthropic-js)
- [Observability for Google Gemini Models](https://langfuse.com/integrations/model-providers/google-gemini)
- [Ollama Observability and Tracing](https://langfuse.com/integrations/model-providers/ollama)
- [Tracing vLLM with Langfuse via OpenTelemetry](https://langfuse.com/integrations/model-providers/vllm)
- [Monitor DeepSeek Models with the OpenAI SDK](https://langfuse.com/integrations/model-providers/deepseek)
- [LangChain Tracing & LangGraph Integration](https://langfuse.com/integrations/frameworks/langchain)
- [Open Source Observability for LangGraph](https://langfuse.com/integrations/frameworks/langgraph)
- [Observability for LlamaIndex](https://langfuse.com/integrations/frameworks/llamaindex)
- [Observability and Tracing for the Vercel AI SDK](https://langfuse.com/integrations/frameworks/vercel-ai-sdk)
- [Observability for CrewAI](https://langfuse.com/integrations/frameworks/crewai)
- [Observability for Pydantic AI](https://langfuse.com/integrations/frameworks/pydantic-ai)
- [Trace the OpenAI Agents SDK](https://langfuse.com/integrations/frameworks/openai-agents)
- [Trace the OpenAI Agents SDK for JS/TS](https://langfuse.com/integrations/frameworks/openai-agents-js)
- [Observability for Google Agent Development Kit](https://langfuse.com/integrations/frameworks/google-adk)
- [Observability for Mastra](https://langfuse.com/integrations/frameworks/mastra)
- [LiteLLM SDK Integration](https://langfuse.com/integrations/frameworks/litellm-sdk)
- [LiteLLM Proxy Integration](https://langfuse.com/integrations/gateways/litellm)
- [Trace OpenRouter with Langfuse](https://langfuse.com/integrations/gateways/openrouter)
- [Trace Claude Code with Langfuse](https://langfuse.com/integrations/developer-tools/claude-code)
- [Trace OpenAI Codex with Langfuse](https://langfuse.com/integrations/developer-tools/codex)
- [Trace Cursor Agents with Langfuse](https://langfuse.com/integrations/developer-tools/cursor)
- [Trace GitHub Copilot with Langfuse](https://langfuse.com/integrations/developer-tools/github-copilot)
- [Observability and tracing for Dify](https://langfuse.com/integrations/no-code/dify)
- [Observability and Tracing for Flowise](https://langfuse.com/integrations/no-code/flowise)
- [Observability and Tracing for Langflow](https://langfuse.com/integrations/no-code/langflow)
- [Trace n8n workflows with Langfuse](https://langfuse.com/integrations/no-code/n8n)
- [Langfuse Integration with OpenWebUI](https://langfuse.com/integrations/no-code/openwebui)
- [Observability and Tracing for Ragflow](https://langfuse.com/integrations/no-code/ragflow)
- [Using Langfuse with an Existing OpenTelemetry Setup](https://langfuse.com/faq/all/existing-otel-setup)
- [Using Langfuse with Sentry](https://langfuse.com/faq/all/existing-sentry-setup)
- [Does Langfuse support OpenTelemetry logs, metrics, or span links?](https://langfuse.com/faq/all/opentelemetry-logs-metrics-span-links)
- [How to customize the names of a Langchain class within a trace?](https://langfuse.com/faq/all/custom-langchain-run-names)
- [How to trace the OpenAI Assistants API?](https://langfuse.com/faq/all/openai-assistant-api)
- [Get Started with Tracing](https://langfuse.com/docs/observability/get-started)
- [Langfuse SDKs (Python & JS/TS)](https://langfuse.com/docs/observability/sdk/overview)
- [langfuse/langfuse-examples README — Community-maintained SDKs](https://github.com/langfuse/langfuse-examples)
