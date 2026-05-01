# Kitty Features Cheatsheet

Personal reference for kitty features that pair well with Claude Code / dev workflow.
All keybindings reflect the **current `kitty.conf`** (kitty_mod = `alt+shift`).

---

## Custom keybindings (this config)

### Layouts & windows

| Key | Action |
|-----|--------|
| `Alt+T > H` / `L` | Split horizontally, new window in cwd |
| `Alt+T > J` / `K` | Split vertically, new window in cwd |
| `Alt+T > Z` | Cycle layouts (horizontal / vertical / splits / stack) |
| `Alt+M > Alt+H/J/K/L` | Focus neighbor window |
| `Alt+Ctrl+H/J/K/L` | Move (reorder) window |
| `Alt+W` | Close window |

### Tabs

| Key | Action |
|-----|--------|
| `Alt+T > C` | New tab (cwd inherited) |
| `Alt+T > N` / `P` | Next / previous tab |
| `Alt+T > ,` | Rename tab |
| `Alt+T > .` / `<` | Move tab forward / backward |

### Session

| Key | Action |
|-----|--------|
| `Alt+S > R` | Reload config |
| `Alt+S > V` | Scrollback in nvim (vim motions, yank to clipboard) |

### Scrollback

| Key | Action |
|-----|--------|
| `Alt+Shift+H` | Default `less` pager (fast cold-start) |
| `Alt+S > V` | Full nvim with vim motions, search, yank |
| `Alt+Shift+G` | Last command output in pager (shell integration) |

### Hints (extract from screen → action)

| Key | Action |
|-----|--------|
| `Alt+Shift+P > F` | Pick a file path → open in VS Code |
| `Alt+Shift+P > L` | Pick `file:line` → open in VS Code, jump to line |
| `Alt+Shift+P > Y` (default) | Hyperlinks |
| `Alt+Shift+P > W` (default) | Words |
| `Alt+Shift+P > N` (default) | Hashes (commits, etc.) |
| `Alt+Shift+E` (default) | URLs |

---

## Why this matters for Claude Code work

### Scrollback navigation (huge win)

Claude Code conversations get LONG. Scrolling with the mouse is painful.

- **`Alt+Shift+Z`** — jump to previous prompt (shell integration)
- **`Alt+Shift+X`** — jump to next prompt
- **`Alt+Shift+G`** — full last-command output in pager
- **`Alt+S > V`** — open scrollback in nvim, search/yank with vim motions

Together: jump between Claude's responses prompt-by-prompt, then drop into vim if you need to search or copy.

### File paths from output

Claude outputs `src/foo/bar.py:42` constantly. Instead of copy-pasting:

- `Alt+Shift+P > L` → pick the `file:line`, opens in VS Code at that line.
- `Alt+Shift+P > F` → just opens the file.

⚠️ **Gotcha:** Claude Code's TUI tables wrap long paths across lines with `│` borders. Kitty's regex matcher only sees one visual line, so wrapped paths fail. Workaround: widen the window, or copy-paste manually.

### OSC 8 hyperlinks

When shell integration is on, kitty respects `OSC 8` hyperlinks. `Ctrl+click` (or `Alt+Shift+E` for URL hint) opens them. Works wherever the program emits them (git, modern CLIs).

### Multiple Claude sessions in parallel

`broadcast` kitten — type once, send to all windows. Useful for A/B testing prompts across two Claude instances.

```
launch --type=overlay kitten broadcast
```

### Inline images

`kitten icat path/to/img.png` displays images directly in the terminal. Useful when Claude generates a diagram or you want to peek at a screenshot without leaving the shell.

---

## Defaults worth remembering

| Key | Action |
|-----|--------|
| `Alt+Shift+C` / `V` | Copy / paste |
| `Alt+Shift+Plus` / `Minus` | Font size up/down |
| `Alt+Shift+Backspace` | Reset font size |
| `Alt+Shift+F11` | Fullscreen |
| `Alt+Shift+F2` | Edit kitty.conf |
| `Alt+Shift+F5` | Reload config |
| `Alt+Shift+F6` | Debug: show config |
| `Alt+Shift+Esc` | Open kitty shell (REPL) |
| `Alt+Shift+U` | Unicode/emoji input |
| `Alt+Shift+Delete` | Clear screen + scrollback |

---

## Worth exploring later

- **Marks** — auto-highlight `ERROR`, `FAIL`, `TODO` in scrollback (`toggle_marker`)
- **Sessions** — save full layout (panes + cwd + commands) and reload on startup
- **Remote control** (`allow_remote_control yes`) — script kitty from CLI: open tabs, run commands, change layout
- **`send_text` bindings** — bind common Claude prompts to keys
- **Notification on long commands** — desktop notif when a command finishes
- **kitten ssh** — keeps shell integration + themes over SSH

---

## Quick reload after editing this config

```
Alt+S > R
```

(or `Alt+Shift+F5` for the kitty default)
