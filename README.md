# Hearthbook

A personal Pathfinder 2e (Remaster) character builder that runs entirely in the browser. No account, no server: your characters live in your browser's local storage and can be exported as JSON or PDF.

Hearthbook is a fan project. It is not affiliated with, endorsed by or sponsored by Paizo.

## Features

- Ancestry, heritage, background, class, ability boosts with hover explanations of where each bonus comes from, conditional bonuses
- Skills, feats (with browser), proficiency ranks derived from class features
- Defenses card: HP (with heritage override and HP feats such as Toughness), AC, Fortitude, Reflex, Will, Perception
- Spells, equipment and shop, companions, familiars, eidolons and mounts with actions and conditions
- Class selections: Commander tactics folio, Animist apparitions, Runesmith repertoire
- Creature library (about 2,000 stat blocks) and Summoner eidolon types with level-based statistics, added to Companions in one click
- PDF export
- Weapon, armor and shield traits with rules text, switches for conditional effects (Sweep, Parry, Bulwark and more), unequip that keeps items in the inventory
- Mobile layout and installable PWA that works offline

## Run it

It is a static site, so any static server works:

```
python3 -m http.server 8765
```

then open http://localhost:8765. Opening `index.html` straight from disk will not work, because the data files are loaded with `fetch`. The service worker only registers on HTTPS or localhost.

Hosting on Netlify, Vercel or GitHub Pages needs no build step: publish the repository root.

## Layout

- `index.html`: the whole app (HTML, CSS, JS)
- `data/*.json`: rules, feats, spells, equipment and companion data
- `sw.js`, `manifest.webmanifest`, `icons/`: PWA files. Bump the cache name in `sw.js` when you publish a new version.

## Data and licensing

The game data in `data/` is extracted from the [Foundry VTT Pathfinder 2e system](https://github.com/foundryvtt/pf2e), which carries Paizo's Pathfinder text under the [ORC License](https://paizo.com/orclicense). Rules text remains the property of Paizo Inc. Reference: [Archives of Nethys](https://2e.aonprd.com/).

The application code is by the repository owner. No license has been chosen for it yet, so by default all rights are reserved; add a `LICENSE` file if you want others to reuse it.

Pathfinder is a registered trademark of Paizo Inc.

### Newer features
- Automatic bonuses from feats and items, with a tooltip showing the source; situational ones are switches you flip on
- Weapon and armor runes (potency, striking, resilient, property runes) with their effects on attacks, damage and saves
- Feat prerequisite and level checks that warn without blocking you
- Play tab: HP, temporary HP, hero points, dying, wounded, conditions, spell slots, focus points and a Rest button
- Play tab actions: your own actions (strikes, feats, class features, prepared tactics) grouped by cost, plus general actions with your skill modifiers, Roll buttons and a search box
- Rollers for skills, saves and initiative, with fortune/misfortune and a roll log
- Level-up wizard that shows what the next level gives you
- Backups: download as JSON, a share link, and a weekly reminder; the browser is asked to keep your data
- Undo and redo (buttons, Ctrl+Z, Ctrl+Shift+Z)
- Only feats you qualify for in the feat picker (toggle)
- Raise shield toggle that adds the shield bonus to AC
- Animal companions from Player Core (Ape to Wolf, including Dromaeosaur) with young/mature/nimble/savage/specialized stats worked out for your level
- Subclass choices (doctrine, racket, bloodline, patron and so on) grant their skills, feats, actions, proficiencies and key attribute automatically
- Weapon group mastery for Fighters, firearms and crossbows for Gunslingers, and a Cleric's favored weapon
- Spell slots from the class tables, divine font, and a focus pool that follows your focus spells
- Shield HP with Shield Block, recovery checks, and conditions such as Prone, Off-Guard and Fatigued applied to your numbers
- Animal companions can be worked out again for a new level or stage
- Hover, tap or tab to any trait or condition tag to see what it means
- Reinforcing runes on shields, with their Hardness and HP caps, including shields that have one built in
- On phones, swipe left or right to change tabs; the tab bar follows and each tab remembers its scroll position
