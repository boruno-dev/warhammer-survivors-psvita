# Warhammer Survivors for PS Vita

<a href="https://buymeacoffee.com/boruno"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy me a coffee" height="50"></a>

**Support the project:** the port is free. If you enjoy it, you can [buy me a coffee](https://buymeacoffee.com/boruno). Donations are voluntary and for the work on the port; they buy no game files.

An unofficial native PS Vita version of *Warhammer Survivors*, with both universes: Warhammer 40,000 and Age of Sigmar. It is not an emulator: the game was written anew in C for the Vita, by the rules and numbers of the PC version 2.1.6.

![Endgame with Yarrick](pictures/endgame-yarrick.png)

> **You need your own full copy of Warhammer Survivors, for PC or Android.** The game asks for one file from it at the first start and does not go on without it. The free demo's file is refused.

## Download

**[`WarhammerSurvivorsVita.vpk` in the Releases](../../releases/latest)** (190 MB)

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
| | |
|---|---|
| ![Main menu](pictures/menu-main.png) | ![Choice of the universe](pictures/menu-universe.png) |
| ![Heroes of Warhammer 40,000](pictures/menu-heroes-40k.png) | ![Heroes of Age of Sigmar](pictures/menu-heroes-sigmar.png) |
| ![Missions](pictures/menu-missions.png) | ![Enhancements](pictures/menu-enhancements.png) |
| ![Bestiarium](pictures/menu-bestiarium.png) | ![Bit Box](pictures/menu-bitbox.png) |

### The first minutes
| | |
|---|---|
| ![Imperial Bastion](pictures/start-imperial-bastion.png) | ![Ork Stronghold](pictures/start-ork-stronghold.png) |
| ![The Great Parch](pictures/start-great-parch.png) | ![Level up](pictures/levelup.png) |

### Endgame
| | |
|---|---|
| ![Celestine](pictures/endgame-celestine.png) | ![Marneus Calgar](pictures/endgame-calgar.png) |
| ![Gotrek Gurnisson](pictures/endgame-gotrek.png) | ![Neave Blacktalon](pictures/endgame-neave.png) |
| ![Celestant Prime](pictures/endgame-celestant-prime.png) | ![Emperor's Tarot](pictures/tarot.png) |

The pictures were taken in the emulator Vita3K, not on a Vita. The menus use a save with everything unlocked, and the endgame scenes were set up in a test mode: level 70, six evolved weapons, two rescued heroes.

## Good to know

- Progress is saved in `ux0:data/WSURV/save.txt`. Keep a copy of it before you delete anything there.
- This build passed its tests in Vita3K. Its frame rate on a real Vita has not been measured yet.

## Rights

Unofficial, made by a fan, not connected with or approved by the makers of the game. Warhammer and its characters, art and music belong to Games Workshop, Auroch Digital, Poncle and the others named in the game's credits.
