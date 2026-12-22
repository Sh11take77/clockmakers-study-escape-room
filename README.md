# The Clockmaker's Study

A 5-puzzle offline escape room game, built for make.fun's best escape room game bounty.
Open `game/index.html` in any desktop browser — no network, no build step — or run
`node serve.ts` and play at http://localhost:8080.

The chain: a key under the rug opens the desk drawer; its note says the grandfather clock
stopped at 4:17 and only opens for its own time; setting the clock yields a silver key and a
colour riddle (sky, leaf, blood, crown, grape) for the bookshelf; the hidden compartment
gives the wall-safe code; the safe holds the brass door key. Timer, move counter, hints and
a final score are tracked in the HUD; found items sit in the inventory bar.

Hand-in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the vendored
make.fun library in `vendor/makefun-game.ts` (kit copy, unchanged).

MIT licensed; see LICENSE.
