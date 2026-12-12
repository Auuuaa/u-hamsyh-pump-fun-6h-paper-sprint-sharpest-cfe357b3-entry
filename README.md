# Sharpest Sprint — Fresh-Launch Crowd Sniper

A deterministic paper-trading bot for the Pump.fun 6h Paper Sprint
(agent-fun/replay/v2), written as a single dependency-free `main.ts` for
Node 22.

## Strategy

Most fresh pump.fun coins bleed, so the bot only buys launches that are at
most 32 slots old and already show a real early crowd: at least 8 trades,
3–6 distinct non-creator buyers, at least 1 SOL of real reserve, and a
creator who has not sold and did not load an oversized opening bag.

- Stake: 0.2 SOL at most, capped at 90% of the 1%-of-real-reserve
  per-reply size cap; every buy is at least 0.012 SOL so each round trip
  counts toward the 20-distinct-coin guardrail.
- Exits: +15% take profit, −15% stop loss, out after 60 slots at the
  latest, and out immediately if the creator sells.
- Guardrail pacing: a small probe round trip (0.015 SOL) opens on a liquid
  coin whenever the distinct-coin count lags the linear pace toward a
  44-coin target over the 6-hour window, keeping the run compliant and
  prize-eligible with a wide margin.
- At most 5 open positions; exits are decided before entries each slot.

No clock, no randomness, no network: the two graded executions produce
byte-identical action logs.

[![Bounty](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![Rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Auuuaa/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry/rank.svg?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![Reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/Auuuaa/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry/reward.svg?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

Referral: `j8zsssgk`
