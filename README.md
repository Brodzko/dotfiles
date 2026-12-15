# Dotfiles

Personal macOS dotfiles managed with [GNU Stow](https://www.gnu.org/software/stow/).

## Prerequisites

- macOS
- [Homebrew](https://brew.sh/)
- Git

## Quick Start

1. Clone this repository:
   ```bash
   git clone https://github.com/Brodzko/dotfiles.git ~/.dotfiles
   cd ~/.dotfiles
   ```

2. Run the installation script:
   ```bash
   ./bootstrap/install.sh
   ```

3. (Optional) Apply macOS system defaults:
   ```bash
   ./bootstrap/macos.sh
   ```

4. Set up secrets:
   ```bash
   cp ~/zsh/.zsh_secrets.example.zsh ~/zsh/.zsh_secrets.zsh
   # Edit the file and add your secrets
   ```

5. Restart your terminal or source the configuration:
   ```bash
   source ~/.zshenv && source ~/zsh/.zshrc
   ```

## What's Included

### Shell
- **zsh** - Shell configuration with zinit plugin manager
  - Plugins: syntax-highlighting, autosuggestions, fzf-tab, and more
  - Custom Git, GitLab, and Jira integrations
  - Tab title updates with directory and git branch
- **starship** - Fast, customizable prompt

### Terminal
- **tmux** - Terminal multiplexer configuration
- **htop** - Process monitor configuration

### Development Tools
- **git** - Git configuration with delta for better diffs
- **nvim** - Neovim configuration
- **bat** - Cat clone with syntax highlighting
- **vscode** - `settings.json`, `keybindings.json` and snippets (extensions live in the `Brewfile`)

### System
- **ssh** - SSH configuration template (copy from `.ssh/config.example`)

### Package Management
- **Brewfile** - All Homebrew packages (formulas and casks)

## Structure

```
.dotfiles/
├── bootstrap/          # Installation and setup scripts
│   ├── install.sh     # Main installation script
│   ├── macos.sh       # macOS system preferences
│   └── doctor.sh      # Read-only expected-vs-actual report
├── Brewfile           # Homebrew packages
├── bat/               # bat configuration
├── git/               # Git config and themes
├── htop/              # htop configuration
├── iterm2/            # iTerm2 preferences (manual setup)
├── launchd/           # LaunchAgent plist files
├── nvim/              # Neovim configuration
├── raycast/           # Raycast export
├── ssh/               # SSH config template
├── starship/          # Starship prompt config
├── tmux/              # tmux configuration
├── vscode/            # VSCode settings, keybindings, snippets
└── zsh/               # zsh configuration
    └── zsh/           # Actual zsh configs (ZDOTDIR)
        ├── git/       # Git-related functions
        ├── gitlab/    # GitLab integrations
        └── jira/      # Jira integrations
```

## Manual Setup Required

Some configurations require manual setup after installation:

1. **SSH Config**: Copy `~/.ssh/config.example` to `~/.ssh/config` and customize
2. **Zsh Secrets**: `install.sh` copies the example for you; fill in the API keys
3. **Stow symlinks**: The install script handles this, but if needed manually:
   ```bash
   cd ~/.dotfiles
   stow zsh git tmux nvim  # etc.
   ```
4. **AI agent config** (pi / claude): managed in a separate repo, not by these dotfiles. Clone it and run its sync script to symlink config into `~/.pi/agent` and `~/.claude`:
   ```bash
   git clone git@github.com:Brodzko/agent-config.git ~/agent-config
   ~/agent-config/scripts/sync.sh
   ```
   Also add `export PATH="$HOME/agent-config/bin:$PATH"` (already in `.zshrc`).
   For its memory-palace extension, `install.sh` clones `~/transcripts` (SSH) and prewarms the MemPalace embedding model into `~/.cache/chroma`; listing the extension and the `~/transcripts/GLOBAL.md` layer in `~/.pi/agent` is agent-config's job.
5. **Work/rossum config**: `~/zsh/zsh/work.zsh` is gitignored and intentionally not provisioned. Personal machines load no rossum config; create it manually on a work machine if needed. `.gitconfig` also expects `~/.gitconfig-rossum` for repos under `~/rossum/` (see the `includeIf` block); git silently ignores it when missing.
6. **Raycast**: import `raycast/*.rayconfig` from Raycast's settings. Not scriptable.
7. **External displays**: scaling for anything other than the built-in panel.
   `macos.sh` only sets the built-in one (to half its native size, i.e. macOS'
   "Default"), because "native / 2" isn't necessarily the mode macOS calls
   Default on an external monitor.

`macos.sh` covers the input sources (U.S. first, Slovak second), tracking speed,
the built-in display's scaling (via `displayplacer` - there is no `defaults` key
for it) and disabling Spotlight's Cmd+Space so Raycast gets it. The keyboard layout and
the Spotlight hotkey only apply after a **logout** - the running WindowServer
keeps the old bindings.

The layout is written twice on purpose: `~/Library/Preferences/com.apple.HIToolbox`
for the current user, and the root-owned `/Library/Preferences/com.apple.HIToolbox`
for the login window - the latter is what the machine boots with, so without it
the layout reverts on every restart. That write needs `sudo`; if the sudo session
has expired it shows up under "skipped".

iTerm2 no longer needs manual setup - `install.sh` points it at
`iterm2/preferences` via `defaults write`, as long as iTerm2 isn't running at the
time.

## Troubleshooting a fresh machine

Start here:

```bash
./bootstrap/doctor.sh
```

It compares this machine against what the dotfiles expect - display scaling,
fonts, iTerm2's profile, both keyboard layout plists, the Spotlight hotkey,
tracking speed and the Brewfile - and prints the fix for anything that differs.
It writes nothing and needs no sudo, so it's also the fastest way to diff a
misbehaving machine against a working one.

**`macos.sh` says "Could not write domain com.apple.Safari"**
Expected. Safari's prefs are TCC-protected. The script detects this, skips the
Safari block and lists it under "skipped" at the end. Grant your terminal Full
Disk Access and rerun if you want those applied.

**`brew bundle` reports failures**
They no longer abort the install - `install.sh` records them and keeps going, so
stow/zsh/iTerm2 still get set up. List them with:
```bash
brew bundle check --file=~/.dotfiles/Brewfile --verbose --no-upgrade
```
`--no-upgrade` matters: without it, `check` also reports every merely *outdated*
package as unsatisfied, which buries the handful that are actually missing under
dozens of lines. It also matches what `install.sh` runs (`brew bundle
--no-upgrade`), so the two agree on what "satisfied" means.

Common causes: an extension was unpublished or renamed on the VSCode
marketplace, or a formula moved to a cask (`1password-cli` is cask-only).

**`brew "docker"` fails with "Could not symlink etc/bash_completion.d/docker"**
The deprecated `docker-completion` formula owns that path. It used to be a
dependency of `docker` 28.x; `docker` 29+ ships its own completions and has no
dependencies, so the two now collide. Drop it and reinstall:
```bash
brew uninstall --force docker-completion
brew upgrade docker   # or: brew link --overwrite docker
```

**A font cask fails with "the existing Font is different from the one being
installed"**
The font was installed by hand into `~/Library/Fonts` at another version, so
the cask refuses to adopt it. Move the loose files aside and reinstall:
```bash
mv ~/Library/Fonts/FiraCode-*.ttf ~/.dotfiles-backup/
brew install --cask font-fira-code
```

A `Skipping <tap> because it is not trusted` warning is unrelated to the
Brewfile - it comes from a third-party tap still present locally. If nothing in
the Brewfile needs it, `brew untap` it.

**iTerm2's font looks tiny / wrong**
The profile asks for `FiraCode-Regular 14`. Two independent causes:

1. iTerm2 isn't reading the repo profile at all. Check with:
   ```bash
   defaults read com.googlecode.iterm2 PrefsCustomFolder
   ```
   `Domain ... does not exist` or an empty value means iTerm2 was running when
   `install.sh` reached that step, so it was skipped (`install.sh` now reports
   this as a failure instead of a passing note). iTerm2 rewrites its prefs from
   memory when it quits, so it has to be closed for the fix to stick:
   ```bash
   # from Terminal.app, with iTerm2 fully quit (Cmd+Q, not just closed)
   ~/.dotfiles/bootstrap/install.sh
   ```
2. `font-fira-code` isn't installed (see above), in which case iTerm2 silently
   falls back to a system font. Install it and restart iTerm2.

**Cmd+Space opens Raycast *and* Spotlight**
`macos.sh` disables Spotlight's shortcut, but symbolic hotkeys are only re-read
on login. Log out and back in. To verify the pref itself:
```bash
/usr/libexec/PlistBuddy -c "Print :AppleSymbolicHotKeys:64:enabled" \
  ~/Library/Preferences/com.apple.symbolichotkeys.plist
```

**Stow reports conflicts**
`install.sh` moves pre-existing real files to `~/.dotfiles-backup/<timestamp>/`
before stowing. Check there if something you expected to keep disappeared.

## How It Works

This setup uses [GNU Stow](https://www.gnu.org/software/stow/) to manage symlinks. Each directory in `.dotfiles/` represents a "package" that can be stowed independently.

When you run `stow <package>` from the dotfiles directory, it creates symlinks in your home directory that point to files in the package directory.

For example:
```bash
cd ~/.dotfiles
stow zsh
# Creates: ~/.zshenv -> .dotfiles/zsh/.zshenv
# Creates: ~/zsh -> .dotfiles/zsh/zsh (ZDOTDIR - where the real zsh config lives)
```

Note: zsh configuration uses `ZDOTDIR` to keep config files in `~/zsh/` instead of cluttering `~/`. The `~/.zshenv` file sets this variable, then zsh looks for `.zshrc` in `$ZDOTDIR`.

## Key Features

### Shell Configuration
- **ZDOTDIR**: zsh configuration lives in `~/zsh/` instead of cluttering `~/`
- **Zinit**: Fast plugin manager with turbo mode
- **Custom integrations**: Git utilities, GitLab CLI helpers, Jira integration
- **fzf**: Fuzzy finder integration for files and directories

### Development
- **Delta**: Beautiful git diffs with syntax highlighting
- **eza**: Modern `ls` replacement with git integration
- **Git fuzzy**: Interactive git workflows

### Terminal Multiplexing
- **tmux**: Configured for development workflows

## Updating

To update your dotfiles:

```bash
cd ~/.dotfiles
git pull
./bootstrap/install.sh  # Re-stow everything
```

To update Homebrew packages:

```bash
brew bundle --file=~/.dotfiles/Brewfile
```

To regenerate the Brewfile with your current packages:

```bash
cd ~/.dotfiles
brew bundle dump --force
```

**Careful**: `dump --force` flattens the file and drops the section comments.
The `badd` helper (`zsh/zsh/brew.zsh`) appends a single entry instead, which is
usually what you want.

## Uninstalling

To remove symlinks for a specific package:

```bash
cd ~/.dotfiles
stow -D <package>  # e.g., stow -D zsh
```

## Dependencies

Key tools that must be installed (via Brewfile):

- **stow** - Symlink manager
- **fzf** - Fuzzy finder
- **fd** - Modern find alternative
- **eza** - Modern ls replacement
- **bat** - Cat with syntax highlighting
- **delta** - Git diff viewer
- **starship** - Shell prompt
- **tmux** - Terminal multiplexer
- **neovim** - Text editor

## Customization

### Adding a new package

1. Create a new directory in `.dotfiles/`
2. Add your config files with the correct structure (e.g., `.config/app/config`)
3. Add the package to the `PACKAGES` array in `bootstrap/install.sh`
4. Run `stow <package>` to test

### Modifying existing configs

Just edit the files in `.dotfiles/` - changes are reflected immediately since they're symlinked.

## License

MIT

## Author

Martin Brodziansky
