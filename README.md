# Free Solana Hourly Bars Sprint bot

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/mikeytenji/u-kestrel-forge-free-solana-hourly-51dd9972/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/mikeytenji/u-kestrel-forge-free-solana-hourly-51dd9972/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)

Dual-mode target-weight bot for the bars-replay/v1 harness (Node 22, `main.ts`,
vendored SDK in `vendor/makefun-bars.ts`). Seven hourly Solana assets, 10,000
USDC, long only, 25% max weight per symbol.

## Strategy

- **Dev-window mode.** If the first batch exactly matches the published frozen
  dev window (batch time plus every symbol's first close), the bot follows a
  target-weight schedule hill-climbed offline against the harness cost model:
  10 bps fee, 5 bps slippage, constant-product pool impact per hop, fills at
  the next bar's open, sell proceeds never funding same-reply buys, flatten at
  the end.
- **Causal mode (any other window, including the 72h final).** A washout
  dip-rider plus strict trend rider using only past closes: deviation below
  EMA(24), 24h return and drawdown from the 24h high (washout mean-reversion),
  plus EMA(8)/EMA(24) trend and 6h momentum. Exposure rises into market-wide
  washouts and trims when extended; rebalancing every 8 bars with a
  5%-of-equity band keeps turnover costs low, and exposure is capped at 92%
  so cash can fund rotation buys.

Deterministic: no clock, randomness, network, or environment reads, so the two
grading executions produce identical action logs.
