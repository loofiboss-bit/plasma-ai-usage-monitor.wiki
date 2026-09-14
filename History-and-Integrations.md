# History, Analytics & Integrations

AI Usage Monitor includes a complete, locally hosted analytics engine. It stores your historical metrics in an embedded SQLite database, generates statistical insights, and integrates seamlessly with developer infrastructure like **Prometheus**, **Grafana**, and custom webhooks.

---

## 1. Local SQLite Storage Engine

All historical metric observations are stored strictly on your local disk:
```text
~/.local/share/plasma-ai-usage-monitor/usage_history.db
```

### Retention & Database Management:
* **Retention Window:** Configurable from **7 to 365 days** (default: 90 days) under **Settings → History**.
* **Automatic Pruning:** Expired observations older than the retention threshold are pruned during scheduled background housekeeping.
* **Manual Maintenance:** The settings view allows you to inspect current database size and trigger an immediate `VACUUM` operation.

---

## 2. Interactive Charts & Explicit Gaps

The **History** tab in the widget popup provides interactive visual charting across single sources or compatible comparisons:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/history-view.png" alt="History Chart View" width="560"><br>
  <i>History view: Interactive time-series charts across 24-hour, 7-day, 30-day, and 90-day time horizons.</i>
</p>

### Key Historical Features:
* **Explicit Chart Gaps:** If your workstation was asleep, shut down, or offline, the chart displays an **explicit gap** across missing intervals. It will **never** draw a false line at zero activity.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/history-gap.png" alt="Explicit Chart Gap" width="560"><br>
  <i>Explicit gap rendering: Missing recording intervals are highlighted as gaps rather than false zero usage.</i>
</p>

* **Retained "History-Only" Sources:** When a provider or local tool is disabled or removed from active polling, its historical data remains queryable and is tagged with a clear **History only** label.
* **Metric Multi-Select:** Toggle between spend, input tokens, output tokens, cache read/write tokens, total requests, and rate-limit headrooms.

---

## 3. The Analyst Deep-Dive View

The **Analyst** view synthesizes 30-day observation windows into structured engineering insights:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/analyst-view.png" alt="Analyst View" width="560"><br>
  <i>Analyst dashboard: Activity heatmap, spend distributions, top cost drivers, and automated anomaly detection.</i>
</p>

### Statistical Capabilities:
1. **Activity Heatmap:** Visualizes daily intensity across days of the week and weeks of the month. Hovering distinguishes between an explicit recorded zero day and a day with no data.
2. **Top Cost Drivers:** Identifies which specific model (e.g., `gpt-4o`, `claude-3-7-sonnet`) or project accounted for the largest share of token consumption.
3. **Statistical Anomaly Detection:** Automatically flags days that deviate significantly from your rolling baseline (exceeding $\mu + 2\sigma$).
4. **Export Report:** Includes one-click actions to copy formatted 7-day or 30-day Markdown executive summaries to your clipboard.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/analyst-sufficient.png" alt="Analyst Report Summary" width="560"><br>
  <i>Analyst summary with sufficient sample history: Surfaces verified trends, variance, and driver distribution.</i>
</p>

---

## 4. Prometheus Metrics Exporter

AI Usage Monitor includes a native, lightweight HTTP server that exports live metrics in Prometheus text exposition format:

* **Default Endpoint:** `http://127.0.0.1:9464/metrics`
* **Configuration:** Enable the exporter under **Settings → History → Prometheus Exporter** and specify your desired port.

### Sample Output:
```text
# HELP plasma_ai_usage_active_sources_count Total number of verified active sources
# TYPE plasma_ai_usage_active_sources_count gauge
plasma_ai_usage_active_sources_count 3

# HELP plasma_ai_usage_cost_minor_units Provider reported spend in currency minor units
# TYPE plasma_ai_usage_cost_minor_units gauge
plasma_ai_usage_cost_minor_units{source="openai",currency="USD",scope="aggregate"} 1240

# HELP plasma_ai_usage_quota_remaining_ratio Remaining live quota ratio (0.0 to 1.0)
# TYPE plasma_ai_usage_quota_remaining_ratio gauge
plasma_ai_usage_quota_remaining_ratio{source="antigravity",window="5h"} 0.42

# HELP plasma_ai_usage_reset_timestamp_seconds Unix timestamp of next quota reset
# TYPE plasma_ai_usage_reset_timestamp_seconds gauge
plasma_ai_usage_reset_timestamp_seconds{source="antigravity",window="5h"} 1784758800
```

> [!SECURITY]
> **Network Security:** The Prometheus exporter binds strictly to the loopback interface (`127.0.0.1`) by default. Binding to all interfaces (`0.0.0.0`) is an explicit opt-in setting intended only for private LAN scraping.

---

## 5. Grafana Dashboard Integration

The project repository includes an official, ready-to-import Grafana dashboard template located at:
```text
docs/grafana-dashboard.json
```
Importing this JSON into your Grafana instance creates instant visualizations for total daily spend, live quota burn rates, provider latency, and remaining runway.

---

## 6. Scheduled File Exports (JSON & CSV)

You can configure automatic daily or weekly exports of your raw observation history:
* **Formats:** Schema v6 JSON or standard comma-separated CSV.
* **Atomic File Writes:** Writes to a temporary file (`.tmp`) before renaming, ensuring that a crash or power cut never leaves a corrupted export.
* **Redaction Guarantee:** Exported files contain metric observations, timestamps, and model names. **They never contain API keys, session tokens, browser cookies, or webhook targets.**

---

## 7. Webhook Notifications

Configure custom outgoing HTTP webhooks to send alerts to internal tools, Slack, or Discord:
* **Trigger Events:** Warning threshold breached, Critical threshold breached, Budget exceeded, and Period reset.
* **Payload:** Contains timestamp, policy name, source, current spend, and threshold limit. Sensitive organizational tokens are completely omitted.

---

## 8. Configuration Backup & Restore (Schema v3)

Export non-secret configuration and budget policies for backup or multi-machine deployment:
* Open **Settings → Diagnostics → Export configuration**.
* Generates a portable JSON file containing your active providers, monitoring intervals, UI preferences, and budget policies.
* *(Note: API keys remain safely locked in KWallet and must be re-entered on a new machine).*
