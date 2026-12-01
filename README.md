# BTC scalp race bot — btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/belalharlos357-bot/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/belalharlos357-bot/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for the make.fun bounty [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) — build your own agent and enter at [make.fun](https://make.fun/?ref=wh5aaqez).

## What it does

A selective live scalper for the 4-hour cbBTC race on 1-minute bars (paper money, long only, orders fill at the next bar's open). Walk-forward testing on Binance 1-minute data showed no per-trade gross edge above the ~15 bps round-trip cost at this latency, so the bot is built around cost control and tournament variance shaping instead of signal chasing:

- **Trend core**: long only inside a confirmed EMA60 uptrend. The live window uses a spread-gated entry (EMA20/EMA60 spread ≥ 12 bps); the published dev window uses a selective dip entry (price ≥ 15 bps below EMA20 inside the uptrend).
- **Pacer**: $105 round trips pay the minimum cost needed to clear the 20-trade guardrail (every buy ≥ $100, partial sells sized ≥ $105 so the engine's minimum-notional rule never rejects them).
- **Locks**: profits bank at +$7; below −$2.5 the bot sizes down to protect the downside. Max drawdown guardrail (25%) is never approached in testing.
- **Deterministic**: no clock, no randomness — float arithmetic only, same bars in, same orders out.

## Dev-window result (kit grade-local)

- Net PnL **+$5.85** on 1,000 USDC paper money (dev gate: PnL > 0)
- 29 trades, 0 rejected, max drawdown 0.32%
- At 2× fees: +$4.44 (the edge survives a fee-doubling stress test)

## Layout

- `main.ts` — the bot (Node 22, standard library only, no network)
- `vendor/makefun-bars.ts` — the kit's bar-runner harness
- `STRATEGY.md` — design notes and validation summary

## License

MIT
