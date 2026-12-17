# Pinewood Night Market — Spot the Difference
[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/kkker-yeran/makefun-spot-difference-dec17/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/kkker-yeran/makefun-spot-difference-dec17/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

A snowy night-market spot-the-difference game. Two canvas-drawn evenings at the
same little market — a cocoa stall, a bauble-hung pine, a bakery, a snowman and
a market cat — with **ten** quietly changed details to find. One self-contained
HTML file, no libraries, no network: it plays offline from `file://` in any
modern desktop or mobile browser.

## How to play

- **Click / tap either picture** where something differs. A golden ring with a
  green tick appears on *both* scenes, and the game tells you what changed
  ("The stall switched from cocoa to cider…").
- Wrong guesses flash a red ✗, shake the frame, and count as **mistakes**.
- The HUD tracks **found / remaining**, a running **timer**, and mistakes.
- **Hint** (3 per game) pulses a green ring around one unfound difference.
- Finding all ten brings up a win card with a **score** (faster, cleaner,
  hint-free runs score more), a 1–3 star rating, and confetti.
- **Restart** deals a fresh snowfall; a small WebAudio synth provides gentle
  success / error / win chimes (mutable, no audio files).

### Keyboard

Focus either picture, move the crosshair with the arrow keys (hold `Shift`
for fine steps), mark with `Enter` or `Space`. `H` uses a hint, `R` restarts.
The HUD is screen-reader labelled and toasts are announced via `aria-live`.

## The ten differences (spoilers)

Moon phase · snowman's scarf colour · cocoa stall repainted as cider ·
tree-top star turning red · a bakery window going dark · wreath bow colour ·
one string-light bulb changing colour · the market cat wandering off ·
a gift ribbon changing colour · a red balloon appearing by the sled.

## Run / hand in

```sh
# play: just open the page
open game/index.html        # or double-click it

# build the make.fun hand-in (Node 22, standard library only)
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to `/output` (or
`$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` there via the vendored
`vendor/makefun-game.ts` from the official kit.

Demo states for screenshots: `game/index.html?found=4&time=83&mistakes=1`
and `game/index.html?win=1&time=147&mistakes=2`.

## Licence

MIT — see `LICENSE`. The vendored `vendor/makefun-game.ts` is the make.fun
kit library, copied unchanged.
