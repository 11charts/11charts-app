<!-- PROJECT LOGO -->
<p align="center">
  <a href="https://11charts.xyz">
    <img src="https://11charts.xyz/logo.png" width="64" alt="11Charts">
  </a>

  <h3 align="center">11Charts</h3>

  <p align="center">
    A free order flow terminal for crypto.
    <br />
    <a href="https://11charts.xyz"><strong>11charts.xyz</strong></a>
    <br />
    <a href="https://11charts.xyz/download">Download</a>
    &middot;
    <a href="https://11charts.xyz/helpcenter/">Documentation</a>
    &middot;
    <a href="https://11charts.xyz/whats-new">Release notes</a>
  </p>
</p>

[![Release](https://img.shields.io/badge/release-v1.12.60-2ea44f)](https://11charts.xyz/download)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)](https://11charts.xyz/download)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey)](#license)
[![Docs](https://img.shields.io/badge/docs-helpcenter-informational)](https://11charts.xyz/helpcenter/)
[![Twitter Follow](https://img.shields.io/twitter/follow/11chart?style=social)](https://x.com/11chart)

11Charts streams live order flow from Bybit, Hyperliquid, Binance and
Coinbase: footprint charts, delta clusters, CVD, TPO and volume profiles,
DOM, big trades and liquidations. Every tick is recorded to a tape archive
on your own disk, and any recorded session can be replayed tick by tick.
It's free, with no subscription and no data fee. The source is proprietary,
so this repository hosts release information and documentation links rather
than code.

<img width="100%" alt="11Charts: footprint chart, delta clusters, CVD and a DOM ladder" src="https://raw.githubusercontent.com/11charts/11charts-app/main/screens/hero.png">

## Contents

- [Supported exchanges](#supported-exchanges)
- [Features](#features)
- [Getting started](#getting-started)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Team](#team)
- [Community and support](#community-and-support)
- [Contributing](#contributing)
- [License](#license)

## Supported exchanges

| Exchange | Markets | Data |
| --- | --- | --- |
| Bybit | Perpetuals, spot | Real-time public WebSocket and REST |
| Hyperliquid | Perpetuals | Real-time public WebSocket |
| Binance | Spot | Real-time public WebSocket and REST |
| Coinbase | Spot | Real-time public WebSocket and REST |

## Features

**Footprint charts (FPBS).** Bid and ask volume on every price level inside
the bar, stacked imbalances, unfinished auctions ([docs](https://11charts.xyz/helpcenter/article/footprint-fpbs)).

**Delta clusters and delta bars.** The buy-versus-sell fight at each price,
or bars built from delta instead of time ([clusters](https://11charts.xyz/helpcenter/article/delta-clusters), [bars](https://11charts.xyz/helpcenter/article/delta-bars)).

**CVD.** Cumulative volume delta as a pane or overlay, with a per-bar split
strip ([docs](https://11charts.xyz/helpcenter/article/cvd)).

**Volume profile and TPO Flow.** Composite CPL/CPR panes beside the chart,
session letters, POC and value area ([volume profile](https://11charts.xyz/helpcenter/article/volume-profile), [TPO](https://11charts.xyz/helpcenter/article/tpo-profiles)).

**Big trades, liquidations and open interest.** Large prints as bubbles
sized by notional, forced closures drawn where they fire, live positioning
beside the price ([big trades](https://11charts.xyz/helpcenter/article/big-trades), [liquidations](https://11charts.xyz/helpcenter/article/liquidations-rekt), [OI](https://11charts.xyz/helpcenter/article/open-interest)).

**DOM ladder.** Resting size on both sides of the book, live
([docs](https://11charts.xyz/helpcenter/article/dom-ladder)).

**Tick replay.** Re-run any recorded session tick by tick at any speed.
Right-click any candle to rebuild from that point and replay the tape
through it ([tick replay](https://11charts.xyz/helpcenter/article/tick-replay), [tape archive](https://11charts.xyz/helpcenter/article/tape-archive)).

**Trading.** Paper and live orders against the live tape, brackets, SL/TP,
Bybit global and EU (MiCA) spot ([execution](https://11charts.xyz/helpcenter/article/trading-execution), [panel](https://11charts.xyz/helpcenter/article/paper-trading-and-the-trading-panel), [Connection Manager](https://11charts.xyz/helpcenter/article/connection-manager)).

**Workspaces.** Multi-chart layouts, split panes, per-tab engines, session
and time zone control, and desk templates (.etp) that carry layout,
settings and accounts ([workspaces](https://11charts.xyz/helpcenter/article/workspaces-and-panes), [templates](https://11charts.xyz/helpcenter/article/templates-menu)).

**Charting basics, done properly.** Every candle type and period family,
VWAP, auto markers (daily open/high/low/close, VWAP, POC, VAH/VAL, weekly
and previous-day levels) and the full drawing suite with magnet mode and
undo ([candle types](https://11charts.xyz/helpcenter/article/candle-types), [VWAP](https://11charts.xyz/helpcenter/article/vwap), [auto markers](https://11charts.xyz/helpcenter/article/chart-settings), [drawings](https://11charts.xyz/helpcenter/article/drawings)).

**Trade-size ladder.** Bucket the tape into size tiers and choose which
tiers count as big ([docs](https://11charts.xyz/helpcenter/article/trade-size-ladder)).

## Getting started

1. Download the build for your platform from
   [11charts.xyz/download](https://11charts.xyz/download):
   `11Charts-win64.zip` (Windows 10/11, 64-bit) or
   `11Charts-arm64.dmg` (macOS 13+, Apple Silicon).
2. Windows: unzip and run `11Charts.exe`. macOS: mount the dmg and drag
   11Charts to Applications.
3. Connect an exchange in the Connection Manager and start watching the
   tape. Paper trading works out of the box.

The runtime is bundled, so there's no installer and no Java installation
required.

## Documentation

The [helpcenter](https://11charts.xyz/helpcenter/) has a page for every
feature. Most-read pages:
[getting started](https://11charts.xyz/helpcenter/article/getting-started),
[cluster types](https://11charts.xyz/helpcenter/article/cluster-types),
[keyboard shortcuts](https://11charts.xyz/helpcenter/article/keyboard-shortcuts),
[troubleshooting](https://11charts.xyz/helpcenter/article/troubleshooting).

## Roadmap

- Rithmic (CME futures) market data and trading, currently in development
- Ships are tracked per version in the
  [release notes](https://11charts.xyz/whats-new)

## Team

11Charts is built by a team of software engineers and order flow traders.
We run the terminal on our own desks every day; what breaks our own charts
gets fixed first.

## Community and support

- Chat widget on [11charts.xyz](https://11charts.xyz) (lands with the team)
- [support@11charts.xyz](mailto:support@11charts.xyz)
- [@11chart](https://x.com/11chart) on X

## Contributing

The terminal is closed source, so this repository does not take code
contributions. Bug reports, feature requests and "why doesn't it do X" are
all read and answered through
[support](https://11charts.xyz/support).

## License

© 2026 11Charts. All rights reserved. The terminal is proprietary
software; this repository hosts product information, documentation links
and release notes.

Trading involves substantial risk of loss and is not suitable for every
investor. Nothing here constitutes financial advice.
