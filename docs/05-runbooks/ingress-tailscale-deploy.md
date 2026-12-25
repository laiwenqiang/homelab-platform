# 统一入口与私有外网网关上线 Runbook（Caddy + AdGuard Home + Tailscale）

## 目标

端到端完成 HomeLab 统一反代入口（`lxc-nginx-01` / Caddy + Cloudflare DNS-01 通配符 HTTPS）、内网 DNS（`lxc-adguard-01` / AdGuard Home）与私有外网网关（`lxc-tailscale-01` / Tailscale Subnet Router）的部署上线，并以 Grafana（`https://grafana.home.0xlion.com`，兼容 `http://grafana.tools.home`）作为首个贯通内网与外网（4G/5G）的业务服务完成验证。

## 适用范围

| 组件 | Host | IP | Zone | 部署方式 | 角色 |
|---|---|---|---|---|---|
| 反向代理 | `lxc-nginx-01`（CTID `1026`） | `192.168.5.21` | `tools` | Docker Compose（Caddy + CF DNS-01） | 统一 HTTP/HTTPS 反代入口（`*.home.0xlion.com` / `*.tools.home`） |
| 内网 DNS | `lxc-adguard-01`（CTID `1021`） | `192.168.5.26` | `tools` | Docker Compose（AdGuard Home） | 内网域名重写（`*.tools.home -> 192.168.5.21`） |
| 外网网关 | `lxc-tailscale-01` | `192.168.5.25` | `tools` | `systemd`（官方 Tailscale） | Subnet Router + Split DNS 私有外网接入 |
| 首个验证业务 | `lxc-monitor-01` | `192.168.5.22` | `tools` | Docker Compose（已上线） | Grafana 目标后端 `http://192.168.5.22:3000` |

本次包含：

- `lxc-nginx-01`（CTID `1026`）、`lxc-adguard-01`（CTID `1021`）、`lxc-tailscale-01` 的部署与自启动验证
- Cloudflare Option A 灰云通配符 A 记录（`*.home.0xlion.com -> 192.168.5.21`）与 Caddy DNS-01 自动 HTTPS 签发
- Grafana 域名反代映射：`https://grafana.home.0xlion.com`（及 legacy `grafana.tools.home`）`-> 192.168.5.21 -> http://192.168.5.22:3000`
- Tailscale 最小权限 ACL、`/32` 路由通告与 `tools.home` Split DNS 配置
- 三台新 LXC 接入 `prometheus-node-exporter` 监控（`up=1`）
- 外网（4G/5G）业务可达性与 `mgmt` / `ai` 隔离验证

本次不包含：Tailscale Funnel、Authelia/Keycloak SSO、其他业务批量迁移。

## 安全基线（上线必检）

开始部署前必须确认以下安全边界：

1. **宿主机零业务**：严禁在 `pve-01`（`192.168.5.10`）宿主机安装 Caddy、AdGuard Home 或 Tailscale。
2. **最小路由暴露**：`lxc-tailscale-01` 仅通告 `192.168.5.21/32` 与 `192.168.5.26/32` 两条主机路由，严禁通告 `192.168.5.0/24` 整网段。
3. **默认拒绝 ACL**：Tailscale ACL 必须显式配置默认拒绝策略，仅放行 `autogroup:admin` 访问 `192.168.5.21:80,443` 和 `192.168.5.26:53`；严禁包含 `192.168.5.10`（`mgmt`）与 `192.168.5.80-89`（`ai`）。
4. **网关高可用与防公网暴露**：`lxc-tailscale-01` 必须绑定 `tag:homelab-gateway` 并关闭 **Key Expiry**；严禁对内网服务开启 **Tailscale Funnel**。
5. **凭据不入库**：`CF_API_TOKEN`、AdGuard 初始化密码、本机 `.env` 与 Tailscale Auth Key 严禁提交 Git。

## 上线前准备

### 1. 准备三台非特权 Debian 12 LXC

在 PVE 中确认以下三台 LXC 已按规划创建（网关 `192.168.5.1`）：

| Host | IP | 规格（vCPU / RAM / Disk） | 特性要求 |
|---|---|---|---|
| `lxc-nginx-01`（CTID `1026`） | `192.168.5.21/24` | 1 vCPU / 512MB RAM / 8GB Disk | `nesting=1`，已安装 Docker & Compose plugin |
| `lxc-adguard-01`（CTID `1021`） | `192.168.5.26/24` | 1 vCPU / 512MB RAM / 8GB Disk | `nesting=1`，已安装 Docker & Compose plugin |
| `lxc-tailscale-01` | `192.168.5.25/24` | 1 vCPU / 256MB RAM / 4GB Disk | 宿主机放行 `/dev/net/tun`（无需 Docker） |

### 2. 为 `lxc-tailscale-01` 放行 `/dev/net/tun`

在 `pve-01` 宿主机编辑 `/etc/pve/lxc/<ctid>.conf`（`<ctid>` 替换为 `lxc-tailscale-01` 的 CT ID），追加：

```ini
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

重启该 LXC 并验证设备节点已就绪：

```bash
pct reboot <ctid>
pct exec <ctid> -- ls -l /dev/net/tun
```

预期输出包含字符设备 `crw-rw-rw- ... /dev/net/tun`。

### 3. 基础环境检查

分别在对应 LXC 执行基础检查：

```bash
# 通用检查（三台均执行）
hostnamectl
ip addr

# lxc-nginx-01 与 lxc-adguard-01 额外检查 Docker
docker version
docker compose version
```

### 4. 上线前快照

在 `pve-01` 分别对三台 LXC 创建上线前快照，任意快照失败时立即停止上线：

- `lxc-nginx-01`：`pre-ingress-v1`
- `lxc-adguard-01`：`pre-adguard-v1`
- `lxc-tailscale-01`：`pre-tailscale-v1`

---

## 阶段一：部署反代（Caddy）与内网 DNS（AdGuard Home）

### 0. 配置 Cloudflare DNS（Option A）

在 Cloudflare 控制台为 `0xlion.com` 配置：

1. **灰云通配符 A 记录（DNS Only，关闭橙云代理）**：
   - Type: `A`
   - Name: `*.home`（解析为 `*.home.0xlion.com`）
   - IPv4 address: `192.168.5.21`
   - Proxy status: **DNS only（灰云）**
2. **创建最小权限 API Token**：仅授予 `0xlion.com` Zone 的 `Zone:DNS:Edit` 与 `Zone:Zone:Read` 权限，供 Caddy DNS-01 自动签发 `*.home.0xlion.com` 证书使用。

### 1. 在 `lxc-nginx-01` 部署 Caddy 反代

登录 `lxc-nginx-01`（`192.168.5.21`，CTID `1026`），拉取仓库并进入反代服务目录：

```bash
sudo mkdir -p /opt/homelab-platform
sudo chown "$USER:$USER" /opt/homelab-platform
cd /opt/homelab-platform
git clone https://github.com/laiwenqiang/homelab-platform.git .
# 若目录已存在，改用：git fetch origin && git pull --ff-only
```

按 `services/reverse-proxy/README.md` 准备本地 `.env` 并写入 `CF_API_TOKEN`，检查 `Caddyfile`（确认已包含 `*.home.0xlion.com` DNS-01 规则及 `http://grafana.tools.home`、`http://proxy.tools.home`），构建并启动 Caddy（容器名 `ingress-caddy`）：

```bash
cd /opt/homelab-platform/services/reverse-proxy
umask 077 && cp .env.example .env && chmod 600 .env
# 编辑 .env 填入真实的 CF_API_TOKEN
docker compose config
docker compose up -d --build
docker compose ps
docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
docker compose logs --tail=100 caddy
```

本机验证 Caddy 健康检查与 Grafana HTTPS/HTTP 反代转发：

```bash
curl -fsS --resolve proxy.home.0xlion.com:443:127.0.0.1 https://proxy.home.0xlion.com/healthz
curl -fsS -o /dev/null -w "%{http_code}\n" --resolve grafana.home.0xlion.com:443:127.0.0.1 https://grafana.home.0xlion.com/api/health
curl -fsS -H "Host: proxy.tools.home" http://127.0.0.1/healthz
curl -fsS -o /dev/null -w "%{http_code}\n" -H "Host: grafana.tools.home" http://127.0.0.1/api/health
```

预期 `/healthz` 返回 `ok`，`/api/health` 返回 HTTP 状态码 `200`，且日志显示 `*.home.0xlion.com` 证书签发成功。

> 同步确认 `lxc-monitor-01` 上的 `services/monitoring/docker-compose.yml` 已配置 `GF_SERVER_ROOT_URL: https://grafana.home.0xlion.com/`（如未更新则 `git pull && docker compose up -d` 重建 Grafana 容器）。

### 2. 在 `lxc-adguard-01` 部署 AdGuard Home

登录 `lxc-adguard-01`（`192.168.5.26`，CTID `1021`），拉取仓库并进入 DNS 服务目录：

```bash
sudo mkdir -p /opt/homelab-platform
sudo chown "$USER:$USER" /opt/homelab-platform
cd /opt/homelab-platform
git clone https://github.com/laiwenqiang/homelab-platform.git .
```

按 `services/adguard/README.md` 先检查 53 端口是否被 `systemd-resolved` 占用（`ss -tulnp | grep ':53 '`），若被占用先通过 `DNSStubListener=no` 释放 53 端口，再校验并启动 AdGuard Home（容器名 `dns-adguard`）：

```bash
cd /opt/homelab-platform/services/adguard
docker compose config
docker compose up -d
docker compose ps
```

完成初始化与 DNS 重写配置：

1. 在管理电脑浏览器打开 `http://192.168.5.26:3000` 完成首次初始化向导（管理界面监听端口设为 `80`，DNS 监听端口设为 `53`，设置管理员账号与强凭据）。
2. 初始化完成后，按 `services/adguard/README.md` 建议移除/注释 `docker-compose.yml` 中的 `3000:3000/tcp` 临时端口映射并执行 `docker compose up -d` 收口端口。
3. 登录 `http://192.168.5.26` 进入 **过滤器 -> DNS 重写（DNS rewrites）**，添加规则将 `*.tools.home` 与 `grafana.tools.home` 解析到反代入口 `192.168.5.21`（可选同步追加 `*.home.0xlion.com -> 192.168.5.21` 作为本地加速）。
4. 确认上游 DNS（如 `223.5.5.5` / `119.29.29.29` 或路由器上游）可用，并（可选）在主路由器 DHCP 中将客户端首选 DNS 调整为 `192.168.5.26`。

### 3. 阶段一内网端到端验证

在管理电脑（DNS 指向 `192.168.5.26`，或先用 `dig`/`nslookup` 指定服务器）执行：

```bash
dig @192.168.5.26 grafana.home.0xlion.com +short
dig @192.168.5.26 grafana.tools.home +short
curl -fsS -o /dev/null -w "%{http_code}\n" https://grafana.home.0xlion.com/api/health
curl -fsS -o /dev/null -w "%{http_code}\n" -H "Host: grafana.tools.home" http://192.168.5.21/api/health
```

预期：

- `dig` 均返回 `192.168.5.21`
- `curl` 返回 `200`（且 `https://grafana.home.0xlion.com` TLS 证书有效、无浏览器安全告警）
- 在管理电脑浏览器访问 `https://grafana.home.0xlion.com`（及兼容地址 `http://grafana.tools.home`），可打开 Grafana 登录页、正常登录并查看 Prometheus 数据面板。

阶段一未通过前，不得进入阶段二。

---

## 阶段二：部署 `lxc-tailscale-01` 并完成外网与隔离验证

### 1. 开启内核转发

登录 `lxc-tailscale-01`（`192.168.5.25`），开启 IPv4 转发：

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null
net.ipv4.ip_forward = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
sysctl net.ipv4.ip_forward
```

预期输出 `net.ipv4.ip_forward = 1`。

### 2. 安装并启动官方 Tailscale

```bash
. /etc/os-release
curl -fsSL "https://pkgs.tailscale.com/stable/debian/${VERSION_CODENAME}.noarmor.gpg" | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL "https://pkgs.tailscale.com/stable/debian/${VERSION_CODENAME}.tailscale-keyring.list" | sudo tee /etc/apt/sources.list.d/tailscale.list >/dev/null
sudo apt update
sudo apt install -y tailscale
sudo systemctl enable --now tailscaled
sudo systemctl status tailscaled --no-pager
```

### 3. 配置 Tailscale ACL 与注册 Subnet Router

1. 在 Tailscale Admin Console -> **Access Controls** 导入仓库模板 `services/tailscale/policy.example.hujson` 的全部内容并保存（确保已包含 `tagOwners`、`autoApprovers.routes` 与默认拒绝 `acls`）。
2. 在 `lxc-tailscale-01` 上线网关节点，仅通告反代与 DNS 两个 `/32` 路由：

```bash
sudo tailscale up \
  --advertise-routes=192.168.5.21/32,192.168.5.26/32 \
  --advertise-tags=tag:homelab-gateway \
  --accept-dns=false
```

按终端输出的认证 URL 在浏览器完成登录授权，然后检查本机状态：

```bash
tailscale status
```

### 4. 在 Tailscale Admin Console 完成收口配置

1. **核对路由与关闭 Key Expiry**：进入 **Machines** -> 找到 `lxc-tailscale-01`：
   - 确认 **Subnets** 仅显示并批准了 `192.168.5.21/32` 和 `192.168.5.26/32`（若未自动批准，手动勾选 Approve 仅此两条）。
   - 在节点右侧菜单点击 **Disable key expiry**。
2. **配置 Split DNS**：进入 **DNS -> Nameservers -> Add nameserver -> Custom**：
   - 填入 `192.168.5.26`
   - 开启 **Split DNS**，仅填入域名 `tools.home`
   - 确认未开启全局 Override local DNS（`*.home.0xlion.com` 通过 Cloudflare 灰云 A 记录公网解析到 `192.168.5.21`）。

### 5. 外网可达性与隔离验证（手机 4G/5G 实测）

使用一台不在家庭局域网内的设备（如**手机关闭 Wi-Fi，仅使用 4G/5G 蜂窝网络**），打开并登录属于 `autogroup:admin` 的 Tailscale 客户端：

1. **业务可达性验证**：
   - 在手机浏览器访问 `https://grafana.home.0xlion.com`（以及兼容地址 `http://grafana.tools.home`）
   - 预期：TLS 证书受信任、可打开 Grafana 登录页、正常登录并加载节点监控面板。
2. **安全隔离验证（必检）**：
   - 尝试访问 PVE 管理面 `https://192.168.5.10:8006` -> 预期：**超时或连接被拒绝（不可达）**。
   - 尝试访问主路由 `http://192.168.5.1` -> 预期：**不可达**。
   - 尝试访问 AI 区节点 `http://192.168.5.81`（或 `ssh 192.168.5.81`） -> 预期：**不可达**。
   - 尝试绕过反代直连 Grafana 原生端口 `http://192.168.5.22:3000` -> 预期：**不可达**（仅反代 `192.168.5.21:80,443` 放行）。

---

## 可观测接入（node_exporter）

目标已预先登记在 `services/monitoring/prometheus/targets/node-exporter.yml`。分别在 `lxc-nginx-01`（`.21`）、`lxc-adguard-01`（`.26`）、`lxc-tailscale-01`（`.25`）安装 `prometheus-node-exporter`：

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
curl -fsS http://127.0.0.1:9100/metrics >/dev/null
```

如对应 LXC 启用了防火墙，仅允许 `lxc-monitor-01`（`192.168.5.22`）访问 `9100/tcp`。

在 `lxc-monitor-01` 上确认三台主机的 Prometheus 采集状态均为 `up=1`：

```bash
cd /opt/homelab-platform/services/monitoring
docker compose exec prometheus promtool query instant http://localhost:9090 'up{instance=~"lxc-nginx-01|lxc-adguard-01|lxc-tailscale-01"}'
```

预期三个实例返回结果均为 `1`。

---

## 重启恢复验证

依次重启三台 LXC，验证宿主与服务开机自启能力：

```bash
sudo reboot
```

待三台 LXC 恢复运行后核查：

1. `lxc-nginx-01`（`.21`）与 `lxc-adguard-01`（`.26`）：`docker compose ps` 中容器自动恢复为 `running`/`healthy`。
2. `lxc-tailscale-01`（`.25`）：`systemctl is-active tailscaled` 为 `active`，`tailscale status` 正常在线并继续通告两条 `/32` 路由。
3. Prometheus 查询 `up{instance=~"lxc-nginx-01|lxc-adguard-01|lxc-tailscale-01"}` 全为 `1`。
4. 手机 4G/5G 重新打开 `https://grafana.home.0xlion.com`（及 `http://grafana.tools.home`）仍可正常访问。

---

## 回滚步骤

### 1. 仅切断外网入口（最快速止血，内网不受影响）

在 `lxc-tailscale-01` 执行：

```bash
sudo tailscale down --reset
sudo systemctl disable --now tailscaled
```

同时在 Tailscale Admin Console 撤销路由批准或禁用节点。

### 2. 回滚反代或内网 DNS（阶段一）

- 在 `lxc-nginx-01` 停服或切回旧版配置：
  ```bash
  cd /opt/homelab-platform/services/reverse-proxy
  docker compose down
  ```
- 在 `lxc-adguard-01` 停服，并将终端/路由器 DHCP DNS 恢复为默认网关 `192.168.5.1`：
  ```bash
  cd /opt/homelab-platform/services/adguard
  docker compose down
  ```

### 3. 彻底回滚至上线前快照

在 PVE 宿主机或 Web UI 将异常节点恢复到上线前快照：

- `lxc-nginx-01` -> `pre-ingress-v1`
- `lxc-adguard-01` -> `pre-adguard-v1`
- `lxc-tailscale-01` -> `pre-tailscale-v1`

---

## 上线记录模板

上线完成后，在 PR 或运维记录中补充以下验证结果：

```markdown
## HomeLab Validation

- Date:
- Operator:
- Hosts: lxc-nginx-01 (192.168.5.21, CTID 1026), lxc-adguard-01 (192.168.5.26, CTID 1021), lxc-tailscale-01 (192.168.5.25)
- Target Service: https://grafana.home.0xlion.com (legacy: grafana.tools.home) -> 192.168.5.22:3000
- Git commit:
- Snapshots: pre-ingress-v1, pre-adguard-v1, pre-tailscale-v1
- Stage 1 (Cloudflare *.home.0xlion.com -> .21 & Caddy DNS-01 cert): pass/fail
- Stage 1 (Caddy compose & health): pass/fail
- Stage 1 (AdGuard DNS rewrite grafana.tools.home -> .21): pass/fail
- Stage 1 (LAN access https://grafana.home.0xlion.com): pass/fail
- Stage 2 (/dev/net/tun & ip_forward=1): pass/fail
- Stage 2 (Tailscale /32 routes & key expiry disabled): pass/fail
- Stage 2 (Split DNS tools.home -> .26 & ACL applied): pass/fail
- Stage 2 (WAN 4G/5G access https://grafana.home.0xlion.com): pass/fail
- Security Isolation (deny .10:8006 / .1 / .80-89 / .22:3000): pass/fail
- Prometheus node_exporter targets (up=1 for .21/.26/.25): pass/fail
- Reboot recovery (.21/.26/.25): pass/fail
- Issues:
- Follow-ups:
```
