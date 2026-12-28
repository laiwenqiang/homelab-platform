# Langfuse (AI Agent 可观测服务)

## 目标

在独立 LXC `lxc-langfuse-01` 上运行 Langfuse v3（`langfuse-web` + `langfuse-worker` + PostgreSQL + ClickHouse + Redis + MinIO），为 HomeLab 中的 AI Agent 与开发工作流提供统一的链路追踪（Tracing）、延迟/Token/缓存指标观测、Prompt 版本管理与自动化评估（LLM-as-a-Judge）。

- Host：`lxc-langfuse-01`
- IP：`192.168.5.27`
- Zone：`tools`
- URL：`https://langfuse.home.0xlion.com`（legacy：`http://langfuse.tools.home`）
- Deploy：Docker Compose

## 部署

正式上线按 `docs/05-runbooks/langfuse-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-langfuse-01`（4 vCPU / 6GB RAM / 40GB Disk）完成基线初始化并安装 Docker / Docker Compose。
2. 进入本目录并准备本地环境变量（不提交到 Git）：
   ```bash
   cd services/langfuse
   umask 077
   cp .env.example .env
   chmod 600 .env
   ```
3. 按 `.env.example` 注释使用 `openssl rand` 生成 `NEXTAUTH_SECRET`、`SALT`、`ENCRYPTION_KEY` 与各组件强密码并写入 `.env`。
4. 校验并启动服务：
   ```bash
   docker compose config
   docker compose up -d
   ```
5. 接入反代（已在 `services/reverse-proxy/Caddyfile` 预配置）：
   - `https://langfuse.home.0xlion.com -> http://192.168.5.27:3000`
   - `http://langfuse.tools.home -> http://192.168.5.27:3000`（legacy 内网兼容）

## 验证

- `docker compose ps`（确认 6 个容器均为 `Up` / `healthy`）
- `docker compose logs --tail=100 langfuse-web langfuse-worker`
- `curl -fsS http://127.0.0.1:3000/api/public/health`
- 浏览器访问 `https://langfuse.home.0xlion.com` 完成首次注册、创建 Project 与 API Key
- 按下方 OTLP 示例发送测试 Trace 并在 UI 中确认入库

## Agent OTLP 接入示例

### 推荐方式：通过 OTel Collector 统一接入

建议所有 Agent（`vm-agent-01` 及局域网开发终端）将 OTLP/HTTP（`http/protobuf`）数据统一发送至 `lxc-monitor-01` 上的 OTel Collector（`http://192.168.5.22:4318`），以同时获得**噪声 Span 过滤**（`filter/noise`）与 **Prometheus `spanmetrics` / Exemplars 指标生成**能力，再由 Collector 转发至 Langfuse（Collector 侧通过 `LANGFUSE_OTLP_AUTH` 注入 Basic Auth）：

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://192.168.5.22:4318"
```

### 直连兜底（Direct Fallback）：直连 Langfuse

当 OTel Collector 不可用或需要绕过 Collector 调试时，可直接发送到 Langfuse v3 原生 OTLP/HTTP（`http/protobuf`）端点 `/api/public/otel`。在 Langfuse UI 创建 Project 后获取 Public Key（`pk-lf-...`）与 Secret Key（`sk-lf-...`），先生成 Basic Auth 凭据：

```bash
AUTH_TOKEN=$(echo -n "pk-lf-xxxxxxxx:sk-lf-xxxxxxxx" | base64 -w0)
```

然后在 `vm-agent-01`（`ai` 区）或局域网开发机设置以下环境变量：

```bash
export OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"
# 局域网/ai 区直连（减少反代开销），或使用 https://langfuse.home.0xlion.com/api/public/otel
export OTEL_EXPORTER_OTLP_ENDPOINT="http://192.168.5.27:3000/api/public/otel"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic ${AUTH_TOKEN}"
```

如使用 Python OpenTelemetry / Langfuse SDK，同样优先指向 `http://192.168.5.22:4318`，必要时可回退至上述直连端点与 Basic Auth Header（`pk-lf-...:sk-lf-...`）。

## 配置与状态

Git 管理：

- `docker-compose.yml`：6 容器编排、内存上限与健康检查定义
- `.env.example`：环境变量与密钥生成模板
- `clickhouse/low-ram.xml`：针对 6GB RAM LXC 的 ClickHouse 低内存与日志精简配置
- `README.md`

本地状态与持久化数据（不进 Git）：

- `.env`：本地密钥与连接凭据（权限 `0600`）
- `langfuse_postgres_data`：PostgreSQL 元数据、用户、项目、Prompt 与评估配置
- `langfuse_clickhouse_data`：ClickHouse Traces / Observations / Scores 时序分析数据
- `langfuse_clickhouse_logs`：ClickHouse 服务运行日志
- `langfuse_minio_data`：MinIO 对象存储（`langfuse` bucket，存放大体积事件负载与多模态附件）

## 安全边界

- **独立 LXC 隔离**：运行在独立 `lxc-langfuse-01`（`192.168.5.27`），避免 ClickHouse 内存峰值影响监控、反代或 DNS 等基础服务。
- **最小暴露面**：PostgreSQL（`5432`）、ClickHouse（`8123`/`9000`）、Redis（`6379`）与 MinIO（`9000`/`9001`）均不向宿主机发布端口，仅在内部 `langfuse` bridge 网络互通；宿主机仅暴露 `langfuse-web` 的 `3000/tcp` 给 Caddy 与 OTLP 上报。
- **单向数据上报**：仅允许 `ai` 区（`vm-agent-01`）与局域网开发终端单向推送 OTLP HTTP 到 `192.168.5.27:3000`，禁止 `lxc-langfuse-01` 主动访问 `mgmt`（`.1` / `.10`）或 `ai` 区敏感端口。
- **容器与凭据安全**：全部容器启用 `no-new-privileges:true`；关闭遥测（`TELEMETRY_ENABLED: "false"`）；所有密钥通过 `.env`（`0600`）注入并启用 fail-fast 校验。

## 备份与回滚

- 上线前在 PVE 为 `lxc-langfuse-01` 创建快照：`pre-langfuse-v1`。
- 将 `lxc-langfuse-01` 纳入 PVE 定期备份，重点覆盖 `langfuse_postgres_data`、`langfuse_clickhouse_data`、`langfuse_minio_data` 及离线妥善保管的 `.env`。
- 如服务异常或需回滚：执行 `docker compose down`，在 Caddy 停用对应路由，必要时恢复 Git 版本或 PVE 快照 `pre-langfuse-v1`。
