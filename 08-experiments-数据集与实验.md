# 08 · 数据集与实验

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《07 · 评估体系》](07-evaluation-评估体系.md) ｜ **下一章**：[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)

## 本章导读

1. 本章定位：离线评估在生产流程中的位置
2. 数据模型：Dataset、DatasetItem、DatasetRun、DatasetRunItem、Task、Evaluator
3. 构建 Dataset：来源、创建方式、从 trace 加入、多模态、schema 与版本
4. 运行实验：通过 SDK、通过 UI、通过 OpenTelemetry、从 UI 远程触发
5. 实验里的 evaluator：item 级、run 级、托管 evaluator、第三方评估器
6. 对比实验：baseline、回归、逐项 diff、人工复核
7. CI/CD 门禁：`langfuse/experiment-action`、阈值、approved baseline、其他 CI 系统
8. 实验数据的读取与旧端点迁移
9. 运维注意：实验不能取消、如何取回结果、v4 下的可见性
10. 最佳实践清单
11. 常见坑与排错

## 1. 本章定位：离线评估在生产流程中的位置

Langfuse 把评估分为两个目标（target）：**评估实验**（offline evaluation，本章主题）与**评估生产流量**（online evaluation，见[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)）。离线评估的做法是：把应用跑在一个固定的 dataset 上，检查 score，迭代到可以发布为止；在线评估则对真实请求持续打分。两条线互相喂养：生产流量暴露出 dataset 没覆盖的失败模式后，把这些例子加进 dataset，让以后的实验能抓住它们。

在整个 AI Engineering Loop 里，dataset 与实验处在中间三步：

1. **Trace**：埋点，拿到真实的输入输出（[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)）；
2. **Monitor**：仪表盘、LLM-as-a-judge、用户反馈（[《09 · 监控告警与反馈闭环》](09-monitoring-监控告警与反馈闭环.md)）；
3. **Build datasets**：把要改进的问题沉淀成测试用例（本章第 3 节）；
4. **Experiment**：改动一个变量，在 dataset 上跑两版系统（本章第 4 节）；
5. **Evaluate**：打分并比较，决定是否发布（本章第 5–7 节）。

一个实验包含四个组成部分：**Baseline**（当前生产系统，作为对照）、**Dataset**（两版共同跑的输入，保持不变才能跨时间比较）、**Variable**（你要改的东西：模型、prompt、上下文、工具、agent 架构）、**Outputs to compare**（两种条件下的输出）。官方建议一次只改一个变量，但变量之间有交互，有些改动必须同时调整多个配置。

> 💡 Academy 的建议是从小的手工对比起步：拿 20–30 个真实例子，改动配置后把两边 trace 并排读一遍，先不接 evaluator；等读出"什么算更好"的直觉后，再把它固化成 evaluator。

## 2. 数据模型

### 2.1 对象一览

| 对象 | 一句话定义 |
|---|---|
| **Dataset** | 测试用例的集合，项目内名称唯一，可整体跑实验 |
| **DatasetItem** | 一条测试用例：`input` + 可选的 `expectedOutput`、`metadata`（字段本身均可选；UI prompt 实验要求 `input` 是键与 prompt 变量对应的 JSON 对象） |
| **DatasetRun**（即 Experiment run） | 对一个 dataset 执行一次任务产生的一次运行，可带 `description`、`metadata` |
| **DatasetRunItem** | 把一个 DatasetItem 与本次运行产生的 trace 关联起来的连接对象 |
| **Task** | 你定义的函数：接收一个 dataset item，返回应用输出 |
| **Evaluator** | 你定义的函数：对单个 item 的 task 输出打分，返回 Evaluation（落库为 score） |
| **Run Evaluator** | 对整个实验结果计算聚合指标的函数，分数挂在 experiment（dataset run）上 |
| **Score** | 评估结果统一存储对象；run 级分数的 subject 是 dataset run |

"Experiment"与"Dataset run"是同一个概念的两个名字，Langfuse 正在统一用 "experiment"，旧教程里的 dataset run 就是它。

### 2.2 Dataset 与 DatasetItem

Dataset 的关键字段：`id`、`name`（项目内唯一）、`description`、`metadata`，以及两个可选字段 `remoteExperimentUrl` / `remoteExperimentPayload`——用于配置从 UI 一键触发外部实验的 webhook（见 4.5 节）。

DatasetItem 的关键字段及职责：

| 字段 | 必填 | 职责 |
|---|---|---|
| `id` | 是 | item 的主键，按 id 做 upsert；id 在项目级唯一，不能跨 dataset 复用 |
| `datasetId` | 是 | 所属 dataset |
| `input` | 否 | 被测场景的输入，格式完全由你的 task 约定 |
| `expectedOutput` | 否 | 参考答案 / 校验标准 / 检查清单，给 evaluator 用 |
| `metadata` | 否 | 打分需要的附加上下文、来源（source）、难度、case 分组等 |
| `mediaReferences` | 否 | input / expectedOutput / metadata 中媒体引用的解析结果（签名下载 URL） |
| `sourceTraceId` / `sourceObservationId` | 否 | 关联生产 trace / observation，记录用例出处 |
| `status` | 否 | `ACTIVE`（默认）或 `ARCHIVED`；归档后不再参与以后的实验 |

三个可空字段各司其职，不要混用：`input` 只放跑应用需要的输入；`expectedOutput` 只放 evaluator 或复核者需要的参考数据（刻意做 reference-free 评估时可以整个省略）；`metadata` 放来源、场景类型、难度、`case_id` 之类稳定的分组与溯源字段——备注、讨论之类的自由文本放这里，不要塞进 expectedOutput。

### 2.3 DatasetRun 与 DatasetRunItem

- **DatasetRun**：字段有 `id`、`name`、`description`、`metadata`、`datasetId`。实验的 metadata 与 description 描述的是整次运行而非单个 item；SDK runner 会把实验 metadata 传播到子 observation，但 description 只写在 experiment-item 的根 observation 上、不向子级传播。
- **DatasetRunItem**：字段有 `id`、`datasetRunId`、`datasetItemId`、`traceId`、`observationId`（可选，仅为兼容旧 SDK 保留）。官方建议 DatasetRunItem 直接引用 traceId。
- **当前不支持重复运行**：Langfuse 假设每个 dataset item 在一次实验中只出现一次，读取端每个 item 最多返回一条 experiment item；重复运行支持在 [issue #5855](https://github.com/langfuse/langfuse/issues/5855) 中跟踪。

### 2.4 Task 与 Evaluator 函数定义

通过 SDK 跑实验时，你要提供两类函数（类型名见 Python/JS SDK 参考）：

- **Task**（Python `TaskFunction` / JS `ExperimentTask`）：接收一个 dataset item，返回输出。托管 dataset 的 item 是对象，字段用属性访问（`item.input`）；本地数据是 dict/对象，按你传入的形状取值。
- **Evaluator**（Python `EvaluatorFunction` / JS `Evaluator`）：接收 input、output、expectedOutput（Python 蛇形 `expected_output`）、metadata，返回 `Evaluation`（`name`、`value`、`comment`），成为 trace 上的 score。
- **Run Evaluator**（Python `RunEvaluatorFunction` / JS `RunEvaluator`）：接收全部 item 结果，返回聚合 `Evaluation`；在托管 dataset 上运行时，分数挂在整个 dataset run 上。

### 2.5 实体关系

**图 8-1：Dataset / DatasetItem / DatasetRun / DatasetRunItem / Trace / Score / ScoreConfig 的关系**

```mermaid
erDiagram
    DATASET ||--o{ DATASET_ITEM : contains
    DATASET ||--o{ DATASET_RUN : "runs experiments on"
    DATASET_RUN ||--o{ DATASET_RUN_ITEM : contains
    DATASET_ITEM ||--o{ DATASET_RUN_ITEM : "referenced by"
    DATASET_RUN_ITEM ||--|| TRACE : "links to"
    TRACE ||--o{ OBSERVATION : contains
    TRACE ||--o{ SCORE : "scored by"
    OBSERVATION ||--o{ SCORE : "scored by"
    DATASET_RUN ||--o{ SCORE : "run-level scores"
    SCORE_CONFIG ||--o{ SCORE : "schema via configId"

    DATASET {
        string id
        string name
    }
    DATASET_ITEM {
        string id
        string datasetId
        object input
        object expectedOutput
        object metadata
        string status
    }
    DATASET_RUN {
        string id
        string name
        string datasetId
    }
    DATASET_RUN_ITEM {
        string id
        string datasetRunId
        string datasetItemId
        string traceId
    }
    SCORE {
        string id
        string name
        number value
        string dataType
        string datasetRunId
        string configId
    }
```

> 🖼️ 静态图：[PNG](diagrams/08-01-dataset-er-model.png) ｜ [SVG](diagrams/08-01-dataset-er-model.svg)



看这张图要注意两点：一是 DatasetRunItem 是把"测试用例"与"执行 trace"连起来的唯一桥梁，实验对比 UI 的逐项 diff 全靠它；二是 Score 有四种挂载点（trace、observation、session、dataset run），run 级分数走 `datasetRunId`，与 item 级分数（挂在 trace/observation 上）是两套数据。

> 💡 Langfuse v4 起还支持**本地数据实验**（local datasets）：`data` 参数直接传进程内的数组，不要求预先在 Langfuse 建好 dataset，实验同样出现在 Experiments 列表里、可参与对比；托管 dataset 额外提供共享用例与历史版本。每次 task 执行仍会生成一条 trace 供调试。

## 3. 构建 Dataset

### 3.1 数据从哪来

官方推荐按顺序积累 dataset：

1. **生产 trace**：挑出应用表现不如预期的 trace，让专家补上 expected output，之后的应用版本就在同样的数据上测（最常见起点）；
2. **人工编写**：按既定需求、边界条件、必须可靠处理的行为写用例；
3. **标注产出**：把生产样本送进 annotation queue，复核者给出的分数、失败原因、修正答案都可以沉淀为 dataset item 的 expectedOutput；
4. **合成数据**：明确要补哪个维度之后，用 LLM 批量生成。用例应覆盖三类：正常路径（happy path）、边界情况（超长输入、歧义问题）、对抗情况（prompt injection、内容违规、逻辑陷阱）。

规模参考（来自 Academy）：

| 用途 | 建议规模 |
|---|---|
| 探索单个问题 | 约 10 条 |
| 测试模型能力边界 | 约 10 条复杂的未解决样例 |
| 大改动的 CI 检查 | 100–1000 条，覆盖生产分布 |
| Guardrail 渗透测试 | 大且持续增长，随生产暴露补充 |

### 3.2 创建 Dataset 与 DatasetItem（UI / SDK / API）

**创建 dataset**

Python SDK：

```python
langfuse.create_dataset(
    name="<dataset_name>",
    description="My first dataset",       # 可选
    metadata={"author": "Alice"},         # 可选
)
```

JS/TS SDK（走通用 API 客户端）：

```ts
import { LangfuseClient } from "@langfuse/client";

const langfuse = new LangfuseClient();

await langfuse.api.datasets.create({
  name: "<dataset_name>",
  description: "My first dataset",       // 可选
  metadata: { author: "Alice" },         // 可选
});
```

UI：进入 `Your Project` > `Datasets`，点击 `+ New dataset`。

**添加 item**

Python SDK：

```python
langfuse.create_dataset_item(
    dataset_name="<dataset_name>",
    input={"text": "hello world"},          # 任意 Python 对象，可选
    expected_output={"text": "hello world"}, # 任意 Python 对象，可选
    metadata={"model": "llama3"},           # 可选
    # 关联生产数据出处：
    # source_trace_id="<trace_id>",
    # source_observation_id="<observation_id>",
)
```

JS/TS SDK：

```ts
await langfuse.dataset.createItem({
  datasetName: "<dataset_name>",
  input: { text: "hello world" },
  expectedOutput: { text: "hello world" },
  metadata: { model: "llama3" },
});
```

通过 SDK 创建时 item id 是稳定的：带上相同 `id` 再调 `create_dataset_item` / `createItem` 会更新原条目而不是产生重复，所以初始化脚本可以安全重跑。UI 里编辑 / 归档 / 删除 item 在条目菜单里操作，归档的 item 不再进入后续实验。

UI 还有两条批量入口：

- **CSV 导入**：空 dataset 里点 `Upload CSV`，把 CSV 的 `input`、`expected_output`、`metadata` 列拖到对应字段完成映射。CSV 只适合文本与结构化 JSON，多模态请走 UI 编辑器或 SDK。
- **从 Observations 表批量加入**：在 Observations 表里筛选并勾选多条 observation，`Actions` > `Add to dataset`，可新建或追加到已有 dataset，并配置字段映射（整字段映射、JSON path 提取、多字段拼对象）。批量操作在后台执行、支持部分成功：对 dataset schema 校验失败的条目不会阻塞其他条目，错误记录在 `Settings` > `Batch Actions` 里查看。

### 3.3 从生产 trace / observation 加入

单个加入：打开 trace 详情，选中一个 observation，点 observation 头部的 `Add to` > `Dataset`，弹窗会预填该 generation 的 input，并把它的 output 作为 expected output，确认后入集。

SDK 加入并保留出处：

```python
langfuse.create_dataset_item(
    dataset_name="<dataset_name>",
    input={ "text": "hello world" },
    expected_output={ "text": "hello world" },
    source_trace_id="<trace_id>",        # 关联源 trace
    source_observation_id="<observation_id>",  # 可选：具体到某个 observation
)
```

### 3.4 多模态 DatasetItem

`input`、`expectedOutput`、`metadata` 三个字段都可以带媒体附件（图片、音频、视频、文档等）。UI 里在 item 编辑器用附件按钮 / 拖拽 / 粘贴；SDK 里用 `LangfuseMedia` 包装后上传：

```python
from langfuse.media import LangfuseMedia

langfuse.create_dataset_item(
    dataset_name="visual-qa",
    input={
        "question": "What is shown in this image?",
        "image": LangfuseMedia(
            file_path="./example.jpg",
            content_type="image/jpeg",
        ),
    },
    expected_output={"label": "invoice"},
)
```

```ts
import { LangfuseClient, LangfuseMedia } from "@langfuse/client";
import fs from "node:fs";

await langfuse.dataset.createItem({
  datasetName: "visual-qa",
  input: {
    question: "What is shown in this image?",
    image: new LangfuseMedia({
      source: "bytes",
      contentBytes: fs.readFileSync("./example.jpg"),
      contentType: "image/jpeg",
    }),
  },
  expectedOutput: { label: "invoice" },
});
```

> ⚠️ 多模态 dataset 目前只支持 SDK 实验运行（Python SDK >= 4.10.0、JS/TS `@langfuse/client` >= 5.6.0）；UI 发起的实验还不支持带媒体附件的 item，CSV 导入同样不支持。

### 3.5 文件夹、schema 校验与版本

- **文件夹**：dataset 名称里加斜杠（`/`）即形成虚拟文件夹，如 `evaluation/qa-dataset`。SDK 与 API 里按全名访问；在 JS/TS 或 API 中作为路径参数时要 URL 编码（`encodeURIComponent(name)`）。
- **Schema 校验**：可在创建或编辑 dataset 时为 `input` 与 `expectedOutput` 定义 JSON Schema，之后所有 item 自动校验，不合规的写入会被拒绝并返回具体错误。Python 用 `create_dataset(..., input_schema=..., expected_output_schema=...)`，JS 用 `langfuse.api.datasets.create({..., inputSchema, expectedOutputSchema})`。
- **版本**：item 的每次新增、更新、删除、归档都产生一个新的 dataset 版本（按时间戳组织）。读取 API 默认返回最新版本，传 `version` 时间戳可取回历史状态；版本只作用于 item，dataset schema 的变更不产生新版本。跑实验时可以钉住版本：

```python
from datetime import datetime, timezone
from langfuse import get_client

langfuse = get_client()
version_timestamp = datetime(2025, 12, 15, 6, 30, 0, tzinfo=timezone.utc)

# 取回某个时间点的 dataset 状态（包括后来被更新或删除的 item）
versioned_dataset = langfuse.get_dataset("my-dataset", version=version_timestamp)
# 不带 version 则取最新版本
dataset_latest = langfuse.get_dataset("my-dataset")
```

```ts
const versionTimestamp = new Date("2025-12-15T06:30:00Z").toISOString();
const datasetAtVersion = await langfuse.dataset.get("my-dataset", {
  version: versionTimestamp,
});
```

在 UI 上发起实验时（SDK 或 UI 实验都一样），Dataset Selection 步骤里有 Dataset Version 下拉框，不选则用最新版本。用固定版本跑两次实验，是保证对比可复现的基础手段。

## 4. 运行实验

### 4.1 三条路径怎么选

| 路径 | 执行位置 | 数据来源 | 适用场景 |
|---|---|---|---|
| 通过 SDK | 你的本地 / CI 进程 | Langfuse dataset 或本地数据 | 测试完整应用或 agent 代码（Python / JS/TS），做 CI 门禁 |
| 通过 UI（prompt 实验） | Langfuse worker | Langfuse dataset | 不写代码，快速换 prompt 版本或模型对比 |
| 通过 OpenTelemetry | 你的进程（任意语言） | Langfuse dataset 或本地数据 | 没有 Python/JS SDK 的语言、自定义 OTLP 管道、重放历史 trace |

读取实验结果统一走 Experiments API（第 8 节）；没有公开的 REST 端点可以直接创建实验。

### 4.2 通过 SDK 运行实验

Experiment runner 是 SDK 推荐的高层封装，自动处理：并发执行（可配置上限）、全程自动 tracing、item 级与 run 级评估、错误隔离（单个 item 失败不中断整个实验）、dataset 集成。

**用 Langfuse 托管 dataset（最常见）**

Python SDK：

```python
from langfuse import Evaluation, get_client
from langfuse.openai import OpenAI

langfuse = get_client()
client = OpenAI()

# 你的应用函数：保持与生产同一条代码路径
def answer_question(question: str) -> str:
    response = client.responses.create(
        model="gpt-5-mini",
        input=[{"role": "system", "content": "Answer the question."},
               {"role": "user", "content": question}],
    )
    return response.output_text

def application_task(*, item, **kwargs):
    # 托管 dataset：item 是 DatasetItem 对象，用属性访问
    return answer_question(item.input["question"])

def exact_match(*, output, expected_output, **kwargs):
    return Evaluation(
        name="exact_match",
        value=1.0 if output == expected_output else 0.0,
    )

try:
    dataset = langfuse.get_dataset("san-francisco-sites")
    result = dataset.run_experiment(
        name="San Francisco sites",
        run_name="San Francisco sites v1",   # dataset run 的名字
        description="First prompt for answering questions",
        task=application_task,
        evaluators=[exact_match],
    )
    print(result.format())   # 终端摘要 + 实验链接
finally:
    # 短生命周期进程必须在退出前 flush，trace 才能送达
    langfuse.flush()
```

JS/TS SDK（前提：已按[《03 · Tracing 埋点指南》](03-tracing-埋点指南.md)初始化 OpenTelemetry）：

```typescript
import { LangfuseClient, type Evaluator } from "@langfuse/client";
import { LangfuseSpanProcessor } from "@langfuse/otel";
import { NodeSDK } from "@opentelemetry/sdk-node";

const otelSdk = new NodeSDK({ spanProcessors: [new LangfuseSpanProcessor()] });
otelSdk.start();

const langfuse = new LangfuseClient();

const exactMatch: Evaluator = async ({ output, expectedOutput }) => ({
  name: "exact_match",
  value: output === expectedOutput ? 1 : 0,
});

async function main() {
  const dataset = await langfuse.dataset.get("san-francisco-sites");

  const result = await dataset.runExperiment({
    name: "San Francisco sites",
    runName: "San Francisco sites v1",
    description: "First prompt for answering questions",
    task: async (item) => {
      const { question } = item.input as { question: string };
      return answerQuestion(question); // 你的应用函数
    },
    evaluators: [exactMatch],
  });

  console.log(await result.format({ includeItemResults: true }));
}

main()
  .catch((error) => { console.error(error); process.exitCode = 1; })
  // 短生命周期进程必须 shutdown，缓冲的 span 才会导出
  .finally(() => otelSdk.shutdown());
```

**用本地数据（不建托管 dataset）**

```python
local_data = [
    {"input": "What is the capital of France?", "expected_output": "Paris"},
    {"input": "What is the capital of Germany?", "expected_output": "Berlin"},
]

result = langfuse.run_experiment(
    name="Geography Quiz",
    description="Testing basic functionality",
    data=local_data,
    task=my_task,
)
print(result.format())
```

```typescript
const localData /* : ExperimentItem[] */ = [
  { input: "What is the capital of France?", expectedOutput: "Paris" },
  { input: "What is the capital of Germany?", expectedOutput: "Berlin" },
];

const result = await langfuse.experiment.run({
  name: "Geography Quiz",
  description: "Testing basic functionality",
  data: localData,
  task: myTask,
});
```

> ⚠️ Python 里两种数据源的取值方式不同：本地数据传的是 dict，task 里用 `item["input"]`；托管 dataset 的 task 拿到 `DatasetItem` 对象，用 `item.input`。写 task 前先确认数据来源，混用会直接 KeyError / AttributeError。

`run_experiment`（本地数据）与 `dataset.run_experiment`（托管 dataset）的常用配置项两边一致：

| 参数（Python / JS） | 作用 |
|---|---|
| `name` / `name` | 实验名 |
| `run_name` / `runName` | 覆盖 dataset run 的名字 |
| `description` / `description` | 实验描述 |
| `data` / `data` | 本地数据数组（托管 dataset 时不需要） |
| `task` / `task` | 任务函数 |
| `evaluators` / `evaluators` | item 级评估函数列表 |
| `run_evaluators` / `runEvaluators` | run 级聚合评估函数列表 |
| `max_concurrency` / `maxConcurrency` | 最大并发数 |
| `metadata` / `metadata` | 附加到全部 trace 的实验级 metadata |

**trace 如何与 dataset item 关联**：v5/v6 SDK 的 runner 通过 OpenTelemetry 属性把实验上下文写进每个 item 的 trace（`langfuse.experiment.*`，见 4.4 节），每个 task 执行生成一条 trace，根 observation 带上 item 的 input 与实际输出，Langfuse 服务端据此把多条 trace 合成一次实验。因此 JS/TS 必须先初始化 OTEL；Python SDK 自带摄取通道，但同样要求结束时 `flush()`。

**多模态 item 的取值**：SDK 拉取 dataset 时，媒体 token 默认被水合成签名的 `LangfuseMediaReference`，提供 `fetch_bytes()` / `fetch_base64()` / `fetch_data_uri()`（JS 为 `fetchBytes()` / `fetchBase64()` / `fetchDataUri()`）。签名 URL 会过期，过期前重新拉一次 dataset 即可拿到新引用。

**Autoevals 集成**：现成评估函数可直接转成 Langfuse evaluator：

```python
from langfuse.experiment import create_evaluator_from_autoevals
from autoevals.llm import Factuality

evaluator = create_evaluator_from_autoevals(Factuality())
```

```typescript
import { Factuality } from "autoevals";
import { createEvaluatorFromAutoevals } from "@langfuse/client";

const factualityEvaluator = createEvaluatorFromAutoevals(Factuality());
```

**返回值**：runner 返回的结果对象包含 `item_results` / `itemResults`（每个 item 的输出与 evaluations）、`run_evaluations` / `runEvaluations`（run 级分数）、`experiment_url` / `experimentUrl`（实验链接）、`format()`（终端摘要）。CI 门禁脚本直接在这些字段上断言（第 7 节）。

### 4.3 通过 UI 运行 prompt 实验

UI 实验（Prompt Experiment）让你不写代码，直接在 dataset 上换 prompt 版本或模型。

**前提**：

1. 有一个"可用"的 prompt：prompt 变量名与 dataset item `input` 的 JSON key 一一对应（例如 prompt 里的 `{{question}}` 对应 item input 的 `"question"` key）；chat prompt 还可以用占位符（placeholder）映射对话历史，占位符内的变量不解析。
2. 有一个"可用"的 dataset：item 的 `input` 是 JSON 对象，且 key 与 prompt 变量匹配。
3. 项目设置里配置好 LLM connection（执行 prompt 的模型连接）。
4. 可选：配置 LLM-as-a-judge 或 code evaluator 来按 expected output 自动打分。

**步骤**：`Datasets` > 打开目标 dataset > `Run experiment` > 在 `via User Interface` 下点 `Configure`，然后依次：设置实验名、选择 prompt（含版本）、选择 LLM 连接、选择 dataset（可指定 dataset 版本）、可选开启 structured output（强制 JSON schema 响应，schema 可在 Playground 里建好复用）、可选选择 evaluator，点 `Create` 触发。实验在 Langfuse worker 里逐条处理 dataset item，完成后在 Experiments 页看聚合分数并逐项对比。

> 💡 只有一个动态内容时，官方建议用"静态 system prompt + 整条用户消息作为变量"的 chat prompt；多个动态内容则每个内容一个变量，方便映射。

### 4.4 通过 OpenTelemetry 运行实验

不使用 Python/JS SDK（其他语言、自建 OTLP 管道）时，直接在 OTEL span 上挂实验属性，Langfuse 会把这些 trace 合成一次实验。三层上下文：

| 层级 | 作用 | 载体 | 属性 |
|---|---|---|---|
| Experiment 上下文 | 把实验身份传播到所有 item trace 的所有 span | Baggage | `langfuse.experiment.id`、`langfuse.experiment.name`、`langfuse.experiment.dataset.id`、`langfuse.experiment.metadata.*`（可选）、`langfuse.environment`（可选） |
| Experiment item 根 | 标识单条 item trace 的根，携带输入与输出 | 根 span 属性 | `langfuse.observation.input`、`langfuse.observation.output`、`langfuse.experiment.description`（可选）、`langfuse.experiment.item.expected_output`（可选）、`langfuse.experiment.item.metadata.*`（可选） |
| Item 上下文 | 把 item 身份传播到该 trace 的根与子 span | 根属性 + Baggage | `langfuse.experiment.item.id`、`langfuse.experiment.item.root_observation_id`、`langfuse.experiment.item.version`（可选） |

关键约束：

- 每个 experiment item 恰好一条 trace；每个 item 的执行必须以实验 Baggage 启动且没有活动父 span，不要包一层"experiment span"。
- 根 span 的 `langfuse.experiment.item.root_observation_id` 必须等于它自己的 OTel `spanId`，最好让该 span 就是 OTel trace 根。
- 实验 id、name、dataset id 必须在整个实验的所有 span 上一致；item id 与 root_observation_id 必须在单条 item trace 内一致——不一致实验就会被拆散或不显示。
- 关联托管 dataset 时，`langfuse.experiment.dataset.id` 填 `Dataset.id`、`langfuse.experiment.item.id` 填 `DatasetItem.id`；本地数据则可以用自己的稳定 id 做关联，但不要设 item version。
- 实验分数挂在根 observation 上：Scores API 里 `traceId` 用根 span 的 traceId、`observationId` 用根 span 的 spanId。
- Baggage 会随出站请求头发给下游服务，不要放敏感值。
- 建议给实验流量单独的 environment（如 `langfuse.environment=experiment`），避免与生产流量混在一起。

配置 `BaggageSpanProcessor`（把 Baggage 复制到每个新建 span）的具体做法见 OpenTelemetry 集成文档。

### 4.5 从 UI 远程触发 SDK 实验（remote experiment）

SDK 实验跑在你自己的环境里（要访问内网工具、私有检索等），可以让团队成员从 Langfuse UI 一键触发它：

1. 打开目标 dataset > `Run experiment` > 在 `via Webhook` 下点 `Configure`；
2. 填写接收触发请求的外部服务 URL，并配置一份默认 config（触发者可修改）；
3. 可选：启用与 prompt webhook 相同的 HMAC 签名头 `x-langfuse-signature`，并在 Advanced Options 里加自定义请求头；
4. 之后团队成员点 `Run`，Langfuse 会向你的 webhook 发送 dataset 元数据（ID 与名称）及配置。

你的 webhook 端点应当**快速返回 2xx，然后异步执行实验**：拉取 dataset、跑应用、评估，把结果作为一次新的实验写回 Langfuse。

### 4.6 一次 SDK 实验运行的时序

**图 8-2：一次 SDK 实验运行（逐 item：task → trace → evaluator → score，结束后汇总）**

```mermaid
sequenceDiagram
    autonumber
    participant R as Experiment Runner (SDK)
    participant T as Task（你的应用）
    participant L as Langfuse
    participant E as Evaluator（你的函数）

    R->>L: 拉取 dataset（get_dataset / dataset.get）
    loop 对每个 DatasetItem（并发受 max_concurrency 限制）
        R->>L: 启动 item trace（根 observation 挂 langfuse.experiment.* 属性）
        R->>T: task(item)
        T->>L: 子 observation（模型调用、工具调用等）
        T-->>R: 返回 output
        R->>E: 传入 input / output / expectedOutput / metadata
        E-->>R: Evaluation(name, value, comment)
        R->>L: 写入 Score（挂在 item trace 上）
    end
    R->>R: run_evaluators 计算聚合指标（如 avg_accuracy）
    R->>L: 写入 run 级 Score（挂在整个 dataset run 上）
    Note over R: result.format() 输出摘要与实验链接
```

> 🖼️ 静态图：[PNG](diagrams/08-02-experiment-run-sequence.png) ｜ [SVG](diagrams/08-02-experiment-run-sequence.svg)



看这张图要注意：task 的每次执行都是一条独立 trace（调试时能下钻到模型调用）；item 级 score 与 run 级 score 的挂载点不同，前者在 trace 上、后者在 dataset run 上——对比与告警时别把两者混为一谈。

## 5. 实验里的 evaluator

### 5.1 item 级 SDK evaluator（布尔 / 数值）

evaluator 在你的实验进程里执行，函数签名固定：接收 item 的 input、output、expectedOutput、metadata，返回 `Evaluation`。布尔结论约定用 1/0 表达：

```python
from langfuse import Evaluation

def accuracy_evaluator(*, input, output, expected_output, metadata, **kwargs):
    if expected_output and expected_output.lower() in output.lower():
        return Evaluation(name="accuracy", value=1.0, comment="Correct answer found")
    return Evaluation(name="accuracy", value=0.0, comment="Incorrect answer")

def length_evaluator(*, input, output, **kwargs):
    return Evaluation(name="response_length", value=len(output))
```

```typescript
const accuracyEvaluator = async ({ input, output, expectedOutput }) => {
  if (expectedOutput && output.toLowerCase().includes(expectedOutput.toLowerCase())) {
    return { name: "accuracy", value: 1.0, comment: "Correct answer found" };
  }
  return { name: "accuracy", value: 0.0, comment: "Incorrect answer" };
};
```

同步与异步函数都可以，一个实验可以挂多个 evaluator。value 是数值；score 本身支持 `NUMERIC`、`CATEGORICAL`、`BOOLEAN`、`TEXT` 四种数据类型，可用 ScoreConfig 固定取值范围或类别集（见[《07 · 评估体系》](07-evaluation-评估体系.md)）。

### 5.2 run 级 evaluator

run 级 evaluator 对整个实验结果计算聚合指标，在托管 dataset 上分数直接挂在 dataset run 上（即"run-level score"，不可变，代表整次运行的聚合表现）：

```python
def average_accuracy(*, item_results, **kwargs):
    accuracies = [
        ev.value for result in item_results
        for ev in result.evaluations
        if ev.name == "accuracy"
    ]
    if not accuracies:
        return Evaluation(name="avg_accuracy", value=None)
    avg = sum(accuracies) / len(accuracies)
    return Evaluation(name="avg_accuracy", value=avg)
```

JS/TS 版本签名相同：`async ({ itemResults }) => ...`——对每个 item 的 `evaluations` 过滤同名分数求均值，返回 `{ name: "avg_accuracy", value }`，并以 `runEvaluators: [averageAccuracy]` 传入。

### 5.3 托管 evaluator：LLM-as-a-judge、decision model、code evaluator

不在自己代码里写评估逻辑时，可以用 Langfuse 托管的三种 evaluator（详见[《07 · 评估体系》](07-evaluation-评估体系.md)）：

- **LLM-as-a-Judge**：用 LLM 按提示打分并给出理由，适合语气、忠实度、有用性这类主观判断；
- **Decision-model evaluators**：让模型回答结构化的类型化问题并输出结论，适合大批量分类或 yes/no 判定；
- **Code evaluators**：在 Langfuse 里写 Python/TypeScript 确定性检查，跨 observation 与实验复用。

托管 evaluator 通过 **evaluator + rule** 模型触发：rule 是过滤条件与采样率，命中后触发一个或多个 evaluator。针对实验场景，rule 过滤实验运行产生的 observation（按 dataset、实验名、item 根 observation 等）。在 dataset 或实验上选择托管 evaluator 时，Langfuse 会自动创建一条作用域为该 dataset、采样率 100% 的 observation rule，新 run 会自动被打分。UI 发起的 prompt 实验也走这条路：配置时选好的 LLM-as-a-judge 或 code evaluator 会按 dataset 的 expected output 给每条响应打分。

### 5.4 第三方评估器：Ragas、autoevals

- **Ragas**：RAG 专用开源指标库（faithfulness、answer relevancy、context precision 等），指标多为 reference-free，不需要 expectedOutput。接法是把每个 Ragas metric 包成一个异步 evaluator：用 item 的 question、task 输出的 answer 与 contexts 构造 `SingleTurnSample`，调用 metric 的 `single_turn_ascore`，返回 `Evaluation`。分数会落到每条 item trace 和 dataset run 上，同一 dataset 上的连续 run 可在 UI 里并排比较。
- **Autoevals**：通过 `create_evaluator_from_autoevals`（Python，`from langfuse.experiment`）或 `createEvaluatorFromAutoevals`（JS，`@langfuse/client`）把现成评估器（Factuality、Levenshtein 等）转成 Langfuse evaluator。

## 6. 对比实验

### 6.1 选择可比的 run

对比的目的是决定一次 prompt、模型、检索或代码改动能不能上线。进入 **Experiments** 页，勾选要比较的 run，打开对比视图，选一个**已复核过的发布版 run 作为 baseline**。可比性三件事：

1. baseline 与候选使用**同一 dataset 版本**与**同一 evaluator 定义**；把应用 commit、prompt / 模型版本、evaluator 版本记录在实验 metadata 里；
2. 可以对比不同数据来源的 run，但要先确认两边是同样的输入与 expectedOutput——**缺失的 case 不等于通过的 case**；本地数据实验要在测试产物里保留 case 标识，CI 策略才能显式匹配；
3. **先定发布策略再解读结果**：是"每个必需 case 必须通过"，还是"候选不得让任何已批准通过的 case 失败"？已知失败需要显式接受，新的 run 不会自动变成已批准的 baseline。

### 6.2 看分数与逐项 diff

对比视图里先看总体 score、成本、延迟的差异，再用分数阈值过滤缩小范围，然后并排检查 baseline 与候选在同一个 item 上的输出。典型陷阱是平均值掩盖回归：两次 run 各有 50% 准确率，但一次是"标准退款从对变错"，另一次是"促销退款从错变对"——前者是发布阻断项。可以按分数搜索（如 `scores.similarity:<0.2`）筛出低于阈值的条目，也可以直接在对比视图里对单个 item 标注（Annotate）补一个人工 score。

### 6.3 回归排查与人工复核

打开失败 item 的 trace，检查应用输出以及产生它的中间环节（检索、模型调用、工具）。要把**应用失败**与**evaluator 误判**分开：好的同义改写可能被字符串比对误杀，流畅的回答也可能包含无依据的断言。人工复核的产出用 human score 记录结论与失败原因；需要团队分工复核时把实验 item 的 observation 加进 annotation queue，复核者无需跑你的代码就能打分、解释失败原因、提出修正答案（修正答案可直接沉淀为 dataset 的 expectedOutput）。如果你改了 evaluator，要用新定义对 baseline 和候选**两个版本重新打分**，并保留原实验 metadata 以便复盘。

### 6.4 对比决策流程

**图 8-3：对比 baseline、筛出回归、人工复核的流程**

```mermaid
flowchart TD
    A["在 Experiments 中勾选多个 run"] --> B["确认同一 dataset 版本与 evaluator 版本"]
    B --> C["选择已复核的 run 作为 baseline"]
    C --> D{"聚合分数达标吗"}
    D -->|"未达标"| F["候选不通过"]
    D -->|"达标"| E{"有新失败的 case 吗"}
    E -->|"无回归"| H["检查改进与成本延迟的权衡"]
    E -->|"有回归"| G["逐项 diff：并排看 baseline 与候选输出"]
    G --> I{"应用问题还是 evaluator 误判"}
    I -->|"evaluator 误判"| K["修订 evaluator，对两版重新打分"]
    I -->|"应用问题"| J["人工复核并记录 human score"]
    J --> L["团队复核走 annotation queue"]
    J --> M["把失败 case 沉淀回 dataset"]
    K --> B
    H --> N["显式批准后才能替换 baseline"]
```

> 🖼️ 静态图：[PNG](diagrams/08-03-baseline-comparison.png) ｜ [SVG](diagrams/08-03-baseline-comparison.svg)



看这张图要注意两个出口都指向"人"：evaluator 误判要回到 evaluator 定义层修，应用回归要沉淀回 dataset；任何情况下 baseline 的替换都必须是显式的人工批准，不能让最新成功的 run 自动顶上。

## 7. CI/CD 门禁

### 7.1 先选发布策略，再写门禁

| 策略 | 阻断发布的条件 | 已知失败的处理 |
|---|---|---|
| 每个必需 case 必须通过 | 任一必需 case 未达绝对质量要求 | 修好之前一直阻断；复核后可显式移出必需集 |
| 已批准通过的 case 不得回归 | 某个 case 在已批准 baseline 里通过、候选里失败 | 仅当 baseline 被显式接受时才允许保留失败；改进不受限 |

两种策略可以组合：关键 case 全部必须通过 + 其余已批准通过 case 免于回归。官方强调：**缺失 case、重复 case ID、task 失败、evaluator 缺失或非法结果都必须让门禁失败**，不能被当成"通过"计入分母。

### 7.2 GitHub Actions：langfuse/experiment-action

整体工作流五步：建 dataset → 用 SDK 写实验脚本 → 挂 evaluator → 分数越阈值时 `raise RegressionError` → 用 `langfuse/experiment-action` 在 GitHub Actions 里跑脚本。

```yaml
name: Langfuse experiment gate
on:
  pull_request:

permissions:
  contents: read          # checkout 仓库
  pull-requests: write    # 在 PR 上发实验结果评论
  actions: read           # 可选：让结果链接指向本次 job 日志

jobs:
  experiment:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.14"

      - uses: langfuse/experiment-action@<release tag>   # 钉住某个 release
        with:
          langfuse_public_key: ${{ secrets.LANGFUSE_PUBLIC_KEY }}
          langfuse_secret_key: ${{ secrets.LANGFUSE_SECRET_KEY }}
          langfuse_base_url: https://cloud.langfuse.com
          experiment_path: experiments/support-agent-gate
          dataset_name: support-agent-regression-set
          github_token: ${{ github.token }}
```

### 7.3 experiment(context) 脚本契约

Action 运行 `experiment_path` 指向的脚本（支持 Python / TypeScript / JavaScript，可以是文件、目录或 glob）。每个脚本必须定义一个 `experiment(context)` 函数，`context`（`RunnerContext`）由 Action 构造，负责：

- 用 Action 输入初始化 Langfuse SDK 客户端；
- 按 `dataset_name`（及可选 `dataset_version`）加载 dataset items；
- 注入 `langfuse.*` 前缀的默认 metadata（commit SHA、分支、job URL、actor 等，在 Langfuse UI 可见）。

脚本里用 `context.run_experiment`（Python）/ `context.runExperiment`（JS/TS）跑实验即可继承这些默认值；显式传参可覆盖（如 `data`、`metadata`）。

```python
from langfuse import Evaluation, RegressionError, RunnerContext

THRESHOLD = 0.95

# answer_support_question / exact_match / avg_accuracy 的写法见 4.2 与 5.1、5.2 节
def experiment(context: RunnerContext):
    result = context.run_experiment(
        name="PR gate: support agent",
        task=answer_support_question,
        evaluators=[exact_match],
        run_evaluators=[avg_accuracy],
    )
    accuracy = next(
        (e.value for e in result.run_evaluations if e.name == "avg_accuracy"),
        None,
    )
    if not isinstance(accuracy, (int, float)) or accuracy < THRESHOLD:
        raise RegressionError(
            result=result,        # 附上结果，评论与 result_json 才会带分数
            metric="avg_accuracy",
            value=float(accuracy) if isinstance(accuracy, (int, float)) else 0.0,
            threshold=THRESHOLD,
        )
    return result
```

```typescript
import { RegressionError, type RunnerContext } from "@langfuse/client";

const THRESHOLD = 0.95;

// answerSupportQuestion / exactMatch / avgAccuracy 的写法见 4.2 与 5.1 节
export async function experiment(context: RunnerContext) {
  const result = await context.runExperiment({
    name: "PR gate: support agent",
    task: answerSupportQuestion,
    evaluators: [exactMatch],
    runEvaluators: [avgAccuracy],
  });
  const accuracy = result.runEvaluations.find(
    (e) => e.name === "avg_accuracy",
  )?.value;
  if (typeof accuracy !== "number" || accuracy < THRESHOLD) {
    throw new RegressionError({
      result,
      metric: "avg_accuracy",
      value: typeof accuracy === "number" ? accuracy : 0,
      threshold: THRESHOLD,
    });
  }
  return result;
}
```

### 7.4 Action 输入与输出

| 输入 | 必填 | 说明 |
|---|---|---|
| `langfuse_public_key` | 是 | 项目 ID，存为 GitHub secret |
| `langfuse_secret_key` | 是 | 密钥，存为 GitHub secret |
| `langfuse_base_url` | 否 | 默认 `https://cloud.langfuse.com`；其他区域 / 自托管填对应地址 |
| `experiment_path` | 是 | 实验脚本文件 / 目录 / glob |
| `dataset_name` | 否 | 由 Action 加载并经 RunnerContext 提供的 dataset；不填则脚本自带数据 |
| `dataset_version` | 否 | 钉住 dataset 版本时间戳，默认最新版本 |
| `experiment_metadata` | 否 | 追加的 `key=value` metadata，连同默认 GitHub metadata 一起可见 |
| `should_fail_on_regression` | 否 | 实验抛 `RegressionError` 时让 CI 失败，默认 `true` |
| `should_fail_on_script_error` | 否 | 脚本崩溃或抛非回归错误时让 CI 失败，默认 `true` |
| `should_comment_on_pr` | 否 | 在 PR 上发布 / 更新实验报告评论，默认 `true` |
| `python_sdk_version` | 否 | 为 `.py` 脚本安装的 Python SDK 版本；官方文档写默认装最新版，最低要求 v4.6.0 |
| `js_sdk_version` | 否 | 为 TS/JS 脚本安装的 `@langfuse/client` 版本；默认最新版，最低要求 v5.3.0 |
| `should_skip_sdk_installation` | 否 | 自管 Python/Node 环境时跳过安装；TS 实验需自备 `@langfuse/client`、`@langfuse/tracing`、`@langfuse/otel`、`@opentelemetry/sdk-node`、`tsx` |
| `github_token` | 否 | 用于 PR 评论与解析 job URL；留空则两者都跳过 |

输出：`result_json`（规范化 JSON 结果，schema 见仓库 `schemas/result-json.v1.schema.json`）与 `failed`（任一脚本报错或抛回归时为 `true`）。PR 评论包含每个脚本的状态（通过 / 回归 / 脚本错误）、run 级分数、GitHub Action 日志链接、Langfuse 对比视图链接（dataset 支撑的 run 才有）以及逐项输出与分数表。

关于"阈值"：Action 本身**没有**阈值或 baseline 输入参数——阈值判定与 baseline 检查都写在你的实验脚本里（`RegressionError` / approved baseline 检查），Action 只负责执行与结果呈现。

### 7.5 对比已批准的 baseline（approved baseline）

聚合阈值防不住"新失败的 case"：候选修好两个 case 又弄坏一个，平均分反而更高。官方做法是在仓库里维护一份人工复核过的 baseline 产物：

```json
{
  "run": "reviewed-release-run-id",
  "dataset_version": "2026-07-01T00:00:00Z",
  "evaluator_version": "refund-window-v1",
  "cases": { "standard": true, "sale": false }
}
```

门禁脚本先校验候选用的 dataset 版本与 evaluator 版本和 baseline 一致，然后逐 case 对比：**在 baseline 里通过的 case 在候选里失败 → 抛 `RegressionError`**；case 缺失、重复或 evaluator 结果缺失/非法 → 抛普通错误（走 script-error 通道）。要点：

- baseline 产物来自一次完整 run，经 Compare experiments 人工复核后走正常代码评审入库；**绝不能从被测候选自动生成**；
- dataset 版本、evaluator 版本、源 run 标识、逐 case 的 pass/fail 结论都要存进产物；evaluator 一改就递增版本号并重新复核 baseline；
- `should_fail_on_script_error` 与 `should_fail_on_regression` 两个开关都保持开启——失败的 evaluator 不能悄悄从分母里消失。

### 7.6 其他 CI 系统：Pytest / Vitest

已有测试套件可以留在 Pytest / Vitest 里，不依赖托管 dataset 也能发布实验：本地 JSON case → task 调应用 → evaluator 调你现有的判定函数 → `run_experiment`（本地数据）。两个关键防呆：

- SDK 对无效密钥只打 warning 不报错，所以脚本要先 `langfuse.auth_check()`（Python，密钥缺失返回 False、被拒绝抛 `UnauthorizedError`）或 `await langfuse.getProjectId()`（JS，被拒绝时抛错），run 完再断言 `result.experiment_url` 存在——否则换了区域或吊销的密钥也会"绿灯"；
- 结尾在 `finally` 里 `langfuse.flush()` / `otel.shutdown()`，并断言返回的 case id 集合与输入一致、每个 item 的 output 与分数存在且为通过值。

跑法：`pytest -s test_application_experiment.py`（`-s` 保留实验链接在 CI 日志里）；`npx vitest run test/application-experiment.test.ts`。这套断言实现的是"每个必需 case 必须通过"策略；有显式接受的已知失败时改用 approved-baseline 门禁——不要写"期望断言抛错"的测试，那会把真回归洗成绿灯。

### 7.7 fork PR 的 secret 限制

GitHub 对来自 fork 的 PR 把 `GITHUB_TOKEN` 设为只读，因此**fork PR 的 run 上 PR 评论功能不可用**（`secrets` 同样不注入）。官方给出的绕法及其代价：

- 改用 `pull_request_target` 触发——可用 secrets，但要警惕 GitHub 文档警告的 "pwn request" 安全风险；
- 或用一个由 `workflow_run` 触发、具有提升权限的后续 job。

### 7.8 门禁全景

**图 8-4：CI/CD 门禁（PR → 跑实验 → 与 baseline / 阈值比较 → 通过或阻止合并）**

```mermaid
flowchart TB
    PR["Pull Request<br/>GitHub Actions workflow"]
    ACT["langfuse/experiment-action<br/>跑完脚本后发 PR 评论<br/>输出 result_json 与 failed"]
    CTX["experiment(context) 脚本<br/>context.run_experiment：<br/>跑 dataset 与 evaluators"]
    GATE{"阈值 / approved baseline<br/>检查"}
    PASS["实验通过"]
    FAIL["CI 失败"]
    MERGE["允许合并<br/>复核后可立为新 baseline"]
    BLOCK["阻止合并<br/>修复后重跑"]
    PR --> ACT
    ACT --> CTX
    CTX --> GATE
    GATE -->|"达标"| PASS
    GATE -->|"抛 RegressionError<br/>或脚本错误"| FAIL
    PASS --> MERGE
    FAIL --> BLOCK
```

> 🖼️ 静态图：[PNG](diagrams/08-04-ci-cd-gate.png) ｜ [SVG](diagrams/08-04-ci-cd-gate.svg)



看这张图要注意：判定逻辑（阈值、baseline）全部在你的脚本里，Action 只负责跑脚本、发评论、以 `failed` 输出决定 job 成败；"通过"的 run 也不会自动晋升为 baseline，晋升是仓库里一次显式的代码评审。

## 8. 实验数据的读取与旧端点迁移

### 8.1 新端点

实验创建没有公开 REST 端点：Python/JS 走 Experiment runner，其他语言走 `POST /api/public/otel/v1/traces` 加实验属性；旧的 `POST /api/public/dataset-run-items` 已废弃（Cloud 已于 2026-11-16 移除）。读取用两个 v4 端点：

- `GET /api/public/experiments`：列出实验（过滤 `datasetId`、`name`、`fromStartTime` 等）；
- `GET /api/public/experiment-items`：按 `experimentId` 取实验的 item，`fields=io` 返回输入/输出/期望输出，`fields=scores` 返回分数。

两个端点都**必填** `fromStartTime`（传一个能覆盖目标实验的时间戳），分页用 `meta.cursor`（默认 50 行，最多 100 行，cursor 为空即取完）。

### 8.2 SDK 方法迁移对照

实验读取要求 Python SDK >= 4.13.1 或 JS/TS SDK >= 5.10.0。"dataset run"与"experiment"同义，旧方法→新方法：

| 旧调用（已废弃） | 新调用 |
|---|---|
| Python `client.api.dataset_run_items.list(...)` | `client.api.experiments.list_items(dataset_id=..., experiment_name=..., from_start_time=...)` |
| JS `client.api.datasetRunItems.list(...)` | `client.api.experiments.listItems({ datasetId, experimentName, fromStartTime })` |
| Python `client.api.datasets.get_runs(...)` / `client.get_dataset_runs(...)` | 先解析 dataset ID，再 `client.api.experiments.list(dataset_id=..., from_start_time=...)` |
| JS `client.api.datasets.getRuns(...)` / `client.getDatasetRuns(...)` | 先解析 dataset ID，再 `client.api.experiments.list({ datasetId, fromStartTime })` |
| Python `client.api.datasets.get_run(...)` / `client.get_dataset_run(...)` | `experiments.list(...)` 取实验元数据 + `experiments.list_items(...)` 取 items |
| Python `client.api.dataset_run_items.create(...)` | 改用 `client.run_experiment(...)` / `dataset.run_experiment(...)` |
| JS `client.api.datasetRunItems.create(...)`、`datasetItem.link(...)` | 改用 `client.experiment.run(...)` / `dataset.runExperiment(...)` |
| Python `client.api.datasets.delete_run(...)` / `client.delete_dataset_run(...)` | `experiments.list_items(...)` 收集 traceId 后 `client.api.trace.delete_multiple(trace_ids=...)` |
| JS `client.api.datasets.deleteRun(...)` | `experiments.listItems(...)` 收集 traceId 后 `client.api.trace.deleteMultiple({ traceIds })` |

写入侧说明：Python SDK v4 / JS SDK v5 的 runner 内部仍调 `POST /dataset-run-items`；**Python SDK v5 / JS SDK v6 的 runner 改用 OpenTelemetry 属性记录实验**——保持用 runner 并升级 SDK，应用代码无需改动即可完成迁移。删除侧没有"只删实验"的 API：删 trace 会连带删除其 observations 与相关分数，且单次 `delete_multiple` 最多 1000 条 trace，要翻完所有 experiment-item 页、去重后分批删。

### 8.3 参数映射与语义差异

| 旧端点参数 / 行为 | v4 等价物 |
|---|---|
| 路径里的 `{datasetName}` | `datasetId` 过滤器；用 `GET /v2/datasets/{datasetName}` 解析 ID |
| 路径里的 `{runName}` | `GET /experiments` 的 `name` 过滤器 |
| run 响应内嵌 items | `GET /experiment-items?experimentId=<id>` |
| `page` / `limit` | `cursor`；`limit` 上限 100 |
| （无） | `fromStartTime` 必填、`toStartTime` 可选 |

语义差异：实验按 dataset **ID** 而不是名字查询；item 的输入/输出/期望输出在 `fields=io` 字段组里、分数在 `fields=scores` 字段组里，不再需要"逐条拉 run item 的 trace 收集分数"的老办法。curl 示例：

```bash
# 解析 dataset ID
curl -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  "https://cloud.langfuse.com/api/public/v2/datasets/my-dataset"

# 按名字找实验（带 core 与 scores 字段组）
curl -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  "https://cloud.langfuse.com/api/public/experiments?fromStartTime=2026-07-01T00:00:00Z&datasetId=<dataset-id>&name=my-run&fields=core,scores"

# 取实验的 items（带 io 与 scores）
curl -H "Authorization: Bearer sk-lf-..." \
  -H "langfuse-project-id: <your-project-id>" \
  "https://cloud.langfuse.com/api/public/experiment-items?fromStartTime=2026-07-01T00:00:00Z&experimentId=<experiment-id>&fields=io,scores"
```

run 级分数也可以走 Scores API v3（`GET /api/public/v3/scores`，subject 的 `kind` 为 `experiment`）；完整 trace 细节走 Observations v2（`GET /api/public/v2/observations`）。CLI 同样能读：`npx @langfuse/cli api <resource> <action>`（见[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)）。

## 9. 运维注意

### 9.1 实验不能取消

UI 与 API 都没有取消 / 停止实验的操作：

- **SDK 实验**跑在你自己的进程里——停掉进程即停实验，已完成的 item 保留在 Langfuse；
- **UI 实验**在 Langfuse worker 里跑，直到所有 dataset item 处理完，启动后无法停止。

要降低失误影响，先用小 dataset 试 prompt / 模型；事后想清掉一次实验的结果，只能删其 traces（见 8.2 节删除方法），注意会连带删分数。

### 9.2 如何取回实验结果

新跑的实验优先用 runner 的返回值（`result.format()`、`item_results`、`run_evaluations`、`experiment_url`）；历史实验用 Experiments API（`/api/public/experiments` 与 `/experiment-items`，两种分数层级都能取）；跨实验、trace、observation 的分数检索用 Scores API v3；完整输入输出下钻用 Observations v2。实验级分数不可变，代表整次运行的聚合表现。

### 9.3 v4 下的实验可见性（历史 run 不显示）

v4 通过 observation 上的实验属性把实验 run 与 trace 关联。**每个实验 item trace 的每个 observation** 都必须带：`langfuse.experiment.id`、`langfuse.experiment.name`、`langfuse.experiment.dataset.id`、`langfuse.experiment.item.id`、`langfuse.experiment.item.root_observation_id`，且在整个实验范围内保持一致。

一个已知坑：JS/TS SDK 5.x 时代手动调用 `item.link()` 产生的旧实验，trace 还在但没有这些实验属性，因此 v4 UI 里不显示。v6 已移除 `item.link()`；新实验一律用 Experiment runner。历史实验两条路：

1. **不迁移**：trace 在 retention 期内仍可查，只是不以实验形式出现在 v4 UI；实验数据不再需要或会随保留策略过期时选这条；
2. **重新摄取**：按原 trace ID / observation ID / 父 ID / **精确原始时间戳** 重发每个 observation 并补全实验属性，原有分数因目标 ID 不变而保持关联。实验 id 与 name 必须用原值且全程一致，否则会在 v4 UI 里被拆成多个实验。**开始时间必须精确匹配、不能加偏移**——ClickHouse 只在 trace ID、observation ID、开始时间三者都一致时才视为替换，否则会生成一条新的永久 observation，推高成本与计数。替换在 ClickHouse 后台 merge 时生效，无时间保证。需要时联系 Langfuse 支持协助。

## 10. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
|---|---|---|---|
| 1 | 最小可用 dataset 起步：约 15–30 条、覆盖最重要输入切片，先跑起来再扩 | 尽早验证 input 形态、evaluator 与 expectedOutput 结构是否可行，不要等"完备" | Academy: Designing datasets |
| 2 | 数据规模按用途选：探索单问题约 10 条，CI 用 100–1000 条覆盖生产分布 | 小集跑得快可每次提交都跑，大集定期跑 | Academy: Datasets |
| 3 | `input` / `expectedOutput` / `metadata` 各司其职：输入、参考数据、溯源与分组字段分开 | 混用会让 evaluator 与复核者拿到错误的字段；备注类内容进 metadata | Academy: Datasets / Designing datasets |
| 4 | 先定评估方式再写 expectedOutput：exact match、参考答案、检查清单、或刻意留空（reference-free） | expectedOutput 的形态由 evaluator 决定，一个 item 也可同时存多种参考数据 | Academy: Datasets（common expected output patterns） |
| 5 | 生产失败 trace 是最好的数据源：挑失败案例入集、专家补 expectedOutput，标注队列的复核结论沉淀回 dataset | dataset 需要随生产分布演进（bad-trace expansion） | Docs: Datasets / Core concepts |
| 6 | 合成 / AI 改写的条目复核后再入集，并在 metadata 里记录 source 与 review status | 合成数据用于补维度缺口，未复核条目会污染评估基准 | Academy: Designing datasets（sources 要逐一 review） |
| 7 | 跑实验前固定 dataset 版本；对比双方用同一 evaluator 定义；把 commit、prompt/模型版本、evaluator 版本写进实验 metadata | 数据与判尺都固定，比较才有意义；保证决策可复现 | Docs: Compare experiments |
| 8 | baseline 必须显式批准并存进仓库产物，不用最新成功 run 自动顶替；输入或 evaluator 变更后重新复核 baseline | 防止"最新即最优"的假阳性；已知失败要显式接受 | Docs: CI/CD / Compare experiments |
| 9 | 缺失 case、重复 case ID、task 失败、evaluator 缺失或非法结果一律让门禁失败 | 否则分母缩小、绿灯失真 | Docs: CI/CD |
| 10 | 给 item 用稳定的 `id` / `case_id`，初始化脚本可安全重跑 | SDK 按 id upsert；本地数据实验也要保留 case 标识供 CI 匹配 | Docs: Evaluate experiments / Compare experiments |
| 11 | 短生命周期脚本结尾 `langfuse.flush()`（Python）/ `otelSdk.shutdown()`（JS/TS）；JS 实验先初始化 OpenTelemetry | 缓冲的 trace 不导出就丢了，这是"实验缺 trace"的首要原因 | Docs: Evaluate experiments FAQ |
| 12 | CI 里先校验密钥（`auth_check()` / `getProjectId()`），run 完断言 `experiment_url` 存在 | SDK 对坏密钥只告警，不加检查会绿灯放行 | Docs: CI/CD（其他 CI 系统） |
| 13 | 实验流量用独立 environment（如 `experiment`） | 不与生产流量混淆，监控与成本都好归因 | Docs: OTEL experiments |
| 14 | 远程实验 webhook 快速返回 2xx、异步执行实验 | Langfuse 等待响应；同步跑长实验会超时 | Docs: Experiments via SDK |
| 15 | 从小处起步：先并排人工读 20–30 个真实例子的 trace，再固化 evaluator | 先建立"什么是更好"的直觉，指标才不会被误读 | Academy: Experiments |

## 11. 常见坑与排错

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 升级 v4 后历史实验 run 不显示 | 旧 JS SDK 手动 `item.link()` 的 trace 缺少 `langfuse.experiment.*` 属性 | 新实验改用 Experiment runner（JS SDK v6 已移除 `item.link()`）；历史数据按第 9.3 节重摄或不迁移 |
| 实验跑完 Langfuse 里没有 trace | 短进程退出前未 flush/shutdown；或环境变量没配对 | Python 补 `langfuse.flush()`；JS 补 `otelSdk.shutdown()`；核对 `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` / `LANGFUSE_BASE_URL` |
| CI 全绿但 Langfuse 里没有实验 | SDK 对无效/吊销密钥只打 warning | run 前 `auth_check()` / `getProjectId()`，run 后断言 `result.experiment_url` |
| Python task 报 KeyError / AttributeError | 本地数据是 dict（`item["input"]`），托管 dataset 是对象（`item.input`），两种取值混用 | 按 4.2 节的区分写 task；同一条 task 服务两种来源时先判类型 |
| exact match 大量 0 分但答案"看起来对" | 大小写、多余措辞、标点导致字符串不等 | exact match 只适合确定性输出契约；语义判断换 LLM-as-a-judge |
| UI 发起的实验失败或不支持图片 item | UI 实验不支持带媒体附件的 dataset item | 多模态实验改用 SDK 运行（Python >= 4.10.0 / `@langfuse/client` >= 5.6.0） |
| 多模态实验取媒体报错 | 签名 URL 过期 | 重新 `get_dataset` / `dataset.get` 拉取新的 media reference |
| UI prompt 实验跑不起来 | prompt 变量与 dataset item input 的 key 不匹配；LLM connection 未配置 | 让变量名与 key 一一对应；项目设置里先建 LLM connection |
| 批量"Add to dataset"部分条目缺失 | schema 校验失败的条目被跳过（部分成功机制） | 到 `Settings` > `Batch Actions` 查看错误日志，修正后重跑 |
| dataset 名带 `/` 时 API/JS 报 404 | 路径参数未 URL 编码 | JS/TS 用 `encodeURIComponent(name)` 后再传 |
| 想取消正在跑的实验找不到入口 | Langfuse 没有取消功能 | SDK 实验停进程；UI 实验等它跑完；结果可事后删 trace 清理 |
| 删除实验后分数/观测也消失了 | 没有只删实验的 API，删 trace 连带删 observations 与 scores | 删除前确认范围；或干脆归档 dataset item、保留数据 |
| 旧代码调 `GET /datasets/{name}/runs` 报 404 | 旧 dataset-run 读取端点已在 Cloud 移除 | 迁移到 `/api/public/experiments` + `/experiment-items`（第 8 节对照表） |
| 调用 experiments API 报缺少参数 | 新端点 `fromStartTime` 必填、按 `datasetId` 而非名字查询 | 先用 `GET /v2/datasets/{name}` 解析 ID；带上覆盖目标实验的时间戳；按 cursor 翻页 |
| OTEL 实验被拆成多个或不显示 | 实验属性在 span 间不一致（id/name/dataset id 不统一，或缺 root_observation_id） | 用 Baggage 传播实验上下文；保证每 item 一条 trace、根 span 的 `root_observation_id` 等于自身 spanId |
| PR 上没有实验结果评论 | 触发自 fork PR（token 只读）；或没给 `pull-requests: write` | fork PR 用 `pull_request_target` / `workflow_run` 方案（注意 pwn request 风险）；补权限 |
| 实验对比里评论缺 "View in Langfuse" 链接 | run 没有用托管 dataset | workflow 里传 `dataset_name`，让 Action 生成对比视图链接 |

## 参考来源

- [Datasets](https://langfuse.com/docs/evaluation/experiments/datasets)
- [Experiments Data Model](https://langfuse.com/docs/evaluation/experiments/data-model)
- [Experiments via SDK](https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk)
- [Experiments via UI (Prompt Experiments)](https://langfuse.com/docs/evaluation/experiments/experiments-via-ui)
- [Experiments via OpenTelemetry](https://langfuse.com/docs/evaluation/experiments/experiments-via-opentelemetry)
- [Ingest experiment spans with OpenTelemetry](https://langfuse.com/integrations/native/opentelemetry/experiments)
- [Compare experiments](https://langfuse.com/docs/evaluation/experiments/compare-experiments)
- [Experiments in CI/CD](https://langfuse.com/docs/evaluation/experiments/experiments-ci-cd)
- [Core concepts (Evaluation)](https://langfuse.com/docs/evaluation/core-concepts)
- [Evaluate Experiments](https://langfuse.com/docs/evaluation/get-started/evaluate-experiments)
- [Evaluate an existing application](https://langfuse.com/resources/engineering/evaluate-existing-application)
- [Academy: Datasets](https://langfuse.com/academy/datasets)
- [Academy: Designing datasets](https://langfuse.com/academy/datasets/designing-great-datasets)
- [Academy: Experiments](https://langfuse.com/academy/experiments)
- [Synthetic Datasets cookbook](https://langfuse.com/guides/cookbook/example_synthetic_datasets)
- [Ragas integration](https://langfuse.com/integrations/frameworks/ragas)
- [Scores Data Model](https://langfuse.com/docs/evaluation/scores/data-model)
- [FAQ: Can I cancel a running experiment?](https://langfuse.com/faq/all/cancel-running-experiment)
- [FAQ: How to retrieve experiment scores?](https://langfuse.com/faq/all/retrieve-experiment-scores)
- [FAQ: Experiment runs not visible after upgrading to v4](https://langfuse.com/faq/all/experiment-runs-not-visible-v4)
- [FAQ: Deprecated API migration (Dataset runs → Experiments)](https://langfuse.com/faq/all/deprecated-api-migration)
- [langfuse/experiment-action (GitHub README)](https://github.com/langfuse/experiment-action)
