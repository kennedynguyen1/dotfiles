# macOS dotfiles

Keep your terminal and window settings in Git and use them across Macs. Run `./setup` on each Mac to install the tools and link AeroSpace, Ghostty, Zsh, and Neovim to this repo. Edit a setting once, then commit, push, and pull to use it on another Mac.

## Set up a Mac

Use macOS with Zsh, Git, and [Homebrew](https://brew.sh). Follow Homebrew’s `shellenv` instructions so `brew` is available in your shell. Install Apple’s Command Line Tools with `xcode-select --install` if needed for Git and native plugin builds. Then run the following commands. To sync your own changes, fork this repo first and use your fork’s URL.

```sh
git clone https://github.com/kennedynguyen1/dotfiles.git ~/dotfiles
cd ~/dotfiles
./setup
```

The window picker also needs Python 3 with the standard `curses` module. Verify it with `python3 -c "import curses"`. If Python is missing, install it with `brew install python`. Python is currently an explicit prerequisite outside the Brewfile.

Open a fresh Zsh shell. Keep the clone in place because the live config paths below are symlinks to files in the clone. If an existing file conflicts, setup stops and shows you where to look. Resolve every conflict before rerunning setup. An identical regular file is replaced with a symlink. Setup appends a source line to `${ZDOTDIR:-$HOME}/.zshrc` and respects `XDG_CONFIG_HOME` for Ghostty, Zsh, and Neovim. It uses `brew bundle` with `--no-upgrade`, so rerunning setup installs missing packages while package upgrades remain a separate step. A failed package install can leave some packages installed, and setup can be rerun after resolving the failure.

| Edit in the repo | Live config on your Mac | What it controls |
| --- | --- | --- |
| [aerospace/aerospace.toml](aerospace/aerospace.toml) | `~/.aerospace.toml` | Workspace shortcuts, floating rules, and JankyBorders |
| [bin/ff](bin/ff) | `~/.local/bin/ff` | Search windows across workspaces with Ghostty and fzf |
| [ghostty/config](ghostty/config) | `~/.config/ghostty/config` | Font and colors in Ghostty and cmux |
| [nvim/](nvim/) | `~/.config/nvim` | Kickstart, keymaps, Diffview, and plugin versions |
| [zsh/p10k.zsh](zsh/p10k.zsh) | `~/.p10k.zsh` | Powerlevel10k prompt |
| [zsh/personal.zsh](zsh/personal.zsh) | `~/.config/zsh/personal.zsh` | Shell plugins and worktree commands |

The [Brewfile](Brewfile) lists the apps, fonts, and CLI tools. The [Neovim config](nvim/init.lua) is based on [Kickstart](https://github.com/nvim-lua/kickstart.nvim) and includes Diffview (`Space d o` to open, `Space d c` to close). This config requires Neovim 0.12 or newer and its built-in `vim.pack` manager. Check `nvim --version` before launching it. On first launch, allow Neovim to install the plugins listed in its [lockfile](nvim/nvim-pack-lock.json). Plugin downloads, Mason tools, and Tree-sitter parser installation need network access. Run `:checkhealth kickstart` and `:Mason` to diagnose missing tools. Optional debug, lint, indent guides, and autopairs modules are disabled in `nvim/init.lua`.

**Already have a Neovim config?** Setup stops if the config directory exists separately. Move it to an unused backup path, rerun `./setup`, and merge any settings you want to keep. For example, if `~/.config/nvim.backup` is unused, run `mv ~/.config/nvim ~/.config/nvim.backup`. Use your config directory instead if you set `XDG_CONFIG_HOME`.

## Raycast

Setup installs Raycast on a fresh Mac. To bring over your hotkeys, extensions, and other settings, run **Export Settings & Data** in Raycast on your existing Mac, then **Import Settings & Data** on the new one. Raycast Pro users can also enable [Cloud Sync](https://manual.raycast.com/cloud-sync).

## AeroSpace

On a new Mac, open AeroSpace once and grant it access in **System Settings → Privacy & Security → Accessibility**. AeroSpace starts at login and launches JankyBorders. Run `aerospace reload-config` after pulling config changes.

| Shortcut | Action |
| --- | --- |
| Option+F | Browse the main display first, with numbered then alphabetic workspaces under each display, or type to filter. Arrow keys select a window, Return focuses it, and Esc cancels. |
| Option+G | Open or focus Ghostty. |
| Option+1–9 or Option+0 | Focus workspace 1–9 or 10. Add Shift to send the current window there. |
| Control+Option+Tab | Focus the next monitor. |
| Option+Shift+Tab | Move the current workspace to the next monitor. |

The picker captures the window list when opened. Close and reopen it to see windows created or moved since that snapshot. Run `python3 ~/.local/bin/ff` in a terminal to inspect errors if Option+F fails.

## Sync a change

For example, edit the font size in `~/dotfiles/ghostty/config`. On the Mac where you made the change, run:

```sh
cd ~/dotfiles
git diff
git add ghostty/config
git commit -m "Adjust terminal font size"
git push
```

On your other Mac, run `git -C ~/dotfiles pull --ff-only`. The linked files update immediately. Reload your terminal config to see appearance changes, or open a fresh shell for Zsh changes. Restart Neovim for editor changes. Rerun `./setup` when packages or config links change.

Neovim plugin updates use `:lua vim.pack.update()`. Review and commit changes to `nvim/nvim-pack-lock.json` with the config changes, then restart Neovim on each Mac. The lockfile records plugin revisions. Homebrew packages, Mason tools, and parser downloads have their own update lifecycles.

Keep credentials, tokens, `.env` files, and machine-specific secrets outside this repository. Review `git diff --cached` before committing personal settings.

## Optional cmux worktree commands

Install your preferred agent CLI separately. In cmux, open a shell in your project and run:

```sh
cwt fix/login claude
```

This opens Neovim and Claude Code side by side. If the branch already has a checkout, `cwt` reuses it wherever it lives. Otherwise it creates `../wt-fix-login`. New branches start at the latest commit on the default branch of `origin`. An existing local branch keeps its current commit, and a remote-only branch is checked out with tracking. Start cmux before using `cwt` and ensure `cmux`, `nvim`, and the chosen agent CLI are on `PATH`.

| Command | What it does |
| --- | --- |
| `cwt fix/login codex` | Open the same branch in a fresh workspace with Codex. |
| `git worktree list` | List checked-out branches and their folders. |
| `dwt fix/login` | Remove the clean checkout and keep the branch. |
| `dwt` | Remove the current task checkout, or list checkouts if you’re in the primary one. |

In a Zsh terminal or as the agent argument to `cwt`, use lowercase `claude` and `codex` for normal permissions. Uppercase `CLAUDE` and `CODEX` bypass approval prompts. `CODEX` also disables sandboxing.

Before cleanup, save your edits and stop the agent. An ignored file such as `.env` is deleted along with its worktree, so keep a copy of anything you need.

Both helpers query `origin` when that remote exists, including when reopening or removing a local worktree. They require working network access and Git authentication in that case. They protect `main`, the default branch of `origin`, and the primary checkout. Branches such as `fix/login` and `fix-login` map to the same sibling folder, so use distinct names or an existing checkout at another path. If cmux fails to launch, the created worktree remains available and retrying `cwt` reuses it.

## Validate changes

Run these checks from the repository root on macOS before committing setup or shell changes.

```sh
bash -n setup tests/setup.sh
zsh -n zsh/personal.zsh tests/cwt.zsh
bash tests/setup.sh
zsh -f tests/cwt.zsh
```

The setup suite uses a disposable home and a fake Homebrew command. The worktree suite uses temporary Git repositories and fake cmux and agent commands. It requires Python 3. These suites cover conflict handling, repeat setup runs, branch protection, dirty worktrees, and launch failures. Validate GUI behavior separately in AeroSpace, Ghostty, and cmux. The window picker currently has no committed automated test suite.

## Remove the configuration

Before moving or deleting the clone, use `ls -l` to inspect the live paths in the table above. Remove each symlink that points to this clone and restore any saved configuration. Remove the source line for `personal.zsh` from `${ZDOTDIR:-$HOME}/.zshrc`, then open a fresh shell. Disable AeroSpace’s start at login setting before removing its config if you also want to stop automatic startup. Installed Homebrew packages can be managed separately with Homebrew.
