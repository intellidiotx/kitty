# kitty config

Personal [kitty](https://sw.kovidgoyal.net/kitty/) configuration. Tmux-style leader keys, vim-friendly scrollback, VS Code path hints, scrollback markers for log triage.

For workflow notes (especially Claude Code pairings), see [FEATURES.md](./FEATURES.md).

---

## Modifier prefix

| Setting | Value |
|---------|-------|
| `kitty_mod` | `alt+shift` |

Switched off the default `ctrl+shift` to free up VS Code's `Ctrl+Shift+P` (and friends).

Anywhere below that says `Alt+Shift+X`, that's `kitty_mod+X` — change `kitty_mod` and they all move.

---

## Leader keys (chord prefixes)

| Leader | Theme |
|--------|-------|
| `Alt+T` | **T**iling — splits, layouts, tabs |
| `Alt+M` | **M**ove focus between windows |
| `Alt+S` | **S**ession — reload, scrollback, markers |
| `Alt+Shift+P` | **P**ick — kitten hints (paths, lines, URLs) |

Press the leader, release, then the next key.

---

## Splits & windows (`Alt+T` leader)

Splits are directional — `h`/`l` decide left/right, `j`/`k` decide above/below. New window inherits the active shell's CWD (`--cwd=last_reported`).

| Key | Action |
|-----|--------|
| `Alt+T > H` | New window on the **left** (horizontal layout) |
| `Alt+T > L` | New window on the **right** (horizontal layout) |
| `Alt+T > K` | New window **above** (vertical layout) |
| `Alt+T > J` | New window **below** (vertical layout) |
| `Alt+T > Z` | Cycle layouts (horizontal → vertical → splits → stack) |
| `Alt+W` | Close current window |

### Focus between splits (`Alt+M` leader)

| Key | Action |
|-----|--------|
| `Alt+M > Alt+H` | Focus left |
| `Alt+M > Alt+J` | Focus down |
| `Alt+M > Alt+K` | Focus up |
| `Alt+M > Alt+L` | Focus right |

### Reorder windows

| Key | Action |
|-----|--------|
| `Alt+Ctrl+H` / `J` / `K` / `L` | Move window left / down / up / right |

Moved off `Alt+Shift+hjkl` since `kitty_mod` is now `alt+shift`.

---

## Tabs (`Alt+T` leader)

| Key | Action |
|-----|--------|
| `Alt+T > C` | New tab (inherits CWD) |
| `Alt+T > N` | Next tab |
| `Alt+T > P` | Previous tab |
| `Alt+T > ,` | Rename current tab |
| `Alt+T > .` | Move tab forward |
| `Alt+T > <` | Move tab backward |

Tab bar is powerline-style on top, showing index + dynamic title (driven by zsh hooks via shell integration).

---

## Session (`Alt+S` leader)

| Key | Action |
|-----|--------|
| `Alt+S > R` | Reload `kitty.conf` |
| `Alt+S > V` | Open scrollback in **nvim** (vim motions, `/` search, yank to system clipboard, `q` to quit) |

### Scrollback markers — colorize log levels across the buffer

Toggle: press once to highlight, press again to clear. `Alt+S > X` clears all.

| Key | Color | Patterns matched (case-insensitive) |
|-----|-------|--------------------------------------|
| `Alt+S > E` | Red | `error`, `fail`, `failed`, `exception`, `traceback`, `panic`, `fatal` |
| `Alt+S > W` | Yellow | `warn`, `warning`, `deprecated` |
| `Alt+S > I` | Blue | `info`, `notice`, `debug` |
| `Alt+S > X` | — | Clear all markers |

Useful for scanning long test runs or container logs without grep.

---

## Hints — pick something off-screen, do something with it (`Alt+Shift+P` leader)

| Key | Action |
|-----|--------|
| `Alt+Shift+P > F` | Pick a file path → open in **VS Code** (relative paths resolve from active shell's CWD) |
| `Alt+Shift+P > L` | Pick a `file:line` (e.g. `src/foo.py:42`) → open in **VS Code** at that line |

Bypasses `xdg-open` so paths land directly in the editor instead of bouncing through the desktop's default handler.

---

## Scrollback buffer

| Setting | Value |
|---------|-------|
| `scrollback_lines` | `50000` |
| `scrollback_pager_history_size` | `200` MB |

Two ways to navigate it:

| Key | Pager |
|-----|-------|
| `Alt+Shift+H` | Default `less` (fast cold-start, quick peeks) |
| `Alt+S > V` | nvim with vim motions, search, visual select, yank |

---

## Layouts

`enabled_layouts horizontal,vertical,splits,stack`

| Layout | Behavior |
|--------|----------|
| `horizontal` | Side-by-side, auto-equal width |
| `vertical` | Top-to-bottom, auto-equal height |
| `splits` | Binary-tree manual splits (kept as fallback) |
| `stack` | Only one window visible (zoom) |

`Alt+T > Z` cycles through them.

---

## Defaults worth remembering

`kitty_mod` is `Alt+Shift`, so all "default" shortcuts use that prefix.

| Key | Action |
|-----|--------|
| `Alt+Shift+C` / `V` | Copy / paste |
| `Alt+Shift+Plus` / `Minus` | Font size up / down |
| `Alt+Shift+Backspace` | Reset font size |
| `Alt+Shift+F11` | Fullscreen |
| `Alt+Shift+F2` | Edit `kitty.conf` |
| `Alt+Shift+F5` | Reload config (kitty default) |
| `Alt+Shift+F6` | Debug: dump current config |
| `Alt+Shift+Esc` | Open kitty shell (REPL) |
| `Alt+Shift+U` | Unicode / emoji input |
| `Alt+Shift+Delete` | Clear screen + scrollback |
| `Alt+Shift+Z` | Jump to previous prompt (shell integration) |
| `Alt+Shift+X` | Jump to next prompt |
| `Alt+Shift+G` | Last command output in pager |

---

## Files

| File | Purpose |
|------|---------|
| [`kitty.conf`](./kitty.conf) | Main config — keybindings, layouts, tabs, scrollback |
| [`current-theme.conf`](./current-theme.conf) | Theme (Dark Pastel) — included by `kitty.conf` |
| [`FEATURES.md`](./FEATURES.md) | Workflow notes, Claude Code pairings, things to explore |
| `tools/` | Helper scripts |
