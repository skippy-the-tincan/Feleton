# Feleton — Spezifikation

Quelle der Wahrheit für Pflicht-Features und Designvorgaben. Stand der Sammlung: 23.12.2026.

Ziel: Ein CAT S22 Flip (Klapphandy, Android 11 Go Edition, 32-Bit `armeabi-v7a`, 2 GB RAM, T9-Hardware-Tastatur und kleiner Touchscreen) mit einem eigenen, auf das Wesentliche reduzierten Custom Interface ausstatten. Optional neu flashen, sobald die ROM-Entscheidung in Phase 0 getroffen ist.

Hardware-Ziel im Überblick: Qualcomm QM215, 2 GB RAM, 16 GB Speicher, 2,8"-Display, physische T9-Tastatur, dedizierte seitliche PTT-Taste, Stock-Android 11 Go als 32-Bit `armeabi-v7a`.

## Pflicht-Features

### 1. T9-Bedienung

Vollständige Bedienung und Texteingabe über die physische T9-Tastatur und die Pfeil-/OK-Tasten. Jede Kernfunktion muss ohne Touchscreen erreichbar sein. Touch bleibt ergänzend erlaubt.

### 2. Telefonieren

Klassische Telefonie und SMS sauber im Custom Interface eingebunden: Anrufe annehmen, tätigen und beenden; SMS lesen, schreiben und senden. Die Android-Telefonie- und SMS-Stacks bleiben die Systemquelle; Feleton stellt die Oberfläche und die T9-Bedienung.

### 3. MeshCore / Meshtastic-Betrieb

Anbindung an LoRa-Mesh-Nodes per Bluetooth oder USB-OTG für Textnachrichten und Status. Das S22 ist das Bedienteil; die LoRa-Funkstrecke liegt auf dem gekoppelten Node.

### 4. Offline-KI mit `tinyvoice de`

Lokale KI-Funktion und Offline-Sprachausgabe sowie Spracheingabe über `tinyvoice de`.

Hardware-Hinweis: Auf dem CAT S22 Flip mit 2 GB RAM und 32-Bit-Android ist das sehr eng. Zu prüfen sind ein extrem kleines Modell auf dem Gerät oder Offloading ins eigene Netz bzw. auf den Mac/Heimserver per Tailscale.

### 5. Offline-Wikipedia (`.zim`)

Lokaler `.zim`-Reader über **Kiwix** für Wikipedia, Wikivoyage, medizinische Nachschlagewerke und weitere ZIM-Bestände, komplett ohne Internet. Die `.zim`-Dateien liegen lokal (interner Speicher oder microSD).

### 6. Reticulum (RNS)

Dezentraler, verschlüsselter Netzwerk-Stack für niedrige Bandbreiten, z. B. über LoRa, WLAN und Packet Radio. Nutzbar z. B. mit **Sideband** (Messaging und Sprachnachrichten über LXMF).

### 7. Tailscale (und die Frage: Tailscale über Reticulum?)

- **Tailscale über Reticulum geht praktisch nicht.** Tailscale baut auf IP/UDP (WireGuard) plus HTTPS-Koordinationsserver auf. Reticulum ist absichtlich ohne IP und für extrem schmale, verzögerungstolerante Funkstrecken entworfen (oft wenige hundert Bit/s).
- **Umgekehrt geht es problemlos: Reticulum über Tailscale.** Reticulum wird über bestehende IP-/Tailscale-Verbindungen getunnelt und läuft lokal bzw. offline über LoRa oder WLAN-Mesh weiter.

Vorgesehene Nutzung: Tailscale als IP-Overlay zum Heimnetz; Reticulum als Mesh- und Delay-tolerant-Stack, bei Bedarf über Tailscale getragen.

### 8. PTT-Sprachnachrichten im Netzwerk

Push-to-Talk bzw. Sprachnachrichten im eigenen Netz. Auf dem CAT S22 Flip besonders relevant, weil das Gerät eine **dedizierte seitliche PTT-Taste** hat.

Technische Wege (Auswahl, nicht exklusiv):

- Reticulum / Sideband / LXMF im Mesh
- Mumble, Zello oder ein lokaler PTT-Dienst über Tailscale/WLAN

Die seitliche PTT-Taste muss vom Host an die aktive PTT-Sitzung geroutet werden.

### 9. SwitchBot-Temperatursensoren auslesen

Auslesen der eigenen SwitchBot-Sensoren auf zwei Wegen:

- **Lokal per Bluetooth Low Energy**, direkt aus den **BLE-Advertising-Paketen**, ohne Cloud
- **Über die SwitchBot-API im WLAN**, wenn Cloud- bzw. Hub-Zugriff gewünscht und verfügbar ist

Der lokale BLE-Advertising-Pfad ist der Offline-Standard.

### 10. Offline-GPS-Navigation

Vollständige Navigation ohne Internet, z. B. über Offline-OpenStreetMap-Karten wie Organic Maps / OsmAnd oder eine eigene schlanke Vektorkarten-Ansicht. Kartenkontraste folgen der Designvorgabe: Helligkeit, Symbole und Text, keine Rot-gegen-Grün-Semantik.

### 11. NOAA Space Weather

Anzeige aktueller Weltraumwetter-Daten der **NOAA SWPC**, mindestens:

- Kp-Index
- geomagnetische Sturm-Skala **G1 bis G5**
- Radio-Blackout-**R-Skala**
- Solar Flux

Die letzte erfolgreiche Abfrage wird **offline gecacht** und ohne Netz weiter angezeigt, klar als Cache gekennzeichnet.

### 12. Sprachnotizen / Diktier-Schnellstart

Ein Tastendruck für kurze Offline-Sprachmemos. Bei Netzverbindung können die Memos automatisch synchronisieren bzw. weitergeleitet werden. Aufnahme muss offline funktionieren; Sync ist nachgelagert.

### 13. Offline-Bibel und Notizen

Schlanke lokale Textdatenbank mit schneller T9-Suche. Bibeltext und eigene Notizen liegen lokal, ohne Netzpflicht.

### 14. Offline-2FA (TOTP) und Feld-Werkzeuge

- Lokaler **TOTP**-Authenticator (Offline-2FA), Geheimnisse nur auf dem Gerät
- **Taschenlampe**
- **Kompass**
- **Sonnenaufgangs- und Sonnenuntergangszeiten**

Diese Feld-Werkzeuge sitzen direkt im Hauptmenü.

### 15. Wetter- und Warn-Cache

**DWD**-Wetter- und Unwetterwarnungen, inklusive **Cell Broadcast**, lokal zwischengespeichert. Ohne Netz bleibt der letzte Stand lesbar, mit Zeitpunkt der letzten Aktualisierung.

## Architektur-Prinzip: Blood-first

- **Kernidee:** Alle eigenen Apps und Oberflächen möglichst in **Blood** schreiben, damit sie extrem klein bleiben und die knappen 16 GB Speicher und 2 GB RAM des CAT S22 Flip kaum belasten.
- **Umsetzung auf 32-Bit-Android (`armeabi-v7a`):** Genau **eine** winzige Android-Host-APK (dünne Hardware-Brücke für Telefonie, BLE/SwitchBot/LoRa, GPS, Mikrofon, seitliche PTT-Taste und Dateisystem). Darin laufen alle in Blood geschriebenen Apps als ultrakompakte **WebAssembly-Module (`wasm32` + `ui.web`)**.
- **Umsetzung falls 64-Bit-ROM/GSI möglich:** Direkte native `android-arm64`-Builds in Blood.

Blood baut für Android derzeit nur 64-Bit (`android-arm64`). Stock-Android 11 Go auf dem S22 läuft als 32-Bit (`armeabi-v7a`). Deshalb ist der WASM-Host der Stock-Pfad. Ein direkter nativer Kotlin/Java-Launcher bleibt nur als Notnagel für maximale Hardware-Nähe, falls der WASM-Host einzelne Brücken nicht tragen kann; die App-Logik bleibt Blood-first.

## Design-Vorgabe

- **Stil:** Minimalistisch, streng **monochrom**.
- **Farbe:** Wählbar in **Blau, Grün oder Rot** auf **dunklem Hintergrund**. Eine Akzentfarbe, keine zweite Signalfarbe.
- **Farbsehschwäche:** Niemals Rot gegen Grün als Status- oder Kartenkontrast einsetzen. Klare **Helligkeitskontraste**, **Symbole** und **Text** nutzen.

## Technischer Stand und offene Punkte

- **Blood-Compiler:** Die Spezifikation nennt Blood `0.0.21`. Vor Phase 1 ist die tatsächlich verfügbare Toolchain zu prüfen (`blood`, `wasm32` / `wasm-ld`, `ui.web`; optional `android-arm64` plus NDK).
- **32-Bit-Grenze beim S22:** Stock Android 11 Go läuft als 32-Bit (`armeabi-v7a`). Blood baut für Android nur 64-Bit (`android-arm64`). Wege:
  - Minimale Android-Launcher-/WebView-APK (Kotlin/Java), die ein in Blood nach WebAssembly (`wasm32` + `ui.web`) gebautes Interface anzeigt.
  - Oder direkter nativer Kotlin/Java-Launcher für maximale Hardware-Nähe (Telefonie, BLE-SwitchBot, PTT-Taste, T9-Keycodes, 2 GB RAM) — nur falls der WASM-Host eine Brücke nicht tragen kann.
- **Nächster Schritt (Phase 0):** Am Gerät per `adb shell getprop ro.product.cpu.abilist` die genaue ABI prüfen, klären welches Basis-ROM geflasht werden soll (bereinigtes Stock vs. LineageOS/GSI), und entscheiden, welche Features direkt auf dem S22 laufen und welche bei Bedarf über Tailscale an einen Heimknoten andocken.

## Nicht-Ziele dieser Spezifikation

- Kein vollständiger Ersatz aller Android-Systemdienste in Phase 1.
- Kein Tailscale-Transport über Reticulum.
- Keine Cloud-Pflicht für SwitchBot, Kiwix, TOTP, Bibel/Notizen oder Offline-Karten.
