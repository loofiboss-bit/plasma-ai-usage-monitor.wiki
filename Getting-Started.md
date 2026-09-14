# Getting Started with AI Usage Monitor

This guide walks you through adding AI Usage Monitor to your KDE Plasma desktop, configuring your first source via **Guided First Success**, and customizing your panel layout.

---

## 1. Add the Widget to Your Desktop or Panel

1. Right-click any open space on your Plasma panel or desktop background.
2. Select **Add Widgets...** (or press `Meta+Alt+A`).
3. Search for **AI Usage Monitor** in the widget explorer.
4. Drag the widget to your panel or double-click to place it.
5. Click the widget icon. On a fresh installation, the **Guided First Success** wizard launches automatically.

*(If you previously dismissed setup, open the widget and click **Resume setup**, or navigate to **Settings → Providers**).*

---

## 2. Complete Guided First Success

The onboarding wizard ensures you reach a verified, working source before configuring complex policies or secondary integrations.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/guided-first-success.png" alt="Guided First Success Screen" width="560"><br>
  <i>Guided First Success onboarding: Select a tracked category, choose a source, and review expected monitoring capabilities.</i>
</p>

### Step-by-Step Setup:
1. **Select Tracking Category:**
   * **Local Coding Assistant:** Track tools already installed on your machine (Google Antigravity 2.x, Claude Code, Codex CLI, GitHub Copilot, Cursor). Requires no API keys.
   * **Cloud API Provider:** Track account usage, spend, or balances from providers like OpenAI, Anthropic, Gemini, OpenRouter, or DeepSeek.
   * **Gateway Aggregate:** Track centralized usage through a LiteLLM Proxy gateway.
2. **Select One Source:** Sources that return actionable usage or quota metrics appear first. Connectivity-only checks appear lower.
3. **Review Monitoring Level:** The wizard displays exactly what data will be available (e.g., *"Actual usage and spend"* vs. *"Balance and connectivity"* vs. *"Local activity estimate"*).
4. **Enter Required Credentials:**
   * Enter your API key, admin token, or endpoint URL.
   * Clicking **Save and verify** encrypts the credential directly into **KWallet**.
5. **Run Verification:**
   * For cloud providers, the monitor issues a safe, read-only inspection request (**never sending inference or consuming tokens**).
   * For local tools, the monitor tests the authenticated loopback daemon or local state path.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/verified-success.png" alt="Verified Success Screen" width="560"><br>
  <i>Successful verification: Confirms connection status, latency, and returned capability level before saving.</i>
</p>

6. **Inspect Result Quality:** Review the green verification confirmation before proceeding to the main dashboard.

---

## 3. Navigating the Overview Popup

Once configured, clicking the widget opens the main Overview popup:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/overview-popup.png" alt="Overview Popup Layout" width="560"><br>
  <i>Overview popup layout showing Daily Focus, summary metrics, and categorized source cards.</i>
</p>

### Key Interface Elements:
* **Daily Focus Banner:** Highlights the single most critical item needing your attention—such as an impending quota reset, a critical budget threshold, or an authentication error.
* **Top Metric Badges:**
  * **Lowest Live Quota:** The smallest remaining percentage across all active live quota windows (e.g., Antigravity 5-hour window, Codex weekly allowance).
  * **Next Reset:** The exact countdown to the earliest scheduled reset.
  * **Actual Spend:** Provider-verified billing totals, segregated by currency (e.g., `$12.40 USD`).
  * **Active Sources:** Count of operational sources providing live data.
* **Source Rows:** Grouped into active providers, local tools, and connection checks. Clicking any row opens **Source Detail** for deep metric provenance and freshness logs.

---

## 4. Selecting Your Compact Panel Display

You can configure what information AI Usage Monitor displays when sitting compactly in your Plasma taskbar:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/panel-lowest-quota.png" alt="Panel in Lowest Quota Mode" width="480"><br>
  <i>Plasma panel showing compact Lowest Quota mode (`Antigravity 42%`).</i>
</p>

1. Right-click the widget in your panel and select **AI Usage Monitor Settings...**
2. In the **General** tab, find **Compact display**:
   * **Lowest quota (Recommended for developers):** Always displays the lowest remaining synchronized quota and source name (e.g., `Antigravity 42%`).
   * **Attention:** Stays minimal during normal operation, but highlights the panel when an error occurs or a budget threshold is crossed.
   * **Next reset:** Displays the countdown to the nearest window reset (e.g., `Reset in 1h 14m`).
   * **Actual spend:** Displays daily or monthly verified spend in your primary currency.
   * **Active sources:** Displays the number of functioning sources.
   * **Icon only:** Clean status icon with an alert dot if attention is needed.

---

## 5. Validate Health in Diagnostics

After your first source is active, open **Settings → Diagnostics** to confirm system readiness:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/settings-view.png" alt="Settings and Diagnostics" width="560"><br>
  <i>Settings interface: Configure general preferences, provider details, budget guardrails, and run system diagnostics.</i>
</p>

* **Plugin Status:** Verifies that both the QML plasmoid and compiled C++ Qt plugin are on matching versions (`20.1.0`).
* **KWallet Status:** Confirms the wallet is open and accessible.
* **Database:** Confirms `usage_history.db` is operational.
* **Catalogs:** Verifies that provider and subscription pricing definitions are loaded and valid.

---

## 6. Next Steps

Now that your first source is verified:
* Add additional providers or local tools: **[API Providers](Providers)** · **[Subscription Tools](Subscription-Tools)**
* Protect against unexpected overages: **[Budget Control & Guardrails](Runway-Guardrails)**
* Explore historical trends and Prometheus export: **[History & Integrations](History-and-Integrations)**
