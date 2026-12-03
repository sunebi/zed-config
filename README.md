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

## Install

Copy `settings.json` to your Zed config folder:

- Linux / macOS: `~/.config/zed/`
- Windows: `%APPDATA%\Zed\`

Then install the extensions from `extensions.txt`. The theme and icons are extensions too. Zed has no command line for this: either search each one in `zed: extensions` (Command Palette), or add one line per extension to `settings.json` and Zed installs them on the next start:

```json
"auto_install_extensions": {
  "astro": true,
  "caddyfile": true
}
```

Restart Zed.

## AI

Off with `"disable_ai": true`. Delete the line to get it back.

With AI on, Anthropic's Covered models (e.g. Claude Fable) stay blocked, because Anthropic keeps their prompts for 30+ days. Set `telemetry.anthropic_retention` to `true` to allow them.

## License

[MIT](./LICENSE) License © [Sunebi](https://github.com/sunebi)
