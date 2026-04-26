# Ghostty Config

Ghostty terminal emulator configuration for macOS.

## Features

- JetBrainsMono Nerd Font
- Semi-transparent background with blur
- Custom dark purple color scheme (from iTerm2 Hotkey Window)
- iTerm-style keybindings (split, tab, close)
- Split pane navigation
- Shell integration (jump to prompt)
- macOS native titlebar hidden

## Usage

Copy the `config` file to:

```
~/Library/Application Support/com.mitchellh.ghostty/config
```

Or create a symlink:

```bash
ln -s $(pwd)/config ~/Library/Application\ Support/com.mitchellh.ghostty/config
```

## Keybindings

| Shortcut | Action |
|---|---|
| `Cmd+D` | Split right |
| `Cmd+Shift+D` | Split down |
| `Cmd+T` | New tab |
| `Cmd+W` | Close pane |
| `Cmd+Alt+Arrow` | Navigate splits |
| `Cmd+Shift+Up/Down` | Jump to prompt |

## Requirements

- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads)
- [Ghostty](https://ghostty.org) >= 1.0
