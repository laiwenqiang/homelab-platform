# Domains

> HTTPS 主域名采用 Cloudflare 灰云（DNS Only）A 记录 `home.0xlion.com` 与通配符 `*.home.0xlion.com -> 192.168.5.21`，由 Caddy 通过 Cloudflare DNS-01 自动签发证书；内网同时保留 `<service>.<zone>`（`*.tools.home`）兼容域名。

## 主域名（HTTPS / Cloudflare DNS-01）

- `https://home.0xlion.com` -> `192.168.5.21` -> `192.168.5.24:3000`（Homepage）
- `https://proxy.home.0xlion.com` -> `192.168.5.21`（Caddy 健康检查与反代入口）
- `https://grafana.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.22:3000`（Grafana）
- `https://adguard.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.26:80`（AdGuard Home）
- `https://wrt.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.30:80`（OpenWrt）
- `https://clash.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.30:9090`（OpenClash 控制面板：Zashboard / MetaCubeXD 与 Clash API）
- `https://langfuse.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.27:3000`（Langfuse）

## 内网域名（Legacy / Local DNS）

- `proxy.tools.home`
- `home.tools.home`
- `grafana.tools.home`
- `langfuse.tools.home` -> `192.168.5.21` -> `192.168.5.27:3000`（Langfuse）
- `trendradar.tools.home`
- `lobechat.tools.home`（暂未启用/规划中）
- `argocd.lab.home`
- `llama.ai.home`
- `agent.ai.home`
