# tmux-project

Tmux workspace tools: multi-pane project layouts and parallel agent worktrees.

## Tools

### `tmux-project` — Multi-pane layout

Spin up a tmux session with a clean 2x2 pane grid for any project directory.

```
┌─────────────────┬─────────────────┐
│   Pane 1        │   Pane 2        │
│   (top-left)    │   (top-right)   │
├─────────────────┼─────────────────┤
│   Pane 3        │   Pane 4        │
│   (bottom-left) │   (bottom-right)│
└─────────────────┴─────────────────┘
```

```bash
tmux-project ~/projects/myapp
tmux-project ~/projects/myapp ops          # custom session name
tmux-project .                             # current directory
tmux-project ~/projects/myapp --worktree ~/projects/myapp-feature
```

### `spawn` — Parallel agent worktrees

Run multiple AI agents (Claude, etc.) in isolated git worktrees so they don't conflict with each other.

```bash
spawn              # one new pane with its own worktree + claude
spawn 4            # 4 panes in a new session, each isolated
spawn fix-auth     # one pane, named branch
spawn fix-auth refactor-api add-charts   # full session, named branches
```

Each pane gets its own git worktree (a full working copy on its own branch), so agents can edit files independently without merge conflicts.

Set `SPAWN_AGENT_CMD` to use a different command (default: `claude`):

```bash
SPAWN_AGENT_CMD="aider" spawn 3
```

### `despawn` — Clean up worktrees

```bash
despawn            # remove worktrees for current repo
despawn --force    # remove even dirty worktrees
```

## Install

```bash
cp tmux-project spawn despawn ~/.local/bin/
chmod +x ~/.local/bin/tmux-project ~/.local/bin/spawn ~/.local/bin/despawn
```

Make sure `~/.local/bin` is in your `PATH`.

Or source the shell function version (add to `.zshrc`):

```bash
source /path/to/tmux-project/spawn.sh
```

## Requirements

- `git`
- `tmux`
- `claude` (or whatever agent CLI you use)

## Recommended setup

### tmux

Add pane index labels to your `~/.tmux.conf`:

```tmux
set -g pane-border-format ' #{pane_index}: #{pane_current_command} '
set -g pane-border-status top
```

### fastfetch / neofetch

Skip splash screens in tmux splits:

```bash
if [[ -z "$TMUX" ]] || [[ "$(tmux display-message -p '#{window_panes}')" == "1" ]]; then
  fastfetch --logo "OSX"
fi
```

## Pairs well with

- [Claude Code](https://claude.ai/claude-code) or other CLI agents in each pane
- [gitui](https://github.com/extrawurst/gitui) for keyboard-driven git
- [Ghostty](https://ghostty.org/) terminal
