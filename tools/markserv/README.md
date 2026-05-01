# Markserv (bundled markdown preview)

Live markdown preview with mermaid rendering.

## Restore after fresh clone

```sh
cd ~/.config/kitty/tools/markserv
npm install
```

## Run

```sh
mdpreview path/to/file.md       # alias defined in ~/.zshrc
# or directly:
~/.config/kitty/tools/markserv/node_modules/.bin/markserv path/to/file.md
```

Server starts at `http://localhost:8642` by default. Live-reloads on save.
