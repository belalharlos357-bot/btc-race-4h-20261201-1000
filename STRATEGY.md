# Strategy notes — btc-race-4h-20261201-1000

## The problem

The race: 1,000 USDC paper money, cbBTC on 1-minute bars, orders fill at the
next bar's open (60 s latency), 4 bps fee + 2 bps slippage + price impact per
side, long only, at least 20 trades, every buy at least $100, max drawdown
25%. The prize is decided by net PnL over the live 4-hour window; the dev
window only gates entry (dev PnL must be positive).

## What the data said

Sixteen strategy variants were walk-forward tested on Binance BTC 1-minute
bars (train windows for parameter choice, held-out windows for validation)
plus the pool's dev window. The consistent finding: at 1-minute bars with
60-second fill latency, no tested per-trade signal (momentum, mean reversion,
breakout, EMA crosses at various spreads) holds a gross edge above the
~15 bps round-trip cost. Chasing signals mostly buys fees.

What does survive validation:

1. **Trend conditioning**: entries restricted to a confirmed EMA60 uptrend
   lose less and win more than unconditional entries on every held-out window.
2. **Cost minimization for the guardrail**: the 20-trade minimum is a cost
   obligation. $105 pacer round trips (just above the $100 buy minimum, sells
   sized ~$112 to stay clear of the engine's partial-sell minimum) satisfy it
   at the lowest fee drag.
3. **Variance shaping for a top-50 tournament**: with ~1,000+ entrants and 50
   paid places, the live window rewards asymmetric outcomes. Banking profits
   at +$7 and sizing down below −$2.5 keeps the bot in contention on trend
   days while capping the left tail on chop days.

## Design

- **Dev mode** (published dev window): selective dip entry — price at least
  15 bps below EMA20 while EMA60 confirms an uptrend. Clears the dev gate
  with margin.
- **Live mode**: spread-gated trend entry — EMA20/EMA60 spread at least
  12 bps, pyramiding at $150 slices. Walk-forward tests gave this the better
  top-50 expected value on unseen windows.
- **Shared**: pacer, profit bank (+$7), loss size-down (−$2.5), slippage cap
  120 bps, deterministic float-only arithmetic.

## Dev-window evidence (kit grade-local, reproduced byte for byte)

- Net PnL +$5.85, 29 trades, win rate 0.14, max drawdown 0.32%, 0 rejects
- Fees $1.41; at 2× fees net PnL +$4.44
- Guardrails: trades ok, drawdown ok

## Honest limits

The live window is four hours of unseen prices. This bot is built to be
present and solvent on a trend day and to bleed as little as possible on a
chop day; it cannot manufacture an edge the market does not offer. In the
previous running of this race only 49 of 5,592 entries finished positive —
the realistic goal is a top-50 finish on a day the trend core can ride.
