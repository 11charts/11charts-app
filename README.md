<p align="center"><img src="https://11charts.xyz/logo.png" width="64" alt="11Charts"></p>

# 11Charts

**11Charts** is a free order flow terminal for crypto, available for Windows
10/11 (64-bit) and macOS 13+ (Apple Silicon). It streams the full order flow —
footprint charts, delta clusters, CVD, TPO profiles, big trades, liquidations,
DOM and tick replay — from Bybit, Hyperliquid, Binance spot and Coinbase spot,
and archives every tick to a local tape archive on the trader's own disk.

This is our public repository. The terminal's source code is proprietary; this
repository hosts product information, documentation links and release notes.

## Download

11Charts is free. Download the current build at
**[11charts.xyz/download](https://11charts.xyz/download)**.
The runtime is bundled — no installer, no Java installation required.

## Markets and data sources

| Exchange | Markets | Data |
| --- | --- | --- |
| Bybit | Perpetuals, spot | Real-time public WebSocket and REST |
| Hyperliquid | Perpetuals | Real-time public WebSocket |
| Binance | Spot | Real-time public WebSocket and REST |
| Coinbase | Spot | Real-time public WebSocket and REST |

## Order flow and charts

- **Footprint (FPBS)** — bid and ask volume at every price level inside the bar, stacked imbalances, unfinished auctions. [Docs](https://11charts.xyz/helpcenter/article/footprint-fpbs)
- **Delta clusters** — the buy-versus-sell at every price, with imbalance highlighting. [Docs](https://11charts.xyz/helpcenter/article/delta-clusters)
- **Delta bars** — bars built from delta instead of time; noise filtered by construction. [Docs](https://11charts.xyz/helpcenter/article/delta-bars)
- **CVD** — cumulative volume delta as a pane or overlay, with a per-bar split strip. [Docs](https://11charts.xyz/helpcenter/article/cvd)
- **Volume profile (CPL & CPR)** — composite volume profile panes beside the chart, multi-day structure. [Docs](https://11charts.xyz/helpcenter/article/volume-profile)
- **TPO profiles & TPO Flow** — session letters, POC and value area, split profile. [Docs](https://11charts.xyz/helpcenter/article/tpo-profiles)
- **Big Trades** — the market's big prints as bubbles, sized by notional, with months of history. [Docs](https://11charts.xyz/helpcenter/article/big-trades)
- **Liquidations (Rekt)** — forced closures drawn on the chart where they fire. [Docs](https://11charts.xyz/helpcenter/article/liquidations-rekt)
- **Open Interest** — live positioning beside the tape. [Docs](https://11charts.xyz/helpcenter/article/open-interest)
- **Auto markers** — daily open/high/low/close, VWAP, POC, VAH/VAL, weekly and previous-day levels, drawn and synced across every view. [Docs](https://11charts.xyz/helpcenter/article/chart-settings)
- **DOM ladder** — live depth of market, resting size on both sides. [Docs](https://11charts.xyz/helpcenter/article/dom-ladder)
- **Candle types & periods** — classic candles, bid-ask bars, range and tick candles, every period family. [Docs](https://11charts.xyz/helpcenter/article/candle-types)
- **VWAP** — volume-weighted average price with the full drawing suite. [Docs](https://11charts.xyz/helpcenter/article/vwap)
- **Drawings** — Fibonacci, regression, profiles, text; magnet mode and full undo. [Docs](https://11charts.xyz/helpcenter/article/drawings)
- **Trade-size ladder** — trades bucketed into size tiers; pick which tiers count as big. [Docs](https://11charts.xyz/helpcenter/article/trade-size-ladder)

## Replay and research

- **Tick Replay** — re-run any archived session tick by tick, at any speed. [Docs](https://11charts.xyz/helpcenter/article/tick-replay)
- **Replay from here** — right-click any candle and rebuild, then replay the recorded tape from that point.
- **Local tape archive** — every tick of every session on your own disk, back to the first recorded day. [Docs](https://11charts.xyz/helpcenter/article/tape-archive)

## Trading

- **Trading panel** — paper and live orders against the live tape, brackets, SL/TP. [Docs](https://11charts.xyz/helpcenter/article/paper-trading-and-the-trading-panel)
- **Trading execution** — order types, chart trading, Bybit global and EU (MiCA) spot. [Docs](https://11charts.xyz/helpcenter/article/trading-execution)
- **Connection Manager** — Bybit, dxFeed and Rithmic (CME futures) in one place. [Docs](https://11charts.xyz/helpcenter/article/connection-manager)

## Platform

- **Workspaces, groups & panes** — multi-chart layouts, split panes, per-tab engines. [Docs](https://11charts.xyz/helpcenter/article/workspaces-and-panes)
- **Sessions & time zones** — session profiles, per-chart display time zones. [Docs](https://11charts.xyz/helpcenter/article/sessions-and-timezones)
- **Templates (.etp)** — save and export the whole desk: layout, settings, accounts. [Docs](https://11charts.xyz/helpcenter/article/templates-menu)

## Documentation

The full knowledge base lives at
[11charts.xyz/helpcenter](https://11charts.xyz/helpcenter/):
[getting started](https://11charts.xyz/helpcenter/article/getting-started),
every indicator, the [tape archive](https://11charts.xyz/helpcenter/article/tape-archive),
[trading execution](https://11charts.xyz/helpcenter/article/trading-execution)
and [troubleshooting](https://11charts.xyz/helpcenter/article/troubleshooting).

## Support

Built-in chat on the website (read by the developer) ·
[support@11charts.xyz](mailto:support@11charts.xyz) ·
[@11chart](https://x.com/11chart)

## Roadmap

- CME futures through the built-in Rithmic connection — in development.
- Stocks through dxFeed — planned on the same cycle.
- Follow [11charts.xyz/whats-new](https://11charts.xyz/whats-new) for what ships.

---

© 2026 11Charts. All rights reserved. The terminal is proprietary software;
this repository hosts documentation and product information only.

Trading involves substantial risk of loss and is not suitable for every
investor. Nothing in this repository constitutes financial advice.
