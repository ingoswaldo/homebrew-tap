# ingoswaldo/homebrew-tap

Homebrew packages by [@ingoswaldo](https://github.com/ingoswaldo).

| Package | Kind | Platform | What it is |
|---|---|---|---|
| [`dailies`](Casks/dailies.rb) | cask | macOS 14+ (Apple Silicon and Intel) | [Dailies](https://github.com/ingoswaldo/dailies): a running full-stack environment for every coding-agent session |
| [`dailies`](Formula/dailies.rb) | formula | Linux (x86_64 and arm64) | The same app for Linux, built from source with Homebrew's GTK 4 |

## Install

macOS:

```bash
brew install --cask ingoswaldo/tap/dailies
```

Linux:

```bash
brew install ingoswaldo/tap/dailies
```

Or tap once and use the short names:

```bash
brew tap ingoswaldo/tap
brew install --cask dailies   # macOS
brew install dailies          # Linux
```

Both install the app and the `dailies` command line. `brew upgrade` picks up new releases.

### macOS: signed, not notarized

Dailies is signed with its own certificate, but Apple hasn't notarized it ([why](https://github.com/ingoswaldo/dailies/blob/main/docs/adr/0018-free-releases-without-the-apple-developer-program.md)). The cask removes the quarantine flag after it checks the download's SHA-256, so the app opens without a Gatekeeper prompt.

### Linux: the application menu

The formula installs Dailies' `.desktop` entry and icon in Homebrew's `share` folder. To see Dailies in your desktop's application menu, add this to `~/.profile` and log in again:

```bash
export XDG_DATA_DIRS="$(brew --prefix)/share:${XDG_DATA_DIRS:-/usr/local/share:/usr/share}"
```

Or start it from a terminal with `dailies-linux`.

## Uninstall

```bash
brew uninstall --cask dailies          # macOS: quits and removes the app
brew uninstall --zap --cask dailies    # also turns off clean URLs and removes Dailies' preferences
brew uninstall dailies                 # Linux
```

Uninstalling never touches `~/.dailies`, where your sessions' worktrees, databases and settings live. Delete that folder yourself if you want them gone.

## How this tap is updated

Don't edit `Casks/` or `Formula/` by hand. Each Dailies release pushes them from the templates in the [dailies repository](https://github.com/ingoswaldo/dailies/tree/main/packaging/homebrew), and the next release overwrites any change made here. Report problems with a package in [dailies' issues](https://github.com/ingoswaldo/dailies/issues).
