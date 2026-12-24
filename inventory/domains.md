# Domains

> HTTPS 主域名采用 Cloudflare 灰云（DNS Only）通配符 A 记录 `*.home.0xlion.com -> 192.168.5.21`，由 Caddy 通过 Cloudflare DNS-01 自动签发 `*.home.0xlion.com` 证书；内网同时保留 `<service>.<zone>`（`*.tools.home`）兼容域名。

## 主域名（HTTPS / Cloudflare DNS-01）

- `https://proxy.home.0xlion.com` -> `192.168.5.21`（Caddy 健康检查与反代入口）
- `https://grafana.home.0xlion.com` -> `192.168.5.21` -> `192.168.5.22:3000`（Grafana）

## 内网域名（Legacy / Local DNS）

- `proxy.tools.home`
- `home.tools.home`
- `grafana.tools.home`
- `trendradar.tools.home`
- `lobechat.tools.home`
- `argocd.lab.home`
- `llama.ai.home`
- `openclaw.ai.home`
