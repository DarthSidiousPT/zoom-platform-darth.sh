# Project conventions and tips

1. Use [ShellCheck](https://www.shellcheck.net/): run `shellcheck src.sh build.sh dist.sh` before you commit.
2. Run `./dist.sh` once to download `innoextract` (from [our fork](https://github.com/DarthSidiousPT/innoextract), as the vanilla one won't work). After that, work on `src.sh` and run it directly, with no rebuilding.
3. Indent with 4 spaces.
4. Variables:
    - Global: `ALL_CAPS` - mostly static values used everywhere
    - Local: `_underscore_prefix_and_lowercase` - only be used within a scope
5. Always use `printf` instead of `echo`.
6. Keep comments to a minimum. Add one only when it stops a bug from coming back, in one line that says why.
7. Everything must be as POSIX compliant as you can get it. It's okay to deviate from this within reason.
8. Stick to using tools commonly installed by default on most distros, use fallbacks where appropriate.
9. Final script must be functional when piped into `sh` (e.g. `cat zoom-platform-darth.sh | sh`). An example of something you can't do is using `"$0"` to get the script name.

## Building

| Script       | Example                                             | -                                                                                                                  |
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **build.sh** | `./build.sh "src.sh" "innoextract-upx" > output.sh` | Takes an input `src.sh`, embeds an innoextract binary, sets the version, prepends licences then prints the output. |
| **dist.sh**  |                                                     | Downloads innoextract (and copies it to `./innoextract`, which is what `src.sh` reads when run directly) then creates a `zoom-platform-darth.sh` file using `build.sh` |

## Website

The fork's own site is a static `index.html` in [site](site), deployed to GitHub Pages by
`.github/workflows/darth-build.yml` on every push to `main`. It always serves the latest
*release* asset, never an unreleased `main` build.
