# Feleton — Roadmap

Pragmatischer Phasenplan. Jede Phase liefert etwas Bedienbares auf dem CAT S22 Flip oder eine dokumentierte Geräteentscheidung. Features und Design: [SPEC.md](SPEC.md). Architektur: [ARCHITECTURE.md](ARCHITECTURE.md).

Abhängigkeiten laufen von oben nach unten. Spätere Phasen dürfen APIs der Bridge erweitern, Phase-1-Bedienung (T9, Theme, Telefonie) bleibt erhalten.

## Phase 0 — Gerät, ROM, Toolchain

Ziel: belastbare Fakten, bevor Host und Module entstehen.

- Am Gerät die ABI prüfen:
  - `adb shell getprop ro.product.cpu.abilist`
  - `adb shell getprop ro.product.cpu.abi`
  - ergänzend `ro.build.version.release`, `ro.build.version.sdk`, freier Speicher, RAM
- ROM-Entscheidung dokumentieren: bereinigtes Stock Android 11 Go vs. LineageOS/GSI. Kriterium: 32-Bit bleibt → WASM-Host; 64-Bit lauffähig → optionaler `android-arm64`-Pfad zusätzlich.
- Blood-Toolchain prüfen: `blood`-Version, `wasm32` mit `wasm-ld`, `ui.web`-Build, optional `android-arm64` plus NDK.
- Inventur: T9-Keycodes, seitliche PTT-Taste, BLE, USB-OTG, GPS, microSD, Standard-Dialer-Rolle.
- Festlegen, welche Features lokal auf dem S22 laufen und welche per Tailscale an einen Heimknoten andocken (besonders Offline-KI / `tinyvoice de`).

**Ausgang:** kurze Geräte-Notiz im Repo (ABI, ROM, Toolchain, lokale vs. angedockte Features).

## Phase 1 — T9-Launcher, WASM-Host, Telefonie/SMS

Ziel: das S22 ist ohne Stock-Launcher als Telefon benutzbar.

- `host-android`: minimale 32-Bit-fähige APK, WASM-Laufzeit, Bridge-Skelett
- Blood-Modul `launcher`: monochromes Hauptmenü, T9- und Pfeil-/OK-Bedienung, Theme-Wahl Blau/Grün/Rot
- T9-Keycodes vom Host an das aktive Modul
- Blood-Module `phone` und `sms`: Anrufe und SMS über die Host-Brücke
- Lesbarkeit auf dem 2,8"-Display, Fokus sichtbar ohne zweite Signalfarbe

**Features:** 1 (T9), 2 (Telefonie/SMS).  
**Ausgang:** Phase-1-Build auf dem Gerät, Anruf und SMS über T9.

## Phase 2 — Feld-Werkzeuge, TOTP, Sprachnotizen

Ziel: Hauptmenü trägt die lokalen Alltagswerkzeuge.

- `field`: Taschenlampe, Kompass, Sonnenauf- und -untergang
- `totp`: Offline-2FA, Geheimnisse nur lokal
- `voice-memos`: Ein-Tasten-Start für kurze Offline-Memos; Sync später, sobald Netz da ist
- PTT-Taste als optionaler Auslöser für Sprachnotizen, solange kein PTT-Netz aktiv ist

**Features:** 14 (TOTP und Feld-Werkzeuge), 12 (Sprachnotizen, Aufnahme-Pfad).

## Phase 3 — Offline-Texte: Bibel, Notizen, Kiwix `.zim`

Ziel: Lesen und Suchen ohne Netz, T9-Suche.

- `notes`: lokale Bibel- und Notizdatenbank, schnelle T9-Suche
- `kiwix`: lokaler `.zim`-Reader (Wikipedia, Wikivoyage, medizinische Nachschlagewerke)
- `.zim`-Dateien auf internem Speicher oder microSD, Streaming statt Vollladen in den RAM

**Features:** 13, 5.

## Phase 4 — Mesh, Reticulum, Tailscale, PTT

Ziel: Text und Sprache im eigenen Netz, auch schmalbandig.

- `mesh`: MeshCore / Meshtastic per Bluetooth oder USB-OTG, Text und Status
- `reticulum`: RNS, Sideband/LXMF soweit auf dem Gerät tragfähig
- Tailscale: IP-Overlay zum Heimnetz; **Reticulum über Tailscale**
- Kein Versuch, Tailscale über Reticulum zu tragen
- `ptt`: seitliche PTT-Taste, Sprachnachrichten über LXMF/Mesh oder PTT-Dienst über Tailscale/WLAN

**Features:** 3, 6, 7, 8.  
**Hinweis:** schwere Stacks dürfen an einen Heimknoten andocken, die S22-UI bleibt T9-fähig.

## Phase 5 — Sensoren, Space Weather, DWD-Cache

Ziel: Lagebild ohne Cloud-Pflicht, mit ehrlichem Cache.

- `switchbot`: BLE-Advertising lokal ohne Cloud; optional SwitchBot-API im WLAN
- `swpc`: NOAA SWPC — Kp, G1–G5, R-Skala, Solar Flux, Offline-Cache der letzten Abfrage
- `weather`: DWD-Wetter- und Unwetterwarnungen inklusive Cell Broadcast, lokal zwischengespeichert
- Status und Warnstufen nur über Text, Symbol und Helligkeit

**Features:** 9, 11, 15.

## Phase 6 — Offline-GPS-Navigation

Ziel: Navigation ohne Internet auf dem 2,8"-Display.

- `maps`: Offline-OSM (Organic Maps / OsmAnd anbinden oder schlanke eigene Vektorkarten)
- GPS über die Host-Brücke
- Kartenkontrast nach Theme-Regeln, keine Rot-gegen-Grün-Flächen

**Features:** 10.

## Phase 7 — Offline-KI mit `tinyvoice de`

Ziel: lokale KI sowie Offline-Spracheingabe und -ausgabe, im Rahmen von 2 GB RAM.

- `tinyvoice`: `tinyvoice de` anbinden
- zuerst messen: RAM, 32-Bit-Prozess, Latenz
- wenn lokal zu eng: extrem kleines Modell oder Offloading per Tailscale auf Mac/Heimserver
- Sprache bleibt optional zu T9; T9 bleibt die vollständige Bedienung

**Features:** 4.

## Phase 8 — Härtung und optionaler 64-Bit-Pfad

- Berechtigungen, Speicherlimits, Cache-Invalidierung, Fehlertexte auf dem kleinen Display
- Modul-Updates ohne unnötigen Host-Rebuild
- Falls Phase 0 ein 64-Bit-ROM bestätigt: native `android-arm64`-Builds derselben Blood-Module, Bridge unverändert
- Außendisplay nur, wenn es ohne Bruch der Monochrom-Regeln Nutzen bringt (Uhr, Anruf, Warnhinweis als Text)

## Reihenfolge der 15 Features

| Phase | Features |
| --- | --- |
| 1 | 1 T9, 2 Telefonie/SMS |
| 2 | 14 TOTP/Feld, 12 Sprachnotizen |
| 3 | 13 Bibel/Notizen, 5 Kiwix `.zim` |
| 4 | 3 Mesh, 6 Reticulum, 7 Tailscale, 8 PTT |
| 5 | 9 SwitchBot, 11 NOAA SWPC, 15 DWD-Cache |
| 6 | 10 Offline-GPS |
| 7 | 4 Offline-KI `tinyvoice de` |

Phase 0 bleibt die Voraussetzung für jede Implementierung auf Hardware.
