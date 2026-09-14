# Subscription Tools & Local Coding Assistants

AI Usage Monitor provides first-class, **zero-API-key monitoring** for local AI development tools. You can run the widget exclusively on local coding tools to track daily request volume, live quota windows, and reset schedules without subscribing to paid cloud API keys.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/tool-only-overview.png" alt="Tool-Only Overview Setup" width="560"><br>
  <i>Tool-only setup: Tracks local coding assistants and live quotas with zero cloud API keys configured.</i>
</p>

---

## 1. Supported Coding Assistants

Open **Settings → Subscriptions** to enable and configure local tools:

| Tool | Detection Mechanism | Live Quota Available? | Reset Tracking |
| :--- | :--- | :---: | :--- |
| **Google Antigravity 2.x** | Authenticated loopback TLS daemon | ✅ Yes (5h & weekly buckets) | Dynamic rolling countdowns |
| **Codex CLI** | Native CLI credential discovery (v20.1.0) | ✅ Yes (5h & weekly windows) | Synchronized reset countdowns |
| **Claude Code** | Local activity logs + Browser Sync Labs | ⚠️ Local activity / Opt-in sync | Weekly / session boundaries |
| **GitHub Copilot** | Local activity + Optional GitHub PAT | ⚠️ Local counts / Org seat status | Monthly billing cycle |
| **Cursor** | Local editor workspace state | ⚠️ Local request counters | Configured monthly renewal |
| **Windsurf** | Local editor session state | ⚠️ Local request counters | Configured monthly renewal |
| **JetBrains AI** | IDE local configuration & cache | ⚠️ Activity estimates & price ranges | Annual/monthly subscription |

---

## 2. Deep Dive: Google Antigravity 2.x Architecture

AI Usage Monitor includes native integration with the **Google Antigravity 2.x** desktop IDE on Linux.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/quota-reset-state.png" alt="Quota Reset State" width="480"><br>
  <i>Live quota display: Reflects Antigravity's active 5-hour rolling bucket and weekly allocation.</i>
</p>

### How the Antigravity Monitor Works:
1. **Local Process Discovery:** The widget scans running processes for Antigravity's local language server executable (`resources/bin/language_server`).
2. **Process UID Verification:** The daemon is only accepted if its process UID matches the current desktop user's UID.
3. **Pinned TLS Over Loopback:** Communication occurs strictly over `127.0.0.1` using pinned TLS certificates shipped with the binary.
4. **Memory-Only CSRF Authentication:** The daemon's CSRF token is kept strictly in ephemeral RAM and transmitted only to the validated loopback daemon. **It is never written to disk, never logged, never included in history, and never exported.**
5. **Read-Only RPCs:** The widget calls two read-only RPC methods:
   * `GetUserStatus`: Resolves the active signed-in plan.
   * `RetrieveUserQuotaSummary`: Fetches live 5-hour and weekly quota buckets, as well as per-model operational status.
6. **Strict Privacy Boundary:** The monitor **never** accesses prompts, project source code, file trees, conversations, or authentication OAuth refresh tokens. It does not monitor `gemini.google.com` (which operates under a separate consumer web quota).

---

## 3. Deep Dive: Codex CLI (v20.1.0 Native Auth)

Starting with version 20.1.0, AI Usage Monitor features **native credential and quota discovery for Codex CLI**:

* **Direct Local Auth:** Automatically reads the local CLI authentication state (`~/.codex/` / session tokens) to query official 5-hour and weekly quota windows.
* **No Browser Scraping Needed:** Operates completely independently of Browser Sync Labs or browser cookies.
* **Automatic Fallback:** If local authentication is missing or expired, the card smoothly falls back to local request tracking against configured plan limits.

---

## 4. Claude Code & GitHub Copilot

### Claude Code:
* Monitors local session transcript directories to count prompts and tool calls.
* Tracks usage against Claude Code's standard 5-hour session allowances and weekly limits.
* Optional Browser Sync Labs can synchronize account-level usage if signed into Anthropic Console.

### GitHub Copilot:
* Tracks local completion requests and chat interactions.
* **Organization Seat Metrics:** You can optionally provide a GitHub Personal Access Token (PAT) with `read:org` scope to retrieve organization-wide Copilot seat assignments, active users, and billing plans via GitHub's official REST API.

---

## 5. Browser Sync Labs (Opt-In Experimental)

**Browser Sync Labs** is an optional advanced feature that extracts authenticated session cookies from local browser profiles (Chrome, Chromium, Brave, Edge, Firefox) to query web-only account portals.

### Security Guarantees & Operational Boundaries:
* **Disabled by Default:** Requires explicit user activation in settings.
* **Encrypted Cookie Decryption:** Uses KWallet or `libsecret` to decrypt Chromium cookie databases locally.
* **Zero Persistence:** Browser cookies are **never** stored in the SQLite database, never exported in JSON/CSV dumps, and never included in diagnostics.
* **Circuit Breaker:** If an endpoint returns an authentication error (HTTP 401/403), the sync engine immediately trips a circuit breaker and pauses requests to prevent triggering vendor session revocation or account lockouts.

---

## 6. Public Evidence & Catalog Expiry Rule

Pricing catalogs and plan allowances in AI Usage Monitor are bound by strict audit criteria:

* **30-Day Expiry Window:** Every public price reference is stamped with an audit date and expires after 30 days.
* **Graceful Unavailability:** When a pricing row expires without a renewed audit, the estimate becomes **Unavailable** rather than displaying stale or obsolete numbers.
* **Commercial vs. Personal Ranges:** Tools like JetBrains AI with tiered personal/commercial pricing display explicit ranges (e.g., `$10.00 – $20.00/mo`) when account type is undetermined, avoiding artificial minimum-cost guesses.
