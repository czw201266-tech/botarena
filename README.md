# BotArena — Replayable Duel Arena for Autonomous Bots

A single-file, zero-dependency web app: open `game/index.html` in any modern browser.
No build step, no network requests, no external assets.

## What it does

- **Deterministic engine** — a seeded PRNG (mulberry32) drives spawns and every
  strategy decision. The same seed + same bots always produce the identical
  result fingerprint (FNV-1a hash shown after each match). A built-in
  "Verify determinism" button re-runs the current duel and compares hashes.
- **4 built-in strategies**
  - **Hunter** — aggressive chaser, fires on the move.
  - **Sniper** — long-range, leads the target, fires only on a clean line.
  - **Guardian** — holds the centre, orbits at mid range.
  - **Trickster** — seeded jukes/feints, burst fire at point blank.
- **16 preset matches** — seeded duels covering every pairing and rematch.
  Click one to load and replay it.
- **Tick-by-tick replay** — every match is precomputed frame by frame, so
  play / pause / step ±1 tick / scrub / 0.25×–4× speed are exact.
  Keyboard: `Space`, `←`, `→`, `R`.
- **Custom bots** — paste JavaScript and duel a built-in strategy.
- **Tournament mode** — 8 entrants (each strategy as Alpha/Beta variants),
  single elimination (quarterfinals → semifinals → final), fully reproducible
  from the tournament seed. Click any bracket match to replay it.

## How a match works

- Arena 960×640, bots spawn on opposite sides with seeded vertical jitter.
- Each tick (max 900): bots decide `{move, turn, fire}`, move/turn with
  clamped physics, spend energy to fire, bullets fly and collide in a fixed
  order. Fixed iteration order + seeded RNG = reproducibility.
- Win by knockout, or by remaining HP at timeout; an exact HP tie is a draw
  (in tournaments, draws advance the higher-HP bot, then the first entrant —
  always deterministic).

## Custom bot API

Your code is the body of `decide(me, enemies, arena)`:

```js
// me / enemies[i]: {id, name, x, y, angle, hp, energy, cooldown}
// arena: {width, height, tick, maxTicks}
const e = enemies[0];
if (!e) return { move: 0, turn: 0, fire: false };
const dist = Math.hypot(e.x - me.x, e.y - me.y);
const diff = Math.atan2(e.y - me.y, e.x - me.x) - me.angle;
return { move: dist > 160 ? 1 : 0, turn: Math.max(-1, Math.min(1, diff * 2)),
         fire: Math.abs(diff) < 0.12 };
```

Return `{move: -1..1, turn: -1..1, fire: boolean}`; values are clamped.

### Sandbox (and its honest limits)

Custom code runs through a simplified in-page sandbox:

- compiled with `new Function`, with `window`, `document`, `globalThis`,
  `fetch`, storage, timers, `eval`, `Function`, etc. shadowed as `undefined`;
- inputs are **deep-frozen snapshots**, so a bot cannot mutate engine state;
- returned actions are validated and clamped;
- a throwing bot idles that tick; after 5 errors (or one call exceeding the
  ~8 ms budget) the bot is benched for the rest of the match.

Limits: this is **not** a hard security boundary. Code runs on the main
thread, so a deliberate infinite loop cannot be interrupted, and determined
code may find escapes that parameter shadowing does not cover. Treat custom
bots as trusted-but-contained: fine for your own experiments and friendly
duels, not for running hostile code. A production version would move custom
bots into a Web Worker with a hard timeout.

## Engine API (for automation / automated checks)

```js
window.BotArena.runMatch(seed, ['hunter', 'sniper'])
// -> {seed, bots, winner, winnerName, winnerIndex, ticks, reason,
//     hash, fingerprint, finalHp, stats, frames}

window.BotArena.PRESETS            // 16 preset matches
window.BotArena.BUILTIN_IDS        // ['hunter','sniper','guardian','trickster']
window.BotArena.runTournament(2026)// -> {seed, entrants, rounds, champion}
window.BotArena.compileCustomBot(code) // -> decide(me, enemies, arena)
```

`frames[t]` is the render snapshot at tick `t`
(`{tick, bots:[{id,name,color,x,y,angle,hp,energy,alive}], bullets:[…]}`),
which is exactly what the replay UI draws.

## Files

- `game/index.html` — the entire app (markup, styles, engine, UI).
- `main.ts` — the entry program: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` with the vendored library.
- `vendor/makefun-game.ts` — make.fun's game library (`buildDossier`).
- `screenshots/` — real captures of the running app (arena, replay, presets,
  tournament).
- `README.md` — this file.
- `LICENSE` — MIT.

## make.fun bounty

[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/czw201266-tech/botarena/rank.svg)
![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/czw201266-tech/botarena/reward.svg)

Bounty page: https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b
