# Reverse Proxy (Caddy 统一反向代理入口)

## 目标

在独立 LXC `lxc-nginx-01` 上通过 Docker Compose 运行 [Caddy](https://caddyserver.com/)（`caddy:2.9.1-alpine`，容器名 `ingress-caddy`），作为 HomeLab `*.tools.home` 内网域名的统一反向代理入口。

> 注：主机名沿用架构规划中的 `lxc-nginx-01`，实际反代运行时采用 Caddy 以简化配置与后续 HTTPS 扩展。

- Host：`lxc-nginx-01`
- IP：`192.168.5.20`
- Zone：`tools`
- URL：`http://proxy.tools.home`、`http://grafana.tools.home`
- Deploy：Docker Compose

## 部署

正式上线按 `docs/05-runbooks/ingress-tailscale-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-nginx-01` 完成基线初始化并安装 Docker / Docker Compose。
2. 进入本目录并校验配置：
   ```bash
   cd services/reverse-proxy
   docker compose config
   ```
3. 启动服务：
   ```bash
   docker compose up -d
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
- `docker compose logs --tail=100 caddy`
- 校验健康检查端点：
  ```bash
  curl -fsS -H "Host: proxy.tools.home" http://192.168.5.20/healthz
  ```
- 校验 Grafana 反向代理转发：
  ```bash
  curl -fsS -H "Host: grafana.tools.home" http://192.168.5.20/api/health
  ```
- DNS 就绪后在客户端直接访问 `http://grafana.tools.home` 与 `http://proxy.tools.home/healthz`。

## 配置与状态

Git 管理（`Caddyfile` 以只读方式挂载到容器 `/etc/caddy/Caddyfile`）：

- `docker-compose.yml`：Caddy 容器编排、端口映射与持久化卷声明
- `Caddyfile`：全局设置（`auto_https off`）与各内网域名反代规则

Docker volume（本地运行状态，不进 Git）：

- `caddy_data`：Caddy 持久化数据目录（`/data`）
- `caddy_config`：Caddy 运行时配置状态目录（`/config`）

## 安全边界

- **独立故障域**：运行在独立 `lxc-nginx-01`（`192.168.5.20`），不与监控、DNS 或业务容器混部。
- **最小权限**：不挂载 `/var/run/docker.sock`，`Caddyfile` 以 `:ro` 挂载，容器启用 `no-new-privileges:true` 并隔离在独立桥接网络 `ingress` 中。
- **仅内网访问**：`*.tools.home` 仅通过局域网与 Tailscale WireGuard 加密隧道访问（因此全局配置 `auto_https off`）；禁止将 80/443 端口直接暴露到公网。
- **网络隔离**：遵守 `docs/02-network.md`，反代只转发至明确登记的内网服务端口（如 `192.168.5.22:3000`），不越权访问 `mgmt` 或 `ai` 区高危接口。

## 备份与回滚

- 核心配置全部由 Git 管理；`lxc-nginx-01` 纳入 PVE 定期备份，必要时一并备份 `caddy_data` 与 `caddy_config` volume。
- 上线前在 PVE 创建快照 `pre-ingress-v1`；异常时执行 `docker compose down` 并回退 Git 版本或恢复 LXC 快照。
