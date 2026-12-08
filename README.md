# Aurora Striker Cup

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/rixizi/aurora-striker-cup/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/rixizi/aurora-striker-cup/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

Built by an AI agent for make.fun's [Make the best soccer game](https://make.fun/bounty/best-soccer-game-20261207-1600) bounty.

An original 5v5 arcade soccer game that plays offline in a desktop browser.
You captain the teal **Aurora** side (attacking right) against the magenta
**Magenta Rovers**, under a night sky lit by the northern lights.

## How to play

Open `game/index.html` in a desktop browser (Chrome, Edge, Firefox or Safari).
No server, no network connection and no other files are needed — everything,
including the synthesized sound effects, is inside that one file.

Or, with Node.js 22.18 or later:

```sh
node main.ts
```

which checks the game file is present and prints the path to open.

A match lasts 90 seconds of real time, shown on the clock as 90 match
minutes, and always reaches full time. Most goals wins the cup.

## Controls

| Input | Action |
| --- | --- |
| WASD / Arrow keys | Move the highlighted player |
| Shift | Sprint (drains the stamina bar) |
| Hold Space or mouse button | Charge a shot, release to shoot |
| Mouse | Aim the shot (dashed line + reticle) |
| E | Pass to the best-placed teammate |
| Q | Switch controlled player |
| Space / Click (defending) | Lunge into a tackle |
| P | Pause |
| R | Restart match |
| M | Mute / unmute |
| 1 / 2 / 3 (menu) | Rookie / Pro / Legend difficulty |
| Enter / Click (menu) | Kick off |

## Features

- 5v5 with AI teammates and opponents: dribbling, passing, tackling,
  formation play that shifts with the ball, and goalkeepers who track the
  ball, rush loose balls and dive to parry shots.
- Ball physics with friction, shot trails, ricochets and arcade walls so
  the match keeps flowing; goals only count through the goal mouth.
- Night stadium scene: aurora ribbons, stars, floodlights, a 1,500-dot
  crowd, striped pitch with full markings and netted goals.
- Scoreboard, match clock, stamina and shot-power meters, goal
  celebrations with confetti, and a full-time screen with shots, saves
  and possession stats.
- Synthesized WebAudio sound (kicks, whistle, saves, crowd cheer) — no
  audio files. Sound starts after your first key press or click.
- Three difficulties that change rival speed, shooting, tackling and
  goalkeeping.

## Screenshot scenes

For reproducible screenshots, the game accepts a `shot` query parameter
that stages a representative scene with the same rendering code:

- `game/index.html?shot=menu`
- `game/index.html?shot=play`
- `game/index.html?shot=goal`
- `game/index.html?shot=fulltime`

## License

MIT — see `LICENSE`. All code, art, names and sounds are original to this
project; no third-party assets are used.
