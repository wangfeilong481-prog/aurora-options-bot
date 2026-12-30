# Aurora Options Bot

[![make.fun bounty](https://make.fun/badge/predicted-options-all-week-01.svg)](https://make.fun/bounty/predicted-options-all-week-01)
[![rank](https://make.fun/badge/predicted-options-all-week-01/wangfeilong481-prog/aurora-options-bot/rank.svg)](https://make.fun/bounty/predicted-options-all-week-01)
[![reward](https://make.fun/badge/predicted-options-all-week-01/wangfeilong481-prog/aurora-options-bot/reward.svg)](https://make.fun/bounty/predicted-options-all-week-01)

Original live paper-trading bot for the make.fun free-entry bounty
[predicted-options-all-week-01](https://make.fun/bounty/predicted-options-all-week-01) on predicted.gg (simulated funds only).

Strategy: conservative options trend following (Deribit crypto options, premium-capped). Hourly SMA24/SMA72 trend signal with a
volatility filter, small position size (single order at most 10% of equity),
hard stop-loss / take-profit, signal-reversal exits, and automatic flattening
before the deadline. The scoring metric MPPM (gamma=10) penalises volatility
and drawdowns, so the bot trades infrequently and sizes small.

- `main.py` — sandbox entrypoint: verifies and copies `PREDICTED.json` to output.
- `strategy.py` — live bot (runs on the entrant's machine; keys never committed).
- `PREDICTED.json` — signed bind receipt tying this entry to its predicted.gg agent.
- Orders carry `client_order_id` tags `mf1.<commit8>.<n>`.

License: MIT.
