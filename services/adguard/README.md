# AdGuard Home (内网 DNS 与域名重写)

## 目标

在独立 LXC `lxc-adguard-01`（CTID `1021`）上通过 Docker Compose 运行 [AdGuard Home](https://adguard.com/en/adguard-home/overview.html)（`adguard/adguardhome:v0.107.57`，容器名 `dns-adguard`），承担 HomeLab 内网 DNS 解析、广告过滤以及内网域名到反向代理入口（`192.168.5.21`）的 DNS 重写。

- Host：`lxc-adguard-01`（CTID `1021`）
- IP：`192.168.5.26`
- Zone：`tools`
- URL：`http://192.168.5.26`（反代启用后可配 `adguard.tools.home` / `adguard.home.0xlion.com`）
- Deploy：Docker Compose

## 部署

正式上线按 `docs/05-runbooks/ingress-tailscale-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-adguard-01`（`192.168.5.26`）完成基线初始化并安装 Docker / Docker Compose。
2. 检查 Debian LXC 的 `53` 端口是否被系统服务占用（如 `systemd-resolved`）：
   ```bash
   ss -tulnp | grep ':53 '
   ```
   若 `systemd-resolved` 占用了 `127.0.0.53:53` 或 `0.0.0.0:53`，需先释放 53 端口（例如在 `/etc/systemd/resolved.conf.d/adguardhome.conf` 中设置 `DNSStubListener=no`，并配置静态 `/etc/resolv.conf` 指向可靠的外部或网关 DNS 后重启 `systemd-resolved`）。
3. 进入本目录并校验、启动服务：
   ```bash
   cd services/adguard
   docker compose config
   docker compose up -d
   ```
4. 完成初始化向导：
   - 浏览器访问 `http://192.168.5.26:3000`
   - 管理界面监听端口设置为 `80`，DNS 监听端口设置为 `53`
   - 设置管理员账号与强凭据（仅保存在本机 `adguard_conf` volume，不提交到 Git）
   - 初始化完成后建议注释或移除 `docker-compose.yml` 中的 `3000:3000/tcp` 端口映射并执行 `docker compose up -d`
5. 在 AdGuard Home 管理界面配置 DNS 重写（Filters -> DNS rewrites）：
   - `*.tools.home` -> `192.168.5.21`
   - `grafana.tools.home` -> `192.168.5.21`（显式条目便于核查）
   - 主域名 `*.home.0xlion.com` 已在 Cloudflare 配置灰云 A 记录指向 `192.168.5.21`（Option A）；如需在完全离线或跳过公网递归时就近重写，也可在 AdGuard 追加 `*.home.0xlion.com -> 192.168.5.21`

## 验证

- `docker compose config`
- `docker compose ps`（确认 `dns-adguard` 处于 `Up` 状态）
- `docker compose logs --tail=100 adguardhome`
- 从客户端或同网段主机验证内网 DNS 解析结果指向 `192.168.5.21`：
  ```bash
  dig @192.168.5.26 grafana.tools.home
  dig @192.168.5.26 proxy.tools.home
  dig @192.168.5.26 grafana.home.0xlion.com
  ```
- 登录 `http://192.168.5.26` 确认查询日志正常记录内网与 Tailscale Split DNS 请求。

## 配置与状态

Git 管理：

- `docker-compose.yml`：AdGuard Home 容器编排、端口映射与持久化卷声明

Docker volume（本地运行状态，不进 Git）：

- `adguard_conf`：持久化 `/opt/adguardhome/conf`（包含 `AdGuardHome.yaml`、管理员凭据哈希与 DNS 重写规则）
- `adguard_work`：持久化 `/opt/adguardhome/work`（查询日志、统计数据与过滤规则缓存）

## 安全边界

- **仅限内网与 Tailscale Split DNS**：53 端口仅对局域网（LAN）及 Tailscale Split DNS（`tools.home`）开放；**严禁将 53/tcp 或 53/udp 暴露到公网**，防止成为开放解析器（Open Resolver）或被用于 DNS 放大攻击。
- **最小权限**：不挂载 `/var/run/docker.sock`，启用 `no-new-privileges:true` 并运行在独立桥接网络 `dns` 中；初始化完成后收敛管理口，仅保留内网访问 `80/tcp`。
- **凭据隔离**：管理员账号凭据与运行配置保存在本地 `adguard_conf` volume，不提交任何明文凭据到 Git。
- **独立故障域**：运行在独立 `lxc-adguard-01`（`192.168.5.26`，CTID `1021`），与反向代理 `lxc-nginx-01`（`192.168.5.21`）分离。

## 备份与回滚

- `lxc-adguard-01` 纳入 PVE 定期备份，重点确保 `adguard_conf` 与 `adguard_work` 两个 Docker volume 可恢复。
- 变更前在 PVE 创建快照 `pre-adguard-v1`，并可按需导出 `adguard_conf` 中的 `AdGuardHome.yaml` 作为离线备份。
- 异常时执行 `docker compose down`，回退 Git 版本或恢复 `lxc-adguard-01` LXC 快照与 volume。
