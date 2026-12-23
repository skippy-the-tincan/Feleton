# host-android

Dünne Android-Host-APK für Feleton. Noch ohne Implementierung; Phase 1 beginnt hier.

## Rolle

Genau **eine** APK auf dem CAT S22 Flip. Sie ist die Hardware-Brücke, nicht die App-Suite.

Auf Stock Android 11 Go ist das Gerät 32-Bit (`armeabi-v7a`). Die APK muss auf dieser ABI laufen. Blood-Apps kommen als `wasm32` + `ui.web` in diese APK, nicht als native `android-arm64`-Bibliotheken.

## Verantwortlichkeiten

- Telephony und SMS
- Routing der T9-Keycodes, Pfeil- und OK-Tasten
- seitliche PTT-Taste
- BLE für SwitchBot (Advertising) und LoRa MeshCore/Meshtastic
- USB-OTG zu LoRa-Nodes, falls genutzt
- GPS
- Audio und Mikrofon
- lokaler Speicher inklusive microSD
- Laden und Anzeigen der Blood-WASM-Module
- monochromes Fallback, falls ein Modul nicht startet

Fach-UI und Feature-Logik gehören nach `apps/`.

## Nicht in diesem Ordner

- Blood-Quellen der einzelnen Features
- `.zim`-Archive, Kartenpakete, Sprachmodelle

Siehe [docs/ARCHITECTURE.md](../docs/ARCHITECTURE.md).
