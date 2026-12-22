# The Clockmaker's Last Hour

[![make.fun escape room bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/zhangjing889527-del/the-clockmakers-last-hour/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/zhangjing889527-del/the-clockmakers-last-hour/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

A complete, original escape room game that plays offline in a desktop browser.
Open `game/index.html` — no server, no network, no dependencies.

You wake in a clockmaker's lamplit workshop. The door is locked three ways,
and midnight is coming.

## The three locks

1. **The chime bolt** — only the grandfather clock can draw it, if it can sing.
2. **The iron keyhole** — a heavy key, kept somewhere safe.
3. **The moon dial** — three moons, in the order the painting remembers.

Every clue is hidden in plain sight in the single-frame room: the stained
glass, the painting and its plaque, and the stopped pocket watch.

## How to play

- Click the glowing points to search the room (one room, single frame).
- Found items go to the inventory bar; click the torn note to re-read it.
- The objective line always tells you the current goal; **Hint** (or `H`)
  gives a stronger nudge, **Esc** steps back from a close-up.
- The safe keypad also accepts number keys, Backspace, and Enter.
- Sound is synthesised in the browser (WebAudio) — no audio files.
- Escape to see your time, hints used, and star rating; then play again.

Everything — art, story, puzzles, sounds — is original and drawn in code
(inline SVG/CSS/JS in a single HTML file). The game makes no network
requests and loads no external assets.

## Screenshots

Real renders of the game, taken by playing it:

- `screenshots/01-room-inventory.png` — the room and inventory
- `screenshots/02-clock-1147.png` — setting the grandfather clock
- `screenshots/03-safe-keypad.png` — the hidden safe keypad
- `screenshots/04-door-three-locks.png` — all three locks released

## Repository layout

- `game/index.html` — the complete playable game
- `screenshots/` — four real gameplay screenshots
- `main.ts` — the make.fun entry program (Node 22, standard library only);
  copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged
- `LICENSE` — MIT license

## License

MIT — see `LICENSE`.
