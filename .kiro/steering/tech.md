# MUDween: Technical Overview

## Architecture

- The whole game is one file: `index.html` (HTML + `<style>` + one `<script>`). There is no build step, bundler, package manager, framework, test runner or server. Open the file in a browser to play.
- Plain ES5-style JavaScript (`var`, function declarations, `"use strict"`). Match this style when editing; don't introduce modules, classes or toolchains.
- External dependency: Google Fonts (IM Fell English, IM Fell English SC, VT323), loaded via `<link>`. The game must still work if fonts fail to load (fallbacks are Georgia / monospace).
- Hosted via GitHub Pages from `main` at https://wbze060-commits.github.io/mudween/. Anything merged to `main` goes live.
- Do not change game logic when making cosmetic or metadata changes.

## Script layout (in order inside `<script>`)

1. **World data:** `DIRS`, `OPP`, `ROOMS` (name, desc, optional `darkDesc`, `exits`, `scenery`), `ITEMS` (name, `home`, `points`, desc, `takeLine`), `NPCS` (greet, topics, fallback, portrait `img`, `room`), `AMBIENT` lines.
2. **State:** one global `S` created by `freshState()`.
3. **Audio:** WebAudio `beep()`/`snd(kind)`; no audio files. Wrapped in try/catch and toggled by `soundOn`.
4. **Output:** `print(text, cssClass)` appends to `#log` using `textContent` (never `innerHTML`, so text is safe). `printSeq()` prints timed sequences. `say(npc, text)` prints NPC speech.
5. **Rendering:** `describeRoom()`, then sidebar renderers (`renderVitals`, `renderInv`, `renderNpc`, `renderMap` (SVG), `renderChips`, `renderQuests`), all called from `renderAll()`.
6. **Events and combat:** `gainShard()`, `gameOver()`, `winGame()`, `inCombat()`, `skeletonTurn()`, `attackSkeleton()`.
7. **Hints:** `getHint()` and `questText()`.
8. **Parser and handlers:** `move`, `doExamine`, `doTake`, `doGive`, `doAsk`, `doTalk`, `processCommand`, `afterCommand`, `restartGame`.
9. **UI wiring:** form submit, direction pad, history (Up/Down), Tab completion (`acCandidates`), help modal, sound and restart buttons, one-second timer, `intro()` (called at load).

## State (`S`)

Held in memory only. There is no localStorage or save/load, so a page reload starts a fresh game.

- `room`, `hp`/`maxhp`, `score`, `moves`, `shards`, `inv` (array of item keys), `visited` (map of room id to true), `soup`, `enemyHp`, `over`, `won`, `lastLine`, `startedAt`/`endedAt`, `scores` (label/points pairs for the `score` breakdown).
- `flags`: a free-form object for quest progress, e.g. `keyFound`, `keyTaken`, `drawerOpen`, `daggerTaken`, `dresserOpen`, `locketGiven`, `spell`, `sarcophagusOpen`, `skeletonAwake`, `skeletonDead`, `cryptShard`, `vaultUnlocked`, `kingMet`, `riddleActive`, `riddleWrong`, `kingShard`, `candyGiven`, `shardFrom_morwen|crypt|king`, `met_<npc>`, `lastNpc`, `taken_<item>`.
- `talked`: per-key counters used by `rotate()` to advance greeting/fallback lines.
- `restartGame()` replaces `S` with `freshState()`, clears the log and runs `intro()`.

Derived helpers: `has(item)`, `dark()` (crypt without lantern), `npcHere()`, `npcByName(word)`, `findItem(word)`, `itemVisibleHere(key)`, `visibleItems()`.

Items whose location depends on flags (`key`, `dagger`, `locket`) are handled specially in `itemVisibleHere()`. Other items use `home` and `taken_<item>` flags. `drop` rewrites `ITEMS[x].home` to the current room.

## Command parser

`processCommand(raw)` in order:

1. Trim, echo to log, push to history, hide completions.
2. If `S.over`, only `restart` is accepted.
3. Increment `S.moves`, lowercase and normalize the input (strip trailing punctuation, collapse spaces).
4. **Riddle interception:** in the vault, before the king's shard is paid, any input containing "coffin" solves the riddle. Other short non-command inputs count as wrong guesses once the riddle is active.
5. Split into `verb` and `rest`. A bare direction word or `go/walk/move <dir>` calls `move()`.
6. A `switch (verb)` dispatches to handlers. `noArt()` strips filler words (the, a, an, to, about, with, on, in, into). Verb aliases are listed as stacked `case` labels (e.g. `take/get/grab`, `x/examine/inspect`).
7. Unknown verb: if the verb is the NPC's name in the current room, talk to them; else print a "doesn't understand" line.
8. If in combat and the player did something other than a free action, the skeleton may strike (60% chance). Then `afterCommand()` re-renders everything, may print an ambient line (10% chance) and refocuses the input.

Item and NPC lookup is by substring and alias (`findItem`, `npcByName`). `ask <npc> about <topic>` matches topic keys by substring against `npc.topics`; the last matching key wins.

## Conventions for changes

- Keep everything in `index.html`. New rooms need a `ROOMS` entry, exits in both directions, `MAP_POS` and `MAP_EDGES` entries (SVG map), a `shortName` entry, and optionally `listen`/`smell` text.
- New NPC topics are just keys in `NPC.topics`. Add a `fallback` mention so players can discover them.
- New quest steps must also update `getHint()` and `questState()`. Keep the score total at 100 or update the `/ 100` strings (sidebar and `score`).
- Use `print()` (text only). Don't build log lines with `innerHTML`.
- Keep UI accessible: the log has `role="log"` and `aria-live`, buttons have labels, and focus returns to `#cmd` after actions.
- Verify by opening `index.html` in a browser and playing through. There is no automated test suite.
