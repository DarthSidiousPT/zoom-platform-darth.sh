# [zoom-platform-darth.sh](https://darthsidiouspt.github.io/zoom-platform-darth.sh/)

A tool to streamline installation, updating, and playing Windows games from [ZOOM Platform](https://www.zoom-platform.com/) on Linux using [umu](https://github.com/Open-Wine-Components/umu-launcher) and [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom).

```
curl -L darthsidiouspt.github.io/zoom-platform-darth.sh/i | sh
```

> **This is [DarthSidiousPT](https://github.com/DarthSidiousPT)'s fork of
> [ZOOM-Platform/zoom-platform.sh](https://github.com/ZOOM-Platform/zoom-platform.sh)**, with fixes that haven't landed
> upstream yet. It is not endorsed by, affiliated with, or supported by ZOOM Platform.

## What's different from the official script

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Feature | This version | Official script |
| --- | --- | --- | --- |
| <img src="https://api.iconify.design/simple-icons/steamdeck.svg?color=%232f81f7&height=28" height="28" alt=""> | Steam Deck and SteamOS | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> [Adds games to Steam](docs/USAGE.md#adding-games-to-steam) | <img src="https://api.iconify.design/ph/x-circle-fill.svg?color=%23cf222e&height=20" height="20" align="absmiddle" alt="Fails"> You add them by hand |
| <img src="https://api.iconify.design/ph/package-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Newer game installers (Inno Setup 6.3+) | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Supported | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> Only in its `/latest` build |
| <img src="https://api.iconify.design/ph/terminal-window-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Running the script on Ubuntu, Debian, Mint | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Works | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> Only in its `/latest` build |
| <img src="https://api.iconify.design/ph/stack-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Game + DLC in the same folder | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Separate shortcuts | <img src="https://api.iconify.design/ph/x-circle-fill.svg?color=%23cf222e&height=20" height="20" align="absmiddle" alt="Fails"> Puts the game in the menu twice |
| <img src="https://api.iconify.design/ph/share-fat-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Menu and Desktop shortcuts | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Always created | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> Only reliable in its `/latest` build |
| <img src="https://api.iconify.design/ph/folder-plus-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Installing into a new folder | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Works | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> Sometimes refuses it |
| <img src="https://api.iconify.design/ph/files-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Game split into several .bin files | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> Checks the parts | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> Leaves it to Setup |
| <img src="https://api.iconify.design/ph/wrench-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Games whose own launcher fails | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> [Fixes for some games](game-fixes/GAMES.md) | <img src="https://api.iconify.design/ph/x-circle-fill.svg?color=%23cf222e&height=20" height="20" align="absmiddle" alt="Fails"> No fixes |
| <img src="https://api.iconify.design/ph/gear-six-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Games that need a different Proton | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> [Latest GE-Proton](docs/USAGE.md#ge-proton-by-default) | <img src="https://api.iconify.design/ph/warning-circle-fill.svg?color=%23d4a72c&height=20" height="20" align="absmiddle" alt="Partial"> umu's default Proton |
| <img src="https://api.iconify.design/ph/file-magnifying-glass-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Older installers with no game ID | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> [Looks them up](game-fixes/README.md#games-with-no-zoom-game-id) | <img src="https://api.iconify.design/ph/x-circle-fill.svg?color=%23cf222e&height=20" height="20" align="absmiddle" alt="Fails"> Refuses them |
| <img src="https://api.iconify.design/ph/trash-duotone.svg?color=%232f81f7&height=28" height="28" alt=""> | Clean uninstall | <img src="https://api.iconify.design/ph/check-circle-fill.svg?color=%232da44e&height=20" height="20" align="absmiddle" alt="Works"> [Shows what it removes](docs/USAGE.md#freeing-disk-space) | <img src="https://api.iconify.design/ph/x-circle-fill.svg?color=%23cf222e&height=20" height="20" align="absmiddle" alt="Fails"> Leaves files behind |

<sub>Official script = the [v1.0.1 release](https://github.com/ZOOM-Platform/zoom-platform.sh/releases/tag/v1.0.1) that `curl zoom-platform.sh` serves, checked December 2026 together with its unreleased `/latest` build (`git-55d0ebe`).</sub>

## Usage

To install a game, run this and you'll be asked to pick the game's installer, then the folder to install it in:
```
curl -L darthsidiouspt.github.io/zoom-platform-darth.sh/i | sh
```

To write them in the command instead (you'll need to if no window opens), use this one and change the two names:
```
curl -L darthsidiouspt.github.io/zoom-platform-darth.sh/i | sh -s -- -i "Game-English-Setup-1.33.7.exe" -d ~/Games/MyGame
```

The options below go after `sh -s --` too:

| Option | What it does |
| --- | --- |
| `-i FILE`, `--installer FILE` | The game's ZOOM installer (`.exe`). |
| `-d FOLDER`, `--dest FOLDER`, `-o FOLDER`, `--output FOLDER` | The folder to install into, empty or new. To update a game or add a DLC, give the folder you installed the game in. The script doesn't search for it. |
| `-g FILE`, `--guid FILE` | Shows the game's ID, without installing the game. |
| `--ge-proton VERSION` | Uses a GE-Proton version of your choice, like `GE-Proton11-7`, instead of the latest one. |
| `--umu-proton` | Uses UMU-Proton instead of GE-Proton. |
| `--restore-proton FOLDER` | If you deleted the GE-Proton version of the game in FOLDER, this downloads it again. |
| `--remove-unused-proton` | Deletes the GE-Proton versions none of your games use. It asks you first, and doesn't touch the ones you installed yourself. |
| `-y`, `--yes` | Add it to `--remove-unused-proton` if you don't want to be asked, for example in a script. |
| `--add-to-steam` | Adds the game to Steam. On SteamOS you don't need it. |
| `--no-add-to-steam` | Keeps the game out of Steam, even on SteamOS. |
| `-v`, `--version` | Shows the script's version. |
| `-h`, `--help` | Shows the help. |

**Updating or adding a DLC?** Pick the folder your game is already in. The script won't warn you if you pick an empty or
new one, and you'll end up with a second copy of the game, or with a DLC sitting on its own without it.

## More

- [Games split into several files](docs/USAGE.md#games-split-into-several-files)
- [GE-Proton by default](docs/USAGE.md#ge-proton-by-default)
- [Adding games to Steam](docs/USAGE.md#adding-games-to-steam)
- [Finding a game's ID](docs/USAGE.md#finding-a-games-id)
- [Uninstalling and freeing disk space](docs/USAGE.md#freeing-disk-space)
- [Running an older version](docs/USAGE.md#running-an-older-version)

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md)

## Licence

[BSD-3](LICENSE)

<sub>Steam, Steam Deck, SteamOS and their logos are trademarks of Valve Corporation. This project is not affiliated with Valve.</sub>

## AI usage

AI is used to debug, explain and write most of the code in this fork, but it's guided manually. It isn't vibe coded (the
GitHub [site page](https://darthsidiouspt.github.io/zoom-platform-darth.sh/) is the exception, since that one was): every change is reviewed and tested before it gets committed.
