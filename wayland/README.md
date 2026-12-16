# Arch on Wayland, December 2026

A small snapshot of the personalized labwc desktop, imported from `arch-wayland-live.zip` on 2026-12-15. Foot's config and the included labwc keybindings were checked against the installed files. The launcher is a portable adaptation, and the labwc configuration and menu contain selected parts of the installed setup. The original X11 files remain in their original locations.

## The daily desktop

- **Session:** the migration notes describe labwc on tty1 and `start` to reopen Wayland. `startx` and Openbox remain an alternate X11 session. Session startup is not included here.
- **Launcher:** Alt+P calls `dator-launcher labwc`, which lists executables on absolute PATH entries in wmenu. It uses an empty prompt, blue selection and a light/dark palette selected through GNOME's color-scheme setting. The included adaptation runs a listed command without arguments; it does not execute typed shell expressions. The trailing `labwc` argument is retained from the installed binding and is ignored by this adaptation.
- **Foot and clipboard:** Alt+Shift+Enter opens Foot. Inside a Foot or Foot server window, right-click opens the Copy/Paste menu. Copy transfers the primary mouse selection to the regular clipboard; Paste sends Foot's Ctrl+Shift+V shortcut. Ctrl+right-click also pastes from the clipboard. Right-click on the desktop opens the app menu. The regular clipboard and middle-click primary selection are separate.
- **Workspaces:** nine desktops, with Alt+1–9 to select and Alt+Shift+1–9 to move a window without following it. Alt+J/K and Alt+Tab/Alt+Shift+Tab cycle windows; Alt+Shift+C closes the focused window. Super+E opens Thunar.
- **Settings and display size:** the installed `dator-settings --indicator` creates the bottom-right gear using GTK3 and gtk-layer-shell. Its Display panel calls `wlr-randr` for per-monitor 100–200% scaling and saves/restores scales. This enlarges the whole output; the installed labwc config has no separate magnifier binding. Brightness and audio use `brightnessctl` and `wpctl`. The settings helper is not included in this snapshot.
- **Clock/weather:** `dator-clock-weather --indicator` is another GTK layer-shell surface started by the session helper. Its script and private location preferences are not included.
- **On-screen keyboard:** the icon beside Settings uses `dator-keyboard.service`, a GTK3 panel and a compiled Wayland input worker. It keeps focus on the target window and remembers panel placement. Neither the keyboard nor the worker is packaged here; see [the component map](desktop-components.md).

## Included files

| Repository file | Restore destination / purpose |
|---|---|
| `config/foot/foot.ini` | `~/.config/foot/foot.ini`; captured palette, font and mouse settings |
| `config/labwc/rc.xml` | Merge into `~/.config/labwc/rc.xml`; selected keybindings, desktops and mouse menus |
| `config/labwc/menu.xml` | Merge into `~/.config/labwc/menu.xml`; small root menu and Foot Copy/Paste menu |
| `bin/dator-launcher` | `~/.local/bin/dator-launcher`; wmenu command picker |
| `bin/dator-foot-copy` | `~/.local/bin/dator-foot-copy`; primary selection to clipboard |
| `bin/dator-foot-paste` | `~/.local/bin/dator-foot-paste`; sends Foot's paste shortcut |

Versions recorded in the supplied archive: labwc 0.20.3, Foot 1.28, wmenu 0.2, wl-clipboard 2.3, wtype 0.4, wlr-randr 0.5 and Thunar 4.20. These are snapshot versions, not package pins. The launcher also needs Python 3. GLib's `gsettings` and the GNOME desktop schemas enable its theme lookup; without them it falls back to light. JetBrains Mono supplies the captured terminal font.

## Restore the included pieces

Back up any existing files at the destinations above. From the repository root, install the three helpers:

```sh
install -d "$HOME/.local/bin"
install -m 755 wayland/bin/dator-* "$HOME/.local/bin/"
```

Ensure `~/.local/bin` is on PATH before starting labwc, so its child processes can find the helpers. Copy Foot's config to its destination after backing up the old one; validate with `foot --check-config --config ~/.config/foot/foot.ini`.

Merge the labwc sections into the existing configuration. The archived `rc.xml` is an excerpt expressed as a standalone XML file for review, rather than a complete session configuration. Retain other startup, keyboard, device and window settings. Merge the menu entries into the existing `root-menu` and add `dator-foot-menu` once, avoiding duplicate menu IDs. The Settings entry requires the separately installed helper.

To adjust display size without the custom Settings panel, run `wlr-randr` inside a Wayland session to list outputs. Substitute the chosen output name for `OUTPUT_NAME` in `wlr-randr --output OUTPUT_NAME --scale 1.25` for 125%; use `--scale 1` to return to 100%. This changes the running session only; saved scaling and monitor reconnection handling belong to the omitted settings helper.

Settings, clock/weather, the keyboard and session services still need separate source capture for a complete redeployment. [The component map](desktop-components.md) records their installed locations. The settings source contains machine-specific storage checks, so it needs review before publication. No keys, network profiles, location preferences, disk mappings or personal installer are included here.

## Verify after merging

Start a fresh labwc session or use Reconfigure, then check:

1. Alt+P opens the launcher and starts a listed command; Alt+Shift+Enter opens Foot.
2. Select harmless text in one Foot window, use right-click Copy, and paste it into another. Check Ctrl+right-click and middle-click separately.
3. Alt+1–9 and Alt+Shift+1–9 select desktops and move a scratch window.
4. If the custom helpers are installed separately, check Settings scaling and restoration after monitor reconnection, and test the keyboard in a scratch text field.

The archived Foot config passed its native config check; Python/shell syntax, XML structure and the installed keybindings were checked. Interactive desktop behavior was not tested for this repository update.
