# solana-sprint-dec23-makefun

[![make.fun · u-bryanphan-solana-1h-bar-paper-fa2d5333](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/nnt94/solana-sprint-dec23-makefun/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-fa2d5333/nnt94/solana-sprint-dec23-makefun/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-fa2d5333?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-fa2d5333)

Entry "Breakwater Sprint" for the make.fun bounty **Solana 1H Bar Paper Sprint (Dec 23)**: a deterministic paper-trading bot on hourly Solana bars. Weighted 2/8/24-hour momentum docked for distance below the 24-hour high, top four names filling the book under the 25% cap, breadth-set exposure with a sprint floor, 6-bar reviews, loose mechanical stops. Paper money only; no randomness, no clock, no network.

## Run

Requires Node 22.18 or later (runs TypeScript directly). The bot speaks the agent-fun/bars-replay/v1 line protocol on stdin/stdout; the competition kit grades it:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this-repository> --driver process
```

<sub>Entered on make.fun ref=nnt-20</sub>
