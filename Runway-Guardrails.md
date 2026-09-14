# Budget Control & Runway Guardrails

AI Usage Monitor features an enterprise-grade, deterministic **Budget Control** engine. It provides early warnings and pacing calculations to prevent surprise bills and quota exhaustion **without ever calling an external LLM, running inference, or modifying your cloud accounts**.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/budget-control.png" alt="Budget Control Settings" width="560"><br>
  <i>Budget Control policy editor: Define spending limits, configure calendar periods, and set warning/critical thresholds.</i>
</p>

---

## 1. Core Architecture & Policy Dimensions

A Budget Control policy evaluates observed financial data against a configured threshold. Each policy is defined by three strict dimensions:

1. **Source:** The specific cloud provider or local assistant being tracked.
2. **Value Class:**
   * **Actual:** Evaluates only provider-verified billing and cost numbers (e.g., OpenAI Admin API spend).
   * **Estimated:** Evaluates only price-catalog derived token costs.
   *(Actual and Estimated metrics are never mixed in a single policy).*
3. **Aggregation Mode:**
   * **Aggregate:** Tracks account-wide or gateway-wide spend.
   * **Scoped:** Isolates spend to a specific project ID, workspace, or model identifier (e.g., OpenAI project `proj_prod`).

### Minor-Unit Financial Math:
All limits and monetary values are stored internally as 64-bit integers in currency **minor units** (e.g., USD cents, EUR cents, JPY yen). This completely eliminates floating-point rounding errors and precision drift.

---

## 2. Billing Periods & Exact Timezone Calendars

AI Usage Monitor supports five distinct billing cycle structures:

| Billing Cycle | Period Boundaries | Timezone Handling |
| :--- | :--- | :--- |
| **Calendar Day** | `00:00:00` to `23:59:59` | Selected IANA Timezone |
| **ISO Week** | Monday `00:00:00` to Sunday `23:59:59` | Selected IANA Timezone |
| **Calendar Month** | 1st day of month to last day | Selected IANA Timezone |
| **Anchored Month** | Specified day of month (1–28) | Selected IANA Timezone |
| **Verified Provider Reset** | Derived from provider reset timestamp | UTC / Provider Native |

### Daylight Saving Time (DST) Precision:
Calendar boundaries are mapped to exact half-open UTC intervals:
$$[\text{start\_time}, \; \text{end\_time})$$
The start timestamp is inclusive, while the end timestamp is exclusive. This mathematical contract ensures that 23-hour spring-forward days and 25-hour fall-back days are calculated with exact hour counts without losing or double-counting data.

---

## 3. Pacing Engine (`budget-pacing-v2`)

The pacing engine analyzes your historical spend trajectory to calculate real-time runway metrics:

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/loofiboss-bit/plasma-ai-usage-monitor/images/attention-state.png" alt="Attention State Warning" width="480"><br>
  <i>Critical attention state: Widget flags imminent budget overrun and highlights the affected policy.</i>
</p>

### Key Pacing Metrics:
* **Safe Today:** The maximum amount you can spend today without exceeding your remaining budget over the rest of the period:
  $$\text{Safe Today} = \max\left(0, \; \min\left(\text{Remaining Budget},\; \text{Pro-Rata Daily Allowance}\right)\right)$$
  *(Safe Today is strictly non-negative; it clamps at 0 if you are already ahead of pace).*
* **Remaining Daily Allowance:** Calculated as:
  $$\text{Allowance} = \frac{\text{Remaining Budget}}{\text{Remaining Calendar Days (including today)}}$$
* **Projected Spend:** Statistically forecast spend at the period boundary based on completed historical UTC days.
* **Predicted Overrun Timestamp:** The exact projected moment when the budget limit will be breached at current consumption rates.

---

## 4. Deterministic Quota Runway

For token and request allowances (such as Antigravity 5-hour rolling quotas or rate-limited endpoints), the **Quota Runway** engine estimates when remaining units will be depleted.

### Qualification Requirements:
To prevent false alarms caused by temporary network blips, runway calculation requires:
* At least **4 compatible quota observations** spanning at least **15 minutes**.
* The most recent observation must be no older than **15 minutes**.
* The provider must maintain a stable reset schedule, limit, and window unit.

---

## 5. Risk Hierarchy & Alert Notifications

Policies evaluate risk in a strict deterministic order:

```
┌──────────────────────────────────────────────────────────┐
│ 1. UNAVAILABLE (Data missing, reason code displayed)     │
├──────────────────────────────────────────────────────────┤
│ 2. EXCEEDED   (Spend ≥ 100% of policy limit)             │
├──────────────────────────────────────────────────────────┤
│ 3. CRITICAL   (Spend ≥ Critical threshold, e.g. 90%)     │
├──────────────────────────────────────────────────────────┤
│ 4. WARNING    (Spend ≥ Warning threshold or Overrun pred)│
├──────────────────────────────────────────────────────────┤
│ 5. SAFE       (Spend within normal pacing allowances)    │
└──────────────────────────────────────────────────────────┘
```

### Notification Safeguards:
* **Persist-Before-Delivery:** The alert state is recorded in SQLite before calling `KNotifications`. If Plasmashell restarts, alert states are preserved.
* **Alert Cooldown:** Prevents notification spamming during heavy burst usage.
* **Snooze Support:** Individual policies can be snoozed until the start of the next billing period.
