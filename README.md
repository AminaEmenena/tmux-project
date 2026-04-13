# tmux-project

Spin up a tmux session for any project with a clean 2x2 pane grid. One command, instant multi-pane workspace.

```
┌─────────────────┬─────────────────┐
│   Pane 1        │   Pane 2        │
│   (top-left)    │   (top-right)   │
├─────────────────┼─────────────────┤
│   Pane 3        │   Pane 4        │
│   (bottom-left) │   (bottom-right)│
└─────────────────┴─────────────────┘
```

## Install

```bash
cp tmux-project ~/.local/bin/
chmod +x ~/.local/bin/tmux-project
```

Make sure `~/.local/bin` is in your `PATH`.

## Usage

```bash
# Basic — 4-pane grid, session named after the directory
tmux-project ~/projects/myapp

# Custom session name
tmux-project ~/projects/myapp ops

# Current directory
tmux-project .

# With git worktree windows (each gets its own 4-pane grid)
tmux-project ~/projects/myapp --worktree ~/projects/myapp-feature
```

If the session already exists, it attaches to it instead of creating a new one.

## Recommended setup

### Ghostty

Set a larger default window size in `~/.config/ghostty/config`:

```
window-width = 220
window-height = 60
```

### tmux

Add pane index labels to your `~/.tmux.conf`:

```tmux
set -g pane-border-format ' #{pane_index}: #{pane_current_command} '
set -g pane-border-status top
```

### fastfetch / neofetch

If you run a splash screen on shell startup, skip it in tmux splits to keep panes clean:

```bash
if [[ -z "$TMUX" ]] || [[ "$(tmux display-message -p '#{window_panes}')" == "1" ]]; then
  fastfetch --logo "OSX"
fi
```

## Pairs well with

- [Claude Code](https://claude.ai/claude-code) or other CLI agents in each pane
- [gitui](https://github.com/extrawurst/gitui) for keyboard-driven git
- [Ghostty](https://ghostty.org/) terminal
