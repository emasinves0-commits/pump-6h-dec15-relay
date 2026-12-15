# Dec-15 Relay — Pump.fun 6H Paper Sprint (Dec 15)

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/emasinves0-commits/pump-6h-dec15-relay/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815/emasinves0-commits/pump-6h-dec15-relay/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-15-9d39e815)

Paper-trading bot for the Pump.fun 6H Paper Sprint: 10 SOL of
paper money, six unseen hours of pump.fun bonding-curve replay,
ranked by net PnL after every fee. Only a finish above holding
cash is paid; guardrails demand round trips on at least 20 coins
and at most 50% drawdown. No real-money trading, no keys, no
live orders — replay only.

## Idea

The money on this tape sits in graduations — coins whose real
reserve climbs toward ~85 SOL and whose price ends near 14.7x the
launch print. Earlier editions of this template were won by bots
trading hundreds of fills, pyramiding only inside profit, and
riding graduations instead of scalping them; the documented
opposite failure is one-shot leader sizing (65% drawdown, below
hold-cash). This bot combines both lessons:

- **Entry sleeves** — accelerating momentum near the window high,
  a strict cap-table surge, dip-and-reclaim, second-wave reclaim,
  flush recovery, reserve-velocity recovery, and older runners
  near peak reserve. Every sleeve demands many distinct buyers,
  no dominant wallet, and a contained sell ratio; a launch guard
  and creator-sell blacklist keep bundle dumps out.
- **Earned sizing, depth-scaled** — a 0.5 SOL initial stake, then
  profit-gated pyramid adds as price steps up, with the stake
  target scaled by live reserve depth (0.055 SOL per SOL of
  reserve) and capped per mint at 5% of real reserve so exits
  stay liquid. Conviction is paid for as depth confirms it;
  hope is not.
- **Graduation-riding exits** — -15% hard stop, a quarter tranche
  at +120%, a 25% trailing stop armed at +70%, and deep into a
  profitable graduation the bot holds through completion instead
  of trailing out of the tail the ranking pays for.
- **Drawdown governor** — stakes scale down from 5% drawdown,
  throttle at 9%, entries stop at 15%, flatten at 28%: far inside
  the 50% guardrail, so a bad final window stays eligible.
- **Guardrail probes** — tiny round trips on deep, quiet curves
  keep the coin count ahead of the 20-coin bar.

Parameters are chosen on seven overlapping 6h windows of the dev
tape by mean/median/worst net PnL (not by dev score), because the
final window is unseen: mean +2.43 SOL, median +1.36, worst
-0.29, 6/7 windows positive, max drawdown 7.0%, at least 29
coins round-tripped in every window; disjoint 6h slices
[+1.37, +0.16, +1.25, +9.02].

Deterministic by construction: no clock, no environment, no
randomness; identical input produces identical orders byte for
byte, under Node 22 and Bun alike.

## Layout

- `main.ts` — entrypoint; wires the strategy to the shim.
- `strategy.ts` — every trading decision and the tuned parameters.
- `vendor/makefun-bot.ts` — the kit's wire-protocol shim, as shipped.
