# CLTray

A lightweight Windows system tray app that shows your Claude Code usage at a glance.

![Screenshot](.github/assets/screenshot.png)

<sup>Screenshot rendered from sample data.</sup>

## What it does

CLTray sits in your system tray and displays your current Claude Code API usage as a compact bar chart popup:

- **Session** — 5-hour rolling usage, counting down to the reset
- **All models** — weekly usage across all models
- **Per-model limits** — one bar per model the API reports a separate limit for, labelled with the model's own name (optional)
- **Credits** — extra-usage spend against your cap, when configured

Bars are built from whatever limits your account actually reports, so new models appear on their own without needing an update. Each bar shows the utilization percentage and when it resets; the percentage turns amber or red as a limit approaches or exceeds its cap.

The popup appears on hover or click (configurable), and refreshes automatically every 60 seconds. Click the popup to force a refresh.

## Features

- Dark-themed popup with animated loading spinner
- Supports both native Windows and WSL credential paths
- Configurable via right-click menu:
  - Show on hover
  - Rounded corners (default on Windows 11+)
  - Show per-model limits
- Single executable, no installer needed

## Building

Requires Visual Studio Build Tools (MSVC). From a Developer Command Prompt:

```
build.bat
```

## Libraries used

- [Parson](https://github.com/kgabis/parson) — lightweight JSON parser (MIT license)


## Disclaimer

This project is **not affiliated with, endorsed by, or associated with Anthropic** in any way or form. It is an independent tool that interacts with Anthropic's API using your own credentials.

## Credits

Built with assistance from [Claude Code](https://claude.ai).

## License

MIT
