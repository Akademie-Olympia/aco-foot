# Foot im Alltag

Foot ist ein reiner Wayland-Terminal: startet in Millisekunden, braucht kaum Speicher und kennt keine Tabs
oder Splits. Das ist Absicht – Fensteraufteilung übernehmen Hyprland und [tmux](https://aco-tmux.readthedocs.io/en/latest/).
Foot ist die **leichte Alternative** neben Kitty und Ghostty, etwa für schnelle Aufgaben, ältere Hardware oder
den Einsatz als Server-Terminal (`footclient`).

## Was dieses Paket festlegt

| Einstellung | Wert | Wirkung |
| --- | --- | --- |
| `shell` | `/usr/bin/zsh` | Startet direkt die Zsh-Konfiguration von ACO |
| `font` | JetBrainsMono Nerd Font, 10,5 pt | Gleiche Schrift wie Kitty und Ghostty; Nerd-Symbole für Waybar, Yazi, Neovim |
| `pad` | `8x8` | Innenabstand, damit Text nicht am Fensterrand klebt |
| `[bell]` | aus | Kein Klingeln, keine Benachrichtigung bei `\a` |
| `[cursor]` | Block | |
| `alpha` | `0.90` | Leicht transparenter Hintergrund (nur mit Compositor sichtbar – Hyprland hat einen) |
| Farben | Catppuccin Mocha | 16 Terminalfarben plus Auswahl und Cursor |

## Wichtige Tasten

Foot nutzt seine Standardbelegung; die wichtigsten:

| Taste | Aktion |
| --- | --- |
| {kbd}`Strg + Shift + C` / {kbd}`Strg + Shift + V` | Kopieren / Einfügen |
| {kbd}`Shift + Bild↑` / {kbd}`Shift + Bild↓` | Im Verlauf blättern |
| {kbd}`Strg + Shift + R` | Im Verlauf suchen |
| {kbd}`Strg + Shift + O` | Links im Fenster als Auswahl öffnen |
| {kbd}`Strg + Shift + N` | Neues Terminalfenster im selben Verzeichnis |
| {kbd}`Strg + +` / {kbd}`Strg + -` / {kbd}`Strg + 0` | Schrift größer / kleiner / zurücksetzen |

Alle Belegungen stehen in `man foot.ini` im Abschnitt `[key-bindings]`; eigene setzt du dort.

## Beispiele für eigene Änderungen

```ini
# ~/.config/foot/foot.ini
[main]
font=JetBrainsMono Nerd Font:size=12      # größere Schrift
initial-window-size-chars=120x32          # Startgröße

[colors-dark]
alpha=1.0                                  # ohne Transparenz
```

Starten: `foot` (oder über den Launcher {kbd}`Super + Leertaste`). Als Standard-Terminal unter Hyprland ist
Kitty vorgesehen; willst du Foot, ändere in `~/.config/hypr/hyprland.lua` die Zeile `local terminal = "kitty"`.

## Fehlersuche

- **Symbole als Kästchen:** `fc-list | grep -i jetbrains` muss die Nerd-Font-Variante zeigen; fehlt sie, installiere `ttf-jetbrains-mono-nerd`.
- **Konfigurationsfehler:** `foot --check-config` meldet Zeile und Grund.
- **Keine Transparenz:** `alpha` wirkt nur in `[colors-dark]` und braucht einen Compositor.

## Farbpalette (Catppuccin Mocha)

Alle Komponenten nutzen dieselben Farben, damit Terminal, Launcher, Dateimanager und Dialoge zusammenpassen:

| Rolle | Farbe | Verwendung |
| --- | --- | --- |
| Hintergrund | `#1e1e2e` | Fenster, Terminal |
| Tiefer Hintergrund | `#181825` | Leisten, Listen, Seitenleisten |
| Fläche | `#313244` | Eingabefelder, Buttons, Auswahl |
| Text | `#cdd6f4` | Schrift |
| Akzent | `#89b4fa` | Fokus, Rahmen, Auswahl |
| Treffer | `#94e2d5` | Suchtreffer |

## Anpassen und zurücksetzen

`~/.config/foot` ist ein Link auf deine bearbeitbare Kopie unter
`~/.local/share/arch-dotfiles/config/foot/`. Dort kannst du alles ändern; `pacman -Syu` überschreibt
deine Änderungen **nicht**. Bringt ein Update neue Vorgaben mit, landen sie als `.pacnew`-Datei neben deiner
Version, und du übernimmst, was du willst (`aco sync` führt zusammen, `aco status` zeigt den Zustand).
Zurück zu den Vorgaben: `aco deactivate foot` stellt die früheren Einstellungen wieder her,
`aco install foot` aktiviert die Paketvorgaben erneut.
