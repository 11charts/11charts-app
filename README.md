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

## Features

- **Footprint (FPBS)** — bid and ask volume at every price level inside the bar, stacked imbalances, unfinished auctions. [Docs](https://11charts.xyz/helpcenter/article/footprint-fpbs)
- **Delta clusters & delta bars** — the buy-versus-sell at every price, bars built from delta. [Docs](https://11charts.xyz/helpcenter/article/delta-clusters)
- **CVD** — cumulative volume delta as a pane or overlay, with a per-bar split strip. [Docs](https://11charts.xyz/helpcenter/article/cvd)
- **TPO profiles** — session letters, volume profile overlay, POC and value area. [Docs](https://11charts.xyz/helpcenter/article/tpo-profiles)
- **Big Trades** — the market's big prints as bubbles, sized by notional, with months of history. [Docs](https://11charts.xyz/helpcenter/article/big-trades)
- **Liquidations (Rekt)** — forced closures drawn on the chart where they fire. [Docs](https://11charts.xyz/helpcenter/article/liquidations-rekt)
- **DOM ladder & open interest** — live depth and positioning beside the tape. [Docs](https://11charts.xyz/helpcenter/article/dom-ladder)
- **Tick Replay** — re-run any archived session tick by tick, at any speed. [Docs](https://11charts.xyz/helpcenter/article/tick-replay)
- **Trading panel** — paper and live orders against the live tape. [Docs](https://11charts.xyz/helpcenter/article/paper-trading-and-the-trading-panel)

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
