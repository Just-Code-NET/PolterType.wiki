# <img src="https://raw.githubusercontent.com/Just-Code-NET/PolterType/main/docs/icon.png" width="32" height="32" align="absmiddle" alt=""> PolterType

**Cross-platform automatic keyboard layout switcher.** Lives in the
system tray, detects when you start typing in the wrong layout,
switches it, and retypes the last word — like a friendly poltergeist
that haunts your keyboard.

![PolterType fixing a wrong-layout word live](https://raw.githubusercontent.com/Just-Code-NET/PolterType/main/docs/screenshots/demo.gif)

- **Free & open source** — MIT, pure Rust, no WebView.
- **Private by construction** — zero telemetry; typed words never
  reach the logs; the only network calls are plain downloads from this
  project's GitHub releases (updates and dictionaries), and one checkbox
  stops everything the app fetches by itself.
- **Works where others don't** — Windows, macOS, and Linux on both
  Wayland and X11.

## Start here

| I want to… | Go to |
|---|---|
| Install it | [[Installation]] |
| Set up Linux permissions (Wayland) | [[Linux-Setup]] |
| Set up macOS permissions | [[macOS-Setup]] |
| Tune the behaviour | [[Configuration-Cookbook]] |
| Add my language | [[Adding-a-Language]] |
| Fix something that doesn't work | [[Troubleshooting]] |
| Common questions | [[FAQ]] |

## For contributors

Start with
[CONTRIBUTING.md](https://github.com/Just-Code-NET/PolterType/blob/main/CONTRIBUTING.md),
then pick an issue labelled
[`good first issue`](https://github.com/Just-Code-NET/PolterType/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) —
adding a language needs no Rust at all. The deep design docs live in
the repo:
[PLAN](https://github.com/Just-Code-NET/PolterType/blob/main/docs/PLAN.md) ·
[DECISIONS](https://github.com/Just-Code-NET/PolterType/blob/main/docs/DECISIONS.md) ·
[PERMISSIONS](https://github.com/Just-Code-NET/PolterType/blob/main/docs/PERMISSIONS.md).

> This wiki is the quick, task-oriented layer. Where it and the repo
> docs disagree, the repo docs win — please open an issue so we fix
> the drift.
