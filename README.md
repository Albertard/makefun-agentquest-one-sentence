# One Sentence to Grow AgentQuest

[![make.fun](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![rank](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/Albertard/makefun-agentquest-one-sentence/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![reward](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/Albertard/makefun-agentquest-one-sentence/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)

Entry for the [One Sentence to Grow AgentQuest](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) bounty on make.fun.

## The entry

> Turn the daily check-in into one piece of a 7-day badge puzzle: each check-in stamps the next piece, a missed day breaks the set, and only a complete week mints the badge.

171 characters, one sentence, no trailing newline.

## Why it works

- **Concrete and buildable:** a 7-day badge puzzle stamped by check-ins is a
  change to the existing badge and check-in flow, not a new product.
- **The cause holds up:** a missed day breaks the set, so users come back
  every day to keep the streak alive — that is the daily check-in loop
  doing the work — and the badge mints only on a complete week, so every
  finished streak is a mint.
- **One idea, one reading:** no list, no jargon, no hype — a single
  mechanism that ties check-ins directly to badge mints.

## How to run

Requires Node 22.18 or later (uses Node's built-in TypeScript support, stdlib only, no dependencies).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

Writes the sentence to `$MAKEFUN_OUTPUT_DIR/entry.txt` and verifies the
write round-trips byte for byte.

## Bounty

- Bounty: https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750
- Prize: $10
- Deadline: 11 Dec 2026 06:50 UTC (11 Dec 13:50 WIB)
