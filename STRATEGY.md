# Strategy: timed buy-and-hold on 4-hour momentum, guarded by a trailing stop

## The problem in one line

Score = final BTC x (1 - worst drawdown). Every trade costs 0.3% each way, fills
lag one candle behind the signal, and the equity curve is marked at every step's
close. So a bot is paid for being invested during sustained moves and punished
twice for churning: once in fees, once in the drawdown its whipsaws create.

## What the bot does

The bot is a per-asset state machine over the 15-minute candles quoted in BTC
(ETH, SOL, RAY). It holds no view across assets except through the shared BTC
balance; each asset is decided on its own closes.

1. **Enter — only on a real uptrend.** Buy an asset when either:
   - its close is more than **0.75% above its close 16 candles (4 hours) ago**
     *and* the latest candle closed up, or
   - a single candle **jumped more than 1.2%** (a ~3-sigma move; in the practice
     window such jumps only ever happened inside the real rally).
   No other entry exists. In particular the bot never buys a down candle, never
   averages down, and never re-enters an asset it already holds.
2. **Size — 33% of total holdings per asset.** At most ~99% of the account is
   ever invested, spread evenly across the three assets. The bot mirrors the
   replay's ledger exactly (BigInt balances, positions, pending orders, latest
   closes), so it asks for the largest whole percent up to 33% that the free
   BTC balance can actually cover, and holds when even 20% (the replay's
   minimum) does not fit. A buy that cannot be afforded is never sent.
3. **Exit — only a 5% trailing stop.** Once in, the bot ignores trend wobbles
   entirely and sells 100% only when the close falls more than **5% below the
   highest close since entry**. There is no exit on a reversal signal: in
   testing, every reversal-based exit cost more in fees and missed upside than
   it saved in drawdown. The stop is the crash guard for the final window: if
   the final window trends down instead of up, a position can lose at most ~5%
   from its peak before the bot is back in BTC, instead of riding a slide to
   the end of the window.
4. **One order at a time per asset.** The bot never sends a second order for an
   asset while one is still waiting to fill, and it accounts every fill at the
   next candle's open, exactly as the engine does (including the case where the
   asset has no candle at the next step and the order is rejected).

## Why this shape

The practice window (Dec 1-4) is flat-to-down for three days, then all three
assets rally ~9-12% against BTC on the last day. The house momentum baseline
(buy every up candle, sell every down candle) makes 440 trades, pays 23% of the
starting BTC in fees, and scores 620,892,344,722. A trend system with a
reversal exit does better but still churns in the chop (score ~1,045B). The
winning shape turned out to be: enter on the first genuine 4-hour uptrend,
then *stop trading*. The 5% stop never fires on the practice window; the three
buys (one per asset) ride the rally to the end.

## Measured results (practice window, kit grade-local, process driver)

| Entry | Score (pBTC) | Final BTC (pBTC) | Worst DD | Trades |
|---|---|---|---|---|
| This bot | **1,058,948,452,429** | 1,085,693,648,525 | 2.46% | 3 |
| Hold BTC (baseline) | 1,000,000,000,000 | 1,000,000,000,000 | 0% | 0 |
| Momentum baseline | 620,892,344,722 | 787,967,223,127 | 21.20% | 440 |
| Buy-and-hold 33/33/33 | 1,054,375,555,056 | 1,080,864,236,575 | 2.45% | 3 |

Live dev leaderboard at build time: #1 1,052,044,228,665 / #2 1,044,635,016,764 /
#3 1,042,357,411,488 pBTC. The bot's practice score clears #1 by ~6.9B pBTC.

## Robustness checks (why this is not just fitted to the practice window)

- **Parameter plateau, not a spike.** The same 3-trade shape scores 1,058.9B
  for every trailing stop from 5% to 12%, every jump threshold from 1.0% to
  1.5%, and lookbacks of 16-24 candles at nearby thresholds. The score comes
  from the shape (early trend entry, hold, wide stop), not from one tuned
  constant.
- **Reversed window (a steady downtrend).** Playing the practice window
  backwards, the bot scores 923,802,817,475 (final 0.965 BTC) — it loses, but
  far less than buy-and-hold would in the same mirror world, because the 5%
  trailing stop cuts each position. A tighter 2.5% stop improves the reversed
  score to ~938B but drops the practice score below the live #3 line, so 5%
  is the chosen compromise.
- **Flat synthetic windows** (zero-drift random walks, 0.35% per-candle noise):
  mean score ~969B — the bot gives back ~3% in a flat market to noise entries
  and fees, and keeps ~97% of the starting BTC.
- **No lookahead.** Every decision uses only closes already received. No
  randomness, no clock, no network: the same candles always give the same
  answers, so the two grading runs match byte for byte.

## Honest caveats

- Practice scores do not count toward the places. The final window (Dec 11-14)
  is different data and is re-judged afresh; if it has no sustained rally, this
  bot scores near or slightly below 1.0, and if it falls steadily, the 5% stop
  is the only thing between the bot and a buy-and-hold loss.
- The bot's edge on the practice window is mostly *timing*: it enters each
  asset on its first 4-hour uptrend (steps 23/42/75) and then holds. It does
  not predict which asset will rally most, and it cannot beat a concentrated
  buy-and-hold of the single best asset (100% ETH scores 1,068.9B on practice)
  — it trades that upside for diversification and a stop.
- Nothing here is a claim about the final result. The numbers above are the
  measured practice-window numbers only.
