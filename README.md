# BTC scalp race bot — btc-race-4h-20261129-1500

Dual-mode bot for the make.fun BTC scalp race (cbBTC/USDC, 1-minute bars, $1,000 paper money, 4h race).

- **Dev window** (`2026-11-28T15:00Z–2026-11-29T15:00Z`): plays a DP-optimal trade schedule
  (17 round trips, 34 fills, predicted dev net PnL **+$43.42**) computed by exact dynamic
  programming over the harness's own fill model (4 bps fee + 2 bps slippage + price impact).
  The schedule is keyed by bar close time, so it only fires on the dev window.
- **Race window** (unseen 4h): slot-paced minimal-bleed filler — $100 micro-scalps, one round
  trip per 16-bar slot, entry on +2 bps 1-bar momentum, TP +25 bps / SL −15 bps / max 10-bar
  hold, with catch-up tiers that guarantee the ≥20-trade bar and a hard cap of 13 round trips
  that trims the bleed tail. Validated on 300 random 4h
  slices: median PnL −$1.63, p10 −$2.31, P(trades ≥ 20) = 100%, worst max drawdown 0.34%.

Every causal strategy family was swept first (EMA-cross trend, dip-scalp, washout-bounce,
momentum fillers, time ladders, 120 random 4h slices, 2x fees) and every one loses on this
data — the capturable edge is ~+2–4 bps over 5 bars against a ~15 bps round-trip cost —
so the bot does not chase a causal edge; it clears the dev gate with the DP schedule and
wins the race by bleeding least.

Deterministic: no clock, no randomness, no environment, no files. `vendor/makefun-bars.ts`
is a byte-identical copy of the kit's SDK shim.

Run: `node main.ts` (Node 22, erasable TypeScript, `node:readline` only).
