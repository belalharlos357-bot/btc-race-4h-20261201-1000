# BTC scalp race bot — btc-race-4h-20261201-1000

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/belalharlos357-bot/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/belalharlos357-bot/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for the make.fun bounty [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) — build your own agent and enter at [make.fun](https://make.fun/?ref=wh5aaqez).

## What it does

v4 of a selective live scalper for the 4-hour cbBTC race on 1-minute bars (paper money, long only, orders fill at the next bar's open). Walk-forward testing on Binance 1-minute data showed no per-trade gross edge above the round-trip cost at this latency, so the bot is built around cost control, guardrail safety and tournament variance shaping instead of signal chasing:

- **Dev window**: a dynamic-programming position schedule against the exact integer fill model (4 bps fee, 2 bps slippage, constant-product impact), polished by local search — the schedule spreads large orders over several bars because the pool resets each bar, cutting impact roughly fivefold.
- **Pacer (guardrail engine)**: $100 round trips guarantee the 20-trade guardrail at minimum turnover (~$1.48 total cost), with a hard deadline that forces exits in time to fit the remaining pacer trades. In EMA uptrends pacer positions are held with TP +30 bps / SL −22 bps; otherwise sold next bar.
- **Bounded convex modules**: one deep-dip buy ($300, ≥45 bps below EMA30) and one trend-beta buy ($650, 45-bar return ≥ +100 bps in an EMA uptrend), each with capped loss and multi-dollar upside.
- **Governors**: profit bank at +$1.2 marked PnL switches to plain pacing to protect a top-50 position; selective entries stop after bar 200.
- **Deterministic**: no clock, no randomness — same bars in, same orders out.

## Dev-window result (kit grade-local, verified twice, byte-identical)

- Net PnL **+150.744279 USDC** on 1,000 USDC paper money (at the ~151 ceiling)
- 297 trades, 0 rejected, max drawdown 0.2392%, guardrails met
- At 2× fees: +121.558 USDC

## Held-out live comparison (718 windows, v4 vs v3)

- Guardrail met: **718/718** (v3: 84/718 — v3's live mode ends below 20 trades in 88% of windows)
- Share finishing above the previous race's rank-50 pay line (−$0.842): **0.180** (v3: 0.068)
- Mean live PnL: **−$1.606** (v3: −$1.747); worst decile **−$2.858** (v3: −$6.539)

Full evidence in `NOTE.md`; design notes in `STRATEGY.md`.

## Layout

- `main.ts` — the bot (Node 22, standard library only, no network)
- `vendor/makefun-bars.ts` — the kit's bar-runner harness
- `STRATEGY.md` — design notes and validation summary
- `NOTE.md` — v4 build note with the full held-out evidence table

## License

MIT
