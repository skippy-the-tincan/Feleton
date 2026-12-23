# Feleton

**Feleton** ist ein minimales, streng monochromes Custom Interface und eine Blood-first App-Suite für das **CAT S22 Flip**. Ziel ist ein auf das Wesentliche reduziertes Klapphandy: Telefonie, T9-Bedienung, Offline-Werkzeuge und Mesh-Kommunikation, ohne die knappen Ressourcen des Geräts zu belasten.

Dieses Repository enthält die Spezifikation, die Architektur und den Fahrplan. Die Implementierung beginnt mit Phase 1 auf Basis dieser Dokumente.

## Hardware-Ziel

| Merkmal | Wert |
| --- | --- |
| Gerät | CAT S22 Flip (robustes Klapphandy) |
| SoC | Qualcomm QM215 Snapdragon 215, Quad-Core 1,3 GHz Cortex-A53 |
| RAM | 2 GB |
| Speicher | 16 GB intern (eMMC), erweiterbar per microSDXC |
| Display | 2,8" TFT, 480×640 (4:3); zusätzlich 1,44"-Außendisplay |
| Eingabe | physische T9-Tastatur, Pfeil-/OK-Tasten, Touchscreen |
| Sondertaste | dedizierte seitliche PTT-Taste (programmierbar) |
| OS (Stock) | Android 11 Go Edition, 32-Bit `armeabi-v7a` |
| Funk | 4G LTE, WLAN 2,4 GHz, Bluetooth 4.2, GPS/GLONASS/Galileo, USB-C (OTG) |

Stock-Android auf dem S22 ist 32-Bit. Native 64-Bit-Bibliotheken (`arm64-v8a`) lassen sich dort nicht laden. Das ist die zentrale ABI-Grenze für Blood und für jede native Erweiterung.

## Blood-first-Architektur

Alle eigenen Oberflächen und Apps sollen in **Blood** entstehen, damit Binaries klein bleiben und 16 GB Speicher sowie 2 GB RAM kaum belasten.

**Stock-Pfad (`armeabi-v7a`):** genau **eine** winzige Android-Host-APK. Sie ist die dünne Hardware-Brücke (Telefonie/SMS, T9-Keycodes, seitliche PTT-Taste, BLE für SwitchBot und LoRa MeshCore/Meshtastic, GPS, Audio/Mikrofon, lokaler Speicher). Alle Blood-Apps laufen darin als kompakte **WebAssembly-Module (`wasm32` + `ui.web`)**.

**Optionaler Zukunftspfad:** Wenn ein 64-Bit-ROM oder eine GSI auf dem Gerät läuft, können dieselben Blood-Apps nativ für `android-arm64` gebaut werden. Blood bietet für Android derzeit nur dieses 64-Bit-Target, kein `android-arm` / `armeabi-v7a`.

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Monochromes Theme

- Stil: minimalistisch, streng **monochrom**.
- Eine wählbare Akzentfarbe: **Blau, Grün oder Rot** auf **dunklem Hintergrund**.
- Keine zweite Signalfarbe neben dem gewählten Akzent.
- **Barrierefreiheit (Rot-Grün-Sehschwäche):** Statusanzeigen und Karten dürfen **niemals** Rot gegen Grün kontrastieren. Immer **Helligkeitskontrast**, **Symbole** und **Text** verwenden.

## Pflicht-Features

1. **T9-Bedienung** — vollständige Bedienung und Texteingabe über die physische T9-Tastatur und Pfeil-/OK-Tasten.
2. **Telefonieren** — klassische Telefonie und SMS im Custom Interface.
3. **MeshCore / Meshtastic** — Anbindung an LoRa-Mesh-Nodes per Bluetooth oder USB-OTG für Textnachrichten und Status.
4. **Offline-KI mit `tinyvoice de`** — lokale KI sowie Offline-Spracheingabe und -ausgabe; auf 2 GB RAM / 32-Bit sehr eng, ggf. extrem kleines Modell oder Offloading per Tailscale.
5. **Offline-Wikipedia (`.zim`)** — lokaler Kiwix-Reader für Wikipedia, Wikivoyage, medizinische Nachschlagewerke usw., komplett ohne Internet.
6. **Reticulum (RNS)** — dezentraler, verschlüsselter Stack für niedrige Bandbreiten (LoRa, WLAN, Packet Radio), z. B. mit Sideband / LXMF.
7. **Tailscale** — Reticulum über Tailscale ist der vorgesehene Weg; Tailscale über Reticulum geht praktisch nicht.
8. **PTT-Sprachnachrichten** — Push-to-Talk und Sprachnachrichten im eigenen Netz, bevorzugt über die seitliche PTT-Taste.
9. **SwitchBot-Temperatursensoren** — lokal per BLE-Advertising ohne Cloud, oder über die SwitchBot-API im WLAN.
10. **Offline-GPS-Navigation** — Navigation ohne Internet (Offline-OSM, z. B. Organic Maps / OsmAnd oder eine schlanke eigene Vektorkarten-Ansicht).
11. **NOAA Space Weather** — NOAA SWPC: Kp-Index, G-Skala G1–G5, R-Skala, Solar Flux, mit Offline-Cache der letzten Abfrage.
12. **Sprachnotizen / Diktier-Schnellstart** — ein Tastendruck für kurze Offline-Sprachmemos, später Sync bei Netzverbindung.
13. **Offline-Bibel und Notizen** — schlanke lokale Textdatenbank mit schneller T9-Suche.
14. **Offline-2FA (TOTP) und Feld-Werkzeuge** — lokaler TOTP-Authenticator sowie Taschenlampe, Kompass, Sonnenauf- und -untergang im Hauptmenü.
15. **Wetter- und Warn-Cache** — DWD-Wetter- und Unwetterwarnungen inklusive Cell Broadcast, lokal zwischengespeichert.

Die vollständige Spezifikation steht in [docs/SPEC.md](docs/SPEC.md).

## Repository-Layout

```text
README.md                 Projektüberblick
LICENSE                   Unlicense
docs/SPEC.md              Pflicht-Features und Designvorgaben
docs/ARCHITECTURE.md      Blood-first-Architektur und Host-Brücke
docs/ROADMAP.md           Phasenplan ab Phase 0
host-android/             dünne Android-Host-APK (Hardware-Brücke)
apps/                     geplante Blood-Module (wasm32 + ui.web)
```

## Dokumentation

- [docs/SPEC.md](docs/SPEC.md) — verbindliche Feature- und Designvorgaben
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — ABI-Grenze, Host-APK, WASM-Module, Theme
- [docs/ROADMAP.md](docs/ROADMAP.md) — Phase 0 (Geräteprüfung) bis Phase 1 (T9-Launcher, Host-Brücke, Telefonie/SMS) und die folgenden Feature-Phasen
- [host-android/README.md](host-android/README.md) — Rolle der Host-APK
- [apps/README.md](apps/README.md) — geplante Blood-Module

## Nächster Schritt

Phase 0 am Gerät: `adb shell getprop ro.product.cpu.abilist`, ROM-Entscheidung (bereinigtes Stock vs. LineageOS/GSI) und Prüfung der Blood-Toolchain (`wasm32`, `ui.web`, optional `android-arm64`). Danach Phase 1: monochromer T9-Launcher, Blood-WASM-Host-Brücke, Telefonie und SMS.

## Lizenz

[Unlicense](LICENSE) — Public Domain.
