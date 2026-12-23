# apps

Geplante Blood-Module für Feleton. Jedes Modul wird für den Stock-Pfad als `wasm32` + `ui.web` gebaut und vom Host in `host-android/` geladen.

Wenn Phase 0 ein 64-Bit-ROM bestätigt, können dieselben Pakete zusätzlich für `android-arm64` gebaut werden. Die Bridge zum Host bleibt die Hardware-Grenze.

## Gemeinsame Regeln

- UI und Logik in Blood
- Hardware nur über die Host-Bridge
- T9, Pfeile und OK vollständig bedienbar
- Theme: eine Akzentfarbe (Blau, Grün oder Rot) auf Schwarz
- Status und Karten: Helligkeit, Symbole, Text — nie Rot gegen Grün

## Geplante Module

| Modul | Phase | Feature |
| --- | --- | --- |
| `launcher` | 1 | Hauptmenü, T9-Bedienung, Theme-Wahl |
| `phone` | 1 | Telefonie |
| `sms` | 1 | SMS |
| `field` | 2 | Taschenlampe, Kompass, Sonnenauf- und -untergang |
| `totp` | 2 | Offline-2FA (TOTP) |
| `voice-memos` | 2 | Diktier-Schnellstart, Offline-Sprachmemos |
| `notes` | 3 | Offline-Bibel und Notizen, T9-Suche |
| `kiwix` | 3 | Offline-Wikipedia und weitere `.zim`-Bestände |
| `mesh` | 4 | MeshCore / Meshtastic |
| `reticulum` | 4 | Reticulum (RNS), Sideband/LXMF |
| `tailscale` | 4 | Tailscale-Status und Reticulum-über-Tailscale |
| `ptt` | 4 | PTT-Sprachnachrichten, seitliche PTT-Taste |
| `switchbot` | 5 | SwitchBot-Temperatur per BLE-Advertising oder WLAN-API |
| `swpc` | 5 | NOAA SWPC Space Weather plus Offline-Cache |
| `weather` | 5 | DWD-Wetter, Unwetterwarnungen, Cell Broadcast, Cache |
| `maps` | 6 | Offline-GPS-Navigation |
| `tinyvoice` | 7 | Offline-KI und Sprache mit `tinyvoice de` |

`launcher`, `phone` und `sms` sind der Umfang von Phase 1. Die übrigen Ordner entstehen mit ihrer Phase.

Siehe [docs/SPEC.md](../docs/SPEC.md) und [docs/ROADMAP.md](../docs/ROADMAP.md).
