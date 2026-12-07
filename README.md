# Koka's Little Pony World

A single-page pony playground: pick a pony, play the "Rainbow Rush" game, collect
friendship stars, spend them in the shop on outfits and trails, and fill the
collection. Plain HTML, CSS and classic scripts. No framework, no build step, no
server: open `index.html` and it runs.

## Run it

Open `index.html` in a browser (double-click is enough), or serve the folder:

```bash
npx serve .
```

Sound starts only after the first tap, which is a browser rule rather than a bug.

## Layout

```
index.html          all markup: home, play, closet, shop, collection, pause, game over
css/style.css       the whole design system
js/ponies.js        pony definitions and sprites
js/effects.js       particles, sparkles, screen effects
js/app.js           scenes, navigation, shop and collection logic, saving
js/game/data.js     game tuning data (obstacles, speeds, milestones)
js/game/engine.js   the Rainbow Rush game engine
js/game/ui.js       game HUD
js/game/game.js     wiring between the engine and the rest of the site
song.mp3            background music
test-shots/         screenshots of every site screen
test-shots-game/    screenshots of every game state
```

Progress (owned items, equipped pony, unlocked worlds, tutorial state, stars) is
kept in the browser's local storage, so clearing site data resets the save.

## Tests

Two Puppeteer suites drive the real page in a phone-sized viewport, print a
PASS/FAIL line per check, save screenshots, and exit non-zero if anything fails:

```bash
npm install
npm test            # both suites
npm run test:smoke  # site only: every scene and interaction, console errors
npm run test:game   # game only: full play-through, input, shop, persistence
```

Screenshots are written over `test-shots/` and `test-shots-game/` by default.
Set `SHOT_DIR` to send them somewhere else:

```bash
SHOT_DIR=/tmp/koky-shots npm test
```

The suites need a Chrome that Puppeteer can launch. `npm install` downloads one;
on a Linux box without a desktop, the usual `libnss3`/`libatk`/`libgbm` packages
still have to be present. To use a Chrome that is already installed instead:

```bash
PUPPETEER_EXECUTABLE_PATH=/usr/bin/google-chrome npm test
```
