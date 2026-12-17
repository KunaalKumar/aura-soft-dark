# Aura Soft Dark for OpenCode

![OpenCode palette preview with highlighted code, a violet input bar and a darker sidebar](preview.svg)

A dark theme for the OpenCode 2 terminal interface. Mint strings, peach functions and purple keywords carry over from VS Code. The sidebar and input use quieter shades of violet.

## Install

Run this in a macOS or Linux shell to download [the theme file](aura-soft-dark.json):

```sh
dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode/themes"
mkdir -p "$dir"
curl -fsSL 'https://raw.githubusercontent.com/KunaalKumar/aura-soft-dark/main/opencode/aura-soft-dark.json' -o "$dir/aura-soft-dark.json"
```

Open a new OpenCode session, run `/themes` and select **aura-soft-dark**. The theme works in any true color terminal.

## Set it as the default

If you prefer to edit settings directly, merge the `theme` field into [your CLI settings](https://opencode.ai/docs/cli/config) at `~/.config/opencode/cli.json`. Keep your other settings.

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "theme": {
    "name": "aura-soft-dark",
    "mode": "dark"
  }
}
```

[Ghostty theme](../ghostty/) &nbsp; / &nbsp; [Original Aura theme](https://github.com/daltonmenezes/aura-theme) &nbsp; / &nbsp; [MIT license](../LICENSE)
