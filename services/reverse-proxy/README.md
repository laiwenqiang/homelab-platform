# Reverse Proxy (Caddy 统一反向代理入口)

## 目标

在独立 LXC `lxc-nginx-01`（CTID `1026`）上通过 Docker Compose 运行自构建的 [Caddy](https://caddyserver.com/) 镜像（基于 `caddy:2.9.1-alpine`，通过 `xcaddy` 集成 `github.com/caddy-dns/cloudflare` 插件，容器名 `ingress-caddy`），作为 HomeLab `*.home.0xlion.com`（Cloudflare DNS-01 通配符 HTTPS）及 `*.tools.home`（legacy 内网 HTTP）的统一反向代理入口。

> 注：主机名沿用架构规划中的 `lxc-nginx-01`，实际反代运行时采用 Caddy 以支持 Cloudflare DNS-01 自动通配符 HTTPS 证书签发。

- Host：`lxc-nginx-01`（CTID `1026`）
- IP：`192.168.5.21`
- Zone：`tools`
- URL：`https://proxy.home.0xlion.com`、`https://grafana.home.0xlion.com`（legacy 兼容：`http://proxy.tools.home`、`http://grafana.tools.home`）
- DNS 解析方案（Option A）：Cloudflare 灰云（DNS Only）通配符 A 记录 `*.home.0xlion.com -> 192.168.5.21`
- Deploy：Docker Compose（`build: .`）

## 部署

正式上线按 `docs/05-runbooks/ingress-tailscale-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-nginx-01`（`192.168.5.21`）完成基线初始化并安装 Docker / Docker Compose。
2. 在 Cloudflare 申请仅包含 `0xlion.com` 对应 Zone 的 `Zone:DNS:Edit` + `Zone:Zone:Read` 权限的 API Token，并在本目录准备本地 `.env`（不提交 Git）：
   ```bash
   cd services/reverse-proxy
   umask 077
   cp .env.example .env
   chmod 600 .env
   # 编辑 .env 填入 CF_API_TOKEN=...
   ```
3. 校验 Compose 配置并构建启动服务：
   ```bash
   docker compose config
   docker compose up -d --build
   ```
4. 修改 `Caddyfile` 后热加载配置（无需重启容器）：
   ```bash
   docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile
   docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
   ```

## 验证

- `docker compose config`
- `docker compose ps`（确认 `ingress-caddy` 处于 `Up` 状态）
- `docker compose exec caddy caddy validate --config /etc/caddy/Caddyfile`
- `docker compose logs --tail=100 caddy`（确认 `*.home.0xlion.com` DNS-01 通配符证书签发成功）
- 校验 HTTPS 健康检查端点与 Grafana 反向代理转发：
  ```bash
  curl -fsS --resolve proxy.home.0xlion.com:443:192.168.5.21 https://proxy.home.0xlion.com/healthz
  curl -fsS --resolve grafana.home.0xlion.com:443:192.168.5.21 https://grafana.home.0xlion.com/api/health
  ```
- 校验 legacy HTTP 兼容入口：
  ```bash
  curl -fsS -H "Host: proxy.tools.home" http://192.168.5.21/healthz
  curl -fsS -H "Host: grafana.tools.home" http://192.168.5.21/api/health
  ```
- DNS 就绪后在客户端直接访问 `https://grafana.home.0xlion.com` 与 `https://proxy.home.0xlion.com/healthz`。

## 配置与状态

Git 管理（`Caddyfile` 以只读方式挂载到容器 `/etc/caddy/Caddyfile`）：

- `Dockerfile`：基于 `caddy:2.9.1-builder` 使用 `xcaddy` 编译 `github.com/caddy-dns/cloudflare` 插件并打包至 `caddy:2.9.1-alpine`
- `.env.example`：`CF_API_TOKEN` 环境变量模板
- `docker-compose.yml`：Caddy 容器编排、环境变量注入、端口映射与持久化卷声明
- `Caddyfile`：全局 ACME 邮箱（`admin@0xlion.com`）、`*.home.0xlion.com` Cloudflare DNS-01 通配符 HTTPS 与 `*.tools.home` legacy HTTP 规则

Docker volume（本地运行状态，不进 Git）：

- `caddy_data`：Caddy 持久化数据目录（`/data`，含 Let's Encrypt 证书与私钥）
- `caddy_config`：Caddy 运行时配置状态目录（`/config`）

## 安全边界

- **独立故障域**：运行在独立 `lxc-nginx-01`（`192.168.5.21`，CTID `1026`），不与监控、DNS 或业务容器混部。
- **最小权限**：不挂载 `/var/run/docker.sock`，`Caddyfile` 以 `:ro` 挂载，容器启用 `no-new-privileges:true` 并隔离在独立桥接网络 `ingress` 中；Cloudflare Token 仅授予目标域名 `Zone:DNS:Edit` 最小权限并保存在本地 `.env`（`chmod 600`）。
- **仅内网与 VPN 可达**：`*.home.0xlion.com` 通过 Cloudflare 灰云 A 记录解析到内网 IP `192.168.5.21`，仅局域网与 Tailscale WireGuard 加密隧道可建立连接；禁止将路由器 80/443 端口直接暴露到公网。
- **网络隔离**：遵守 `docs/02-network.md`，反代只转发至明确登记的内网服务端口（如 `192.168.5.22:3000`），不越权访问 `mgmt` 或 `ai` 区高危接口。

## 备份与回滚

- 核心配置全部由 Git 管理；`lxc-nginx-01` 纳入 PVE 定期备份，必要时一并备份 `caddy_data` 与 `caddy_config` volume。
- 上线前在 PVE 创建快照 `pre-ingress-v1`；异常时执行 `docker compose down` 并回退 Git 版本或恢复 LXC 快照。
