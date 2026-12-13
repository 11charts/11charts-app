[![Release](https://img.shields.io/badge/release-v1.12.60-2ea44f)](https://github.com/11charts/11charts-app/releases)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-blue)](https://11charts.xyz/download)
[![Twitter Follow](https://img.shields.io/twitter/follow/11chart?style=social)](https://x.com/11chart)

# 11Charts

An order flow terminal for crypto. Footprint charts, delta clusters, CVD,
TPO, DOM, tick replay, paper and live trading. Windows and Mac, streaming
straight from the exchanges, free.

This is the public repository: downloads info, docs links and release
notes. The terminal itself is closed source.

Built for traders who read the tape: footprint scalpers, delta watchers,
and anyone tired of renting charts by the month.

![11Charts: footprint chart, clusters, CVD and DOM](https://raw.githubusercontent.com/11charts/11charts-app/main/screens/hero.png)

## Why we built it

We're a team of software engineers and traders. We built it because we kept
paying monthly for order flow charts that hadn't really improved in years,
and because market data you paid for was never really yours. So the
terminal is free, and the ticks land on your disk, not ours.

## How it works

The terminal talks to the exchange websockets directly and builds every
chart locally on your machine. No data feed to buy, nothing to configure.
Open a chart and the tape is already running.

## Where the data comes from

| Exchange | Markets | Data |
| --- | --- | --- |
| Bybit | Perpetuals, spot | Real-time public WebSocket and REST |
| Hyperliquid | Perpetuals | Real-time public WebSocket |
| Binance | Spot | Real-time public WebSocket and REST |
| Coinbase | Spot | Real-time public WebSocket and REST |

## Where it's stored

Every tick of every session is written to a tape archive on your own disk,
starting from the first day you run the app. It's not a feed that disappears
when you stop paying. Your data stays on your drive.

## Replay

Pick any session you've recorded and replay it tick by tick at any speed.
Right-click a candle, rebuild the chart from there, and watch the tape
unfold again. The one feature traders tell us they'd pay for on its own.

## What's in it

Footprints with bid and ask on every price level, stacked imbalances,
unfinished auctions. Delta clusters and delta bars. CVD as a pane or an
overlay. Volume profile and TPO Flow beside the chart. A DOM ladder with
resting size on both sides. Big trades as bubbles sized by notional,
liquidations drawn where they fire. Paper and live trading with brackets
and SL/TP, Bybit global and EU (MiCA) spot. Multi-chart workspaces, split
panes, desk templates.

Every feature has a page in the
[help center](https://11charts.xyz/helpcenter/).

## Download

Windows 10/11 (64-bit) and macOS 13+ (Apple Silicon):
[11charts.xyz/download](https://11charts.xyz/download)

The same builds also ship as GitHub releases on this repo, on the
[releases page](https://github.com/11charts/11charts-app/releases).

The runtime is bundled. No installer wizard, nothing to set up.

Current build: v1.12.60 (December 2026). Watch this repo if you want to get
pinged when a build ships.

## Documentation

The [help center](https://11charts.xyz/helpcenter/) has a page for every
feature, plus [getting started](https://11charts.xyz/helpcenter/article/getting-started)
and [keyboard shortcuts](https://11charts.xyz/helpcenter/article/keyboard-shortcuts).

## What's next

Rithmic (CME futures) market data and trading is in development. Ships are
tracked per version in the
[release notes](https://11charts.xyz/whats-new).

## Support

Chat on the website (reaches the team), [support@11charts.xyz](mailto:support@11charts.xyz),
or [@11chart](https://x.com/11chart).
