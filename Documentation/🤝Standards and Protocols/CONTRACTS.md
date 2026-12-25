# Contracts: TEST.AUDIO.VuAnalog

## Launcher manifest (`display.json`)

| Field | Value |
|---|---|
| `name` | `Analog VU Ballistics Meter` |
| `group` / `subGroup` | `Test & Measurement` / `Audio Scopes` |
| `app` | `APK:Softapps/TEST/TEST.AUDIO.VuAnalog/index.html` |
| `topic` | `APK.audio/Test/VuAnalog` |
| `autostart` | `false` |

WEB.OsApi in the monorepo reads it (`PODS/POD.THIN/WEB.OsApi/SRC/osapi/apps.py:83`, `:118`). The `topic` is a declaration only: the code holds no MQTT client.

## Browser inputs

| Input | Signal | Where |
|---|---|---|
| Tone | 1 kHz sine, gain `10^(-18/20)` | `js/app.js:190-207` |
| Music simulation | 220 Hz + 440 Hz, 0.5 Hz pan LFO | `js/app.js:209-243` |
| Microphone / file | `getUserMedia`, `createMediaElementSource` | `js/app.js:246-282` |
| Test pulse | 800 Hz triangle, -6 dBFS, 150 ms; also forces the raw level | `js/app.js:285-322`, `:383-386` |

## Module exports (`js/ballistics.js`)

| Export | Contract | Line |
|---|---|---|
| `REF_SOURCE` | `'ref/reference_meters.json'` | 6 |
| `BALLISTICS_LIBRARY` | 15 presets keyed by id (`standard_vu` … `compressor_gr`) | 8 |
| `BallisticsEngine` | `configure(preset)`, `reset()`, `update(rawDb, dtSeconds, nowMs)` → smoothed dBFS | 239 |

A preset holds `attack_ms`, `release_ms`, `dwell_time`, `hold_time`, `resting_point`, `standard`, `name`, `notes`, `source`; REF presets also hold `refId`, `block`, `domain`. The engine uses `resting_point` as a floor in dBFS (`:272-273`) and ignores `domain`. Hold is the larger of `hold_time` and `dwell_time` (`:297`). The time constant is the preset time divided by 2.2 (`:285`, `:311`), which reaches about 89 % in that time; the comments say 95 %.

## Meter contract (`js/app.js`)

| Rule | Value | Line |
|---|---|---|
| Level | RMS of 512 samples, floor -60 dBFS | 350-355, 378-379 |
| Scale | -20..+3 VU; `VU = dBFS + 18` | 71, 135 |
| Start state | -18 dBFS simulated until a click | 380-382 |

## Data file

`ref/reference_meters.json`: an OCA-style tree `Zoo_Metering_Needle_REF` with blocks `Averaging_Meters`, `Protection_Meters`, `Digital_Meters`, `Hardware_Scales_1`; each field has `type`, `label` (En, Fr, De, Es), `notes`, `domain`, `dynamics`, `cosmetics`. The page does not load it; the tests compare the library against it.

## Commands

`npm test`: six tests — manifest, files, REF blocks, REF timings against the library, VU rise, True Peak hold.

## What is not here

No HTTP route, port, environment variable, storage key, `postMessage`, MQTT traffic, shared contract from `/contracts`, or `describe()` call of the softapp SDK.

## External standards named

ANSI C16.5, DIN 45406, BS 4297, IEC 60268-10, ITU-R BS.1770, AES17 appear in preset text. The code implements their attack and release numbers only; it claims no conformance test.
