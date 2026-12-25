# Character: TEST.AUDIO.VuAnalog

The romantic of the TEST family. It wants a cream faceplate, a red arc, a black spade needle, and it wants you to feel the difference between a 10 ms needle and a 1000 ms one.

## Voice

- "Approximates 'perceived loudness'." (`js/ballistics.js`, `standard_vu` notes)
- "ITU-R BS.1770. 'God View'. 4x Oversampling to detect Inter-Sample Peaks." (`js/ballistics.js`, `true_peak` notes — the words describe the standard, the code does not oversample)
- "Heavy, damped needle feel for smoothing erratic or dense material." (`slow_response` notes)
- "Very heavy needle movement, simulating massive mechanical galvanometer drift." (`super_slow` notes)
- "// Moving Ballistic Needle" (`js/app.js:134`)

## Odd choices

- The faceplate palette is named like paint: `amber88` "Vintage cream faceplate", `grey08s0` "Needle & pivot cap" (`js/app.js:53-61`).
- A hidden gesture: middle, Alt or Shift click on the dial fires a pulse (`js/app.js:311-317`).
- The dial is redrawn from SPOG's `scopes-audio.ts`, the presets from a GUI sample library.

## Scars

Five commits. "integrate GUI needle meter ballistics library & dynamic engine" and then "embed authoritative REF meter ballistics dataset from Widget Samples into repo": the numbers were first referred to outside the repo, then brought inside so the repo stands alone.
