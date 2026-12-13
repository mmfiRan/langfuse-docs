# 11 · 自托管部署与运维

> **适用基线**：Langfuse v4 · Python SDK v5 · JS/TS SDK v6  
> **最后核对**：2026-12-13，内容以 [Langfuse 官方文档](https://langfuse.com/docs) 为准  
> **上一章**：[《10 · AI 网关》](10-gateway-AI网关.md) ｜ **下一章**：[《12 · API、CLI、MCP 与智能体访问》](12-api-API-CLI-MCP与智能体访问.md)

## 本章导读

1. 本章定位：Cloud 与自托管如何选，许可证与档位区别
2. 架构与组件：web / worker / Postgres / ClickHouse / Redis / Blob 存储各自的职责
3. 快速启动：Docker Compose 与 macOS 本地运行
4. 生产部署：Kubernetes Helm 与云上 Terraform
5. 基础设施选型与要求：各数据存储的作用、云托管选项、备份策略
6. 关键配置：必填环境变量、加密、缓存、健康检查端点
7. 数据摄取链路与异步处理：队列如何工作、事件丢失时怎么查
8. 扩缩容：web / worker 水平扩展、Redis 与 ClickHouse 调优、磁盘治理
9. 安全加固：限制注册、强制 SSO、出站 URL 白名单、遥测与离线运行
10. 数据脱敏（服务端 masking）与数据保留 / 删除
11. 自托管上的评估与 LLM connection、code evaluator、Halo / Topics 的额外要求
12. 环境与项目策略：多环境、多实例部署
13. 版本与升级：兼容矩阵、v3 → v4 升级流程、background migrations、回滚
14. 运维排错手册（FAQ 汇总）
15. 最佳实践清单
16. 常见坑与排错
17. 参考来源

## 1. 本章定位：Cloud 与自托管如何选

Langfuse 是开源软件（核心功能 MIT 协议），可以完全部署在自己的基础设施上。自托管运行的就是驱动 Langfuse Cloud 的同一套代码，但两个角色的运维责任不同：

| 方式 | 适用场景 | 责任方 |
| --- | --- | --- |
| Langfuse Cloud | 最快上手，无需运维 | Langfuse 团队全托管（EU / US / JP / HIPAA 区域，见[《02 · 快速开始》](02-quickstart-快速开始.md)） |
| Docker Compose | 本地使用、单台测试 VM | 自己；无高可用、无扩缩容、无备份 |
| Kubernetes (Helm)、AWS / Azure / GCP (Terraform)、Render / Railway（community） | 生产自托管 | 自己的基础设施 |

> ⚠️ Render 与 Railway 属于社区支持（community-supported），由第三方仓库维护，官方仅尽力支持（best-effort）；其余部署方式由 Langfuse 团队维护并测试。

版本基线（详见 13 节）：自托管 Langfuse v4 自 2026-07-29 起 GA；Langfuse v3 只收到 2027 年 1 月 31 日为止的安全补丁，之后 EOL。Langfuse Cloud 自 2026-11-16 起只运行 v4，自托管没有强制切换日期。

### 1.1 许可证与档位

自托管有三个档位（价格数字均来自官方 pricing-self-host 页面）：

| 档位 | 内容 |
| --- | --- |
| Open Source（免费） | MIT 协议；全部核心平台功能与 API（observability、evaluation、prompt 管理、datasets 等）；用量无限制（Unlimited units / usage）；部署文档与 Helm chart；Enterprise SSO 与 RBAC；社区支持 |
| Self-Hosted Enterprise（Custom Pricing） | 在 OSS 之上增加管理 API、项目级 RBAC、数据保留策略、审计日志等；捆绑 ClickHouse Cloud / ClickHouse BYOC / ClickHouse Private（Langfuse 价格另计，叠加在 ClickHouse 商业套餐之上）；SOC 2 Type II 与 ISO 27001 报告、支持 SLA、可经 AWS Marketplace 或发票计费 |
| Self-Hosted Government（Custom Pricing） | 包含 Enterprise 全部内容，另加 FIPS 140-3 认证模块、加固镜像（hardened images）、气隙部署（air-gapped） |

企业版 / 政府版专属功能（OSS 中为 `--`，以 pricing-self-host 功能对照表为准）：

- 服务端数据脱敏（server-side data masking）、项目级 RBAC、数据保留管理（data retention）、审计日志查看器
- SCIM API（自动用户开通）、Organization creators 白名单、UI 定制、Instance Management API（Admin API）
- 外部媒体存储（External Media Storage, S3）、S3 导出与 Amazon Bedrock LLM connection 的 IAM 角色认证
- 受保护 prompt label（protected deployment labels）
- 政府版专属：FIPS 140-3 认证模块与加固镜像

企业版 / 政府版功能通过 license key 激活：在 **web 与 worker 两个容器**上都设置 `LANGFUSE_EE_LICENSE_KEY=<your-license-key>` 后重新部署；两种 key 用同一个变量，政府版 key 以 `lf_gov_` 开头。

> 💡 OSS 与 Enterprise / Cloud 使用同一代码库。文档中标注 "EE" / "Enterprise Edition" / "Government Edition" 的功能在本章都会注明，避免你在 OSS 实例上找不到对应配置。

## 2. 架构与组件

自托管部署只依赖开源组件，可以部署在本地、云上或高安全内网（on-premises）。应用拆成两个容器，加上四个存储组件和一个可选的 LLM API：

- **Langfuse Web**（镜像 `langfuse/langfuse`，默认端口 `3000`）：提供 Langfuse UI 与全部 API（摄取、Public API、SSO 登录等）。
- **Langfuse Worker**（镜像 `langfuse/worker`，默认端口 `3030`）：异步处理事件——把队列里的事件写入 ClickHouse、执行评估、发送邮件、运行 background migrations 等。
- **PostgreSQL**：全部事务数据（用户、组织、项目、datasets、加密的 API key、设置等）。
- **ClickHouse**：OLAP 存储，保存 traces、observations、scores。**必需组件，没有替代品**。
- **Redis / Valkey**：缓存（API key、prompt）+ BullMQ 任务队列。
- **S3 / Blob 存储**：所有进入系统的原始事件先落盘在此，另存多模态附件与批量导出。
- **LLM API / Gateway（可选）**：仅 Playground、LLM-as-a-Judge 评估、prompt experiments、Topics 等附加功能需要；trace 摄取不需要，因为 trace 由客户端 SDK 采集。

**图 11-1：自托管部署拓扑**

```mermaid
flowchart TB
    subgraph CLIENTS["① 客户端"]
        direction LR
        APP["应用与 SDK<br/>经 OTLP 端点发送 trace"]
        BROWSER["浏览器 UI"]
        AGENT["编码智能体（可选）"]
        APP ~~~ BROWSER ~~~ AGENT
    end
    subgraph LFAPP["② Langfuse 应用容器"]
        direction LR
        WEB["Langfuse Web<br/>langfuse/langfuse:4<br/>端口 3000<br/>UI 与全部 API"]
        GW["AI Gateway（可选）<br/>langfuse/ai-gateway<br/>无状态，不持有数据库凭据"]
        WORKER["Langfuse Worker<br/>langfuse/worker:4<br/>端口 3030<br/>异步处理事件"]
        WEB ~~~ GW ~~~ WORKER
    end
    subgraph STORE["③ 存储组件（同一 VPC 或内网）"]
        direction LR
        PG[("Postgres<br/>事务数据")]
        CH[("ClickHouse<br/>traces、observations、scores")]
        REDIS[("Redis / Valkey<br/>缓存与 BullMQ 队列")]
        BLOB[("S3 / Blob<br/>原始事件与媒体")]
        PG ~~~ CH ~~~ REDIS ~~~ BLOB
    end
    subgraph EXTL["④ 外部 LLM（可选）"]
        direction LR
        PROV["LLM providers<br/>接收 AI Gateway 转发的模型请求"]
        LLM["LLM API<br/>Playground、评估、Topics"]
        PROV ~~~ LLM
    end
    CLIENTS -->|"Web 接收 API 请求<br/>Gateway 接收模型请求"| LFAPP
    LFAPP -->|"Web 与 Worker 读写<br/>Worker 从 Redis 取任务"| STORE
    LFAPP -->|"仅使用相关功能时"| EXTL
```

> 🖼️ 静态图：[PNG](diagrams/11-01-self-hosting-topology.png) ｜ [SVG](diagrams/11-01-self-hosting-topology.svg)



看这张图要注意两点：只有 **Web 容器**需要被用户和 SDK 访问到，其余组件（worker、Postgres、ClickHouse、Redis、Blob）永远不应暴露到公网；AI Gateway 是独立的无状态容器（详见[《10 · AI 网关》](10-gateway-AI网关.md)），它没有数据库凭据，只与 Web 和 LLM provider 通信。图里画的是四组之间的整体流向；具体到组件，Web 与 Worker 都连接全部四个存储组件，Worker 的任务来自 Redis 里的 BullMQ 队列（第 7 节有时序图）。

### 2.1 各组件职责表

| 组件 | 镜像 / 服务 | 职责 | 连接关系 | 最低版本要求（v4） |
| --- | --- | --- | --- | --- |
| Langfuse Web | `langfuse/langfuse` | UI、摄取 API、Public API、SSO | → Postgres / Redis / ClickHouse / Blob / （LLM API） | — |
| Langfuse Worker | `langfuse/worker` | 异步事件处理、评估、background migrations | → Postgres / Redis / ClickHouse / Blob / （LLM API） | — |
| PostgreSQL | 自托管或云托管 | 事务数据 | Web、Worker → Postgres | ≥ 15（推荐 16）；历史版本支持 ≥ 12 |
| ClickHouse | 自托管 / Cloud / BYOC / K8s Operator | traces、observations、scores | Web、Worker → ClickHouse | ≥ 25.12（v3 为 ≥ 24.3） |
| Redis / Valkey | 自托管或云托管 | 缓存 + BullMQ 队列 | Web → Redis；Redis → Worker | Redis ≥ 7（推荐 7.2）；Valkey ≥ 8 |
| S3 / Blob | S3 / GCS / Azure Blob / R2 / SeaweedFS / MinIO | 原始事件、多模态附件、批量导出 | Web、Worker → Blob | 任意 S3 兼容实现 |
| AI Gateway（可选） | `langfuse/ai-gateway` | 转发模型请求并记录为 generation | Gateway → Web；Gateway → providers | Langfuse ≥ v4.75.0，Helm chart > 2.2.0 |

### 2.2 容器镜像与最低资源

镜像发布在 Docker Hub（`langfuse/langfuse`、`langfuse/langfuse-worker`）。部署模板里出现的 `docker.langfuse.com/` 前缀是官方用于统计开源采用量的 registry 入口（由 Reo.dev 提供），标签和 digest 与 Docker Hub 完全一致——离线或不愿走该入口时直接去掉前缀从 Docker Hub 拉取即可。预构建 ARM64（`linux/arm64`）镜像自 v2.58.0 起提供。

生产环境各服务的最低配置（来自官方 Scaling 页面）：

| 服务 | 最低要求 |
| --- | --- |
| Langfuse Web 容器 | 2 CPU、4 GiB 内存 |
| Langfuse Worker 容器 | 2 CPU、4 GiB 内存 |
| PostgreSQL | 2 CPU、4 GiB 内存 |
| Redis / Valkey | 1 CPU、1.5 GiB 内存 |
| ClickHouse | 2 CPU、8 GiB 内存 |
| Blob 存储 | Serverless（S3 或兼容），或自托管 SeaweedFS / MinIO（2 CPU、4 GiB 内存） |

官方建议：至少跑两个 Web 容器保证高可用；任一容器 CPU 超过 50% 就应扩容。两个 Node.js 容器默认堆上限 1.7 GiB，生产上必须用 `NODE_OPTIONS=--max-old-space-size=<内存 MiB>` 对齐容器内存（见 8.4 节）。

## 3. 快速启动：Docker Compose 与 macOS

### 3.1 Docker Compose：本地与单台 VM

Docker Compose 适合本地开发和单台测试 VM，它在同一台机器上运行全部 7 个服务，没有高可用、扩缩容和备份能力。官方规格：

| 项目 | 规格 |
| --- | --- |
| 服务数 | 7：web、worker、AI Gateway、ClickHouse、MinIO、Redis、Postgres |
| 镜像总量 | 约 980 MB（压缩）：web 235 MB、worker 173 MB、AI Gateway 28 MB、ClickHouse 267 MB、MinIO 64 MB、Redis 44 MB、Postgres 167 MB |
| VM 规格 | 至少 4 核、16 GiB 内存、100 GiB 磁盘（例如 AWS t3.xlarge） |
| 宿主机端口 | 3000（web）、9090（MinIO）、3031（AI Gateway） |

部署步骤（本地）：

1. 准备 git、带 openssl 的 POSIX shell、Docker 与 Docker Compose（Mac/Windows 用 Docker Desktop）。
2. 克隆仓库：

```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
```

3. 生成密钥并写入 `.env`（只在文件不存在时写入；每个 `# CHANGEME` 的密钥都随机生成）：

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

`DATABASE_URL` 内含 Postgres 密码；三个 S3 secret key 必须等于 MinIO root 密码。`.env` 里 `=` 两侧不要留空格。如果这台机器以前用默认密钥启动过 Langfuse，旧 volume 里保存着旧密码，需要 `docker compose down -v` 清掉（会删除全部数据）再重来。VM 部署时还要在 `.env` 中设置 `NEXTAUTH_URL=http://<instance-ip>:3000`。

4. 启动并等待就绪：

```bash
docker compose up -d

# 健康检查返回 {"status":"OK","version":"..."} 即就绪，通常 2-3 分钟
ok=; for i in $(seq 1 60); do curl -sf http://localhost:3000/api/public/health && { ok=1; break; }; sleep 5; done
[ -n "$ok" ] || echo "Not ready after 5 minutes, check: docker compose logs langfuse-web"
docker compose ps
```

5. 打开 `http://localhost:3000`。**没有默认登录账号**：Langfuse 不内置管理员账号或密码，在登录页点 Sign up 创建第一个用户，再在 UI 里创建组织和项目（创建组织的人成为该组织 Owner）。想不经过 UI 预建组织 / 项目 / API key / 首个用户，用 headless initialization 的 `LANGFUSE_INIT_*` 环境变量（见 9.5 节）。

> ⚠️ Docker Compose 默认用 MinIO 做 blob 存储，MinIO 在 Docker 网络外不可直接上传，所以默认配置下多模态追踪不工作。解决方法见官方 blob storage 文档的 "MinIO media uploads" 一节：把 `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` 指到宿主机可达地址（本地 `http://localhost:9090`），必要时再给服务器内部访问配 `LANGFUSE_S3_MEDIA_UPLOAD_INTERNAL_ENDPOINT`（Compose 默认内部用 `http://minio:9000`）。

运维要点：

- **日志轮转**：默认 `docker-compose.yml` 继承 Docker daemon 的日志配置，默认 `json-file` driver 不轮转、可能耗尽磁盘；给 daemon 配 `max-size` / `max-file`，改完后要重启 Docker 并重建容器才生效。
- **改端口**：改宿主机侧映射时同步更新 `NEXTAUTH_URL`（必须与浏览器地址一致）、`LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT`（默认 `http://localhost:9090`）和 `LANGFUSE_AI_GATEWAY_PORT`（网关默认 3031）。绑在 `127.0.0.1` 的端口（worker 3030、MinIO console 9091、各数据库）通常不用改。
- **升级**：`docker compose up -d --pull always`；跨大版本按第 13 节的迁移指南执行。
- **扩容**：Compose 不支持水平扩展（需要额外负载均衡），负载超单机就换 Helm / Terraform 部署；单机内一般垂直扩容（更大的 VM）。
- **AI Gateway**：Compose 里服务名为 `langfuse-ai-gateway`（端口 3031），需要比 `v4.75.0` 更新的版本；在 `.env` 追加 `LANGFUSE_AI_GATEWAY_SERVICE_KEY` 与 `LANGFUSE_AI_GATEWAY_JWT_PRIVATE_KEY`（P-256 私钥）并 `docker compose up -d --pull always` 后才会启动，否则 `/ready` 返回 503。远程访问时设置 `LANGFUSE_AI_GATEWAY_PUBLIC_URL` 并在网关前放 TLS 终结的反向代理（网关只提供纯 HTTP）。

### 3.2 macOS 本地运行（Apple `container` runtime）

在 Apple silicon 上可以用 Apple 的 `container` 运行时 + Langfuse Helm chart 本地跑一套（仅用于本地评估；重启运行时或 Mac 可能需要重建集群，数据会丢）。要求：macOS 26+、Apple `container` 1.7.1、kubectl 1.34–1.36、Helm ≥ 3.17；集群用 6 CPU / 16 GiB。核心流程：

```bash
container system start
export KUBECONFIG="$HOME/.kube/langfuse-local"
container cluster create --name langfuse-local --cpus 6 --memory 16g

# 安装 local-path-provisioner、cert-manager、ClickHouse operator，然后：
helm --kube-context langfuse-local upgrade --install langfuse \
  oci://ghcr.io/langfuse/langfuse-k8s/charts/langfuse \
  --version 2.2.3 \
  --namespace langfuse --create-namespace \
  -f "values-local.yaml" --wait --timeout 20m
```

macOS 本地 values（chart 2.2.3 的 examples/macos-local/values.yaml）每个服务一个副本、本地持久存储、无 Ingress 与 AI Gateway。之后分别 port-forward `svc/langfuse-web 3000:3000` 与 `svc/langfuse-s3-all-in-one 8333:8333`（浏览器用 localhost:8333 访问媒体），打开 localhost:3000 注册即可。SDK 侧 `LANGFUSE_BASE_URL=http://localhost:3000`。

## 4. 生产部署：Kubernetes Helm 与云上 Terraform

### 4.1 Kubernetes (Helm)

前置条件：

- Kubernetes ≥ v1.28（ClickHouse Kubernetes Operator 的要求）。
- cert-manager 与 ClickHouse operator，每个集群安装一次：从 chart `v2.0.0` 起，`clickhouse.deploy: true`（默认）会渲染 `ClickHouseCluster` 与 `KeeperCluster` 资源，operator 的 webhook 需要 cert-manager；chart 会预检 ClickHouse CRD，缺失即失败。两套 CRD 都必须在 `helm install` 之前存在。
- 全部数据存储都指向外部服务（`*.deploy: false`）的部署不需要 operator。

安装：

```bash
helm repo add langfuse https://langfuse.github.io/langfuse-k8s
helm repo update
kubectl create namespace langfuse
helm install langfuse langfuse/langfuse -n langfuse
```

chart 假定 release 名为 `langfuse`，换名就要相应改 values 里的 Redis 主机名。部署最长约 5 分钟；web / worker 会在数据库就绪过程中重启几次，属正常。UI 默认经 ClusterIP 暴露，用 `kubectl port-forward svc/langfuse-web -n langfuse <local-port>:<nodeport>` 访问并注册。

默认值配置（`values.yaml` 关键项）：

- 捆绑存储：`clickhouse.deploy: true`（经 operator，生产最小配置 `cluster.replicas: 3` + `keeper.replicas: 3`，`cluster.storage.size: 100Gi`，requests 2 CPU / 8Gi、limits 内存 16Gi）；`redis.deploy: true`（chart v2.0.0 起捆绑 valkey-io/valkey，单 pod，非高可用）；`s3.deploy: true`（SeaweedFS 单 pod，非高可用）。生产建议全部 `*.deploy: false`，指向托管服务——尤其是 blob 存储用 Amazon S3 / GCS / Azure Blob。
- ClickHouse 注意：chart 只部署单 shard（Langfuse 当前不支持多 shard）；`cluster.replicas` 计数包含全部实例（replicas: 1 = 无冗余），生产最少 3，且运行期加副本需人工干预；storage class 需要 `allowVolumeExpansion = true`。

升级 chart：

```bash
helm repo update
helm upgrade langfuse langfuse/langfuse -n langfuse
```

> ⚠️ chart v1 → v2 是大版本迁移：v2 把全部捆绑 Bitnami 子 chart 换成 OSS 实现（ClickHouse 换 operator、Postgres 换 groundhog2k/postgres、缓存换 valkey-io/valkey、对象存储换 SeaweedFS），StatefulSet 身份与 PVC 布局改变，直接 `helm upgrade` 会被 chart 拦截。前置条件是当前 Langfuse ≥ v3.224.1；按官方 v1→v2 例子仓库的两条路径迁移（外部存储原地升级；捆绑存储装旁路 v2 release 拷数据再切流量）。**用捆绑 ClickHouse 的部署必须先完成 chart v1→v2，再升级 Langfuse v4**——v1 chart 无法把捆绑 ClickHouse 升到 v4 要求的版本；外接 ClickHouse 的部署不受影响。chart v2.0.0 默认 `appVersion` 就是 Langfuse v4，想分两步走可先 `langfuse.image.tag` 钉在 v3 镜像。

AI Gateway 在 chart > 2.2.0 中可用：`langfuse.gateway.enabled: true` 并给它独立 Ingress host；chart 会部署独立 Deployment / Service（端口 8080）/ Ingress / 可选 HPA / PDB，在 web 上设置 `LANGFUSE_AI_GATEWAY_DEPLOYED=true`，并把 service key 与 JWT 私钥生成进 `<release>-app` Secret。Ingress 需要放宽流式超时与请求体（streams 最长 600 s、静默 120 s、请求体上限 16 MiB）：

```yaml
langfuse:
  gateway:
    enabled: true
    ingress:
      enabled: true
      className: nginx
      hosts:
        - gateway.langfuse.example.com
      tls:
        enabled: true
        secretName: langfuse-gateway-tls
      annotations:
        nginx.ingress.kubernetes.io/proxy-read-timeout: "620"
        nginx.ingress.kubernetes.io/proxy-send-timeout: "620"
        nginx.ingress.kubernetes.io/proxy-buffering: "off"
        nginx.ingress.kubernetes.io/proxy-request-buffering: "off"
        nginx.ingress.kubernetes.io/proxy-body-size: "17m"
```

自管网关密钥时创建 Secret 并用 `langfuse.gateway.serviceKey.secretKeyRef` / `langfuse.gateway.jwt.privateKey.secretKeyRef` 引用（Argo CD 等 GitOps 工具无法读已有 Secret，必须显式引用）。生产流量把 `langfuse.gateway.hpa.minReplicas` / `maxReplicas` 调大（默认 1 / 2）。网关更多配置见[《10 · AI 网关》](10-gateway-AI网关.md)。

### 4.2 云上 Terraform（简述）

官方维护三个 Terraform 模块，一键拉起应用容器 + 数据存储（可选用现有云资源）：

- AWS：`langfuse/langfuse-terraform-aws`（默认用 Aurora PostgreSQL）
- Azure：`langfuse/langfuse-terraform-azure`
- GCP：`langfuse/langfuse-terraform-gcp`

模块开关示例：`enable_ai_gateway = true` 部署网关（AWS/GCP/Azure 模块都支持，需配置 `gateway_domain` 与 TLS 证书变量）；`enable_code_based_eval_executors = true` 在 VPC 内无外网出口地创建 code evaluator 的两个 Lambda runner。AWS 模块默认还会禁用 ClickHouse 无用的系统日志表（见 8.6 节）。

## 5. 基础设施选型与要求

### 5.1 组件支持等级

各组件都有"官方支持"与"社区支持"之分；官方选项由 Langfuse 团队维护测试，社区选项 best-effort：

| 组件 | 官方支持 | 社区支持 |
| --- | --- | --- |
| Blob 存储 | Amazon S3、Google Cloud Storage（原生集成）、Azure Blob Storage、Cloudflare R2、SeaweedFS、MinIO / AIStor | OCI Object Storage、Tigris、其它 S3 兼容实现 |
| Redis / Valkey | Redis ≥ 7、Valkey ≥ 8（自托管或托管：ElastiCache、Azure Managed Redis、Memorystore） | Dragonfly、KeyDB、Garnet 等 |
| ClickHouse | ClickHouse Cloud、ClickHouse BYOC、ClickHouse Kubernetes Operator | Helm chart 捆绑 ClickHouse、单容器 Docker（仅开发）、其它托管 ClickHouse |
| PostgreSQL | PostgreSQL ≥ 12、ClickHouse Managed Postgres、Amazon Aurora PostgreSQL | AlloyDB、YugabyteDB 等 |

> 💡 GCS 推荐用原生集成（`LANGFUSE_USE_GOOGLE_CLOUD_STORAGE=true`）；S3 互操作模式（HMAC key）有已知限制（DeleteObject 可能报错）。Azure Blob 用专属开关 `LANGFUSE_USE_AZURE_BLOB=true`。

### 5.2 各数据存储的配置要点

**Postgres**：存事务数据；用所选数据库的 `public` schema；`DATABASE_URL` 指向它，迁移可用 `DIRECT_URL` 单独配用户（大库迁移给长超时）。迁移用户必须有建表权限，云库常需预建 shadow database 并配 `SHADOW_DATABASE_URL`。**必须 UTC**：`SHOW timezone;` 应回 `UTC`，非 UTC 时区不受支持、会导致查询结果错误或为空。

**ClickHouse**：存 traces / observations / scores。关键环境变量：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `CLICKHOUSE_URL` | 必填 | HTTP 接口，格式 `http(s)://<host>:(8123/8443)` |
| `CLICKHOUSE_MIGRATION_URL` | 必填 | 迁移走 TCP 协议，格式 `clickhouse://<host>:(9000/9440)` |
| `CLICKHOUSE_MIGRATION_SSL` | `false` | 迁移连接用 SSL（ClickHouse Cloud 必须为 `true`） |
| `CLICKHOUSE_USER` / `CLICKHOUSE_PASSWORD` | — | 默认 `password` 认证模式下必填 |
| `CLICKHOUSE_AUTH_MODE` | `password` | 设为 `jwt` 可用 ClickHouse Cloud 访问令牌认证（配 `CLICKHOUSE_JWT_TOKEN_FILE` 等三选一） |
| `CLICKHOUSE_DB` | `default` | 数据库名 |
| `CLICKHOUSE_CLUSTER_ENABLED` | `true` | 是否 `ON CLUSTER` 执行命令；单容器部署设 `false` |
| `LANGFUSE_AUTO_CLICKHOUSE_MIGRATION_DISABLED` | `false` | 关闭启动时自动迁移 |
| `CLICKHOUSE_READ_ONLY_URL` | — | 可选只读端点，把 UI 与 Public API 读查询路由到独立 compute group（ClickHouse Cloud / BYOC 的 compute-compute separation 场景） |

ClickHouse 用户需要 DDL + 读写 + system 表等一整套授权（文档列出了完整 `GRANT` 清单，包括 `ALTER UPDATE / ALTER DELETE`、`DROP VIEW`、`system.parts` / `system.mutations` / `system.tables` / `system.processes` / `system.query_log*` 列级 SELECT、集群部署额外的 `READ ON REMOTE` 与 `CLUSTER ON *.*`）。**授权不全时迁移失败并留下 dirty 版本**，恢复方法见 14 节。**必须 UTC**：`SELECT timezone()` 应回 `UTC`。

**Redis / Valkey**：既是缓存又是队列，必须 `maxmemory-policy=noeviction`（否则队列任务会被逐出）。连接方式二选一：`REDIS_CONNECTION_STRING`（`redis[s]://[[username][:password]@][host][:port][/db-number]`）或 `REDIS_HOST` + `REDIS_PORT` + `REDIS_AUTH`。高可用三选一：cluster 模式（`REDIS_CLUSTER_ENABLED=true` + `REDIS_CLUSTER_NODES`，推荐 3 主 3 从）、Sentinel 模式（`REDIS_SENTINEL_ENABLED=true` + `REDIS_SENTINEL_NODES` + `REDIS_SENTINEL_MASTER_NAME`）、托管服务自带 HA。TLS 用 `REDIS_TLS_ENABLED`（可选 `REDIS_TLS_CA_PATH` 等细粒度项）。Redis ACL 要求用户拥有库内全部 key 与命令（`on ~* +@all`）。容量经验值：每 ~100000 事件/分钟约 1 GiB 内存。

**S3 / Blob**：必填项只有 event 上传桶（`LANGFUSE_S3_EVENT_UPLOAD_BUCKET` 及 region / endpoint / access key / `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE`——SeaweedFS 与 MinIO 必须 `true`）；media 与 batch export 桶是可选功能，启用才需要（`LANGFUSE_S3_BATCH_EXPORT_ENABLED=true` 开启批量导出）。AWS 上推荐给容器 IAM 角色而非静态 key，策略只需 `s3:PutObject`、`s3:ListBucket`、`s3:GetObject`；启用数据保留 / 删除功能需追加 `s3:DeleteObject`。

**LLM API（可选）**：支持的提供方为 OpenAI、Azure OpenAI、Anthropic、Google Vertex、Amazon Bedrock；任何暴露 OpenAI 兼容端点的网关都能用。Web 用它做 Playground 校验与请求，Worker 用它执行后台评估与 Topics。

### 5.3 备份策略

三个存储各有各的备份方法：

| 存储 | 生产推荐 | 自托管要点 |
| --- | --- | --- |
| ClickHouse | ClickHouse Cloud / BYOC：自动备份（连续增量、PITR、跨区复制），无需操作 | K8s：给每个副本的 PVC 打 VolumeSnapshot（**ZooKeeper/Keeper 卷也要打**）、或 Velero 定时备份、或原生 `BACKUP DATABASE default TO S3(...)`；Docker：停容器后 tar 数据卷 |
| Postgres | 用托管数据库（自带备份） | `pg_dump` CronJob 定时导出并上传 S3；或 PVC snapshot |
| Blob | 云托管桶用云厂商原生冗余 | 自托管 SeaweedFS / MinIO 用 S3 客户端同步（`mc mirror` / `mc replicate add`）到外部存储，或给 PVC 打快照 |

> ⚠️ 升级到 v4 这类大版本前，务必对 Postgres 与 ClickHouse 各做一次即时备份（见 13.3 节）。另外开启事件桶加密（EE）后，必须额外备份 Postgres 的 `encryption_keys` 表且不可更换 `ENCRYPTION_KEY`，否则加密对象无法解密。

### 5.4 桶生命周期策略

Langfuse 每次摄取都会把原始事件写进 event 桶，积累很快。官方建议配置桶生命周期（expiration）规则自动删除旧对象，过期天数按重试与回放需要设定（Langfuse Cloud 用 30 天）。这个保留窗口要覆盖重试失败任务、回放 / 灾难恢复的需要。注意：

- **media 桶不要配生命周期删除**——删掉的媒体会让 trace 引用断裂，且同文件再上传会因 Postgres 里按哈希记录的上传状态而失败；媒体用 Langfuse 的数据保留功能（EE）管理。
- Langfuse 在 ClickHouse 的 `blob_storage_file_log` 表记录上传的事件文件；配了桶生命周期后，给它设匹配的 TTL 保持表很小：`ALTER TABLE blob_storage_file_log MODIFY TTL created_at + INTERVAL <DAYS> DAY DELETE;`
- Topics 功能会在 event 桶 `events-dispatch/trace-transcript/` 下暂存临时 trace 转写文件（含 trace 内容；删除 trace / 项目**不会**删掉它们）。给该路径加 3 天过期规则，或在 worker 上设 `LANGFUSE_EVENTS_DISPATCH_TRANSCRIPT_CLEANER_ENABLED=true`（要求 list + delete 权限）。

## 6. 关键配置

### 6.1 必填环境变量

以下变量需要提供给 **web 与 worker 两个容器**（官方 configuration 页面）：

| 变量 | 必填 / 默认 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 必填 | Postgres 连接串；也可拆成 `DATABASE_HOST` / `DATABASE_USERNAME` / `DATABASE_PASSWORD` / `DATABASE_NAME` / `DATABASE_ARGS` |
| `DIRECT_URL` | 默认同 `DATABASE_URL` | 迁移专用连接串（用不同迁移用户或在 `DATABASE_URL` 上挂连接池时使用） |
| `CLICKHOUSE_URL` / `CLICKHOUSE_MIGRATION_URL` | 必填 | 见 5.2 节 |
| `CLICKHOUSE_USER` / `CLICKHOUSE_PASSWORD` | password 模式必填 | ClickHouse 凭据 |
| `REDIS_CONNECTION_STRING`（或 `REDIS_HOST` 等） | 必填 | Redis 连接串或主机 / 端口 / 密码 |
| `NEXTAUTH_URL` | 必填 | 对外访问 URL（如 `https://yourdomain.com`），用于认证回调、邮件 / Slack 中的链接；web 与 worker 都要保持可解析 |
| `NEXTAUTH_SECRET` | 必填 | 校验登录会话 cookie；`openssl rand -base64 32` 生成（≥ 256 位熵） |
| `SALT` | 必填 | 给 API key 哈希加盐；web 与 worker 必须一致 |
| `ENCRYPTION_KEY` | 必填 | 加密敏感数据；256 位、64 位十六进制字符串，`openssl rand -hex 32` 生成 |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | 必填 | 原始事件上传桶名 |

其它常用项：`PORT`（web `3000` / worker `3030`）、`HOSTNAME`（某些环境如 Google Cloud Run 需设 `0.0.0.0`）、`LANGFUSE_LOG_LEVEL`（`info`，可选 `trace/debug/warn/error/fatal`）、`LANGFUSE_LOG_FORMAT`（`text` / `json`）、`LANGFUSE_AUTO_POSTGRES_MIGRATION_DISABLED`（默认 `false`，不建议改）、`NODE_OPTIONS`。批量导出需 `LANGFUSE_S3_BATCH_EXPORT_ENABLED=true` 加对应桶变量；多模态需 media 桶变量。完整清单以官方 configuration 页面为准。

### 6.2 加密

三层加密模型：

1. **传输中（HTTPS）**：Langfuse 自身不终结 TLS，两种做法——负载均衡终结（如 AWS ALB，证书管理简单，但 LB 到容器之间是明文内网流量）或 service mesh sidecar（Istio / Linkerd，端到端 mTLS，复杂度高）。之后可设 `LANGFUSE_CSP_ENFORCE_HTTPS=true` 让浏览器只允许 HTTPS。
2. **静态（数据库层）**：Postgres、ClickHouse、Redis、S3 都建议开云厂商的静态加密（Langfuse Cloud 全库 AES-256）。ClickHouse 还支持磁盘级加密（AES_128_CTR，`config.d` 配 `encrypted` disk + `key_hex from_env`）；用 blob storage 做磁盘时默认享受云厂商 AES-256。
3. **应用层**：见下表。

| 数据 | 保护方式 |
| --- | --- |
| API key | 用 `SALT` 哈希（原文不落库；Redis 缓存里也只存哈希） |
| Langfuse Console JWT | 用 `NEXTAUTH_SECRET` 加密 |
| LLM API 凭据、集成凭据（PostHog 等） | 用 `ENCRYPTION_KEY` 加密 |
| 事件上传桶对象（可选，EE） | Langfuse 在上传前用 `ENCRYPTION_KEY` 包裹的数据密钥加密 |

**事件上传桶加密（EE）**：设 `LANGFUSE_S3_EVENT_UPLOAD_ENCRYPTION_ENABLED=true` 后，写入 event 桶的每个对象先经 zstd 压缩再用 AES-256-GCM 加密（对象以 `LFE1` 开头），存储服务只看得到密文；缺 license key 或 `ENCRYPTION_KEY` 时 Langfuse 拒绝启动而不是写明文。配套 `LANGFUSE_S3_EVENT_UPLOAD_ENCRYPTION_REJECT_PLAINTEXT=true` 可拒绝读取未加密对象。数据密钥包裹后存在 Postgres `encryption_keys` 表——**不要更换 `ENCRYPTION_KEY`，并备份该表**。开启后给桶配生命周期规则时必须覆盖 `otel/` 与 `evals/` 路径（Langfuse 不会自行删除它们）。

### 6.3 缓存

Langfuse 内置两类 Redis 缓存（v3.81.0 起可配，默认开启）：API key 缓存（省掉每次请求的数据库查询，未授权请求可被极低成本拒绝；原文永不进 Redis）与 prompt 缓存（读穿透缓存，配合 SDK 客户端缓存让热 prompt 不打数据库）。缓存失效自动处理：key 删除 / 停用 / 权限变化、prompt 更新 / 删除 / 新版本发布时失效。

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `LANGFUSE_CACHE_API_KEY_ENABLED` | `true` | API key 缓存开关 |
| `LANGFUSE_CACHE_API_KEY_TTL_SECONDS` | `300` | key 缓存 TTL（秒） |
| `LANGFUSE_CACHE_PROMPT_ENABLED` | `true` | prompt 缓存开关 |
| `LANGFUSE_CACHE_PROMPT_TTL_SECONDS` | `300` | prompt 缓存 TTL（秒） |

### 6.4 健康与就绪端点

| 容器 | 端点 | 用途 |
| --- | --- | --- |
| langfuse-web | `GET /api/public/health` | 默认只检查 API 是否在运行（不校验数据库）；加 `?failIfDatabaseUnavailable=true` 才把数据库连通性算进去 |
| langfuse-web | `GET /api/public/ready` | 收到 SIGTERM/SIGINT 后返回 `500`，用于优雅下线摘流量 |
| langfuse-worker | `GET /api/health` | worker 健康状态 + 数据库连通（`503` 表示故障） |

worker 还有两个可选探针参数，建议长期保留（在未启用对应功能部署上恒通过）：

- `?failIfQueueConsumptionStuck=true`：worker 超过 `LANGFUSE_QUEUE_CONSUMPTION_STUCK_THRESHOLD_MINUTES`（默认 `60` 分钟）没有任何队列任务被取走或完成时返回 `503`——用于发现 Redis 事故（`FLUSHALL`、key 逐出、failover）后"活着但不再消费"的僵死 worker。
- `?failIfEventPropagationStuck=true`：v3→v4 `dual` 写入模式下，事件传播任务超过 `LANGFUSE_EVENT_PROPAGATION_STUCK_THRESHOLD_MINUTES`（默认 `15` 分钟）无进展时返回 `503`；K8s liveness 探针用它时 `initialDelaySeconds` 至少给 `60`（心跳按分钟级 cron 刷新）。

容器内健康检查注意：Langfuse 镜像**不含 curl**，Compose healthcheck / ECS healthCheck 里用镜像自带的 `wget`，并探 `127.0.0.1` 而不是 `localhost`：

```yaml
services:
  langfuse-web:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://127.0.0.1:3000/api/public/health"]
  langfuse-worker:
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://127.0.0.1:3030/api/health"]
```

## 7. 数据摄取链路与异步处理

### 7.1 链路

自托管与 Cloud 相同的摄取设计：**先落对象存储，再异步入库**。

**图 11-2：摄取链路**

```mermaid
sequenceDiagram
    autonumber
    participant SDK as 应用与SDK
    participant Web as Langfuse Web
    participant S3 as S3与Blob
    participant Redis as Redis与Valkey
    participant Worker as Langfuse Worker
    participant CH as ClickHouse

    SDK->>Web: OTLP 批量 span（Bearer secret key）
    Web->>Web: 校验 API key（Redis 缓存 未命中才查 Postgres）
    Web->>S3: 原始事件写入 json 对象
    Web->>Redis: 事件引用入 BullMQ 队列
    Web-->>SDK: 207 多状态响应
    Redis-->>Worker: worker 消费队列
    Worker->>S3: 读取原始事件
    Worker->>CH: 解析并写入 observations 与 scores
    Note over SDK,CH: 事件先落 S3 再处理 数据库短暂不可用不丢数据
```

> 🖼️ 静态图：[PNG](diagrams/11-02-ingestion-pipeline.png) ｜ [SVG](diagrams/11-02-ingestion-pipeline.svg)



这个设计的两个直接收益：请求尖峰不会直接压垮数据库（web 只做落盘 + 入队，立即返回）；任何已在 S3 的事件都不会因为数据库短暂不可用而丢失（worker 之后会重新处理）。API key 缓存在 Redis 内存里，数据库不用挨个请求查询。

v4 注意：SDK 请求 OTLP 端点 `POST /api/public/otel/v1/traces`；带 `x-langfuse-ingestion-version: 4` 请求头（Python SDK ≥ 4.7.0 / JS SDK ≥ 5.4.0 自动携带）的数据实时可见，不带头的数据在 v4 上最多延迟约 15 分钟。`events_only` 模式（v4 默认）会拒绝旧版批量摄取端点的 trace / observation 事件。

### 7.2 事件"发出去但没出现"怎么查

事件异步处理，UI 里晚几秒到几十秒出现属正常。几分钟仍不见，按管道顺序排查：

1. **Web 容器日志**：摄取时间点附近有无报错——有错说明事件格式不对，或 Redis / S3 不可用（此时你的应用端也应看到非 `207` 状态码）。
2. **S3 / Blob 桶**：事件应出现在形如 `/<projectId>/<type>/<eventId>/<randomId>.json` 的路径；web 收了但 S3 没有，就是 S3 配置问题。
3. **Worker 容器日志**：摄取后 0–60 秒内有无报错；完全没有任何事件被处理通常是 Redis 或 S3 配置问题。
4. **ClickHouse**：按 `projectId` + `eventId` 在 `traces`、`observations`、`scores` 表里找；worker 说处理了但表里没有（或表里有但 API 不返回），到 GitHub 开 issue。

### 7.3 队列管理（BullMQ Admin API）

Langfuse 用 BullMQ 管理后台任务队列。自托管实例可以用内置 admin 端点查看队列深度、重放失败事件、清理卡死任务（官方注明该 API 仅供实例管理员运维使用，随时可能变化，不要围绕它开发业务逻辑）。

```bash
# 1) 配置管理密钥
ADMIN_API_KEY=your-admin-api-key

# 2) 查看全部队列的任务计数
curl -X GET "https://your-langfuse-instance.com/api/admin/bullmq" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"action": "retry", "queueNames": [ "ingestion-queue" ]}'

# 3) 重放失败任务
curl -X POST "https://your-langfuse-instance.com/api/admin/bullmq" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "retry", "queueNames": ["ingestion-queue", "evaluation-queue"]}'

# 4) 删除特定状态的卡死任务
curl -X POST "https://your-langfuse-instance.com/api/admin/bullmq" \
  -H "Authorization: Bearer $ADMIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action": "remove", "queueNames": ["ingestion-queue"], "bullStatus": "failed"}'
```

`bullStatus` 可选值：`completed`、`failed`、`active`、`delayed`、`prioritized`、`paused`、`wait`。`ADMIN_API_KEY` 同样守护 Instance Management API，按 root 凭据对待（≥ 32 字节高熵值、不暴露公网，见 9.4 节）。

## 8. 扩缩容

### 8.1 何时扩、看什么指标

- **web / worker**：官方建议按 CPU 扩容——2 CPU 容器负载持续超过 50% 即应加实例；web 至少 2 个实例保高可用。
- **worker 队列深度**：worker 通过 StatsD 发布带标签的队列指标，`langfuse.queue.ingestion.depth`（标签 `type:waiting`）是官方推荐的主扩容指标。设 `ENABLE_AWS_CLOUDWATCH_METRIC_PUBLISHING=true` 可发布到 AWS CloudWatch（3.170.0 起标签扁平化进指标名，如 `langfuse.queue.ingestion.depth.type_waiting`；3.169.0 之前用旧指标 `langfuse.queue.ingestion.length`）。
- **摄取与 UI 分离**：摄取负载高导致 UI 变慢时，复制一份相同的 web 部署，把 `/api/public/ingestion*`、`/api/public/media*`、`/api/public/otel*` 路由到新部署，其余流量走原部署。

### 8.2 负载均衡与多实例

Langfuse 应用本身完全无状态、只依赖共享数据库，可以任意多实例挂在负载均衡后（确认数据库连接数上限够用）。两个经典坑：

- **keep-alive 配置**：间歇性 502 / 504 几乎都是 LB 与后端 keep-alive 不匹配——服务先于 LB 关闭连接，LB 复用了已死连接。把 web 容器的 `KEEP_ALIVE_TIMEOUT` 配得比 LB 空闲超时至少高 5 秒（例如 AWS ALB 默认 60 秒空闲超时，则至少 65 秒）。
- **网关流式超时**：AI Gateway 的流式响应可长达 600 秒，中间代理 / LB 的读 / 发送超时和空闲超时都要高于 120 秒（`620` 覆盖全部），并关闭缓冲（见 4.1 节 Ingress 注解）。

### 8.3 Redis 扩容与队列分片

Redis 引擎 CPU 持续 > 90% 时：换 ≥ 4 CPU 实例（让网络与后台任务有独立 CPU）；开启 Redis Cluster。仍不够用再启用队列分片（高级特性）：

```bash
LANGFUSE_INGESTION_QUEUE_SHARD_COUNT=<N>      # 建议 Redis shard 数的 2-3 倍
LANGFUSE_TRACE_UPSERT_QUEUE_SHARD_COUNT=<N>
# 每个 shard 各自占用一份并发，相应调大：
LANGFUSE_INGESTION_QUEUE_PROCESSING_CONCURRENCY=<...>
LANGFUSE_TRACE_UPSERT_WORKER_CONCURRENCY=<...>
```

官方默认目标并发是每 worker 20，例如 10 个队列 shard 时每项设 2。**一旦分片就不要再减少 shard 数**。

### 8.4 Node.js 内存

容器 Node.js 默认堆上限约 1.7 GiB，可能低于容器实际内存。web 与 worker 都要设：

```bash
NODE_OPTIONS=--max-old-space-size=4096   # 单位 MiB，等于或略高于容器内存限制
```

设成等于 / 略高于容器内存限制，让编排器在超限时优雅杀死 pod，而不是应用自己 `JavaScript heap out of memory` 崩溃。

### 8.5 S3 客户端调优

高吞吐下 S3 SDK socket 池耗尽会报 `@smithy/node-http-handler:WARN - socket usage at capacity=...`（常伴随 web 容器内存上涨）。调大并发写：

```bash
LANGFUSE_S3_CONCURRENT_WRITES=150   # 默认 50，逐步上调观察内存
LANGFUSE_S3_CONCURRENT_READS=50     # 默认 50
LANGFUSE_S3_SOCKET_IDLE_TIMEOUT_MS=2000  # 默认 2000；必须明显低于存储厂商的空闲连接超时
```

`LANGFUSE_S3_SOCKET_IDLE_TIMEOUT_MS` 要低于厂商空闲连接超时（AWS S3 默认值即可；Hetzner 15 秒关空闲连接之类的短窗口厂商要调低），否则请求发到已被服务端关闭的 socket 上报 `ECONNRESET`。

### 8.6 ClickHouse 调优与磁盘治理

- **垂直优先**：ClickHouse 为读多分析场景设计，纵向加内存是最直接的提速手段；大部署建议 ≥ 16 GiB。查询命中资源限制时 UI 弹 "Query hit a resource limit"，日志出现 `errorType`（`MEMORY_LIMIT` / `OVERCOMMIT` / `RESULT_SIZE` / `TIMEOUT`）；设 `LANGFUSE_SHOW_DETAILED_CLICKHOUSE_ERRORS=true` 可在 UI 直接看到错误类型。小查询也失败说明 ClickHouse 配置不足；只有宽时间范围失败就加时间过滤（数据按 projectId + 时间索引）。
- **读写分离**：ClickHouse Cloud / BYOC 上设 `CLICKHOUSE_READ_ONLY_URL` 把 UI 与 Public API 读路由到独立 compute group，与分析 / 写入负载隔离。
- **OTel 项目跳过 FINAL**：全部项目都走 OTel 端点时设 `LANGFUSE_API_CLICKHOUSE_DISABLE_OBSERVATIONS_FINAL=true` 全局去掉 `FINAL`；混合部署用 `LANGFUSE_SKIP_FINAL_FOR_OTEL_PROJECTS=true` 按项目自动判断（Redis 标记 + 24 小时 TTL）。有项目还在旧摄取路径时不要开全局开关。
- **删除 / 保留任务超时**：保留任务或项目 / trace 删除超时，调大 `LANGFUSE_CLICKHOUSE_DELETION_TIMEOUT_MS`（默认 `600000`，即 10 分钟）。ClickHouse ≥ 25.7 可改用轻量删除/更新：`CLICKHOUSE_LIGHTWEIGHT_DELETE_MODE=lightweight_update`（默认 `alter_update`）与 `CLICKHOUSE_USE_LIGHTWEIGHT_UPDATE=true`（需先在 ClickHouse 侧给用户开 `enable_lightweight_update`，如 `CREATE SETTINGS PROFILE langfuse_lightweight_update SETTINGS enable_lightweight_update = 1 TO 'user';`）。
- **磁盘治理（最重要）**：ClickHouse 自带系统日志表（`trace_log`、`text_log`、`opentelemetry_span_log`、`asynchronous_metric_log`、`metric_log`、`latency_log`）默认无 TTL 且查询分析器持续写入，经常是磁盘占用大头——Langfuse 根本不读它们。两种处理：在 `/etc/clickhouse-server/config.d/` 挂载配置直接 `remove="1"`（AWS Terraform 模块的默认做法；Helm chart v2.x 经 `clickhouse.cluster.settings` 下发），或给它们挂激进 TTL 并关闭查询分析器。**保留 `query_log`、`part_log`、`error_log`**（调试有用且很小）。排查大表：

```sql
SELECT table, formatReadableSize(size) as size, rows FROM (
    SELECT table, database, sum(bytes) AS size, sum(rows) AS rows
    FROM system.parts
    WHERE active
    GROUP BY table, database
    ORDER BY size DESC
)
```

- 应用数据层面：最优手段是数据保留策略（EE，见 10.2 节）；没这功能可用 ClickHouse TTL 删 `traces`、`observations`、`scores`、`event_log` 老数据。OSS 自托管 ClickHouse 单 shard 有容量上限时，考虑迁移到 ClickHouse Cloud / BYOC（存算分离，扩容不再动 PVC）。
- **NOT_ENOUGH_SPACE**：K8s 上给 ClickHouse PVC 扩容（storage class 需 `allowVolumeExpansion: true`），扩完重启 StatefulSet 生效；平时对磁盘用量做 80% 告警。

## 9. 安全加固

官方默认配置经过渗透测试（与 Cloud 同构），以下是生产自托管应额外打开的开关（hardening 页面）。

### 9.1 控制谁能注册 / 登录

默认任何能访问 web 容器的人都能邮箱注册。按需选择：

| 变量 | 作用 |
| --- | --- |
| `AUTH_DISABLE_SIGNUP=true` | 关闭开放注册（连带阻止"有邀请但还没账号"的用户自行注册）；配合 headless initialization 或站内邀请 |
| `AUTH_DOMAINS_WITH_SSO_ENFORCEMENT=acme.com,corp.example` | 指定域名只能 SSO 登录（邮箱密码登录与密码重置 OTP 路径都被拒绝） |
| `AUTH_EMAIL_VERIFICATION_REQUIRED=true` | 邮箱密码注册前必须 OTP 验证邮箱（需先配置事务邮件） |
| `AUTH_SESSION_MAX_AGE=<分钟>` | 会话（JWT）有效期，必须大于 5 分钟（前端每 5 分钟刷新会话）。文档两处默认值不一致：hardening 页写 `20160`（14 天），SSO 页写 `43200`（30 天），以你实际版本行为为准 |
| `AUTH_DISABLE_USERNAME_PASSWORD=true` | 全员 SSO 时彻底关闭邮箱密码认证 |

SSO 提供方配置（Google / GitHub / Azure AD / Okta / Auth0 / Keycloak / Cognito / Authentik / JumpCloud / OneLogin / WorkOS / GitLab / 自定义 OIDC 等，环境变量形如 `AUTH_<PROVIDER>_CLIENT_ID` / `AUTH_<PROVIDER>_CLIENT_SECRET` / `AUTH_<PROVIDER>_ISSUER`，回调路径 `/api/auth/callback/<provider>`）：务必设置精确的 `AUTH_<PROVIDER>_ISSUER`（启动时校验，token 按其验证）；`AUTH_<PROVIDER>_ALLOW_ACCOUNT_LINKING=true` 可合并同邮箱账号，但仅在 IdP 保证邮箱已验证时开启。IdP 发起的 SSO 入口：`https://<YOUR_LANGFUSE_URL>/auth/sso-initiate?provider=<PROVIDER>`。

### 9.2 出站 URL 白名单（SSRF 防护）

LLM connection、webhook、blob storage 集成、外部媒体存储这四类"用户可配置 URL"默认做私网 IP 校验（拒绝私网 / 环回 / link-local / NAT64 等保留段，拒绝带凭据的 URL，保存时与每次请求 / 重定向都复检 DNS rebinding）。自托管允许放行内部服务——每类一组变量，逗号分隔，配在 web 与 worker 两端：

| 用途 | 变量 |
| --- | --- |
| LLM 连接 | `LANGFUSE_LLM_CONNECTION_WHITELISTED_HOST` / `_WHITELISTED_IPS` / `_WHITELISTED_IP_SEGMENTS` / `_ALLOWED_HOSTS` |
| Webhook | `LANGFUSE_WEBHOOK_WHITELISTED_HOST` / `_WHITELISTED_IPS` / `_WHITELISTED_IP_SEGMENTS` / `_ALLOWED_HOSTS` |
| Blob 存储集成 | `LANGFUSE_BLOB_STORAGE_ENDPOINT_WHITELISTED_HOST` / `_WHITELISTED_IPS` / `_WHITELISTED_IP_SEGMENTS` / `_ALLOWED_HOSTS` |
| 外部媒体存储 | `LANGFUSE_EXTERNAL_MEDIA_STORAGE_ENDPOINT_WHITELISTED_HOST` / `_WHITELISTED_IPS` / `_WHITELISTED_IP_SEGMENTS` / `_ALLOWED_HOSTS` |

`*_ALLOWED_HOSTS` 设为非空即切换为正向白名单（只允许列出的主机，其余连公网也拒）。还可以用 `LANGFUSE_OUTBOUND_BLOCKED_IP_SEGMENTS` 追加封锁网段。注意：没有任何"全局关闭校验"的开关；列进白名单的主机将豁免私网与 DNS rebinding 检查，只给可信内部端点用。webhook 额外限制只能走 80 / 443 端口，跨域重定向时丢弃敏感头（`Authorization`、`Cookie`、`Proxy-Authorization`、`x-langfuse-signature`）。出站 LLM 请求可经正向代理：`HTTPS_PROXY` + `NO_PROXY`（网关不走该代理）。

### 9.3 网络暴露

只有 web 容器需要对用户 / SDK / 应用可达（经 LB / Ingress，TLS 在 LB 终结）；高安全环境可以把 web 藏在 VPN / 内部 LB / 零信任代理后面，或给 SDK 摄取流量做 VPC peering。**Worker、Postgres、ClickHouse、Redis、blob 存储永远不要暴露公网。**

### 9.4 Admin API

`ADMIN_API_KEY`（守护 BullMQ 管理端点与 Instance Management API）：≥ 32 字节高熵随机值；当 root 凭据管理（限定少数运维、人员变动即轮换、不给浏览器或低权限服务）；管理端点不暴露公网（内网 LB 或反代限制）。

### 9.5 首用户与内网化

- 没有默认登录：Sign up 建首用户，或用 `LANGFUSE_INIT_*` 环境变量在启动时自动创建组织 / 项目 / API key / 首用户——`LANGFUSE_INIT_ORG_ID`、`LANGFUSE_INIT_ORG_NAME`、`LANGFUSE_INIT_PROJECT_ID`、`LANGFUSE_INIT_PROJECT_NAME`、`LANGFUSE_INIT_PROJECT_RETENTION`（保留天数）、`LANGFUSE_INIT_PROJECT_PUBLIC_KEY`（`pk-lf-` 前缀）、`LANGFUSE_INIT_PROJECT_SECRET_KEY`（`sk-lf-` 前缀）、`LANGFUSE_INIT_USER_EMAIL`、`LANGFUSE_INIT_USER_PASSWORD`；资源有依赖关系（建项目 / 用户必须先有组织）。Docker Compose 里值不要套双引号。
- 收紧后续访问：`AUTH_DISABLE_SIGNUP=true` + `LANGFUSE_ALLOWED_ORGANIZATION_CREATORS`（限制谁能建组织，EE）+ `LANGFUSE_DEFAULT_ORG_ID` / `LANGFUSE_DEFAULT_ORG_ROLE`（新用户自动加入指定组织）。

### 9.6 遥测与离线运行

Langfuse **不需要互联网**也能运行。自托管默认上报匿名化的部署遥测（不含任何 trace / prompt / observation / score 内容，只有聚合计数），Web 容器经 PostHog Cloud（`eu.posthog.com`，至多每 12 小时一条）发送；另有 `langfuse.com` 的版本更新检查（不可配置，失败会静默降级）。OSS 用 `TELEMETRY_ENABLED=false` 关闭；**Enterprise 实例的遥测用于许可合规，不可关闭；Government 实例永不发送**。浏览器侧还会访问 `img.shields.io`（侧边栏星标）、`langfuse.com`（注册后的 newsletter 步骤，`>=v4.61.0` 可用 `LANGFUSE_DISABLE_SIGNUP_ONBOARDING=true` 跳过）与 `static.langfuse.com`（空状态引导视频）。镜像经 `docker.langfuse.com`（Reo.dev 统计入口）拉取时只记录 pull 事件；气隙环境直接换 Docker Hub 地址。

### 9.7 FIPS 模式与加固镜像（Government）

政府版（`LANGFUSE_REQUIRE_FIPS=true`，需 Government license key）：密码学运行在 FIPS 140-3 认证模块上，不满足条件拒绝启动；配置了需要 MD5 的存储选项（如 `LANGFUSE_S3_DELETE_OBJECTS_CHECKSUM_ALGORITHM=MD5`、原生 OCI 集成）无法启用。自 v4.55.0 起 web / worker 镜像可构建于 Iron Bank 加固 Red Hat UBI 9（Node.js 24、UID `1001` 非 root、无包管理器 / curl / Python，容器内健康检查用 `wget`；`linux/amd64` 与 `linux/arm64` 双架构）。

## 10. 数据脱敏与数据保留

### 10.1 服务端摄取脱敏（EE）

两种互补的脱敏方式：客户端脱敏（SDK 内置，数据出应用前就抹掉，见[《04 · 属性、会话与成本》](04-tracing-属性会话与成本.md)）与服务端摄取脱敏（EE，集中策略兜底）。两者可以叠加；服务端 masking 在数据写入 ClickHouse 之前执行。

工作方式：worker 在处理事件时把 OpenTelemetry trace 对象 POST 到你配置的回调服务，回调返回**结构完全相同**的脱敏后对象，Langfuse 持久化脱敏结果。脱敏在 worker 异步执行，事件在此之前先落 blob 存储（也就是说原始事件短暂存在于对象存储里，这是合规评估时要考虑的点）。

| 变量 | 配置位置 | 默认 | 说明 |
| --- | --- | --- | --- |
| `LANGFUSE_INGESTION_MASKING_CALLBACK_URL` | worker | 必填才启用 | 回调服务 URL |
| `LANGFUSE_INGESTION_MASKING_CALLBACK_TIMEOUT_MS` | worker | `500` | 回调超时（毫秒） |
| `LANGFUSE_INGESTION_MASKING_CALLBACK_FAIL_CLOSED` | worker | `false` | `true` = 回调失败 / 超时时丢弃事件（fail closed）；`false` = 不脱敏继续处理 |
| `LANGFUSE_INGESTION_MASKING_MAX_RETRIES` | worker | `1` | 回调失败重试次数 |
| `LANGFUSE_INGESTION_MASKING_PROPAGATED_HEADERS` | web | `''` | 从摄取请求中提取并透传给回调的请求头（逗号分隔，大小写不敏感） |

回调收到的请求带 `X-Langfuse-Org-Id` 与 `X-Langfuse-Project-Id` 请求头，body 是 OpenTelemetry Trace Proto 的 JSON（可按组织 / 项目定制脱敏规则）；响应必须 `200` 且结构相同（只改值，不加删改字段）。**限制**：只作用于 OTel 端点（`/api/public/otel`）摄取的事件——Python SDK v3+ / TS SDK v4+ 与第三方 OTel instrumentation 都覆盖；旧 `/api/public/ingestion` 路径不经过脱敏回调。性能上回调给摄取链路加延迟，官方建议回调服务控制在 100 ms 内、与 Langfuse 同机房部署（sidecar 亦可）；fail-closed 模式下回调服务必须高可用。

### 10.2 数据保留与删除（EE）

项目级 data retention 策略自动删除超过 N 天的 traces、observations、scores 与媒体资产；清理任务默认每天跑一次，覆盖 ClickHouse 与 blob 存储，**不需要手工配 ClickHouse TTL**。自托管启用该功能要给 Langfuse 的 IAM 角色在所有桶上加 `s3:DeleteObject`；版本化桶的旧版本 / 删除标记要靠生命周期规则或手工清理（Langfuse 只下发删除 API 调用）。

事件桶（非媒体桶）的生命周期过期规则见 5.4 节——即便不用 EE 保留策略，也建议给原始事件配 30 天左右的过期，控制存储成本。

## 11. 自托管上的评估、LLM connection 与 Halo / Topics

### 11.1 LLM connection：哪些功能需要

trace 摄取不需要任何 LLM API。需要给实例配 LLM connection 的功能：

- Playground（web 容器发起）
- LLM-as-a-Judge 评估（worker 容器发起）
- Prompt experiments
- Topics（worker 容器发起）

支持 OpenAI、Azure OpenAI、Anthropic、Google Vertex、Amazon Bedrock（以及任何 OpenAI 兼容端点 / 网关）。web 与 worker 都要能网络到达 provider 端点（配了 9.2 节白名单时两端都要放行），且两端共享同一 `ENCRYPTION_KEY` 以解密存储的凭据。Halo 与 Ask AI **不使用**项目级 LLM connection，而是用实例级模型（见 11.3 节）。

### 11.2 Code evaluators 的 dispatcher / worker

自托管上 code evaluator（让项目成员写评估代码由 Langfuse 执行）默认禁用，直到设置 `LANGFUSE_CODE_EVAL_DISPATCHER`（web 上设置决定 UI 展示，worker 上设置决定执行）：

| Dispatcher | 值 | 适用 | 运行时 |
| --- | --- | --- | --- |
| AWS Lambda | `aws-lambda` | AWS 上的生产部署 | TypeScript/JavaScript + Python |
| External HTTP | `external` | 自带沙箱执行器（K8s / 其它云 / 本地） | `LANGFUSE_CODE_EVAL_EXTERNAL_LANGUAGES` 声明的子集 |
| 本地不安全 | `insecure-local` | 本地开发、完全可信环境 | 仅 TypeScript/JavaScript |

无论哪种 dispatcher，都要在 worker 上设 `QUEUE_CONSUMER_CODE_EVAL_EXECUTION_QUEUE_IS_ENABLED=true` 启用执行队列消费者。

- **aws-lambda**：默认调用名为 `code-based-eval-executor-node`（`nodejs24.x`）与 `code-based-eval-executor-python`（`python3.14`）的两个 Lambda 函数（可用 `LANGFUSE_CODE_EVAL_AWS_LAMBDA_NODE_FUNCTION_NAME` / `..._PYTHON_FUNCTION_NAME` 改名，`LANGFUSE_CODE_EVAL_AWS_LAMBDA_ENDPOINT` 指向兼容端点）。Terraform 模块 `enable_code_based_eval_executors = true` 可创建 VPC 内无外网的租户隔离 runner；自己部署时给函数开租户隔离（`tenancy_config { tenant_isolation_mode = "PER_TENANT" }`）、短超时与有界并发（Langfuse Cloud 用 128 MB 内存 / 2 秒超时），worker 的 IAM 只授 `lambda:InvokeFunction`，函数执行角色不给任何 Langfuse 基础设施权限。
- **external**：Langfuse 向你的执行器发签名 HTTP `POST`（`x-langfuse-signature: t=<unix 秒>,v1=<hex HMAC-SHA256>`，密钥即 `LANGFUSE_CODE_EVAL_EXTERNAL_SIGNING_SECRET`，要求 ≥ 32 字符），执行器沙箱里跑 `evaluate(ctx)` 并返回 scores（2xx）或错误 envelope（`422`）。请求体上限 5.5 MB（含 ≤ 256 KB 的评估源码）。关键变量：`LANGFUSE_CODE_EVAL_EXTERNAL_ENDPOINT`、`LANGFUSE_CODE_EVAL_EXTERNAL_SIGNING_SECRET`、可选 `LANGFUSE_CODE_EVAL_EXTERNAL_HEADERS`、`LANGFUSE_CODE_EVAL_EXTERNAL_TIMEOUT_MS`（默认 `10000`，范围 1000–15000）、`LANGFUSE_CODE_EVAL_EXTERNAL_CONNECT_TIMEOUT_MS`（默认 `3000`）、`LANGFUSE_CODE_EVAL_EXTERNAL_MAX_ATTEMPTS`（默认 `3`）、`LANGFUSE_CODE_EVAL_EXTERNAL_LANGUAGES`（默认 `PYTHON,TYPESCRIPT`）。web 与 worker 都要能访问该端点（web 用于编辑器里的测试运行）。

> ⚠️ `insecure-local` 经 `node:vm` 在 worker 进程内执行用户代码，**不是安全边界**——评估代码可以访问 worker 能访问的一切（数据库、队列、云凭据）。仅当所有能创建 evaluator 的人都完全可信时使用。

可调队列参数：`LANGFUSE_CODE_EVAL_EXECUTION_QUEUE_SHARD_COUNT`、`LANGFUSE_CODE_EVAL_EXECUTION_WORKER_CONCURRENCY`、`LANGFUSE_CODE_EVAL_LOCAL_TIMEOUT_MS`。

### 11.3 Halo（实例内智能体，公共 beta）与 Topics 的额外要求

**Halo**（对 trace / observation / 会话 / 指标用自然语言提问的应用内智能体）自 `>=v4.28.0` 起包含在 OSS 中（无需付费 license；仅自动会话保留功能需要 Enterprise / Government），默认隐藏，需要：

1. web（以及要执行 run 的 worker）上设 `LANGFUSE_IN_APP_AGENT_ENABLED=true`；
2. 一个实例级模型：`LANGFUSE_AI_PROVIDER`（`bedrock` / `anthropic` / `openai` / `vertex`）+ `LANGFUSE_AI_MODEL`（如 Bedrock 的 `eu.anthropic.claude-opus-5`）；`anthropic` / `openai` 还需 `LANGFUSE_AI_API_KEY`；可选 `LANGFUSE_AI_SMALL_MODEL`（会话标题与 Ask AI 用）、`LANGFUSE_AI_BASE_URL` 等；
3. worker 到 web 的 MCP 内部路由：Compose 环境用 `LANGFUSE_MCP_BASE_URL=http://langfuse-web:3000` + `LANGFUSE_MCP_ALLOWED_HOSTS=langfuse-web`（Helm chart `>=2.1.0` 经 `langfuse.aiFeatures` 配置，含 `useInternalWebUrl: true`）；
4. 可选 AWS Lambda MicroVM 沙箱（`LANGFUSE_IN_APP_AGENT_SANDBOX_PROVIDER=lambda-microvm` 等 worker 专属变量）提供隔离的文件 / 代码执行工具。

拆分角色的 worker 不执行 Halo run 时设 `QUEUE_CONSUMER_IN_APP_AGENT_RUN_QUEUE_IS_ENABLED=false`。并发控制：`LANGFUSE_IN_APP_AGENT_RUN_QUEUE_PROCESSING_CONCURRENCY`（默认 `5`）、每用户 `LANGFUSE_IN_APP_AGENT_MAX_ACTIVE_RUNS_PER_USER`（默认 `5`）、每组织 `..._PER_ORG`（默认 `20`）。

**Topics**（按主题自动归类 trace，beta）：worker 需要能访问 LLM connection；同时按 5.4 节给 `events-dispatch/trace-transcript/` 暂存转写配 3 天过期规则或启用 worker 清理器。

> 💡 trace evaluations（v4 的 trace 级评估）在 v4 上是 Beta。三种写入模式下旧行为不同：`legacy` 模式下旧 trace evaluator 全量运行、trace evaluations 不可用；`dual` 下旧 evaluator 全量运行、trace evaluations 只对直接写入的 trace 运行；`events_only` 下旧 evaluator 停止、trace evaluations 全量运行。`dual` 阶段确认新评分符合预期后应停用被替代的旧 evaluator，否则每条 trace 被评两次。

## 12. 环境与项目策略

官方推荐**默认单实例部署**：靠 RBAC（组织 → 项目 → 角色权限）隔离数据，管理集中、新团队可在 UI 自助建项目、成本最低。只有合规 / 监管要求物理隔离时才为每个项目 / 环境单独部署一套（可用 Terraform / Helm + headless initialization 批量拉起），但要接受更高的成本与运维复杂度、跨实例无统一视图、prompt / dataset 无法在实例间直接同步等代价。

应用侧区分环境有两条正交的路（SDK 属性详见[《04 · 属性、会话与成本》](04-tracing-属性会话与成本.md)）：

- **独立项目**：生产 / 预发 / 开发各建一个项目（可跨组织），数据与 API key 完全分开，权限可按项目控制（项目级 RBAC 为 EE 功能）；
- **同项目 + environment 属性**：SDK 发送 trace 时带 `environment` 属性（如 `production` / `staging` / `development`），同一项目内按环境过滤。适合想在一个视图里对比环境的团队。

**图 11-3：环境与项目策略**

```mermaid
flowchart TD
    subgraph ONE["方案一 推荐: 单实例 + 独立项目 / environment 属性"]
        A1["生产应用"] -->|"environment=production"| PJ1["项目 prod"]
        A2["预发应用"] -->|"environment=staging"| PJ2["项目 staging"]
        A3["开发应用"] -->|"environment=development"| PJ3["项目 dev"]
        PJ1 --> INST["同一 Langfuse 实例<br/>RBAC 隔离数据"]
        PJ2 --> INST
        PJ3 --> INST
    end
    subgraph TWO["方案二: 每环境独立部署 仅合规要求时"]
        B1["生产应用"] --> I1["Langfuse 实例 生产"]
        B2["预发应用"] --> I2["Langfuse 实例 预发"]
    end
    ONE ~~~ TWO
```

> 🖼️ 静态图：[PNG](diagrams/11-03-environment-strategy.png) ｜ [SVG](diagrams/11-03-environment-strategy.svg)



看图要点：方案一里三个应用指向同一实例的不同项目，环境的隔离粒度由项目与 RBAC 决定，`environment` 属性用于项目内部的进一步区分；方案二只有"严格物理隔离"这类硬性合规要求才值得。多实例部署时用 headless initialization 为每个实例预建组织 / 项目 / API key。

选型速查：

| 因素 | 单部署 | 多部署 |
| --- | --- | --- |
| 维护 | 集中简单 | 复杂、运维开销高 |
| 上手 | UI 自助建项目 | 需要部署申请与基础设施流程 |
| 成本 | 共享基础设施 | 重复的基础设施与维护 |
| 数据隔离 | 项目级（RBAC） | 完全物理隔离 |
| 合规 | 适合一般要求 | 满足严格监管隔离要求 |

## 13. 版本与升级

### 13.1 版本策略与兼容矩阵

Langfuse 对 server / SDK / Public API 采用语义化版本：**基础设施变更**与**删除 / 修改 Public API** 触发大版本号；数据库 schema 与前端 API 属于内部实现，不触发大版本。兼容规则：每个 server 大版本尽量支持各语言当前与上一个 SDK 大版本；新 SDK 大版本要求最低 server 版本。v4 是例外——它按公布日程终止了对更老 SDK 大版本的支持。

自托管兼容矩阵（来自官方 versioning 页，关键行）：

| 客户端 | OSS v3（Deprecated） | OSS v4（GA） |
| --- | --- | --- |
| Python SDK v5 | 不支持 | **≥ 4.59.0** |
| Python SDK v4 | ≥ 3.63.0 | 完全支持 |
| Python SDK v3 / v2 | 支持 | v3 Deprecated（延迟最多 15 分钟）；v2 不支持（trace 摄取被拒） |
| JS/TS SDK v6 | 不支持 | **≥ 4.59.0** |
| JS/TS SDK v5 | ≥ 3.63.0 | 完全支持 |
| JS/TS SDK v4 / v3 / v2 | 支持 | v4 Deprecated（延迟）；v3 / v2 不支持 |
| OpenTelemetry `/api/public/otel/v1/traces` | ≥ 3.22.0 | 完全支持（实时需 `x-langfuse-ingestion-version: 4` 头，或 Python ≥ 4.7.0 / JS ≥ 5.4.0） |
| Observations API v2 / Metrics API v2 | 不支持 | 完全支持 |
| Scores API v3 | 支持 | 完全支持 |
| 旧读 API（traces / observations / sessions / scores / metrics / dataset runs） | 支持 | 不支持（返回 `404`） |
| 旧批量摄取的 trace / observation 事件 | 支持 | 不支持（`score-create` 事件仍可用） |
| Blob storage / PostHog / Mixpanel 导出 | Traces & observations 源 | Enriched observations 源 |
| Observation-level evaluators | ≥ 3.153.0 | 完全支持 |
| Trace 级 evaluator（v3 旧版） | 支持 | Deprecated（`events_only` 下停止运行） |

Langfuse Cloud 始终运行最新版本，上表的自托管最低版本对 Cloud 不适用。如何确认实例版本：`GET /api/public/health` 返回的 `version` 字段（如 `"4.75.0"`），或 UI 侧边栏；`4.` 开头即 v4。write mode 见下。

### 13.2 日常升级（同大版本内）

同一大版本内的 minor / patch 升级无破坏性：应用启动时自动执行全部数据库迁移（web 启动跑快速迁移；worker 启动启动 background migrations）。镜像 tag 直接用跟随大版本的浮动标签 `langfuse/langfuse:4` 与 `langfuse/langfuse-worker:4` 即可始终拿到该大版本最新版；Compose 升级 `docker compose up -d --pull always`，Helm 升级 `helm repo update && helm upgrade langfuse langfuse/langfuse -n langfuse`。官方目前不要求 minor 版本间停机，但建议**每次升级后确认 background migrations 全部完成再进行下一次升级**（changelog 会标出必须停机的版本）。

### 13.3 v3 → v4 升级（自托管最大的坑）

迁移由三个独立步骤组成，每步之后部署都处于稳定状态，可以分开排期、中间暂停：

**图 11-4：v3 → v4 升级流程**

```mermaid
flowchart LR
    START(["当前运行 Langfuse v3"])
    subgraph ST1["步骤 1：升级基础设施（仍在 v3 上）"]
        direction TB
        S1["ClickHouse 升到 25.12 及以上<br/>Postgres 至少 15<br/>Redis 至少 7.0<br/>补齐 ClickHouse 授权<br/>预留约 3 倍磁盘"]
    end
    subgraph ST2["步骤 2：把服务端升级到 v4"]
        direction TB
        S2["先升到最新的 v3<br/>确认 background migrations<br/>全部完成<br/>备份后升级<br/>并选定写入模式"]
        MODE{"写入模式"}
        EO["events_only（v4 默认）<br/>只写新的 events 表<br/>historic backfill 自动开始<br/>迁移到此完成"]
        S2 --> MODE
        MODE -->|"所有 SDK 均已兼容"| EO
    end
    subgraph ST3["步骤 3：迁到新的数据模型"]
        direction TB
        MIG["迁移 SDK、API 消费方、<br/>evaluator 与导出配置<br/>起点是 legacy 的，<br/>再切到 dual 写入模式"]
        HD["迁移历史数据<br/>自动 backfill<br/>（约 3 倍磁盘）<br/>或 retention rollover"]
        CUT["cutover：移除迁移变量<br/>回到 v4 默认值<br/>此点之后无法回滚"]
        CLEAN["v4 默认运行<br/>可选：清理 backfill<br/>中间表与旧表"]
        MIG --> HD
        HD --> CUT
        CUT --> CLEAN
    end
    START --> ST1
    ST1 -->|"仍在 v3 上完成"| ST2
    ST2 -->|"起点是 dual 或 legacy"| ST3
```

> 🖼️ 静态图：[PNG](diagrams/11-04-v3-to-v4-upgrade.png) ｜ [SVG](diagrams/11-04-v3-to-v4-upgrade.svg)



**步骤 1：先升基础设施（仍在 v3 上做）**

| 组件 | v4 要求 |
| --- | --- |
| ClickHouse | **最低 25.12**（轻量更新、JSON 类型、全文搜索所需）；建议跑仍在安全支持期内的版本（如最新 LTS） |
| PostgreSQL | 最低 15，推荐 16 |
| Redis | 最低 7.0，推荐 7.2 |

先升 ClickHouse 再升 Langfuse：v3 各版本与新版 ClickHouse 完全兼容，可以在 v3 上完成并长期运行。若计划用自动 backfill，ClickHouse 磁盘要预留约 **3 倍**当前数据量（数据拷入 events 表，observations 还要额外进一张中间表）。升级前给 `CLICKHOUSE_USER` 补齐 v4 需要的授权（缺权会让 schema 迁移或后台任务以 `Not enough privileges` 失败）：

```sql
GRANT DROP VIEW ON default.* TO 'user';
GRANT ALTER ADD COLUMN, ALTER MODIFY COLUMN, ALTER VIEW MODIFY QUERY ON default.* TO 'user';
GRANT ALTER ADD INDEX, ALTER DROP INDEX, ALTER MATERIALIZE INDEX ON default.* TO 'user';
GRANT ALTER SETTINGS, ALTER MATERIALIZE COLUMN ON default.* TO 'user';
GRANT ALTER DROP COLUMN ON default.* TO 'user';
GRANT SELECT(database, table, name, partition, partition_id, active, rows) ON system.parts TO 'user';
GRANT SELECT(database, table, is_done) ON system.mutations TO 'user';
GRANT SELECT(database, name, engine) ON system.tables TO 'user';
GRANT SELECT ON system.processes TO 'user';
GRANT SELECT ON system.query_log* TO 'user';
GRANT SYSTEM SYNC REPLICA, SYSTEM MERGES, ALTER SETTINGS ON default.observations_pid_tid_sorting TO 'user';
-- 集群部署（CLICKHOUSE_CLUSTER_ENABLED=true）额外：
GRANT READ ON REMOTE TO 'user';
GRANT CLUSTER ON *.* TO 'user';
-- ClickHouse Cloud / BYOC 不支持 SYSTEM MERGES，只授：
-- GRANT ALTER SETTINGS ON default.observations_pid_tid_sorting TO 'user';
```

Helm 用户注意：**捆绑 ClickHouse（`clickhouse.deploy: true`）的部署必须先完成 chart v1 → v2 迁移**（前置 Langfuse ≥ 3.224.1），再升级 Langfuse v4；外接 ClickHouse 的部署不受影响。

**步骤 2：升级服务端到 v4**

前置条件（跳过会导致数据永久丢失）：

1. 升级到**最新 v3** 并等全部 background migrations 完成。v4 的 schema 迁移不是纯增量——除了创建新 events 表，还会删除 v3 期间已被取代的表；那些表的内容靠 v3 期间陆续发布、拷贝到 ClickHouse 的 background migrations 搬走，没跑完就升级会永久丢行。检查 SQL（必须返回 0 行）：

```sql
SELECT name, failed_at, failed_reason
FROM background_migrations
WHERE finished_at IS NULL;
```

   UI 里也可查：点 Langfuse 版本标签 → Background Migrations。
2. **立即备份 Postgres 与 ClickHouse**。v4 schema 迁移应用后没有自动降级路径。

然后执行常规服务端升级。唯一要决定的是**写入模式**（`LANGFUSE_MIGRATION_V4_WRITE_MODE`），它决定摄取写哪些表：

| 模式 | 行为 | 何时选 |
| --- | --- | --- |
| `events_only`（v4 默认） | 只写新 events 表；升级后自动开始 historic backfill；不兼容 SDK 被拒 | 所有生产方已用兼容 SDK、不依赖旧端点 / 旧 evaluator。选它迁移即完成 |
| `dual` | 新旧表同时写；用户可在 UI 切换 v4 体验；v2 APIs 随 `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN`（默认 `true`）开放 | 还有旧 SDK 生产方，或想保留旧表作安全网。负载与 S3 成本高于 `events_only` |
| `legacy` | 完整保留 v3 摄取与读取行为 | 想把服务端升级与数据模型迁移完全解耦，先零风险升 v4 |

`dual` 推荐配置：

```bash
LANGFUSE_MIGRATION_V4_WRITE_MODE=dual
# 仅当原生 OTel 生产方依赖服务端属性传播时：
LANGFUSE_MIGRATION_V4_NATIVE_OTEL_BEHAVIOUR=dual_write
# 确认双写健康前保持关闭（见步骤 3）：
LANGFUSE_BACKGROUND_MIGRATION_V4_ENABLE_HISTORIC_BACKFILL=false
# 可选：false = dual 期间对所有用户保持 v3 阅读体验（默认 true）
LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN=false
```

`legacy` 配置：`LANGFUSE_MIGRATION_V4_WRITE_MODE=legacy` + `LANGFUSE_MIGRATION_V4_NATIVE_OTEL_BEHAVIOUR=dual_write` + `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN=false` + `LANGFUSE_BACKGROUND_MIGRATION_V4_ENABLE_HISTORIC_BACKFILL=false`。**legacy / dual 期间务必保持 backfill 关闭**：backfill 只跑一次，若在双写开启前运行，期间的增量数据将永久缺失于新表。

想保留 Postgres 回滚选项就**先升到 v4.82.0 并停在那里**：Postgres schema 到 v4.82.0（含）为止与 v3 兼容；v4.83.0 起 v3 无法再建模型，v4.84.0 起无法增删组织 / 项目成员。完成 cutover、不再需要回滚后再越过 v4.82.0（越过前再拍一次 Postgres 备份）。

**双写如何工作**：旧 SDK 的事件照旧写入 `traces` / `observations`，同时进入按 3 分钟窗口分区的暂存表 `observations_batch_staging`；worker 任务定期把完成的分区与 `traces` 表 join、传播 trace 级属性后写入 `events_full`——这就是旧 SDK 数据"约 15 分钟延迟"的来源。兼容 SDK（Python ≥ 4.7.0 / JS ≥ 5.4.0，或带 `x-langfuse-ingestion-version: 4` 头的 OTel）客户端侧已传播属性，直接写新表、零延迟。暂存分区保留 48 小时，给事故恢复留缓冲。worker 健康探针 `GET /api/health?failIfEventPropagationStuck=true`（端口 3030）监控传播任务是否卡住。

**步骤 3：迁移到新数据模型并切换**

1. **SDK**：先迁 Python SDK v4 / JS SDK v5（与 v3 server 完全兼容，可先于 / 同时 / 晚于服务端升级；v3 server 上默认的 `api.observations` / `api.metrics` 指向 v2 端点不可用，暂用 `api.legacy.*` 资源）。**Python SDK v5 / JS SDK v6 要求 server ≥ 4.59.0，必须等服务端升级完成后再升**。达到实时阈值（Python ≥ 4.7.0 / JS ≥ 5.4.0 / 带 v4 头）的生产方直接写新表。
2. **API 消费方**：把调用旧读端点的代码迁到 Observations API v2、Metrics API v2、Scores API v3 与 experiments API（逐端点映射见官方 deprecated-api-migration 迁移指南；实验写入用 Experiment runner SDK，不要再用 `POST /api/public/dataset-run-items`）。
3. **Evaluators 与导出**：把 legacy trace evaluator 迁为 observation-level evaluator（或 v4 trace evaluations）；blob storage / PostHog / Mixpanel 集成把导出源从 "Traces and observations (legacy)" 切到 "Enriched observations"。
4. **切到 dual**（若从 legacy 起步）：设 `LANGFUSE_MIGRATION_V4_WRITE_MODE=dual` 重新部署；双写稳定几天后再放开 `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN=true` 让用户切换 v4 体验。
5. **迁移历史数据**（二选一）：自动 backfill——设 `LANGFUSE_BACKGROUND_MIGRATION_V4_ENABLE_HISTORIC_BACKFILL=true`，后台迁移链把全部历史 traces / observations / dataset run items 重写进新表，无停机、按新到旧渐进（需要步骤 1 预留的 ~3x 磁盘）；或 retention rollover——有全局数据保留策略时保持双写直到完整覆盖一个保留窗口，完全跳过 backfill。
6. **Cutover（承诺点）**：移除迁移变量或显式设 `LANGFUSE_MIGRATION_V4_WRITE_MODE=events_only`、`LANGFUSE_MIGRATION_V4_NATIVE_OTEL_BEHAVIOUR=direct`、`LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN=true`。此后旧 `traces` / `observations` 表不再写入，旧端点返回 `404`，不兼容 SDK 被拒，legacy evaluator 停止运行。**此点之后无法回滚到 v3 读取路径。**
7. **清理（可选）**：backfill 完成并确认结果后设 `LANGFUSE_BACKGROUND_MIGRATION_V4_DROP_PID_TID_SORTING_TABLES=true` 删除中间 scratch 表回收磁盘；旧 `traces` / `observations` 表 cutover 后不再被读写，确认新体验里数据完整后可 `TRUNCATE TABLE traces;` / `TRUNCATE TABLE observations;`（集群部署加 `ON CLUSTER default`；用 TRUNCATE 不要 DROP，Langfuse 期望表存在；**不可逆**）。

> ⚠️ 迁移变量组合错误会让 Langfuse **启动即退出**（例如 `events_only` 配 `dual_write` OTel 行为、或 `events_only` 配 `LANGFUSE_MIGRATION_V4_ALLOW_PREVIEW_OPT_IN=false`）。注意变量名里是大写 `V4`。

**回滚**：cutover 之前可以回 v3，但**不能只换回 v3 镜像**——v4 schema 迁移后 v3 web 容器启动即退出（`no migration found for version 46`），worker 可正常启动。两条路：恢复升级前的双库备份（丢失之后摄取的数据）；或在 ≤ v4.82.0 且处于 `legacy` / `dual` 时用 v4 web 镜像内置的 `migrate` 工具把 ClickHouse schema 回退到 v3 的版本 37（需要 `ALTER DROP COLUMN` / `ALTER SETTINGS` 授权；Postgres 无需改动），再部署最新 v3 镜像。官方优先建议"向前滚"：`legacy` 模式下 v4 上保留全部 v3 行为，出问题可以停在 v4 legacy 排查而无需回滚。

**historic backfill 的执行顺序**（供排障参考）：创建虚拟根 span（把既有 traces 改写为 `events_full` 中的根 span）→ 把 observations 重排进 scratch 表 `observations_pid_tid_sorting` → join `traces` 表后把子事件写入 `events_full`（trace metadata 故意不拷贝，降低 join 成本）→ 从 dataset run items 补充实验元数据 → 确认后删除 scratch 表。链式执行、可中断续跑、`ReplacingMergeTree` 自动去重。

### 13.4 Background migrations 机制与排障

background migrations 在 worker 启动时启动、后台运行，用于长耗时的数据搬迁；快速迁移则在 web 启动时直接执行。由 `LANGFUSE_ENABLE_BACKGROUND_MIGRATIONS=false` 可关闭（不建议，会留下 UI / API 与数据实际状态不一致）。监控：UI 版本标签 → Background Migrations，或 worker 日志。两个已知问题：

- `Failed to convert rust String into napi string`：行内 blob 数据过大导致 Postgres 客户端拼接超长字符串。在 `background_migrations` 表该迁移的 `args` 列加 `{ "batchSize": 2500 }` 减小批量，然后在 UI 重启该迁移。
- 迁移卡在同一天：同一时刻创建的事件过多、或实例建于 2024-05-03 之前长期未升级。同样调 `batchSize`；无效则改迁移脚本用 `timestamp` / `start_time` 替代 `created_at` 做游标（见仓库 `worker/src/backgroundMigrations/`）。

## 14. 运维排错手册（FAQ 汇总）

按"现象 → 查什么"整理官方 FAQ 与 troubleshooting 页面的高频条目（细节见 16 节与参考来源）：

| 现象 / 问题 | 排查方向 | 对应官方页面 |
| --- | --- | --- |
| 想知道默认登录账号 | 没有默认账号；Sign up 建首用户，或 `LANGFUSE_INIT_*` headless 初始化 | self-hosting-default-login |
| 连不上 Docker 部署 | `NEXTAUTH_URL` 必须与访问地址完全一致（协议 + 端口）；设 `HOSTNAME=0.0.0.0`；SSO 回调与 `NEXTAUTH_URL` 匹配；`DATABASE_URL` 里特殊字符要编码；SDK 侧用 `auth_check()` 验证；Postgres ≥ 12 | debug-docker-deployment |
| 事件发出去没出现 | 按 7.2 节顺序：web 日志 → S3 桶 → worker 日志（0–60 s）→ ClickHouse 表 | self-hosting-missing-events-after-ingestion |
| 队列积压 / 失败任务 | `ADMIN_API_KEY` + `/api/admin/bullmq`（GET 计数、`retry` / `remove`） | self-hosting-queue-management-bullmq-admin-api |
| trace / observation 丢失且查询结果为空 | 时间 zone：`SHOW timezone;` 与 `SELECT timezone()` 都必须是 `UTC` | self-hosting-timezone-errors |
| `JavaScript heap out of memory` | 容器内存大于 Node 默认堆 1.7 GiB；`NODE_OPTIONS=--max-old-space-size=<MiB>` | self-hosting-javascript-heap-out-of-memory |
| `socket usage at capacity` | 加 web 实例，或 `LANGFUSE_S3_CONCURRENT_WRITES` > 50（注意内存代价） | self-hosting-socket-usage-at-capacity |
| 间歇性 502 / 504 | LB 空闲超时 vs 后端 keep-alive：`KEEP_ALIVE_TIMEOUT` 至少比 LB idle timeout 高 5 秒 | self-hosting-502-504-network-errors |
| 想多实例 + 负载均衡 | 可以：应用无状态；确认数据库连接数上限 | self-host-with-load-balancer |
| ClickHouse 磁盘暴涨 | 数据保留（EE）+ 系统日志表 `remove` / TTL（见 8.6 节）；`system.parts` 查大表 | reduce-clickhouse-disk-size |
| ClickHouse 迁移失败卡 dirty 版本 | 修原因（常为权限）→ 核对半成品 schema → `migrate force <version>`；web 起不来时用同版本镜像起一次性容器执行 | self-hosting-clickhouse-handling-failed-migrations |
| Postgres 迁移报 `permission denied for table ...` | 迁移用户换了、不是表 owner：`ALTER TABLE ... OWNER TO new_user`，或用 `DIRECT_URL` 指向专用迁移用户 | self-hosting-postgresql-table-ownership-migration-failures |
| ARM 机器上没有镜像 | v2.58.0 起有 `linux/arm64` 预构建镜像 | arm-images |
| `Blocked IP address detected` | SSRF 防护拒绝私网地址；内网端点用 9.2 节白名单放行（web 与 worker 都配）；无全局关闭开关 | blocked-ip-address-detected |
| 想只允许内部用户访问 | `AUTH_DISABLE_USERNAME_PASSWORD=true` + SSO（IdP 侧限内部用户）；可选 `LANGFUSE_ALLOWED_ORGANIZATION_CREATORS` | limit-access-to-internal-users |
| 不确定是否在 v4 | `GET /api/public/health` 的 `version` 字段 + `LANGFUSE_MIGRATION_V4_WRITE_MODE`（见 13.1 节） | check-if-on-langfuse-v4 |
| 能否自托管 AI Gateway | 能：Helm chart（> 2.2.0）、Terraform 模块或 Docker Compose；要求 Langfuse ≥ v4.75.0、v4 数据模型（`legacy` 写入模式下网关不可用） | ai-gateway-self-hosting |
| code evaluator 报 "Code eval dispatcher is not configured" | 未设 `LANGFUSE_CODE_EVAL_DISPATCHER`：web + worker 都要设并启用队列消费者 | code-eval-dispatcher-not-configured |

## 15. 最佳实践清单

| # | 做法 | 为什么 | 依据 |
| --- | --- | --- | --- |
| 1 | 生产用 Helm / Terraform + 托管数据服务，不用 Docker Compose | Compose 无高可用、无扩缩容、无备份 | self-hosting、docker-compose 页 |
| 2 | 只有 web 容器暴露公网；worker 与全部存储留在内网 | 减小攻击面；架构即如此设计 | networking、hardening 页 |
| 3 | 所有密钥用强随机值（`openssl rand -hex`），首次启动前写入 `.env` / Secret | 默认密钥的旧 volume 会导致认证失败 | docker-compose 页 |
| 4 | web 与 worker 都设置 `NODE_OPTIONS=--max-old-space-size=<容器内存 MiB>` | 避免 Node 默认 1.7 GiB 堆上限引发的 OOM | containers、scaling 页 |
| 5 | `KEEP_ALIVE_TIMEOUT` 比 LB idle timeout 至少高 5 秒 | 消灭间歇性 502 / 504 | 502-504 FAQ |
| 6 | Redis 设 `maxmemory-policy=noeviction` | 防止队列任务被逐出导致事件丢失 | cache 页 |
| 7 | Postgres 与 ClickHouse 都强制 UTC | 非 UTC 时区导致查询错误或为空，不受支持 | clickhouse / postgres / timezone FAQ |
| 8 | 给 event 桶配 ~30 天生命周期过期；media 桶不要配 | 控制存储成本；media 过期会弄断 trace 引用 | blobstorage 页 |
| 9 | 升级前确认 background migrations 全部完成（SQL 查 `finished_at IS NULL`） | v4 迁移会删除未搬完的旧表，未完成的迁移等于永久丢数据 | upgrade-v3-to-v4 页 |
| 10 | 大版本升级前备份 Postgres 与 ClickHouse；想保留回滚能力先停在 v4.82.0 | v4 无自动降级路径 | upgrade-v3-to-v4 页 |
| 11 | 升级 ClickHouse → 再升级 Langfuse 服务端 → 最后升级 SDK（Py v5 / JS v6 需 server ≥ 4.59.0） | 顺序颠倒会因基础设施 / SDK 最低版本不满足而失败 | upgrade、versioning 页 |
| 12 | 每次 minor 升级后确认 background migrations 跑完再升下一次 | 避免迁移叠加导致的不一致 | upgrade、background-migrations 页 |
| 13 | worker 健康探针带 `?failIfQueueConsumptionStuck=true`（`dual` 期间再加 `?failIfEventPropagationStuck=true`） | 自动重启"活着但不消费"的僵死 worker；监控双写传播 | health-readiness-endpoints 页 |
| 14 | 双写健康确认之前保持 `LANGFUSE_BACKGROUND_MIGRATION_V4_ENABLE_HISTORIC_BACKFILL=false` | backfill 只跑一次，早跑会永久漏数据 | upgrade-v3-to-v4 页 |
| 15 | 对磁盘 80% 告警；禁用 / 缩短 ClickHouse 系统日志表 TTL | 磁盘占满导致 `NOT_ENOUGH_SPACE`；系统日志表是常见大头 | clickhouse、scaling 页 |
| 16 | 生产实例开启 `AUTH_DISABLE_SIGNUP` 或强制 SSO（`AUTH_DOMAINS_WITH_SSO_ENFORCEMENT`） | 默认任何能访问 web 的人都能注册 | hardening 页 |
| 17 | `ADMIN_API_KEY` ≥ 32 字节随机值、不暴露公网 | 它等同 root 凭据（BullMQ 管理 + Instance Management API） | hardening、bullmq FAQ |
| 18 | 遥测按需取舍：OSS 可 `TELEMETRY_ENABLED=false`；Enterprise 不可关、Government 不发送 | 合规与许可要求 | telemetry 页 |
| 19 | code evaluator 生产用 `aws-lambda` / `external` dispatcher，不用 `insecure-local` | `insecure-local` 在 worker 进程内执行用户代码，非安全边界 | code-evaluators、hardening 页 |
| 20 | 自定义查询不要直连 ClickHouse schema 做生产集成；用 Public API / SDK / MCP | schema 不是稳定 API 契约，升级可能变化 | clickhouse 页 |
| 21 | 在官方支持列表内选 blob / Redis / Postgres 实现 | 官方选项经测试、bug 优先处理；社区选项 best-effort | 各 infrastructure 页 |
| 22 | 关注 GitHub releases 或订阅 OSS newsletter 获取升级与破坏性变更通知 | 快速演进的部署需要跟上安全与功能更新 | self-hosting、upgrade 页 |

## 16. 常见坑与排错

| 现象 | 原因 | 解决办法 |
| --- | --- | --- |
| 升级 v4 后旧 SDK 数据消失了 | `events_only` 模式拒绝 Python SDK v2 / JS SDK v3 及更老的 trace 摄取；或历史数据还在旧表、backfill 尚未跑到 | 迁移 SDK（Py v4 / JS v5 起步）；等 backfill 完成（后台迁移页看进度）；traces 表变为 observations 视图（默认过滤 `Is Root Observation = true`），别误清过滤器 |
| 设置迁移变量后 Langfuse 起不来 | 变量组合非法（如 `events_only` + `dual_write`）或变量名拼错（必须大写 `V4`） | 按官方配置参考核对组合与拼写 |
| v3 镜像换回后 web 容器退出 | ClickHouse schema 版本比 v3 镜像携带的迁移新（`no migration found for version 46`） | 先用 `migrate goto 37` 回退 schema（见 13.3 节），或恢复备份 |
| `Not enough privileges` 导致迁移 / 后台任务失败 | v4 需要 v3 时期没有的 ClickHouse 授权 | 按 13.3 节授权清单补齐 `GRANT`；卡 dirty 版本按 14 节恢复 |
| 双写期间部分数据延迟约 15 分钟 | 旧 SDK（< Python 4.7.0 / JS 5.4.0）数据经暂存管道传播 | 升级 SDK 或给 OTel exporter 加 `x-langfuse-ingestion-version: 4` 头 |
| 多模态追踪不工作（Compose / MinIO） | 浏览器经 presigned URL 直传对象存储，MinIO 默认端点在 Docker 网络外不可达 | 设 `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` 为客户端可达地址（`http://localhost:9090`），服务器侧配 `LANGFUSE_S3_MEDIA_UPLOAD_INTERNAL_ENDPOINT` |
| 数据保留 / 删除任务报 S3 错误 | 旧 MinIO（< RELEASE.2025-02-03）拒绝 DeleteObjects 请求 | 升级 MinIO 或设 `LANGFUSE_S3_DELETE_OBJECTS_CHECKSUM_ALGORITHM=MD5`（FIPS 模式下不可用） |
| `Socket timeout. Expecting data, but didn't receive any in 30000ms` | 多为容器 CPU 限流导致事件循环停滞（Redis 本身健康），或中间网络设备掐连接 | 给受影响容器加 CPU；排查 NAT / 代理；调大 `REDIS_SOCKET_TIMEOUT_MS` 治标不治本 |
| Redis 故障后 worker 恢复但仍不消费 | BullMQ 任务锁失效（`FLUSHALL` / 逐出 / failover） | liveness 探针加 `?failIfQueueConsumptionStuck=true` 自动重启容器 |
| GitOps 部署下网关请求失败 | Argo CD 等 `helm template` 工具每次 sync 重新生成网关密钥 | 自己创建 Secret 并在 values 里用 `serviceKey` / `jwt.privateKey` 的 `secretKeyRef` 引用 |
| chart 升级被拦截 | v1 → v2 换了捆绑存储实现，StatefulSet / PVC 布局变化 | 按官方 v1→v2 指南迁移（捆绑存储走旁路 release + 拷数据路径） |
| 换了数据库用户后 Postgres 迁移失败 | 新用户不拥有既有表 | `ALTER TABLE ... OWNER TO` 或用 `DIRECT_URL` 指向表 owner / 超级用户 |
| `AUTH_SESSION_MAX_AGE` 默认值不确定 | 官方两处文档不一致（hardening：`20160` 分钟 / 14 天；SSO 页：`43200` 分钟 / 30 天） | 显式设置该值，不要依赖默认；必须 > 5 分钟 |

## 参考来源

- [Self-host Langfuse](https://langfuse.com/self-hosting)
- [Docker Compose Deployment (Self-Hosted)](https://langfuse.com/self-hosting/deployment/docker-compose)
- [Kubernetes (Helm) (self-hosted)](https://langfuse.com/self-hosting/deployment/kubernetes-helm)
- [Run Langfuse locally on macOS](https://langfuse.com/self-hosting/deployment/macos)
- [Deploy Langfuse on AWS with Terraform](https://langfuse.com/self-hosting/deployment/aws)
- [Deploy Langfuse on Azure with Terraform](https://langfuse.com/self-hosting/deployment/azure)
- [Deploy Langfuse on GCP with Terraform](https://langfuse.com/self-hosting/deployment/gcp)
- [Application Containers (self-hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/containers)
- [Postgres Database (self-hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/postgres)
- [ClickHouse (self-hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/clickhouse)
- [Cache (Redis/Valkey) Configuration (Self-Hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/cache)
- [S3 / Blob Storage Configuration (Self-Hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/blobstorage)
- [LLM API connections (self-hosted)](https://langfuse.com/self-hosting/deployment/infrastructure/llm-api)
- [Configuration via Environment Variables (self-hosted)](https://langfuse.com/self-hosting/configuration)
- [Backup Strategies for Langfuse](https://langfuse.com/self-hosting/configuration/backups)
- [Scaling Langfuse Deployments](https://langfuse.com/self-hosting/configuration/scaling)
- [Hardening self-hosted Langfuse](https://langfuse.com/self-hosting/configuration/hardening)
- [Encryption (self-hosted)](https://langfuse.com/self-hosting/configuration/encryption)
- [Caching (self-hosted)](https://langfuse.com/self-hosting/configuration/caching)
- [Health and Readiness Check Endpoints](https://langfuse.com/self-hosting/configuration/health-readiness-endpoints)
- [Code evaluators (self-hosted)](https://langfuse.com/self-hosting/configuration/code-evaluators)
- [AI Gateway (self-hosted)](https://langfuse.com/self-hosting/configuration/ai-gateway)
- [Data Masking (self-hosted)](https://langfuse.com/self-hosting/security/data-masking)
- [Deployment Strategies (self-hosted)](https://langfuse.com/self-hosting/security/deployment-strategies)
- [Authentication and SSO (self-hosted)](https://langfuse.com/self-hosting/security/authentication-and-sso)
- [Telemetry (self-hosted)](https://langfuse.com/self-hosting/security/telemetry)
- [Networking (self-hosted)](https://langfuse.com/self-hosting/security/networking)
- [How to upgrade a self-hosted Langfuse deployment](https://langfuse.com/self-hosting/upgrade)
- [Versions & Compatibility (self-hosted)](https://langfuse.com/self-hosting/upgrade/versioning)
- [Migrate Langfuse v3 to v4 (self-hosted)](https://langfuse.com/self-hosting/upgrade/upgrade-guides/upgrade-v3-to-v4)
- [Background Migrations (self-hosted)](https://langfuse.com/self-hosting/upgrade/background-migrations)
- [Troubleshooting & FAQ for a self-hosted Langfuse deployment](https://langfuse.com/self-hosting/troubleshooting-and-faq)
- [License keys (self-hosted)](https://langfuse.com/self-hosting/license-key)
- [Headless Initialization (self-hosted)](https://langfuse.com/self-hosting/administration/headless-initialization)
- [Self-Hosted Pricing](https://langfuse.com/pricing-self-host)
- [Versions & Compatibility (docs)](https://langfuse.com/docs/compatibility)
- [FAQ: I cannot connect to my docker deployment](https://langfuse.com/faq/all/debug-docker-deployment)
- [FAQ: What is the default login for self-hosted Langfuse?](https://langfuse.com/faq/all/self-hosting-default-login)
- [FAQ: Missing events after POST /api/public/ingestion](https://langfuse.com/faq/all/self-hosting-missing-events-after-ingestion)
- [FAQ: Queue management with BullMQ Admin API](https://langfuse.com/faq/all/self-hosting-queue-management-bullmq-admin-api)
- [FAQ: Timezone errors in self-hosted Langfuse](https://langfuse.com/faq/all/self-hosting-timezone-errors)
- [FAQ: JavaScript heap out of memory error](https://langfuse.com/faq/all/self-hosting-javascript-heap-out-of-memory)
- [FAQ: Socket usage at capacity error](https://langfuse.com/faq/all/self-hosting-socket-usage-at-capacity)
- [FAQ: Intermittent 502 and 504 network errors](https://langfuse.com/faq/all/self-hosting-502-504-network-errors)
- [FAQ: Can I deploy multiple instances behind a load balancer?](https://langfuse.com/faq/all/self-host-with-load-balancer)
- [FAQ: How do I reduce ClickHouse disk size?](https://langfuse.com/faq/all/reduce-clickhouse-disk-size)
- [FAQ: ClickHouse handling failed migrations](https://langfuse.com/faq/all/self-hosting-clickhouse-handling-failed-migrations)
- [FAQ: PostgreSQL table ownership and migration failures](https://langfuse.com/faq/all/self-hosting-postgresql-table-ownership-migration-failures)
- [FAQ: Are prebuilt ARM images available?](https://langfuse.com/faq/all/arm-images)
- [FAQ: Why do I get "Blocked IP address detected"?](https://langfuse.com/faq/all/blocked-ip-address-detected)
- [FAQ: How can I restrict access to internal users?](https://langfuse.com/faq/all/limit-access-to-internal-users)
- [FAQ: How do I check whether I am on Langfuse v4?](https://langfuse.com/faq/all/check-if-on-langfuse-v4)
- [FAQ: Can I self-host the gateway?](https://langfuse.com/faq/all/ai-gateway-self-hosting)
- [FAQ: Why do code evaluators fail with "Code eval dispatcher is not configured"?](https://langfuse.com/faq/all/code-eval-dispatcher-not-configured)
