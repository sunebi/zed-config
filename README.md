# zed-config

[![stars](https://img.shields.io/github/stars/sunebi/zed-config?style=flat-square&colorA=121212&colorB=4d9375)](https://github.com/sunebi/zed-config/stargazers) [![forks](https://img.shields.io/github/forks/sunebi/zed-config?style=flat-square&colorA=121212&colorB=4d9375)](https://github.com/sunebi/zed-config/forks) [![code style](https://img.shields.io/badge/code%20style-sunebi-4d9375?style=flat-square&colorA=121212)](https://github.com/sunebi/zed-config)

> A minimal, privacy-first, flexible config

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/zed-light.png">
  <img src="assets/zed-dark.png" alt="Zed with Vitesse Refined Dark">
</picture>

> [!NOTE]
> This is first of all a **_personal config_**. Suggestions and ideas are very welcome, but I may decline changes that don't fit my setup. Feel free to fork it!

> [!TIP]
> Using VSCode too? Try the matching [vscode-config](https://github.com/sunebi/vscode-config).

My Zed `settings.json` and the list of extensions I use. Same idea as [vscode-config](https://github.com/sunebi/vscode-config): dark theme (Vitesse), little interface, no telemetry, AI switched off with a single line. Where a project has its own `.editorconfig`, it wins.

## Install

> [!WARNING]
> This replaces your settings. If you already have settings you care about, back them up first, or merge by hand instead of copying.

1. Back up your current settings, then copy `settings.json` from this repo over them.

   | OS | Settings file |
   | --- | --- |
   | Linux / macOS | `~/.config/zed/settings.json` |
   | Windows | `%APPDATA%\Zed\settings.json` |

   ```sh
   # Linux / macOS
   cp ~/.config/zed/settings.json ~/.config/zed/settings.json.bak
   cp settings.json ~/.config/zed/settings.json
   ```

   ```powershell
   # Windows (PowerShell)
   Copy-Item "$env:APPDATA\Zed\settings.json" "$env:APPDATA\Zed\settings.json.bak"
   Copy-Item settings.json "$env:APPDATA\Zed\settings.json"
   ```

2. Install the extensions from `extensions.txt`. The theme and icons are extensions too, so don't skip this step. Zed has no command line for this, so pick one:

   - **By hand.** Open the Command Palette, run `zed: extensions`, search each name and install it.
   - **Automatically.** Add an entry per line of `extensions.txt` to `settings.json`. Zed installs them on the next start.

   ```json
   {
     "auto_install_extensions": {
       "astro": true,
       "caddyfile": true
     }
   }
   ```

3. Restart Zed.

> [!NOTE]
> The list has around 20 extensions. They are what I use, not what you need. Remove the ones you don't want from `extensions.txt` first.

## Fonts

Both the editor and the interface use Input Mono, available at [input.djr.com](https://input.djr.com). If you don't have it, change `buffer_font_family` and `ui_font_family`. The interface font is monospace on purpose.

## AI

`"disable_ai": true` turns off the Agent Panel, Threads Sidebar, Inline Assistant and Edit Predictions. To get them back, delete that line.

> [!NOTE]
> `anthropic_retention` is left at Zed's default, `false`. Once AI is on, this blocks Anthropic models that keep your prompts for at least 30 days for safety review (the Claude Fable models at the time of writing). To allow them, set `"telemetry": { "anthropic_retention": true }`. Details in [Zed's AI privacy page](https://zed.dev/docs/ai/privacy-and-security).

## Good to know

- **`.editorconfig` works out of the box.** Zed reads indent style and size, final newline, trailing whitespace and line endings from it, and it overrides this config. It ignores `charset` and `quote_type`. You don't need the `editorconfig` extension for that, it only highlights the file itself.
- **Trailing whitespace.** Zed trims it on save by default and this config keeps that. Don't turn it off globally: after that a project's `.editorconfig` can no longer turn it back on. The final newline is the opposite, it is off here and `.editorconfig` can enable it.
- **No indentation guessing.** Unlike VS Code, Zed does not detect how an existing file is indented. In a project without `.editorconfig` new lines use `tab_size: 2`, so check files that use 4 spaces or tabs.
- **Formatting.** `format_on_save` is off. When you format by hand, Zed uses Prettier, and with its defaults if the project has none. For projects where ESLint does the formatting, add a `.zed/settings.json` to the project:

  ```json
  {
    "languages": {
      "TypeScript": {
        "format_on_save": "on",
        "formatter": [],
        "code_actions_on_format": { 
          "source.fixAll.eslint": true 
        }
      }
    }
  }
  ```

  Repeat it for each language you use (`TSX`, `JavaScript`, and so on).
- **Network.** Telemetry is off, but `git.auto_fetch` fetches your git remotes every minute and Zed downloads language servers and extensions when needed.

## Something is wrong

- **The theme or icons look like default Zed.** The extensions are not installed yet, or Zed was not restarted.
- **There is no autocomplete or diagnostics.** Zed opens every new folder in Restricted Mode and won't start language servers until you trust it. Click the warning icon in the title bar and trust the folder.
- **A project's `.zed/settings.json` does nothing.** Same cause, the folder is not trusted.
- **My settings did not change.** Open the real file with `zed: open settings file` and check it is the one you edited.
- **I want AI back.** Delete `disable_ai`. See [AI](#ai) for the Anthropic note.

## Changing this repo

Settings are in the order of Zed's default settings (Command Palette, `zed: open default settings`), top to bottom, not alphabetical. Keep it that way. Don't add a setting whose value equals the default.

## License

[MIT](./LICENSE) License © [Sunebi](https://github.com/sunebi)
