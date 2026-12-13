# 13 · 最佳实践与避坑手册

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[12 · API、CLI、MCP 与智能体访问](12-api-API-CLI-MCP与智能体访问.md) ｜ **下一章**：无，回到 [README](README.md)

## 本章导读

1. 怎么用这本手册
2. 十条总原则
3. Tracing 最佳实践
4. 多智能体系统的埋点规则
5. 评估最佳实践
6. 数据集与实验最佳实践
7. Prompt 与 Skill 管理最佳实践
8. 安全与隐私
9. 性能、可靠性与成本
10. 环境与发布策略
11. 从 v3 迁移到 v4：检查单
12. 上线路线图：第一天、第一周、第一个月
13. 上线前检查清单
14. 反模式与避坑速查

---

## 1. 怎么用这本手册

这一篇是整套文档的“总纲”。前面各章讲的是**怎么用**，这一章讲的是**怎么用对**。内容全部提炼自 Langfuse 官方文档、官方 FAQ 和官方 [Agent Skill](https://github.com/langfuse/skills) 内置的工作流规范，每条都标了出处。

三种用法：

- **刚开始接入**：先看第 2 节的总原则和第 12 节的上线路线图，知道每一步该做什么、做到什么程度。
- **已经在用，想查某个具体问题**：直接跳到对应主题的表格，或者看第 14 节的反模式速查。
- **准备从 v3 升到 v4**：直接看第 11 节的迁移检查单。

## 2. 十条总原则

| # | 原则 | 一句话解释 | 详见 |
|---|---|---|---|
| 1 | **先追踪，再监控，再数据集，再实验与评估** | 这是官方的 AI Engineering Loop。trace 结构没做好，后面的评估和仪表盘都建不起来 | 第 3 节、[《01》第 8 节](01-overview-概述与核心概念.md) |
| 2 | **把 trace 的结构当成 API 来设计** | evaluator 按名字和类型定位 observation，仪表盘按名字聚合；名字一改，这些引用会悄悄失效 | 第 3 节 |
| 3 | **有官方集成就用集成** | 集成自动处理模型名、token 和 observation 类型，代码更少、上下文更全 | [《05》](05-integrations-集成选型指南.md) |
| 4 | **埋点不能影响业务** | 追踪是异步后台发送的；短生命周期程序记得 flush；SDK 内部错误会被捕获而不会抛给你的应用 | 第 9 节 |
| 5 | **用 environment 把测试数据和生产数据隔开** | 否则本地调试的 trace 会污染生产仪表盘和评估结果 | 第 10 节 |
| 6 | **不要一上来就用 LLM-as-a-Judge** | 能确定性判断的用代码；各种评估方法各有取舍、没有明显优劣时，把选项摆出来再决定 | 第 5 节 |
| 7 | **创建时已知的标签放 tags，事后得出的结论放 score** | tags 不可变且必须在创建时设置；score 可以随时追加 | 第 3 节 |
| 8 | **已摄取的数据不可变，要更正就加 score** | 重发同一条 trace 或 observation 会造成重复或被旧数据覆盖 | 第 9 节 |
| 9 | **密钥最小权限，secret 不出服务端** | API key 按用途收窄权限；secret key 绝不进浏览器或移动端 | 第 8 节 |
| 10 | **版本守住基线：v4 / Python v5 / JS-TS v6** | 旧教程里的 API 大多已经不存在；版本和运行时不匹配时，包管理器不会报错 | 第 11 节、[《01》第 11 节](01-overview-概述与核心概念.md) |

## 3. Tracing 最佳实践

**图 13-1：trace 质量自检闭环**

```mermaid
flowchart TD
    I["埋点：按最佳实践写代码"] --> R["端到端跑一遍被埋点的路径"]
    R --> F["从 Langfuse 取回刚产生的 trace"]
    F --> A{"对照最佳实践逐项检查：<br/>范围、命名、嵌套、类型、input-output、属性"}
    A -->|"有缺口"| X["修复缺口"]
    X --> R
    A -->|"全部通过"| D["记录改了什么，并附上最终 trace 的链接"]
    D --> KEEP["后续代码改动后重复此流程"]
```

> 🖼️ 静态图：[PNG](diagrams/13-01-trace-quality-loop.png) ｜ [SVG](diagrams/13-01-trace-quality-loop.svg)



官方 Agent Skill 把“跑一遍、取回来、对照检查、修到通过”定为**必做步骤**：埋点不是代码能编译就算完成，而是要端到端执行一次、把真实产生的 trace 取回来审计、修掉所有缺口、再跑再取，直到 trace 经得起检查。

### 3.1 一条 trace 的范围

| 做法 | 为什么 | 依据 |
|---|---|---|
| 一条 trace 对应一个自包含的工作单元：一轮对话、一次 agent 运行、一次流水线执行 | trace 是调试、评估和实验的基本单位，范围太大看不清，太小串不起来 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 多轮对话按“一轮一个 trace，一段对话一个 session”来拆 | 事先不知道对话什么时候结束；按轮拆让 trace 小巧、在 session 视图里好导航 | 同上 |
| 多个 trace 逻辑上属于同一次交互时用 `session_id` 归组 | session 视图能按顺序回放整个交互 | 同上 |

### 3.2 命名

| 做法 | 为什么 | 依据 |
|---|---|---|
| 用主动语态、动词开头：`classify-intent`、`retrieve-context`、`generate-response`、`summarize-results` | trace 树读起来就像应用做了什么的描述，按步骤过滤也容易 | 同上 |
| 名字里不要放动态值：用 `process-order`，不要 `process-order-8945`、`generate-response-retry-2` | 名字应当标识操作本身，否则每条 trace 都产生新名字，无法分组和定位；运行时的值放 metadata | 同上 |
| 不要用模型名给 observation 命名（如 `gpt-4o`） | 一换模型，所有引用这个名字的过滤、evaluator、仪表盘全部失效；模型本来就有独立的属性 | 同上 |
| 名字一旦定了就保持稳定 | evaluator、仪表盘查询、保存的过滤器都引用名字 | 同上 |

### 3.3 嵌套与类型

| 做法 | 为什么 | 依据 |
|---|---|---|
| LLM 调用标为 `generation` | 只有 `generation` 能携带成本、token 用量和模型信息，也只有它会生成 trace 的 messages | 同上 |
| 其它调用用最具体的类型：查找用 `retriever`、子代理用 `agent`、工具用 `tool` | 类型决定了能否按类型做分析和在 Agent Graph 里如何呈现 | 同上、[Observation Types](https://langfuse.com/docs/observability/features/observation-types) |
| tool 调用挂在编排它的 `agent` 或 `span` 下，与请求它的 `generation` 平级 | 让树显示每一步属于谁，而不是让 tool 调用散落在根上 | 同上 |
| **不要聚合 LLM 调用**：agent 循环里每次模型调用一个 `generation`，与它请求的 `tool` 调用交错 | 用一个大 `generation` 包住整个循环，就看不到 agent 在每个工具结果之后做了什么决定、看不到每一步的 thinking、也看不出哪次工具调用撑爆了上下文窗口 | 同上 |
| 捕获推理模型产生的 thinking（reasoning） | 它是理解 agent 为什么做出某个决定的关键 | 同上 |
| 过滤掉噪声：HTTP 请求、数据库查询、框架内部实现 | 这些 observation 只会让树变得杂乱 | 同上 |
| 没有 input 也没有 output 的 observation，问自己它是否真的有用 | 没有意义的 observation 只是噪声和成本 | 同上 |

### 3.4 输入与输出

| 做法 | 为什么 | 依据 |
|---|---|---|
| **根 observation 最值得花心思**：设成审阅者一眼需要看到的内容——聊天机器人就是用户消息和助手回复 | trace 级的 input/output 由它推导，会显示在表格里、被 evaluator 读取、在实验中跨运行比较 | 同上 |
| 调试需要的原始载荷放 metadata，不要塞进 input/output | 根 observation 的 input 不该是一坨函数参数的原始 JSON | 同上 |
| 用受支持的、带角色的消息格式，而不是原始 JSON | Langfuse 能把大多数输入输出渲染成可读的消息 | 同上 |
| 使用装饰器时显式设置 input，只放相关内容 | 否则函数的全部参数都会成为 trace 的 input，包括 API key 和配置项 | [Langfuse Agent Skill · references/instrumentation.md](https://github.com/langfuse/skills) |

### 3.5 属性

| 做法 | 为什么 | 依据 |
|---|---|---|
| 有对话历史、聊天接口、消息数组的代码加 `session_id` | 把多轮交互归到一起，能在 session 视图里回放 | 同上 |
| 有用户认证、`user_id` 变量的代码加 `user_id` | 按用户筛选、做成本归属，回答“哪些用户最花钱、质量因用户而异吗” | 同上 |
| 有多个不同接口或功能的代码给每个功能打 tag | 做按功能的分析 | 同上 |
| 有客户或租户标识的代码记录客户分层 | 按群体拆分成本和质量 | 同上 |
| 有反馈采集的代码接入反馈 score | 按质量筛选、看趋势 | 同上 |
| 具名属性（workflow、客户 ID、实验分组）优先放 metadata；tags 用于少量互相独立的标签 | metadata 是灵活的键值存储，可按 key 过滤；tags 数量一多、类别一重叠就难维护 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| **事后才能确定的标签用 score，不要用 tags** | tags 不可变，必须在创建 observation 时设置 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| `generation` 上保证有模型名和用量；有特殊定价时显式传成本 | 模型名对不上价格表，Langfuse 就算不出成本 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 设置 environment（`production`、`staging`、`development`） | 测试 trace 不污染生产 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 在 Langfuse 里管理 prompt 的，把 prompt 关联到 trace | 能看到每条 trace 用了哪个版本，以及指标随版本怎么变 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |
| 用户提供的图片放在 `generation` input 的 `user` 消息里，模型生成的图片放在 output 里 | 多模态内容在界面上才能正确渲染 | [Best Practices](https://langfuse.com/docs/observability/best-practices) |

### 3.6 让 session 视图能读

要在 session 视图里看到通顺的对话，需要三件事一起做：

1. **把各轮归组**：同一段对话里的每条 trace 都设同一个 session ID（Python `session_id`，JS/TS `sessionId`）。
2. **重复对话历史**：把每个 `generation` 的 input 和 output 记成带角色的消息（`system`、`user`、`assistant`、`tool`）。后面每个 `generation` 的 input 里要包含之前的消息再加上新的用户消息——正是这种跨 generation 的历史重复把各轮串了起来。要忠实于模型实际看到的内容；无关的诊断信息放 metadata。**只有 system 消息是串不起来的。**
3. **让 tool 调用和结果对上**：给每次 tool 调用一个唯一 ID，并在它的结果里带上同一个 ID。

## 4. 多智能体系统的埋点规则

当一个 agent 的执行会派发其它 agent（编码智能体、研究型 agent、编排者与执行者架构）时，在通用规则之外再加四条：

| 规则 | 说明 |
|---|---|
| **子代理自身的执行标为 `agent`**，而不是 `tool` 或 `span` | 一个光秃秃的“派发”span 会把子代理内部的全部结构藏起来；标成 `agent` 它才能在 Agent Graph 里成为独立节点 |
| **不要同时发“派发”和“执行”两个节点** | 同一个子代理既发一个 `tool` 类型的 dispatch span、又发一个 `agent` 类型的 observation，而且是兄弟节点，就把一件事记了两遍。有子代理的真实执行就只发 `agent` observation；只有在对子代理做了什么完全不可见时，才保留一个单纯的 tool span 兜底 |
| **递归嵌套** | 子代理的 `agent` observation 挂在编排它的 `agent` 或 `span` 下，与请求它的 `generation` 平级。子代理内部，它自己的 `generation`、tool 调用和更深层子代理都放在这个 `agent` observation 下；每个 tool 或嵌套子代理都是请求它的 `generation` 的兄弟，而不是它的子节点 |
| **给子代理起有区分度的名字** | 框架经常给所有子代理同一个泛泛的角色名，在树和图里分不清（图的节点是按名字区分的）。框架没给名字时，按子代理实际的任务或角色来命名 |

依据：[Langfuse Agent Skill · references/instrumentation.md](https://github.com/langfuse/skills)。带图的完整说明见[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)。

## 5. 评估最佳实践

### 5.1 先想清楚要评估什么

| 做法 | 为什么 | 依据 |
|---|---|---|
| 先确定是在线评估还是离线评估；目标不清楚时，问“你要做的是什么决策” | 两种评估回答的是不同的问题 | [Langfuse Agent Skill · references/setting-up-evals.md](https://github.com/langfuse/skills) |
| 指标要能说出**具体可观察的行为**、可测量、并且**会改变某个决策** | 模糊的指标（“质量要好”）没法指导行动 | 同上 |
| 在线评估不知道从何下手时，先做用户反馈 | 没有反馈信号，就没有判断“什么算好、什么算坏”的依据 | 同上 |
| 用一张表把指标集列出来（优先级、现状、指标、证据、为什么要测、可测量性），确认后再实现 | 评估的方向错了，后面全是白做 | 同上 |

### 5.2 评估器怎么写、怎么命名

| 做法 | 为什么 | 依据 |
|---|---|---|
| **不要默认用 LLM-as-a-Judge** | 能用代码确定性判断的（格式是否合法、是否包含必填字段、长度、禁用词）用代码 evaluator，又便宜又稳定 | 同上 |
| 各种方法取舍明显、又没有哪个明确更好的时候，把选项和取舍摆出来再做决定 | 评估方法的选择没有万能答案 | 同上 |
| score 按**被测量的东西**命名（`refusal`），不要按 evaluator 命名（`refusal judge`） | score 名字会出现在所有图表和过滤器里 | 同上 |
| 项目里已有命名约定的，沿用既有约定 | 一致性比“最佳命名”更重要 | 同上 |
| 用户反馈类的信号按观察到的信号命名（`draft_edited`），不要按你希望它代表的品质命名（`quality`） | 反馈信号有偏，名字应当如实反映它是什么 | [Langfuse Agent Skill · references/user-feedback.md](https://github.com/langfuse/skills) |
| 创建 evaluator 之前，先把它目标 filter 命中的 observation 取出来看一眼 | 确认命中的是对的，并且不会被重复打分 | setting-up-evals.md |
| 目标 observation 上要具备 evaluator 需要的全部字段 | **observation 级 evaluator 读不到兄弟节点和子节点** | [Langfuse Agent Skill · references/v4-project-migration.md](https://github.com/langfuse/skills) |
| 先把 evaluator 建好但保持未启用，在真实数据上验证、拿到批准后再打开 | 避免未经验证的 evaluator 给生产数据写进一堆错误分数 | 同上 |

### 5.3 用 LLM-as-a-Judge 之前先校准

| 做法 | 说明 |
|---|---|
| 校准数据必须与 judge 实际执行时收到的信息一致 | 基于一条真实的生产 trace、过滤规则和变量映射来确定 |
| 覆盖所有可能的输出类别，并包含已知的失败案例 | 只测简单样本没有意义 |
| 期望输出的格式和用词要与 judge 的输出完全一致，但不传给 judge | 用于判定 judge 是否判对 |
| 每个 Judge 用一个数据集、一个专用的校准 prompt | 便于反复迭代和比较 |
| 每轮校准都用实验 SDK 跑一遍，统计与人工标注的一致率 | 逐条检查每一个不一致 |
| 整体准确率 85% 左右已属不错，大致相当于人与人之间的判断一致度——但前提是**每一个类别**上的准确率都可接受 | 不能被平均值掩盖某一类系统性判错 |
| Judge 的 prompt 要改时，先给出修改方案、经确认后再写入新版本，再跑一轮 | judge prompt 也是 prompt，遵循第 7 节的修改原则 |
| 只有人工批准之后才启用 rule，并把批准的 prompt 版本标为 `production` | 校准过的才是可用的 |

依据：[Langfuse Agent Skill · references/judge-calibration.md](https://github.com/langfuse/skills)。

## 6. 数据集与实验最佳实践

| 做法 | 为什么 | 依据 |
|---|---|---|
| 先明确这个数据集要支持什么决策，再看手上有哪些素材（生产 trace、prompt、score、用户反馈、工单、专家示例） | 数据集是为决策服务的 | [Langfuse Agent Skill · references/create-dataset.md](https://github.com/langfuse/skills) |
| **从最小的完整版本做起**：首版通常是 5 到 12 条高信号样本 | 一个可以审阅的小 v0，比一个铺得很广的大杂烩有用 | 同上 |
| `input`、`expectedOutput`、`metadata` 各司其职；备注、说明、评论放 `metadata` | 不往 input 和 expectedOutput 里塞无关内容 | 同上 |
| **AI 生成的期望输出不能当作标准答案**，必须人工审阅 | 模型生成的内容可能本身就是错的 | 同上 |
| 上 CI 之前先用 CLI 确认数据集存在、并看清 dataset item 的结构 | 脚本读错字段是 CI 门禁的常见故障之一 | [Langfuse Agent Skill · references/ci-cd.md](https://github.com/langfuse/skills) |
| 先定好要跑哪些 evaluator、要不要设回归阈值 | 门禁的标准要事先约定，而不是看到结果再定 | 同上 |
| GitHub 上注意 fork 发起的 PR 拿不到 secret | 文档里写明这个限制，或改用内部 PR、可信分支的 push、`workflow_dispatch` 这类可信触发 | 同上 |

实验的具体操作见[《08 · 数据集与实验》](08-experiments-数据集与实验.md)。

## 7. Prompt 与 Skill 管理最佳实践

### 7.1 写 prompt

| 做法 | 依据 |
|---|---|
| **要具体**：写明要求的输出格式、约束条件；顺序重要时用编号步骤；当作写给一个几乎没有上下文的人看 | [Langfuse Agent Skill · references/prompt-engineering.md](https://github.com/langfuse/skills) |
| 用带标签的分段组织角色、指令、示例和上下文；适当用 XML 标签区分规则、数据和变量 | 同上 |
| 给模型一个角色：系统提示里一句聚焦的定位就能引导语气和行为 | 同上 |
| 解释重要规则为什么存在，让模型能把规则推广到相邻的情形 | 同上 |

### 7.2 改一个已有的 prompt

| 步骤 | 说明 |
|---|---|
| 1. **先锁定失败** | 拿出具体表现不对的输出，说清失败类型：格式错误、无视指令、语气不对、幻觉，还是别的。任务是“可能”失败在哪里，数据才说明“实际”失败在哪里，没看到失败就不要写修复 |
| 2. **把失败追溯到 prompt** | 找出缺失的、含糊的或自相矛盾的指令 |
| 3. **修的是“失败类别”，不是“那个例子”** | 把观察到的错误归纳成一类，在类的层面写指令，覆盖相邻情形；不要给没观察到的问题加规则，也不要把那个失败的例子原样写进去。如果归纳后的指令不奏效，如实报告，不要把规则收窄到只针对那一个例子 |
| 4. **保住已有的行为** | 改动之前先弄清现有文字在保护哪些行为，不要与其它规则矛盾，也不要弄坏本来正常的情形 |
| 5. **做最小的、可验证的改动** | 每次只改一个原因，这样效果才能归因。不要靠加长、加强调、全大写来硬压。在 Langfuse 里把每次尝试存成一个新版本或 label，方便比较和回滚 |

依据同上。

### 7.3 把代码里的 prompt 迁到 Langfuse

| 做法 | 依据 |
|---|---|
| 动手之前先盘点：每个 prompt 的名字、所在文件、使用它的代码文件、类型（`text` 或 `chat`）、变量、内容 | [Langfuse Agent Skill · references/prompt-migration.md](https://github.com/langfuse/skills) |
| **Langfuse 只替换双花括号 `{{var}}`**。`{var}`、`${var}`、f-string、`.format()`、字符串拼接都要在迁移时转换——原样上传 `{var}` 会**悄悄地不替换** | 同上 |
| 模板里有条件、循环、过滤器时（如 Jinja 的 `{% if %}`）：推荐在代码里预先算好，再传一个普通的 `{{variable}}`；或者存原始模板、在客户端自行编译，代价是失去 Playground 预览和界面内的实验 | 同上 |
| 与用户相关的、动态的、每次请求不同的、随环境变化的做成变量；输出格式要求、安全护栏、人设、固定示例保持硬编码 | 同上 |
| 命名用小写加连字符、按功能命名（`document-summarizer`）；相关的 prompt 可以分层（`support/triage`）；子 prompt 用 `_` 前缀（`_base-personality`） | 同上 |
| 已经在线上运行的 prompt 迁移后打上 `production` label，代码里按这个 label 获取 | 同上 |
| 检查凭据时只判断“有没有设置”，绝不把 secret key 打印出来 | 同上 |

## 8. 安全与隐私

| 做法 | 为什么 | 依据 |
|---|---|---|
| **secret key 永远不出现在浏览器或移动端** | 追踪 SDK 用 secret key 鉴权 | [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview#browser) |
| 前端只需要提交用户反馈时，用 `@langfuse/browser` | 它只需要 public key，只能直接提交 score，不能创建 trace 和 observation | 同上 |
| 浏览器里发起的 LLM 调用，改走后端或你自己控制的代理，在那里追踪 | 同上 |
| 给每个集成用它所需的最窄权限：本地开发用 `Developer`，报表导出用 `Viewer`，线上应用用 `Application`，前端反馈用 `Scores ingestion` | key 泄漏时能把损失限制在一个范围内 | [Access Control (RBAC)](https://langfuse.com/docs/administration/rbac#api-key-permissions) |
| key 的权限创建后不可修改；secret 只显示一次；可以设过期时间 | 换权限只能新建 key；丢了 secret 只能新建再删旧的；`Last used` 列可以帮你找出可以清理的 key | 同上 |
| 对 trace 数据做脱敏（masking），把 PII 和机密信息排除或遮蔽后再发送 | trace 里会包含完整的 prompt 和回复 | [Masking](https://langfuse.com/docs/observability/features/masking) |
| 用装饰器时显式设置 input | 否则 API key、配置对象会随函数参数一起进入 trace 的 input | [Langfuse Agent Skill · references/instrumentation.md](https://github.com/langfuse/skills) |
| 本地和测试环境可以整体关掉追踪：`LANGFUSE_TRACING_ENABLED=false` | 只要设置了 API key，追踪默认就是开启的 | [How to enable or disable Langfuse tracing?](https://langfuse.com/faq/all/enable-disable-tracing) |
| 自托管时做加固：限制注册、强制 SSO、限制可访问的出站 URL、收紧管理员访问 | 暴露在公网或内网大范围的实例需要这些开关 | [Hardening self-hosted Langfuse](https://langfuse.com/self-hosting/configuration/hardening) |

脱敏的配置方法见[《04》](04-tracing-属性会话与成本.md)，自托管加固见[《11》](11-self-hosting-自托管部署与运维.md)。

## 9. 性能、可靠性与成本

### 9.1 可靠性与数据完整性

| 做法 | 说明 | 依据 |
|---|---|---|
| 短生命周期程序退出前 flush | 脚本、Serverless、Notebook 的进程可能在缓冲区清空之前就结束 | [Core Concepts](https://langfuse.com/docs/observability/data-model#background-processing) |
| 默认每 5 秒或每攒满 512 个 span 导出一次；需要调整时改 `flush_at` / `flush_interval`（Python）、`flushAt` / `flushInterval`（JS/TS），或环境变量 `LANGFUSE_FLUSH_AT`、`LANGFUSE_FLUSH_INTERVAL` | 高吞吐场景下确保数据及时发出 | [SDK flush defaults](https://langfuse.com/faq/all/sdk-flush-defaults) |
| JS/TS 里要发 span，用 `await langfuseSpanProcessor.forceFlush()` 或 `await sdk.shutdown()` | JS/TS 的 `LangfuseClient.flush()` **只发送待处理的 score，不发送 tracing span**；需要每个 span 立刻导出可以用 `exportMode: "immediate"` | 同上 |
| JS/TS 必须最先 import `instrumentation.ts`；Python 必须在加载完环境变量之后再 import Langfuse | 否则 SDK 会以缺失或错误的凭据完成初始化 | [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview)、[Langfuse Agent Skill · references/instrumentation.md](https://github.com/langfuse/skills) |
| **不要靠重发来“更新”trace 或 observation** | v4 里已摄取的数据不可变，读路径不做可靠的去重：开始时间不同会留下**两条重复记录**，让 `sum(totalCost)` 这类指标虚高；开始时间相同则静默保留**最后处理的那一版**，可能反而是更早、不完整的那次导出 | [How do I update traces, observations, and scores?](https://langfuse.com/faq/all/tracing-data-updates) |
| 要补充评估或标注信息时追加 score | score 可以随时挂到 trace、observation、session 和实验运行上 | 同上 |
| 要覆盖一个 score，必须带上相同的 `id`、`name` 和 `timestamp`（精确到天），并发送完整内容 | 三者缺一就会生成一条新的 score 而不是覆盖；建议用稳定的幂等键作 `id`，如 `trace_id-score_name` | 同上 |
| 查询 observation 时始终带上时间范围，并用 cursor 分页 | Observations API v2 的 `limit` 默认 50、最大 1,000；结果固定按 `startTime` 降序 | [Migration of deprecated APIs](https://langfuse.com/faq/all/deprecated-api-migration) |

“在一次请求过程中逐步补全一条 trace”（比如在 SDK 刷新之前给 span 补上 output）是正常的、受支持的用法；不可变约束针对的是重新摄取 Langfuse **已经持久化**的数据。

### 9.2 成本

Langfuse Cloud 按 billable unit 计费：每个 trace、observation、score 和 facet result 各算一个。官方给的降本思路：

| 做法 | 说明 | 依据 |
|---|---|---|
| **减少每条 trace 里的 observation 数** | 回顾 trace，找出过于琐碎或与你的场景无关的 observation，在埋点里去掉；用 SDK 时可以按 instrumentation scope 过滤导出的 span | [How do I cut my Langfuse Cloud bill?](https://langfuse.com/faq/all/cutting-costs) |
| 采样要慎重 | LLM 应用和传统可观测性不同：一条 trace 值不值得看，往往要等它结束、拿到反馈或评估结果才知道，所以按错误级别做动态采样行不通；而且保留全部 trace 对日后的模型蒸馏有价值。只有规模确实很大时，采样才是合理的降本手段 | 同上 |
| Topics 占用大时，缩小 trace 过滤范围、降低采样率或少选几个 facet | 每个 facet result 计一个 unit | 同上 |
| 配置 spend alerts | 组织支出超过预设金额时收到邮件 | 同上 |

成本追踪的配置见[《04》](04-tracing-属性会话与成本.md)，用量管理见[《09》](09-monitoring-监控告警与反馈闭环.md)。

## 10. 环境与发布策略

**图 13-2：两种环境管理方式**

```mermaid
flowchart TD
    Q{"不同环境需要<br/>不同的访问权限？"}
    Q -->|"不需要，推荐"| B["内置 Environments<br/>同一个项目里用 environment 属性区分"]
    Q -->|"需要"| S["独立项目<br/>每个环境一个项目"]
    B --> B1["prompt、dataset、evaluator 自动共享<br/>不需要同步"]
    B --> B2["设置 LANGFUSE_TRACING_ENVIRONMENT<br/>或客户端初始化时的 environment 参数"]
    S --> S1["完全隔离：各自的成员、API key、prompt"]
    S --> S2["prompt 需要同步：<br/>GitHub Integration 或 Prompt API"]
```

> 🖼️ 静态图：[PNG](diagrams/13-02-environment-management.png) ｜ [SVG](diagrams/13-02-environment-management.svg)



| 做法 | 说明 | 依据 |
|---|---|---|
| 团队可以共享所有环境的访问权时，用内置 Environments（官方推荐） | prompt、dataset、evaluator 等配置在项目内自动共享，不需要在环境之间同步任何东西 | [How to manage different environments in Langfuse?](https://langfuse.com/faq/all/managing-different-environments) |
| 需要按环境做不同访问控制（比如把生产数据限制给更小的一组人）时，用独立项目 | 完全隔离，但要额外同步 prompt 和配置 | 同上 |
| 共享服务（如 LLM 代理）需要按请求继承调用方的环境时，在 Python SDK 里用 `propagate_attributes(environment="...", as_baggage=True)` | 让环境属性跨服务传下去 | 同上 |
| 用 release 和 version 标记应用版本 | 按版本比较成本、延迟和质量，看一次实验或 A/B 的效果 | [Releases & Versioning](https://langfuse.com/docs/observability/features/releases-and-versioning) |
| 生产的 prompt label 设为受保护 label | 防止非管理员误改生产 prompt | [Glossary · Protected Prompt Label](https://langfuse.com/docs/glossary) |

## 11. 从 v3 迁移到 v4：检查单

Langfuse Cloud 自 2026-11-16 起只运行 v4，旧版 API、功能和摄取路径已全部移除。自托管没有强制切换日期（v3 的安全补丁支持到 2027 年 1 月）。**新建的项目已经在 v4 上，不需要迁移**；已有项目按下面的三步走。

**图 13-3：v4 项目迁移三步**

```mermaid
flowchart TD
    S["准备迁移到 v4"] --> S1["第 1 步<br/>升级 trace 摄取"]
    S1 --> S1A["Python SDK 升到 4.7.0 及以上<br/>基线为 v5"]
    S1 --> S1B["JS-TS SDK 升到 5.4.0 及以上<br/>基线为 v6"]
    S1 --> S1C["自定义 REST 或 OTel 摄取<br/>迁到 v4 的 OTLP 路径"]
    S1A --> S2["第 2 步<br/>迁移在用的 v3 功能"]
    S1B --> S2
    S1C --> S2
    S2 --> S2A["API 调用"]
    S2 --> S2B["Evaluator"]
    S2 --> S2C["导出与第三方集成"]
    S2A --> S3["第 3 步<br/>完成发布"]
    S2B --> S3
    S2C --> S3
    S3 --> S3A["Cloud：Migration Assistant<br/>确认没有待办"]
    S3 --> S3B["自托管：按 v3 到 v4 指南<br/>用 legacy 与 dual 写模式分步切换"]
```

> 🖼️ 静态图：[PNG](diagrams/13-03-v4-migration-steps.png) ｜ [SVG](diagrams/13-03-v4-migration-steps.svg)



### 11.1 第 1 步：升级 trace 摄取

| 你的现状 | 要做的事 |
|---|---|
| Python SDK 低于 4.7.0 | 升级到 4.7.0 或更高（当前基线是 v5：`pip install --upgrade "langfuse>=5"`） |
| JS/TS SDK 低于 5.4.0 | 升级到 5.4.0 或更高（当前基线是 v6：`npm install @langfuse/client@6 @langfuse/tracing@6 @langfuse/otel@6`） |
| 自己写 REST 或 OpenTelemetry 摄取 | 迁到 v4 的 OTLP/HTTP 路径，并在 exporter 上设置 `x-langfuse-ingestion-version: 4` 请求头 |

还在用废弃版本 SDK 的项目，数据可能延迟最长 15 分钟（官方另一处 FAQ 写作最长 10 分钟）。**自托管的用户先把服务端升到 v4**（服务端每个大版本支持当前和上一个 SDK 大版本），再升 SDK；Python v5 和 JS/TS v6 要求自托管 v4.59.0 或更高，低于这个版本就先留在 Python v4 / JS-TS v5。

### 11.2 第 2 步：迁移在用的 v3 功能

只做与你项目相关的行：

| 检查项 | 要做的事 |
|---|---|
| **API 调用** | 把对废弃端点的调用迁到现行的 Observations、Metrics、Scores 和 Experiments API，对照表见下 |
| **Evaluator** | 旧的 trace 级 evaluator（v3）迁到以 observation 为目标，或重建为 trace evaluations（v4，beta）；旧的 dataset evaluator 迁到以 experiment 为目标 |
| **导出** | Blob 存储导出切换到 enriched observations |
| **第三方集成** | PostHog、Mixpanel 切换到 enriched observations |

**废弃端点 → 替代端点**（路径均相对于 `/api/public`）：

| 已废弃 | 替代 |
|---|---|
| `GET /observations`、`GET /observations/{id}` | `GET /v2/observations` |
| `GET /traces`、`GET /traces/{id}` | `GET /v2/observations`，按 `traceId` 分组，按 trace 汇总 `totalCost` |
| `GET /sessions`、`GET /sessions/{id}` | `GET /v2/observations`，按 `sessionId` 过滤 |
| `GET /metrics`、`GET /metrics/daily` | `GET /v2/metrics` |
| `GET /scores`、`GET /v2/scores`（含 `/{id}`） | `GET /v3/scores` |
| `GET /datasets/{name}/runs`、`GET /dataset-run-items` | `GET /experiments`，再 `GET /experiment-items` |
| `POST /dataset-run-items` | 用实验运行 SDK，或带实验属性的 `POST /otel/v1/traces` |
| 发往 `POST /ingestion` 的 trace 与 observation 事件，以及 `POST /traces`、`/spans`、`/generations`、`/events` | `POST /otel/v1/traces`（OTLP/HTTP） |

迁移时容易漏掉的行为差异：v2 的响应只包含你请求的 `fields` 分组，**没请求的字段是“不存在”而不是 `null`**（唯一的例外是 `modelId`、`inputPrice`、`outputPrice`、`totalPrice`：它们始终存在，只是没请求 `model` 分组时值为 `null`）；`input` / `output` 以原始字符串返回，需要自己在管道里解析 JSON；分页改为 cursor。Python SDK v5 和 JS/TS SDK v6 **移除了**这些废弃的 SDK 方法（包括整个 `api.ingestion`），所以替换调用是升级 SDK 的一部分。完整的参数映射见[官方迁移指南](https://langfuse.com/faq/all/deprecated-api-migration)与[《12》](12-api-API-CLI-MCP与智能体访问.md)。

### 11.3 第 3 步：完成发布

| 部署形态 | 要做的事 |
|---|---|
| Langfuse Cloud | 组织 Owner 打开侧边栏的 **Migration Assistant** 和 Migration status 页面，完成列出的全部待办 |
| 自托管 | 按 v3 到 v4 升级指南操作；`legacy` 和 `dual` 两种写模式可以让你把每个迁移步骤安排在不同的时间。用 Helm chart 且使用其内置 ClickHouse 的，要**先把 chart 从 v1 升到 v2**——v1 chart 无法把内置的 ClickHouse 升到 v4 兼容的版本 |

### 11.4 迁移时的四个技术要点

1. **整体的 input / output 放到根 observation 上**，trace 级的 input / output 在 v4 已废弃。
2. **在产生 observation 的调用之前建立属性传播**，让 `session_id`、`user_id`、tags、metadata、version、environment 出现在每个适用的子 observation 上——尤其是会产生成本的 `generation` 上的 session ID，否则按会话统计成本会漏。
3. **清点所有设置关联属性的地方**，不只是去找被移除的 SDK 方法：session ID 和用户 ID、tags、metadata、version、environment、trace 名，都是。
4. **切换生产之前，把迁移后的埋点产生的代表性 trace 发到一个非生产的 Langfuse 项目里，在那里检查生成的 observation。** Mock 测试验证不了后端摄取和项目内的实际表现。

迁移评估器时：旧的 rule 先**停用而不是删除**，留着用于回滚；新的 evaluator 先以停用状态建好，在新摄取的数据上验证，拿到批准后再启用。

## 12. 上线路线图：第一天、第一周、第一个月

**图 13-4：建议的上线节奏**

```mermaid
flowchart TB
    subgraph SG_D1["第一天：让数据正确地流进来"]
        direction LR
        A1["用官方集成或 SDK 接入"] --> A2["设置 environment"]
        A2 --> A3["短生命周期程序加 flush"]
        A3 --> A4["对照最佳实践给 trace 做体检"]
    end
    subgraph SG_W1["第一周：让数据可用"]
        direction LR
        B1["加 session、user、tags 或 metadata"] --> B2["成本跟踪与仪表盘"]
        B2 --> B3["接入用户反馈"]
        B3 --> B4["打开 Topics"]
    end
    subgraph SG_M1["第一个月：形成闭环"]
        direction LR
        C1["建第一个数据集"] --> C2["定 1 到 3 个关键指标"]
        C2 --> C3["实现并校准 evaluator"]
        C3 --> C4["跑实验并对比 baseline"]
        C4 --> C5["配告警与 CI 门禁"]
    end
    SG_D1 --> SG_W1
    SG_W1 --> SG_M1
```

> 🖼️ 静态图：[PNG](diagrams/13-04-rollout-plan.png) ｜ [SVG](diagrams/13-04-rollout-plan.svg)



> 💡 这个节奏是本手册综合官方各页最佳实践整理出的建议，不是官方规定的流程。可以按团队的实际情况压缩或拉长。

| 阶段 | 目标 | 具体动作 | 对应章节 |
|---|---|---|---|
| **第一天** | 数据能正确地流进来，并且结构是对的 | 用官方集成或 SDK 接入；设置 environment；脚本和 Serverless 加 flush；跑一条 trace 并对照第 3 节做体检 | [02](02-quickstart-快速开始.md)、[03](03-tracing-埋点指南.md) |
| **第一周** | 数据可以用来回答问题 | 加 `session_id`、`user_id`、tags 或 metadata；确认成本跟踪生效；搭仪表盘、保存常用视图；接入用户反馈；打开 Topics 看用户在做什么 | [04](04-tracing-属性会话与成本.md)、[09](09-monitoring-监控告警与反馈闭环.md) |
| **第一个月** | 改动前能量化验证，出问题能及时发现 | 从生产 trace 和反馈里建第一个数据集；定 1 到 3 个能改变决策的指标；实现 evaluator（能确定性就不用 judge，用 judge 先校准）；跑第一次实验并与 baseline 对比；给关键指标配告警；在 CI 里加实验门禁 | [06](06-prompts-Prompt与Skill管理.md)、[07](07-evaluation-评估体系.md)、[08](08-experiments-数据集与实验.md) |

## 13. 上线前检查清单（最佳实践清单）

**埋点与数据质量**

- [ ] 一次请求对应一条 trace，多轮对话用 `session_id` 归组
- [ ] observation 名字是动词开头、不含动态值、不含模型名
- [ ] LLM 调用是 `generation`，带模型名和 token 用量；工具、检索、子代理用了最具体的类型
- [ ] 没有用一个大 `generation` 包住整个 agent 循环；thinking 有被捕获
- [ ] 根 observation 上写了有意义的整体 input 和 output
- [ ] HTTP、数据库等噪声 observation 已过滤
- [ ] 脚本、Notebook、Serverless 在退出前 flush；JS/TS 的 `instrumentation.ts` 是第一个 import
- [ ] 端到端跑过一遍，取回 trace 对照最佳实践检查通过

**属性与隔离**

- [ ] 设置了 environment，测试数据不会混进生产
- [ ] 有必要的 `session_id`、`user_id`；具名属性放 metadata，少量独立标签放 tags
- [ ] prompt 已关联到 trace（如果在用 Prompt 管理）
- [ ] 本地调试时 tracing 已关闭或指向非生产项目

**评估与实验**

- [ ] 评估指标是具体的、可测量的、会改变决策的
- [ ] 能确定性判断的用了代码 evaluator；LLM-as-a-Judge 经过人工标注校准并获批
- [ ] score 以被测量的东西命名
- [ ] 有一个小的、经过人工审阅的数据集
- [ ] 关键指标配了告警；发布流程里有实验或 baseline 对比

**安全与成本**

- [ ] secret key 没有出现在任何前端代码或日志里
- [ ] 每个 API key 的权限是它所需的最窄范围
- [ ] 敏感数据已脱敏
- [ ] 知道自己的 billable unit 主要花在哪里，并设了 spend alert（Cloud）

**版本**

- [ ] SDK 在基线上：Python v5、JS/TS v6，服务端 v4
- [ ] 运行时满足要求：Python 3.11+、Node.js 22+
- [ ] 没有调用任何已废弃的端点或 SDK 方法（Cloud 上它们已经不存在）

## 14. 反模式与避坑速查（常见坑与排错）

| 反模式或现象 | 后果 | 正确做法 |
|---|---|---|
| 脚本和 Serverless 不 flush | trace 根本没发出去 | 退出前 `flush()` / `sdk.shutdown()` |
| 把所有步骤平铺在根下 | 看不出是哪一步慢或出错 | 用嵌套的 observation 表示不同步骤 |
| 用 `trace-1` 这种名字 | 没法过滤和定位 | 用描述性的名字：`chat-response`、`doc-summary` |
| 把敏感数据原样写进 trace | 数据泄漏 | 发送前脱敏 |
| 用装饰器却不显式设置 input | 函数全部参数（含 API key、配置）进入 trace | 只设置相关的 input（如用户消息） |
| 手动埋点，而其实有现成集成 | 代码更多、上下文更少 | 用框架集成 |
| 在环境变量加载之前 import Langfuse | SDK 用缺失或错误的凭据初始化 | 在 `load_dotenv()` 之类之后再 import |
| 与 OpenAI 的 import 顺序不对 | Langfuse 无法接管 OpenAI client | 先 import Langfuse 并完成初始化，再 import OpenAI client |
| 一个大 `generation` 包住整个 agent 循环 | 看不到每一步的决定、thinking 和成本 | 每次模型调用一个 `generation` |
| 同一个子代理既发 dispatch span 又发 agent observation | 同一件事在树里出现两次 | 有真实执行就只发 `agent` |
| 用 tags 记录评估结果 | tags 不可变，创建后加不上 | 用 score |
| 重发事件来修改 trace | 重复记录、指标虚高，或被旧数据覆盖 | 追加 score |
| 用 `LangfuseClient.flush()` 发 span（JS/TS） | 它只发 score | 用 `forceFlush()` 或 `sdk.shutdown()` |
| 默认所有评估都用 LLM judge | 贵、慢、不稳定 | 能用代码的用代码；judge 要校准 |
| score 以 evaluator 命名 | 图表里全是 `xxx judge` | 以被测量的东西命名 |
| AI 生成的 expected output 不审阅 | 用可能错误的标准答案去评判 | 人工逐条审阅 |
| 上传 prompt 时保留了 `{var}` 单花括号 | 变量悄悄不被替换 | 统一改成 `{{var}}` |
| 把测试和生产的 trace 发到同一个 environment | 生产仪表盘被污染 | 设置 environment，或用独立项目 |
| secret key 放进前端 | 任何人都能用它写数据 | 前端只用 `@langfuse/browser` 加 public key |
| 照旧教程用 `start_span()`、`langfuse.trace()`、`GET /api/public/traces` | SDK 没有这个属性，或接口 404 | 按本套文档的基线写法 |
| 运行时版本不够却以为装的是最新 SDK | 包管理器悄悄装了旧的大版本 | 升级到 Python 3.11+ / Node.js 22+ |
| OpenTelemetry 直发没带 `x-langfuse-ingestion-version: 4` | 数据延迟最长 15 分钟才可见 | 在 exporter 上设置该请求头 |
| 查询 observation 不带时间范围、靠翻页 | 查询慢，甚至超时 | 带时间范围、用 cursor 分页 |

## 参考来源

- [What does a good trace look like?](https://langfuse.com/docs/observability/best-practices)
- [Core Concepts（Observability Data Model）](https://langfuse.com/docs/observability/data-model)
- [Observation Types](https://langfuse.com/docs/observability/features/observation-types)
- [Masking](https://langfuse.com/docs/observability/features/masking)
- [Releases & Versioning](https://langfuse.com/docs/observability/features/releases-and-versioning)
- [Langfuse SDKs](https://langfuse.com/docs/observability/sdk/overview)
- [Langfuse Overview](https://langfuse.com/docs)
- [Versions & Compatibility](https://langfuse.com/docs/compatibility)
- [Langfuse v4 is live](https://langfuse.com/changelog/2026-08-17-langfuse-v4)
- [How do I make my project ready for the upgrade to Langfuse v4?](https://langfuse.com/faq/all/upgrade-to-langfuse-v4)
- [Migration of deprecated APIs](https://langfuse.com/faq/all/deprecated-api-migration)
- [How to update traces, observations, and scores?](https://langfuse.com/faq/all/tracing-data-updates)
- [How often do the Langfuse SDKs send data, and how do I change it?](https://langfuse.com/faq/all/sdk-flush-defaults)
- [How do I cut my Langfuse Cloud bill?](https://langfuse.com/faq/all/cutting-costs)
- [How to manage different environments in Langfuse?](https://langfuse.com/faq/all/managing-different-environments)
- [How to enable or disable Langfuse tracing?](https://langfuse.com/faq/all/enable-disable-tracing)
- [Access Control (RBAC)](https://langfuse.com/docs/administration/rbac)
- [Hardening self-hosted Langfuse](https://langfuse.com/self-hosting/configuration/hardening)
- [Glossary](https://langfuse.com/docs/glossary)
- [Langfuse Agent Skill（官方仓库）](https://github.com/langfuse/skills)：`references/instrumentation.md`、`references/setting-up-evals.md`、`references/judge-calibration.md`、`references/create-dataset.md`、`references/user-feedback.md`、`references/prompt-engineering.md`、`references/prompt-migration.md`、`references/ci-cd.md`、`references/v4-project-migration.md`
