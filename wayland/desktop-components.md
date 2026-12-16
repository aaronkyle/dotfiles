# Remaining desktop components

These paths were confirmed on the source machine on 2026-12-15. The files below are **not included** in this minimal archive; this table is a source map for a later capture, not a full restore recipe.

| Piece | Installed source / reference |
|---|---|
| Startup and alternate X11 | `~/.local/bin/start`; migration `FIRST_BOOT.md`; `startx` |
| labwc session | `~/.config/labwc/{rc.xml,menu.xml,autostart}`; `~/.local/libexec/dator-session-services` |
| Settings and display scaling | `~/.local/bin/dator-settings`; `wlr-randr --json` for read-only output discovery in a Wayland session |
| Clock/weather | `~/.local/bin/dator-clock-weather`; optional private location under `~/.config/dator-weather/` |
| Keyboard | `~/.local/bin/dator-keyboard`; `~/.local/libexec/dator-keyboard-input` (compiled worker; archive its source/build recipe); `~/.config/systemd/user/dator-keyboard.service`; `~/.local/share/applications/dator-keyboard.desktop` |
| Migration records | `~/arch-migration/` and `~/documents/arch-migration/`; see `FIRST_BOOT.md` and `VIRTUAL_KEYBOARD.md` first |

The migration folders are records, not safe wholesale bundles. Do not copy logs, storage/partition records, credentials, location preferences, or a personalized installer into a public dotfiles repository.

The installed Settings script contains machine-specific storage references and hibernation checks. Review those before publishing or porting it. Startup also manages portals, authentication and power services; capture those dependencies deliberately rather than copying the helper into a new session unchanged.
