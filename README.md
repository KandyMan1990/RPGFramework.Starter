# RPGFramework.Starter

Where a game on the RPG Framework begins: one package depending on every module of the framework and the packages they
use, and a sample that is a game's composition root, ready to change.

Requires Unity 6000.7 or newer, RPGFramework.Core, Field, Menu, Battle and the module router, with their shared types,
RPGFramework.Audio, RPGFramework.DI, RPGFramework.Hashing, RPGFramework.Localisation, the Input System and
Unity.Mathematics, each listed under *Installation*. The debug room is installed separately.

---

## Installation

Add these lines to the `dependencies` in your project's `Packages/manifest.json`: the Starter's own line, and one for
every framework package it uses. Unity's Package Manager fetches a git package's dependencies only from a registry,
never from their repositories, so every one must be listed. Each line is at its release, except Battle and the Starter.
They have no release yet and follow their `main` branch, which moves only when the framework is released. To update
them, take every line again from this README on `main`. The Input System, Unity.Mathematics, Burst and Cinemachine come
with Unity and need no line.

```json
"com.rpgframework.audio": "https://github.com/KandyMan1990/RPGFramework.Audio.git#v8.2.0",
"com.rpgframework.battle": "https://github.com/KandyMan1990/RPGFramework.Battle.git",
"com.rpgframework.battle.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.Battle.SharedTypes.git#v0.3.1",
"com.rpgframework.core": "https://github.com/KandyMan1990/RPGFramework.Core.git#v0.12.0",
"com.rpgframework.core.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.Core.SharedTypes.git#v0.4.0",
"com.rpgframework.debugroom.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.DebugRoom.SharedTypes.git#v0.2.1",
"com.rpgframework.di": "https://github.com/KandyMan1990/RPGFramework.DI.git#v7.1.0",
"com.rpgframework.field": "https://github.com/KandyMan1990/RPGFramework.Field.git#v0.7.0",
"com.rpgframework.field.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.Field.SharedTypes.git#v0.4.1",
"com.rpgframework.hashing": "https://github.com/KandyMan1990/RPGFramework.Hashing.git#v3.0.0",
"com.rpgframework.localisation": "https://github.com/KandyMan1990/RPGFramework.Localisation.git#v4.2.1",
"com.rpgframework.menu": "https://github.com/KandyMan1990/RPGFramework.Menu.git#v0.9.0",
"com.rpgframework.menu.sharedtypes": "https://github.com/KandyMan1990/RPGFramework.Menu.SharedTypes.git#v0.7.0",
"com.rpgframework.modulerouter": "https://github.com/KandyMan1990/RPGFramework.ModuleRouter.git#v0.4.0",
"com.rpgframework.starter": "https://github.com/KandyMan1990/RPGFramework.Starter.git"
```

The debug room is one more line, RPGFramework.DebugRoom's own, from its README: everything else it needs is above.

---

## Getting started

Import the **Starter** sample from the Package Manager and read its `README` first: like a new project from a template,
it needs a few steps of setup before Play — the Menu Sample and the 2D Field Sample imported, the menu's text installed,
the game's data exported, the Starter's input actions made the project's, and the scenes listed in the build. Then
`Entry Point` plays a splash screen and the title, and New Game begins in the sample field.

The sample is the game's side of the framework:

- **an entry point scene**, which builds the framework from the game's global installer and enters the first module;
- **a global installer** binding what the framework asks the game for — the localisation service, the music and SFX
  players, the transitions, the dialogue window, the variable map — and the stores the modules share;
- **a module database**, giving each module's id its interface and its scene's name;
- **a character database**: the party's three, each with their name's key and their class;
- **an item database and its effects' code**, what using a Potion, a Tent or the Horn does, bound by the installer;
- **a status database**: poison, blindness, silence, petrification, zombie and berserk, each with an icon. An Antidote cures
  Poison, which costs 1 HP every half second walked: set its Every to 0 for a game where it costs nothing on the map;
- **a spell database and each member's spells**, learned and paid for in MP, by a provider the installer binds;
- **an equipment database and what each piece gives**: a weapon, armour and an accessory a member, their `Attack`
  and `Defence` worked out from their level and what they wear by a provider the installer binds;
- **a shop database and the code that sells spells**: a general store, an armoury and a magic shop, whose spells one
  member at a time learns;
- **a codex database**, a Journal, a Bestiary and Tutorials: Arrival; the Slime, the Wolf and the Bandit, which a battle
  marks met and beaten; and the Basics, with a link to each of Moving Around and Shops, known once a script sets their
  states;
- **a module router** deriving from `DefaultModuleRouter`;
- **a variable map with every required variable**, the player's settings among them, `RareWares`, for which the general
  store shows its Tent, `CodexJournal`, `CodexBestiary` and `CodexTutorials`, the codex's states — and thirteen Session variables the
  framework's 2D test project's use cases store into, `UseCaseBattleResult`, `UseCaseCountdownLeft`, `UseCaseAnswer`,
  `UseCaseMusicPlaying`, `UseCaseStandX`, `UseCaseStandY`, `UseCaseStandZ`, `UseCaseStandDirection`, `UseCaseInRange`,
  `UseCasePartySlot`, `UseCaseCharacterJoined`, `UseCaseItemCount` and `UseCaseCodexState`, which a game can delete; its
  `GameOverField` names `GameOver`, that project's game-over field, so set it to your own — **and input actions**: a
  `Player` map for the field and battle, and the `UI` map the menus and UI Toolkit read; with the debug room's define, 0
  held in a field opens the room, being bound to all five of the room's combination actions;
- **a splash screen module of its own**, showing how a game adds a module: an id, an interface, a module, the component
  binding it in its scene, and a route.

**For a game on a computer**, in Edit > Project Settings > Player > Resolution and Presentation: Fullscreen Mode at Fullscreen
Window and Default Is Native Resolution on, so a first launch fills the screen at the display's own size; Allow Fullscreen
Switch on, for Alt+Enter; Resizable Window on, as the menus, the messages and the fields fit a window of any shape; and
Run In Background on, so the game plays on while the player is in another window, a field pausing itself wherever the
player could have. Settings then offers the player full screen, a resolution and a frame rate, and Unity remembers the
window.

It plays no sounds: the music and SFX providers are empty and every sound in its System Sound Config is none, until a
game gives them sounds.
