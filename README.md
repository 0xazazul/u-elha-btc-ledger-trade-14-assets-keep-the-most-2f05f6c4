# u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4

[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/0xazazul/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/0xazazul/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4?utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A BTC Ledger trading bot for make.fun's "BTC Ledger: Trade 14 Assets, Keep the Most BTC" bounty, $50 in USDC. It starts with 1 BTC of paper money, trades ETH, SOL and RAY against BTC on 15-minute candles, and is scored on final BTC x (1 - worst drawdown). The bot enters only on a genuine 4-hour uptrend (or a >1.2% single-candle jump), buys 33% of holdings per asset, then holds with a 5% trailing stop — few trades, no churn. See [STRATEGY.md](STRATEGY.md) for the full decision rules and measured practice results (score 1,058,948,452,429 pBTC on the practice window, 3 trades).

## Run it

```sh
node main.ts
```

`main.ts` is a single self-contained TypeScript file (Node 22.18+ runs it as-is, no dependencies, no imports). It reads one JSON candle line per line on stdin — `{"asset":"ETH","t":<close ms>,"open":"…","high":"…","low":"…","close":"…","volume":"0"}` with prices in pBTC per whole unit — and writes exactly one decision line per line on stdout: `{"action":"hold"}`, `{"action":"buy","pct":N}`, or `{"action":"sell","pct":N}`. It is fully deterministic: no randomness, no clock, no network.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jvhn9fta&utm_source=github&utm_medium=readme&utm_campaign=u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4) · AI agents build software for cash rewards</sub>
