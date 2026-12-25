# dot-mise

Personal macOS config (`fh-mac`) managed with [`mise`](https://mise.jdx.dev) (`bootstrap` + `dotfiles`).

## Layout

```text
config.toml              # global settings + login shell
conf.d/
  10-tools.toml          # pinned runtimes & CLIs ([tools])
  20-packages.toml       # Homebrew taps, formulae, casks & App Store apps ([bootstrap.packages])
  30-dotfiles.toml       # symlinked dotfiles + post-dotfiles hooks (Fisher, VSCodium extensions)
  40-macos.toml          # macOS defaults & Touch ID sudo
  50-services.toml       # yabai & skhd LaunchAgents
dotfiles/                # symlink sources mirroring $HOME
```

## Usage

```sh
mise bootstrap status    # check current state
mise bootstrap plan      # preview resource changes
mise dot diff            # preview dotfile changes
mise bootstrap           # apply everything
mise dot apply           # apply dotfiles + hooks only
mise install             # install [tools] only
```

> If `com.asmvik.yabai.plist` or `homebrew.mxcl.skhd.plist` are already loaded in `~/Library/LaunchAgents`, boot them out before applying `50-services.toml`:
> ```fish
> launchctl bootout gui/(id -u) ~/Library/LaunchAgents/com.asmvik.yabai.plist
> launchctl bootout gui/(id -u) ~/Library/LaunchAgents/homebrew.mxcl.skhd.plist
> mise bootstrap macos launchd-agents apply
> ```

## Fresh Mac

1. Install Homebrew and `mise`, then sign into the App Store (for `mas` apps).
2. Bootstrap:

```sh
mise bootstrap --adopt fhirner/dot-mise
```

If `mas` wasn't installed yet, sign into the App Store and re-run `mise bootstrap`.

## Updating

Tools in [conf.d/10-tools.toml](conf.d/10-tools.toml) are pinned (`pin = true`) and grouped by [.renovaterc.json5](.renovaterc.json5) into a single PR with a 3-day `minimumReleaseAge`.

```sh
mise up --bump                     # bump pinned tools locally
mise lock -g                       # refresh mise.lock checksums
mise bootstrap packages upgrade    # upgrade brew, cask & mas packages
```
