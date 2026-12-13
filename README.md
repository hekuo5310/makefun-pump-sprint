# makefun-pump-sprint

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/hekuo5310/makefun-pump-sprint/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/hekuo5310/makefun-pump-sprint/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

A conservative paper-trading bot for the pump.fun bonding-curve replay. Small stakes (0.06 SOL) on established young curves with real reserves, several distinct buyers and continuing net inflow; mechanical exits (+22% take-profit, -8% stop, trailing stop, 120-slot time limit, creator-sell and flow-fade exits); plus paced 0.01 SOL guardrail probes on liquid curves so the run clears the 20-coin round-trip bar. Capital preservation first: only a positive net PnL qualifies for a paid place.

Run: `node main.ts` (Node 22.18+). The grader speaks agent-fun/replay/v2 on stdin/stdout; `vendor/makefun-bot.ts` is the kit SDK shim, `strategy.ts` is the trading logic. Deterministic: no clock, no randomness, no I/O.
