[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/hanafixampret/makefun-btc-scalp-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/hanafixampret/makefun-btc-scalp-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# makefun-btc-scalp-4h

BTC scalp bot on 1-minute cbBTC bars for the make.fun bounty
[btc-race-4h-20261201-1000](https://make.fun/bounty/btc-race-4h-20261201-1000).

## Strategy

Two engines share one long-only position. A 90-bar Donchian breakout
buys the trend (target $1,000, scaled in $100 at a time, exits at
+150 bps take-profit or −40 bps stop-loss). When the bot is flat and
the 90-bar trend is down or flat, a filler buys a 20 bps dip below
the 20-bar high instead (exits +40/−25 bps, at most one filler round
trip per 50 bars), so the bot still trades in dead stretches. Any
position held longer than 105 bars from its first fill is scaled out,
so a slow grind never sits untraded for hours. Sells are $110 slices:
a sell's quantity is priced off the decision close, and integer
truncation puts an exactly-$100 slice just under the $100 minimum,
so it would be rejected.

- **Entry (core):** close breaks above the highest close of the
  previous 90 bars. Scale in up to 2 × $100 per bar toward $1,000.
- **Entry (filler):** flat, close at or below the close 90 bars ago,
  and price 20 bps below the 20-bar high. Same $100 slices.
- **Take-profit:** +150 bps (core) / +40 bps (filler) from entry.
- **Stop-loss:** −40 bps (core) / −25 bps (filler) — dump all.
- **Hold cap:** 105 bars from the first fill — scale out.
- **Cooldown:** 2 bars fully flat before a core entry; 50 bars
  after a filler exit before another filler entry.
- **Slippage:** max 200 bps per order; every order is $100+ notional.

Deterministic: decisions are pure integer math on closes. No clock, no
randomness, no environment, no network, no files.

## Trial (local grade, dev window 1440 bars)

- Net PnL: **+$10.38** on $1,000 starting capital (dev gate: > $0)
- Trades: **230** (worst 240-bar chunk: **31 trades**, above the
  race's 20-trade bar in every chunk of the dev window)
- Max drawdown: **2.2%** (bar: 25%)
- Rejected orders: **0**

## Layout

- `main.ts` — the bot (bars-replay protocol via `vendor/makefun-bars.ts`)
- `vendor/makefun-bars.ts` — vendor SDK shim, byte-for-byte from the kit
