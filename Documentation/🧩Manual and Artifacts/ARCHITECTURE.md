# Architecture: Analog VU Ballistics Meter (`TEST.AUDIO.VuAnalog`)

One static page, Canvas 2D, ES modules, no build.

## Parts

| Part | File | Holds |
|---|---|---|
| Page | `index.html` | toolbar, ballistics menu, canvas, readouts |
| Audio and drawing | `js/app.js` | sources, graph, dial renderer, frame loop |
| Needle physics | `js/ballistics.js` | 15 presets and `BallisticsEngine` |
| Reference | `ref/reference_meters.json` | authoritative meter definitions, used by tests |

## Flow

`source → masterGain → splitter → analyserL/R → RMS dBFS → BallisticsEngine (one per channel) → needle angle`.

The engine has three states: attack toward a higher target, hold, release toward a lower target (`js/ballistics.js:271-325`).
