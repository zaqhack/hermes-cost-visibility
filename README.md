# 💸 Hermes Cost Visibility

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Hermes Desktop Plugin](https://img.shields.io/badge/Hermes-Desktop%20Plugin-4ade80)](https://hermes-agent.nousresearch.com)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue)](#why-this-exists)

**See what every chat costs — right inside your Hermes Desktop sidebar.**

No InfluxDB. No Grafana. No collector daemon. Drop it in and every session row across your local and remote agents immediately gets a clean, tabular-aligned cost pill.

<p align="center">
  <img src="assets/sidebar-pills.png" alt="Hermes Desktop Chats sidebar showing green settled cost pills, slate local estimates, and muted $0.00 pills across multiple agents" width="460" />
</p>

---

## Why this exists

When you run multiple agents, long coding sessions, and background cron jobs, token spend adds up quietly out of sight. **Hermes Cost Visibility** puts real-time session spend directly where your eyes already live — next to every chat title in the sidebar — without requiring any external observability stack.

- **Works out of the box (Zero Infra):** Reads local session cost data (`actual_cost_usd` & `estimated_cost_usd`) directly from Hermes across every connected machine (`host.agents()` + `host.listPersistedSessions()`).
- **Lineage-aware reconciliation:** Automatically sums rotated auto-compression segments (`lineage_root_id`) so long chats never lose their earlier spend after compaction.
- **Live streaming spend:** Tracks the active chat's spend mid-turn via `host.state.focusedUsage`.
- **Native Settings page:** Tune high-spend warning thresholds, poll interval, and `$0.00` alignment pills under **Settings › Plugins → Session Cost Display**.
- **Clean extension seam:** Exposes `window.__hermesSessionCostBus` so optional companion plugins can upgrade pills with settled fleet totals and clickable Grafana drill-down links.

---

## Reading the Pills

| Pill Style | Meaning |
|---|---|
| 🟢 **Green** (`$0.40`, `$8.52`) | Settled / actual cost (local `actual_cost_usd` or settled InfluxDB total via `hermes-cost-links`) |
| ⚪ **Slate** (`$0.42`) | Local Hermes estimate (`estimated_cost_usd` — hovers with `~` prefix) |
| 🟠 **Amber** (`$12.40`) | High-spend session at or above your threshold (default `$10`, configurable) |
| ⚫ **Muted** (`$0.00`) | Unpriced / free / brand-new chat (toggleable in Settings; keeps chat titles aligned) |

---

## Install

### Option 1 — Hermes Desktop UI (1 click)
Open **Hermes Market / Plugins → Install from Git** and paste:

```text
zaqhack/hermes-cost-visibility
```

### Option 2 — Manual copy
Copy `plugin.js` into your Hermes Desktop plugins directory:

- **macOS / Linux:** `~/.hermes/desktop-plugins/hermes-cost-visibility/plugin.js`
- **Windows:** `%LOCALAPPDATA%\hermes\desktop-plugins\hermes-cost-visibility\plugin.js`

Reload with `Ctrl+K` / `⌘K` → **Reload desktop plugins**.

---

## The 3-Plugin Cost Stack

Use **Plugin #1** by itself, or stack #2 and #3 when you want fleet-wide InfluxDB metrics and clickable Grafana drill-downs:

| # | Repo | What it does | Requires |
|---|---|---|---|
| **1** | **[`zaqhack/hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** *(this repo)* | Sidebar cost pills + local reconciliation (UI only) | Nothing |
| **2** | **[`zaqhack/hermes-cost-shipper`](https://github.com/zaqhack/hermes-cost-shipper)** | Real-time agent hook plugin shipping reconciled costs & tool metrics to InfluxDB v2 | InfluxDB v2 |
| **3** | **[`zaqhack/hermes-cost-links`](https://github.com/zaqhack/hermes-cost-links)** | Upgrades #1's pills with settled InfluxDB totals + clickable Grafana Preview Pane links + ready-to-import dashboards | #1 + #2 + Grafana |

---

## License

[MIT](LICENSE)
