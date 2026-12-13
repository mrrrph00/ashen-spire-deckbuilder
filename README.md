# ashen-spire-deckbuilder

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/mrrrph00/ashen-spire-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/mrrrph00/ashen-spire-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Ashen Spire** — an original roguelike deckbuilder in one static page. Climb eight floors of a burning tower on a branching room map (battles, elites, rest sites, a shop, mystery events, and the Ashen Warden boss). Every combat is a hand of cards with 3 energy, draw/discard/exhaust piles, telegraphed enemy intents, a live threat bar totalling incoming damage after your Block, an Ember Combo that adds +2 damage from your third card each turn, Block / Vulnerable / Weak / Strength / Ember status effects, potions, relics, gold, and a 1-of-3 card draft after each victory. Death ends the run.

![Combat with enemy intents](screenshots/1-combat-intents.jpg)
![The spire map](screenshots/2-spire-map.jpg)

## Play

Open `game/index.html` in a desktop browser — no build step, no network. Or serve it:

```sh
python3 -m http.server 8080 --directory game
# then open http://localhost:8080
```

Controls: click cards (or keys 1–9), click an enemy to aim targeted cards, **E** ends the turn, **D** shows your deck, **M** shows the map, **Esc** closes panels.

## Hand in / verify

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and writes `dossier.json` with the vendored make.fun library in `vendor/makefun-game.ts`.

Entered for [make.fun's "Make the best roguelike deckbuilder game" bounty](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
