# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Naiononr/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Naiononr/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

# Trend-Rider BTC Bot — btc-race-24h-20261201-1800

A trading bot for the make.fun competition "Race a BTC trading bot live for
24 hours". It trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by
minute, on the `agent-fun/bars-replay/v1` protocol, starting with $1,000 of
paper money. Standard library only, no network, no clock, no randomness:
two runs on the same bars answer every batch with the same orders.

## Strategy

One asset, long only, full-size positions. A full-size round trip costs
about 40 bps in fees, modelled slippage and pool impact (the pool's depth is
about $0.7M, so a $1,000 trade moves it ~14 bps a side), so the bot trades
only on a genuine move and then rides it instead of scalping:

- **Enter** — buy the whole cash balance when the close breaks above its
  20-bar high while the 30-bar return is at least +50 bps.
- **Exit** — whichever comes first: a 200 bps hard stop under the entry
  close (a false breakout), or a 250 bps trailing stop from the peak close
  since entry. There is no take-profit: a real trend is worth riding to its
  trailing stop, and a fixed target kept cutting winners short on every
  window tested.
- **No late entries** — nothing after bar 1320: a signal that late pays a
  full round trip for at most two hours of trend.

Buys cap slippage at 100 bps past the decision close, sells at 200 bps.
Orders decided on a batch fill at the next bar's open, as the protocol says.
A sell the market refuses is sent again on the next bar while the exit
still holds.

The bot makes only one or two round trips per day, so fees stay small and
the maximum drawdown stays near 1–3%, far under the 25% guardrail.

## Local grade

Graded with the kit's own command
(`node cli/makefun.mjs grade-local --kit . --bot . --driver process`),
two executions, L1 regrade reproduced byte for byte:

- **Dev window (20261201-1800): net PnL +33.413576 USDC**, 1 trade,
  max drawdown 1.94%, fees 0.813531 USDC, guardrails met.
- The same strategy scored +6.07 / +30.76 / +16.17 / +15.48 USDC on four
  other 24-hour cbBTC windows from earlier race kits (exact replay of the
  harness fill model). A strong practice score is weak evidence about the
  server rank — the race window is unseen — so no claim is made about it.

## Files

- `main.py` — the bot (entrypoint, Python 3.13, standard library only).
- `vendor/makefun_bars.py` — the kit's Python protocol shim, copied
  byte-identical from `sdk/makefun_bars.py`.
- `LICENSE` — MIT.
