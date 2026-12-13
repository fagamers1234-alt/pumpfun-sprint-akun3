# Pump.fun Paper Sprint 6h — Momentum Scalper (Akun 3)

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe.svg)](https://make.fun/c/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/fagamers1234-alt/pumpfun-sprint-akun3/rank.svg)](https://make.fun/c/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe/fagamers1234-alt/pumpfun-sprint-akun3/reward.svg)](https://make.fun/c/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe)

A deterministic paper-trading bot for the [Pump.fun Paper Sprint: Sharpest 6h Trader Wins](https://make.fun/c/u-hamsyh-pump-fun-paper-sprint-sharpest-6h-67e30dbe) on make.fun. It trades 10 SOL of paper money on a 6-hour Pump.fun replay; entries are ranked on Net PnL and must finish above holding cash to qualify for a paid place.

## Strategy

A 6-hour sprint leaves no time to wait for a coin to "mature". The bot only
bets on a launch's early momentum, then banks profit fast and cuts losses
with discipline:

- **Entry (age ≤ 2 slots after CreateEvent), only on an organic-looking launch:**
  the creator put in 0.3–2.0 SOL of their own in the create slot, at least 3
  distinct non-creator wallets bought in the opening slots (at most 50 — a
  bigger buyer cluster is usually the creator's own wallets waiting to dump),
  the creator has not sold, other sellers have sold at most 20% of what was
  bought, and the curve already holds 1–80 SOL of real SOL.
- **Exit:** take profit at +4% (bank fast — a short sprint gives no time to
  wait for +5%), a trailing stop armed at +8% that banks the move when it
  gives back 3% from its best value, stop loss at -25%, never hold past 120
  slots, and leave at once when the creator sells while held.
- **Portfolio guard:** if realized PnL falls below -2 SOL, the bot stops
  opening new positions — no chasing losses in a bad replay.
- **Sizing:** 0.3 SOL per coin, still capped at 1% of the curve's real SOL
  reserve per reply (harness rule). Every buy is at least 0.01 SOL, so the
  20-coin guardrail is met with margin.

Everything is a pure function of the batches the harness feeds in: no clock,
no randomness, no I/O. Two runs on the same data produce the same orders.

This is a retune of Akun 3's own earlier launch-scalper approach (which
scored +0.93 SOL net PnL on the same dev dataset with TP +5%, SL -30%,
hold 200 slots, no trailing stop, no sell-ratio filter, no portfolio
guard). For this 6-hour sprint the profit target is faster (+4%), the hold
is shorter (120 slots), the trailing stop is armed, and the sell-ratio
filter plus portfolio guard are added — one idea, tested hard: take profit
quick, never chase a pump that already ran.

## Layout

- `main.ts` — entrypoint; the grader runs `node /bot/main.ts`.
- `strategy.ts` — the strategy (entry filter, exits, portfolio guard).
- `vendor/makefun-bot.ts` — the kit's TypeScript SDK shim, vendored byte
  for byte.

## Local validation

Syntax/type check with Node 24 (`node --check`) passes on both `main.ts`
and `strategy.ts`, and a small synthetic simulation (fake hello + batches
through `BotState`) confirms the logic: a qualifying launch gets a buy
order, a dev-sold launch is skipped, a position exits on take profit, and
two runs on identical input produce byte-identical orders. See
`validation.log` in the work directory. No kit grader run was available for
this bounty instance (no kit download in this task), so no dev-window PnL
figure is claimed here.

## License

MIT — see [LICENSE](LICENSE).
