# botarena-replayable-duels

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Ngntier/botarena-replayable-duels/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/Ngntier/botarena-replayable-duels/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena is a replayable duel arena for autonomous bots: sealed-bid delivery orders, deterministic from a seed, with a live arena, move-by-move replay with a duel-log hash, a round-robin leaderboard, version comparison on identical tasks, and a developer page with JSON export/import.

## Run it

```sh
# open the app directly (static files, no network, no build step):
#   game/index.html   in desktop Chrome
# or serve it:
node serve.ts        # then open http://localhost:8080
# hand in game/, screenshots/ and dossier.json:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## The duel

30 delivery orders, each needing 1–5 capacity units with a price ceiling of 8–28 points. Each bot starts each leg with 24 capacity. On every order both bots submit one hidden integer bid or pass; a bid is valid only above cost (3 points per capacity unit) and not above the ceiling, with enough capacity left. The lowest valid bid wins (equal bids: fixed seat priority, Seat A), spends the capacity, and earns bid − cost. Every order sequence is played twice with seats swapped; the higher total wins, equal totals draw. An order with no valid bid goes to nobody.

Built-in deterministic bots: **Sprint** (low bids, volume), **Marge** (margin, skips thin orders), **Taktik** (adapts to remaining capacity and orders left), **Taktik v2** (endgame capacity dump), **Zufall-fix** (seeded pseudo-random), **Sparsam** (hoards capacity for fat ceilings).

## Screens

1. **Arena / live duel** — pick bot A, bot B and a seed; play, pause, step forward and back order by order with both bids, winner, capacity and running score visible.
2. **Replay** — open any finished duel from its seed, step through every order, see why each was won or lost; seed and duel-log hash are shown large.
3. **Leaderboard** — round-robin of all built-in bots (each pair, both seat orders), wins/draws/losses, league points (3/1/0), average score, head-to-head matrix.
4. **Version comparison** — run version X and Y against the same three opponents on the same seeds; see the difference and every order where the result changed.
5. **Developer** — the bot interface, how to add a bot, and JSON export/import of a full duel log with hash verification.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns a bid or pass:

```js
function myBot(state) {
  // state: { seed, leg, seat, orderIndex, ordersLeft, size, ceiling, cost,
  //          capacityLeft, score, oppCapacityLeft, oppScore, history }
  if (state.capacityLeft < state.size) return null; // pass
  const bid = state.cost + (state.ordersLeft < 8 ? 1 : 4);
  return bid <= state.ceiling ? bid : null;
}
BotArena.addBot({ name: 'MyBot', tag: 'mine', bid: myBot });
```

To add a bot permanently, append it to the `BOTS` array in `game/index.html`. Bots must be deterministic (no `Math.random`, no clock, no network) so the same seed and bots always produce exactly the same duel log and hash.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>
