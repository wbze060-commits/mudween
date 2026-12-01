# MUDween: Product

MUDween ("The Haunted Text Adventure, Reborn") is a single-player, browser-based text adventure in the style of the classic MUDs. It was built for the Kiroween 2026 hackathon, Resurrection track. Live demo: https://wbze060-commits.github.io/mudween/

## Story

A hundred years ago on Halloween night, the Pumpkin King was outshone by the moon at a wedding he wasn't invited to. He broke the moon into three shards. Since then Blackroot Manor has been stuck at 11:47 PM. The player is the first living visitor since. The goal is to find the three shards, carry them to the observatory and `place shards` in the cradle so midnight can arrive.

Tone: wry, gothic-cozy, with melancholy under the jokes. Narration is second person, with short, punchy, joke-bearing descriptions. Keep new text in this voice.

## Rooms (12)

Room ids as used in `ROOMS`:

| id | Name | Exits | Notes |
|---|---|---|---|
| `gates` | Iron Gates of Blackroot | N graveyard | Start room |
| `graveyard` | Old Graveyard | S gates, W patch, E chapel, N foyer, down crypt | Hub |
| `patch` | Pumpkin Patch | E graveyard | Pumpkin lantern |
| `chapel` | Ruined Chapel | W graveyard | Widow Morwen, bell |
| `foyer` | Manor Foyer | S graveyard, W library, E kitchen, up landing | Grimalkin |
| `library` | Dusty Library | E foyer | Grimoire, hidden brass key |
| `kitchen` | Witch's Kitchen | W foyer | Silver dagger (drawer), candy corn, healing soup |
| `landing` | Upstairs Landing | down foyer, W observatory, E bedroom | |
| `observatory` | Observatory | E landing | Crescent cradle with 3 sockets, the ending |
| `bedroom` | Master Bedroom | W landing | Dresser holds the silver locket |
| `crypt` | Crypt | up graveyard, E vault | Dark without the lantern; skeleton fight; vault door is locked |
| `vault` | Pumpkin King's Vault | W crypt | The King |

## NPCs (3)

Each NPC lives in one room and has `greet` (rotates on repeat visits), `topics` (keyword lookup for `ask X about Y`) and `fallback` lines (rotating). Their replies change with how many times you have spoken to them.

- **Grimalkin** (foyer): a cat who gossips and works as the hint system in character. Knows where everything is.
- **Widow Morwen** (chapel): the bride, grieving and gracious. Trades her shard for her lost locket.
- **The Pumpkin King** (vault): theatrical, ALL-CAPS, secretly sad. Trades his shard for candy corn, or for the answer to his riddle ("coffin").

## Quest design

Three shards, each with a different verb, plus a finale:

1. **Grieved (Morwen):** `open dresser` in the bedroom, `take locket`, `give locket to morwen` in the chapel. Shard comes automatically.
2. **Guarded (crypt):** needs the lantern from the patch (the crypt is dark without it). `open sarcophagus` wakes Captain Blackroot (the skeleton, 20 HP). Beat him with the silver dagger (5-9 dmg), `cast ember` (7-11 dmg, spell learned by `read grimoire` in the library) or fists (2-4 dmg), then `take shard`.
3. **Enthroned (King):** `search shelves` in the library for the brass key, `take key`, unlock the vault door by walking east from the crypt. Then `give candy to king` (candy from the kitchen) or answer the riddle ("coffin", accepted anywhere in the vault).
4. **Finale:** with 3 shards, `place shards` in the observatory triggers `winGame()`.

Score is out of 100: lantern 5, key 10, dagger 5, locket 10, Ember spell 10, three shards at 20 each. Final rank titles run from "ACCIDENTAL SAVIOUR" to "MOON-MENDER, FIRST CLASS" (100).

Health is 30. The skeleton deals 2-5 per turn. The kitchen soup restores up to 10 HP and has 3 ladles. Dying ends the run; `restart` resets everything.

## Design principles

- The game must always be finishable. Every required item is reachable and no state can soft-lock the player.
- Every quest step is reachable from `hint` (contextual next-step nudge, `getHint()`) and from NPC dialogue.
- Rewarding curiosity: extra verbs (`listen`, `smell`, `knock`, `pet`, `xyzzy`) and per-room `scenery` give flavour text.
- Help the player on small screens: clickable command chips, an on-screen direction pad, and Tab completion.
- Respect `prefers-reduced-motion` and light/dark color schemes.
