# macOS dotfiles

Personal configuration for a consistent terminal, editor, and window-management setup across Macs.

## Setup

Requires macOS, Zsh, Git, and [Homebrew](https://brew.sh) on `PATH`. Install Apple’s Command Line Tools with `xcode-select --install` if needed. Fork this repo and use your fork’s URL to sync your own changes.

```sh
git clone https://github.com/kennedynguyen1/dotfiles.git ~/dotfiles
cd ~/dotfiles
./setup
```

Setup installs missing packages from the [Brewfile](Brewfile), links configuration, and adds a source line to `.zshrc`. Existing conflicting configs must be backed up and moved aside first. Keep the clone in place and open a fresh shell after setup.

The window picker also requires Python 3. Check with `python3 -c 'import curses'` and install with `brew install python` if needed.

Open AeroSpace and grant **System Settings → Privacy & Security → Accessibility** access. It starts at login and launches JankyBorders. Transfer Raycast settings using its **Export Settings & Data** and **Import Settings & Data** commands.

## Configuration

| Source | Linked location |
| --- | --- |
| [aerospace/aerospace.toml](aerospace/aerospace.toml) | `~/.aerospace.toml` |
| [bin/ff](bin/ff) | `~/.local/bin/ff` |
| [ghostty/config](ghostty/config) | `~/.config/ghostty/config` |
| [nvim/](nvim/) | `~/.config/nvim` |
| [zsh/p10k.zsh](zsh/p10k.zsh) | `~/.p10k.zsh` |
| [zsh/personal.zsh](zsh/personal.zsh) | `~/.config/zsh/personal.zsh` |

Setup respects `XDG_CONFIG_HOME` and `ZDOTDIR`. Neovim requires version 0.12+ and downloads plugins and tools on first launch. Run `:checkhealth kickstart` to diagnose setup issues.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| Option+F | Search windows across displays and workspaces. Use arrows to select, Return to focus, and Esc to cancel. |
| Option+G | Open or focus Ghostty. |
| Option+1–9 / Option+0 | Focus workspace 1–9 / 10. Add Shift to move the current window there. |
| Control+Option+Tab | Focus the next monitor. |
| Option+Shift+Tab | Move the workspace to the next monitor. |
| Space d o / Space d c | Open / close Diffview in Neovim. |

Reopen the window picker to refresh its snapshot. Run `python3 ~/.local/bin/ff` in a terminal to inspect errors.

## cmux worktrees

Install Claude Code or Codex separately, start cmux, and run these commands from a Git repository.

| Command | Action |
| --- | --- |
| `cwt fix/login claude` | Open Neovim and Claude Code side by side. |
| `cwt fix/login codex` | Open Neovim and Codex side by side. |
| `git worktree list` | List checkouts. |
| `dwt fix/login` | Remove a clean checkout and keep its branch. |
| `dwt` | Remove the current task checkout, or list checkouts from the primary one. |

`cwt` reuses existing checkouts or creates a sibling such as `../wt-fix-login`. New branches start from the default branch of `origin`. Both helpers require access to `origin` when configured and protect the primary checkout, `main`, and the remote default branch.

Uppercase `CLAUDE` and `CODEX` bypass approval prompts. `CODEX` also disables sandboxing. Before removing a worktree, stop its agent and back up ignored files such as `.env`, which are deleted with the checkout.

## Maintenance

Commit and push config changes, then run `git -C ~/dotfiles pull --ff-only` on other Macs. Keep secrets outside the repo and review staged changes before committing.

- Reload AeroSpace with `aerospace reload-config`.
- Reload terminal settings, open a fresh Zsh shell, or restart Neovim as appropriate.
- Rerun `./setup` for package or link changes. Upgrade packages separately with Homebrew.
- Update Neovim plugins with `:lua vim.pack.update()` and commit the updated [lockfile](nvim/nvim-pack-lock.json).

Run the existing checks on macOS before changing setup or worktree helpers. They use temporary directories and mocked external commands.

```sh
bash -n setup tests/setup.sh
zsh -n zsh/personal.zsh tests/cwt.zsh
bash tests/setup.sh
zsh -f tests/cwt.zsh
```

To remove the configuration, inspect the linked paths above, remove symlinks pointing to this clone, restore backups, and remove the `personal.zsh` source line from `.zshrc`. Disable AeroSpace’s start at login setting if desired before deleting the clone.
