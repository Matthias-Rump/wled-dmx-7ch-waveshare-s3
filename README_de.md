# WLED 16.0.1 – 7-Kanal-DMX-Modus + Korrekturen für kabelgebundenes DMX (Waveshare ESP32-S3-RS485)

Erweiterung für [WLED](https://github.com/wled/WLED) 16.0.1: Ein LED-Streifen wird zu
einem einfachen DMX-Gerät, das DJ-Lichtsoftware und Lichtpulte wie jede andere Lampe
ansteuern. Getestet mit **SoundSwitch** (Denon Prime 4, SoundSwitch Control One) über
ein **DMX-Kabel** an einem **Waveshare ESP32-S3-RS485**.

Ausführliche englische Beschreibung: [README.md](README.md) · Patches: [PATCHES.md](PATCHES.md)

## Kanalbelegung (Modus „Dimmer+Strobe+RGBW+FX (7ch)“)

| Kanal | Funktion | Werte |
|---|---|---|
| 1 | Dimmer | 0–255, folgt sofort |
| 2 | Strobe | 0–9 aus, 10–255 ≈ 1–15 Blitze pro Sekunde |
| 3–6 | Rot, Grün, Blau, Weiß | 0–255 |
| 7 | FX | 0 = feste Farbe aus Kanal 3–6, 1–250 = WLED-Preset mit dieser Nummer |

Läuft ein Preset und stehen R/G/B/W auf 0, behält es seine eigenen Farben. Ist einer der
Farbkanäle über 0, färbt diese Farbe den Effekt ein.

## Enthaltene Korrekturen

* **RX/TX vertauscht:** WLED 16.0.1 speichert und liest die DMX-Pins in `cfg.json` über
  Kreuz. Wer die Konfiguration nicht über die Einstellungsseite setzt, empfängt nichts.
* **Neustart-Schleife:** Schlägt der Start des DMX-Treibers fehl, stürzt WLED ab und
  startet alle 3 Sekunden neu. Jetzt läuft WLED dann einfach ohne DMX weiter.

## Waveshare ESP32-S3-RS485

LED-Daten GPIO 2 · RS485 RX 18 / TX 17 / DE-RE 21 (LOW = Empfang) · **GPIO 6 als
Relais-Pin**, weil VOUT− ein geschalteter Minus-Ausgang ist · Jumper „120R“ setzen,
wenn das Board am Ende der DMX-Leitung hängt.

## Firmware aufspielen

`firmware/WLED-16.0.1-dmx7ch_ESP32-S3_16MB_opi.bin` ist ein App-Image: bei laufendem
WLED über `http://<IP>/update`, sonst über install.wled.me → Custom. Kein Factory-Image
im Installer verwenden, sonst Bootschleife.

Lizenz: EUPL 1.2 wie WLED. Kein offizielles Projekt von WLED, Waveshare oder SoundSwitch.
