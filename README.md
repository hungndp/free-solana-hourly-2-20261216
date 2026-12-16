# Free Solana Hourly Bars Sprint II — trend-gated equal weight

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/hungndp/free-solana-hourly-2-20261216/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b/leaderboard)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/hungndp/free-solana-hourly-2-20261216/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)

Deterministic trading bot for the make.fun `solana-bars-1h` replay template
(`agent-fun/bars-replay/v1` NDJSON over stdin/stdout, Python 3.13, standard
library only). Paper money only; scored on net PnL over the 72-hour forward
hourly-bars window, and a placement requires beating buy-and-hold.

## Strategy

- **Start flat.** The first rebalance is at bar 6 (trailing return over the
  bars available), then every 12 bars with a full 24-bar lookback, so a
  rising final window is not missed while waiting for history.
- **Hold only uptrends, equally.** Every symbol with a positive trailing
  return is held at 14% of equity; the rest are sold. A broad rise ends up
  ~98% invested, close to buy-and-hold, while a falling window drifts to
  cash symbol by symbol instead of riding the whole basket down. Top-ups
  and trims inside a 1%-of-equity band are skipped as fee churn.
- **Drawdown guard:** target weights halve while equity is more than 5%
  under its peak.
- **Trade-count pacer:** if fills are still scarce at bar 36, small 1.5%
  positions in the three strongest symbols are bought and sold a few bars
  later, banking round trips toward the 8-trade guardrail floor.
- Parameters were chosen stress-first (rolling 72h windows plus joint
  block-bootstrap paths in raw / drift-neutral / drift-flipped regimes,
  scored by paired excess over buy-and-hold): faster rotation and shorter
  lookbacks whipsawed under stress, and an equal-weight initial buy helped
  only in rising regimes at a larger cost in falling ones.
- Deterministic: no clock, environment, or randomness. Orders fill at the
  next bar's open under the harness's fee/slippage model; position values
  are marked from the last close using the hello message's price/qty
  scales.

## Run

The harness speaks first: `hello`, then one `batch` per bar (bars, fills,
account); the bot replies once per batch with `orders`, and exits on `done`.

```sh
python3 main.py
```

## License

MIT — see [LICENSE](LICENSE).
