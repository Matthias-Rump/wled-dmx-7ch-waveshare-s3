# WLED 16.0.1 – 7-channel DMX fixture mode + wired DMX fixes (Waveshare ESP32-S3-RS485)

Patches for [WLED](https://github.com/wled/WLED) 16.0.1 that turn an LED strip into a
simple DMX fixture that DJ lighting software and lighting desks can drive like any
other light. Tested with **SoundSwitch** (Denon Prime 4 / SoundSwitch Control One)
over a **wired DMX cable** on a **Waveshare ESP32-S3-RS485** board.

*Deutsche Kurzfassung: siehe [README_de.md](README_de.md).*

## What's in here

| Patch | What it does | Upstream-worthy? |
|---|---|---|
| `0001` | **Bug fix:** RX/TX pin keys of wired DMX input are swapped in `cfg.json` | yes |
| `0002` | **Bug fix:** boot loop if the DMX driver cannot be installed | yes |
| `0003` | **New DMX mode 11:** Dimmer / Strobe / R / G / B / W / FX (7 channels) | feature |
| `0004` | Optional diagnostics for wired DMX input in `/json/info` | debugging aid |
| `0005` | **AudioReactive:** support for the ES7210 microphone ADC (onboard mics of the Waveshare board) | feature |

Details for every patch: [PATCHES.md](PATCHES.md).

## The 7-channel mode

Select *Config → Sync Interfaces → DMX mode → "Dimmer+Strobe+RGBW+FX (7ch)"*.

| Channel | Function | Values |
|---|---|---|
| 1 | Dimmer | 0–255, applied immediately (no fade) |
| 2 | Strobe | 0–9 off, 10–255 ≈ 1–15 Hz (flash ≈ 30 ms) |
| 3 | Red | 0–255 |
| 4 | Green | 0–255 |
| 5 | Blue | 0–255 |
| 6 | White | 0–255 (ignored on RGB strips) |
| 7 | FX | 0 = static colour from ch 3–6 · 1–250 = WLED preset with that ID |

* Presets are applied only when channel 7 **changes**, so you can still use the WLED UI
  as long as the desk doesn't move that channel.
* While a preset runs, a **non-zero RGBW** value replaces the primary colour of the
  effect (e.g. let SoundSwitch colour a chase effect). **RGBW = 0** keeps the preset's
  own colours.
* The strobe runs independently of the DMX frame rate and stops 2 s after the last
  DMX frame.
* Works with wired DMX, E1.31 (sACN) and Art-Net.

In SoundSwitch create a custom fixture with exactly these 7 channels
(ch 2 = strobe, ch 7 = "macro/preset") and patch it to the WLED start address.

## Ready-made firmware

`firmware/WLED-16.0.1-dmx7ch_ESP32-S3_16MB_opi.bin` – all five patches plus the AudioReactive usermod, built from
the WLED `esp32s3dev_16MB_opi` environment (ESP32-S3, 16 MB flash, 8 MB OPI PSRAM),
e.g. the Waveshare ESP32-S3-RS485 (N16R8). SHA-256 in `firmware/SHA256SUMS.txt`.

This is an **app image** (not a factory image):

* **Already running WLED 16.x:** open `http://<wled-ip>/update` and upload the file.
  Settings are kept.
* **Fresh board / boot loop:** [install.wled.me](https://install.wled.me) → *Custom*
  → choose this file (ESP32-S3, 16 MB, QIO). Do **not** use a factory image (offset
  0x0) there – the installer writes its own bootloader and the board boot-loops.

## Waveshare ESP32-S3-RS485 – working settings

The board is poorly documented. This is what worked:

| Function | GPIO | Notes |
|---|---|---|
| LED data | **2** (or 16) | level-shifted to 5 V |
| RS485 RX (RO) | **18** | |
| RS485 TX (DI) | **17** | |
| RS485 DE/RE | **21** | driven by the ESP; **LOW = receive** |
| LED GND switch | **6** | set as *Relay* pin in WLED (active high) |

* **VOUT− is not plain ground.** It is a low-side switch controlled by GPIO 6. Without
  the relay pin configured the strip stays dark or flickers.
* **120 Ω termination:** set the jumper to "120R" if the board is the last device on
  the DMX line.
* **A/B polarity:** XLR pin 2 = Data− (B), pin 3 = Data+ (A). If the diagnostics show
  only errors / break-like bytes (`0xFE`), swap A and B.
* RS485 is galvanically isolated (2Pai π131M31) – no shared ground with the DMX
  source is needed.
* In WLED: *Sync Interfaces → Wired DMX Input*: RX 18, TX 17, Enable 21, port 2.
  Set the pins **in the settings page**. If you write `cfg.json` by hand on an
  unpatched WLED, see the bug fixed by patch 0001.

Example config snippet: [examples/cfg-dmx-snippet.json](examples/cfg-dmx-snippet.json).

## Onboard microphones / AudioReactive (patch 0005)

The board has two microphones on an **ES7210** ADC, which stock WLED AudioReactive does not
support (it needs I2C setup before it sends I2S data). Patch 0005 adds it as mic type **ES7210**.

Settings that work on the Waveshare ESP32-S3-RS485-WLED:

* *Config → Usermods → global I2C pins:* **SDA 15, SCL 14**
* *AudioReactive:* enabled, type **ES7210**, I2S SD **10**, WS **45**, SCK **9**, MCLK **7**
* AGC on; adjust *Gain* / *Squelch* to taste

Pins are taken from Waveshare's own example code. The 3.5 mm jack on the board is an **output**
(speaker / line out), not a line input.

## Diagnostics (patch 0004)

`http://<wled-ip>/json/info` contains a field `dmxin`, e.g.

```
port=2 rx=18 tx=17 en=21 stage=3 conn=1 ok=5072 err=0 timeout=4 lastErr=0 lastSize=513 ch1-8=163,92,255,127,0,0,0,0
```

* `stage`: 3 = receiving, 2 = driver install failed, 1 = task started,
  −1 invalid port, −2 pins already in use, −3 pins not set
* `ok` rising, `err` = 0 → clean signal · `err` rising → polarity / wiring /
  termination · only `timeout` rising → nothing arrives on the RX pin

## Build it yourself

```bash
git clone --branch v16.0.1 https://github.com/wled/WLED.git
cd WLED
git am /path/to/patches/000*.patch      # or: git apply patches/all-in-one_wled-16.0.1-dmx7ch.patch
pio run -e esp32s3dev_16MB_opi         # AudioReactive: custom_usermods = audioreactive
```

Any ESP32 environment with `-D WLED_ENABLE_DMX_INPUT` works for wired input; the 7-channel
mode itself also works over E1.31/Art-Net on every WLED build.

## License

WLED is licensed under the EUPL v1.2 or later (see `LICENSE`). These patches and the
firmware built from them are distributed under the same license. Not affiliated with
the WLED project, Waveshare or SoundSwitch/inMusic.
