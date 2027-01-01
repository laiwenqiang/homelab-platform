# Services

| Service | Host | Deploy | Data | Backup | URL | Status |
|---|---|---|---|---|---|---|
| Nginx/Caddy | lxc-nginx-01 (tools) | docker-compose (Caddy + CF DNS-01) | — | — | https://proxy.home.0xlion.com (legacy: proxy.tools.home) | 运行中 |
| AdGuard Home | lxc-adguard-01 (tools) | docker | volume | yes | https://adguard.home.0xlion.com (legacy: adguard.tools.home) | 运行中 |
| Prometheus + Grafana + OTel Collector | lxc-monitor-01 (tools) | docker-compose | volume | yes | https://grafana.home.0xlion.com (legacy: grafana.tools.home) | 运行中 |
| Loki | lxc-logging-01 (tools) | docker-compose | volume | yes | — | 规划中/未启用 |
| Homepage | lxc-homepage-01 (tools) | docker-compose | config (Git) | yes | https://home.0xlion.com (legacy: home.tools.home) | 运行中 |
| Tailscale Gateway | lxc-tailscale-01 (tools) | systemd | — | yes | — | 运行中 |
| Langfuse | lxc-langfuse-01 (tools) | docker-compose | volume | yes | https://langfuse.home.0xlion.com (legacy: langfuse.tools.home) | 运行中 |
| TrendRadar | lxc-trendradar-01 (tools) | docker-compose | volume | yes | trendradar.tools.home | 规划中/未启用 |
| LobeChat | lxc-lobechat-01 (tools) | systemd/docker | volume | yes | lobechat.tools.home | 规划中/未启用（低优先级） |
| k3s (GitOps) | vm-k8s-01 (lab) | kubeadm/k3s | PV | yes | argocd.lab.home | 规划中/未启用 |
| Agent | vm-agent-01 (ai) | systemd/docker | volume | yes | agent.ai.home | 运行中 |
| Ollama | vm-model-01 (ai, 可选) | systemd | volume | — | llm.ai.home | 按需 |
| OpenWrt | vm-openwrt-01 (tools) | — | — | — | https://wrt.home.0xlion.com（OpenClash 面板：https://clash.home.0xlion.com） | 运行中 |
| macOS GUI Runner (`gui-run`) | mac (192.168.5.11, MacBook Pro) | LaunchAgent (`com.laiwenqiang.agent-gui-runner`, Aqua) | `~/Library/Application Support/agent-gui-runner/` | — | `docs/05-runbooks/macos-gui-runner.md` |
| FluentRead Auto-Update & Re-Sign | mac (192.168.5.11, MacBook Pro) | LaunchAgent (`com.laiwenqiang.fluentread-resign`, daily 22:00, auto-update + 5d re-sign) | `~/Library/Application Support/agent-gui-runner/state/` | — | `docs/05-runbooks/macos-gui-runner.md` |
