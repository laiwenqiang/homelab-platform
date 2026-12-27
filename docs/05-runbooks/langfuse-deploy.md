# Langfuse 上线 Runbook（AI Agent 可观测服务）

## 目标

在独立 LXC `lxc-langfuse-01` 上部署 `services/langfuse`（Langfuse v3 6 容器栈），通过 Caddy 提供 `https://langfuse.home.0xlion.com`（兼容 `http://langfuse.tools.home`）访问入口，并打通 `vm-agent-01`（`ai` 区）与局域网开发终端的 OTLP Trace 上报闭环。

## 适用范围

- 服务：Langfuse v3（`langfuse-web` + `langfuse-worker` + PostgreSQL 16 + ClickHouse 25.5 + Redis 7.2 + MinIO）
- Host：`lxc-langfuse-01`
- IP：`192.168.5.27`
- Zone：`tools`
- URL：`https://langfuse.home.0xlion.com`（legacy：`http://langfuse.tools.home`）
- 代码目录：`services/langfuse/`

本次包含：独立 LXC 部署、ClickHouse 6GB 低内存调优、本地 `.env` 密钥初始化、Caddy HTTPS 反代接入、OTLP 联通验证、备份与回滚确认。

本次不包含：公网暴露、S3 批量导出（`LANGFUSE_S3_BATCH_EXPORT_ENABLED=false`）、外部 SSO（Authelia/Keycloak）集成。

## 安全基线（上线必检）

1. **独立 LXC 隔离**：运行在独立非特权 LXC `lxc-langfuse-01`（`192.168.5.27`），不与 `lxc-nginx-01`、`lxc-monitor-01` 或 `lxc-adguard-01` 混部。
2. **内部存储端口零暴露**：PostgreSQL、ClickHouse、Redis、MinIO 仅在内部 `langfuse` bridge 网络互通，严禁向宿主机或局域网发布端口；宿主机仅暴露 `3000/tcp`。
3. **单向入站与出站收口**：
   - 仅放行 `192.168.5.21`（Caddy）、`vm-agent-01`（`ai` 区）及局域网开发终端单向推送至 `192.168.5.27:3000`。
   - 禁止 `lxc-langfuse-01` 访问 `mgmt`（`192.168.5.1`、`192.168.5.10`）与 `ai` 区管理/业务端口。
4. **最小权限与遥测关闭**：
   - 全部 6 个容器启用 `security_opt: [no-new-privileges:true]` 与 `mem_limit`。
   - `TELEMETRY_ENABLED: "false"`、`LANGFUSE_ENABLE_EXPERIMENTAL_FEATURES: "false"`。
5. **凭据不入库**：本地 `.env` 权限必须为 `0600`（`umask 077`），严禁提交 Git；`ENCRYPTION_KEY` 与 `SALT` 需离线妥善备份。

## 上线前准备

### 1. 准备 LXC

在 PVE 中创建并确认非特权 Debian 12 LXC `lxc-langfuse-01`：

- IP：`192.168.5.27/24`，网关 `192.168.5.1`，DNS `192.168.5.26`（AdGuard Home）
- 资源：4 vCPU / 6GB RAM / 40GB Disk
- 网络：`tools` 区
- 启用 LXC 嵌套特性（`nesting=1`）以运行 Docker
- 已完成基础初始化（时区 `Asia/Shanghai`、SSH Key 登录、安装 Docker 与 Docker Compose plugin）

检查命令：

```bash
hostnamectl
ip addr
free -h
df -h /
docker version
docker compose version
```

### 2. 上线前快照

在 PVE 为 `lxc-langfuse-01` 创建快照：

```text
pre-langfuse-v1
```

快照失败时立即停止上线。

## 部署步骤

### 1. 获取代码

在 `lxc-langfuse-01` 上执行：

```bash
sudo mkdir -p /opt/homelab-platform
sudo chown "$USER:$USER" /opt/homelab-platform
cd /opt/homelab-platform
```

首次部署（或分支验证）：

```bash
git clone https://github.com/laiwenqiang/homelab-platform.git .
git fetch origin
git switch main
```

若目录已存在：

```bash
git fetch origin
git pull --ff-only
```

### 2. 生成本地 `.env`（`umask 077`）

使用 `umask 077` 创建权限为 `0600` 的 `.env` 并生成强随机密钥：

```bash
cd /opt/homelab-platform/services/langfuse
umask 077
cp .env.example .env
chmod 600 .env
```

按以下方式生成所需随机值（其中 Postgres 凭据建议采用 `openssl rand -hex 24`，避免特殊符号影响连接串解析）：

```bash
echo "NEXTAUTH_SECRET=$(openssl rand -base64 32)"
echo "SALT=$(openssl rand -base64 32)"
echo "ENCRYPTION_KEY=$(openssl rand -hex 32)"
echo "POSTGRES_CRED=$(openssl rand -hex 24)"
echo "CLICKHOUSE_CRED=$(openssl rand -hex 24)"
echo "REDIS_CRED=$(openssl rand -hex 24)"
echo "MINIO_CRED=$(openssl rand -hex 24)"
```

编辑 `.env`（`nano .env`）填入上述生成值，确认 `NEXTAUTH_URL=https://langfuse.home.0xlion.com`。`.env` 不提交到 Git，同时将 `ENCRYPTION_KEY`、`SALT` 等核心凭据备份至离线密码管理器。

### 3. 校验与启动服务

```bash
cd /opt/homelab-platform/services/langfuse
docker compose config
docker compose up -d
docker compose ps
```

预期：`postgres`、`clickhouse`、`redis`、`minio` 均进入 `healthy` 状态，随后 `langfuse-web` 与 `langfuse-worker` 保持稳定 `Up` 状态（首次启动需要数十秒执行数据库与 ClickHouse 迁移）。

### 4. 反代与内网 DNS 检查

`services/reverse-proxy/Caddyfile` 已包含 `langfuse.home.0xlion.com -> 192.168.5.27:3000` 与 `http://langfuse.tools.home -> 192.168.5.27:3000`：

1. 在 `lxc-nginx-01`（`192.168.5.21`）拉取最新配置并校验/重载 Caddy：
   ```bash
   cd /opt/homelab-platform/services/reverse-proxy
   docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```
2. 在 `lxc-adguard-01`（`192.168.5.26`）确认已有或新增兼容内网 DNS 重写：
   ```text
   langfuse.tools.home -> 192.168.5.21
   ```
   （`*.home.0xlion.com` 已通过 Cloudflare 灰云通配符 A 记录指向 `192.168.5.21`。）

### 5. （可选）接入基础监控

如需纳入 `lxc-monitor-01` 主机监控，在 `lxc-langfuse-01` 安装 `prometheus-node-exporter` 并仅放行 `192.168.5.22` 访问 `9100/tcp`：

```bash
sudo apt update && sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
curl -fsS http://127.0.0.1:9100/metrics >/dev/null
```

## 验证步骤

### 1. 容器状态与日志检查

```bash
cd /opt/homelab-platform/services/langfuse
docker compose ps
docker compose logs --tail=100 langfuse-web langfuse-worker clickhouse postgres
```

失败判定：任一容器频繁重启、ClickHouse OOM、`langfuse-web` 数据库迁移报错或环境变量缺失退出。

### 2. `/api/public/health` 健康检查

在 `lxc-langfuse-01` 本机执行：

```bash
curl -fsS http://127.0.0.1:3000/api/public/health
```

预期返回 HTTP `200` 及正常健康状态 JSON（如 `{"status":"OK",...}`）。同时检查内存占用是否稳定在 6GB 安全范围内：

```bash
docker stats --no-stream
free -h
```

### 3. HTTPS 访问与初始化验证

在管理电脑或接入 Tailscale 的终端访问：

```text
https://langfuse.home.0xlion.com
```

验证：

- TLS 证书正常（Let's Encrypt `*.home.0xlion.com`），无证书告警
- 完成首个管理员账号注册、创建 Organization 与 Project
- 在 Project Settings 生成一对 API Keys（`pk-lf-...` 与 `sk-lf-...`）

### 4. OTLP 联通测试

在 `vm-agent-01`（或管理电脑）生成 Basic Auth Header 并测试 `/api/public/otel/v1/traces` 端点连通性：

```bash
AUTH_TOKEN=$(echo -n "pk-lf-你的公钥:sk-lf-你的私钥" | base64 -w0)

# 验证鉴权与端点可达（空 protobuf payload 在认证通过后应返回 HTTP 200）
curl -i -X POST \
  -H "Authorization: Basic ${AUTH_TOKEN}" \
  -H "Content-Type: application/x-protobuf" \
  http://192.168.5.27:3000/api/public/otel/v1/traces
```

同时通过反代域名验证（`https://langfuse.home.0xlion.com/api/public/otel/v1/traces`），随后配置 Agent 环境变量（`OTEL_EXPORTER_OTLP_PROTOCOL="http/protobuf"`、`OTEL_EXPORTER_OTLP_ENDPOINT`、`OTEL_EXPORTER_OTLP_HEADERS`）并触发一次真实对话/工具调用，确认在 Langfuse UI 的 `Traces` 页面能看到完整链路与耗时明细。

### 5. 重启恢复验证

```bash
sudo reboot
```

LXC 重启恢复后执行：

```bash
cd /opt/homelab-platform/services/langfuse
docker compose ps
curl -fsS http://127.0.0.1:3000/api/public/health
```

预期：全部 6 个容器自动拉起并恢复健康，`/api/public/health` 返回 `200`。

### 6. 备份覆盖确认

确认以下 4 个持久化卷已纳入 PVE LXC 备份范围：

```bash
docker volume ls | grep langfuse
docker volume inspect \
  langfuse_postgres_data \
  langfuse_clickhouse_data \
  langfuse_clickhouse_logs \
  langfuse_minio_data
```

同时确认本地 `.env` 已做离线加密留存。

## 回滚步骤

### 快速停服

```bash
cd /opt/homelab-platform/services/langfuse
docker compose down
```

### 配置与入口回滚

1. 如需摘除反代入口，在 `lxc-nginx-01` 注释 `services/reverse-proxy/Caddyfile` 中 `langfuse` 相关规则并重载 Caddy。
2. 如需回退仓库修改：
   ```bash
   cd /opt/homelab-platform
   git status
   git switch main
   git pull --ff-only
   ```
3. 如 LXC 环境或数据状态异常，在 PVE 恢复上线前快照：
   ```text
   pre-langfuse-v1
   ```
4. 在 `vm-agent-01` 与开发终端取消 `OTEL_EXPORTER_OTLP_*` 环境变量即可停止 Trace 上报。

## 上线记录模板

```markdown
## HomeLab Validation

- Date:
- Operator:
- Host: lxc-langfuse-01 / 192.168.5.27
- Git commit:
- Snapshot: pre-langfuse-v1
- Compose config: pass/fail
- All 6 containers healthy: pass/fail
- Healthcheck (/api/public/health): pass/fail
- HTTPS UI (https://langfuse.home.0xlion.com): pass/fail
- OTLP ingest test (UI trace visible): pass/fail
- Memory footprint (free -h / docker stats):
- Reboot recovery: pass/fail
- Backup coverage (4 volumes + offline .env): pass/fail
- Issues:
- Follow-ups:
```
