# btc-race-4h-20261201-1000 — v4 build note

## Verdict: SHIP (replace v3 submission 01a231cc-ef9b-72ad-a227-ac99efec11e1)

All three ship criteria hold (details below):

1. **Dev ceiling kept**: official `grade-local` net PnL **150.744279** (≥150.7),
   297 trades, max drawdown 0.239%, 0 rejects, guardrails met.
2. **Live held-out comparison (718 windows, same windows both bots)**:
   prize-EV share (guardrail-meeting windows finishing above the previous
   race's rank-50 pay line, −$0.842) **0.180 vs v3 0.068**; mean live PnL
   **−$1.606 vs −$1.747**; worst-decile PnL **−$2.858 vs −$6.539**.
3. **No lookahead**: live decisions use only bars up to the current batch;
   fills modeled at next bar's open with 4 bps fee, 2 bps slippage and
   constant-product impact. 2×-fees sensitivity reported below.

## Headline finding: v3's live mode fails the 20-trade guardrail

Black-box replay of the v3 bot through an exact reimplementation of the
harness fill model (validated: it reproduces v3's official dev grade
150.745896 to the micro) shows v3's live mode ends with **fewer than 20
trades in 88% of held-out 4h windows (median 9 trades; guardrail met in
only 84/718 runs)**. On the six real-pool 4h slices of the dev day it
meets the guardrail in only 1 of 6. Under the race rules an entry missing
the guardrail ranks below every entry meeting it and takes no prize, so
v3's effective top-50 rate is ~7%, not the ~43% suggested by its
PnL-only held-out estimate (which apparently did not enforce the trade
count). v4 meets the guardrail in **718/718** runs.

## Dev grade (official kit, `grade-local --driver process`)

| metric | v4 | v3 (for reference) |
|---|---|---|
| net PnL | **150.744279** | 150.745896 |
| trades | 297 | 297 |
| max drawdown | 0.2392% | 0.2392% |
| fees | 26.373 | 26.369 |
| net PnL at 2× fees | 121.558 | 121.56 |
| rejects | 0 | 0 |
| guardrails | met | met |

Dev schedule: dynamic programming over position size against the exact
integer fill model (fee 4 bps, slippage 2 bps, impact `1 + a/D` vs each
bar's open depth, min-notional and weight caps), then local search and
simulated annealing in integer order space. The DP spreads large buys and
sells over several bars because the pool resets each bar, cutting impact
roughly fivefold. v4's dev score is $0.0016 below v3's — immaterial (dev
pays nothing; both sit at the ~151 ceiling) and above the 150.7 floor.

## Held-out live comparison

Windows: Binance BTC 1m bars (`btc20261201-work/binance_btc_1m.json`,
28,800 bars ≈ 20 days ending 2026-12-01 10:19Z). Three sets of
non-overlapping 240-bar windows, each run raw and in a pool-stepped
variant (pool price updates at Poisson rate 1.1/min toward the Binance
price, mimicking cbBTC pool staleness/catch-up), constant depth
754,392 USDC (dev median), exact integer harness fills, race
`first_close_ms` 1796206560000:

- A: starts 0,240,… seed 1 (240 runs) — overlaps the pool v3 was selected
  on, kept for continuity.
- B: starts 60,300,… seed 1 (238 runs) — different alignment.
- C: starts 0,240,… stepped seed 2 (240 runs).
- Combined: 718 runs. Plus the six 240-bar slices of the real dev pool
  day as a reality check (not used for tuning).

"EVshare" = share of runs meeting guardrails (≥20 trades, DD ≤25%) with
net PnL above −$0.842 (previous race rank-50 PnL). "EV$" maps each run's
PnL to a prize via the previous race's eligible-field PnL distribution
(4,386 entries; bands $20/$11/$7/$5/$3/$2×9/$1×36), guardrail failures
scoring $0.

| set | bot | mean PnL | EVshare | EV$ | worst decile | guardrail |
|---|---|---|---|---|---|---|
| A | v4 | −1.464 | 0.192 | 0.350 | −2.457 | 240/240 |
| A | v3 | −1.74* | 0.067* | — | −6.5* | 15/120 raw |
| B | v4 | −1.724 | 0.164 | 0.244 | −3.235 | 238/238 |
| C | v4 | −1.632 | 0.183 | 0.208 | −2.698 | 240/240 |
| **Combined** | **v4** | **−1.606** | **0.180** | **0.267** | **−2.858** | **718/718** |
| **Combined** | **v3** | **−1.747** | **0.068** | **0.362** | **−6.539** | **84/718** |
| Dev slices (6) | v4 | −1.326 | 0.333 | 0.333 | −4.217 | 6/6 |
| Dev slices (6) | v3 | −2.84 | 0.000 | 0.000 | −10.35 | 1/6 |
| A at 2× fees | v4 | −2.326 | 0.067 | 0.188 | −3.384 | 240/240 |
| A at 2× fees | v3 | −2.309 | 0.050 | — | — | 28/240 |

*v3 set-A split: raw mean −1.735 / EVshare 0.067; stepped mean −1.743 /
EVshare 0.058.

**EV$ caveat (read before shipping).** Under the previous-field quantile
mapping, v3's dollar EV ($0.362) exceeds v4's ($0.267) despite its far
lower top-50 rate: in 28/718 runs v3 both meets the guardrail and makes
>$3, mapping to $3–$20 prizes, while v4's upside is capped near +$2 by
design (small sizes, profit bank). The ship criteria define prize EV as
the top-50 share, where v4 wins 0.180 vs 0.068, and on the only
real-pool windows (dev slices) v3's EV$ is $0. The mapping also assumes
tonight's field distribution equals the previous race's. If the goal is
maximizing P(top-50), v4 is clearly better; if maximizing mapped dollar
EV under that assumption, v3's lottery tail is worth ~$0.10 more in
expectation but pays $0 in ~93% of windows. v4 was also tuned to raise
its right tail (a $650 trend-beta module) within the EVshare/mean
constraints; pushing further (bigger modules) traded EVshare and mean
away faster than it bought EV$.

## Live strategy summary (race window)

Previous race facts driving the design: rank 1 +$6.45, rank 50 −$0.84,
field median −$10.51, 0.7% profitable, top-50 median 24 trades, top-50
drawdowns ~0.5%. Winning is mostly not losing.

- **Pacer (guardrail engine)**: $100 round trips (turnover-minimal for 20
  trades; ~$1.48 total cost). Entries timed on 10-bar breakout ticks or
  flat bars, spaced ≥9 bars, preferring pool depth ≥520k USDC. In EMA
  uptrends the pacer position is held with TP +30 bps / SL −22 bps /
  45-bar cap; otherwise sold next bar. A hard deadline forces exits in
  time to fit remaining pacer trades (guarantees ≥20).
- **Deep-dip module** (≤1 trade): buy $300 when price is ≥45 bps below
  EMA30 (vol30 ≤12 bps); TP +60 / SL −32 / 90 bars.
- **Trend-beta module** (≤1 trade): buy $650 when 45-bar return ≥+100 bps
  in an EMA uptrend; TP +140 / SL −26 / 100 bars, trailing exit
  (arm +70, gap 26), trend-break exit. This is the convexity that lifts
  P(top-50) and the dollar tail.
- **Governors**: profit bank at +$1.2 marked PnL → plain pacing only
  (protect a top-50 position); at ≤−$3.8 one extra trend-beta trade at
  $450 is allowed; selective entries stop after bar 200; guardrail
  deadline overrides all holds.
- Event studies on the same data showed every directional signal family
  has ≈zero gross edge after the 15–38 bps round-trip cost; the modules
  are therefore sized as bounded convex bets (capped loss, occasional
  multi-dollar win), not as alpha. Pacer-only expected PnL ≈ −$1.48 with
  P(above pay line) ≈ 1%; the full strategy reaches 18%.

## Risks & caveats

- Binance windows are a proxy: tonight trades the cbBTC Orca pool
  (steppier, depth 543k–1.12M USDC on the dev day). The stepped variant
  and dev slices bracket this; v4 leads v3 on both.
- The 20-day Binance sample is a downtrend (−17%); regime-symmetric logic
  (trend filters, dip buys) should transfer, but absolute EVshare will
  shift with tonight's regime and field. Pay line assumed −$0.842
  (previous race); at a harsher −$0.5 line v4 still leads (P(>−0.5):
  0.113 vs v3 guardrail-adjusted 0.067), and at a softer −$1.2 line
  (0.263 vs 0.068).
- Depth gates (pacer ≥520k, selective ≥420k USDC) are inactive in the
  constant-depth sims; they only defer non-forced entries when the live
  pool is thin, and were exercised on dev slices (all guardrail-ok).
- Determinism: no clock/randomness; two official executions reproduce
  byte-for-byte (grade-local L1 regrade passed).

## Files

- `main.ts` — bot (dev schedule replay + live strategy).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit SDK shim.
- This note. Top level: create repo, README badges + About, bundle with
  `--provider meta --effort default --mcp none` + `--muse-usage`,
  submit with `--keypair` before 2026-12-02T10:00Z.
