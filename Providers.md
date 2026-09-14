# API Providers: Setup & Capability Matrix

AI Usage Monitor connects directly to upstream AI provider endpoints to monitor account usage, billing metrics, credit balances, and service health. 

All scheduled polling requests are **strictly read-only**. The monitor queries administrative reporting or discovery endpoints and **never issues billable inference requests** (such as completion or chat generation calls).

---

## 1. Provider Capability Matrix (Catalog v7)

The table below documents the authoritative monitoring capability for each provider supported by the v20.1.0 engine:

| Provider | Monitoring Level | Scheduled Endpoints | Scope | Token Usage Available? | Spend / Billing Available? |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **OpenAI** | Actual account usage & spend | `GET /organization/usage/completions`<br>`GET /organization/costs` | Organization / Project / Model | ✅ Yes | ✅ Yes (Admin Key) |
| **Anthropic** | Actual account usage & spend | `GET /organizations/usage_report/messages`<br>`GET /organizations/cost_report` | Organization / Workspace | ✅ Yes | ✅ Yes (Admin Key) |
| **OpenRouter** | Actual key usage & balance | `GET /key` | Key / Account | ✅ Yes | ✅ Yes (Credits) |
| **LiteLLM Proxy** | Gateway aggregate spend | `GET /spend/logs` | Proxy Gateway | ✅ Yes | ✅ Yes |
| **DeepSeek** | Balance & connectivity | `GET /models`<br>`GET /user/balance` | Account | ❌ No | ✅ Balance Only |
| **Google Gemini** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Google Veo** | Connectivity & model discovery | `GET /models/{model}` | API Key | ❌ No | ❌ No |
| **Mistral AI** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Groq** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **xAI / Grok** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Ollama Cloud** | Connectivity & model discovery | `GET /models` | Account | ❌ No | ❌ No |
| **Together AI** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Cohere** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Azure OpenAI** | Connectivity & model discovery | `GET /openai/models?api-version=...` | Deployment | ❌ No | ❌ No |
| **AWS Bedrock** | Connectivity & model discovery | `GET /foundation-models` | AWS Region | ❌ No | ❌ No |
| **Cerebras** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Fireworks AI** | Connectivity & model discovery | `GET /models` | API Key | ❌ No | ❌ No |
| **Perplexity** | Connectivity & model discovery | `GET /v1/models` | API Key | ❌ No | ❌ No |

---

## 2. Configuring Providers in Settings

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/provider-settings.png" alt="Provider Configuration Screen" width="560"><br>
  <i>Provider configuration pane: Search providers, inspect active monitoring levels, enter credentials, and configure polling.</i>
</p>

### Key Configuration Concepts:
1. **Search & Detail Pane:** Open **Settings → Providers**. Selecting any provider in the left list displays its dedicated configuration pane on the right.
2. **Staged Changes:** All credential and endpoint edits remain staged until you click **Apply**. Clicking **Cancel** discards unapplied changes without touching KWallet.
3. **Safe Verification:** Clicking **Verify / Test connection** triggers an immediate read-only HTTP request using the staged settings. Green verification confirms credential validity, returned HTTP status code, and latency.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/provider-intelligence.png" alt="Provider Intelligence Detail" width="560"><br>
  <i>Provider intelligence view: Shows live endpoint connectivity, response latency, and available model catalog.</i>
</p>

---

## 3. Dedicated Provider Setup Guides

### OpenAI: Standard Key vs. Admin API Key
* **Standard Key (`sk-...`):** OpenAI's standard project keys can only list models. The card will report *Connectivity only*.
* **Admin API Key (`sk-admin-...`):** To view organizational token usage and actual dollar costs:
  1. Go to **OpenAI Dashboard → Settings → Admin Keys**.
  2. Generate a key with `Organization: Read` and `Projects: Read` permissions.
  3. Paste the admin key into AI Usage Monitor.
  4. The monitor queries `/organization/usage/completions` and `/organization/costs`, populating token breakdown (input, output, audio, reasoning) and project/model line items.

### Anthropic: Two Simultaneous Monitoring Levels
* Anthropic supports dual authentication:
  * **API Key (`sk-ant-...`):** Proves model connectivity via `/v1/models`.
  * **Admin API Key (`sk-ant-admin-...`):** Queries Anthropic's organization usage and cost reporting endpoints.
* Both can be configured simultaneously. Cache-creation input tokens and cache-read input tokens are tracked as separate, explicit metrics.

### OpenRouter
* Queries `https://openrouter.ai/api/v1/key`.
* Reports total token usage, remaining account credit balance, and key-specific spend limits without requiring an administrative master token.

### LiteLLM Proxy Gateway
* **Target:** Centralized LLM gateway instances.
* Enter your proxy base URL (e.g., `https://litellm.company.internal` or `http://localhost:4000`) and master/user key.
* The monitor polls `GET /spend/logs` to retrieve spend and request volume across upstream models.
* *Note:* If multiple currencies exist in LiteLLM logs, they are maintained as separate rows; currencies are never summed.

### DeepSeek
* DeepSeek exposes `GET /user/balance`.
* Requires a standard DeepSeek API key. Displays available balance, currency (CNY/USD), and grant expiration timestamps.

### Enterprise Gateways (Azure OpenAI & AWS Bedrock)
* **Azure OpenAI:** Requires your custom resource endpoint (`https://<resource-name>.openai.azure.com`), API version string, and deployment key.
* **AWS Bedrock:** Requires AWS region identifier, access key ID, and secret access key with `bedrock:ListFoundationModels` policy permission.

---

## 4. Advanced Settings: Custom Base URLs & Proxies

Toggle the **Advanced** switch at the top of the provider detail pane to reveal:
* **Custom Base URL:** Route requests through internal proxies, Cloudflare AI Gateway, or local mocks (e.g., `https://gateway.ai.cloudflare.com/v1/...`).
* **Refresh Interval:** Adjust polling frequency (default: 15 minutes for usage endpoints, 60 minutes for discovery endpoints).
* **Request Timeout:** Configurable network timeout (default: 10 seconds).
