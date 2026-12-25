# Principles: Analog VU Ballistics Meter

- **A reference dataset, then code.** The timings live in `ref/reference_meters.json` and a test holds the library to them (`test/smoke.test.mjs`).
- **Physics is a pure module.** `js/ballistics.js` has no DOM, so Node can test the needle.
- **Every preset says where it came from.** Each entry carries `source` and `notes`.
- **Measured from PCM** once audio runs. Exception: before the first click the needles show a simulated -18 dBFS (`js/app.js:380-382`).
- **Autonomous.** No framework, no dependency, no network.
