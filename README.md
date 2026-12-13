# RPGFramework.Starter

Where a game on the RPG Framework begins: one package that installs the framework's modules and the packages they use,
and a sample that is a game's composition root, ready to change.

Requires Unity 6000.7 or newer. Installing it installs RPGFramework.Core, Field, Menu, Battle and the module router,
with their shared types, RPGFramework.Audio, RPGFramework.DI, RPGFramework.Localisation, the Input System and
Unity.Mathematics. The debug room is installed separately.

---

## Getting started

Import the **Starter** sample from the Package Manager and read its `README` first: like a new project from a template,
it needs a few steps of setup before Play — the Menu Sample and the 2D Field Sample imported, the menu's text installed,
the field exported, the Starter's input actions made the project's, and the scenes listed in the build. Then
`Entry Point` plays a splash screen and the title, and New Game begins in the sample field.

The sample is the game's side of the framework:

- **an entry point scene**, which builds the framework from the game's global installer and enters the first module;
- **a global installer** binding what the framework asks the game for — the localisation service, the music and SFX
  players, the transitions, the dialogue window, the variable map — and the stores the modules share;
- **module and scene databases**, naming each module's interface and scene;
- **an item database and its effects' code**, what using a Potion, a Tent or the Horn does, bound by the installer;
- **a spell database and each member's spells**, learned and paid for in MP, by a provider the installer binds;
- **an equipment database and what each piece gives**: a weapon, armour and an accessory a member, their `Attack`
  and `Defence` worked out from their level and what they wear by a provider the installer binds;
- **a shop database and the code that sells spells**: a general store, an armoury and a magic shop, whose spells one
  member at a time learns;
- **a module router** deriving from `DefaultModuleRouter`;
- **a variable map with every required variable**, the player's settings among them, `RareWares`, for which the general
  store shows its Tent — and nine Session variables the
  framework's 2D test project's use cases store into, `UseCaseBattleResult`, `UseCaseCountdownLeft`, `UseCaseAnswer`,
  `UseCaseMusicPlaying`, `UseCaseStandX`, `UseCaseStandY`, `UseCaseStandZ`, `UseCaseStandDirection` and
  `UseCaseInRange`, which a game can delete; its `GameOverField` names `GameOver`, that project's game-over field, so set it to your own — **and input
  actions**: a `Player` map for the field and battle, and the `UI` map the menus and UI Toolkit
  read; with the debug room's define, Backspace held in a field opens the room, being bound to all five of the room's
  combination actions;
- **a splash screen module of its own**, showing how a game adds a module: an id, an interface, a module, the component
  binding it in its scene, and a route.

It plays no sounds: the music and SFX providers are empty and every sound in its System Sound Config is none, until a
game gives them sounds.
