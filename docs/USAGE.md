# Usage details

The install command and the options are in the [README](../README.md#usage).

For some commands on this page you need the script saved on your computer. This command downloads it:
```
curl -L -o zoom-platform-darth.sh https://darthsidiouspt.github.io/zoom-platform-darth.sh/i
```

## Games split into several files

Some big games (such as Necro Vision) come as one `.exe` plus `-1.bin`, `-2.bin`, ... files. Normally you'd download all of them into the same folder, keep their names, and choose the `.exe`. Before installing, the script checks that every part is there and complete. If your browser renamed one (`-1 (1).bin`), it tells you which file to rename. A part that's missing entirely, or that looks cut short, is a warning you can choose to continue past - for a missing part, Setup's own installer will ask you to browse to wherever it actually is (another folder, disc or drive) once it reaches that part, so the parts don't all have to sit together if you'd rather feed them in one at a time.

## GE-Proton by default

New installs run on the latest GE-Proton instead of umu's default Proton. The script downloads it once while installing (checked against a checksum), and after that the game starts offline. A game keeps the Proton it was installed with, and the script never changes it later. To choose a version yourself, use `--ge-proton GE-Proton11-7`, or `--umu-proton` for UMU-Proton. A game's fix file can also name the version it was tested on. If the GE-Proton folder gets deleted, the game doesn't start, and a notification gives the command to download it again: `sh zoom-platform-darth.sh --restore-proton ~/Games/MyGame`. If GE-Proton can't be downloaded, what happens next depends on how you started the script. If you gave it an installer, a folder or `--ge-proton`, the install stops. If you didn't, it asks whether you want to use UMU-Proton instead. On SteamOS the install always stops.

## Adding games to Steam

On SteamOS the script adds the game to your Steam library, and `uninstall.sh` takes it out again. On other systems, use `--add-to-steam`. `--no-add-to-steam` leaves Steam alone, even on SteamOS. A game with several launchers gets an entry for each.

If Steam is running when you uninstall, it gets closed and reopened to remove the entry. If a game is running, that waits until you close the game. Steam gives added games a gamepad layout, so older games may need you to switch to a keyboard and mouse layout. The Steam Flatpak isn't supported.

SteamOS also asks you less. The desktop shortcut box in Setup starts unticked, and `uninstall.sh` removes the game without asking, along with its GE-Proton version if no other game uses it. Saves stored in the install folder are deleted too, so only run it when you mean it.

## Finding a game's ID

Fix files are named after the game's ID. To see an installer's ID without installing the game, use `-g` (or `--guid`):
```
sh zoom-platform-darth.sh --guid "Game-English-Setup-1.33.7.exe"
```
[game-fixes/README.md](../game-fixes/README.md) shows how to write a fix file.

## Freeing disk space

Each specific GE-Proton version takes a lot of disk space. When you uninstall a game and no other game uses its GE-Proton version, you get a second question, asking whether to remove that too. The version is kept unless you say yes. On SteamOS you won't be asked, and
the version is removed along with the game. A version can still get
left behind, for example when a fix file moved a game to a newer one and you reinstalled it. To clear those:
```
sh zoom-platform-darth.sh --remove-unused-proton
```
It lists what it found and asks before removing anything, except on SteamOS. In a script or a cron job, add `--yes` (or `-y`) and it removes
them without asking:
```
sh zoom-platform-darth.sh --remove-unused-proton --yes
```
Only versions this script downloaded are removed. Ones you installed yourself with ProtonUp-Qt or Steam are never touched,
and neither are versions downloaded by older releases of this script (delete those by hand from
`~/.local/share/Steam/compatibilitytools.d/`). If you installed with the curl one-liner, add the option after `sh -s --`:
```
curl -L darthsidiouspt.github.io/zoom-platform-darth.sh/i | sh -s -- --remove-unused-proton
```
It asks on the terminal, so piped input can't answer it. Add `--yes` if there is no terminal.

Each game's `uninstall.sh` sits in its install folder. Outside SteamOS, run with no options, it asks two things: whether to remove the game,
and then, only when no other game uses its GE-Proton version, whether to remove that version too. The second question
defaults to keeping it:
```
No other game uses GE-Proton<version>, and this script downloaded it.
Remove the remaining GE-Proton<version> (<size> MB)? [y/N]
```
Two options skip the questions:

| Command | Asks about the game | Asks about the version | Result |
| --- | --- | --- | --- |
| `sh ~/Games/MyGame/uninstall.sh` | yes | yes | what you answer |
| `sh ~/Games/MyGame/uninstall.sh -y` | no | no | game removed, version kept |
| `sh ~/Games/MyGame/uninstall.sh -y --remove-unused-proton` | no | no | game and version removed |
| `sh ~/Games/MyGame/uninstall.sh --remove-unused-proton` | yes | no | game removed if you say yes, and the version with it |

`-y` is short for `--yes`, and `-h` lists the options. An option it doesn't know stops it before anything is removed.

`--remove-unused-proton` follows the same rules as the question. If another game still uses the version, or this script
didn't download it, it does nothing for the version, the game is still uninstalled, and the result says the version was
kept. If the game runs on UMU-Proton, there's no GE-Proton version to remove, and you'll see
`No GE-Proton version to remove for this game.` If you used `-y` and want the
version gone later, the main script's `--remove-unused-proton` above cleans it up.

## Running an older version

If the newest version gives you trouble, you can run an older version. Every release has its own download link with the release tag. Tags look like `v1.5.4-darth`, and the [releases page](https://github.com/DarthSidiousPT/zoom-platform-darth.sh/releases) lists all:
```
curl -L https://github.com/DarthSidiousPT/zoom-platform-darth.sh/releases/download/v1.5.4-darth/zoom-platform-darth.sh | sh
```
Options go after `sh -s --`, the same as with the normal link:
```
curl -L https://github.com/DarthSidiousPT/zoom-platform-darth.sh/releases/download/v1.5.4-darth/zoom-platform-darth.sh | sh -s -- -i "Game-English-Setup-1.33.7.exe" -d ~/Games/MyGame
```
**This only works for releases**, not for single commits!
