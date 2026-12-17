# Aura Soft Dark for Ghostty

![Ghostty palette preview with a sample shell prompt and test output](preview.svg)

All 16 terminal colors come from Aura Soft Dark for VS Code. The theme also sets the background, text, cursor and selection colors.

## Install

Run this in a macOS or Linux shell to download [the theme file](<Aura Soft Dark>):

```sh
dir="${XDG_CONFIG_HOME:-$HOME/.config}/ghostty/themes"
mkdir -p "$dir"
curl -fsSL 'https://raw.githubusercontent.com/KunaalKumar/aura-soft-dark/main/ghostty/Aura%20Soft%20Dark' -o "$dir/Aura Soft Dark"
```

Open your [Ghostty config](https://ghostty.org/docs/config) and set the theme. Replace the existing `theme` line if you have one.

```ini
theme = Aura Soft Dark
```

Reload the config with `Cmd+Shift+,` on macOS or `Ctrl+Shift+,` on Linux.

## Match the preview

For a solid background, set `background-opacity = 1`. If the colors look different, check for `background`, `foreground` or `palette` overrides in your config.

[OpenCode theme](../opencode/) &nbsp; / &nbsp; [Original Aura theme](https://github.com/daltonmenezes/aura-theme) &nbsp; / &nbsp; [MIT license](../LICENSE)
