# ADR-0006: Langfuse v3 自托管 AI Agent 可观测与评估平台

- Status: Accepted
- Date: 2026-12-27

## Context

随着 HomeLab 中 AI Agent（如 `vm-agent-01` 上的编码/运维 Agent 及本地开发终端 Agent）日常调用频率提高，仅靠终端日志或基础设施监控（Prometheus + Grafana）已无法满足执行效率优化与故障定位需求，具体痛点包括：

1. **缺乏 Agent 执行全链路可观测性**：无法量化对比不同模型与 Prompt 的首字延迟（TTFT）、单步 Tool 调用耗时、重试循环（retry loops）、Prompt 缓存命中率（prompt cache hit rate）以及上下文窗口膨胀趋势。
2. **缺乏可闭环的 Prompt 与评估体系**：Prompt 修改后缺少版本对照与自动化评估（LLM-as-a-Judge / Score 追踪），难以判断改动是否真正降低了 Token 消耗或提升了任务一次通过率。
3. **PVE 内存与宿主隔离约束**：`pve-01` Guest 内存总分配上限为 26GB，但由于规划中的 LobeChat、k3s、Loki 与 TrendRadar 尚未启动，当前实际运行内存约为 `10.25GB / 26GB`，尚有约 `15.75GB` 可用裕量；同时高内存波动的分析型数据库（ClickHouse）不应与基础运维组件（监控、反代、DNS）混部，也不能破坏 `ai -> mgmt` 隔离边界。

## Decision

在 `tools` 区新建一台专用非特权 Debian LXC `lxc-langfuse-01`（`192.168.5.27`，4 vCPU / 6GB RAM / 40GB Disk），通过 Docker Compose 自托管部署 **Langfuse v3**：

1. **低内存调优的 6 容器架构**：
   - 运行 `langfuse-web`（`1280m`）、`langfuse-worker`（`1024m`）、`clickhouse`（`2048m`）、`postgres`（`384m`）、`redis`（`192m`）与 `minio`（`384m`），容器 `mem_limit` 合计 `5312m`（约 `5.19 GiB`），适配 6GB RAM LXC。
   - 通过只读挂载 `services/langfuse/clickhouse/low-ram.xml` 将 ClickHouse 内存上限锁定为 `2 GiB`（`max_server_memory_usage=2147483648`、`max_server_memory_usage_to_ram_ratio=0.4`、`mark_cache_size=134217728`、`uncompressed_cache_size=0`），并禁用 `query_log`、`trace_log`、`metric_log` 等 9 张高频系统日志表。
2. **最小暴露面与单向 OTLP 接入**：
   - PostgreSQL、ClickHouse、Redis 与 MinIO 仅在内部 `langfuse` bridge 网络监听，不向宿主机暴露端口；`langfuse-web` 仅发布 `3000:3000`。
   - Web UI 通过现有 `lxc-nginx-01`（Caddy）统一暴露为 `https://langfuse.home.0xlion.com`（兼容 `http://langfuse.tools.home`）。
   - 允许 `ai` 区（`vm-agent-01`）及局域网开发终端以**单向 OTLP/HTTP**（`http://192.168.5.27:3000/api/public/otel` 或 `https://langfuse.home.0xlion.com/api/public/otel`）推送 Trace，禁止 `lxc-langfuse-01` 反向访问 `mgmt` 或 `ai` 区。
3. **安全与遥测收口**：
   - 全部容器启用 `security_opt: [no-new-privileges:true]`，关闭 Langfuse 上报遥测（`TELEMETRY_ENABLED: "false"`）与实验特性，所有密钥通过权限 `0600` 的本地 `.env` fail-fast 注入。
4. **双层 AI 可观测协同（OTel Collector + Prometheus Exemplars + Grafana + Langfuse）**：
   - 在 `lxc-monitor-01`（`192.168.5.22`）部署 `otel-collector`（监听 OTLP/HTTP `:4318`）作为统一采集入口，Agent 仅需单向推送 OTLP HTTP 至 `http://192.168.5.22:4318`，由 Collector 自动完成双路分流（fan-out）：
     - **Trace 明细流向 Langfuse**：将完整 OTLP Traces 转发至 `lxc-langfuse-01`（`/api/public/otel`，使用 `services/monitoring/.env` 中的 `LANGFUSE_OTLP_AUTH` 鉴权），留存 Prompt/Completion、Tool 入参出参、成本核算与 Eval 评测。
     - **聚合指标与 Exemplars 流向 Prometheus**：将 Span 派生指标与自定义 AI 指标通过 OTLP 推送至 Prometheus v3（启用 `--web.enable-otlp-receiver` 与 `--enable-feature=exemplar-storage`），在低基数时序指标上保留携带 `trace_id` 的 Exemplars。
   - **Grafana 一键下钻联动**：Grafana 的 Prometheus 数据源通过 Exemplars `trace_id` 关联跳转至 `https://langfuse.home.0xlion.com/project/ai-agents/traces/${__value.raw}`，在 `AI Agent Efficiency & Traces` 看板发现延迟/Token/错误异常毛刺时，可直接下钻到 Langfuse 对应 Trace 根因详情。

## Consequences

**收益：**
- **端到端 Agent 效能洞察**：完整采集每次会话与子任务的 Trace、Span、Tool 耗时、TTFT、Token 成本、缓存命中与上下文增长曲线，精准定位重试死循环与慢工具。
- **双层互补与高效排障闭环**：Prometheus（`lxc-monitor-01`）承担低基数高压缩长周期指标聚合、分位统计与告警基座，Langfuse（`lxc-langfuse-01`）承担高基数 Prompt/Tool 明细与评估；借助 `otel-collector` 分流与 Grafana Exemplar `trace_id` 直达链接，实现“指标趋势/告警 -> Exemplar `trace_id` -> Langfuse Trace 明细”的无缝下钻。
- **Prompt 与评估闭环**：获得 Prompt 版本管理、Playground 复现及 LLM-as-a-Judge 自动化打分能力，支持持续迭代 Agent 执行效率。
- **故障域隔离与可控资源边界**：ClickHouse 与后台 Worker 的 CPU/RAM 波动被完全限定在 `lxc-langfuse-01` 的 4 vCPU / 6GB 边界内，不影响核心网络与基础监控。

**代价与风险：**
- **较高的基础内存占用**：6 容器栈常驻占用约 5–6GB 内存，占用一部分当前空闲 RAM；后续若批量启用 LobeChat / k3s / Loki 等规划组件，需要重新核对 PVE 26GB 总分配水位。
- **ClickHouse 低内存并发约束**：`2 GiB` 上限下不适合高并发大跨度全表查询或无限制批量导入，需保留 `LANGFUSE_INGESTION_QUEUE_PROCESSING_CONCURRENCY=2` 等限流配置。
- **多状态卷备份要求**：需同时保障 PostgreSQL、ClickHouse 与 MinIO 数据卷及 `.env`（含 `ENCRYPTION_KEY`、`SALT`）的完整备份，否则历史 Trace 或加密凭据无法完整恢复。
- **跨栈配置联动要求**：`lxc-monitor-01` 上的 `otel-collector` 依赖 `services/monitoring/.env` 中的 `LANGFUSE_OTLP_AUTH` 凭证及 Grafana 数据源的 Langfuse 项目路由（`project/ai-agents`），若 Langfuse 项目标识或 OTLP 密钥轮换，需同步更新监控栈配置。

## Alternatives considered

| 方案 | 内存占用 | 核心能力 | 未选原因 |
|---|---|---|---|
| **Langfuse v3（自托管）** | ~5–6GB RAM（调优后） | 完整 Trace + OTLP + Prompt 管理 + LLM-as-a-Judge 评估 + 内置鉴权 | **Chosen** |
| **Arize Phoenix** | 较轻（~2GB RAM） | 优秀的 Trace 可视化与基础评估 | Prompt 版本管理与长周期分析能力较弱，不满足统一管理与长期成本/缓存趋势统计诉求 |
| **Comet Opik** | 最重（8GB+ RAM） | Apache 2.0 协议、强大的 Prompt Optimizer | 依赖 Java + Python + ClickHouse + MySQL 重栈且 OSS 版缺少内置登录鉴权，超出当前资源与安全基线 |
| **OTel Collector + Prometheus / Grafana / Tempo** | 最低（复用现有栈） | 通用指标与分布式链路基础视图 | 对长文本 Prompt/Completion、Tool JSON Payload 检索、Prompt 版本对照与 Eval 工作流支持薄弱 |

## Rollback plan

1. **快速停服与入口摘除**：
   - 在 `lxc-langfuse-01` 进入 `/opt/homelab-platform/services/langfuse` 执行 `docker compose down`。
   - 在 `lxc-nginx-01` 的 `services/reverse-proxy/Caddyfile` 中移除或注释 `langfuse.home.0xlion.com` 与 `langfuse.tools.home` 路由并重载 Caddy。
2. **恢复或销毁实例**：
   - 在 PVE 将 `lxc-langfuse-01` 回退至上线前快照 `pre-langfuse-v1`，或直接停用并销毁 `lxc-langfuse-01` 释放 6GB RAM 与 40GB 磁盘资源。
3. **客户端降级**：
   - 在 `vm-agent-01` 与开发终端移除 `OTEL_EXPORTER_OTLP_*` 环境变量，Agent 立即恢复无外部 Trace 推送的本地运行状态。
