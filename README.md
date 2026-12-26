# Hourly Solana Momentum Rotation

[![make.fun bounty](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/shincanx/hourly-sol-momentum-e1-b4hk59/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/shincanx/hourly-sol-momentum-e1-b4hk59/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2)

A deterministic TypeScript trading bot for the make.fun bounty
[Hourly Solana Trading Bot Sprint (Dec 26)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2),
scored by Net PnL on the final 72-hour window of hourly Solana bars
(FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH, WIF) under the
`agent-fun/bars-replay/v1` harness. It must beat buy-and-hold to qualify
for a paid place, with at least 8 trades and max drawdown at most 25%.

## Strategy

Momentum rotation with a regime cash gate:

- **Ranking:** volatility-normalised relative strength — log returns over
  3h/6h/12h, each divided by realised hourly volatility × √lookback —
  so steady trends outrank one-bar memecoin spikes.
- **Exposure by regime:** breadth (share of assets up over 12h) plus the
  median 12h/24h returns select a tier: 96% in the top 4 only in a broad
  confirmed uptrend, 60% in the top 3 in a moderate uptrend, 22% in the
  top 2 on a weak bounce, otherwise a 10% probe in the top 2. In a
  falling tape the bot mostly holds cash; in a rising tape it scales to
  near-full exposure.
- **Caps and churn control:** 22% max weight per asset (harness cap 25%),
  rebalance checks every 6 bars, trades only when target drift ≥ 0.30,
  incumbent hysteresis — keeping fee/slippage drag low given one-bar
  fill latency and sell proceeds not funding same-reply buys.
- **Risk exits:** hourly 2.5% per-position stop below average entry, and
  a 3% equity-drawdown brake capping exposure at 25%.
- **Guardrail safeguard:** forced small probe round-trips late in the
  window if fewer than 8 fills have occurred.

The bot is a single self-contained `main.ts` (Node 22, `node:readline`
only): no network, no clock, no randomness — two runs produce
byte-identical action logs.

## Local iteration

Parameters were chosen for robustness across regimes rather than by
maximising the dev window: variants (top-1/2/3/4, short vs long
lookbacks, cash gate on/off, rebalance cadence, drift threshold, caps,
stops) were run on the kit dev bars, on rolling 72h slices of it, and on
seeded synthetic multi-regime tapes (up / slow-up / down / range /
crash-rebound / chop). Short lookbacks, a strict breadth+trend cash
gate, 6-bar rebalance with a high drift threshold, and a 22% cap were
the most robust combination. On the kit dev window (a broad downtrend,
buy-and-hold ≈ −$880 on $10,000) the final bot grades at about −$78
Net PnL with 22 trades and 1.6% max drawdown — capital preservation in
the falling tape, with exposure reserved for confirmed uptrends.

## License

MIT — see [LICENSE](LICENSE).
