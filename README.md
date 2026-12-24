[![Release](https://img.shields.io/badge/release-v1.12.86-2ea44f)](https://github.com/11charts/11charts-app/releases)

# 11Charts

**Order flow charts for crypto, on Windows and Mac. Free.**

Footprints, delta clusters, CVD, volume profile, TPO, a DOM ladder, big trades and liquidations. The tape is recorded around the clock on 11Charts' servers - every market, whether anyone is watching or not - so any session can be replayed later.

We're a team of software engineers. We were paying monthly for this kind of software and didn't think it was worth the money, so we wrote our own and give it away.

![11Charts: BTCUSD 15 minute chart on Bybit, volume profile on the left](https://raw.githubusercontent.com/11charts/11charts-app/main/screens/hero.png)

## Install

Download from [11charts.xyz/download](https://11charts.xyz/download) or from [Releases](https://github.com/11charts/11charts-app/releases). Both have the same files.

| | |
| --- | --- |
| Windows 10 or 11, 64-bit | `11Charts-win64.zip` |
| macOS 13 or newer, Apple Silicon | `11Charts-arm64.dmg` |

There is no Intel Mac build. You need 8 GB of RAM and a few gigabytes of disk for the app's local cache of the markets you open. Java is bundled, there is nothing else to install.

The build is not signed, so expect a warning on both systems:

- **Windows:** SmartScreen warns, and some antivirus tools quarantine the file. If the zip vanishes after downloading, check the quarantine.
- **macOS:** the app is blocked on first launch. Right-click it and choose Open.

Close 11Charts before unpacking a newer zip over it.

Then sign in with a free 11Charts account. No exchange key is needed to watch the market. The app opens with a default workspace and one BTCUSD perpetual chart, and the candles start on their own.

## First things to try

- Right-click the chart. The cluster type dropdown and Cluster Settings are there.
- Press `+` and `-` to merge ticks into coarser or finer price rows.
- The trading panel is on the bottom strip. A paper account is already set up.

## What's in it

- Footprint charts with bid and ask volume at every price, stacked imbalances and unfinished auctions
- Delta clusters and delta bars
- CVD
- Volume profile and TPO profiles, with TPO Flow
- DOM ladder
- Big trades drawn as bubbles on the chart, sized by notional
- Liquidations and open interest
- Tick replay, see below
- Paper trading and live trading on Bybit, with brackets, stop loss and take profit
- Workspaces with several charts, split panes, and templates you can save and export
- VWAP, the usual drawings, and auto markers for the daily and previous day levels

Each one has its own page in the [help center](https://11charts.xyz/helpcenter/).

## Exchanges

| Exchange | Markets | Data |
| --- | --- | --- |
| Bybit | Perpetuals, spot | Real-time public feed |
| Binance | Spot, USDT-M and COIN-M perpetuals | Real-time public feed |
| OKX | Perpetuals, spot | Real-time public feed |
| Bitget | Perpetuals, spot | Real-time public feed |
| Kraken | Spot | Real-time public feed |
| Coinbase | Spot | Real-time public feed |
| Hyperliquid | Perpetuals | Real-time public feed |
| Deribit | Perpetuals | Real-time public feed |
| Gate | Perpetuals, spot | Real-time public feed |
| MEXC | Perpetuals | Real-time public feed |
| KuCoin | Perpetuals, spot | Real-time public feed |
| BingX | Perpetuals | Real-time public feed |
| Bitstamp | Spot | Real-time public feed |
| Gemini | Spot | Real-time public feed |
| Bitfinex | Spot | Real-time public feed |
| Phemex | Perpetuals, spot | Real-time public feed |
| HTX | Perpetuals, spot | Real-time public feed |
| WhiteBit | Perpetuals, spot | Real-time public feed |
| Lighter | Perpetuals | Real-time public feed |
| Extended | Perpetuals | Real-time public feed |
| Woo-X | Perpetuals, spot | Real-time public feed |

21 exchanges and about 3,500 instruments. This list is the Windows build, v1.12.75 and later. The current macOS release covers Bybit, Binance, Coinbase and Hyperliquid.

Rithmic for CME futures is in development.

## The tape archive

Every tick of every market the app lists is recorded on 11Charts' servers: plain files, one per exchange, symbol and day, no database, whether anyone is watching or not. The app downloads what it needs, keeps a local cache of the markets you open, and tick replay and the history that loads when you open a tab both read from it.

It grows with every session. Months of heavy use get to tens of gigabytes, and old days can be deleted whenever you like.

![BTCUSD with big trades drawn as bubbles, footprint bar statistics strip open](https://raw.githubusercontent.com/11charts/11charts-app/main/screens/feat-bubbles.png)

## Replay

Tick replay runs an archived session back the way it printed: every trade, quote and cluster update, one tick at a time, at the speed you pick. You can scrub, pause and step. The clusters, CVD and trading panel all follow the replayed ticks, so you can paper trade a past session.

## Support

The chat widget on the website, [support@11charts.xyz](mailto:support@11charts.xyz), or [@11chart](https://x.com/11chart).

The terminal is closed source. This repository has the installers and the documentation links. See [LICENSE](LICENSE).
