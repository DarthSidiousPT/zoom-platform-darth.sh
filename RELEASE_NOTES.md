# What's new

This is (hopefully) the last version of the script for 2026, and it brings something I've wanted since the beginning: support for the **Steam Deck**.

According to my _Steam Replay 2026_, 96% of my gaming was on Linux, and of that 96%, 85% was on the Steam Deck, so I think it makes sense for me to have this (and that's without counting the GOG, Epic and ZOOM games that are not tracked).
What this means is that now, when we run the script (in Desktop Mode) to install a ZOOM game, if it detects that it's a Steam Deck, it will automatically add the game to Steam, so that we can comfortably use the device's **Game Mode**.

Either way, I hope that somewhere, there's someone as happy with this feature as I am.

***Merry Christmas*** 🎄

## Script Improvements

### `zoom-platform-darth.sh`

- New options: `--add-to-steam` and `--no-add-to-steam` were added. The first one allows you to add the game to Steam during the install. On _SteamOS_, this is done **automatically** for you (given that the _Steam Deck_ is meant to be used in **Game Mode**), so if you don't want this behavior, use `--no-add-to-steam` to override that.
- On Steam Deck (SteamOS), the `uninstall.sh` script runs without prompts, and removes things automatically (this is to make the experience on the device more streamlined).

### Documentation

- The `README.md` has been simplified, and it's much easier to understand now. Most of the info is now in `USAGE.md` and the remaining was moved to `CONTRIBUTING.md` instead.