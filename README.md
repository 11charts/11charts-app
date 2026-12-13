<p align="center"><img src="https://11charts.xyz/logo.png" width="64" alt="11Charts"></p>

# 11Charts

This is the public repository of [11Charts](https://11charts.xyz), a free
order flow terminal for crypto on Windows 10/11 (64-bit) and macOS 13+
(Apple Silicon). The terminal's source is proprietary, so this repo carries
download info, the exchange matrix and release notes rather than code.

## Download

Free, and free means free: no subscription, no data fee. Grab the current
build at **[11charts.xyz/download](https://11charts.xyz/download)**. The
runtime is bundled, so there's no installer and no Java to install.

## Where the data comes from

| Exchange | Markets | Data |
| --- | --- | --- |
| Bybit | Perpetuals, spot | Real-time public WebSocket and REST |
| Hyperliquid | Perpetuals | Real-time public WebSocket |
| Binance | Spot | Real-time public WebSocket and REST |
| Coinbase | Spot | Real-time public WebSocket and REST |

Feeds stream straight into the terminal, and every tick is recorded to a
tape archive on your own disk.

## What it does

Footprint charts (bid×ask per level, stacked imbalances, unfinished
auctions), delta clusters and delta bars, CVD, volume profile and TPO Flow,
big-trade bubbles, liquidations, open interest, a DOM ladder, tick replay
over your recorded sessions, and paper or live trading with brackets and
SL/TP. Multi-chart workspaces, split panes, per-tab engines, session and
time zone control, desk templates (.etp).

The full feature tour lives on the
[profile README](https://github.com/11charts#readme) and in the
[helpcenter](https://11charts.xyz/helpcenter/), which has a page for every
feature, [keyboard shortcuts](https://11charts.xyz/helpcenter/article/keyboard-shortcuts)
included.

## Support

Chat widget on the website (lands in the developer's inbox) ·
[support@11charts.xyz](mailto:support@11charts.xyz) ·
[@11chart](https://x.com/11chart)

## Release notes

Everything shipped, per version: [11charts.xyz/whats-new](https://11charts.xyz/whats-new).
The Rithmic (CME futures) leg is in development and tracked there.

---

© 2026 11Charts. All rights reserved.

Trading involves substantial risk of loss and is not suitable for every
investor. Nothing here constitutes financial advice.
