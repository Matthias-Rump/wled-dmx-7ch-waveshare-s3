# Patch descriptions

All patches are against WLED **v16.0.1** (commit `29b389d`) and created with
`git format-patch`. Apply them in order with `git am patches/000*.patch`.
`patches/all-in-one_wled-16.0.1-dmx7ch.patch` contains all five in one file.

---

## 0001 – DMX input: fix swapped RX/TX pin keys in cfg.json

**Files:** `wled00/cfg.cpp`

**Problem.** In 16.0.1 `deserializeConfig()` loads the JSON key `inputRxPin` into
`dmxInputTransmitPin` and `inputTxPin` into `dmxInputReceivePin`; `serializeConfig()`
writes them back the same crossed way. Through the settings page this cancels out, so
nobody notices. But anyone who

* edits `cfg.json`,
* posts `{"if":{"live":{"dmx":{"inputRxPin":18,...}}}}` to `/json/cfg`, or
* restores a hand-made config / uses a provisioning script

gets RX and TX swapped. Wired DMX input then silently receives nothing – no error,
no log line, `live` stays `false`.

**Fix.** New keys `rxPin` / `txPin` are written and read with the obvious meaning and
take precedence. The legacy keys are still read with their old (crossed) meaning, so
existing `cfg.json` files and backups keep working after an update; the next save
writes only the new keys.

**Reproduce on unpatched 16.0.1:** POST `inputRxPin: 18, inputTxPin: 17` → reboot →
the driver listens on GPIO 17.

---

## 0002 – DMX input: don't crash when the DMX driver cannot be installed

**Files:** `wled00/dmx_input.cpp`

**Problem.** If `dmx_driver_install()` fails, `dmxReceiverTask()` simply returns. A
FreeRTOS task function must never return – the ESP32 panics:

```
DMX port: 2
Error: Failed to install dmx driver
Guru Meditation Error: Core 0 panic'ed (IllegalInstruction). Exception was unhandled.
```

The device boot-loops every ~3 s, the web UI is unreachable and only a USB reflash
helps. WLED's boot-loop detection does not recover from it because the config stays
the same.

**Fix.** Call `vTaskDelete(NULL)` after a failed install, and also in the early
`instance == nullptr` exit. WLED keeps running without DMX input.

**How we hit it:** the RDM personality (`config.current_personality = DMXMode`) was
outside `1..personality_count` (a new DMX mode). Any other install failure ends the
same way.

---

## 0003 – DMX: add 7-channel mode Dimmer/Strobe/R/G/B/W/FX

**Files:** `wled00/const.h`, `wled00/e131.cpp`, `wled00/set.cpp`,
`wled00/fcn_declare.h`, `wled00/wled.cpp`, `wled00/dmx_input.cpp`,
`wled00/data/settings_sync.htm`

New `DMX_MODE_DSRGBWFX = 11`, selectable in *Sync Interfaces* as
"Dimmer+Strobe+RGBW+FX (7ch)".

| ch | function | behaviour |
|---|---|---|
| 1 | Dimmer | sets `bri` directly (`bri = briOld = briT`), no transition |
| 2 | Strobe | 0–9 off, 10–255 → 1.0–15.0 Hz, on-time min(30 ms, half period) |
| 3–6 | R, G, B, W | written to `seg.colors[0]` of all active segments without fade, `strip.trigger()` |
| 7 | FX | 0 → all active segments `FX_MODE_STATIC`; 1–250 → `applyPreset(n)` on change |

Implementation notes:

* Preset is applied only when ch 7 changes (`dmxDsLastFx`), so UI changes are not
  overridden every frame.
* RGBW is applied when ch 7 = 0 or when any of R/G/B/W > 0, so presets keep their own
  colours when the desk sends black.
* Colours are written directly instead of `Segment::setColor()` to avoid a colour
  transition (DMX already delivers the fade) and to avoid `stateChanged`, which would
  reset `currentPreset`.
* `handleDMXStrobe()` is called from the main loop and toggles
  `strip.setBrightness()`; it restores `bri` when the strobe channel drops below 10 or no
  DMX frame arrived for 2 s.
* `dmx_input.cpp`: personality 11 ("DIM_STROBE_RGBW_FX", footprint 7) is added to the
  RDM config, `personality_count` = 11, and `current_personality` is clamped. Without
  this, `dmx_driver_install()` rejects the config (→ crash fixed in 0002).
* No `realtimeLock()`: effects/presets keep running, like the existing *Preset* mode.

---

## 0004 – DMX input: optional diagnostics in /json/info

**Files:** `wled00/dmx_input.h`, `wled00/dmx_input.cpp`, `wled00/json.cpp`

Adds `"dmxin"` to `/json/info`:

```
port=2 rx=18 tx=17 en=21 stage=3 conn=1 ok=5072 err=0 timeout=4 lastErr=0 lastSize=513 ch1-8=163,92,255,127,0,0,0,0
```

Pins actually in use, init stage, counters of good / erroneous packets and receive
timeouts, last error, last packet size, channels 1–8. Lets you debug wired DMX from a
browser. On ESP32-S3 boards with native USB this matters: the USB serial port
disconnects on every reset, so the boot log with the DMX init messages is hard to
capture. Not intended for upstream as is.

---

## 0005 – AudioReactive: add ES7210 microphone ADC (dmType 7)

**Files:** `usermods/audioreactive/audio_source.h`, `usermods/audioreactive/audio_reactive.cpp`

The ES7210 (4-channel mic ADC, used e.g. on the Waveshare ESP32-S3-RS485-WLED and
ESP32-S3-AUDIO-Board) must be configured over I2C before it outputs I2S data, so the
generic I2S source cannot be used. New class `ES7210Source`:

* starts I2S first (ESP is master, MCLK = 256 × fs), because the ES7210 runs as slave and
  its DLL needs the clocks,
* then writes the register sequence from Espressif's `esp_codec_dev` driver (`es7210.c`):
  slave mode, MIC1 + MIC2 only (standard I2S, no TDM), 24-bit, mic bias 2.87 V,
  PGA ≈ 30 dB (`ES7210_MIC_GAIN`, overridable),
* reads MIC1 (left channel),
* uses WLED's global I2C pins; I2C address 0x40 (`ES7210_ADDR`, overridable).

Selectable as **"ES7210"** (type 7) in the AudioReactive settings.
Waveshare ESP32-S3-RS485-WLED: SD 10, WS 45, SCK 9, MCLK 7, I2C SDA 15 / SCL 14.
Verified on hardware: sound processing runs, levels follow ambient sound.
