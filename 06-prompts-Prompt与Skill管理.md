# 06 · Prompt 与 Skill 管理

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[05 · 集成选型指南](05-integrations-集成选型指南.md) ｜ **下一章**：[07 · 评估体系](07-evaluation-评估体系.md)

## 本章导读

1. 为什么把 Prompt 从代码里拿出来
2. 核心概念：Prompt 对象
3. 创建与管理 Prompt：UI / SDK / API
4. 变量与消息占位符
5. Prompt 组合（Composability）
6. Prompt Config：把模型参数一起版本化
7. 版本控制与 Label
8. 在应用中获取 Prompt
9. 关联 Trace：按版本看指标
10. Playground 调试
11. 实验与 A/B 测试
12. 文件夹、Webhook、GitHub 与 n8n
13. Skill 管理
14. 从硬编码 Prompt 迁移：命名与模板最佳实践
15. 最佳实践清单
16. 常见坑与排错

## 1. 为什么把 Prompt 从代码里拿出来

Prompt management 是对 LLM 应用指令文本的系统性存储、版本化与检索方案：prompt 不再硬编码在应用代码里，而是集中管理在 Langfuse 中，应用在运行时按名称取用。

官方文档给出的核心理由是**关注点分离**：

- 在多数 LLM 应用里，**迭代指令的人和管理部署的人不是同一批人**。产品经理、领域专家负责改 prompt，工程师负责发布代码。
- prompt 写在代码里时，改一句话也要走工程介入、代码评审、完整部署流程，把一次 2 分钟的修改拖成数小时甚至数天。
- prompt 存在 Langfuse 后，非技术成员直接在 UI 里改，应用取 `production` 标签指向的版本。**prompt 更新与代码发布解耦**，不需要工程介入、不触发部署。
- 第二个理由是**不增加延迟、不引入可用性风险**：SDK 把 prompt 缓存在客户端（默认 TTL 60 秒），取用接近读内存的速度；Langfuse 短暂不可用时应用继续用缓存副本（见第 8.3 节）。

### 1.1 Prompt 管理与 Skill 管理的关系

Langfuse 把"给 AI 应用的指令"拆成两类对象，二者都支持版本与 label：

| | Prompt | Skill |
|---|---|---|
| **适用场景** | 每次模型调用都要传的短指令模板 | 某类任务/工作流才需要的指令与配套资源，不是每次 agent 运行都用 |
| **结构** | 单个文件（一段字符串或一组 chat message） | 一个 `SKILL.md` 加可选的附属文件和目录，遵循开放的 Agent Skills 格式（agentskills.io） |
| **进入上下文的方式** | 整个 prompt 立即编译进模型调用 | 先加载 skill 元数据，agent 判断需要时再按 progressive disclosure 读取其余文件 |
| **取用方式** | SDK `get_prompt` / `prompt.get`，客户端有缓存 | CLI 安装成磁盘文件，或 SDK/API 按清单取文件；**SDK 不缓存 skill**，每次取都是一次网络请求 |

两者不互斥：同一个 agent 可以同时用 prompt（编译进每次模型调用）和 skill（按需加载的任务说明书）。判断标准很简单——**每次调用都需要的指令做成 prompt，按需才需要的任务说明做成 skill**。

> 💡 Prompt 管理和 Skill 管理同属 "Prompt and Skill Management" 一个板块，共享版本、label、tags 概念。第 13 节专门讲 Skill 管理。

## 2. 核心概念：Prompt 对象

Langfuse 里的 prompt 不只是指令文本，而是"**指令 + 可选配置**"的整体对象：

| 字段 | 含义 |
|---|---|
| `name` | prompt 的标识名。同名再次创建**不是覆盖，而是追加新版本** |
| `type` | `text`（单字符串）或 `chat`（带 role 的 message 数组）。**创建后不可更改** |
| `prompt` | 指令本体：text 类型是字符串，chat 类型是 `{role, content}` 数组 |
| `version` | 整数版本号，服务端自动递增，不可变历史 |
| `labels` | 指向特定版本的指针，如 `production`、`latest`、自定义的 `staging` |
| `tags` | 跨版本分组用的标记（如 `support`、`billing`），用于列表过滤，不参与版本选择 |
| `config` | 可选的任意 JSON 对象（模型参数、tools、JSON schema 等），随版本一起存 |

prompt 文本里还可以写 `{{variable}}` 变量占位符，运行时由 `compile()` 填值（第 4 节）。官方文档给出的 text / chat 示例结构：

```json
{ "name": "movie-critic", "type": "text", "prompt": "As a movie critic, do you like Dune 2?", "version": 1 }
```

```json
{ "name": "movie-critic-chat", "type": "chat",
  "prompt": [ { "role": "system", "content": "You are a movie critic." },
              { "role": "user", "content": "Do you like Dune 2?" } ],
  "version": 1 }
```

### 2.1 text 还是 chat

- **text prompt**：单个字符串，适合简单场景或只需要一条 system message 的场合。大多数应用从这里起步。
- **chat prompt**：`system` / `user` / `assistant` 等角色的 message 数组，适合要管理完整对话结构、少样本示例或 chat history 的场景。

选择建议（来自官方 concepts 页）：从 text 起步；当逻辑复杂到需要管理多条消息、角色结构或历史对话时再切换到 chat。`type` 创建后不能改，如需迁移只能新建一个 chat 类型的 prompt。

### 2.2 版本、label 与 tags 的分工

- **version** 是不可变历史：每次更新产生新版本号（1、2、3……），旧版本永远可取。
- **label** 是可移动的指针：代码里引用 label 而不是具体版本号。`latest` 由 Langfuse 自动维护、永远指向最新版本；`production` 是事实上的默认标签——**不指定 label 获取时，返回的就是 `production` 版本**；还可以自建 `staging`、`tenant-1`、`prod-a` 等任意自定义 label。
- **tags**（如 `support`）用于跨版本分组与过滤列表，不负责"选哪个版本"。

这套机制的含义是：改内容、发新版本、回滚，全都**不需要改应用代码**——代码永远只写 `get_prompt("movie-critic")`。

## 3. 创建与管理 Prompt：UI / SDK / API

创建 prompt 有三条入口：UI、SDK、Public API，效果一致：**同名即新版本**。

**在 UI 里创建**：Prompts 页面 → "New prompt"，输入名称、选择 prompt 类型（创建后不可改）、编写内容。编辑器会自动识别 `{{variable}}` 并列在下方；勾选 "Set the production label" 则版本 1 直接带上 `production` 和 `latest`。

### 3.1 用 SDK 创建

凭据通过环境变量提供：

```bash
LANGFUSE_SECRET_KEY="sk-lf-..."
LANGFUSE_PUBLIC_KEY="<your-project-id>"
LANGFUSE_BASE_URL="https://cloud.langfuse.com"  # EU 区域；另有 US/JP/HIPAA 区域
```

**Python SDK（v5）**

```python
from langfuse import get_client

langfuse = get_client()

# 创建 text prompt
langfuse.create_prompt(
    name="movie-critic",
    type="text",
    prompt="As a {{criticlevel}} movie critic, do you like {{movie}}?",
    labels=["production"],  # 可选：创建时直接打上 production
)

# 创建 chat prompt：prompt 是 message 数组，其余参数同上
```

**JS/TS SDK（v6）**

```ts
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

// 创建 text prompt
await langfuse.prompt.create({
  name: "movie-critic",
  type: "text",
  prompt: "As a {{criticlevel}} critic, do you like {{movie}}?",
  labels: ["production"],
});

// 创建 chat prompt：prompt 为 [{ role: "system", content: "..." }, { role: "user", content: "..." }]
```

> ⚠️ JS/TS SDK v6 移除了 v5 里已标记废弃的顶层别名：`langfuse.getPrompt()` → `langfuse.prompt.get()`、`langfuse.createPrompt()` → `langfuse.prompt.create()`、`langfuse.updatePrompt()` → `langfuse.prompt.update()`。旧教程里的 `getPrompt` 写法在 v6 会直接报错。

### 3.2 用 Public API 创建

```bash
curl -X POST "https://cloud.langfuse.com/api/public/v2/prompts" \
  -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  -H "Content-Type: application/json" \
  -d '{"type": "chat", "name": "movie-critic", "prompt": [{"role": "system", "content": "You are an {{criticlevel}} movie critic"}]}'
```

API 适合批量迁移和 CI/CD 场景：写脚本读出代码库里的既有 prompt，逐个 `POST` 到 Langfuse。也可以让编码智能体代劳——安装 Langfuse Agent Skill（github.com/langfuse/skills）或接入 Langfuse MCP server 后，直接对智能体说 "Migrate the prompts in this codebase to Langfuse"（详见[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)）。

### 3.3 更新已有版本的 label

除了创建时指定 label，也可以给**已存在的版本**增改 label（语义是"替换该版本的用户 label"，`latest` 由系统维护不受影响）：

**Python SDK**

```python
langfuse.update_prompt(name="movie-critic", version=1, new_labels=["john", "doe"])
```

**JS/TS SDK**

```ts
await langfuse.prompt.update({ name: "movie-critic", version: 1, newLabels: ["john", "doe"] });
```

## 4. 变量与消息占位符

Prompt 支持**三种**在运行时插入动态内容的方式：

| 方式 | 语法 | 用途 |
|---|---|---|
| 变量 Variables | `{{variable}}` | 在 message 内容里插入动态**文本** |
| Prompt 引用 Composability | `@@@langfusePrompt:...@@@` | 复用其它 prompt，避免重复维护公共指令（第 5 节） |
| 消息占位符 Message Placeholders | `{ "type": "placeholder", ... }` | 在 chat prompt 中插入**一组完整 message**（如 chat history） |

### 4.1 变量：`{{variable}}`

在 prompt 文本的任意位置写 `{{variable_name}}`，text 与 chat prompt 都支持。运行时用 `compile()` 传值：

```python
prompt = langfuse.get_prompt("movie-critic")
compiled_prompt = prompt.compile(criticlevel="expert", movie="Dune 2")
# -> "As an expert movie critic, do you like Dune 2?"
```

JS/TS SDK 写法：`prompt.compile({ criticlevel: "expert", movie: "Dune 2" })`，其余与第 8.1 节一致。要点：

- Langfuse 的 `compile()` **只做双花括号变量的字符串替换**。它没有条件、循环、过滤器——需要这些时见第 14 节（在代码里预计算，或用外部模板库）。
- UI 编辑器会自动检测 `{{variable}}` 并列出变量表（Playground 里可直接填值调试）。非 `{{}}` 语法的模板变量不会被检测。

### 4.2 消息占位符：插入一组 message

Message placeholder 用于把"一段聊天历史"这类 message 数组插到 chat prompt 的指定位置。占位符是 prompt 结构里的一个特殊条目：`{ "type": "placeholder", "name": "chat_history" }`。

**Python SDK**

```python
# 创建：把占位符放进 chat prompt 结构
langfuse.create_prompt(
    name="movie-critic-chat",
    type="chat",
    prompt=[
        {"role": "system", "content": "You are an {{criticlevel}} movie critic"},
        {"type": "placeholder", "name": "chat_history"},
        {"role": "user", "content": "What should I watch next?"},
    ],
    labels=["production"],
)

# 运行时解析：变量与占位符都通过 compile() 传，占位符对应一个 message 列表
prompt = langfuse.get_prompt("movie-critic-chat")
compiled_prompt = prompt.compile(
    criticlevel="expert",
    chat_history=[
        {"role": "user", "content": "I love Ron Fricke movies like Baraka"},
        {"role": "user", "content": "Also, the Korean movie Memories of a Murderer"},
    ],
)
# 编译结果是 system、历史两条 user、最后的 user 共四条 message
```

**JS/TS SDK**：`compile()` 的第一个参数是变量对象，第二个参数是占位符对象：

```ts
const prompt = await langfuse.prompt.get("movie-critic-chat", { type: "chat" });
const compiledPrompt = prompt.compile(
  { criticlevel: "expert" },  // 变量
  { chat_history: [{ role: "user", content: "..." }] },  // 占位符
);
```

`compile()` 不校验占位符消息的格式，所以自定义 message 结构也能传。一个 prompt 里可以定义多个占位符，运行时分别填不同内容。Message placeholder 在 Playground 与 Prompt Experiments 中同样可用。

### 4.3 条件选择子 prompt：逻辑放在代码里

Prompt 引用不支持 `{% if %}` 之类的条件逻辑。若要根据运行时条件（如用户是免费版还是付费版）注入不同子指令，官方推荐的做法是：父 prompt 留一个变量占位，在应用代码里取多个候选 prompt、按条件挑一个、作为变量值传入：

```python
# 父 prompt 内容："Here is your final prompt:\n\n{{selected_prompt}}"
parent_prompt = langfuse.get_prompt("parent-prompt")
prompt_a = langfuse.get_prompt("prompt-a")
prompt_b = langfuse.get_prompt("prompt-b")
selected = prompt_a if True else prompt_b   # 用你的业务条件决定选哪个
final_prompt = parent_prompt.compile(selected_prompt=selected.prompt)
```

代价是：这种动态选择不会在 Playground 里自动解析，也无法用于 UI 内的 prompt experiments。

## 5. Prompt 组合（Composability）

当多个 prompt 共用相同片段（安全声明、格式要求、few-shot 示例）时，用 prompt 引用避免复制粘贴：

- 公共指令维护在一处，修改后所有引用它的 prompt 自动跟着变；
- 引用通过 label 或 version 指定，解析在获取/编译时发生。

语法是嵌入 prompt 文本里的标签：

```text
@@@langfusePrompt:name=Guidelines|version=1@@@
@@@langfusePrompt:name=Guidelines|label=production@@@
```

- 用 `version=` 引用固定版本；用 `label=` 引用动态解析的版本（每次获取该 prompt 时按 label 当前指向解析）。
- 官方文档明确：prompt 引用用于引用其它 **text** prompt。
- UI 里有 "Add prompt reference" 按钮插入引用；编辑器提供 "Resolved prompt" 视图查看内联后的最终内容。

> 💡 三种动态机制的取舍：引用适合"固定复用"（Playground 能自动解析）；变量传子 prompt 适合"运行时条件选择"（需要自己写代码）；Jinja/Liquid 等外部模板适合"单模板内复杂逻辑"（Playground 与变量检测均不生效，见第 14 节）。

## 6. Prompt Config：把模型参数一起版本化

`config` 是每个 prompt 可选携带的**任意 JSON 对象**，执行 LLM 调用的代码自行读取使用。常见用途：模型参数（`model`、`temperature`、`max_tokens`）、结构化输出 schema（`response_format`）、函数/工具定义（`tools`、`tool_choice`）。

关键价值在于 **config 与 prompt 内容一起版本化**：换模型、改 schema、调行为都不用改代码，回滚 prompt 版本时参数一并回滚。

### 6.1 设置与读取

**Python SDK**

```python
# 设置：create_prompt 时传 config
config = {"model": "gpt-4o", "temperature": 0}
langfuse.create_prompt(
    name="invoice-extractor",
    type="chat",
    prompt=[{"role": "system", "content": "Extract structured data from invoices."}],
    config=config,
)

# 读取：获取后访问 prompt.config
prompt = langfuse.get_prompt("invoice-extractor")
cfg = prompt.config
model = cfg.get("model")
temperature = cfg.get("temperature")
```

**JS/TS SDK**

```ts
// 设置
await langfuse.prompt.create({
  name: "invoice-extractor",
  type: "chat",
  prompt: [{ role: "system", content: "Extract structured data from invoices." }],
  config: { model: "gpt-4o", temperature: 0 },
});
// 读取
const cfg = (await langfuse.prompt.get("invoice-extractor")).config;
```

### 6.2 典型用法：结构化输出与 tool 定义

把 OpenAI 的 `response_format`（`type: "json_schema"`、`strict: true`）或 `tools` 数组整个放进 config，调用时透传：

```python
prompt = langfuse.get_prompt("invoice-extractor")
res = client.chat.completions.create(
    model="gpt-4o",
    messages=prompt.prompt,
    response_format=prompt.config.get("response_format"),
    langfuse_prompt=prompt,  # 顺便把这次 generation 挂到 prompt 版本上（第 9 节）
)
```

config 里放什么没有 schema 限制——它是给"执行这次调用的代码"看的约定。建议把所有随 prompt 语义一起变化的调用参数都放进 config，代码里只保留与 prompt 无关的基础设施参数。

## 7. 版本控制与 Label

### 7.1 版本与 label 的生命周期

**图 6-1：Prompt 版本与 label 的生命周期**

```mermaid
stateDiagram-v2
    [*] --> V1: 创建 v1 自动获得 latest
    V1 --> V1Prod: 给 v1 打上 production
    V1Prod --> V2: 新建 v2 latest 随之前移 production 不动
    V2 --> V2Prod: 验证通过 把 production 移到 v2
    V2Prod --> V1Prod: 回滚 把 production 移回 v1
    V2Prod --> V3: 继续迭代 创建 v3
    note right of V2Prod: 若 production 被设为保护 label<br/>则仅 admin 与 owner 能移动它
    V3 --> V3Prod: 发布 v3
    V3Prod --> [*]: 停用并删除 prompt
```

> 🖼️ 静态图：[PNG](diagrams/06-01-prompt-label-lifecycle.png) ｜ [SVG](diagrams/06-01-prompt-label-lifecycle.svg)



看这张图要抓住两点：`latest` 永远自动指向最新创建的版本，而 `production` 只有显式移动才会变；因此"新建版本"本身不会影响线上行为，发布与回滚都是移动 `production` 这一个动作。

### 7.2 label 解析规则（API 与 SDK 一致）

SDK 底层调用 `GET /api/public/v2/prompts/{name}`，所以下面这些规则对直接调 API 和用 SDK 同样生效：

| 你传入 | Langfuse 返回 |
|---|---|
| 不传 label 也不传 version | 带 `production` 标签的版本；没有任何版本带该标签则 404 |
| `label="staging"` | 当前带 `staging` 的版本；没有则 404，**不回退到 production 或 latest** |
| `version=3` | 版本 3，无论它有什么 label |
| 同时传 label 和 version | 400 错误，二者互斥 |

官方有意让"label 不存在"变成显式报错而不是静默回退——label 拼写错误、某环境的 label 忘了打，都会在取用瞬间暴露，而不是悄悄发错版本。配置了 fallback prompt 时由 SDK 兜底（第 8.5 节），否则错误向上抛。

查看有哪些 label：UI 的版本列表，或列取接口 `GET /api/public/v2/prompts`（可加 `?label=staging` 过滤），SDK 对应 `langfuse.api.prompts.list(...)`。

### 7.3 发布、回滚与版本对比

- **发布**：把 `production`（或你的环境 label）指到目标版本。UI 里选中版本 → "Add label" → 勾选 production；SDK/API 见第 3.3 节。
- **回滚**：把 `production` 移回旧版本即可，代码零改动。正在运行的实例会在缓存刷新后取到回滚后的版本。
- **版本对比**：UI 的 diff 视图展示两个版本间 prompt 内容与 config 的差异，用于回顾某次修改改了什么。
- **典型上线流程**（官方部署工作流）：创建新版本（自动成为 latest）→ 在开发环境或 Playground 验证 → 把 `production` 移到新版本 → 生产应用在下一次取用时自动拿到新版本 → 有问题就把 `production` 移回去。

### 7.4 保护 label 与角色权限

**保护 label（Protected labels）**：把 `production` 这类 label 标记为 protected 后，`viewer` / `member` 角色不能增删该 label（也就改不了 production 指向，且不能删除带该 label 的 prompt）；只有 `admin` / `owner` 能动。管理入口在 Project Settings → Protected Labels；`latest` 不允许被保护。可用性：Langfuse Cloud 需要 Teams add-on（Pro）或 Enterprise，自托管需要 Enterprise Edition。

**操作与角色的对应关系**（官方 RBAC 表格）：

| 操作 | 最低项目角色 |
|---|---|
| 查看 prompt | `Viewer` |
| 创建/编辑/删除 prompt；增删非保护 label | `Member`（`prompts:CUD`） |
| 增删保护 label；删除带保护 label 的 prompt；管理保护 label 列表 | `Admin` 或 `Owner`（`promptProtectedLabels:CUD`） |

> ⚠️ 保护 label 只限制 UI 操作。拥有 prompt 写权限的**项目 API key** 仍然可以移动保护 label（比如 CI 流水线里）。要按生产环境口径保管这些 secret key。

## 8. 在应用中获取 Prompt

### 8.1 基本获取与编译

**Python SDK**

```python
# text prompt：默认取 production 版本
prompt = langfuse.get_prompt("movie-critic")
compiled_prompt = prompt.compile(criticlevel="expert", movie="Dune 2")
# -> "As an expert movie critic, do you like Dune 2?"

# chat prompt：显式传 type="chat"（默认推断为 text）
chat_prompt = langfuse.get_prompt("movie-critic-chat", type="chat")
compiled_chat_prompt = chat_prompt.compile(criticlevel="expert", movie="Dune 2")
# -> [{"role": "system", ...}, {"role": "user", ...}]，可直接作为 messages 传给模型
```

**JS/TS SDK**

```ts
const prompt = await langfuse.prompt.get("movie-critic");               // 默认 production
const compiledPrompt = prompt.compile({ criticlevel: "expert", movie: "Dune 2" });

const chatPrompt = await langfuse.prompt.get("movie-critic-chat", { type: "chat" });
const compiledChatPrompt = chatPrompt.compile({ criticlevel: "expert", movie: "Dune 2" });
```

`compile()` 返回的内容直接就是模型调用的 `messages`（chat）或 content 字符串（text），不需要再做转换。访问原始模板用 `prompt.prompt` 属性。

### 8.2 按 label 或 version 获取

```python
prompt = langfuse.get_prompt("movie-critic", version=1)          # 指定版本
prompt = langfuse.get_prompt("movie-critic", label="staging")    # 指定 label
prompt = langfuse.get_prompt("movie-critic", label="latest")     # 最新版本
```

```ts
const prompt = await langfuse.prompt.get("movie-critic", { version: 1 });
const prompt2 = await langfuse.prompt.get("movie-critic", { label: "staging" });
```

直接调 API 时用查询参数：`GET /api/public/v2/prompts/movie-critic?label=production` 或 `?version=1`。解析规则见第 7.2 节的表格。

> ⚠️ SDK **不会**读取 `LANGFUSE_PROMPT_LABEL` 之类的环境变量。要按环境切换 label，自己读自己的环境变量再显式传入，如 `langfuse.get_prompt("my-prompt", label=os.environ["PROMPT_LABEL"])`。

**图 6-2：应用运行时获取 Prompt 的完整路径**

```mermaid
sequenceDiagram
    autonumber
    participant App as 应用服务
    participant SDK as Langfuse SDK
    participant Cache as SDK 本地缓存
    participant API as Langfuse API
    App->>SDK: get_prompt("movie-critic")
    SDK->>Cache: 检查缓存 TTL 默认 60 秒
    alt 缓存命中且未过期
        Cache-->>SDK: 返回缓存副本
        SDK-->>App: prompt 对象 零网络请求
    else 缓存未命中或已过期
        SDK->>API: GET /api/public/v2/prompts/movie-critic?label=production
        Note over API: 服务端另有 Redis 缓存 未命中再查数据库
        API-->>SDK: prompt 对象
        SDK->>Cache: 写入缓存
        SDK-->>App: prompt 对象
    end
    App->>App: compile 填入变量
    App->>App: 用编译结果调用模型 并把 prompt 挂到 generation
```

> 🖼️ 静态图：[PNG](diagrams/06-02-prompt-fetch-path.png) ｜ [SVG](diagrams/06-02-prompt-fetch-path.svg)



看这张图要注意第 3 步：缓存未过期时完全不发生网络请求，这就是"prompt 管理不给应用加延迟"的机制来源；也意味着更新 prompt 后，最长要等一个 TTL 周期才会在应用里生效。

### 8.3 客户端缓存

- **默认 TTL 60 秒**。过期后采用 stale-while-revalidate：立即返回旧值，同时在后台异步拉新并更新缓存，不阻塞应用。
- **开发环境想要"改了立刻生效"**：把 `cache_ttl_seconds` / `cacheTtlSeconds` 设为 `0` 禁用缓存，每次调用都请求 API（官方建议仅限非生产环境）；常与 `label="latest"` 搭配。

```python
prompt = langfuse.get_prompt("movie-critic", cache_ttl_seconds=0, label="latest")
```

```ts
const prompt = await langfuse.prompt.get("movie-critic", { cacheTtlSeconds: 0, label: "latest" });
```

官方用禁用缓存的基准测试测过首次获取的开销：1000 次顺序请求（Langfuse Cloud，含网络延迟）平均约 39 毫秒，P99 约 69 毫秒——对绝大多数应用，冷启动时的一次取用完全可接受。

### 8.4 重试与超时

获取 prompt 的网络请求默认**重试 2 次、超时 5 秒**（客户端级默认值，可用 `timeout` 参数或 `LANGFUSE_TIMEOUT` 环境变量全局调整），并可按次覆盖：

```python
prompt = langfuse.get_prompt("movie-critic", max_retries=3, fetch_timeout_seconds=3)
```

```ts
const prompt = await langfuse.prompt.get("movie-critic", { maxRetries: 5, fetchTimeoutMs: 5000 });
```

> ⚠️ JS/TS SDK v5 对 prompt 请求默认用 60 秒超时；**v6 改为与 Python 一致的 5 秒客户端默认值**。从 v5 升级后如果依赖旧的宽松超时，需要显式设置 `fetchTimeoutMs`。

### 8.5 保证可用性：启动预取与 fallback prompt

`get_prompt()` / `prompt.get()` 只在一种情况下会抛异常：**本地没有任何可用缓存（新实例首次取用）且网络请求最终失败**。已在运行的应用靠缓存天然免疫 Langfuse 故障。若要求 100% 可用，官方给出两条路：

**方案一：启动时预取，取不到就拒绝启动。** 服务启动最前面拉一次所需 prompt，失败则 `sys.exit(1)` / `process.exit(1)`，让编排系统换一个实例或报警，而不是带着空缓存上线。

**方案二：提供 fallback prompt。** 获取失败且无缓存时，SDK 返回你内置的模板：

```python
# text prompt 的 fallback 是字符串；chat prompt 的 fallback 是 message 数组
prompt = langfuse.get_prompt("movie-critic", fallback="Do you like {{movie}}?")
chat_prompt = langfuse.get_prompt(
    "movie-critic-chat",
    type="chat",
    fallback=[{"role": "system", "content": "You are an expert on {{movie}}"}],
)

prompt.is_fallback  # True 表示这次拿到的是 fallback
```

JS/TS SDK 对应写法是 `prompt.get("movie-critic", { fallback: "Do you like {{movie}}?" })`，返回对象上的 `prompt.isFallback` 同样标识是否用了 fallback。两个补充事实：fallback 模板同样支持 `{{变量}}`，照常用 `compile()` 编译；**fallback 产生的调用不会与任何 Langfuse prompt 版本建立关联**（第 9 节），指标统计里不会出现这批 generation。官方同时强调这套机制"通常用不上"——prompt API 本身高可用且有状态页监控，多数应用只需接受冷启动时一次取用的延迟。

## 9. 关联 Trace：按版本看指标

Prompt 管理本身只告诉你"发了什么版本"；要知道"哪个版本表现更好"，必须把 prompt 挂到 generation 上。挂接后：trace 详情页的 generation 会高亮所用 prompt（如 `movie-critic - v3`），可点击跳转；prompt 详情页出现 **Linked Generations**（关联调用）标签页；**Metrics** 标签页按版本聚合指标——generation 数量、延迟中位数、输入/输出 token 中位数、成本中位数、score 中位数、首次/末次调用时间，这就是按 prompt 版本做效果对比的数据来源。

### 9.1 Python SDK：把 prompt 传给 generation

三种埋点方式都支持 `prompt` 参数（埋点基础见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)）：

```python
from langfuse import observe, get_client

langfuse = get_client()

# 装饰器：先取 prompt，再挂到当前 generation
@observe(as_type="generation")
def nested_generation():
    prompt = langfuse.get_prompt("movie-critic")
    langfuse.update_current_generation(prompt=prompt)

# 上下文管理器：创建时直接带上 prompt
with langfuse.start_as_current_observation(
    as_type="generation", name="movie-generation", model="gpt-4o", prompt=prompt,
) as generation:
    generation.update(output="LLM response")

# 手动 observation：同样传 prompt=prompt，最后记得 generation.end()
```

**一次上下文里多个 generation 共用同一 prompt** 时，用 `propagate_attributes(prompt=prompt)` 一次性传播（要求 Python SDK 4.14.0+）；这也适用于由第三方插桩（如 LiteLLM 的 OpenTelemetry 集成）替你创建 generation 的场景。若某个 generation 显式设置了自己的 prompt，则覆盖传播值。

**OpenAI 集成**：给 `chat.completions.create()` 加一个 `langfuse_prompt=prompt` 参数即可完成挂接：

```python
from langfuse.openai import openai

openai.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": compiled_prompt}],
    langfuse_prompt=prompt,
)
```

### 9.2 JS/TS SDK：三种写法

```ts
import { observe, updateActiveObservation, startActiveObservation, startObservation } from "@langfuse/tracing";

// observe 包装：把 prompt 挂到当前 generation
const callLLM = async (input: string) => {
  const prompt = await langfuse.prompt.get("my-prompt");
  updateActiveObservation({ prompt }, { asType: "generation" });
  return await invokeLLM(input);
};
export const observedCallLLM = observe(callLLM);

// 上下文管理器与手动 observation：generation.update({ prompt }) 或创建时传 { prompt }
startActiveObservation("llm", async (generation) => {
  const prompt = await langfuse.prompt.get("my-prompt");
  generation.update({ prompt });
}, { asType: "generation" });

startObservation("llm", { prompt }, { asType: "generation" });
```

**OpenAI 集成**通过包装参数挂接：

```ts
import { observeOpenAI } from "@langfuse/openai";

const langfusePrompt = await langfuse.prompt.get("prompt-name");
const client = observeOpenAI(new OpenAI(), { langfusePrompt });
```

其余集成（LangChain 的 metadata 键 `langfuse_prompt` / `langfusePrompt`、Vercel AI SDK 的 `experimental_telemetry.metadata.langfusePrompt = fetchedPrompt.toJSON()`）遵循同样思路：把获取到的 prompt 对象塞进插桩层约定的位置。

> ⚠️ 使用了 fallback prompt 的调用不会建立任何 prompt 关联——指标对比时这批流量不计入任何版本。

## 10. Playground 调试

Playground 是 Langfuse UI 里的 prompt 试验台，不用写代码就能迭代 prompt 与模型参数：

- **并排对比**：开多个窗口各跑一个变体，每个窗口有独立的模型设置、变量、tool 定义与占位符，可 "Run All" 一次全部执行后对比输出。
- **打开已有 prompt**：从 Prompt Management 直接进入，填好变量即可运行；调好后 "Save as prompt" 存回——同名即新版本。
- **从 generation 反向打开**：在 trace 里选中一个 generation，Add to → Playground，用当时的消息与模型参数重跑，方便复盘线上问题。
- **tool calling 与结构化输出**：支持定义带 JSON schema 的工具并用 mock 响应测试，也支持强制 JSON schema 的输出格式；工具定义与 schema 可存进项目复用。变量面板自动识别 `{{variable}}`，填值运行。

**前提——LLM connection**：Playground（以及 LLM-as-a-judge 评估、Topics）调用模型走的是 Langfuse 里配置的 LLM connection，不是你应用里的 key。在 Organization Settings 或 Project Settings → LLM Connections 添加（支持 OpenAI、Azure OpenAI、Anthropic、Google AI Studio、Vertex AI、Amazon Bedrock 等适配器；兼容 OpenAI 协议的第三方如 Mistral 可走 OpenAI 适配器）。高级 provider 参数（如 `reasoning_effort`）在 Playground 模型选择的 "Additional Options" 里按连接配置。注意两点：LLM connection **不影响** trace 的 token 成本核算（成本由模型定义推断）；连接的 base URL 会做 SSRF 校验，内网地址会被拒绝（Cloud 强制且不可放宽，自托管可用白名单环境变量放行）。

## 11. 实验与 A/B 测试

### 11.1 用 label 做线上 A/B

做法：给同一 prompt 的两个版本分别打上自定义 label（如 `prod-a`、`prod-b`），应用侧按比例随机取用，并把每次调用挂上对应 prompt 版本。Langfuse 自动按版本聚合延迟、token、成本与评分指标。

**图 6-3：用 label 做 Prompt A/B 测试**

```mermaid
flowchart TB
    APP["应用服务"] --> FETCH["按 label 获取两个变体<br/>get_prompt label=prod-a<br/>get_prompt label=prod-b"]
    FETCH --> SPLIT{"应用代码随机分流<br/>例如各 50%"}
    SPLIT --> GENA["generation 使用 v12"]
    SPLIT --> GENB["generation 使用 v13"]
    GENA --> TA["trace 与 score 记录 A 组"]
    GENB --> TB["trace 与 score 记录 B 组"]
    TA --> M["Prompt Metrics 页签<br/>按版本对比"]
    TB --> M
```

> 🖼️ 静态图：[PNG](diagrams/06-03-prompt-ab-test.png) ｜ [SVG](diagrams/06-03-prompt-ab-test.svg)



看图要点：分流发生在应用代码里，Langfuse 只负责两个 label 的解析与挂接后的指标聚合；对比的可信度取决于 generation 是否真的挂上了 prompt（第 9 节）。

**Python SDK**

```python
import random
from langfuse.openai import openai

prompt_a = langfuse.get_prompt("my-prompt-name", label="prod-a")
prompt_b = langfuse.get_prompt("my-prompt-name", label="prod-b")
selected_prompt = random.choice([prompt_a, prompt_b])
response = openai.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": selected_prompt.compile(variable="value")}],
    langfuse_prompt=selected_prompt,  # 挂到 generation，A/B 指标的前提
)
```

**JS/TS SDK**

```ts
import { observeOpenAI } from "@langfuse/openai";

const promptA = await langfuse.prompt.get("my-prompt-name", { label: "prod-a" });
const promptB = await langfuse.prompt.get("my-prompt-name", { label: "prod-b" });
const selectedPrompt = Math.random() < 0.5 ? promptA : promptB;
const openai = observeOpenAI(new OpenAI());
const completion = await openai.chat.completions.create({
  model: "gpt-3.5-turbo",
  messages: [{ role: "user", content: selectedPrompt.compile({ variable: "value" }) }],
  langfusePrompt: selectedPrompt,
});
```

官方对适用场景的提醒：A/B 测试适合**已有量化成功指标、输入多样、能承受一定波动**的应用（典型是消费级产品），或已经在数据集上充分测试过、想先小流量灰度（canary）再全量的场景。

### 11.2 与数据集实验的分工

线上 A/B 看真实流量下的表现；**数据集上的实验（Experiments）**则是在固定题集上对比 prompt 版本，成本低、可回归、能进 CI。改一版 prompt 后的标准路径是：先在 Playground 快试 → 跑数据集实验回归 → 再用 label 灰度上线。实验的完整流程（Dataset、运行实验、对比 baseline、CI 门禁）见[《08 · 数据集与实验》](08-experiments-数据集与实验.md)，score 指标体系见[《07 · 评估体系》](07-evaluation-评估体系.md)。

## 12. 文件夹、Webhook、GitHub 与 n8n

- **文件夹（Folders）**：prompt 名称里加斜杠即产生虚拟文件夹（如 `onboarding/welcome-email`），UI 按 `/` 分段展示，用于按功能/团队组织 prompt 库。仅是组织手段，获取时仍用完整名称。
- **Prompt Webhook**：在 Prompts → Automations 里创建。可监听 prompt-version 的 `created`（新版本）、`updated`（label 或 tags 变化，会触发两个事件：一版得标、一版失标）、`deleted`。请求头带 HMAC 签名 `x-langfuse-signature: t=<timestamp>,v1=<signature>`（创建时给 Signing Secret），处理端需返回 2xx 并保持幂等——Langfuse 对失败投递按指数退避重试。也可选择 Slack 通知（OAuth 授权后选频道）或 PagerDuty 变更时间线。
- **GitHub 集成**：两种形态。其一，**Repository Dispatch**：在 Automations 里配置 Dispatch URL、事件类型与 GitHub token，prompt 每次变更触发你的 GitHub Actions（payload 从 `github.event.client_payload.prompt.*` 取名称、版本、label，可只在带 production 时部署）。其二，**同步到仓库**：自建 webhook 服务端接收 prompt-version 事件后把 prompt 提交进仓库。同步是**单向**的（Langfuse → GitHub）；要把 Git 侧评审过的改动写回 Langfuse，让 CI 调 `POST /api/public/v2/prompts`。
- **n8n 节点**：社区维护的 `@langfuse/n8n-nodes-langfuse`，自托管 n8n 经 Community Nodes 安装、n8n Cloud 直接搜索 Langfuse，可在工作流里取用项目 prompt。
- **智能体访问**：让编码智能体读取、创建、迁移 prompt、调整 label，三条路——装 Agent Skill（会 shell 的智能体，走 CLI）、接 Langfuse MCP server（不能装工具的智能体）、CI 脚本直接用 CLI 或 Public API。

## 13. Skill 管理

Skill 是给 agent 的任务说明书：一个必选的 `SKILL.md`（YAML frontmatter + Markdown 指令），加可选的附属文件（参考文档、脚本）。遵循开放的 Agent Skills 格式（agentskills.io）。

**图 6-4：Prompt 与 Skill 的结构和加载方式对比**

```mermaid
flowchart TD
    subgraph PROMPT["Prompt：编译进每次模型调用"]
        P1["单段 text 或一组 chat message"] --> P2["含双花括号变量"]
        P2 --> P3["SDK 获取 客户端缓存"]
        P3 --> P4["compile 后放进 messages"]
    end
    subgraph SKILL["Skill：按需渐进加载"]
        S1["SKILL.md 带 name 与 description"] --> S2["附属文件 参考文档与脚本"]
        S2 --> S3["CLI 安装为本地目录<br/>或 API 按清单取文件"]
        S3 --> S4["agent 判断需要时才读取"]
    end
    P4 --> RUN["同一次 agent 运行中两者可并用"]
    S4 --> RUN
```

> 🖼️ 静态图：[PNG](diagrams/06-04-prompt-vs-skill.png) ｜ [SVG](diagrams/06-04-prompt-vs-skill.svg)



看图要点：两者的交付路径完全不同——prompt 是"取回即全文进上下文"，skill 是"先见到名字与描述，agent 觉得相关才逐步读文件"（progressive disclosure）。

> 💡 状态说明：Skill 管理 2026-11-03 随 changelog 上线，Cloud 各套餐可用，**自托管需要 Langfuse v4.73.0+**；本文核对时官方文档将其列为正式功能（未标 beta），但 skill tracing 使用到的部分 SDK 辅助函数官方文档称为 preview。注意官方页面之间口径并不一致：文档总览页（docs.md）写的是 Skill Management "currently in beta"，而 skill-management 各功能页与 changelog 均按正式功能描述——本文以功能页口径为准。

### 13.1 结构：SKILL.md 与 frontmatter

```markdown
---
name: refund-policy
description: Review refund requests and explain eligibility. Use when a customer asks for a refund.
---

# Handle a refund request
1. Find the customer's order and purchase date.
2. Read [the eligibility rules](references/eligibility.md).
3. Explain the outcome and the next step to the customer.
```

- `name`：在 Langfuse 项目里标识该 skill（必填）；`description`：告诉 agent 这个 skill 做什么、何时用（必填），是 agent 决定是否加载的依据。其余 frontmatter 字段 Langfuse 原样保留，如何解释（如 `allowed-tools`）由你的 agent 框架决定。
- **一个版本 = 全部文件**。skill 里任何一个文件变化，整个 skill（所有文件）产生一个新版本。
- API 返回的**清单（manifest）**包含 name、description、version 与文件列表；每个文件有 `path` 和内容哈希 `sha256Hash`。

### 13.2 硬性限制（以官方文档为准）

| 资源 | 限制 |
|---|---|
| 每版本文件数 | 最多 200 个（含根 `SKILL.md`） |
| 每版本文件总内容 | 最多 1,000,000 UTF-8 字节 |
| 文件路径 | 相对 POSIX 路径，最长 512 字符；不允许重复、绝对路径、反斜杠、`.` / `..` 段 |
| 文件类型 | 仅支持的文本扩展名（`.md`、`.txt`、`.json`、`.yaml`、`.py`、`.sh` 等）；不支持二进制与无扩展名文件 |
| Skill 名称 | 1–64 字符：小写字母、数字、单个连字符；不得以连字符开头/结尾或连续连字符 |
| description | 1–1024 字符 |
| Tags | 每个 skill 最多 50 个，每个 1–100 字符 |
| 本地 ZIP 导入 | 解压前每个 ZIP 最大 3 MiB |
| 内容拉取 | 每请求 1–50 个内容哈希，合计最多 10,000,000 UTF-8 字节 |

Agent Skills 格式本身允许二进制资源，Langfuse 目前只收文本文件。

### 13.3 创建与版本管理

三条入口效果一致；**发布只自动打 `latest`，`production` 要另打**。

- **UI**：Skills → New skill（从零写或导入文件/文件夹/ZIP）；对已有版本点 Edit 出草稿，改完 Publish，确认文件 diff 后 Create version。版本只读；frontmatter 的 `name` 不变则追加版本，改成新名字则创建独立 skill（从版本 1 重新开始）。
- **CLI**：把 skill 放进一个含根 `SKILL.md` 的文件夹，然后推送：

```bash
npm install -g @langfuse/cli
langfuse skills push ./skill_name --label production
```

  文件与最新已存版本完全一致时复用该版本，否则创建新版本。

- **SDK / API**：

```python
from langfuse import get_client
from langfuse.api.skills import SkillVersionFileInput

langfuse = get_client()
skill = langfuse.api.skills.create_version(files=[
    SkillVersionFileInput(path="SKILL.md", content="---\nname: skill_name\ndescription: ...\n---\nInstructions"),
])
langfuse.api.skills.set_labels(skill.name, skill.version, labels=["production"])  # 发布只给了 latest，production 要另打
```

```bash
# 创建版本（POST 全量文件；省略某文件即从新版本中移除）
curl --request POST "$LANGFUSE_BASE_URL/api/public/skills" \
  --header "Authorization: Bearer $LANGFUSE_SECRET_KEY" \
  --header "langfuse-project-id: $LANGFUSE_PUBLIC_KEY" \
  --header "Content-Type: application/json" \
  --data '{"files": [{"path": "SKILL.md", "content": "..."}], "commitMessage": "Update"}'

# 回滚/发布：把 production 移到版本 2（PATCH 会替换该版本的用户 label）
curl --request PATCH "$LANGFUSE_BASE_URL/api/public/skills/skill_name/versions/2" \
  -H "Authorization: Bearer $LANGFUSE_SECRET_KEY" \
  -H "langfuse-project-id: $LANGFUSE_PUBLIC_KEY" \
  -H "Content-Type: application/json" \
  -d '{"labels":["production"]}'
```

label 解析规则与 prompt 完全一致：默认取 `production`；指定不存在的 label 返回 404 不回退；label 与 version 互斥。

### 13.4 加载到 Agent

**CLI 安装（文件落盘）**：agent 直接读本地目录，加载不走网络。

```bash
langfuse skills install skill_name --label production   # 默认装到 .agents/skills/skill_name/
langfuse skills install skill_name --version 2          # 钉住固定版本
langfuse skills install --tag tag                       # 按标签批量安装
langfuse skills install                                 # 按 lockfile 恢复
langfuse skills update                                  # 更新到已存 label 当前指向的版本
```

CLI 会维护 `langfuse-skills.lock`（在安装目录或工作目录查找），记录解析到的版本；安装命令本身**不会**让模型使用 skill——还要配置 agent 框架读取该目录。移动 label 后已安装文件不变，直到执行 `langfuse skills update`。

**SDK / API 取回（每次都是网络请求）**：

```python
skill = langfuse.api.skills.get("skill_name", label="production", include_content=True)
instructions = next(f.content for f in skill.files if f.path == "SKILL.md")
```

```ts
const skill = await langfuse.api.skills.get("skill_name", { label: "production", includeContent: true });
const instructions = skill.files.find((f) => f.path === "SKILL.md")?.content;
```

按需取文件的 API 模式：先不带 `includeContent` 拿 manifest，再对需要的文件按 `sha256Hash` 拉内容（`GET /api/public/skills/files/content`，`sha256Hashes` 最多 50 个，务必 URL 编码）。官方建议**按哈希缓存文件内容**跨请求复用——这正是弥补 skill 无客户端缓存的方式。一次运行期间固定用同一个 version，保证指令与附属文件来自同一修订。

### 13.5 Skill 与 trace 关联

安装/取回 skill 本身**不产生任何 trace 记录**，需要在 agent 埋点中显式上报两类信息：

- **可用 skill 列表**（available skills）：挂到模型调用或 skill 加载工具的 observation 上，声明"这次运行模型能用哪些 skill 的哪些版本"。原始 OpenTelemetry 属性为 JSON 字符串：`langfuse.observation.skills_available = "[{\"name\":\"skill_name\",\"version\":2}]"`。
- **实际加载**（loaded skill）：Langfuse 从成功执行、非空输出、且输入能对应到可用列表的工具调用里识别。已识别的工具名与输入：`loadSkill` / `skill` / `Skill`（`name` 或 `skill` 参数指向根 SKILL.md）、`skill_read`（`skillName` + 相对 `path`）、`readFile` / `Read`（`path` 或 `file_path` 中包含 skill 名目录段，如 `.agents/skills/skill_name/SKILL.md`）。

Python SDK 提供 discovery 与传播辅助（preview）：

```python
from langfuse import Langfuse, discover_skills, propagate_attributes

skills = discover_skills(dir=".agents/skills")            # 读安装目录与 langfuse-skills.lock
langfuse = Langfuse(skills={"available": skills})

with propagate_attributes(attach_skills=True):            # 给范围内所有 observation 附上列表
    run_agent()
```

JS/TS SDK 对应 `discoverSkills`（来自 `@langfuse/otel/node`）、`LangfuseSpanProcessor({ skills: { available: skills } })` 与 `propagateAttributes({ attachSkills: true }, () => runAgent())`。手工取回的场景改传 `skills_available=[{"name": skill.name, "version": skill.version}]`（JS：`skillsAvailable`）。和普通客户端一样，长生命周期应用退出时要关闭客户端（Python 调 `langfuse.shutdown()`，JS/TS 调 `await sdk.shutdown()`），否则缓冲里的事件可能丢失，flush 的规则见[《03》](03-tracing-埋点指南.md)第 13 节。

trace 里选中 generation 打开 Preview → Skills 可见可用列表与请求情况；skill 版本的 **Usage** 页签聚合 available/loaded 次数与逐文件加载统计。

### 13.6 Skill 与 Prompt 的取舍

已把 agent 指令存成 prompt 的存量工作流可以继续用（版本、label、trace 关联都照旧）；要升级成 skill 时，把内容导出为含根 `SKILL.md` 的文件夹、补上 `name`/`description` frontmatter、保持附属文件的相对链接，再发布为 skill——skill 的版本号与 label 是**全新独立**的，不继承原 prompt 的版本历史。

## 14. 从硬编码 Prompt 迁移：命名与模板最佳实践

### 14.1 迁移动作与范围

把代码里的 prompt 字符串搬进 Langfuse 有两条路：写脚本批量调 `POST /api/public/v2/prompts`（适合量大或进 CI），或安装 Langfuse Agent Skill / MCP 后让编码智能体自动扫描迁移。官方特别提醒一点：**Langfuse 只识别自己的 `{{variable}}`、`@@@langfusePrompt:...@@@` 与 message placeholder 三种语法**。若原代码用的是别的模板语法（如 Python f-string、`{variable}` 单括号），迁移时要先统一成 Langfuse 语法，否则运行时不会替换。

### 14.2 Langfuse 模板引擎的边界

`compile()` 只做双花括号替换——没有条件、循环、过滤器。官方 FAQ 给出的三条路及其取舍：

| 方案 | 适用 | 代价 |
|---|---|---|
| 原生变量 + 代码内逻辑 | 子 prompt 按运行时条件二选一/多选一 | 逻辑写在代码里；Playground 与 UI 实验不会自动解析 |
| Prompt 引用（composability） | 公共片段固定复用 | 不支持动态选择 |
| 外部模板库（Jinja2 / Liquid 等） | 单模板内需要 if / for / filter | 把模板**原样**存进 Langfuse（不要用 `{{}}` 变量），取回后用 `prompt.prompt` 拿原始字符串自行渲染；UI 不再自动检测变量、Playground 不能直接试跑、UI 内实验不可用（SDK 实验仍可） |

选择建议（依据官方 FAQ 的取舍表）：能用原生变量解决的不要上外部模板；条件选择优先用"代码里选好再传变量"；确实需要复杂模板逻辑时再引入 Jinja/Liquid，并接受调试体验的降级。

### 14.3 什么做成变量，什么保持硬编码

- **做成变量**：随请求变化的运行时数据——用户输入、检索到的上下文、用户名/订单号这类实体。它们本来就不该写死在指令里。
- **留在 prompt 内容里**：给模型的行为指令、语气、格式要求——这些是要被非工程角色反复打磨的对象，正是放进 Langfuse 管理的部分。
- **留在代码里**：与 prompt 语义无关的调用基础设施（重试、超时、鉴权、prompt 与无关的组装逻辑），不要为了"可配置"塞进模板。

### 14.4 命名规范

- **prompt 名**：用斜杠分文件夹组织，按"域/用途"命名（如 `support/reply-zh`、`onboarding/welcome-email`）；名称要稳定，代码依赖它取用。
- **label**：环境用 `production` / `staging`；A/B 用 `prod-a` / `prod-b`；租户用 `tenant-1` 这类前缀。label 一旦被代码引用就成为了接口，改名等于破坏调用方。
- **skill 名**：受硬性规则约束（小写字母/数字/单连字符，1–64 字符），frontmatter `name` 是版本的归属键，改名即新 skill。
- **tags**：跨版本业务分类（`support`、`billing`），不要把环境信息放进 tags——环境归属是 label 的职责。

## 15. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 生产代码默认按 `production` label 取 prompt，不依赖 `latest` | 默认行为就是取 production；latest 会随每次保存立即变化 | 版本控制文档、label 404 FAQ |
| 2 | 代码只引用 label，不写死版本号 | 发布、回滚、灰度都不改代码 | concepts 部署工作流 |
| 3 | 把模型参数、tools、JSON schema 放进 prompt config | 与 prompt 一起版本化、一起回滚 | config 文档 |
| 4 | 每个 prompt 版本上线前先在 Playground 试跑、再跑数据集实验 | 线上 A/B 成本高，回归问题应提前拦截 | Playground、A/B 文档 |
| 5 | 所有 LLM 调用挂上 prompt 对象（`prompt=` / `langfuse_prompt=`） | 没有关联就没有按版本的指标与评估 | link-to-traces 文档 |
| 6 | 生产环境保留客户端缓存（默认 60 秒 TTL）；仅开发环境 `cache_ttl_seconds=0` | 缓存带来零延迟与故障免疫 | caching 文档 |
| 7 | 新实例启动时预取 prompt，失败即退出；关键服务再配 fallback | 消除冷启动 + Langfuse 不可用叠加的极端故障 | guaranteed-availability 文档 |
| 8 | 服务型应用注意 JS SDK v6 超时默认值变为 5 秒 | v5 是 60 秒，升级后行为变化 | 重试与超时 FAQ |
| 9 | 保护 `production` label（Enterprise/Teams），并管好有 prompt 写权限的 API key | 防误改；但 API key 可绕过保护 | 保护 label 文档与 FAQ |
| 10 | prompt 库用斜杠文件夹 + tags 组织；label 只表达环境/实验/租户 | 检索效率与语义不混淆 | folders 文档、concepts |
| 11 | 迁移旧 prompt 时统一为 Langfuse 三种动态语法 | 其它模板语法不会被替换 | get-started、FAQ |
| 12 | skill 按哈希缓存文件内容，一次运行固定一个版本 | SDK 不缓存 skill；跨版本混用文件会错乱 | skill 概念与 get-started |
| 13 | 发布 skill 后显式打 `production`，CI 安装靠 lockfile + `skills update` | 发布只自动给 `latest`；label 移动不会自动更新已装文件 | skill 版本控制文档 |
| 14 | 在 agent 埋点中上报可用 skill 列表并给加载工具记录输入输出 | 安装/取回本身不进 trace | skill tracing 文档 |

## 16. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 改了 prompt，应用还是旧版本 | SDK 缓存 TTL 60 秒，过期后还要两次取用才换新 | 等待刷新；开发环境设 `cache_ttl_seconds=0` + `label="latest"` |
| 获取 prompt 报 404 提示 label 不存在 | 没有任何版本带该 label（拼错或忘了打），不回退 production | 核对 label（UI 版本表或 `api.prompts.list`），或配 fallback |
| 传了 label 又传 version 报错 | 二者互斥，API 返回 400 | 只传其一 |
| JS SDK v6 里 `langfuse.getPrompt` 报不存在 | v6 移除顶层别名 | 改用 `langfuse.prompt.get` / `prompt.create` / `prompt.update` |
| 用了 fallback 的调用没出现在版本指标里 | fallback 不建立 prompt 关联 | 属预期行为；排查可用 `is_fallback` / `isFallback` 识别 |
| `member` 改不了 production | label 被设为保护 label | 让 admin/owner 操作，或调整保护配置（`latest` 不可保护） |
| chat prompt 取出来不是 message 数组 | 获取时未显式传 `type="chat"`（默认按 text 推断） | 显式传 `type`；官方文档未描述省略时的具体报错，建议始终显式 |
| Playground 里 Jinja 模板不能试跑、变量列表为空 | Playground 与变量检测只认 Langfuse 原生 `{{}}` 语法 | 原生语法或从 trace 打开 Playground 手动填值；实验走 SDK |
| 引用的子 prompt 在运行时没被解析 | 引用标签格式错误，或想动态选择（引用不支持条件） | 核对引用标签格式（`@@@langfusePrompt:name=...` 加 `\|label=...`）；动态选择改用变量传值 |
| prompt 更新后 webhook 没触发 | label/tags 变化的 `updated` 事件会发两个事件，处理端须幂等 | 检查事件过滤与 handler 的 2xx 返回、签名校验 |
| skill 上传被拒 | 缺根 `SKILL.md`、frontmatter 缺 `name`/`description`、超文件数/大小/扩展名限制 | 对照第 13.2 节限制表逐项检查 |
| `push` 之后拉取报 404 production 不存在 | API/CLI 发布只自动打 `latest` | `set_labels` / PATCH 打 `production`，或 push 时带 `--label production` |
| 已安装的 skill 没更新 | 移动 label 不改变已安装文件 | 运行 `langfuse skills update`；钉版本的不受影响 |
| trace 里看不到 skill 信息 | 未上报可用列表，或加载工具名/输入不在识别范围 | 按 13.5 节挂 `skills_available`，工具调用记录输入输出 |
| 拉取 skill 文件内容失败 | 哈希与 manifest 不同源、URL 未编码 base64、超过 50 个哈希 | 同一凭据取 manifest；`--data-urlencode`；分批请求 |

## 参考来源

- [Prompt and Skill Management Overview](https://langfuse.com/docs/prompt-and-skill-management/overview)
- [Prompt and Skill Management Concepts](https://langfuse.com/docs/prompt-and-skill-management/concepts)
- [Prompt Management Overview](https://langfuse.com/docs/prompt-management/overview)
- [Get Started with Prompt Management](https://langfuse.com/docs/prompt-management/get-started)
- [Prompt Management Troubleshooting and FAQ](https://langfuse.com/docs/prompt-management/troubleshooting-and-faq)
- [Variables in Prompts](https://langfuse.com/docs/prompt-management/features/variables)
- [Message Placeholders in Chat Prompts](https://langfuse.com/docs/prompt-management/features/message-placeholders)
- [Prompt Composability](https://langfuse.com/docs/prompt-management/features/composability)
- [Prompt Config](https://langfuse.com/docs/prompt-management/features/config)
- [Prompt Version Control](https://langfuse.com/docs/prompt-management/features/prompt-version-control)
- [Caching of Prompts in Client SDKs](https://langfuse.com/docs/prompt-management/features/caching)
- [Guaranteed Availability](https://langfuse.com/docs/prompt-management/features/guaranteed-availability)
- [Link Prompts to Traces](https://langfuse.com/docs/prompt-management/features/link-to-traces)
- [A/B Testing of LLM Prompts](https://langfuse.com/docs/prompt-management/features/a-b-testing)
- [LLM Playground](https://langfuse.com/docs/prompt-management/features/playground)
- [Prompt Folders](https://langfuse.com/docs/prompt-management/features/folders)
- [Webhooks & Slack Integration](https://langfuse.com/docs/prompt-management/features/webhooks-slack-integrations)
- [GitHub Integration for Langfuse Prompts](https://langfuse.com/docs/prompt-management/features/github-integration)
- [n8n Node for Langfuse Prompt Management](https://langfuse.com/docs/prompt-management/features/n8n-node)
- [Agentic Prompt Management](https://langfuse.com/docs/prompt-management/features/agentic-access)
- [Skill Management Overview](https://langfuse.com/docs/skill-management/overview)
- [Get Started with Skill Management](https://langfuse.com/docs/skill-management/get-started)
- [Skill Version Control](https://langfuse.com/docs/skill-management/version-control)
- [Link Skills to Langfuse Traces](https://langfuse.com/docs/skill-management/tracing)
- [LLM Connections](https://langfuse.com/docs/administration/llm-connection)
- [Can I use Jinja, Liquid, or other templating libraries with Langfuse prompts?](https://langfuse.com/faq/all/using-external-templating-libraries)
- [How to configure retries and timeouts when fetching prompts?](https://langfuse.com/faq/all/error-handling-and-timeouts)
- [What happens when I fetch a prompt with a label that does not exist?](https://langfuse.com/faq/all/prompt-label-not-found)
- [I'm not seeing the latest version of my prompt. Why?](https://langfuse.com/faq/all/old-prompt-version-caching)
- [Which roles can edit prompts and change prompt labels?](https://langfuse.com/faq/all/who-can-edit-prompts-and-labels)
- [How do I list prompts with a specific label?](https://langfuse.com/faq/all/list-prompts-by-label)
- [Can I dynamically select which sub-prompt to embed based on a condition?](https://langfuse.com/faq/all/conditional-prompt-embedding)
- [Can I manage agent skills with Langfuse Prompt Management?](https://langfuse.com/faq/all/managing-skills-with-prompt-management)
- [What are the Skill Management limits and how do I troubleshoot issues?](https://langfuse.com/faq/all/skill-management-limits-and-troubleshooting)
- [How do I link prompts with traces in Langfuse?](https://langfuse.com/faq/all/link-prompt-management-with-tracing)
- [Python SDK v4 → v5](https://langfuse.com/docs/observability/sdk/upgrade-path/python-v4-to-v5)
- [JS/TS SDK v5 → v6](https://langfuse.com/docs/observability/sdk/upgrade-path/js-v5-to-v6)
- [Deprecated API & SDK method migration](https://langfuse.com/faq/all/deprecated-api-migration)
- [Changelog: Skill Management in Langfuse](https://langfuse.com/changelog/2026-11-03-skill-management)
