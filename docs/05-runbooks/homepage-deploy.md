# Homepage 上线 Runbook（HomeLab 统一导航入口）

## 目标

在独立 LXC `lxc-homepage-01` 上部署 `services/homepage`，上线 HomeLab 统一导航与 Quick Launch 检索入口（`home.tools.home`），并满足“支持外网穿透仅暴露 Homepage、同时不暴露其他内网服务”的安全隔离基线。

## 适用范围

- 服务：Homepage（`ghcr.io/gethomepage/homepage:v2.9.1`）
- Host：`lxc-homepage-01`
- IP：`192.168.5.24`
- Zone：`tools`
- 内网 URL：`home.tools.home`
- 代码目录：`services/homepage/`

本次包含：独立 LXC 部署、全分区服务目录聚合与 Quick Launch 检索、只读 `siteMonitor` 在线状态检测、`node_exporter` 接入、外网穿透安全基线与前置鉴权方案。

本次不包含：将 OpenWrt / Grafana / PVE 等其他内网服务暴露到公网、Docker Socket 集成、SSO 平台（Authelia / Keycloak）部署。

## 安全基线（上线必检）

由于 `lxc-homepage-01` 可能会通过内网穿透对外网可达，必须严格落实以下边界：

1. **独立 LXC 隔离**：不与 `lxc-nginx-01` 或 `lxc-monitor-01` 混部；即使入口暴露面异常，故障域也仅限于无状态的 `lxc-homepage-01`。
2. **最小权限运行**：
   - 不挂载 `/var/run/docker.sock`。
   - `services/homepage/config/` 以 `:ro` 只读方式挂载，避免容器篡改 Git 配置。
   - 容器以非 root（`PUID/PGID=1000`）运行，并启用 `no-new-privileges:true`。
3. **出站网络收口**：
   - 严格禁止 `192.168.5.24 -> mgmt`（`192.168.5.1` 主路由、`192.168.5.10` PVE）与 `192.168.5.24 -> ai`（`192.168.5.80-89`）。
   - `mgmt` 与 `ai` 区条目仅作为浏览器跳转链接，不配置服务端 `siteMonitor` 或 API Widget。
4. **外网入口强制前置鉴权**：
   - Homepage 默认无强制登录；**禁止无鉴权直接公网穿透**。
   - 必须通过 Cloudflare Access / Nginx Basic Auth / VPN 等前置认证后再放行外部访问。
5. **Host 白名单校验**：
   - 通过本机 `.env` 显式配置 `HOMEPAGE_ALLOWED_HOSTS`（禁止使用 `*` 通配符对接公网）。

## 上线前准备

### 1. 准备 LXC

在 PVE 中创建非特权 LXC `lxc-homepage-01`：

- IP：`192.168.5.24/24`，网关 `192.168.5.1`，DNS `192.168.5.21`（AdGuard Home）
- 资源：1 vCPU / 512MB RAM / 8GB Disk（如后续启用大量实时 Widget，可按需调整至 1GB RAM）
- 网络：`tools` 区
- 启用 LXC 嵌套特性（`nesting=1`）以运行 Docker
- 完成基础初始化（时区 `Asia/Shanghai`、SSH Key 登录、禁用密码登录、安装 Docker & Docker Compose plugin）

检查命令：

```bash
hostnamectl
ip addr
docker version
docker compose version
```

### 2. 上线前快照

在 PVE 为 `lxc-homepage-01` 创建快照：

```text
pre-homepage-v1
```

快照失败时停止上线。

## 部署步骤

### 1. 获取代码

在 `lxc-homepage-01` 上执行：

```bash
sudo mkdir -p /opt/homelab-platform
sudo chown "$USER:$USER" /opt/homelab-platform
cd /opt/homelab-platform
```

首次部署：

```bash
git clone https://github.com/laiwenqiang/homelab-platform.git .
git fetch origin
git switch main
```

（若 PR 尚未合并，先切换至对应分支验证。）

### 2. 配置本地环境变量

```bash
cd /opt/homelab-platform/services/homepage
umask 077
cp .env.example .env
chmod 600 .env
nano .env
```

按需确认 `.env` 中的配置项：

- `HOMEPAGE_ALLOWED_HOSTS`：逗号分隔、无空格。
  - 仅内网：`home.tools.home,192.168.5.24:3000`
  - 叠加外网穿透域名：`home.tools.home,192.168.5.24:3000,home.example.com`
- 可选 Widget 凭据（`HOMEPAGE_VAR_*`）：默认留空即可正常启动；后续启用 OpenWrt / AdGuard / Grafana 实时卡片时再填入**最小只读凭据**。

`.env` 不提交到 Git。

### 3. 校验并启动服务

```bash
docker compose config
docker compose up -d
docker compose ps
```

预期：`homepage` 容器处于 `running (healthy)` 状态。

### 4. 接入基础监控（node_exporter）

在 `lxc-homepage-01` 安装 `prometheus-node-exporter`（目标已登记在 `services/monitoring/prometheus/targets/node-exporter.yml`）：

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
curl -fsS http://127.0.0.1:9100/metrics >/dev/null
```

防火墙仅放行 `lxc-monitor-01`（`192.168.5.22`）访问 `192.168.5.24:9100/tcp`。

### 5. 防火墙出站收口（建议在 PVE Firewall 配置）

针对 `lxc-homepage-01`（`192.168.5.24`）：

- **放行入站**：
  - `192.168.5.20`（`lxc-nginx-01`）-> `3000/tcp`
  - `192.168.5.22`（`lxc-monitor-01`）-> `9100/tcp`
  - `192.168.5.11`（管理电脑）-> `22/tcp`、`3000/tcp`（排障）
- **限制出站**：
  - `DROP` `192.168.5.24 -> 192.168.5.1/32`（主路由管理口，仅保留必要网关路由/DNS）
  - `DROP` `192.168.5.24 -> 192.168.5.10/32`（PVE 管理口 `8006/tcp`、`22/tcp`）
  - `DROP` `192.168.5.24 -> 192.168.5.80/29`（`ai` 高风险区）
  - `ACCEPT` 仅 `tools` / `lab` 区被探测服务的 HTTP/HTTPS 端口及内网 DNS（`192.168.5.21:53`）

## 内网反代与外网访问方案

### 1. 内网统一入口

在 `lxc-adguard-01` 配置 DNS 重写：

```text
home.tools.home -> 192.168.5.20
```

在 `lxc-nginx-01` 配置反向代理，透传原始 `Host` 头以通过 `HOMEPAGE_ALLOWED_HOSTS` 校验：

```nginx
server {
    listen 80;
    server_name home.tools.home;

    location / {
        proxy_pass http://192.168.5.24:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 2. 外网访问方案（二选一或组合使用）

#### 方案 A：仅穿透 Homepage（不暴露其他 HomeLab 服务）

适用场景：外网无须连 VPN 即可检索目录、使用公网书签并查看内网服务只读状态灯；点击 OpenWrt / Grafana 等内网链接时仍无法直连（符合“其他服务不对外暴露”的目标）。

- **推荐实现：Cloudflare Tunnel + Cloudflare Access**
  1. 仅将 `http://192.168.5.24:3000` 映射到单一外部域名（如 `home.example.com`），不映射任何其他内网服务。
  2. 在 Cloudflare Zero Trust 为 `home.example.com` 配置 Access Policy（如邮箱 OTP / GitHub 登录白名单），拦截所有未认证请求。
  3. 在 `lxc-homepage-01` 的 `.env` 中将 `home.example.com` 加入 `HOMEPAGE_ALLOWED_HOSTS` 并重启容器。
- **备选实现：frp + 反代 Basic Auth**
  1. 仅转发 `192.168.5.24:3000` 到公网 HTTPS 入口。
  2. 在公网侧 Nginx/Caddy 启用 TLS + `auth_basic`（或后续接入 Authelia SSO），严禁明文 HTTP 暴露。

#### 方案 B：私人 VPN（WireGuard / Tailscale，推荐作为完整访问方案）

- 外部设备连入 VPN 后使用内网 DNS（`192.168.5.21`），直接访问 `http://home.tools.home`。
- 所有服务（含 Homepage）公网零暴露，且从 Homepage 点击 OpenWrt、Grafana、LobeChat 等内网服务链接均可正常打开。
- 可与方案 A 共存：平时看状态走方案 A，需要进入内网服务操作时开启 VPN。

## 验证步骤

### 1. 容器状态与健康检查

```bash
cd /opt/homelab-platform/services/homepage
docker compose ps
docker compose logs --tail=100 homepage
curl -fsS http://127.0.0.1:3000/api/healthcheck
```

### 2. Host 白名单校验

```bash
# 允许的 Host 应返回 200
curl -fsS -o /dev/null -w "%{http_code}\n" -H "Host: home.tools.home" http://127.0.0.1:3000/

# 未在白名单内的 Host 应被拒绝（非 200）
curl -s -o /dev/null -w "%{http_code}\n" -H "Host: untrusted.example.invalid" http://127.0.0.1:3000/
```

### 3. 页面功能与检索验证

在管理电脑打开 `http://home.tools.home`：

- 确认 4 个分区（网络与基础设施、日常工具、实验与 AI、管理平面）及书签正常渲染。
- 直接键入 `WRT`、`Grafana`、`DNS`、`PVE` 验证 Quick Launch 实时模糊检索（含中文描述匹配）。
- 确认已上线的 `tools` / `lab` 服务状态灯正常显示；`mgmt` 与 `ai` 区不触发服务端探测。

### 4. 安全边界验证

- 若已配置外网穿透：在无痕窗口访问公网域名，确认**必须经过前置认证**才能看到 Homepage 页面；确认无法通过公网直接访问 Grafana / OpenWrt / PVE。
- 在 `lxc-homepage-01` 上确认无法访问 PVE `192.168.5.10:8006`（防火墙生效）。

### 5. 重启恢复与监控验证

```bash
sudo reboot
```

LXC 重启后确认：

- `docker compose ps` 中 `homepage` 自动拉起并 `healthy`。
- 在 `lxc-monitor-01` 上执行：
  ```bash
  docker compose exec prometheus promtool query instant http://localhost:9090 'up{instance="lxc-homepage-01"}'
  ```
  预期返回 `1`。

### 6. 备份确认

- 配置变更全部托管在 Git（`services/homepage/`）。
- 确认 `lxc-homepage-01` 已纳入 PVE 定期备份，本地 `.env` 已离线妥善留存。

## 回滚步骤

### 快速停服

```bash
cd /opt/homelab-platform/services/homepage
docker compose down
```

### 配置或环境回滚

1. 如 YAML 配置异常：
   ```bash
   cd /opt/homelab-platform
   git status
   git switch main
   git pull --ff-only
   cd services/homepage && docker compose up -d
   ```
2. 如外网入口存在安全风险：立即在 Cloudflare Tunnel / frp 侧停用对应路由规则，切断公网入口（内网访问不受影响）。
3. 如 LXC 环境异常：在 PVE 恢复快照 `pre-homepage-v1`。

## 上线记录模板

```markdown
## HomeLab Validation

- Date:
- Operator:
- Host: lxc-homepage-01 / 192.168.5.24
- Git commit:
- Snapshot: pre-homepage-v1
- Compose config: pass/fail
- Healthcheck (/api/healthcheck): pass/fail
- Host allowlist check: pass/fail
- Internal URL (home.tools.home): pass/fail
- Quick Launch search: pass/fail
- External access & pre-auth (if enabled): pass/fail/n.a.
- Firewall isolation (deny mgmt/ai): pass/fail
- Prometheus node_exporter target: pass/fail
- Reboot recovery: pass/fail
- Issues:
- Follow-ups:
```
