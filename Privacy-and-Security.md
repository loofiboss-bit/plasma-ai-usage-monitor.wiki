# Privacy, Security & Data Boundaries

AI Usage Monitor is engineered from the ground up under a **zero-trust, local-first privacy architecture**. It treats your API keys, local code, and AI usage patterns as sensitive personal data.

---

## 1. Core Security Tenets

1. **Zero Telemetry:** The application contains no analytics tracking, no crash-reporting telemetry, and no centralized ping-back servers.
2. **Direct Network Connections Only:** Network traffic occurs strictly between your desktop and the explicit AI provider endpoints you configure.
3. **Hardware & Wallet Encrypted Secrets:** API keys and credentials are never stored in plaintext configuration files or environment variables. They are encrypted using **KDE Wallet (`kwallet6`)**.
4. **Local SQLite Storage:** All usage statistics, timestamps, and model interactions are stored strictly in an embedded SQLite database on your machine (`~/.local/share/plasma-ai-usage-monitor/usage_history.db`).
5. **No Unsolicited Inference:** Scheduled background checks query only usage, billing, or model discovery endpoints. They **never execute prompts, completions, or embeddings**.

---

## 2. Credential Protection Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    KDE Plasma Desktop                       │
├──────────────────────────────┬──────────────────────────────┤
│ QML Plasmoid (Frontend)      │ Native C++20 Plugin (Backend)│
└──────────────────────────────┴──────────────┬───────────────┘
                                              │ D-Bus (Encrypted)
                                              ▼
                                 ┌─────────────────────────┐
                                 │   KDE Wallet Service    │
                                 │       (kwalletd6)       │
                                 └─────────────────────────┘
```

* **Storage Isolation:** When you click **Apply** in Settings, keys are transferred over local session D-Bus directly to `kwalletd6`.
* **No Plaintext Fallback:** If KWallet is disabled or unavailable, AI Usage Monitor refuses to save keys in cleartext files on disk.
* **Redacted Memory Handling:** Sensitive string buffers in the native C++ plugin are kept out of error logs, crash dumps, and diagnostics.

---

## 3. Local Assistant Integrations

### Google Antigravity 2.x Security Model:
The native integration with Antigravity 2.x adheres to strict isolation boundaries:
* **Loopback Binding Only:** Connects strictly to `127.0.0.1`.
* **Process Verification:** Inspects Linux `/proc` to guarantee that the listening `language_server` process belongs to your exact User ID (`getuid()`).
* **Pinned TLS Certificates:** Validates the connection using the TLS certificate shipped with the local Antigravity binary.
* **Ephemeral In-Memory CSRF:** The daemon's CSRF authentication token is retained exclusively in volatile RAM. It is **never logged, never persisted to SQLite, and never exported**.
* **Zero Access to Code or Conversations:** The monitor calls only two specific read-only RPC methods (`GetUserStatus` and `RetrieveUserQuotaSummary`). It **never accesses open files, git repositories, prompts, chat histories, or OAuth refresh tokens**.

### Codex CLI Native Auth:
* Reads existing local session tokens from `~/.codex/`.
* Queries official quota windows directly without running browser cookie extraction or inspecting system keyrings.

### Browser Sync Labs (Opt-In Only):
* Browser Sync Labs is disabled by default.
* If activated, it decrypts local session cookies using KWallet/libsecret to query web account dashboards.
* **Strict Boundary:** Decrypted session cookies are used purely in-memory for the duration of the HTTP query. **They are never stored in the database, never written to log files, and never included in diagnostics or exports.**

---

## 4. Network Boundaries & Prometheus

* **Prometheus Default:** The built-in metrics HTTP server (`:9464`) binds exclusively to loopback (`127.0.0.1`).
* **LAN Scraping:** Binding to `0.0.0.0` requires explicit confirmation in settings. Metrics exported via Prometheus contain only numerical counts, model names, and currencies—**never API tokens, passwords, or raw organizational IDs**.

---

## 5. Diagnostics & Redaction Guarantees

When using the **Copy support report** feature in **Settings → Diagnostics**:
* All API keys and bearer tokens are permanently stripped.
* Hostnames, query strings, and custom base URLs are sanitized.
* Account numbers, project IDs, and personal filesystem paths are removed.
* You can safely paste support reports into public GitHub issues without leaking credentials.
