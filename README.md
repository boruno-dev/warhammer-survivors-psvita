# Warhammer Survivors for PS Vita

<a href="https://buymeacoffee.com/boruno"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="50"></a>

**Support the project:** the port is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/boruno). Donations are voluntary and for the work on the port; they buy no game files.

An unofficial native PS Vita version of *Warhammer Survivors*, with both universes: Warhammer 40,000 and Age of Sigmar. It is not an emulator: the game was written anew in C for the Vita, by the rules and numbers of the PC version 2.1.6.

![Endgame with Yarrick](pictures/endgame-yarrick.png)

> **You need your own full copy of Warhammer Survivors, for PC or Android.** The game asks for one file from it at the first start and does not go on without it. The free demo's file is refused. This one check covers both universes.

## Download

**[`WarhammerSurvivorsVita.vpk` in the Releases](../../releases/latest)** (version 1.2, 190 MB, tested on a real Vita)

**[Version 1.3, test version](../../releases/tag/v1.3)** (232 MB): much closer to the PC version, but so far tested in an emulator only. It needs about 550 MB free during the installation.

What changed in each version: [CHANGELOG.md](CHANGELOG.md)

## How to install

You need a PS Vita or PS TV with HENkaku or Enso, [VitaShell](https://github.com/TheOfficialFloW/VitaShell), and about 450 MB free on `ux0:` during the installation.

1. **Copy the VPK to the Vita.** Open VitaShell, press SELECT to start USB or FTP, and copy `WarhammerSurvivorsVita.vpk` anywhere on `ux0:`, for example `ux0:downloads/`.
2. **Install it.** In VitaShell go to the file, press Cross and confirm. The VPK can be deleted afterwards.
3. **Find `global-metadata.dat` in your own copy of the game** (about 27 MB):

   | Your copy | Where the file is |
   |---|---|
   | PC | In the folder of the game: `WarhammerSurvivors_Data/il2cpp_data/Metadata/`. On Steam: right-click the game, Manage, Browse local files |
   | Android | Inside the .apk, which opens like a .zip: `assets/bin/Data/Managed/Metadata/` |

4. **Copy that file to `ux0:data/WSURV/`** on the Vita. Create the folder, or start the game once: it makes the folder and shows these instructions.
5. **Start the game.** It checks the file once; later starts only take a quick look. Leave the file where it is.

### If it does not start

| The game says | What to do |
|---|---|
| It needs a file from your own copy | The file is not in `ux0:data/WSURV/`, or has another name. Copy it there and press Cross |
| The file is not from the full version | It is another game's file, or the copy was cut short. Copy it again |
| The file is from the free demo | Use the file of the full version |

Tested with PC 2.1.6 and Android 3.0.1. Other versions should work as well; if yours is refused, please report its version number.

## Controls

| Button | What it does |
|---|---|
| Left stick, D-pad | Move; choose in menus |
| Cross | Confirm |
| Circle | Back |
| L, R | Left and right in menus, previous and next tab |
| START | Pause |
| SELECT + START | Quit |

Weapons fire by themselves. Survive until the time limit of the mission.

## Pictures

### Menus
| Warhammer 40,000 | Age of Sigmar |
|---|---|
| ![Main menu, 40,000](pictures/menu-main.png) | ![Main menu, Age of Sigmar](pictures/menu-main-sigmar.png) |
| ![Heroes of 40,000](pictures/menu-heroes-40k.png) | ![Heroes of Age of Sigmar](pictures/menu-heroes-sigmar.png) |
| ![Missions of 40,000](pictures/menu-missions.png) | ![Missions of Age of Sigmar](pictures/menu-missions-sigmar.png) |
| ![Enhancements, 40,000](pictures/menu-enhancements.png) | ![Enhancements, Age of Sigmar](pictures/menu-enhancements-sigmar.png) |
| ![Bestiarium, 40,000](pictures/menu-bestiarium.png) | ![Bestiarium, Age of Sigmar](pictures/menu-bestiarium-sigmar.png) |
| ![Choice of the universe](pictures/menu-universe.png) | ![Bit Box, Age of Sigmar](pictures/menu-bitbox.png) |

### The first minutes
| Warhammer 40,000 | Age of Sigmar |
|---|---|
| ![Imperial Bastion](pictures/start-imperial-bastion.png) | ![The Great Parch](pictures/start-great-parch.png) |
| ![Level up, 40,000](pictures/levelup.png) | ![Level up, Age of Sigmar](pictures/levelup-sigmar.png) |
| ![Emperor's Tarot](pictures/tarot.png) | ![Celestial Arcana](pictures/arcana-sigmar.png) |

![Ork Stronghold](pictures/start-ork-stronghold.png)

### Endgame
| Warhammer 40,000 | Age of Sigmar |
|---|---|
| ![Celestine](pictures/endgame-celestine.png) | ![Gotrek Gurnisson](pictures/endgame-gotrek.png) |
| ![Marneus Calgar](pictures/endgame-calgar.png) | ![Neave Blacktalon](pictures/endgame-neave.png) |
| ![Yarrick](pictures/endgame-yarrick.png) | ![Celestant Prime](pictures/endgame-celestant-prime.png) |

The pictures were taken in the emulator Vita3K, not on a Vita. The menus use a save with everything unlocked, and the endgame scenes were set up in a test mode: level 70, six evolved weapons, two rescued heroes.

## Good to know

- Progress is saved in `ux0:data/WSURV/save.txt`. Keep a copy of it before you delete anything there.
- Version 1.2, tested on a real Vita: about 60 frames a second in the measured parts. The menus are there after about 2 seconds and everything is loaded after about 15.

## Rights

Unofficial, made by a fan, not connected with or approved by the makers of the game. Warhammer and its characters, art and music belong to Games Workshop, Auroch Digital, Poncle and the others named in the game's credits.
