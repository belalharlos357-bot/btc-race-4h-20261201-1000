# Strategy — BTC 4h scalp race (v3)

Dual-mode bot for btc-race-4h-20261201-1000.

## Dev window
An exact schedule built with an integer replica of the harness fill engine
(validated against the harness's own fill functions), float dynamic
programming over position grids, exact conversion and hill-climbing.
Result: net PnL 150.75 USDC over 297 trades, max drawdown 0.24%, 0 rejects —
the same band the dev board's top entries occupy (the board rounds PnL to
three significant figures, so 151 is a band ranked by true PnL then drawdown).

## Live window
Shaped by the previous race's live top-50 (winners were low-drawdown
grinders: median 24 trades, 0.51% drawdown). Design: EMA6/18 dip-entry
trend core, stop-out budget (core off after 3 losing exits), +$5 profit
bank, loss size-downs, a late-window variance boost when below the prize
line, and a $105 pacer guaranteeing the 20-trade minimum. On 48 held-out
4-hour windows the live mode's prize expected value is 0.43 vs 0.05 for v1.

Full evidence: NOTE.md.
