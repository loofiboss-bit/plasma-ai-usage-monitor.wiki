# Troubleshooting & Diagnostics Guide

When unexpected behavior occurs, AI Usage Monitor provides deterministic diagnostic tooling to pinpoint the root cause before you resort to reinstalling or clearing databases.

---

## 1. Native Diagnostics Panel

The first step in any troubleshooting process is checking the built-in Diagnostics screen:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/settings-view.png" alt="Settings & Diagnostics Panel" width="560"><br>
  <i>Settings Diagnostics view: Verifies frontend and plugin versions, install layers, KWallet access, database status, and catalog versions.</i>
</p>

1. Open widget **Settings → Diagnostics**.
2. Review the core health indicators:
   * **Frontend Layer:** Path and version of the QML package.
   * **Loaded Plugin:** Path and version of the compiled C++ library.
   * **KWallet & Secrets:** Access state of the KDE Wallet subsystem.
   * **History Database:** SQLite integrity and table status.
   * **Catalog Validity:** Expiration status of pricing definitions.
3. Use the **Copy support report** button to generate a redacted diagnostic summary (see [Section 9](#9-generating-a-redacted-support-report)).

---

## 2. Widget Missing After Installation

If the widget does not appear in Plasma's **Add Widgets** drawer after installing:

1. **Verify Plasma Applet Registration:**
   ```bash
   kpackagetool6 --type Plasma/Applet --show com.github.loofi.aiusagemonitor
   ```
2. **Reload the Plasma Desktop Session:**
   ```bash
   ./scripts/reload_plasma.sh
   # Or directly via systemd:
   systemctl --user restart plasma-plasmashell.service
   ```
3. If still missing, log out and back in to force KPackage index cache regeneration.

---

## 3. "Plugin Missing or Mismatched" (Recovery Screen)

If the widget displays the recovery screen shown below, the QML frontend was unable to link against the compiled C++ plugin (`AIUsageMonitorPlugin.so`):

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/plugin-recovery.png" alt="Plugin Recovery Screen" width="560"><br>
  <i>In-widget recovery screen showing version mismatch or missing native plugin binary.</i>
</p>

### Root Causes & Solutions:
* **Cause A: Installed Only via KDE Store:** The KDE Store cannot install compiled C++ system binaries.
  * **Fix:** Install the matching system package via Fedora COPR (`sudo dnf install plasma-ai-usage-monitor`) or Arch AUR (`yay -S plasma-ai-usage-monitor`).
* **Cause B: Out-of-Sync Update:** The frontend plasmoid was updated, but the native library was not recompiled or restarted.
  * **Fix on Fedora:**
    ```bash
    sudo dnf reinstall plasma-ai-usage-monitor
    systemctl --user restart plasma-plasmashell.service
    ```
  * **Fix for Source Builds:** Recompile and reinstall via `./scripts/install_bootstrap.sh`.

---

## 4. Resolving Stale Version Shadowing

If you previously installed a test build or KDE Store package into your home folder, it will shadow (override) the official system package:

1. **Check Detected Version Layers:**
   ```bash
   ./scripts/show_installed_versions.sh
   ```
2. **Remove the Shadowing User-Local Package:**
   ```bash
   kpackagetool6 --type Plasma/Applet --remove com.github.loofi.aiusagemonitor
   ./scripts/reload_plasma.sh
   ```
3. Confirm in **Settings → Diagnostics** that the active frontend is loaded from `/usr/share/plasma/plasmoids/`.

---

## 5. KWallet Fails to Open or Save Keys

AI Usage Monitor enforces hardware/wallet encryption and intentionally includes **no plaintext fallback** for secret API keys.

1. **Check Wallet Status via D-Bus:**
   ```bash
   qdbus org.kde.kwalletd6 /modules/kwalletd6 org.kde.KWallet.isOpen kdewallet
   ```
2. **Open KDE Wallet Configuration:**
   * Open **System Settings → KDE Wallet**.
   * Ensure **Enable the KDE wallet subsystem** is checked.
   * Confirm that your default wallet is unlocked.
3. Restart the widget settings window to retry connection.

---

## 6. Provider Returns HTTP 401, 403, or 429

* **HTTP 401 (Unauthorized):** Verify your API key in **Settings → Providers**. Re-enter the key and click **Apply** before testing. Ensure no stray whitespace was copied.
* **HTTP 403 (Forbidden):**
  * **OpenAI:** To monitor organization usage and billing, OpenAI requires an **Admin API Key** (`sk-admin-...`), not a standard project completion key.
  * **Anthropic:** Confirm that the token has administrative permissions enabled in Anthropic Console.
* **HTTP 429 (Rate Limited):** You have exceeded provider request thresholds. The widget automatically backs off and waits for the timestamp specified in provider rate-limit headers.

---

## 7. Provider Connected, but Usage/Cost is "Unknown" (`—`)

This is standard behavior for providers that do not expose public usage APIs:
* Providers like **Groq, Mistral, Google Gemini, Cerebras, and Fireworks** only provide model listing endpoints.
* AI Usage Monitor verifies connectivity, but will **never invent fake usage numbers**. Token usage will remain `—` until the provider exposes an official reporting endpoint.

---

## 8. Budget Policy or Runway Shows "Unavailable"

If a budget card or runway indicator displays **Unavailable**, hover or open the card to read the typed reason code:

| Reason Code | Explanation | Resolution |
| :--- | :--- | :--- |
| `no-data` | No observations recorded yet for this provider. | Trigger a manual verification or wait for the first scheduled poll. |
| `insufficient-samples` | The statistical engine lacks required history (e.g. 3 days for spend mean, 4 samples over 15m for runway). | Allow normal activity to accumulate over the required timeframe. |
| `mixed-value-class` | The policy attempted to mix actual provider billing with estimated token pricing. | Keep actual and estimated policies separated. |
| `mixed-currency` | A gateway (e.g. LiteLLM) reported multiple currencies in the same window. | Select a specific currency filter in the policy settings. |
| `unstable-reset` | The provider's reported reset timestamp fluctuated unpredictably. | The monitor refuses to estimate reset pacing until reset timestamps stabilize. |

---

## 9. Generating a Redacted Support Report

If you need to open an issue on GitHub, generate a safe, redacted support bundle:

1. Open **Settings → Diagnostics**.
2. Click **Copy support report**.
3. Paste the result into your GitHub issue.

### Redaction Guarantee:
The built-in reporting engine automatically strips:
* All API keys and bearer tokens.
* KWallet credentials and wallet names.
* Full endpoint URLs and query parameters.
* Account IDs and organization project IDs.
* Usernames and home directory paths.
