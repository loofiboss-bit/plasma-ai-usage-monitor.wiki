# AI Usage Monitor for KDE Plasma 6

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/logo.png" alt="AI Usage Monitor Logo" width="160">
</p>

**AI Usage Monitor** puts trustworthy daily AI usage, spend, quota, reset schedules, and local coding-tool status directly in your KDE Plasma panel and desktop. It stores all API keys securely in **KWallet**, retains history in a local SQLite database, and runs entirely on your computer without external telemetry or cloud backends.

Version **20.1.0 (Reliable Daily Quotas)** separates verified provider quota from local tool activity, keeps the next reset independent of lowest quota, and displays subscription price ranges without converting them into guessed fees. All daily surfaces use the same normalized source state and presentation clock.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/overview-popup.png" alt="Overview Popup" width="560"><br>
  <i>Overview popup: Action-first Daily Focus, lowest live quota, reset countdowns, spend categories, and individual source states.</i>
</p>

---

## Foundational Principle: "Protect Daily Truth"

Most developer dashboards attempt to simplify heterogeneous AI providers by guessing missing metrics, synthesizing fake zero balances, or blending unlike currencies. **AI Usage Monitor operates on strict metric integrity**:

1. **Explicit Monitoring Levels:** An API connection check verifies credentials, but is never counted as token usage. A local editor tool provides activity counts, but is never disguised as an official vendor billing invoice.
2. **No Hallucinated Zeros:** Missing data is labeled **Unknown** or **Unavailable**. A `0` indicates that the provider explicitly returned zero.
3. **Currency Isolation:** Spend is recorded in its native ISO currency. Currencies are never silently combined or converted via estimated exchange rates.
4. **Read-Only Polling:** Scheduled provider refreshes only call usage, balance, or model inspection endpoints. They **never execute inference prompts** or consume generation tokens.
5. **Security by Default:** API tokens and keys remain locked in KWallet. History is stored locally on disk (`~/.local/share/plasma-ai-usage-monitor/usage_history.db`).

---

## Interface Highlights

| Overview Popup | Compact Panel | Source Detail |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/overview-popup.png" width="280" alt="Overview Popup"> | <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/panel-lowest-quota.png" width="280" alt="Panel Lowest Quota"> | <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/source-detail.png" width="280" alt="Source Detail"> |
| **Action-first overview** with daily focus, spend breakdown, and categorized sources. | **Compact panel display** showing lowest live quota, attention alerts, or spend. | **Deep inspection** showing metric provenance, freshness, quota windows, and history. |

---

## Wiki Documentation Map

### 🚀 Getting Started & Setup
* **[Getting Started](Getting-Started):** Adding the widget to Plasma, completing the **Guided First Success** wizard, and choosing panel display modes.
* **[Installation Guide](Installation):** Fedora COPR, Arch Linux (AUR / PKGBUILD), KDE Store Plasmoid details, source builds via CMake, and verification checks.
* **[Visual Gallery](Gallery):** Complete walkthrough of all widget screens, panel states, and dialogs.

### 🧠 Core Architecture & Data
* **[Understanding the Data](Understanding-the-Data):** How the engine separates actual usage, gateway aggregates, balances, and local estimates. Lowest quota and reset calculation rules.
* **[API Providers](Providers):** Setup instructions and capability matrix for OpenAI, Anthropic, Google Gemini, DeepSeek, OpenRouter, LiteLLM, Groq, Mistral, Azure, AWS Bedrock, Cerebras, Fireworks, and Perplexity.
* **[Subscription Tools & Coding Assistants](Subscription-Tools):** Zero-API-key local tracking for Google Antigravity 2.x, Codex CLI, Claude Code, GitHub Copilot, Cursor, Windsurf, and JetBrains AI.
* **[Budget Control & Guardrails](Runway-Guardrails):** Deterministic budget policies, Safe Today pacing calculations, overrun forecasting, and quota runway engines.

### 📊 Integrations & Analytics
* **[History & Integrations](History-and-Integrations):** SQLite storage, retention management, explicit chart gaps, Analyst tab with anomaly detection, JSON/CSV exports, and the built-in Prometheus endpoint (`:9464/metrics`).

### 🩺 Maintenance & Security
* **[Troubleshooting & Diagnostics](Troubleshooting):** Resolving missing Qt plugins, version shadowing, KWallet issues, HTTP errors, and generating redacted support reports.
* **[Privacy & Security](Privacy-and-Security):** Threat model, KWallet credential encryption, loopback TLS pinning for Antigravity 2.x, and network security boundaries.

---

## Technical Specifications

| Parameter | Specification |
| --- | --- |
| **Current Version** | `20.1.0` |
| **Desktop Environment** | KDE Plasma 6.0+ (Wayland & X11) |
| **Core Technologies** | Modern C++20, Qt 6 (Core, Quick, Network, Sql), KDE Frameworks 6 (Kirigami, KWallet, KI18n, KNotifications, KCoreAddons) |
| **Database** | SQLite 3 (`~/.local/share/plasma-ai-usage-monitor/usage_history.db`) |
| **Secret Storage** | KDE Wallet (`kwallet6`) via `org.kde.KWallet` D-Bus interface |
| **Metrics Exporter** | Prometheus compatible HTTP endpoint (`http://127.0.0.1:9464/metrics`) |
| **License** | GNU General Public License v3.0 (GPL-3.0) |
