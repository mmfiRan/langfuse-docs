# 10 · AI Gateway（AI 网关）

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md) ｜ **下一章**：[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)

## 本章导读

1. 本章定位：网关解决什么问题，它与 SDK / OpenTelemetry 的关系
2. 核心概念：三类密钥、provider connection、模型 ID、ingestion project、摄取模式
3. 架构与区域主机
4. 管理员上手：五步完成组织级配置
5. 用户上手：创建 gateway key 并接入 SDK 与编码智能体
6. 一次请求的生命周期
7. 模型与供应商管理：批准模型与访问策略
8. 虚拟模型：加权负载均衡与顺序回退
9. 预算（Budgets）
10. Guardrails：block / redact / log
11. 追踪：网关记录了什么、如何与 SDK trace 串联
12. 分析（Analytics）
13. REST API 参考
14. 自托管网关（简述）
15. 计费
16. 已知限制
17. 最佳实践清单
18. 常见坑与排错

## 1. 本章定位：网关解决什么问题

**Langfuse AI Gateway** 是组织内所有模型流量的中心入口。客户端（编码智能体或你自己的应用）按 OpenAI 或 Anthropic 的原生 API 格式发请求，只需要改两处——base URL 换成网关地址、API key 换成 gateway key——网关负责鉴权、映射模型、调用真正的模型供应商，并把每一次调用记录成 Langfuse 的 generation。官方对其定位的概括是：治理 AI 流量（谁在用哪些模型、花了多少钱、是否安全），且采用时**不需要 SDK、不需要改代码**。

它典型解决四类问题：

- **看清并管住开销**：在 AI spend 仪表盘看成本、请求、token，按 key / 用户 / 组 / 组织设置预算（Budgets）。
- **管住模型使用**：集中批准模型（model access policies），防止昂贵或未经评估的模型悄悄混入；还可以按策略禁止 fast mode、限制 reasoning 级别。
- **执行 guardrails**：对请求和响应做 PII、密钥、prompt injection、自定义规则的 block / redact / log。
- **观测使用**：每次调用都是一条完整 Langfuse trace，可以做评估、标注、建数据集，也能导出到数据湖。

**网关是可选组件，不替代 SDK / OpenTelemetry。** 两者的分工要分清：

- 网关只看见**模型调用本身**。检索、工具执行、业务逻辑等模型调用之外的步骤，网关一概不知，这些仍要用 Langfuse SDK 或 OpenTelemetry 埋点（见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)）。
- 网关记录的 generation 是普通 Langfuse trace，可以和 SDK 的 trace 通过 W3C `traceparent` 串联进同一条 trace（见第 11 节）。
- 反过来，**不要**对同一个调用既走网关又用 provider SDK 集成（如 Langfuse OpenAI 集成）埋点——会被记录两次。

版本与可用范围（按官方文档如实标注）：

- Langfuse Cloud 在 **EU、US、JP、HIPAA** 四个区域运行网关，trace 存在组织所在区域；请求转发给你的模型供应商，按你与供应商之间的协议处理。
- 自托管 Langfuse 也可以运行网关，它是部署在实例旁边的**独立服务**（详见第 14 节，部署细节见[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)）。
- 状态标注：Langfuse 文档的 v4 索引页将 AI Gateway 标注为 **beta**；各功能页未再单独标注。明确标注 beta 的是 Claude Code 的 turn grouping（见第 11 节）。Roadmap 上已宣布但未发布的两项：**更多 provider**（支持网关 API 格式的自定义 provider）与 **model routing**（按任务自动选模型）。

## 2. 核心概念

### 2.1 三类密钥，各管一段

网关涉及三种密钥。客户端只拿 gateway key；provider API key 只有网关持有：

| 密钥类型 | 来源 | 作用范围 | 谁创建 |
| --- | --- | --- | --- |
| Provider API key | 模型供应商（如 OpenAI、Anthropic） | 只有网关持有，客户端永远看不到 | Owner / admin |
| User key（gateway key） | AI Gateway | 绑定一个用户；用户失去网关访问权限后立即失效 | 用户本人 |
| Service account key（gateway key） | AI Gateway | 绑定一个 CI 或共享服务，不与个人绑定 | Owner / admin |

> ⚠️ 不要把 **gateway key** 与 Langfuse 的 **project API key**（即 SDK / Public API 用的 secret key + public key，环境变量 `LANGFUSE_SECRET_KEY` / `LANGFUSE_PUBLIC_KEY`）混为一谈：project API key 不能用于网关鉴权，网关也不接受它。同样，网关的 **provider connection** 与项目设置里的 **LLM connection**（驱动 Playground 和 LLM-as-a-Judge）是两套独立配置。

这样的密钥结构带来两个直接好处：轮换 provider key 不需要动任何客户端；吊销一个人的访问不影响其他人。

### 2.2 Provider connection 与模型 ID

一个组织可以添加多个 provider connection（同一个供应商也可以加多条）。**connection 的名字就是模型 ID 的前缀**：

- 普通模型：`<connection>:<model>`，例如 `openai-prod:gpt-4.1`、`openrouter:openai/gpt-4.1`、`azure-prod:<deployment-name>`。
- 虚拟模型：`route:<slug>`，例如 `route:coding`（见第 8 节）。`route` 是保留前缀，不能用作 connection 名。
- 部分编码智能体会发送不带前缀的裸模型名（OpenAI 的 `gpt-`、`codex-`、`ft:`、`text-embedding-`，Anthropic 的 `claude-`）。此时网关用**最老的**一条支持该 API 格式、且策略允许该模型的 OpenAI 或 Anthropic 连接；OpenRouter、Bedrock 等其他供应商的连接**永远不会**被裸模型名命中。

**URL 路径决定 API 格式**（请求体与直连供应商完全一致，只有 base URL 和 key 不同）：

- `/openai/v1/responses` → OpenAI Responses API
- `/openai/v1/chat/completions` → OpenAI Chat Completions API
- `/openai/v1/decisions` → OpenAI Decisions API
- `/openai/v1/embeddings` → OpenAI Embeddings API
- `/anthropic/v1/messages` → Anthropic Messages API

网关**不做** API 格式之间的转换：用 OpenAI 格式的客户端只能调支持 OpenAI 格式的供应商（见第 7 节的供应商表）。直连 `<connection>:<model>` 的请求只走一条连接，**不会**在其他连接上重试；要跨连接、跨供应商做负载均衡与回退，用虚拟模型。

### 2.3 Ingestion project

网关把每次调用记录到组织的**一个** Langfuse 项目（在设置向导里选择）。查看网关 trace 需要对该项目有 Viewer 及以上权限。**摄取模式**由组织级设置，决定记录多少内容：

| 模式 | 记录内容 | 适用场景 |
| --- | --- | --- |
| `FULL` | `USAGE` 的全部内容，外加完整输入（system prompt、工具定义、消息、工具调用与结果）和流式输出（文本、reasoning / thinking、带解析参数的工具调用） | 要调试、评估，或用真实 prompt 和响应构建数据集 |
| `USAGE`（默认） | 模型、token 用量、成本、延迟等，不含输入输出 | 需要成本、用量和审计记录，但 prompt / 响应不能存进 Langfuse |
| `NONE`（仅自托管） | 什么都不记录，网关只做路由 | 只想把 gateway key 发给大家、完全不留 trace |

## 3. 架构与区域主机

官方对请求流的概括分四步：

1. 编码智能体或 AI 应用携带 gateway key，把模型名和请求体发给运行在 Langfuse 里的网关。
2. 网关用 gateway key 鉴权，并把模型名映射成一次合法的供应商请求。
3. 网关调用外部模型供应商并返回响应。
4. Langfuse 按摄取模式记录请求数据。

**图 10-1：网关架构与密钥体系**

```mermaid
flowchart TB
    DEV["编码智能体<br/>Claude Code / Codex 等<br/>user key"]
    APP["你的应用<br/>OpenAI / Anthropic SDK<br/>gateway key"]
    CI["CI / 共享服务<br/>service account key"]
    GW["AI Gateway<br/>Cloud 或自托管<br/>用 gateway key 鉴权<br/>把模型名映射成<br/>合法的供应商请求"]
    VM["虚拟模型 route:coding<br/>加权分流与回退"]
    ING["ingestion project<br/>记录 generation"]
    CON1["connection:<br/>openai-prod"]
    CON2["connection:<br/>anthropic-prod"]
    P1["OpenAI"]
    P2["Anthropic"]

    DEV --> GW
    APP --> GW
    CI --> GW
    GW -->|"模型 ID 前缀<br/>选中对应连接"| CON1
    GW --> CON2
    GW -->|"模型 ID 以 route: 开头"| VM
    VM -->|"第 1 步按权重"| CON1
    VM -->|"失败回退"| CON2
    CON1 -->|"仅网关持有<br/>provider API key"| P1
    CON2 --> P2
    GW -->|"异步记录 generation"| ING
```

> 🖼️ 静态图：[PNG](diagrams/10-01-gateway-architecture-keys.png) ｜ [SVG](diagrams/10-01-gateway-architecture-keys.svg)



看这张图注意两点：gateway key 与 provider 凭据永远在网关两侧分离（客户端拿不到供应商 key）；trace 落在组织的 ingestion project 里，而不是客户端指定的任何项目。图中两种路径是并列的：直接指定 `connection:model` 时网关按前缀选中一个连接；指定虚拟模型时，由虚拟模型按权重和回退规则替你选连接（第 8 节）。

**Cloud 网关主机**（gateway key 只在自己区域的主机上有效）：

| 区域 | Gateway host |
| --- | --- |
| EU | `https://gateway.cloud.langfuse.com` |
| US | `https://gateway.us.cloud.langfuse.com` |
| JP | `https://gateway.jp.cloud.langfuse.com` |
| HIPAA | `https://gateway.hipaa.cloud.langfuse.com` |

自托管部署的网关地址由 `LANGFUSE_AI_GATEWAY_PUBLIC_URL` 配置（见第 14 节）。

## 4. 管理员上手：五步完成组织级配置

前置条件：你需要 Owner 或 Admin 组织角色。完成设置前，普通成员会看到 "AI Gateway isn't set up yet"，Gateway keys、Connections & Models、Budgets、Guardrails 页面对管理员也是禁用状态——先去 **AI Gateway → Overview** 完成设置向导。

1. **配置网关（Configure the gateway）**：在 **AI Gateway → Overview** 选择两件事——generations 记录到哪个**项目**，以及摄取模式（`FULL` 或 `USAGE`，默认 `USAGE`；自托管另有 `NONE`）。
2. **添加 provider connection（Add connection）**：在同一页面选择 **Add connection**，填入供应商 API key。Amazon Bedrock 也可以用 IAM role，Microsoft Azure 可以用 Microsoft Entra ID。connection 的**名字**会成为其模型 ID 的前缀，起名时就要想好。
3. **配置模型访问策略（可选）**：添加第一条 connection 时会自动创建一个 `Default` 策略，对所有人放行所有**有价格**的模型。要细分到组、用户或 key，在 **AI Gateway → Connections & Models → Access policies** 添加或编辑（见第 7 节）。
4. **设置预算（可选）**：可在设置时先定组织级预算和默认人均预算；之后随时在 **AI Gateway → Budgets** 调整 key / 用户 / 组 / 默认 / 组织各级限额（见第 9 节）。
5. **给团队开通（Give your team access）**：用 **Notify your team** 邮件邀请同事。尚不在组织里的人会以 **AI Gateway 角色**加入：可以调用网关、管理自己的 key、看自己的用量分析，但**看不到任何项目**。这个角色适合只需要给编码智能体配网关的人。后续可在成员设置里改角色（例如让他能看自己在 ingestion project 里的 trace）。

创建 gateway key 需要 AI Gateway、Member、Admin 或 Owner 角色；**Viewer 不能创建** gateway key。

## 5. 用户上手：创建密钥并发出第一个请求

### 5.1 创建 gateway key

1. 进入 **AI Gateway → Gateway keys**，选择 **Create key**。
2. Admin / Owner 会看到 **Issued as** 选项（**My user** 或 **Service account**）；其他用户只能创建 user key。
3. 填一个描述用途的名字（如 `Checkout agent`、`CI release pipeline`）。service account key 用这个名字作为 trace user。
4. 可选：设置**过期时间**、添加 **key metadata** 键值对（如 `team: platform`、`cost_center: 4711`）、设置**预算**。
5. 选择 **Create key** 并复制 secret key——**只显示这一次**。

key 的创建、编辑、吊销都会进审计日志（audit log）。

### 5.2 导出环境变量

```sh
export LANGFUSE_GATEWAY_KEY="<your-gateway-key>"
# 🇪🇺 EU 区域
export LANGFUSE_GATEWAY_HOST="https://gateway.cloud.langfuse.com"
# 🇺🇸 US 区域: https://gateway.us.cloud.langfuse.com
# 🇯🇵 日本区域: https://gateway.jp.cloud.langfuse.com
# ⚕️ HIPAA 区域: https://gateway.hipaa.cloud.langfuse.com
# 自托管: 你部署的网关 URL
```

### 5.3 选一个你能调的模型

模型 ID 形如 `<connection>:<model>`。UI 上在 **AI Gateway → Connections & Models → Models** 按 connection 过滤查看；API 上直接调 models 端点，也能顺便验证 key 是否可用：

```sh
curl -s "$LANGFUSE_GATEWAY_HOST/openai/v1/models" \
  -H "Authorization: Bearer $LANGFUSE_GATEWAY_KEY" | head -c 300

curl -s "$LANGFUSE_GATEWAY_HOST/anthropic/v1/models?limit=1000" \
  -H "x-api-key: $LANGFUSE_GATEWAY_KEY" \
  -H "anthropic-version: 2023-06-01" | head -c 300
```

### 5.4 用 OpenAI SDK 接入

base URL 指到网关的 OpenAI 路由 `/openai/v1`，gateway key 当作 API key 传入（SDK 以 `Authorization: Bearer` 发送）。

Python：

```bash
pip install openai
```

```python
import os

from openai import OpenAI

client = OpenAI(
    base_url=os.environ["LANGFUSE_GATEWAY_HOST"] + "/openai/v1",
    api_key=os.environ["LANGFUSE_GATEWAY_KEY"],
)

response = client.responses.create(model="<model-id>", input="Say hello")
print(response.output_text)
```

TypeScript：

```bash
npm install openai
```

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: `${process.env.LANGFUSE_GATEWAY_HOST}/openai/v1`,
  apiKey: process.env.LANGFUSE_GATEWAY_KEY,
});

const response = await client.responses.create({
  model: "<model-id>",
  input: "Say hello",
});
console.log(response.output_text);
```

### 5.5 用 Anthropic SDK 接入

base URL 指到 `/anthropic`——**不带** `/v1`，SDK 自己会拼 `/v1/messages`；SDK 以 `x-api-key` 发送 key。

Python：

```bash
pip install anthropic
```

```python
import os

from anthropic import Anthropic

client = Anthropic(
    base_url=os.environ["LANGFUSE_GATEWAY_HOST"] + "/anthropic",
    api_key=os.environ["LANGFUSE_GATEWAY_KEY"],
)

message = client.messages.create(
    model="<model-id>",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hello"}],
)
print(message.content[0].text)
```

TypeScript：

```bash
npm install @anthropic-ai/sdk
```

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: `${process.env.LANGFUSE_GATEWAY_HOST}/anthropic`,
  apiKey: process.env.LANGFUSE_GATEWAY_KEY,
});

const message = await client.messages.create({
  model: "<model-id>",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Say hello" }],
});
console.log(message.content);
```

### 5.6 用 Vercel AI SDK 接入

把 AI SDK 的 OpenAI provider 指向网关（`openai("<model-id>")` 走 Responses API；要 Chat Completions 用 `openai.chat("<model-id>")`）。Anthropic provider 注意与官方 SDK 不同，base URL **要带** `/v1`，用 `/anthropic/v1`。

```bash
npm install ai @ai-sdk/openai
```

```ts
import { createOpenAI } from "@ai-sdk/openai";
import { generateText } from "ai";

const openai = createOpenAI({
  baseURL: `${process.env.LANGFUSE_GATEWAY_HOST}/openai/v1`,
  apiKey: process.env.LANGFUSE_GATEWAY_KEY,
});

const { text } = await generateText({
  model: openai("<model-id>"),
  prompt: "Say hello",
});
console.log(text);
```

### 5.7 直接调 REST API

```sh
curl -si "$LANGFUSE_GATEWAY_HOST/openai/v1/chat/completions" \
  -H "Authorization: Bearer $LANGFUSE_GATEWAY_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"<model-id>","messages":[{"role":"user","content":"Say hello"}]}'
```

响应就是供应商自己的响应；响应头里的 `langfuse-trace-id` 是网关记录的 trace ID。加 `-i` 并 `grep -i '^langfuse-'` 可以看到全部网关响应头（见第 11.6 节）。

### 5.8 接入编码智能体

网关对编码智能体的支持情况（均需对应格式的 provider connection）：

| 智能体 | 版本要求 | 接入要点 |
| --- | --- | --- |
| Claude Code | 2.1+ | `ANTHROPIC_BASE_URL` 指向 `/anthropic`（不带 `/v1`），用 `ANTHROPIC_AUTH_TOKEN`，`unset ANTHROPIC_API_KEY` |
| Claude Desktop | — | Developer → Configure Third-Party Inference，Gateway 模式，base URL 同样不带 `/v1` |
| Codex CLI | 0.157+ | `~/.codex/config.toml` 加 `[model_providers.langfuse]`，`wire_api = "responses"` |
| OpenCode | 2.0+ | `opencode.json` 里 Anthropic provider 的 `baseURL` 用 `/anthropic/v1` |
| Pi | 1.5.0+ | `~/.pi/agent/models.json`，`api: "anthropic-messages"` |
| GitHub Copilot | — | `COPILOT_PROVIDER_BASE_URL` 等环境变量指向 `/anthropic` |

以 Claude Code 为例（先 `claude /logout` 退出订阅登录，否则残留凭据会导致 401 冲突）：

```sh
claude /logout
export ANTHROPIC_BASE_URL="$LANGFUSE_GATEWAY_HOST/anthropic"   # 不带 /v1：Claude Code 自己拼 /v1/messages
export ANTHROPIC_AUTH_TOKEN="$LANGFUSE_GATEWAY_KEY"            # 以 Authorization: Bearer 发送
unset ANTHROPIC_API_KEY                                        # 这里若残留别的值会导致 401
claude -p "Reply with: hello gateway"
```

Codex 的 `~/.codex/config.toml` 写法（`model` 与 `model_provider` 放在顶层，`[model_providers.langfuse]` 表放在其后）：

```toml
model = "<model-id>"               # OpenAI 模型 ID
model_provider = "langfuse"

[model_providers.langfuse]
name = "Langfuse AI Gateway"
base_url = "https://gateway.cloud.langfuse.com/openai/v1"
env_key = "LANGFUSE_GATEWAY_KEY"   # 以 Authorization: Bearer 发送
wire_api = "responses"
```

### 5.9 查看 trace

打开组织的 ingestion project 的 **Tracing** 页面即可看到请求（需要该项目的 Viewer 及以上权限）。记录了什么取决于组织的摄取模式。排查问题时引用响应头 `langfuse-request-id`。

## 6. 一次请求的生命周期

官方文档对每个环节的行为都有明确描述，但**未说明预算检查与 guardrail 之间谁先谁后**；下图的串联依据是：鉴权最先、各项校验都发生在请求到达供应商之前、出站 guardrail 在返回客户端之前、记录在响应结束后异步进行——预算检查与入站 guardrail 的相对先后仅为示意。各环节依次为：鉴权 → 预算与策略 → 入站 guardrail → 路由（加权 / 回退）→ 调用供应商 → 出站 guardrail → 返回 → 异步记录。

**图 10-2：一次请求的生命周期**

```mermaid
sequenceDiagram
    autonumber
    participant C as 客户端（SDK / 编码智能体）
    participant G as AI Gateway
    participant W as Langfuse Web
    participant P as 模型供应商
    participant L as ingestion project

    C->>G: 模型请求（gateway key + connection:model）
    G->>W: 解析 gateway key（结果缓存约 60 秒）
    W-->>G: 组织、connection 凭据、访问策略、预算
    G->>G: 预算检查 + 模型访问策略 / Request options
    G->>G: 入站 guardrail（block / redact / log）
    G->>P: 转发原生请求（去掉模型前缀，换成 provider 凭据）
    alt 虚拟模型且失败可重试
        G->>P: 直接回退到下一步目标
    end
    P-->>G: 响应（流式）
    G->>G: 出站 guardrail（有输出规则时先缓冲再检查）
    G-->>C: 返回供应商原生响应
    G->>L: 异步上传 generation（best-effort）
```

> 🖼️ 静态图：[PNG](diagrams/10-02-request-lifecycle.png) ｜ [SVG](diagrams/10-02-request-lifecycle.svg)



图中第 4 步（预算与策略）和第 5 步（入站 guardrail）的先后顺序只是示意，官方文档没有说明两者谁先谁后；能确定的只是它们都发生在请求到达供应商之前。

各环节的文档依据与细节：

- **鉴权**：网关向 Langfuse Web 解析 gateway key；key 缺失、未知、过期或禁用返回 `401 Invalid gateway credential`。角色变更（例如改成 Viewer）最多需要 60 秒才会作用于已有 key。
- **预算与策略**：预算耗尽返回 `429 spend_limit_exceeded`；访问策略不允许该模型时返回 `403 model_not_allowed`；fast mode / reasoning 级别违规在到达供应商**之前**以 `400`（`fast_mode_not_allowed` / `reasoning_level_not_allowed`）失败。
- **入站 guardrail**：请求级 guardrail 跑在所有模型调用 POST 端点上；命中 **Block** 的请求以 `400 guardrail_blocked` 拒绝，不会到达供应商；**Redact** 在转发前替换命中文本。
- **转发时对请求做的改动**（官方 FAQ 声明，仅限必要的改动）：去掉 `model` 的 `<connection>:` 前缀；把鉴权头替换为 connection 凭据（API key，或 IAM role / Microsoft Entra ID / Vertex AI 服务账号换取的短期 token）；不转发 `langfuse-*` 头和你自己的 `x-request-id`；流式 Chat Completions 会向上游请求 usage。
- **路由与回退**：直连模型只走前缀对应的一条连接；虚拟模型在步骤内按权重选一个目标，选中目标失败且属于可重试错误时直接进入下一步（见第 8 节）。
- **出站 guardrail**：只要有 guardrail 检查 **Output**，网关会先缓冲完整供应商响应（含流式 SSE），确保跨 chunk 的命中能被抓到、被 block 的响应不会漏出半个 token；没有输出 guardrail 时流原样透传。
- **返回**：响应原样转发（除非被 redact / block）。流式 Chat Completions 的最后会多一个 `choices` 为空数组的 usage chunk（见第 13 节）。
- **记录**：响应结束后，网关**异步**把调用记录为 generation。记录是 best-effort：极少数情况下返回的 trace ID 可能没有对应存储的 trace。供应商故障导致的 `502` / `504` 仍会记录这次调用（trace 与 observation ID 照常返回）。

## 7. 模型与供应商管理

### 7.1 支持的供应商

| 供应商 | 鉴权方式 | 支持的 API 格式 |
| --- | --- | --- |
| OpenAI | API key | OpenAI Responses / Chat Completions / Decisions / Embeddings |
| Anthropic | API key | Anthropic Messages |
| Alibaba Cloud（Model Studio） | API key | OpenAI Responses / Chat Completions、Anthropic Messages、OpenAI Embeddings |
| Amazon Bedrock | Bedrock API key 或 IAM role | Claude 模型走 Anthropic Messages；其他模型走 OpenAI Responses 或 Chat Completions |
| Google AI Studio | API key | OpenAI Chat Completions、OpenAI Embeddings |
| Google Vertex AI | Google Cloud 服务账号密钥（JSON） | OpenAI Chat Completions（Gemini 与托管的开源模型） |
| Microsoft Azure（Microsoft Foundry） | API key 或 Microsoft Entra ID（自托管另支持托管标识） | Claude 模型走 Anthropic Messages；其他模型走 OpenAI Chat Completions / Embeddings；OpenAI 模型另有 Responses |
| OpenRouter | API key | OpenAI Responses / Chat Completions、Anthropic Messages、OpenAI Embeddings |
| Vercel AI Gateway | API key | OpenAI Responses / Chat Completions / Decisions / Embeddings、Anthropic Messages |
| xAI | API key | OpenAI Responses / Chat Completions |

缺供应商？官方在 GitHub Discussions 上收集需求（见 Models 页的 Request a new provider 一节）。模型 ID 里的 `<model>` 部分用供应商自己的命名：Vertex AI 的 Gemini 列为 `google/<model>`，Bedrock 跨区域推理用 inference profile ID，Azure 用部署名。

### 7.2 模型从哪里来

- 网关从每条 connection 的 `/models` 端点发现模型，管理员也可以添加**自定义模型**并维护价格；模型列表可用 **Refresh** 按钮重新拉取。
- 如果供应商在模型发现时拒绝了 connection 的 key（例如 key 已轮换），该连接会被标记为失败并停止路由；更新 key 或在 **Connections** 页点 **Retry** 恢复。
- 只提供 OpenAI Decisions 或 Embeddings 的模型会带 **Decisions** / **Embeddings** 徽标。

### 7.3 模型访问策略（model access policies）

Owner / Admin 在 **AI Gateway → Connections & Models → Access policies** 管理（其他角色看不到该页）；组织最多 **50** 条策略，增删改都会进审计日志。

- **Default 策略**：添加第一条 connection 时自动创建，对 **Everyone (default)** 放行所有有价格的模型（`*` + **Only allow models with a price**）。**Everyone (default)** 上最多一条策略；删掉它之后，没有匹配自定义策略的调用者将没有任何模型权限。
- **自定义策略与优先级**：每条自定义策略可指定最多 **100** 个组、用户或 gateway key。匹配中的自定义策略**取代** Everyone (default)；多条同时匹配时**取并集**。
- **模式语法**：匹配 `<connection>:<model>` 或 `route:<slug>`，不区分大小写，`*` 通配，前缀 `-` 排除；每条策略至少要有一条包含模式。

| 模式 | 放行范围 |
| --- | --- |
| `openai-prod:*` | `openai-prod` 连接提供的所有模型 |
| `route:*` / `route:coding` | 全部虚拟模型 / 指定的一个 |
| `*`, `-*opus*` | 所有连接的所有模型，但排除名字含 `opus` 的 |
| `openai-prod:o3*`, `anthropic-prod:claude-opus-*` | 两条连接上分别匹配的模型 |

模式按 connection 名字匹配。重命名 connection 会同步更新以完整名字开头的模式，但不会更新连接名部分带通配的模式（如 `open*:*`）。

- **Request options**（策略里可配）：**Allow fast mode** 关掉后，请求里出现 fast / priority 模式参数会被 `400 fast_mode_not_allowed` 拒绝；**Limit reasoning level** 限制推理力度，超过上限返回 `400 reasoning_level_not_allowed`。网关只检查**显式**参数，请求没写就原样放行。多条策略同时匹配时取最宽松的值。
- **Group policies**：把策略指派给组织组（适用于组成员的 user key）需要相应套餐——Hobby / Core 不可用，Pro 需要 Teams Add-on，Enterprise 与自托管可用。service account key 不绑定用户，组策略对它不生效，只能直接把策略指给该 key 或依赖 Everyone (default)。

### 7.4 按 key 再收紧一层

每个 gateway key 可以在创建时或 **Edit key** 里再限制模型子集（如 `openai-prod:*`、`route:*`、`-openrouter:*`）。key 的模式**只能收窄**策略已放行的范围，永远不会放行被策略禁止的模型；key 不写包含模式时（如只有 `-openrouter:*` 或完全没写）默认放行策略允许、且未被排除的全部模型。

### 7.5 高级连接设置

对 OpenAI、Anthropic、OpenRouter 连接，可在 **Show advanced settings** 里配置：

- **Custom base URL**：把请求发到提供同一 API 的另一个端点（区域数据驻留端点或内部 LLM 代理）。URL 以 API 版本结尾（如 `https://llm.example.com/v1`），Anthropic URL 缺 `/v1` 会自动补；不支持查询串、片段和 `{model}`。Cloud 上必须是 HTTPS 且不能指向私网地址；自托管默认也封私网地址，可用出站白名单放开。修改已保存连接的 base URL 需要重新录入 key。
- **Extra headers**：随每个请求附加额外 HTTP 头（如向你的代理认证）。不能设置携带供应商 key 或控制 HTTP 连接的头（`Authorization`、`x-api-key`、`Host`、`Connection`、`Content-Length`、`Transfer-Encoding`、`Accept-Encoding` 及 hop-by-hop / `Proxy-*` 等）；值加密存储、不再回显。

## 8. 虚拟模型：加权负载均衡与顺序回退

虚拟模型对外暴露一个模型 ID（`route:<slug>`），在内部跨模型、跨 connection、跨供应商做**步骤内加权分流**和**跨步骤顺序回退**。Owner / Admin 在 **AI Gateway → Connections & Models → Virtual models** 管理；其他有网关权限的成员可在 Models 页或 `/models` API 看到。

配置规则：

- slug 只能小写字母、数字和连字符，最长 64 字符；组织最多 **200** 个虚拟模型。
- 最多 **5** 个有序步骤；每步放 **1 到 5** 个目标模型（可来自任意 connection / 供应商）；一步有多个目标时分配整数权重，总和必须为 `100%`。
- 所有目标模型必须支持至少一种**共同的 API 格式**——网关不做格式转换。

**图 10-3：虚拟模型的加权分流与顺序回退**

```mermaid
flowchart TD
    REQ["请求 model = route:coding"]
    S1["第 1 步（会话内固定选择）"]
    S2["第 2 步（回退目标）"]
    MA["openai-prod:gpt-x"]
    MB["openai-eu:gpt-x"]
    MC["anthropic-prod:claude-x"]
    RESP["响应返回客户端<br/>记录实际服务的模型与尝试序号"]

    REQ --> S1
    S1 -->|"权重 70%"| MA
    S1 -->|"权重 30%"| MB
    S1 -->|"可重试失败：401/402/403/408/429/5xx/传输或超时错误"| S2
    S2 --> MC
    MA --> RESP
    MB --> RESP
    MC --> RESP
```

> 🖼️ 静态图：[PNG](diagrams/10-03-virtual-model-routing.png) ｜ [SVG](diagrams/10-03-virtual-model-routing.svg)



看这张图注意：同一**步**内失败不会改试该步的其他目标，而是直接进入下一步；只有被判定为"可重试"的失败才触发回退。

- **步骤内加权分流**：网关按权重挑一个目标。路由固定到 **session ID**——同一会话不会换模型，prompt caching 保持命中。
- **跨步骤顺序回退**：步骤按顺序执行。可重试失败包括 HTTP `401`、`402`、`403`、`408`、`429`、`5xx`，以及响应头到达前的上游传输或超时错误（请求 deadline 未到且客户端仍连接）。`400`、`404`、`422` 等**不可**重试的响应直接返回给客户端。
- **路由时跳过**：已禁用的连接、不支持当前 API 格式的目标、凭据交换失败的连接都会被跳过；一个可用目标都不剩则请求失败。
- **访问策略与预算**：虚拟模型同样受 model access policies 和 per-key 模式约束（可用 `route:<slug>`、`route:*`、`*` 与 `-route:*` 匹配）。计费按**实际服务响应的那个模型**计入预算；有预算或 "Only allow models with a price" 策略时，没定价的目标会被跳过。
- **追踪**：每次调用记录实际服务的目标（`langfuse.gateway.connection.*` 与上游模型），外加两个路由元数据键：`langfuse.gateway.virtual_model`（虚拟模型 ID）和 `langfuse.gateway.routing.attempt`（第几次尝试，从 1 开始）。回退前失败的尝试会以独立的 `ERROR` generation 记录在同一 trace ID 下（中间失败不重复记录完整输入，最终成功那条带完整输入）。

## 9. 预算（Budgets）

Budgets 是**美元支出上限**：达到上限后网关拒绝新请求，直到预算重置；已在途的请求仍会完成。管理入口在 **AI Gateway → Budgets**。

| 预算 | 限制对象 | 谁能设置 |
| --- | --- | --- |
| API key | 单个 gateway key | Admin / Owner，以及用户对自己名下的 key |
| User | 一个用户的全部 gateway key | Admin / Owner |
| Group total | 组内所有成员的合计网关消费 | Admin / Owner |
| Group member default | 组内没有自定义 user budget 的每个成员 | Admin / Owner |
| Default | 没有自己预算的每个 key 或用户 | Admin / Owner |
| Organization | 组织的全部网关消费 | Admin / Owner |

- 一个请求会**同时**计入它适用的所有预算：key 的预算、用户的生效预算、所有匹配的组 total、唯一的组织预算——任何一个先到顶，请求就被拒。
- **重置周期**：每日（00:00 UTC）、每周（周一）、每月（1 日）或不重置（默认）；从设置那一刻起开始计数。改金额保留已花费额度，改重置周期则重新开始计。
- **默认预算**：Admin / Owner 可以分别为 key（含 service account key）和用户各设一个默认值；每个 key / 用户各自对默认值计数，不是共享池。自定义预算覆盖默认；删掉自定义后恢复默认。
- **生效前提**：花费按模型价格计算，所以设了预算的 key 只能调用 Langfuse 有价格的模型（或供应商上报账单成本的模型）；没定价的模型会报 `400 spend_limit_unpriced_model`。

### 9.1 组预算与优先级

组预算（Group total / Group member default）的可用范围：Hobby / Core 不可用，Pro 需要 Teams Add-on，Enterprise 与自托管可用。

用户级预算的优先级：自定义 user budget → 生效的组 member default（多个组匹配时取最宽松的：循环周期高于 Never，周期相同时 30 天等价额度高的赢）→ 组织默认 user budget。**组预算对 service account key 不生效**。

### 9.2 邮件提醒与到达预算后的行为

每个预算可选 **85% / 95% / 100%** 三档邮件阈值（新建预算默认勾选 100%）；每个阈值每个重置周期只发一次邮件。自托管要发预算邮件需要先配置事务邮件（transactional emails）。

到达预算后，网关返回 `429` 与错误码 `spend_limit_exceeded`，消息里指明是哪个预算（例如 `This key's user has spent $12.00 of its $10.00 monthly budget.`）。要在下个计划重置前解除封锁，可以 **Reset budget**（立即清零当前周期花费，保留限额、周期与告警阈值）或调高限额。Admin / Owner 可重置除组织预算外的任何预算；用户可重置自己 key 的预算。重置操作进审计日志。

> ⚠️ 对继承了默认预算或组 member default 的用户 / key 执行 Reset，会按当前限额创建一条自定义预算——之后对默认值的修改不再作用于它。

### 9.3 被取消的请求也计费

是的。取消 / 中断的请求照样计入预算、出现在 trace 和分析里：非流式请求按供应商上报的完整成本计（客户端断开后供应商照常计费）；流式请求断开时网关停止上游流，若流在最终 usage 到达前结束，按已上报 token 加上基于已发送 / 已流出文本的估算计费。用了估算的 generation 会带元数据 `langfuse.gateway.usage.estimated = true`。估算只覆盖文本，媒体或服务端存储的上下文可能让账单高于网关数字。

## 10. Guardrails：block / redact / log

Guardrail 用模式规则、外部供应商或决策模型检查模型请求与响应，对 PII、密钥、prompt injection 等敏感内容执行 block / redact / log。Owner / Admin 在 **AI Gateway → Guardrails** 管理；其他有网关权限的成员有只读视图。组织最多 **20** 条 guardrail，增删改进审计日志。

### 10.1 三种动作

**图 10-4：guardrail 的 block / redact / log**

```mermaid
flowchart TD
    REQ["请求（或缓冲后的响应）"]
    CHK{"命中 guardrail？"}
    PASS["原样放行"]
    BLK["拒绝：400 guardrail_blocked<br/>请求不再到达供应商<br/>generation level = ERROR"]
    RED["命中文本替换为 Replacement label<br/>（默认 REDACTED）后继续"]
    LOG["原样放行并记录命中<br/>generation level = WARNING"]

    REQ --> CHK
    CHK -->|"未命中"| PASS
    CHK -->|"Block"| BLK
    CHK -->|"Redact"| RED
    CHK -->|"Log"| LOG
    PASS --> FWD["继续转发 / 返回"]
    RED --> FWD
```

> 🖼️ 静态图：[PNG](diagrams/10-04-guardrail-actions.png) ｜ [SVG](diagrams/10-04-guardrail-actions.svg)



多条 guardrail 同时适用时**全都会评估**，但 **Block 优先于 Redact 和 Log**。执行型 guardrail（Block、Redact、Bedrock Enforce）在载荷不可读或超出扫描 / 缓冲上限时**fail closed**（宁可拒绝也不放行未检查的流量）。

> 💡 `FULL` 摄取模式下，redact 发生在 trace 采集**之前**，所以被清洗的 PII / 密钥不会存进 Langfuse；被 block 的响应在 `FULL` 里省略输出，但仍记录上游 token 用量并计入预算。

### 10.2 评估范围（Runs on）

| 范围 | 检查的文本 |
| --- | --- |
| Last turn（默认） | 最近一轮用户输入及其后的工具输出（首轮含 system prompt） |
| Entire input | 请求中所有消息与 system prompt，含历史对话 |
| Output | 返回客户端之前的供应商响应 |
| Last turn & output | 最近一轮输入加供应商响应 |
| Entire input & output | 全部输入加供应商响应 |

**Block** 在输入侧只需要 **Last turn**：每一轮在到达供应商前都会被检查，被拦下的内容根本发不出去，历史轮次早已通过检查——扫全历史反而会永久锁死既有会话。**Redact** 规则则应该用 **Entire input**（或 Entire input & output），否则历史轮次会以未脱敏状态重发给供应商。

### 10.3 内置规则

| Guardrail | 匹配内容 |
| --- | --- |
| PII | 邮箱、美国 SSN / ITIN、英国 NINO、欧盟 VAT 与德国税号、电话号码、卡号、IBAN、IP |
| Secrets and API keys | 供应商 API key、token、数据库连接 URL、JWT、PEM 私钥，外加最多 20 个自定义前缀 |
| Prompt injection (heuristic) | 指令覆盖、system prompt 提取、越狱短语、隐藏 Unicode（默认动作为 **Log**） |
| Keyword list | 最多 500 个 ASCII 词或短语（每行一个、每个最长 100 字符），全词匹配、不分大小写 |
| Custom regex | 自定义 Rust 正则（ASCII 模式，最长 500 字符） |

> ⚠️ Prompt injection (heuristic) 匹配的是常见注入短语而不是新型攻击，也可能误报正常的安全类文本；因此它默认 **Log**，先观察命中再决定是否升级为 Block。

### 10.4 外部供应商

在 **AI Gateway → Guardrails → Add guardrail → Integrations** 接入。执行型外部 guardrail 在供应商出错、限流或超时（默认 3 秒）时 fail closed，返回 `429` 或 `503`：

| 集成 | 动作 | 区域 / 连接 |
| --- | --- | --- |
| Amazon Bedrock Guardrails | Enforce、Log | 任意 AWS 区域；可用 Bedrock API key 或 IAM role（需 `bedrock:ApplyGuardrail` 权限） |
| OpenAI Moderation | Block、Log | US（`api.openai.com`，默认）、EU（`eu.api.openai.com`，需 EU 数据驻留项目的 key）；只扫文本 |
| Lakera Guard | Block、Log | EU / US / 新加坡三个处理区域；项目须为 Enforce 模式（Detect 模式永远返回 `flagged: false`） |
| Decision model | Block、Log | 复用已启用的 OpenAI 或 Vercel AI Gateway connection，无需单独 key |

**Decision model** 用决策模型评估最多 20 个是非题，每题可设概率阈值，任一题达到阈值即触发 Block 或 Log；保存前可在对话框的测试面板用样例 prompt 验证每题的概率。请求超过 1 MiB，或其连接 / 模型后来被禁用或删除时，Block 规则 fail closed。

### 10.5 生效对象与监控

- **Applies to** 可以选组织里**所有人**，或最多 100 个组 / 用户 / gateway key 的组合。组目标与组策略套餐要求相同（Pro 需 Teams Add-on；service account key 不适用组目标）。无网关管理权的成员在只读视图里看到被指派的组名打码为 `Group`。
- **请求** guardrail 跑在所有模型调用 POST 端点上；**响应** guardrail 只跑在 `/openai/v1/responses`、`/openai/v1/chat/completions`、`/anthropic/v1/messages` 的成功（2xx）JSON 与 SSE 响应上，检查助手文本、拒答、thinking / reasoning 块和工具调用参数。Decisions、Embeddings、Responses compaction 和 `count_tokens` 不跑响应 guardrail。
- **Flagged requests** 图表按时间画命中；点某条 guardrail 的 **Flagged 7d** 计数会在 ingestion project 打开命中的 trace（需要 `USAGE` 或 `FULL` 模式）。
- 命中后放行的 generation 记 level `WARNING`（Redact / Log），被 block 的记 level `ERROR`；元数据键：`langfuse.gateway.guardrails.outcome`（整个交换中最高严重级别的动作）与 `langfuse.gateway.guardrails.<id>`（单条 guardrail 的动作）。

### 10.6 大小限制与两个 fail-closed 特例

- 内置正则 guardrail 每个范围默认最多扫 1 MiB 提取文本（自托管可用 `LANGFUSE_AI_GATEWAY_GUARDRAIL_MAX_SCAN_BYTES` 调整）；响应 guardrail 缓冲上限 JSON 8 MiB、流式 SSE 32 MiB。超限时执行型 guardrail fail closed（请求侧 `413 guardrail_input_too_large`，响应侧 `502 guardrail_response_too_large`）；仅 Log 的 guardrail 记录命中并放行。
- **Redact 改不了就 block**：Anthropic 签名的 thinking 块被修改会使签名失效，JSON 工具参数里替换可能产生非法 JSON——这两种情况下 Redact（及 Bedrock Enforce）以 `400 guardrail_blocked` fail closed；Log 不受影响。

## 11. 追踪：网关记录了什么，如何与 SDK trace 串联

网关记录它路由的每一次模型调用。Chat、Responses、Decisions、Messages 调用记录为 **generation**；Embeddings（`POST /openai/v1/embeddings`）记录为 **embedding** 类型的 observation，其成本同样计入预算。网关 trace 就是普通 Langfuse trace，可以像 SDK trace 一样过滤、评估、画图（成本与 token 字段见[《04 · Tracing：属性、会话与成本》](04-tracing-属性会话与成本.md)）。

### 11.1 各摄取模式下记录的字段

`FULL` 与 `USAGE` 模式都会记录：

- 模型（供应商返回带日期的响应模型时以那个为准），匹配 Langfuse 模型价格；标量模型参数如 `temperature`（`FULL` 另记录 `response_format` 等结构化选项）
- token 用量（含缓存与 reasoning token）、成本、延迟、首 token 时间
- 失败调用记 level `ERROR`（带供应商状态与消息）；客户端取消记 `WARNING`
- session：按各编码智能体自己的 session ID 自动归组
- trace user（取决于 key 类型，见 11.3）
- gateway key 及其 key metadata、provider connection，元数据键空间为 `langfuse.gateway.api_key.*` 与 `langfuse.gateway.connection.*`（虚拟模型另有 `langfuse.gateway.virtual_model` 和 `langfuse.gateway.routing.attempt`）

`FULL` 额外记录完整输入（system prompt、工具定义、消息、工具调用与结果）和流式输出（文本、reasoning / thinking、带解析参数的工具调用）。Embeddings observation 在 `FULL` 下存请求输入（被 embed 的文本）、模型、token 与成本，输出是向量个数和维度（**不存**向量本身）；`USAGE` 下只存模型、用量、成本。

`FULL` 的价值在于能对真实流量做质量改进：跑 LLM-as-a-Judge 评估、进 annotation queue 人工复核、把真实 prompt 收进 dataset（分别见[《07 · 评估体系》](07-evaluation-评估体系.md)与[《08 · 数据集与实验》](08-experiments-数据集与实验.md)）。

### 11.2 用请求头补充 trace 上下文

任何客户端都可以带这些可选请求头，`FULL` 与 `USAGE` 模式下都生效：

| 请求头 | 格式 | 作用 |
| --- | --- | --- |
| `langfuse-user-id` | 字符串 | trace 的 user。仅对 service account key 生效；user key 恒记 key 所有者 |
| `langfuse-session-id` | 字符串 | 覆盖智能体自己的 session |
| `langfuse-environment` | 字符串 | trace 的 environment；非法值回退为 `default` |
| `langfuse-tags` | 逗号分隔 | tags（自动去空格、去重） |
| `langfuse-metadata` | 逗号分隔的 `key:value` | 顶层 metadata（在第一个冒号处切分，值保持字符串；字面逗号要写成 `%2C`） |
| `langfuse-trace-name` | 字符串 | 覆盖默认 trace 名（智能体名） |

示例：

```text
langfuse-user-id: jane@example.com
langfuse-environment: ci
langfuse-tags: claude-code,platform-team
langfuse-metadata: repo:langfuse-docs,branch:main
```

使用规则：

- **不要在配置文件里写死静态的 `langfuse-session-id` 或 `langfuse-trace-name`**——前者会把你会话全并成一条，后者会给所有 trace 改名。要从每次运行的环境变量取值，且只在确实想要该效果（脚本 / CI）时设置。
- 显式请求头优先于网关从智能体推断的值；空值忽略。
- `langfuse-environment` 须符合 environment 格式：小写字母、数字、`-`、`_`，最长 40 字符，不能以 `langfuse` 开头；其他值一律记为 `default`，请求本身仍成功。
- 头值会做百分号解码：字面 `%` 写成 `%25`，tag / metadata 值里的逗号写成 `%2C`。
- 非法值被丢弃，不影响请求。
- 所有上下文头（含 `traceparent`、`baggage`）合计超过 **8 KiB** 时全部被忽略；每个值上限 **1 KiB**。metadata 和 tags 保持精简。

对受支持的编码智能体，网关还会从其自有头和请求体推断上下文：session ID 带智能体名前缀（如 `claude-code:<session uuid>`）成为 Langfuse session；原始智能体 ID 保存在 metadata 的 `agent.*` 键下（`agent.name`、`agent.session_id`、`agent.id`、`agent.parent_session_id` 等）；供应商的 request ID 存在 `langfuse.gateway.upstream.request.id`，可按它过滤定位单次调用。

### 11.3 Trace user 的取值规则

| key 类型 | trace user ID |
| --- | --- |
| User key | 恒为所有者邮箱（邮箱未知时为其 Langfuse user ID）。客户端无法覆盖——user key 发出的 trace 永远能对到人 |
| Service account key | 客户端 `langfuse-user-id` 头（或 baggage），便于透传最终用户；没有时用 key 名；若调用发生在你自己的 trace 内，沿用你 span 上的 user |

每个 generation 还记录 user 相关元数据：`langfuse.gateway.user_id_source`（`api_key_owner` / `client` / `api_key_name`）、`langfuse.gateway.api_key.id`、`langfuse.gateway.api_key.name`、`langfuse.gateway.api_key.owner.user_id` 与 `...owner.name`（仅 user key）。

> ⚠️ user key 在其所有者失去网关访问时立即失效（离开组织、角色改为 Viewer、删除账号）。共享服务请用 service account key。

### 11.4 与 SDK trace 串联（W3C Trace Context）

如果你的客户端本身在做 tracing（Langfuse SDK 或 OpenTelemetry），把当前 span 的 **`traceparent`** 头随请求发出，网关就会把 generation 记进**你的** trace（沿用其 trace ID，generation 嵌在调用 span 之下；`tracestate` 保留）。网关同时读 **`baggage`** 头里与 Langfuse SDK 相同的键：

| Baggage 键 | 等价请求头 |
| --- | --- |
| `langfuse_user_id` | `langfuse-user-id` |
| `langfuse_session_id` | `langfuse-session-id` |
| `langfuse_trace_name` | `langfuse-trace-name` |
| `langfuse_environment` | `langfuse-environment` |
| `langfuse_tags` | `langfuse-tags` |
| `langfuse_metadata_<key>` | `langfuse-metadata` |

两者同时存在时 `langfuse-*` 请求头优先。user key 同样忽略 `langfuse_user_id`。

> ⚠️ 不要同时对同一调用用 provider SDK 集成（如 Langfuse OpenAI 集成）埋点——集成记一次、网关记一次，重复记录。

Claude Code 的 **turn grouping（beta）** 就是靠 `traceparent` 实现的：Claude Code 为每个用户 prompt 发一个 `claude_code.interaction` span 作 trace ID，网关采纳它，一次 prompt 的所有模型调用（含 subagent 和重试）落进同一条 trace。需要同时设置 `CLAUDE_CODE_ENABLE_TELEMETRY`、`CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`、`CLAUDE_CODE_PROPAGATE_TRACEPARENT` 和一个真实的 `OTEL_TRACES_EXPORTER`（不能是 `none`），且 OTLP 导出**不要**指向 Langfuse（否则每次调用会出现第二个 generation）。

### 11.5 失败调用的记录

供应商返回的失败（如 404 模型不存在）照样记录为 `ERROR` generation；虚拟模型回退路径上每次失败尝试各有自己的 `ERROR` generation。未提交 usage / cost 的失败调用，Langfuse 让 usage 与成本留空，而不根据文本估算。

### 11.6 网关的响应头

| 响应头 | 出现时机 | 值 |
| --- | --- | --- |
| `langfuse-request-id` | 每个响应（含鉴权失败、网关错误、流的首个头部） | 网关请求 ID（UUIDv7） |
| `langfuse-trace-id` | 产生 trace 的调用 | trace ID（在 `traceparent` 与 turn grouping 之后确定） |
| `langfuse-observation-id` | 产生 trace 的调用 | observation ID |
| `langfuse-organization-id` | gateway key 解析后 | 组织 ID |
| `langfuse-project-id` | key 解析后且已设 ingestion project | 项目 ID |
| `langfuse-provider` | 网关已调用供应商后 | 供应商，如 `openai`、`bedrock`、`openrouter` |
| `langfuse-provider-connection-id` | 网关已调用供应商后 | 服务本次调用的 connection ID |

补充规则：你自己的 `x-request-id` 不会覆盖网关请求 ID，它单独存为 `langfuse.gateway.client.request.id` 且不转发给供应商；供应商自己的请求 ID 头（OpenAI `x-request-id`、Anthropic `request-id`）原样透传；网关错误体在各自原生错误格式里带顶层 `request_id` 字段；网关请求 ID 也存在 generation 元数据 `langfuse.gateway.request.id` 里。报问题时附上 `langfuse-request-id`。

## 12. 分析（Analytics）

**AI Gateway → Overview** 的分析页展示组织在网关上的花费与使用者：

- **Owner / Admin** 看全组织用量，带 **User** 过滤器和按用户的成本 / 请求数；选中用户后 **Gateway key** 过滤器收窄为这些人的 key（不含 service account key）。
- **AI Gateway 角色**只看到用自己 key 发出的请求。

要点：

- 图表只统计网关记录在 ingestion project 里的 generation（含被取消 / 中断的请求），且只算用 gateway key 发出的调用；发到同一项目的 SDK trace 不影响网关分析数字。
- `USAGE` 模式足以支撑分析；自托管 `NONE` 模式下该页显示 "Gateway requests are not recorded" 而非图表。
- 网关 trace 是普通 trace，Admin / Owner 可在 ingestion project 里自建自定义仪表盘：用元数据键 `langfuse.gateway.api_key.id` 把图表限定为网关流量；配合 key metadata（如 `team`、`cost_center`）按 `langfuse.gateway.api_key.metadata.<key>` 过滤，就能按团队 / 成本中心出图。
- 也可以在 ingestion project 里对成本或请求数建 **alerts**，按用户、模型、gateway key 或 key metadata 过滤。注意 alerts 只通知、**不拦流量**；要硬拦，用预算。

## 13. REST API 参考

网关可以直接用 HTTP 调用（没有 SDK 的语言、脚本均可）。请求 / 响应体就是供应商自己的格式，参数与字段看供应商文档；本节只列网关特有的部分。

- **Base URL**（EU）：OpenAI 路由 `https://gateway.cloud.langfuse.com/openai/v1`；Anthropic 路由 `https://gateway.cloud.langfuse.com/anthropic/v1`。其他区域替换主机（见第 3 节主机表）。
- **鉴权**：每个端点都要 gateway key。OpenAI 路由用 `Authorization: Bearer <gateway key>`；Anthropic 路由用 `x-api-key: <gateway key>` 或 Bearer token，两者都发时值必须相同。

| 端点 | 对应供应商 API |
| --- | --- |
| `GET /openai/v1/models` | List models |
| `GET /anthropic/v1/models` | List models |
| `POST /openai/v1/responses` | Create a response |
| `POST /openai/v1/responses/compact` | Compact a response |
| `POST /openai/v1/chat/completions` | Create a chat completion |
| `POST /openai/v1/decisions` | Create a decision |
| `POST /openai/v1/embeddings` | Create embeddings |
| `POST /anthropic/v1/messages` | Create a message |
| `POST /anthropic/v1/messages/count_tokens` | Count tokens |

models 端点返回你的 key 可调用的模型，ID 形如 `<connection>:<model>`，虚拟模型为 `route:<slug>`。

限制与注意事项：

- 其他路径一律 `404`，包括 websockets 和 realtime API。
- 请求体必须未压缩：`Content-Encoding` 不是 `identity` 时返回 `415`。
- 流式 Chat Completions：网关会设置 `stream_options.include_usage`，因此每个调用都有 token 用量与成本。你的客户端会在 `data: [DONE]` 前收到一个 **`choices` 为空数组**、带 `usage` 对象的最终 chunk——每 chunk 都读 `chunk.choices[0]` 的代码要加保护。

## 14. 自托管网关（简述）

自托管 Langfuse 的网关是一个**独立的无状态容器**（镜像 `langfuse/ai-gateway`），没有 Postgres、ClickHouse、S3 凭据；它只与三样东西通信——Langfuse Web（解析 key、上传 generation）、模型供应商（转发请求）、以及使用预算时可选的 Redis。本节只给决策所需的最小集，部署步骤、Helm / Terraform / Docker Compose 细节见[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)。

- **版本要求**：Web 与网关镜像都需 **Langfuse v4.75.0 或更高**，且两者版本一致；Helm chart 需 2.2.0 之后（Terraform 模块与预算的 Redis 自动接线需 2.3.0+），或使用官方 Docker Compose 配置。
- **v4 数据模型是硬前提**：`LANGFUSE_MIGRATION_V4_WRITE_MODE=legacy` 期间网关不可用（网关 generation 只写 v4 表）；`events_only`（默认）与 `dual` 均可。
- **配置骨架**：网关容器需要 `LANGFUSE_AI_GATEWAY_WEB_URL`（Web 的内网地址）与 `LANGFUSE_AI_GATEWAY_SERVICE_KEY`（与 Web 一致的共享密钥）；Web 容器需要同一 service key 和 `LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY`（ES256，签发上传 token）。供应商 API key 用 Web 的 `ENCRYPTION_KEY` 加密存储，换 key 后需重新录入。
- **NONE 摄取模式仅自托管可用**：只发 key、完全不留 trace。预算功能在自托管需要给网关配 Redis（`LANGFUSE_AI_GATEWAY_REDIS_URL`，Redis 7+，`maxmemory-policy noeviction`）——没配 Redis 时，带预算的 key 请求直接返回 `503`。
- **运维要点**：网关经 `/health` 与 `/ready` 做健康检查（都在监听端口上，免鉴权）；请求上限默认 16 MiB 请求体、单请求 600 秒、120 秒无进展；反向代理需关闭响应缓冲、超时设置高于 120 秒。设置 `OTEL_EXPORTER_OTLP_ENDPOINT` 可把网关自身的运行指标（如 `gateway.memory.reserved.peak`、`gateway.admission.rejected`）导给你的 OTel collector。
- **安全**：网关到 Web 的响应里含组织供应商凭据，必须走内网或加密（否则要 `LANGFUSE_AI_GATEWAY_ALLOW_HTTP_WEB_URL=true`，仅限私网）；对外必须 HTTPS，由 Ingress / 负载均衡终结 TLS；出站 URL 白名单变量在 Web 与网关上要设成一样的值。

## 15. 计费

- **Langfuse 侧**：网关记录的每个 generation 都算一个 **billable unit**（计费单位），与任何其他 observation 一样。计费单位公式：`Units = Traces + Observations + Scores + Facet results`。官方文档未说明网关有单独的订阅费或按调用收费——网关成本按记录的 generation 计入常规 billable units。
- **模型侧**：网关用**你自己的** provider API key 调用供应商，模型用量由供应商直接记到你的供应商账户。也就是说模型花费走供应商账单，Langfuse 只按记录量计费，并在界面里展示按供应商价格的估算成本。

## 16. 已知限制

官方已知限制页列出的条目（截至 2026-12-13），依赖网关 trace 做审计或成本报告前先核对：

- **输入超 5 MiB 不记录**：请求体超过 5 MiB 时 generation 没有输入，元数据 `langfuse.gateway.request.input_omitted` 标注原因（`size_limit`，限额在 `langfuse.gateway.request.input_limit_bytes`）；输出、用量、成本、session 仍记录。很长的 Codex / Claude Code 会话容易触发。
- **输出超 1 MiB 部分记录**：响应仍完整送达客户端，但记录的输出被截断并标记不完整。
- **两个已知成本 bug（修复中）**：OpenAI `cache_write_tokens` 按 0 美元计价；Anthropic 1 小时缓存写入按 5 分钟档计价，偏低 37.5%。
- **默认一次模型调用一条 trace**：Claude Code、OpenCode、Pi 都是这样，只有 Codex 原生把一轮并成一条 trace。其余可用 Sessions 视图或各自的 turn grouping。
- **名字较泛**：generation 按 API 格式命名（`anthropic.messages`、`openai.responses`），trace 名默认是智能体名。
- **重复元数据**：`attributes.user.id`、`attributes.session.id`、`attributes.langfuse.trace.*` 会与规范字段并存。
- **OpenCode**：标题生成调用与 agent 步骤无法区分；subagent 会得到独立 session。
- **硬限额**：请求体 16 MiB、单次调用 600 秒、120 秒无进展；Cloud 上另有按组织的每分钟限流。自托管可改请求限额且无限流。
- **无响应缓存；直连调用不自动重试**：要负载均衡与回退用虚拟模型。
- **不支持 websockets 与 realtime API**；TypeSafe 的 System One API 也不支持（OpenAI Decisions 请求是支持的）。
- **未充分测试**：Anthropic 服务端工具（web search / fetch）与 Codex 交互式 `/compact`。

**Langfuse Cloud 每分钟限流**（按组织，跨所有 key 与项目；超限返回 `429` 带 `Retry-After`，错误信息注明来自 Langfuse）：

| 套餐 | 每分钟请求数 | 每分钟请求体总量 |
| --- | --- | --- |
| Hobby | 100 | 64 MiB |
| Core | 500 | 256 MiB |
| Pro / Team / Enterprise | 10,000 | 5 GiB |

## 17. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
| --- | --- | --- | --- |
| 1 | 服务账号场景（CI、共享服务）用 service account key，个人场景用 user key | user key 随人失效，service account key 不受组织成员变动影响 | docs/gateway/features/api-keys |
| 2 | 给每个 key 加 key metadata（team、cost_center 等） | 元数据落在 `langfuse.gateway.api_key.metadata.<key>`，可按团队 / 成本中心过滤成本与用量 | docs/gateway/features/api-keys |
| 3 | 不确定要不要存 prompt 时先用 `USAGE` 模式 | 默认即合规友好：有成本与审计，prompt 不落库；需要调试再切 `FULL` | docs/gateway/features/tracing |
| 4 | 用模型访问策略集中审批模型，保留带 "Only allow models with a price" 的 Default 策略 | 防止昂贵或未评估模型混入，且保证预算可计算 | docs/gateway/features/models |
| 5 | 需要跨供应商可用性时用虚拟模型，而不是把多个 key 发给客户端 | 步骤内加权 + 跨步骤回退都发生在网关内；直连调用不会自动重试 | docs/gateway/features/virtual-models |
| 6 | 预算按 key / 用户 / 组 / 组织分层设置，并启用 85% / 95% 邮件阈值 | 任一预算先到顶即拦截；邮件阈值提供提前量 | docs/gateway/features/budgets |
| 7 | guardrail 先以 Log 观察命中，再升级为 Block；Redact 规则选 Entire input 范围 | 避免误伤合法流量；保证历史轮次也以脱敏形式重发 | docs/gateway/features/guardrails |
| 8 | 应用侧步骤用 SDK 埋点，模型调用走网关，用 `traceparent` 串联 | 网关只见模型调用；串联后 generation 落在你的 trace 里，全链路完整 | docs/gateway/features/tracing#trace-context |
| 9 | 不要对同一调用同时用网关和 provider SDK 集成埋点 | 会双重记录 | faq/all/ai-gateway-with-sdk |
| 10 | 客户端透传最终用户身份：service account key + `langfuse-user-id` 头 | user key 恒记 key 所有者；只有 service account key 尊重该头 | docs/gateway/features/api-keys#trace-user |
| 11 | session / trace name 头按运行注入，绝不写死在配置里 | 静态值会把所有会话合并、给所有 trace 改名 | docs/gateway/features/tracing#rules |
| 12 | 为长会话监控输入体积（5 MiB 输入截断）与 Cloud 限流 | 超限只影响记录完整性或触发 429，请求本身可能成功 | faq/all/ai-gateway-known-limitations |
| 13 | 流式 Chat Completions 代码跳过 `choices` 为空的 usage chunk | 网关强制请求 usage，最后一个 chunk 无 choices，不防护会崩 | docs/gateway/features/rest-api#streaming-usage |
| 14 | 自托管时网关与 Web 保持同版本、预留 Redis（用预算时）、代理超时 > 120 秒 | 版本不一致或配置缺失会导致网关不可用或预算返回 503 | self-hosting/configuration/ai-gateway |

## 18. 常见坑与排错

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| `401 Invalid gateway credential` | key 缺失、未知、过期或已禁用 | 确认运行智能体的 shell 里导出了 `LANGFUSE_GATEWAY_KEY`，key 仍处于启用状态 |
| OpenAI 路由 401，只发了 `x-api-key` | OpenAI 路由只认 `Authorization: Bearer` | 改发 Bearer；`x-api-key` 只用于 Anthropic 路由 |
| `401 Conflicting gateway credentials in the Authorization and x-api-key headers` | 两个头都发了且值不同；典型是 Claude Code 残留 `ANTHROPIC_API_KEY` | `unset ANTHROPIC_API_KEY`，或让两个头同值 |
| `403 Gateway access forbidden` | key 所有者已不能调网关（如角色改为 Viewer），或组织没设 ingestion project | 查所有者组织角色与 Overview 里的项目设置；角色变更最长 60 秒生效 |
| `403 model_not_allowed` | 访问策略不含该模型（含要求有价格但没定价），或 key 的模式排除了它 | 从 `/models` 选模型；让管理员改策略 / 补价格，或 **Edit key** 改模式 |
| `404 No eligible provider connection` | 没有启用的 connection 支持该 API 格式，或模型 ID 前缀不是连接名 | 在 Connections 页补连接，或改用 `/models` 里的 ID |
| `404` 空响应体、每次都这样 | 路径写错（如 Claude Code 用了带 `/v1` 的地址） | Claude Code / Pi 用 `…/anthropic`，OpenCode 用 `…/anthropic/v1`，OpenAI 系全用 `…/openai/v1` |
| `400 Invalid gateway model` | 模型 ID 无连接前缀且不以 `gpt-`、`codex-`、`claude-`、`ft:` 开头 | 用 `/models` 返回的 `<connection>:<model>` 形式 |
| `400 spend_limit_unpriced_model` | key 设了预算，模型没有价格 | 在 Langfuse 里给模型加价格，或换有价格的模型 |
| `400 guardrail_blocked` | 请求 / 响应命中 guardrail，或 Redact 无法安全改写签名 thinking / JSON 工具参数 | 移除命中内容；把 Block 降为 Redact / Log，或改规则 |
| `413 Request body exceeds gateway limit` | 请求体超 16 MiB（长上下文 / 大截图） | 压缩会话或开新会话 |
| `415 Unsupported request Content-Encoding` | 请求体被压缩 | 关闭客户端的请求压缩 |
| `429 Langfuse AI Gateway rate limit exceeded` | 组织触达 Cloud 每分钟请求数或请求体量限额 | 等 `Retry-After`；经常触达就升套餐 |
| `429 spend_limit_exceeded` | key / 用户 / 组织预算到顶 | 等重置、Reset budget，或让管理员调额 |
| `502 Upstream request failed` | 网关连不上供应商或连接中途失败 | 重试；调用已记为 `ERROR`；持续复现带请求 ID 报告 |
| `504 Upstream deadline exceeded` 或流中途停 | 触达 600 秒总限或 120 秒无进展 | 拆分超长生成（已知限制） |
| 客户端在流式 Chat Completions 最后一个 chunk 崩溃 | 最后一个 usage chunk 的 `choices` 是空数组 | 跳过没有 `choices` 的 chunk |
| 环境头设了但 trace 落在 `default` | 值不符合 environment 格式 | 用小写字母 / 数字 / `-` / `_`，≤40 字符，不以 `langfuse` 开头 |
| 所有 session 被合并成一条 | 配置里写死了静态 `langfuse-session-id` | 移除，或改为按运行注入环境变量 |
| 每次失败 prompt 出现两条 `ERROR` generation | Claude Code 失败后会以非流式重试一次 | 预期行为（对应两次真实调用），无需处理 |
| AI Gateway 页面（Connections & Models、Gateway keys 等）打不开 | 组织还没完成设置向导；或自托管处于 `NONE` 模式无分析数据 | Admin 在 **AI Gateway → Overview** 完成设置；要分析就切到 `USAGE` / `FULL` 并选项目 |
| 自托管：`/ready` 返回 200 但所有请求失败 | 网关连不上 Web，或两侧 service key 不一致 | 查网关日志中对 Web 的调用；换 key 走轮换流程 |

## 参考来源

- [Langfuse AI Gateway overview](https://langfuse.com/docs/gateway/overview)
- [Core concepts](https://langfuse.com/docs/gateway/concepts)
- [Set up Gateway as an admin](https://langfuse.com/docs/gateway/get-started/admin-setup)
- [Send your first request](https://langfuse.com/docs/gateway/get-started/first-request)
- [Models and providers](https://langfuse.com/docs/gateway/features/models)
- [Virtual models](https://langfuse.com/docs/gateway/features/virtual-models)
- [Authentication (Gateway API keys)](https://langfuse.com/docs/gateway/features/api-keys)
- [Budgets](https://langfuse.com/docs/gateway/features/budgets)
- [Guardrails](https://langfuse.com/docs/gateway/features/guardrails)
- [Tracing (AI Gateway)](https://langfuse.com/docs/gateway/features/tracing)
- [Analytics (AI Gateway)](https://langfuse.com/docs/gateway/features/analytics)
- [REST API (AI Gateway)](https://langfuse.com/docs/gateway/features/rest-api)
- [Troubleshooting and FAQ (AI Gateway)](https://langfuse.com/docs/gateway/troubleshooting-and-faq)
- [How do I troubleshoot AI Gateway errors?](https://langfuse.com/faq/all/ai-gateway-error-codes)
- [What are the known limitations of the AI Gateway?](https://langfuse.com/faq/all/ai-gateway-known-limitations)
- [How is gateway usage billed?](https://langfuse.com/faq/all/ai-gateway-pricing)
- [Which provider API keys are used?](https://langfuse.com/faq/all/ai-gateway-provider-credentials)
- [Does the gateway change my requests?](https://langfuse.com/faq/all/ai-gateway-request-changes)
- [Can I use the gateway together with the Langfuse SDK?](https://langfuse.com/faq/all/ai-gateway-with-sdk)
- [Can I use the gateway in USAGE mode and still set users and tags?](https://langfuse.com/faq/all/ai-gateway-usage-mode-headers)
- [Can I self-host the gateway?](https://langfuse.com/faq/all/ai-gateway-self-hosting)
- [Why can't I open AI Gateway pages like Connections & Models or Gateway keys?](https://langfuse.com/faq/all/ai-gateway-pages-missing)
- [OpenAI SDK with the Langfuse AI Gateway](https://langfuse.com/integrations/model-providers/openai-gateway)
- [Anthropic SDK with the Langfuse AI Gateway](https://langfuse.com/integrations/model-providers/anthropic-gateway)
- [Vercel AI SDK with the Langfuse AI Gateway](https://langfuse.com/integrations/frameworks/vercel-ai-sdk-gateway)
- [Claude Desktop and Claude Code with the Langfuse AI Gateway](https://langfuse.com/integrations/developer-tools/claude-code-gateway)
- [AI Gateway (self-hosted)](https://langfuse.com/self-hosting/configuration/ai-gateway)
- [Billable Units](https://langfuse.com/docs/administration/billable-units)
- [Langfuse v4](https://langfuse.com/docs/v4)
