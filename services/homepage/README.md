# Homepage (HomeLab 统一导航与聚合入口)

## 目标

在独立 LXC `lxc-homepage-01` 上运行 [Homepage](https://gethomepage.dev/)（`ghcr.io/gethomepage/homepage:v2.9.1`），将 HomeLab 各分区服务链接（OpenWrt、AdGuard Home、Nginx Proxy、Grafana、Prometheus、Loki、Langfuse、TrendRadar、LobeChat、FreshRSS、Argo CD、Ollama、Agent、PVE、主路由器）、书签与在线状态聚合在一个可快速检索（Quick Launch）的统一入口页。

![Homepage 渲染效果图](preview.png)

- Host：`lxc-homepage-01`
- IP：`192.168.5.24`
- Zone：`tools`
- URL：`https://home.0xlion.com`（legacy：`home.tools.home`）
- Deploy：Docker Compose

## 部署

正式上线按 `docs/05-runbooks/homepage-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-homepage-01` 完成基线初始化并安装 Docker / Docker Compose。
2. 进入本目录并准备本地环境变量（不提交到 Git）：
   ```bash
   cd services/homepage
   umask 077
   cp .env.example .env
   chmod 600 .env
   ```
3. 在 `.env` 中确认 `HOMEPAGE_ALLOWED_HOSTS`：
   - 默认内网与 HTTPS 反代访问：`home.tools.home,192.168.5.24:3000,home.0xlion.com`
   - 如通过其他内网穿透域名对外暴露 Homepage，追加公网域名（逗号分隔、无空格），并**务必在入口层配置前置鉴权**。
4. 校验并启动服务：
   ```bash
   docker compose config
   docker compose up -d
   ```
5. 接入反代：
   - `https://home.0xlion.com -> http://192.168.5.24:3000`
   - `http://home.tools.home -> http://192.168.5.24:3000`（legacy 内网兼容）

## 验证

- `docker compose ps`（确认 `homepage` 状态为 `healthy`）
- `docker compose logs --tail=100 homepage`
- `curl -fsS http://127.0.0.1:3000/api/healthcheck`
- 浏览器访问 `https://home.0xlion.com`、`http://home.tools.home` 或 `http://192.168.5.24:3000`
- 在页面直接键入关键字（如 `WRT`、`Grafana`、`DNS`）验证 Quick Launch 实时检索

## 配置与状态

Git 管理（以只读方式挂载到容器 `/app/config`）：

- `docker-compose.yml`
- `.env.example`
- `config/settings.yaml`：主题、语言、布局、Quick Launch 检索配置
- `config/widgets.yaml`：顶部欢迎语、时间、搜索栏、本机资源信息
- `config/services.yaml`：按分区组织的 HomeLab 服务清单与探活配置
- `config/bookmarks.yaml`：常用仓库与运维文档书签
- `config/custom.css` / `config/custom.js`：前端样式与脚本占位
- `config/docker.yaml` / `config/kubernetes.yaml` / `config/proxmox.yaml`：显式禁用占位

本地状态与敏感信息（不进 Git）：

- `.env`：`HOMEPAGE_ALLOWED_HOSTS` 及可选的只读 Widget 凭据（`HOMEPAGE_VAR_*`）
- `homepage_logs` Docker volume：日志目录挂载点（默认 `LOG_TARGETS=stdout`，日志输出至容器标准输出）

## 安全边界

- **独立故障域**：运行在独立 `lxc-homepage-01`（`192.168.5.24`），不与反代或监控混部。
- **最小权限**：不挂载 `/var/run/docker.sock`，配置目录以 `:ro` 挂载，容器以非 root（`PUID/PGID=1000`）运行并启用 `no-new-privileges`。
- **网络隔离**：遵守 `docs/02-network.md`，禁止 `lxc-homepage-01` 访问 `mgmt`（PVE / 主路由管理口）与 `ai` 区；`mgmt` / `ai` 服务仅作为浏览器跳转链接，不启用服务端 `siteMonitor` 或 API Widget。
- **外网穿透约束**：Homepage 默认无强制登录；如对外网穿透暴露，必须在入口层配置前置鉴权（如 Cloudflare Tunnel + Cloudflare Access，或 frp + Nginx Basic Auth / SSO）。详见 `docs/05-runbooks/homepage-deploy.md`。

## 启用可选实时指标卡片

`config/services.yaml` 中已为 OpenWrt、AdGuard Home、Grafana 预留注释模板：

1. 在目标服务创建**最小只读权限**账号或 API 凭据（如 OpenWrt 专用只读 RPCD 用户）。
2. 将凭据写入本机 `.env` 对应的 `HOMEPAGE_VAR_*` 变量。
3. 取消 `config/services.yaml` 中对应 `widget:` 注释并执行 `docker compose up -d` 重新加载环境变量。

## 备份与回滚

- 本服务核心配置全部由 Git 管理；仅需确保 `.env` 纳入本地安全备份（不进 Git）且 `lxc-homepage-01` 纳入 PVE 定期备份。
- 上线前在 PVE 创建快照 `pre-homepage-v1`；异常时执行 `docker compose down` 并回退 Git 版本或恢复 LXC 快照。
