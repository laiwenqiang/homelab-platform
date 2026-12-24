# ADR-0005: HomeLab 私有外网接入方案（Tailscale Subnet Router + Split DNS）

- Status: Accepted
- Date: 2026-12-24

## Context

HomeLab 已规划统一的内部服务与域名入口（`tools` 区反代 `lxc-nginx-01` 与内部 DNS `lxc-adguard-01`，以及首期接入的 `https://grafana.home.0xlion.com` 与兼容域名 `grafana.tools.home`）。随着日常运维与远程使用需求增加，需要解决从家庭局域网外部安全访问 HomeLab 服务的问题，同时受限于以下现实约束：

1. **无公网 IPv4 且不开放路由器端口映射**：家庭宽带处于运营商 NAT 后，且直接映射端口会引入持续的公网扫描与暴力破解风险。
2. **严格隔离管理面与高风险区**：PVE 管理面（`192.168.5.10`，`mgmt` 区）与高风险 AI 执行环境（`192.168.5.80-89`，`ai` 区）绝不能暴露到外网访问路径中。
3. **内存上限约束**：`pve-01` 物理内存 32GB，Guest 分配总量上限 26GB（已规划必选组件 24.5GB），新增网关组件必须足够轻量。
4. **内外网一致的域名与 HTTPS 体验**：主域名采用 `*.home.0xlion.com`（Option A：Cloudflare 灰云 A 记录 `*.home.0xlion.com -> 192.168.5.21` + Caddy Cloudflare DNS-01 通配符证书），同时保留 `*.tools.home` 作为内网兼容域名；外网访问直接复用同一套域名与反代入口，避免维护两套端口或绕过证书校验。

## Decision

在 `tools` 区部署一台专用的轻量非特权 Debian LXC `lxc-tailscale-01`（`192.168.5.25`，1 vCPU / 256MB RAM / 4GB Disk），通过 `systemd` 运行官方 Tailscale 客户端，作为 **Tailscale Subnet Router** 实现私有外网接入：

1. **仅通告最小 `/32` 主机路由**：只通告 `192.168.5.21/32`（`lxc-nginx-01` Caddy 反向代理，CTID `1026`）与 `192.168.5.26/32`（`lxc-adguard-01` AdGuard Home DNS，CTID `1021`），严禁通告 `192.168.5.0/24` 整网段，并显式指定 `--advertise-tags=tag:homelab-gateway --accept-dns=false`。
2. **Split DNS 精准解析**：在 Tailscale Admin Console 配置 Split DNS，仅将 `tools.home` 域名解析指向 `192.168.5.26`，不接管客户端的公网全局 DNS；`*.home.0xlion.com` 通过 Cloudflare 灰云 A 记录直接解析到 `192.168.5.21`。
3. **最小权限 ACL 控制**：通过 `services/tailscale/policy.example.hujson` 定义默认拒绝策略，仅允许 `autogroup:admin` 访问 `192.168.5.21:80,443` 与 `192.168.5.26:53`；显式排除 `192.168.5.10`（`mgmt`）与 `192.168.5.80-89`（`ai`）及所有后端直连端口。
4. **独立 LXC 边界与高可用**：严禁在 `pve-01` 宿主机安装 Tailscale；为带 Tag 的网关节点关闭 Key Expiry，防止密钥过期断连。

## Consequences

**收益：**
- **公网零攻击面**：无需公网 IPv4、无需路由器端口映射，HomeLab 没有任何监听端口暴露至互联网。
- **纵深隔离与零管理面暴露**：即使终端接入 Tailscale，路由与 ACL 双重收口也保证了只能访问反代与 DNS 两个 `/32` 目标，无法直连 PVE（`.10`）、AI 区（`.80-89`）或后端服务原生端口。
- **内外网一致访问体验**：无论是家庭 Wi-Fi 还是外网 4G/5G，统一通过 `https://grafana.home.0xlion.com`（或兼容入口 `http://grafana.tools.home`）访问服务；后续新增 `tools` 服务只需在 Caddy 增加路由映射（可选在 AdGuard 增加 `tools.home` 条目），Tailscale 侧零改动。
- **资源占用极低**：`lxc-tailscale-01` 仅占用 256MB RAM，纳入后必选 Guest 内存合计 24.75GB，仍在 26GB 上限内。

**代价与风险：**
- **依赖访问端安装客户端**：外部设备需安装并登录 Tailscale，不适用于无客户端访客浏览器或第三方公网 Webhook 回调。
- **国内对称 NAT 回退海外 DERP 中继风险**：在部分国内移动网络或运营商对称 NAT 环境下，P2P 直连可能无法打洞成功，流量会回退至海外 DERP 中继节点，带来更高 RTT（约 150–300ms）与吞吐下降。
- **控制面依赖 Tailscale SaaS**：节点认证、ACL 与 Split DNS 下发依赖 Tailscale 官方协调服务。

**风险缓解：**
- 若实测海外 DERP 延迟影响日常使用，后续可在国内轻量云 VPS 自建私有 DERP 节点（仅中继 WireGuard 密文包，不解密业务数据）。
- 若未来存在无客户端场景（如仅暴露只读导航或 Webhook），可与 Cloudflare Tunnel + Access 互补共存，仅映射特定单一服务。

## Alternatives considered

| 方案 | 公网攻击面 | 是否需公网 IP | NAT 穿透/延迟 | 运维复杂度 | 决策 |
|---|---|---|---|---|---|
| **Tailscale Subnet Router + Split DNS** | 零暴露 | 否 | P2P 极低；对称 NAT 回退海外 DERP 较高 | 低 | **Chosen** |
| **Cloudflare Tunnel + Access** | 经 Cloudflare 边缘暴露 + 需前置认证 | 否 | 经 CF 边缘，国内访问延迟波动 | 中（需公网域名与逐应用配置） | 暂不作为主方案；适合作为无客户端/Webhook 的互补方案 |
| **原生 WireGuard** | 暴露 1 个 UDP 端口 | 是（或 DDNS） | 极低 | 中（需手动分发密钥、配置端口转发与客户端 DNS） | 不选：依赖家庭公网 IP 与端口映射 |
| **国内 VPS + FRP** | 公网 VPS 暴露 HTTP/TCP 入口 | 需要公网 VPS | 取决于国内 VPS 带宽 | 中高（需额外维护公网 TLS 与鉴权） | 不选：扩大公网攻击面且按服务维护转发规则 |
| **Headscale（自建控制面）** | 需暴露控制面域名/TLS | 需要公网 VPS | 同 Tailscale | 高（需自建与维护协调服务器和 TLS） | 不选：个人 homelab v1 运维性价比低 |
| **路由器直接端口映射** | 直接暴露家庭 IP 与内部服务 | 是 | 极低 | 低 | 拒绝：违反 Zero Trust 安全基线 |

## Rollback plan

1. **快速切断外网接入**（不影响内网 Caddy / AdGuard 正常使用）：
   - 在 `lxc-tailscale-01` 执行 `sudo tailscale down --reset && sudo systemctl disable --now tailscaled`。
   - 在 Tailscale Admin Console 撤销路由批准或移除设备。
2. **恢复 LXC 状态**：
   - 在 PVE 恢复上线前快照 `pre-tailscale-v1`，或直接停用并销毁 `lxc-tailscale-01`。
