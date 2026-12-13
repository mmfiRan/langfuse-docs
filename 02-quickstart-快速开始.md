# 02 · 快速开始

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[01 · 概述与核心概念](01-overview-概述与核心概念.md) ｜ **下一章**：[03 · Tracing 埋点指南](03-tracing-埋点指南.md)

## 本章导读

1. 先选一条上手路径
2. 路径 A：langfuse-lite——本机跑通，不需要账号
3. 路径 B：Langfuse Cloud
4. 路径 C：自托管（Docker Compose）
5. 发出第一条 trace：按你已有的技术栈选一种
6. 在界面上找到你的 trace
7. 让编码智能体替你接入
8. 收不到 trace 时的排查顺序
9. 下一步做什么
10. 最佳实践清单
11. 常见坑与排错

---

## 1. 先选一条上手路径

三种运行形态下**埋点代码完全相同**，只有三个环境变量的取值不同。所以先选一条最省事的路径把数据跑通，之后再换环境只是改三行配置。

**图 2-1：上手路径决策树**

```mermaid
flowchart TD
    START["想开始使用 Langfuse"] --> Q1{"只是在本机试验，<br/>或让编码智能体自测？"}
    Q1 -->|"是"| LITE["路径 A：langfuse-lite<br/>一条命令，不需要账号和 Docker"]
    Q1 -->|"否"| Q2{"数据必须留在<br/>自己的基础设施里？"}
    Q2 -->|"否"| CLOUD["路径 B：Langfuse Cloud<br/>免费档起步，无需运维"]
    Q2 -->|"是"| SELF["路径 C：自托管<br/>Docker Compose 或 Kubernetes Helm"]
    LITE --> ENV["设置三个环境变量<br/>BASE_URL、PUBLIC_KEY、SECRET_KEY"]
    CLOUD --> ENV
    SELF --> ENV
    ENV --> TRACE["发出第一条 trace"]
    TRACE --> UI["在界面上确认 trace"]
```

> 🖼️ 静态图：[PNG](diagrams/02-01-setup-path-decision.png) ｜ [SVG](diagrams/02-01-setup-path-decision.svg)



| 你的情况 | 建议路径 | 你要准备的 |
|---|---|---|
| 只想在本机快速试一下，或者让编码智能体在沙箱里自测埋点 | A · langfuse-lite | Node.js 22.13+，或 Python 的 `uvx` |
| 要尽快把项目接起来，不想运维任何基础设施 | B · Langfuse Cloud | 一个账号（免费档不需要信用卡） |
| 数据不能出内网，或有合规要求 | C · 自托管 | 一台机器加 Docker，或一个 Kubernetes 集群 |

无论选哪条路，最后都是往应用里设置这三个环境变量：

```bash
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="<your-project-id>"
LANGFUSE_BASE_URL="https://cloud.langfuse.com"
```

`LANGFUSE_PUBLIC_KEY` 就是项目 ID；`LANGFUSE_BASE_URL` 指向你使用的 Langfuse 实例。SDK **读的是环境变量而不是 `.env` 文件本身**，所以要么把变量导出到 shell（`set -a; . ./.env; set +a`），要么用运行器自带的加载选项（如 `npx tsx --env-file=.env index.ts`）。

## 2. 路径 A：langfuse-lite——本机跑通，不需要账号

[langfuse-lite](https://github.com/langfuse/langfuse-lite) 是 Langfuse 的本地模拟器，面向开发和编码智能体沙箱：单进程、一个 SQLite 文件，不需要账号、Docker 或数据库。官方 SDK 和任何 OpenTelemetry exporter 都可以不改代码直接对它使用。

> ⚠️ langfuse-lite 目前是 **beta 实验性功能**。用它来启动项目，然后迁到 Langfuse Cloud 或自托管 Langfuse——后两者性能更好、更安全、功能也更全。

### 2.1 启动

```bash
npx -y langfuse-lite serve   # 需要 Node.js 22.13 或更高
uvx langfuse-lite serve      # 从 PyPI 运行，不需要 Node.js
```

### 2.2 指向它

API key 是占位符：不会被校验，但 SDK 必须有一个值。

```bash
export LANGFUSE_BASE_URL=http://localhost:3000
export LANGFUSE_PUBLIC_KEY=pk-lf-local
export LANGFUSE_SECRET_KEY=sk-lf-local
```

然后按本章第 5 节的方式埋点。OpenTelemetry exporter 发往 `http://localhost:3000/api/public/otel/v1/traces`。数据存在 `./.langfuse/lite.db`，一个简易查看器运行在 `http://localhost:3000`。

### 2.3 把结果读回来

CLI 直接读那个 SQLite 文件，所以智能体可以在终端里验证自己产生的 trace 和实验结果。命令和你启动服务的方式保持一致，例如 `npx -y langfuse-lite runs`。想直接使用 `langfuse-lite` 命令，可以 `npm install -g langfuse-lite` 或 `pip install langfuse-lite`。

| 命令 | 输出 |
|---|---|
| `langfuse-lite observations` | 根 observation，最新的在前 |
| `langfuse-lite tree <trace id>` | 一条 trace 的全部 observation，以树形式展示 |
| `langfuse-lite runs` | 实验运行及平均分 |
| `langfuse-lite compare <run> <run>` | 两个运行逐项并排对比 |
| `langfuse-lite sql "SELECT ..."` | 对本地数据的只读 SQL |
| `langfuse-lite export --out run.html` | 把查看器和数据导出成单个文件 |
| `langfuse-lite push --to <url>` | 把本地数据复制到完整的 Langfuse |

在 Python 里，`pip install langfuse-lite` 会注册 pytest fixture `langfuse_lite` 和 `langfuse_lite_env`，以及一个 `serve()` 上下文管理器。

### 2.4 范围与限制

| 包含 | 不包含 |
|---|---|
| Tracing（observation） | Prompt 管理 |
| Score | 在 Langfuse 内运行的 evaluator |
| Dataset | 仪表盘和 Metrics API |
| 实验运行 | 访问控制 |
| OpenTelemetry 摄取 | 媒体和标注队列 |

它是本地开发的模拟器，**不是运行 Langfuse 的方式**：没有鉴权、单租户——能访问到这个端口的人就能读写所有数据；没有像 Cloud 或自托管那样的安全加固；不保证 API 兼容性，可能落后于 Cloud；也不是为负载设计的。

### 2.5 迁到正式环境

埋点代码不用动。在 [Langfuse Cloud](https://cloud.langfuse.com) 或自托管 Langfuse 里创建项目和 API key，把本地数据复制过去，然后把三个环境变量换成新项目的：

```bash
langfuse-lite push --to <url> --public-key <your-project-id> --secret-key <sk>
```

langfuse-lite 会发送匿名的使用遥测（只有计数，绝不包含 trace、prompt 或输出）。用 `TELEMETRY_ENABLED=false` 或 `DO_NOT_TRACK=1` 关闭。

## 3. 路径 B：Langfuse Cloud

1. [注册 Langfuse 账号](https://cloud.langfuse.com/auth/sign-up)。免费档 Hobby 不需要信用卡，包含带限额的全部平台功能：每月 5 万 units、30 天数据访问、2 个用户。
2. 创建一个 Project。创建项目时会给你 API key；之后随时可以在 **Project → Settings → API Keys** 查看 public key 或新建 key。
3. 点击 **Create new API keys**，给 key 起名、保持 `Full access`、创建。弹窗会显示 **secret key（只显示这一次）** 以及一段 `.env` 片段。
4. 确认你所在的区域。不同区域是不同的域名，填错区域是「明明有数据却看不到」的常见原因：

| 区域 | `LANGFUSE_BASE_URL` |
|---|---|
| EU | `https://cloud.langfuse.com` |
| US | `https://us.cloud.langfuse.com` |
| Japan | `https://jp.cloud.langfuse.com` |
| HIPAA | `https://hipaa.cloud.langfuse.com` |

HIPAA 区域只有 Enterprise 档可以选择，见[官方定价页](https://langfuse.com/pricing)。

把凭据写进 `.env`：

```bash
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="<your-project-id>"
LANGFUSE_BASE_URL="https://cloud.langfuse.com" # EU region
```

## 4. 路径 C：自托管（Docker Compose）

Docker Compose 是最简单的自托管方式，适合**本地使用和单台测试 VM**。它在一台机器上跑全部 7 个服务，没有高可用、扩缩容和备份；生产环境请用 Kubernetes（Helm）或官方的 AWS / Azure / GCP 部署指南，见[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)。

### 4.1 规模

| 项目 | 要求 |
|---|---|
| 服务数 | 7 个：web、worker、AI Gateway、ClickHouse、MinIO、Redis、Postgres |
| 需要下载的镜像 | 压缩后约 980 MB |
| VM | 至少 4 核、16 GiB 内存、100 GiB 磁盘 |
| 宿主机端口 | 3000（web）、9090（MinIO）、3031（AI Gateway） |

前置条件：git、带 openssl 的 POSIX shell（Windows 用 WSL 或 Git Bash）、docker 与 docker compose。

### 4.2 四步启动

**第一步，克隆仓库：**

```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
```

**第二步，生成密钥。** 在 `langfuse` 目录下执行。它会给 compose 文件里每个标记了 `# CHANGEME` 的 secret 生成随机值并写入 `.env`，已有的 `.env` 不会被覆盖：

```bash
if [ -f .env ]; then echo ".env exists, not overwriting"
elif ! command -v openssl >/dev/null; then echo "openssl not found, install it first"
else
PG=$(openssl rand -hex 16)
MINIO=$(openssl rand -hex 16)
cat > .env <<ENV
DATABASE_URL=postgresql://postgres:${PG}@postgres:5432/postgres
POSTGRES_PASSWORD=${PG}
SALT=$(openssl rand -hex 16)
ENCRYPTION_KEY=$(openssl rand -hex 32)
NEXTAUTH_SECRET=$(openssl rand -hex 32)
CLICKHOUSE_PASSWORD=$(openssl rand -hex 16)
REDIS_AUTH=$(openssl rand -hex 16)
MINIO_ROOT_PASSWORD=${MINIO}
LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY=${MINIO}
LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY=${MINIO}
ENV
fi
```

`.env` 里 `=` 两边不要加空格。如果你之前用默认 secret 在这台机器上启动过，已有的数据卷会保留旧密码；用 `docker compose down -v` 删除它们——**这会删除全部数据**。

**第三步，启动并等待就绪：**

```bash
docker compose up -d
```

```bash
ok=; for i in $(seq 1 60); do curl -sf http://localhost:3000/api/public/health && { ok=1; break; }; sleep 5; done
[ -n "$ok" ] || echo "Not ready after 5 minutes, check: docker compose logs langfuse-web"
docker compose ps
```

健康检查在 web 容器起来后会打印 `{"status":"OK","version":"..."}`，通常需要 2 到 3 分钟。

**第四步，打开界面。** 访问 `http://localhost:3000`。自托管 Langfuse **没有默认登录账号**：在登录页点击 **Sign up** 创建第一个用户，然后在界面里创建组织和项目。想不经界面预先创建组织、项目、API key 和第一个用户，可以用 headless initialization。

自托管实例的 `LANGFUSE_BASE_URL` 就是你部署的地址（本地即 `http://localhost:3000`）。

## 5. 发出第一条 trace：按你已有的技术栈选一种

运行时要求：**Python SDK 需要 Python 3.11 或更高，JS/TS SDK 需要 Node.js 22 或更高**。版本不够时，包管理器会悄悄装上一个旧的大版本而不报任何提示。

如果应用已经在产生 OpenTelemetry span，直接看第 7 种方式和[《05 · 集成选型指南》](05-integrations-集成选型指南.md)。

### 5.1 OpenAI SDK（Python）：一行 import 的替换

Langfuse 的 OpenAI SDK 是 OpenAI client 的 drop-in 替代，自动记录模型调用，你写代码的方式不变。

```bash
pip install langfuse openai
```

把 `from openai import OpenAI` 换成：

```python
from langfuse.openai import openai
```

照常使用 OpenAI SDK。包装器会捕获 prompt、模型和输出，并把它们转发给 Langfuse：

```python
completion = openai.chat.completions.create(
  name="test-chat",
  model="gpt-4o",
  messages=[
      {"role": "system", "content": "You are a very accurate calculator. You output only the result of the calculation."},
      {"role": "user", "content": "1 + 1 = "}],
  metadata={"someMetadataKey": "someValue"},
)
```

### 5.2 OpenAI SDK（JS/TS）：`observeOpenAI` 包装

```sh
npm install @langfuse/openai openai @langfuse/otel
npm install "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"
```

创建 `instrumentation.ts`，它必须在入口文件里**最先被 import**：

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor()],
});

sdk.start();
```

```ts
import "./instrumentation"; // Must be the first import
import OpenAI from "openai";
import { observeOpenAI } from "@langfuse/openai";

const openai = observeOpenAI(new OpenAI());

const res = await openai.chat.completions.create({
    messages: [{ role: "system", content: "Tell me a story about a dog." }],
    model: "gpt-4o",
    max_tokens: 300,
});
```

### 5.3 LangChain（Python）：加一个 callback

```bash
pip install langfuse langchain-openai
```

```python
from langfuse.langchain import CallbackHandler
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

langfuse_handler = CallbackHandler()

llm = ChatOpenAI(model_name="gpt-4o")
prompt = ChatPromptTemplate.from_template("Tell me a joke about {topic}")
chain = prompt | llm

response = chain.invoke(
    {"topic": "cats"},
    config={"callbacks": [langfuse_handler]})
```

`CallbackHandler` 接入 LangChain 自己的回调系统：每次 chain 运行或调用 LLM 时，handler 把这些事件转成 Langfuse 里的 trace 和 observation。

### 5.4 Vercel AI SDK（JS/TS）

```bash
npm install ai @ai-sdk/openai @langfuse/vercel-ai-sdk @langfuse/tracing @langfuse/otel "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"
```

在应用启动时注册一次 OpenTelemetry SDK 和 Langfuse 的 Vercel AI SDK 遥测集成：

```typescript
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

注册之后 AI SDK 7 默认就会发出遥测；用 `telemetry` 设置函数名或对单次调用关闭：

```typescript
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

const { text } = await generateText({
  model: openai("gpt-5.1"),
  prompt: "What is the weather like today?",
  telemetry: {
    functionId: "weather-chat",
  },
});
```

### 5.5 原生 Python SDK：手动创建 observation

不依赖任何框架时用这种方式，对埋点有完全的控制权。

```bash
pip install langfuse
```

```python
from langfuse import get_client

langfuse = get_client()

# 如果 key 或 host 不对，会抛出一个指明凭据无效的错误
langfuse.auth_check()

# 用上下文管理器创建一个 span
with langfuse.start_as_current_observation(as_type="span", name="process-request") as span:
    # 这里是你的处理逻辑
    span.update(output="Processing complete")

    # 为一次 LLM 调用创建嵌套的 generation
    with langfuse.start_as_current_observation(as_type="generation", name="llm-response", model="gpt-3.5-turbo") as generation:
        # 这里是你的 LLM 调用
        generation.update(output="Generated response")

# 退出代码块时，所有 span 自动结束

# 短生命周期应用要刷新事件
langfuse.flush()
```

Langfuse client 是单例，在应用任何地方都可以用 `get_client()` 取到。也可以用 `Langfuse(...)` 构造函数显式传入配置：

```python
from langfuse import Langfuse

langfuse = Langfuse(
  public_key="<your-project-id>",
  secret_key="your-secret-key",
  base_url="https://cloud.langfuse.com", # EU region
)
```

### 5.6 原生 JS/TS SDK

JS/TS SDK 是模块化的，追踪相关的包如下：

| 包 | 作用 | 运行环境 |
|---|---|---|
| `@langfuse/core` | 各包共享的核心工具、类型和 logger | 通用 JS |
| `@langfuse/client` | prompt、dataset、score 等功能的客户端 | 通用 JS |
| `@langfuse/browser` | 只用 public key 提交 score 的浏览器端客户端 | 浏览器 |
| `@langfuse/tracing` | 基于 OpenTelemetry 的核心追踪函数（`startObservation` 等） | 通用 JS |
| `@langfuse/otel` | 把 trace 导出到 Langfuse 的 `LangfuseSpanProcessor` | Node.js 22 及以上 |
| `@langfuse/openai` | OpenAI SDK 的自动追踪集成 | 通用 JS |
| `@langfuse/langchain` | 追踪 LangChain 应用的 `CallbackHandler` | 通用 JS |

```sh
npm install @langfuse/tracing @langfuse/otel "@opentelemetry/sdk-node@>=0.202.0 <0.300.0"
```

OpenTelemetry 的版本范围与 Langfuse SDK 对等依赖所支持的版本一致。

```ts
import { NodeSDK } from "@opentelemetry/sdk-node";
import { LangfuseSpanProcessor } from "@langfuse/otel";

export const sdk = new NodeSDK({
  spanProcessors: [new LangfuseSpanProcessor()],
});

sdk.start();
```

```ts
import { sdk } from "./instrumentation"; // Must be the first import
import { startActiveObservation, startObservation } from "@langfuse/tracing";

async function main() {
  // startActiveObservation 为这段工作创建一个 trace，
  // 里面的所有内容都自动成为这个 trace 的一部分
  await startActiveObservation("user-request", async (span) => {
    span.update({
      input: { query: "What is the capital of France?" },
    });

    // 因为处在 startObservation 的上下文里，这个 generation 自动成为 user-request 的子节点
    const generation = startObservation(
      "llm-call",
      {
        model: "gpt-4",
        input: [{ role: "user", content: "What is the capital of France?" }],
      },
      { asType: "generation" },
    );

    // ...你真正的 LLM 调用放在这里...

    generation
      .update({
        output: { content: "The capital of France is Paris." }, // 更新 generation 的输出
      })
      .end(); // 标记这个嵌套的 observation 结束

    // 补充整个请求的最终信息
    span.update({ output: "Successfully answered." });
  });
}

// shutdown 会刷新事件，短生命周期应用必须调用
main().finally(() => sdk.shutdown());
```

```bash
npx tsx --env-file=.env index.ts
```

### 5.7 OpenTelemetry：不装 SDK，直接发 OTLP

已有 OpenTelemetry 体系、或者使用没有官方 SDK 的语言时，把 OTLP span 直接发到 Langfuse 的 OTel 端点。下面用 `curl` 演示最小请求：

```bash
export LANGFUSE_PUBLIC_KEY="<your-project-id>"
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_HOST="https://cloud.langfuse.com" # EU region

TRACE_ID=$(openssl rand -hex 16)
SPAN_ID=$(openssl rand -hex 8)
START=$(($(date +%s) * 1000000000))

curl -X POST "$LANGFUSE_HOST/api/public/otel/v1/traces" \
  -H "Authorization: Bearer $LANGFUSE_SECRET_KEY" \
  -H "langfuse-project-id: $LANGFUSE_PUBLIC_KEY" \
  -H "Content-Type: application/json" \
  -H "x-langfuse-ingestion-version: 4" \
  --data-binary @- <<JSON
{"resourceSpans": [{"scopeSpans": [{"spans": [{
  "traceId": "$TRACE_ID",
  "spanId": "$SPAN_ID",
  "name": "hello-langfuse",
  "startTimeUnixNano": "$START",
  "endTimeUnixNano": "$((START + 1000000))",
  "attributes": [
    {
      "key": "langfuse.observation.input",
      "value": {"stringValue": "Hello, Langfuse!"}
    },
    {
      "key": "langfuse.observation.output",
      "value": {"stringValue": "Hello from curl!"}
    }
  ]
}]}]}]}
JSON
```

三个要点：鉴权用 `Authorization: Bearer <secret key>`；用 `langfuse-project-id` 请求头指定项目（值是 public key）；带上 `x-langfuse-ingestion-version: 4` 请求头，数据才会实时进入统一的 tracing 表。完整的属性映射表（模型、用量、用户、会话等）见[《05 · 集成选型指南》](05-integrations-集成选型指南.md)。

## 6. 在界面上找到你的 trace

**图 2-2：第一条 trace 从代码到界面的旅程**

```mermaid
sequenceDiagram
    autonumber
    participant Dev as 你
    participant App as 应用进程
    participant SDK as Langfuse SDK
    participant LF as Langfuse
    Dev->>App: 设置环境变量并启动
    App->>SDK: 初始化，读取凭据与 BASE_URL
    App->>SDK: 创建 observation 并调用 LLM
    Note over App,SDK: 埋点非阻塞，业务代码照常执行
    SDK->>SDK: span 进入本地队列
    alt 短生命周期程序
        App->>SDK: flush() 或 sdk.shutdown()
        SDK->>LF: 立即发送全部缓冲数据
    else 长生命周期服务
        loop 每 5 秒或每 512 个 span
            SDK->>LF: 后台批量发送
        end
    end
    LF-->>Dev: 刷新界面，几秒内可见
```

> 🖼️ 静态图：[PNG](diagrams/02-02-first-trace-journey.png) ｜ [SVG](diagrams/02-02-first-trace-journey.svg)



运行应用后打开 Langfuse 界面。trace 通常在 SDK 刷新后**几秒内**出现。延迟由两个因素决定：

1. **刷新**：长生命周期应用会按间隔自动刷新；Serverless、批处理脚本、Notebook 这类短生命周期环境必须手动刷新，否则事件可能丢失或延迟。
2. **摄取路径**：Python SDK 4.7.0+、JS/TS SDK 5.4.0+，或带了 `x-langfuse-ingestion-version: 4` 请求头的 OpenTelemetry 直发，会实时出现在统一的 tracing 表里；仍走 OpenTelemetry 的更老 SDK（如 Python v3、低于 4.7.0 的 v4），或不带该请求头的直发，可能延迟最长 15 分钟（官方另一处 FAQ 写作最长 10 分钟）。

**看哪里：**

- **Observations 表**是主入口。对于用 Python SDK 4.7.0 及以上或 JS/TS SDK 5.4.0 及以上摄取数据的项目，v4 默认会加上 `Is Root Observation = true` 过滤，先显示应用的入口操作，再从那里逐层展开子操作。想看全部操作，在侧边栏去掉这个过滤即可，Langfuse 会记住你的选择。
- **Trace 详情**有三种视图：**Tree**（树形结构）、**Timeline**（把每一步画成时间轴上的一条，一眼看出哪步最慢）、**Graph**（agent 图）。

**给第一条 trace 做个体检。** 对照官方的[最佳实践](https://langfuse.com/docs/observability/best-practices)，至少确认这几项：

| 检查项 | 期望 |
|---|---|
| 名字 | trace 和 observation 的名字描述了它做的事（如 `classify-intent`），而不是 `trace-1` |
| 类型 | LLM 调用显示为 `generation`，工具调用显示为 `tool` |
| 模型与 token | `generation` 上有模型名和 token 用量，这样才能自动算成本 |
| 嵌套 | 多步操作的层级关系正确，能看出哪一步慢或出错 |
| input / output | 整体的输入输出在根 observation 上；每一步有有意义的输入输出 |

## 7. 让编码智能体替你接入

Langfuse 官方发布了 [Agent Skill](https://github.com/langfuse/skills)，把埋点、Prompt 管理和评估的官方最佳实践封装给编码智能体使用。官方建议使用编码智能体的团队安装它：它封装的是 Langfuse 自己的最佳实践，官方称能明显改善接入结果。

**安装方式（任选其一）：**

```bash
# 通过 skills CLI（npm）
npx skills add langfuse/skills --skill "langfuse"

# 指定某个智能体
npx skills add langfuse/skills --skill "langfuse" --agent "<agent-id>"
```

如果智能体客户端支持 MCP skills（例如 Claude Code 2.1.331 及以上），也可以直接连接 Langfuse MCP server，skill 会随之自动加载：

```bash
export LANGFUSE_SECRET_KEY="sk-lf-..."
export LANGFUSE_HOST="https://cloud.langfuse.com"  # EU region；US 为 https://us.cloud.langfuse.com

claude mcp add --transport http langfuse "$LANGFUSE_HOST/api/public/mcp" \
  --header "Authorization: Bearer $LANGFUSE_SECRET_KEY"
```

Cursor 用户可以直接安装 [Langfuse Cursor Plugin](https://cursor.com/marketplace/langfuse)。另外建议把 [Langfuse Docs MCP server](https://langfuse.com/docs/docs-mcp)（`https://langfuse.com/api/mcp`，无需鉴权）也加上，让智能体在工作时能查最新文档。

然后对智能体说：

```txt
Install the Langfuse Agent Skill from github.com/langfuse/skills
and use it to add tracing to this application with Langfuse
following best practices.
```

更多让智能体操作 Langfuse 的方式见[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)。

## 8. 收不到 trace 时的排查顺序

Langfuse 的所有追踪集成都**异步**运行。看不到数据时，按官方给出的顺序逐项检查：

1. **确认集成正确。** 按第 5 节的示例核对初始化写法和 import 顺序。
2. **检查 API 凭据。** 应用里用的凭据要和 Langfuse 项目设置里的一致，并且要在 import 或实例化 SDK **之前**就设置好。用 Jupyter Notebook 的话，试试重启 kernel 或会话。
3. **检查 tracing 配置。** 确认 `LANGFUSE_BASE_URL`（Python 与 JS/TS 都是这个名字）指向正确的端点和区域。
4. **看应用日志。** 有没有和 Langfuse 相关的报错；可以打开 debug 模式看更详细的输出。
5. **手动刷新。** Serverless 函数、本地批处理脚本、Jupyter Notebook 这类短生命周期程序，必须在退出前手动 flush。
6. **网络。** 防火墙或网络设置是否允许出站访问 Langfuse 端点。
7. **批量配置。** 高吞吐应用里检查事件是否被及时发出，可以调整 `flushAt` 和 `flushInterval`。
8. **与已有的 OpenTelemetry 体系冲突。** 如果同时用了 Sentry、Datadog、Honeycomb、Pydantic Logfire 等也基于 OpenTelemetry 的可观测性工具，可能与 Langfuse 的追踪冲突，见官方 FAQ [Using Langfuse with an Existing OpenTelemetry Setup](https://langfuse.com/faq/all/existing-otel-setup)。

自托管实例上还有一类情况：事件已经 `POST` 成功却没有出现，那多半卡在异步处理管道上，见[《11 · 自托管部署与运维》](11-self-hosting-自托管部署与运维.md)的排错手册。

## 9. 下一步做什么

- 给 trace 加上属性，之后才能筛选和分析：
  - [多轮应用用 session 归组](https://langfuse.com/docs/observability/features/sessions) → [《04》](04-tracing-属性会话与成本.md)
  - [把 trace 归属到具体用户](https://langfuse.com/docs/observability/features/users) → [《04》](04-tracing-属性会话与成本.md)
  - [加标签以便日后过滤](https://langfuse.com/docs/observability/features/tags) → [《04》](04-tracing-属性会话与成本.md)
- 追踪模型用量和成本 → [《04》](04-tracing-属性会话与成本.md)
- 打开 [Topics](https://langfuse.com/docs/observability/features/topics)，自动把相似的 trace 聚成有名字的簇。官方把它称为“通常最容易、价值最高的起点”：不用逐条看 trace，就能知道用户在问什么、交互进行得怎么样、应用在哪里吃力。 → [《09》](09-monitoring-监控告警与反馈闭环.md)
- 用 score 监控应用质量 → [《07》](07-evaluation-评估体系.md)
- 指标越过阈值时收到通知 → [《09》](09-monitoring-监控告警与反馈闭环.md)
- 在自定义仪表盘里分析成本、延迟、用量和质量 → [《09》](09-monitoring-监控告警与反馈闭环.md)

## 10. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 先用最省事的路径跑通，再换环境 | 三种形态埋点代码相同，切换只需改三个环境变量 | [Get Started with Tracing](https://langfuse.com/docs/observability/get-started) |
| 2 | 环境变量在 import 或实例化 SDK 之前设置好 | SDK 初始化时读取凭据，晚了会用错误的配置初始化 | [I do not see any traces](https://langfuse.com/faq/all/missing-traces) |
| 3 | JS/TS 项目把 `instrumentation.ts` 放在入口的第一行 import | 必须先启动 OpenTelemetry SDK，才能采集到之后所有代码的数据 | [Get Started with Tracing](https://langfuse.com/docs/observability/get-started) |
| 4 | 确认运行时版本：Python 3.11+、Node.js 22+ | 版本不够时包管理器会悄悄安装旧的大版本 | 同上 |
| 5 | 脚本、Notebook、Serverless 在退出前 `flush()` / `sdk.shutdown()` | 数据是后台批量发送的，进程先结束就会丢 | [Core Concepts](https://langfuse.com/docs/observability/data-model#background-processing) |
| 6 | 有框架集成就用集成，而不是手动埋点 | 集成自动捕获模型名、token 和 observation 类型 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 7 | secret key 只放在服务端 | 追踪 SDK 用 secret key 鉴权，不能进浏览器或移动端 | [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview#browser) |
| 8 | 第一条 trace 出来后立刻对照最佳实践做体检 | trace 结构决定了之后评估、仪表盘和实验能否用起来 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 9 | langfuse-lite 只用于本地开发和沙箱 | 它没有鉴权、不做安全加固、不为负载设计 | [langfuse-lite](https://langfuse.com/docs/langfuse-lite) |
| 10 | Docker Compose 只用于本地和单台测试 VM | 没有高可用、扩缩容和备份 | [Docker Compose](https://langfuse.com/self-hosting/deployment/docker-compose) |

## 11. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 完全看不到 trace | 没有手动 flush、凭据不对、`LANGFUSE_BASE_URL` 错误、网络不通、与已有 OTel 体系冲突等 | 按第 8 节的 8 步顺序排查 |
| trace 出现得慢 | 用了仍走 OpenTelemetry 的旧 SDK（Python v3、低于 4.7.0 的 v4 等），或 OpenTelemetry 直发时没带 `x-langfuse-ingestion-version: 4` | 升级到 Python SDK 4.7.0+ / JS/TS SDK 5.4.0+，或在 exporter 上设置该请求头 |
| `pip install langfuse` 成功，但代码里找不到某个 API | 运行时版本不够，装上的是旧的大版本 | 升级到 Python 3.11+ / Node.js 22+ 后重装 |
| 在 Notebooks 里时有时无 | kernel 的状态和环境变量 | 确认环境变量已加载；重启 kernel 或会话 |
| 本地调试不想往生产项目发数据 | 只要设置了 API key，tracing 默认就是开启的 | 设置 `LANGFUSE_TRACING_ENABLED=false`，或按环境区分（见[《13》](13-best-practices-最佳实践与避坑手册.md)） |
| trace 的 input/output 一栏是空的 | v4 中 trace 级 input/output 已废弃 | 把整体的输入输出写在根 observation 上；数据本身很可能在某个 observation 里 |
| trace 树里混进了很多 HTTP 请求、数据库查询 | 第三方 OpenTelemetry 自动埋点产生的 span 也被导出了 | 按 instrumentation scope 过滤导出的 span，见[《03》](03-tracing-埋点指南.md) |
| 界面上找不到自己的组织或项目 | 登录的 Cloud 区域不对，或邮箱账号不对 | 确认区域域名（EU / US / JP / HIPAA）和登录邮箱 |
| secret key 找不到了 | secret key 只在创建时显示一次，Langfuse 只存哈希 | 新建一把 key，把应用切过去后再删旧的 |
| JS 里调了 `flush()` 但 span 没发出去 | JS/TS 的 `LangfuseClient.flush()` 只发送待处理的 score，不发送 tracing span | 调用 `await langfuseSpanProcessor.forceFlush()` 或 `await sdk.shutdown()` |
| Docker Compose 起不来，或起来后连不上 | 端口被占、环境变量不对、数据库连不上 | 依次检查端口、环境变量、数据库连通性，最后看 `docker compose logs langfuse-web` |
| Docker Compose 用了新 secret 却认证失败 | 之前启动时创建的数据卷还保留着旧密码 | `docker compose down -v` 删除数据卷后重启（会删除全部数据） |

## 参考来源

- [Get Started with Tracing](https://langfuse.com/docs/observability/get-started)
- [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview)
- [Core Concepts（Observability Data Model）](https://langfuse.com/docs/observability/data-model)
- [Local development with langfuse-lite](https://langfuse.com/docs/langfuse-lite)
- [Docker Compose Deployment (Self-Hosted)](https://langfuse.com/self-hosting/deployment/docker-compose)
- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Versions & Compatibility](https://langfuse.com/docs/compatibility)
- [How do I work with the observations table in Langfuse v4?](https://langfuse.com/faq/all/explore-observations-in-v4)
- [How long does it take for traces to appear in Langfuse?](https://langfuse.com/faq/all/how-long-until-traces-appear)
- [I do not see any traces in Langfuse. How to solve this?](https://langfuse.com/faq/all/missing-traces)
- [Why are trace input and output empty?](https://langfuse.com/faq/all/empty-trace-input-and-output)
- [How often do the Langfuse SDKs send data, and how do I change it?](https://langfuse.com/faq/all/sdk-flush-defaults)
- [How to enable or disable Langfuse tracing?](https://langfuse.com/faq/all/enable-disable-tracing)
- [Where do I find my Langfuse API keys?](https://langfuse.com/faq/all/where-are-langfuse-api-keys)
- [Access Control (RBAC)](https://langfuse.com/docs/administration/rbac)
- [Pricing](https://langfuse.com/pricing)
- [Langfuse Overview](https://langfuse.com/docs)
