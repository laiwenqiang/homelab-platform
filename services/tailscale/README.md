# Tailscale 私有外网网关（Subnet Router）

## 目标

在独立轻量非特权 LXC `lxc-tailscale-01` 上运行官方 Tailscale 客户端，作为 HomeLab 的 Subnet Router 仅暴露反代入口（`192.168.5.21/32`）与内网 DNS（`192.168.5.26/32`），配合 Split DNS 与最小权限 ACL 实现“公网零暴露、内外网域名一致”的外网安全接入。

- Host：`lxc-tailscale-01`
- IP：`192.168.5.25`
- Zone：`tools`
- Deploy：`systemd`（Debian LXC 安装官方 Tailscale apt 源）
- 规格：1 vCPU / 256MB RAM / 4GB Disk（非特权 LXC）

## 架构与流量路径

```text
外网设备（手机 / 笔记本，已登录 Tailscale）
  ├── DNS 查询 *.home.0xlion.com ──(Cloudflare 灰云 A 记录)──▶ 返回 192.168.5.21
  ├── DNS 查询 *.tools.home ──────(Split DNS)──▶ 192.168.5.26:53 (lxc-adguard-01) -> 返回 192.168.5.21
  └── HTTP/HTTPS 流量 ────────────(Subnet Route)─▶ 192.168.5.21:80/443 (lxc-nginx-01 / Caddy)
                                                      └── 内网反代至对应业务（如 192.168.5.22:3000 Grafana）
```

## 部署

完整端到端上线流程见 `docs/05-runbooks/ingress-tailscale-deploy.md`；以下为网关节点配置要点。

### 1. PVE 宿主机放行 `/dev/net/tun`

非特权 LXC 默认无法访问 `/dev/net/tun`，需在 `pve-01` 宿主机编辑 `/etc/pve/lxc/<ctid>.conf`（`<ctid>` 替换为 `lxc-tailscale-01` 的 CT ID）：

```ini
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
```

重启 LXC 后确认设备节点存在：

```bash
pct reboot <ctid>
pct exec <ctid> -- ls -l /dev/net/tun
```

### 2. 开启内核 IPv4 转发

在 `lxc-tailscale-01` 内配置 `net.ipv4.ip_forward = 1` 并立即生效：

```bash
cat <<'EOF' | sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null
net.ipv4.ip_forward = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

### 3. 安装官方 Tailscale（Debian apt 源）

在 `lxc-tailscale-01` 上执行：

```bash
. /etc/os-release
curl -fsSL "https://pkgs.tailscale.com/stable/debian/${VERSION_CODENAME}.noarmor.gpg" | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL "https://pkgs.tailscale.com/stable/debian/${VERSION_CODENAME}.tailscale-keyring.list" | sudo tee /etc/apt/sources.list.d/tailscale.list >/dev/null
sudo apt update
sudo apt install -y tailscale
sudo systemctl enable --now tailscaled
```

### 4. 启动并通告 `/32` 路由

```bash
sudo tailscale up \
  --advertise-routes=192.168.5.21/32,192.168.5.26/32 \
  --advertise-tags=tag:homelab-gateway \
  --accept-dns=false
```

> 说明：`--accept-dns=false` 避免网关节点自身接管 Split DNS 产生本地解析环路或异常。

### 5. Tailscale Admin Console 配置

1. **ACL 最小权限策略**：将 `services/tailscale/policy.example.hujson` 的内容粘贴至 Tailscale Admin Console -> **Access Controls** 并保存（自动定义 `tagOwners`、`autoApprovers.routes` 与默认拒绝式 `acls`）。
2. **确认路由与关闭 Key Expiry**：在 **Machines** 页面确认 `lxc-tailscale-01` 仅批准了 `192.168.5.21/32` 和 `192.168.5.26/32` 两条路由，并在节点菜单点击 **Disable key expiry**，防止密钥过期导致网关断连。
3. **配置 Split DNS**：在 **DNS -> Nameservers** 添加 Custom Nameserver `192.168.5.26`，开启 **Split DNS**，仅填写域名 `tools.home`（不接管全局公网 DNS；`*.home.0xlion.com` 采用 Option A Cloudflare 灰云 A 记录直接解析为 `192.168.5.21`）。

## 安全边界（强制约束）

- **严禁在 PVE 宿主机安装**：`pve-01`（`192.168.5.10`）保持干净，禁止在宿主机安装 Tailscale。
- **严禁通告整个 `/24` 网段**：只允许通告 `192.168.5.21/32`（Caddy）和 `192.168.5.26/32`（AdGuard），严禁通告 `192.168.5.0/24`。
- **管理面与 AI 区绝对隔离**：`192.168.5.10`（`mgmt`）与 `192.168.5.80-89`（`ai`）不得出现在通告路由或 ACL `dst` 中。
- **网关节点防过期**：带 `tag:homelab-gateway` 的网关节点必须关闭 Key Expiry。
- **严禁开启 Tailscale Funnel**：不得对任何内网服务启用 Funnel，避免将内网端口暴露到公网。

## 验证

在 `lxc-tailscale-01` 上检查：

```bash
ls -l /dev/net/tun
sysctl net.ipv4.ip_forward
systemctl status tailscaled --no-pager
tailscale status
```

在外网客户端（如手机断开家庭 Wi-Fi 使用 4G/5G，并开启 Tailscale）验证：

- 访问 `https://grafana.home.0xlion.com`（以及 legacy `http://grafana.tools.home`）可正常加载 Grafana 页面并登录。
- 访问 `https://192.168.5.10:8006`（PVE）与 `192.168.5.81`（AI 区）均不可达 / 超时被拒。

## 备份与回滚

### 备份

- 策略模板 `services/tailscale/policy.example.hujson` 托管于 Git。
- 网关状态目录 `/var/lib/tailscale/` 随 `lxc-tailscale-01` 纳入 PVE/LXC 定期备份；变更前创建快照 `pre-tailscale-v1`。

### 回滚

1. **快速切断外网接入**（不影响内网服务）：
   ```bash
   sudo tailscale down --reset
   sudo systemctl disable --now tailscaled
   ```
   并在 Tailscale Admin Console 撤销路由批准或禁用该节点。
2. **彻底回滚**：在 PVE 恢复快照 `pre-tailscale-v1`。
