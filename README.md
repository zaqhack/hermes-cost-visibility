# Hermes Cost Visibility

Compact, live **session cost pills** (`$0.40`, `$10.56`, `$0.00`) right in the **Hermes Desktop** Chats sidebar — with **zero external dependencies**. No InfluxDB, no Grafana, no collector required.

## Features

- **Pure UI, zero setup:** Reads persisted session costs (`actual_cost_usd` / `estimated_cost_usd`) directly from Hermes across every connected agent (`host.agents()` + `host.listPersistedSessions()`).
- **Lineage reconciliation:** Sums rotated auto-compression segments (`lineage_root_id`) so long chats don't split their cost across compactions.
- **Live streaming updates:** Follows active turn spend in real time from `host.state.focusedUsage`.
- **Color-coded pills:**
  - **Green** — settled / actual cost
  - **Slate** — local Hermes estimate
  - **Amber** — high spend (configurable threshold, default `$10`)
  - **Muted `$0.00`** — unpriced rows (toggleable, keeps chat titles aligned)
- **Native Settings integration:** Configure threshold, refresh interval, and `$0.00` visibility under **Settings › Plugins → Session Cost Display** (or from the bottom-right status-bar chip).
- **Extensible:** Exposes `window.__hermesSessionCostBus` so companion telemetry plugins (such as [`hermes-spend-dashboards/plugins/influxdb-spend`](https://github.com/zaqhack/hermes-spend-dashboards/tree/main/plugins/influxdb-spend)) can upgrade pills with fleet-wide InfluxDB totals and clickable Grafana Preview-Pane drill-down links.

## Install

### Option 1 — Hermes Desktop UI (recommended)
Open **Hermes Market / Plugins → Install from Git** and paste:

```
zaqhack/hermes-cost-visibility
```

### Option 2 — Manual copy
Copy `plugin.js` into your Hermes Desktop plugins folder:

- **macOS / Linux:** `~/.hermes/desktop-plugins/hermes-cost-visibility/plugin.js`
- **Windows:** `%LOCALAPPDATA%\hermes\desktop-plugins\hermes-cost-visibility\plugin.js`

Then reload plugins (`Ctrl+K` / `⌘K` → **Reload desktop plugins**).

## License

MIT
