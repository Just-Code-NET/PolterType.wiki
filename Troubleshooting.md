# Troubleshooting

## Nothing gets corrected at all

1. **Paused?** Check the tray menu — `Ctrl+Shift+Space`
   (`Ctrl+Shift+P` on macOS) toggles pause, and it is easy to hit by
   accident.
2. **Something didn't come up?** A **⚠ …unavailable — Setup…** entry
   at the top of the tray menu says which half: *Keyboard hooks* means
   nothing is being read — on Linux that is almost always evdev
   permissions ([[Linux-Setup]] — did you re-login after the setup
   script?), on macOS a denied permission ([[macOS-Setup]]). *Layout
   switching* means the reverse: your typing is read, the wrong-layout
   word is spotted, and there is no way to change the layout, so
   nothing is touched. Both entries open the Setup pane, which probes
   this machine and says what is missing.
3. **Word too short?** Words under 3 letters never trigger a decision
   by default (`[engine] min_word_length`).
4. **In your editor/terminal?** That's the identifier guard doing its
   job on code-looking tokens — `snake_case`, `camelCase`,
   letter+digit. Use the force-switch hotkey
   (`Ctrl+Shift+Backspace`; `Ctrl+Shift+F9` on Wayland) — it ignores
   every filter.

## My desktop is not supported

labwc — and with it Budgie's and Xfce's Wayland sessions — and MATE
cannot switch the layout. PolterType says so at startup and leaves the
word alone. Their X11 sessions work; table in [[Linux-Setup]].

## A specific word won't switch

The engine refuses when the typed token already reads as valid for the
current layout — a dictionary hit or high plausibility (this is what
protects `kubectl` and surnames). Your options: the force-switch
hotkey, or adding the intended word to your wordlist overlay so the
dictionary detector has a stronger signal.

## Corrections come out scrambled when I type fast

The key gate (holding your keystrokes back during a correction) exists
on **Linux/evdev only**, and stands down behind input remappers like
keyd — elsewhere a keystroke can still land inside a correction.
Windows/macOS equivalents are tracked in
[#7](https://github.com/Just-Code-NET/PolterType/issues/7) and
[#8](https://github.com/Just-Code-NET/PolterType/issues/8).

## The suggestions tooltip never appears

Linux only ([#6](https://github.com/Just-Code-NET/PolterType/issues/6)):
it needs layer-shell (wlroots, KWin) or X11, which includes XWayland
under GNOME. macOS and Windows have no backend — the accept chord
still works. Apps started before PolterType may need a restart for
caret anchoring (AT-SPI activates on launch).

## It doesn't start when I log in

Check what the toggle actually installed — on Linux it is a systemd
user service:

```bash
systemctl --user status dev.opensource.poltertype.service
```

*Inactive, never started* on a bare Hyprland/Sway session is the
common one: the unit hangs off `graphical-session.target`, which those
sessions do not reach on their own. [[Linux-Setup]] has the one-time
wiring.

*Failed* with an exit code is worth a bug report with the journal
attached (`journalctl --user -u dev.opensource.poltertype.service -b`).
Starting before the session was ready used to be fatal — up to 0.17.5
a compositor that had not published its environment yet meant a clean
exit and no tray icon at all.

## Where are the logs?

Tray → **Open Logs Folder…**. Logs never contain what you type — words
are redacted to `<N chars>` at every level, in every build (since
0.6.3) — so they are safe to attach to a bug report.

## Reporting

Use the
[bug template](https://github.com/Just-Code-NET/PolterType/issues/new/choose) —
it asks for the four things that answer most reports on the spot:
version (Settings → About), OS + compositor, the layouts involved, and
anything unusual in the input stack (keyd, kanata, Karabiner,
AutoHotkey, per-window layout scripts).
