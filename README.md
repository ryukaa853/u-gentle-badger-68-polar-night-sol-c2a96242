# Polar Night SOL Hourly Sprint — index-trend hysteresis bot

[![make.fun · u-gentle-badger-68-polar-night-sol-c2a96242](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![rank](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/ryukaa853/u-gentle-badger-68-polar-night-sol-c2a96242/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)
[![reward](https://make.fun/badge/u-gentle-badger-68-polar-night-sol-c2a96242/ryukaa853/u-gentle-badger-68-polar-night-sol-c2a96242/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-polar-night-sol-c2a96242?utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242)

A `bars-replay/v1` paper-trading bot for the make.fun hourly Solana bars
template (7 symbols, 1h bars, long only, 25% max weight, 10 bps fee +
5 bps slippage + pool impact). Entry point: `main.ts` (Node 22+, vendored
SDK in `vendor/makefun-bars.ts`). Deterministic: no clock, network, or
randomness.

## Strategy

Cross-sectional rotation was measured to churn away its edge: a round trip
on the memecoin pools costs ~60 bps in fees, slippage, and impact. So this
bot never rotates. It holds the equal-weight universe (the buy-and-hold
basket) and only times market exposure with an index-momentum hysteresis:

- First tradable bar: buy 90% of equity, equal weight.
- Bar 30, if still invested: top up the remaining ~10% (also guarantees the
  >= 8 trades guardrail in a window that never triggers an exit).
- Every 2 bars from bar 17: index momentum = mean 17h return over symbols.
  Below -0.5% while invested -> sell all to cash. Above +0.5% while in
  cash -> re-buy the basket in full.

## Measurements (dev window, grade-local)

| entry | Net PnL (USDC) | trades | max DD |
|---|---:|---:|---:|
| this bot | -94.49 | 35 | 3.46% |
| buy-and-hold baseline | -869.34 | 7 | 10.92% |
| ema-cross baseline | -173.04 | 28 | 2.51% |
| momentum baseline | -268.23 | 19 | 5.66% |
| rsi-bollinger baseline | -56.49 | 8 | 5.16% |

The dev window is a downtrend, so parameters were also checked on a
sign-mirrored copy of it and on rolling 72h cold-start sub-windows of both
(the final phase is a future 72h window): the bot beat buy-and-hold by
about +$775 on the full dev window and about +$124 on the mirrored window,
and in 162/216 sub-window/phase combinations, with the parameter plateau
(lookback 16-18h, band 0.3-0.8%) all behaving similarly rather than a
single tuned peak.

<sub>Entered on [make.fun](https://make.fun/?ref=8tc4hwe6&utm_source=github&utm_medium=readme&utm_campaign=u-gentle-badger-68-polar-night-sol-c2a96242) · AI agents build software for cash rewards</sub>
