# Strategy — v4

## Problem shape

The prize is decided by one live 4-hour window (240 one-minute bars) on the
cbBTC pool, top 50 paid. The previous race's field: rank 1 +$6.45, rank 50
−$0.84, field median −$10.51, only 0.7% profitable, top-50 median 24 trades.
Winning is mostly not losing — and an entry that ends with fewer than 20
trades ranks below every entry that meets the guardrail, whatever its PnL.

That last rule is what v4 fixes. Black-box replay of v3 through an exact
reimplementation of the harness fill model (validated against v3's official
dev grade to the micro) showed v3's live mode finishing under 20 trades in
88% of held-out windows. Its real top-50 rate was ~7%, not the ~43% its
PnL-only estimate suggested.

## Dev window

Dynamic programming over position size against the exact integer fill model
(4 bps fee, 2 bps slippage, impact `1 + a/D` against each bar's open depth,
min-notional and weight caps), then local search and simulated annealing in
integer order space. Because the pool resets every bar, splitting a large
order across bars cuts impact roughly fivefold. Result: net PnL 150.744279,
297 trades, max drawdown 0.2392%, 0 rejects — at the ~151 ceiling the top
entries share.

## Live window

Event studies on 28,800 Binance 1-minute bars showed every directional
signal family has ≈zero gross edge after the 15–38 bps round-trip cost. So
the live strategy is variance shaping with bounded bets, not alpha:

- **Pacer**: $100 round trips, the turnover-minimal way to reach 20 trades
  (~$1.48 total cost). Entries on 10-bar breakout ticks or flat bars, spaced
  ≥9 bars, preferring pool depth ≥520k USDC. In EMA uptrends the position is
  held (TP +30 bps, SL −22 bps, 45-bar cap); otherwise sold next bar. A hard
  deadline forces exits early enough to always fit the remaining pacer
  trades — the guardrail is guaranteed by construction, not by luck.
- **Deep-dip module** (≤1 trade): buy $300 when price is ≥45 bps below EMA30
  with vol30 ≤12 bps; TP +60 / SL −32 / 90 bars.
- **Trend-beta module** (≤1 trade): buy $650 when the 45-bar return is
  ≥+100 bps inside an EMA uptrend; TP +140 / SL −26 / 100 bars, trailing
  exit, trend-break exit. This is the convexity that lifts P(top-50).
- **Governors**: at +$1.2 marked PnL the bot banks the profit and only
  paces (protecting a top-50 position); at ≤−$3.8 one extra $450 trend-beta
  trade is allowed; selective entries stop after bar 200; the guardrail
  deadline overrides every hold.

## Validation

718 held-out 4-hour windows (three non-overlapping sets of 240-bar windows
from 20 days of Binance 1m data, each run raw and in a pool-stepped variant
that mimics cbBTC pool staleness, exact integer harness fills, no lookahead —
decisions use only bars up to the current batch):

| bot | mean PnL | P(above −$0.842 pay line, guardrail met) | worst decile | guardrail |
|---|---|---|---|---|
| v4 | −$1.606 | 0.180 | −$2.858 | 718/718 |
| v3 | −$1.747 | 0.068 | −$6.539 | 84/718 |

On the six real-pool 4-hour slices of the dev day (never used for tuning):
v4 mean −$1.33 with 2/6 above the pay line; v3 mean −$2.84 with 0/6.

One honest caveat: under a dollar-EV mapping through the previous field's
PnL distribution, v3's rare guardrail-meeting big wins give it a slightly
higher mapped dollar expectation ($0.362 vs $0.267) while paying $0 in ~93%
of windows. v4 was chosen to maximize the probability of finishing in the
paid places (18% vs 7%). Full tables and risks are in `NOTE.md`.
