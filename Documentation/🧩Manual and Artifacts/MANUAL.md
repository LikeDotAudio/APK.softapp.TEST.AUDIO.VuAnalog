# Manual: Analog VU Ballistics Meter

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

The page shows two needle meters. You can select 15 needle movements (ballistics) and compare them.

## Before you start

- Use a current browser with Web Audio and ES modules.
- For **Mic In**, use `localhost` or HTTPS and permit the microphone.

WARNING: Do not calibrate equipment with this page. It reads -2 VU on its own -18 dBFS tone.

## Start

1. Open `/APK:Softapps/TEST/TEST.AUDIO.VuAnalog/index.html`, or serve the folder.
2. Click the page. The 1 kHz tone starts.

## The screen

![The two meters with the 1 kHz tone](../%F0%9F%93%B8Shots/vu.png)

The picture shows the real page in headless Chrome with the tone selected. In a window of this shape, the ends of the scale are outside the faceplate.

| Part | Function |
|---|---|
| **∿ 1kHz Tone** | 1 kHz sine at -18 dBFS peak |
| **≋ Stereo Music Sim** | 220 Hz and 440 Hz with a slow left-right pan |
| **🎤 Mic In**, **📁 Load Audio** | Your own signal |
| **⚡ Test Pulse** | 150 ms burst at -6 dBFS |
| **GAIN** | -24 to +12 dB before the meters |
| **BALLISTICS** | Selects the needle movement. The badge shows attack, release and hold |
| **↺** | Resets needles and gain, then starts the tone |
| **×** | Does nothing |
| Readouts | dBFS and VU for each channel |

## Operate

1. Select a source.
2. Select a ballistics entry.
3. Press **⚡ Test Pulse**. Look at the rise and the fall of the needle.
4. As an alternative, middle-click a dial. Shift-click and Alt-click also work.
5. Press **↺** to return to the start state.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| Needle reads -2 VU on the tone | The code uses RMS (3 dB below the sine peak) and floors at the rest point | Use the readout only to compare movements |
| Needle never goes below -2 VU | Most presets have a rest point of -20 dBFS | Select a PPM, LUFS or True Peak entry for a lower floor |
| Needle stays at +3 with Compressor Gain Reduction | That preset has a rest point of 0 dBFS | Select a different entry |
| Right meter does not move with a microphone | A mono source drives only the left channel | Use a stereo source |
| Scale ends are cut | The faceplate is too square for the arc | Make the window wider and shorter |

## Limits

- LUFS entries change the needle speed only. There is no K-weighting.
- True Peak has no oversampling and receives an RMS value.
- All entries use the same -20 to +3 VU scale.
- The page sends no sound to the loudspeakers.
