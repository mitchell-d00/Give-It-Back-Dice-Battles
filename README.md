<p align="center"><img src="logo.svg" width="96" alt="Give It Back: Dice Battles logo"></p>

# Give It Back: Dice Battles

**[Play in your browser](https://mitchell-d00.github.io/Give-It-Back-Dice-Battles/)**

A collectible dice battler in a single HTML file, set in the world of
Give It Back: The RPG. Collect dice in eight colours, build an army of up to
six, line it up in two ranks and roll for it.

It is free, with no ads, purchases or sign-up.

## Play

Open `index.html` in any browser. There is nothing to install or build.

To put it online, turn on GitHub Pages for this repository (Settings → Pages →
deploy from the `main` branch, root folder).

Your collection, coins, saved armies and settings are kept in the browser.

## What is in it

- **400 dice.** Eight colours, each with 10 monsters, 10 named heroes and
  30 commons such as the Red *Street Fighter Orc*.
- **Colours.** Every colour has a power and the advantage over one other
  colour: Red over Green, Green over Brown, Brown over Yellow, Yellow over
  Blue and Blue over Red; White over Black, Black over Purple and Purple over
  White. Advantage means one extra attack die. It is an edge, not a sure win.
- **Heroes** combine one of 6 races (Human, Dwarf, Elf, Orc, Halfling,
  Golemkin) with one of 6 classes (Warrior, Rogue, Mage, Cleric, Ranger,
  Paladin). Each race has a perk and each class an ability.
- **Monsters** come in 12 kinds, from goblins and skeletons to golems,
  gazers and legendary dragons.
- **Dice combat.** The attacker rolls attack dice, the defender rolls defence
  dice, and the difference is the damage. Melee dice fight from the front
  rank and ranged dice from either rank; when a front die falls, a melee
  reserve steps up to take its place. Cooldowns,
  poison, stuns, hexes and guards.
- **Fair computer generals.** The computer builds its army after seeing yours:
  a front line, ranged support, a healer when it can, and on harder settings
  colours with the advantage over yours. It scales to your army's strength
  (about 85% on Easy, equal on Normal, a bit more on Hard) at your dice's
  average level, and the builder shows both strengths before you fight. In
  AI vs AI games the two armies are built to match. Strength comes from
  simulating each die's attacks and defence; in testing, the stronger-rated
  army won 22 of 24 matchups, and Normal games came out 50/50.
- **You are a Dice Lord.** Since the Treaty of the Table, the realms settle
  every quarrel with dice, and every army belongs to a Dice Lord. You name
  yours when you start (and can rename it in Settings).
- **Modes.**
  - *The Court of Dice Lords*: every new portfolio gets its own court of
    21 randomly made rival lords in six ranks: Hedge Lords, Banner Lords,
    Landed Lords, Great Lords, High Lords and the Dice Throne. Each lord has
    a home realm, a style (Purist, Beastmaster, Champion, Schemer, Alliance
    or Collector), a grudge, and a strength set by their rank. Beat 2 lords
    of a rank to open the next. One lord at a time challenges you directly
    for 50% more gold. Lords you beat come back stronger for rematches. Take
    the Dice Throne to start a new season with a stronger court. Reset your
    portfolio and the whole court is different. You can study a lord's army
    before you accept, but you cannot change it.
  - *Practice battle*: build your army and the computer's army yourself,
    set the practice army's level, and test formations. No gold, spoils or
    records.
  - Two players on one device, or watch two rival lords fight AI vs AI with
    pause and speed controls.
- **Collecting.** You build every army from your own portfolio. Pick a home
  realm to start with 10 dice from it, a Traitor Pack of 5 deserters from other
  realms (one always from the colour that counters your weakness) and 200
  gold, then earn the rest:
  - Gold for every battle against a rival lord (35 for a Hedge Lord up to
    260 for the Dice Sovereign, 15 for a loss), 20 for a two-player game, 100 for finishing
    the walkthrough.
  - Spoils of war: after a win, claim one die from the army you beat.
  - A market of single dice that restocks after every battle, plus mixed and
    colour packs. Sell spare copies back for gold.
- **Levels and evolution.** Spend gold to level a die from 1 to 10. Every
  level adds health. At level 4 it evolves into a Veteran with a new name and
  +1 to attack rolls, at 7 into an Elite with +1 to defence rolls, and at 10
  into a Legend with an extra attack die. Each evolution unlocks a new chapter
  of its story. Computer armies get stronger levels on harder difficulties.
- **Secret mercenaries.** Ten grey sellswords from the Free Companies favour
  no colour and fear none. They cannot be bought; each one joins when you earn
  it.
- **Portfolio.** A dice album grouped by realm with set progress, a guide
  page for every die (what it does, a short history, a line of fluff and its
  battle record), your saved armies with win–loss records, and a realms guide
  to the eight colours and the story of the Great Die.
- **Easy to learn.** Hover any die for its details (tap ⓘ on touch screens).
  The walkthrough and a builder tour spotlight each part of the screen. While
  you build, your army panel and Start button follow you down the list.
  Tap an enemy to attack it with your selected die; if a target is not
  allowed (for example because of Taunt), the game says why. On phones and
  tablets an action bar sits at the bottom of the battle screen.
- **Settings.** Light, dark or automatic theme, army points, dice and
  computer speed, damage hints, sound, motion, text size and an
  "all dice unlocked" switch.

## Controls

| Action | Key |
| --- | --- |
| Attack with the selected die | A |
| Use its ability | S |
| Next ready die | Tab |
| End turn | E |
| Cancel or close | Escape |

Click a die to select it, then click a glowing target.

## Files

- `index.html`: the whole game: markup, styles, data, rules and AI
- `logo.svg`: repository logo and page icon
- `LICENSE`: MIT licence

## License

MIT. See `LICENSE`.
