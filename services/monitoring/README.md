# Monitoring (Prometheus + Grafana + OTel Collector)

## 目标

在 `lxc-monitor-01` 上运行 Prometheus + Grafana + OpenTelemetry Collector，作为 HomeLab 的基础可观测与 AI Agent 双层可观测（Metrics + Exemplar Traces）入口。

- Host：`lxc-monitor-01`
- IP：`192.168.5.22`
- Zone：`tools`
- URL：`grafana.tools.home`
- Deploy：Docker Compose

## 部署

正式上线按 `docs/05-runbooks/monitoring-deploy.md` 执行；以下为服务目录内的快速步骤。

1. 在 `lxc-monitor-01` 完成基线初始化并安装 Docker / Docker Compose。
2. 进入本目录：
   - `cd services/monitoring`
3. 准备环境变量文件 `.env`（不要提交到 Git）：
   - `cp .env.example .env && chmod 600 .env`
   - 设置 `GF_SECURITY_ADMIN_PASSWORD`（可选修改 `GF_SECURITY_ADMIN_USER`，默认 `admin`）。
   - 设置 `LANGFUSE_OTLP_AUTH`（Langfuse Public Key 与 Secret Key 拼接 `pk:sk` 后的 Base64 编码，供 `otel-collector` 转发 OTLP Traces 至 Langfuse）。
4. 启动服务：
   - `docker compose up -d`
5. 接入反代：
   - `grafana.tools.home -> http://192.168.5.22:3000`

## 验证

- `docker compose ps`
- `docker compose logs --tail=100 prometheus grafana otel-collector`
- `docker compose exec prometheus promtool check config /etc/prometheus/prometheus.yml`
- `docker compose exec prometheus promtool query instant http://localhost:9090 up`
- `docker compose exec prometheus promtool query instant http://localhost:9090 'up{job="node_exporter"}'`
- 确认 `4318/tcp` OTLP/HTTP 入口正常监听，且 `otel-collector` 启动日志无配置错误。
- 访问 `http://192.168.5.22:3000` 或 `http://grafana.tools.home`
- 在 Grafana 中确认 `Prometheus` datasource 正常，且 `AI Agent Efficiency & Traces` dashboard 已自动加载。

## 基础主机指标采集

Prometheus 通过 `prometheus/targets/node-exporter.yml` 登记 HomeLab 主机的 node_exporter 采集目标，默认端口为 `9100`。

每台被采集机器需要先安装并运行 node_exporter：

- Debian / PVE / Debian LXC / Debian VM：优先使用系统包或受控二进制安装，并启用 systemd 服务。
- OpenWrt 23.05.x / x86_64：OpenWrt 官方 feeds 可能没有可用的 Prometheus exporter 包；`vm-openwrt-01` 使用 Prometheus 官方静态 `linux-amd64` node_exporter 二进制，安装到 `/usr/sbin/node_exporter`，并通过 `/etc/init.d/node_exporter` procd 服务开机自启。
- 防火墙只允许 `lxc-monitor-01` / `192.168.5.22` 访问各机器的 `9100/tcp`。

OpenWrt 安装后至少验证：

- `wget -qO- http://127.0.0.1:9100/metrics >/dev/null`
- `/etc/init.d/node_exporter enable`
- `/etc/rc.d/S99node_exporter` 存在。

Prometheus targets 中出现 `down` 通常表示对应机器尚未安装 exporter、服务未启动、端口未放行，或该规划机器尚未实际创建。

## AI Agent 双层可观测（OTel Collector + Prometheus Exemplars + Langfuse）

- **OTel Collector (`otel-collector`, `4318/tcp`)**：接收来自 AI Agent / 客户端的 OTLP/HTTP (`0.0.0.0:4318`) Traces 与 Metrics，通过 `memory_limiter` 与 `batch` 处理：
  - Traces 链路：一方面转发至 Langfuse (`http://192.168.5.27:3000/api/public/otel`，使用 `.env` 中的 `LANGFUSE_OTLP_AUTH` Basic Auth)，另一方面通过 `spanmetrics` connector 聚合生成带 `trace_id` Exemplar 的持续时间直方图指标。
  - Metrics 链路：合并原始 OTLP Metrics 与 `spanmetrics` 产出指标，通过 `otlphttp/prometheus` 推送到 Prometheus OTLP Receiver (`http://prometheus:9090/api/v1/otlp`)。
- **Prometheus OTLP & Exemplar 存储**：`prometheus` 启用 `--web.enable-otlp-receiver` 与 `--enable-feature=exemplar-storage`，原生接收 OTLP 指标并持久化存储 `trace_id` Exemplar。
- **Grafana Exemplar 跳转 Langfuse**：`grafana/provisioning/datasources/prometheus.yml` 通过 `exemplarTraceIdDestinations` 将 `trace_id` 映射到 `https://langfuse.home.0xlion.com/project/ai-agents/traces/${__value.raw}`（`View Trace in Langfuse`）。
- **预置 Dashboard**：`grafana/dashboards/ai-agent-efficiency.json` 提供 `AI Agent Efficiency & Traces` 看板（`uid: ai-agent-efficiency`），覆盖 Turn 速率、Prompt Cache 命中率、Token 消耗、Turn P95 耗时与 Exemplars、Tool 调用分布及 OTLP Span P95 耗时与 Exemplars，点击延迟图表中的 Exemplar 圆点即可直达对应 Langfuse Trace。

## 配置与状态

Git 管理：

- `.env.example`
- `docker-compose.yml`
- `otel-collector/config.yaml`
- `prometheus/prometheus.yml`
- `prometheus/targets/node-exporter.yml`
- `grafana/provisioning/datasources/prometheus.yml`
- `grafana/provisioning/dashboards/dashboards.yml`
- `grafana/dashboards/`

Docker volume：

- `prometheus_data`：Prometheus TSDB，默认保留 15 天。
- `grafana_data`：Grafana 数据库、插件、本地状态。

Dashboard 约定：

- `grafana/dashboards/node-exporter-full-1860.json` 提供 Grafana 社区 `Node Exporter Full` dashboard ID `1860`；上游来源为 `https://grafana.com/grafana/dashboards/1860-node-exporter-full` 和 `https://github.com/rfmoz/grafana-dashboards`，许可证为 Apache-2.0。
- `grafana/dashboards/ai-agent-efficiency.json` 提供 `AI Agent Efficiency & Traces` dashboard，展示 AI Agent 指标与 Prometheus Exemplar 到 Langfuse 的跳转。
- 未来新增 dashboard JSON 放入 `grafana/dashboards/`。
- Dashboard 以 Git 中的 JSON 为准，不建议长期只在 Grafana UI 中手工维护。

## 备份

- 纳入 `lxc-monitor-01` 的 PVE/LXC 备份策略。
- 重点确认 `prometheus_data` 与 `grafana_data` 两个 Docker volume 可恢复。
- 每月恢复演练记录到 `docs/05-runbooks/backup-restore-drill.md`。

## 回滚

1. 上线前创建 LXC 快照：`pre-monitoring-v1`。
2. 如服务异常：
   - `docker compose down`
   - 恢复到上一个 Git revision 或 LXC 快照。
3. 如数据异常：恢复 `prometheus_data` / `grafana_data` volume 备份。

## 暂不包含

- node_exporter 自动安装与生命周期管理
- cAdvisor
- Loki
- Alertmanager / 通知渠道
