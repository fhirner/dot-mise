# dootfiles

Personal macOS machine config (`fh-mac`) managed with [`mise`](https://mise.jdx.dev) (`bootstrap` + `dotfiles`).

## Layout

```text
config.toml              # global settings + login shell
conf.d/
  10-tools.toml          # mise-managed runtimes & CLIs ([tools])
  20-packages.toml       # Homebrew taps, formulae, casks & App Store apps ([bootstrap.packages])
  30-dotfiles.toml       # symlinked dotfiles ([dotfiles])
  40-macos.toml          # macOS defaults & Touch ID sudo ([bootstrap.settings.macos], [bootstrap.files])
  50-services.toml       # yabai & skhd LaunchAgents ([bootstrap.macos.launchd.agents])
dotfiles/                # symlink sources mirroring $HOME
```

## Activate on this machine

Once you've reviewed the files, make this repo your global mise config directory (`~/.config/mise`):

```sh
# Back up the existing ~/.config/mise and point it at this repo
mv ~/.config/mise ~/.config/mise.bak
ln -s ~/dootfiles ~/.config/mise

# Inspect without changing anything
mise bootstrap plan
mise bootstrap status
mise dot diff
```

Then apply parts individually or all at once:

```sh
mise install                             # install [tools]
mise dot apply                           # symlink dotfiles (backs up/replaces existing)
mise bootstrap macos defaults apply      # apply macOS defaults
mise bootstrap packages status           # check brew / cask / mas drift
mise bootstrap --dry-run                 # preview full bootstrap
mise bootstrap                           # apply everything
```

### Before applying `50-services.toml`

This machine already has `com.asmvik.yabai.plist` and `homebrew.mxcl.skhd.plist` loaded in `~/Library/LaunchAgents`. Unload them before letting mise manage `dev.mise.yabai` / `dev.mise.skhd` so you don't run duplicates:

```fish
launchctl bootout gui/(id -u) ~/Library/LaunchAgents/com.asmvik.yabai.plist
launchctl bootout gui/(id -u) ~/Library/LaunchAgents/homebrew.mxcl.skhd.plist
mise bootstrap macos launchd-agents apply
```

## Fresh Mac

```sh
# 1. Install Homebrew and mise, then sign into the App Store (for mas apps)
# 2. Clone this repo as ~/.config/mise and converge everything:
mise bootstrap --adopt <OWNER>/dootfiles
```

> Note: `mas` installs require `mas` on `PATH` and an App Store login. On a brand-new Mac, run `mise bootstrap` once to install `brew:mas`, then sign in to the App Store and run `mise bootstrap` again if needed.

## Updating

Tools in [conf.d/10-tools.toml](conf.d/10-tools.toml) are pinned to exact versions (`pin = true` in `config.toml`) and tracked by [.renovaterc.json5](.renovaterc.json5) as a single grouped `mise tools` PR (with a 3-day `minimumReleaseAge`).

```sh
mise up --bump                          # bump tools locally (keeps exact pins)
mise lock -g                            # optional: refresh mise.lock checksums & URLs
mise bootstrap packages upgrade         # upgrade brew, brew-cask & mas packages
```

## Intentionally excluded

- Secrets & credentials (`.ssh/{known_hosts,agent,keys}`, `.gnupg/`, `.aws/`, `.kube/`, `.config/{op,1Password,sops,hcloud,rclone,gh}`, `.claude.json`)
- App caches/state (`.config/herdr-app/{data,telemetry,window.json,...}`, `.config/cmux/cmux.json`, `.config/raycast`)
- Custom local binary agent (`de.edensky.edid-agent.plist` → `~/.local/bin/edid-agent`)
- Stale configs (old `.zshrc`, 2020–2023 leftovers)
