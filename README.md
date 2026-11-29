# Anchor — BTC scalp race bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Rank](https://make.fun/badge/btc-race-4h-20261129-1500/itzalisha99/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![Reward](https://make.fun/badge/btc-race-4h-20261129-1500/itzalisha99/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A trend-following dollar-cost-averaging bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261129-1500). It trades Coinbase Wrapped BTC (CBBTC) against USDC with $1,000 of paper money, one closed 1-minute bar at a time.

## How it works

One-minute noise is nearly efficient after the ~15 bps a $100 round trip pays, so no fast signal survives costs. What survives is being long through the window's drift: the dev window rises about 104 bps end to end, and the big moves come as a few sharp legs. So this bot accumulates steadily, holds through chop, cuts the whole book only when the 60-minute trend breaks hard, and banks partial profit when the book is well up.

- **BUY** $100 every 10 bars while cash allows, the position is under $1000, and the 60-minute return is above −30 bps (not a falling market).
- **SELL ALL** when the 60-minute return drops below −120 bps, or the whole position is up 250 bps from its average entry.
- **RECYCLE** the oldest $200 of the book when the position is up 150 bps, freeing cash to keep accumulating.
- Every sell is either the whole position (exempt from the $100 minimum) or at least $200 at the latest close, so no order is ever refused for size.
- No clock, no randomness, no environment: the same bars give the same orders. All decisions use closed bars only; fills land at the next bar's open.

## Results (kit dev window, 1440 bars, grade-local --driver process)

- Net PnL **+$3.25**, 33 trades, 0 rejected orders, max drawdown 2.21%.
- Per 4-hour block: quiet blocks about −$1 to −$3 at 10 trades, the down block about −$15.50 at 16 trades, the big-up block about +$16.00 at 17 trades.
- The down block is the known weak spot: the bot buys the dip and the dip keeps falling until the trend break fires.

## Run

```
node main.ts
```

Node 22, standard library only plus the vendored `vendor/makefun-bars.ts` shim (a byte-identical copy of the kit SDK shim). Speaks `agent-fun/bars-replay/v1` on stdin/stdout.

## License

MIT — see [LICENSE](LICENSE).
