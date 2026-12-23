# Feleton — Architektur

Blood-first-Plan für das CAT S22 Flip. Verbindliche Features: [SPEC.md](SPEC.md). Phasen: [ROADMAP.md](ROADMAP.md).

## Leitplanken

- Eine Host-APK, viele Blood-Module.
- Hardware und Android-Berechtigungen liegen im Host. Fachlogik und UI liegen in Blood.
- Stock-Gerät: 32-Bit `armeabi-v7a`, 2 GB RAM, 16 GB Speicher. Jede Schicht muss klein bleiben.
- UI: eine monochrome Akzentfarbe auf Schwarz, Status nie über Rot-gegen-Grün.

## ABI-Grenze: `armeabi-v7a` gegen Blood `android-arm64`

Stock Android 11 Go auf dem CAT S22 Flip läuft als 32-Bit. Die Prozess-ABI ist `armeabi-v7a`. Native Bibliotheken müssen zu dieser ABI passen.

Blood kennt für Android derzeit nur:

| Blood-Target | Triple | Rolle für Feleton |
| --- | --- | --- |
| `android-arm64` | `aarch64-unknown-linux-android28` | natives Android, nur 64-Bit |
| `wasm32` | `wasm32-unknown-unknown` | WebAssembly für den Host |
| `wasm32-wasi` | `wasm32-wasip1` | optional, nicht der UI-Pfad |

Es gibt kein Blood-Target `android-arm` / `armeabi-v7a`. Ein natives Blood-Binary für `android-arm64` lässt sich auf Stock-S22 nicht laden.

Phase 0 prüft die ABI am Gerät:

```sh
adb shell getprop ro.product.cpu.abilist
adb shell getprop ro.product.cpu.abi
```

Erwartet auf Stock: `armeabi-v7a` (ggf. plus `armeabi`). `arm64-v8a` in der Liste wäre das Signal für den optionalen nativen Pfad.

## Stock-Architektur: eine Host-APK plus Blood-WASM

```text
┌─────────────────────────────────────────────────────────┐
│ CAT S22 Flip  ·  Android 11 Go  ·  armeabi-v7a          │
│                                                         │
│  host-android  (eine APK, 32-Bit-fähig)                 │
│  ┌───────────────────────────────────────────────────┐  │
│  │ Hardware-Brücke                                   │  │
│  │ Telephony/SMS · T9 · PTT · BLE · GPS · Audio      │  │
│  │ lokaler Speicher · Berechtigungen · Key-Routing   │  │
│  └─────────────────────────┬─────────────────────────┘  │
│                            │ schmale Bridge-API         │
│  ┌─────────────────────────▼─────────────────────────┐  │
│  │ WASM-Laufzeit + ui.web                            │  │
│  │ Blood-Module: Launcher, Telefon, SMS, …           │  │
│  │ Theme: eine Akzentfarbe auf Schwarz               │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Host-APK (`host-android/`)

Die APK bleibt dünn:

- startet als Launcher / Home-Ersatz, soweit das ROM das zulässt
- lädt Blood-Module als `wasm32` plus `ui.web`-Assets
- stellt eine **kleine, versionierte Bridge-API** bereit (Aufrufe und Events)
- hält keine Fach-UI außer einem minimalen Fallback, falls ein Modul nicht lädt
- wird für `armeabi-v7a` gebaut; 64-Bit-only-`.so`-Dateien sind auf Stock unzulässig

Als Laufzeit kommt eine WebView bzw. ein vergleichbarer WASM-fähiger Android-Container in Frage. Entscheidend ist: WASM ausführen, `ui.web` zeichnen, T9- und PTT-Events in die Module geben, Bridge-Aufrufe an Android weiterreichen.

### Blood-Module (`apps/`)

Jedes Feature ist ein eigenes Blood-Paket oder ein klar geschnittenes Modul:

- Build: `blood build --target wasm32` (Alias für `wasm32-unknown-unknown`), UI über `ui.web`
- Ausgabe: `.wasm` plus die von `ui.web` benötigten Host-Assets
- keine direkte Android-API; Hardware nur über die Bridge
- gemeinsames Theme- und T9-Fokusmodell, damit Module sich gleich anfühlen

Vorgesehene Module: siehe [apps/README.md](../apps/README.md).

### Optionaler nativer Pfad (`android-arm64`)

Wenn Phase 0 ein 64-Bit-ROM oder eine GSI bestätigt (`arm64-v8a` lauffähig):

- dieselben Blood-Pakete zusätzlich für `--target android-arm64` bauen
- Host kann schrumpfen oder durch native Blood-Oberflächen ersetzt werden
- Bridge-API bleibt die fachliche Grenze, damit WASM- und Native-Builds dieselben Fähigkeiten sehen

Der WASM-Pfad bleibt der Referenzpfad, solange Stock-32-Bit das Zielgerät ist. Native Builds sind ein zweites Artefakt, kein Ersatz der Spezifikation.

## Hardware-Brücke des Hosts

Der Host besitzt die Android-Berechtigungen und die Geräte-APIs. Blood-Module fordern Fähigkeiten an; der Host führt sie aus und liefert Ergebnisse bzw. Events zurück.

| Domäne | Host-Verantwortung | Typische Consumer-Module |
| --- | --- | --- |
| Telephony / SMS | Anrufsteuerung, Anrufzustand, SMS senden/empfangen, Standard-Dialer/SMS-Rollen soweit nötig | `phone`, `sms` |
| T9-Keycodes | physische Tasten, Pfeile, OK, Softkeys; Fokus und Texteingabe an das aktive Modul | `launcher` und alle UI-Module |
| seitliche PTT-Taste | Key-Down/Key-Up der dedizierten PTT-Taste, auch bei geschlossenem Fokus-Menü soweit das OS es erlaubt | `ptt`, `voice-memos` |
| BLE | Scan und Advertising-Empfang für SwitchBot; GATT/SPP-Kopplung zu MeshCore-/Meshtastic-Nodes | `switchbot`, `mesh` |
| USB-OTG | serielle bzw. USB-Anbindung an LoRa-Nodes, falls Bluetooth nicht genutzt wird | `mesh` |
| GPS | Standort, Genauigkeit, Provider-Status | `maps`, `field` (Kompass/Sonne) |
| Audio / Mikrofon | Aufnahme, Wiedergabe, PTT-Audiofokus | `ptt`, `voice-memos`, `tinyvoice` |
| lokaler Speicher | App-Dateien, microSD, `.zim`, Kartenkacheln, Caches, TOTP-Geheimnisse | fast alle Module |
| Sensoren / Licht | Kompass, Taschenlampe (Kamera-LED) | `field` |
| Netz / Overlay | Erreichbarkeit, optional Tailscale-Status; kein eigener VPN-Stack im Host in Phase 1 | `reticulum`, `weather`, `swpc` |

### Bridge-Regeln

- Die Bridge ist klein und explizit. Kein Durchreichen beliebiger Android-Intents an WASM.
- Events sind einseitig vom Host (Taste, eingehende SMS, BLE-Advertisement, GPS-Fix).
- Geheimnisse (TOTP, Tailscale-Keys) bleiben im geschützten lokalen Speicher des Hosts bzw. des Modul-Stores, nie in Logs.
- Schwere Leser (Kiwix-`.zim`, Karten) dürfen Dateien streamen; sie laden keine kompletten Archive in den 2-GB-RAM.
- USB-OTG und BLE für LoRa sind Host-I/O. Mesh-Protokollzustand darf im Blood-Modul oder in einem gekoppelten Node liegen.

### Was der Host nicht tut

- keine zweite App-Suite neben Blood
- keine Cloud-Pflicht für SwitchBot, Karten, Kiwix, TOTP
- kein Tailscale-über-Reticulum
- keine Fachentscheidung, welche Farbe „gut“ oder „schlecht“ bedeutet — das Theme liefert nur Tokens, Status kommt als Text, Symbol und Helligkeit

## Monochromes Theme-System

Ein gemeinsames Token-Set für Host-Fallback und alle `ui.web`-Module.

### Flächen

| Token | Wert |
| --- | --- |
| `bg` | Schwarz (`#000000`) |
| `fg` | heller Ton der gewählten Akzentfarbe, hoher Luminanzkontrast zu `bg` |
| `fg-muted` | derselbe Farbton, geringere Helligkeit — nur für Sekundärtext, nie als einziger Statuscode |
| `accent` | genau eine wählbare Farbe: Blau, Grün oder Rot |
| `line` | Akzent oder `fg`, 1 px, für Fokus und Trennung |

Es gibt keine zweite Signalfarbe. Ein grünes Theme malt keine roten Warnflächen; ein rotes Theme malt keine grünen „OK“-Flächen.

### Status ohne Rot-gegen-Grün

Verbindlich, auch bei Rot-Grün-Sehschwäche:

- Status immer als **Text** (`OK`, `CACHE`, `G3`, `KEIN FIX`) plus **Symbol** (Form, nicht nur Farbe)
- Kontrast über **Helligkeit** (gefüllt / leer, hell / dunkel), nicht über Farbtonpaare
- Karten: Wege, Wasser, Warngebiete über Strichstärke, Schraffur, Beschriftung und Helligkeit
- Der gewählte Akzent darf Flächen tönen; er darf nicht die einzige Unterscheidung zweier Zustände sein

### Theme-Wahl

- Einstellung: `blau` | `gruen` | `rot`
- Default bis zur ersten Wahl: ein Akzent, der auf dem 2,8"-TFT bei Sonnenlicht lesbar bleibt (in Phase 1 am Gerät prüfen)
- Theme gilt für Launcher, Telefonie, Karten, Wetter und Space Weather gleichermaßen

## Modul- und Datenfluss (Phase-1-Schnitt)

Phase 1 braucht nur diesen Schnitt; spätere Module hängen sich an dieselbe Bridge.

```text
T9 / PTT / Touch
        │
        ▼
   host-android  ──Events──►  launcher.wasm (ui.web)
        ▲                         │
        │ Bridge-Calls            │ startet
        │                         ▼
        └──────────────  phone.wasm / sms.wasm
                              │
                              ▼
                     Android Telephony / SMS
```

Spätere Module (`mesh`, `kiwix`, `reticulum`, `switchbot`, …) nutzen dieselbe Event- und Call-Richtung. Große optionale Laufzeiten (Kiwix-Engine, Reticulum, `tinyvoice de`) werden erst geladen, wenn das Modul geöffnet wird.

## Ressourcen

- 2 GB RAM: ein sichtbares Modul, Host, ein Audio- oder BLE-Pfad. Kein paralleles Vorladen aller Features.
- 16 GB intern: System plus Host plus kleine WASM-Module. `.zim`, Karten und Sprachmodelle gehören auf microSD, sobald sie die Systempartition belasten.
- WASM-Module einzeln austauschbar halten, damit ein Feature-Update nicht die Host-APK neu bauen muss, außer die Bridge-Version steigt.

## Offene Architekturentscheidungen (Phase 0)

1. Bestätigte ABI und gewähltes ROM (Stock bereinigt vs. LineageOS/GSI).
2. Konkrete WASM-Laufzeit im Host (WebView-Stand auf Android 11 Go).
3. Welche Features lokal auf dem S22 laufen und welche per Tailscale an einen Heimknoten andocken — besonders `tinyvoice de` und schwere Kartenaufbereitung.
4. Ob Sideband, Kiwix oder Organic Maps als externe Helfer angebunden oder durch Blood-Module ersetzt werden. Die Spezifikation verlangt die Fähigkeit, nicht eine bestimmte Fremd-APK.
