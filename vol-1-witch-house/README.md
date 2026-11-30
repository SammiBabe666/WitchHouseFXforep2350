# WITCH HOUSE FX VOL. I
### EP–2350 FX‑MIC custom pack

The first pack: pitched‑down demons, cavernous ghosts, cursed radio and a metallic choir.

## Install

1. Connect the EP–2350 to your computer over USB‑C. The **fx-mic** disk appears.
2. Copy `config.json`, `1.wav`, `2.wav`, `3.wav` and `4.wav` from this folder to the root of the disk.
3. Eject the disk. The mic reloads with the pack.

## Orange button: effects

| Slot | Effect | Chain | Handle | Shake | LFO |
|---|---|---|---|---|---|
| 0 | **Dragged Demon** | `HARMONY` → `DIST` → `LOWPASS` | Drags the pitch down from 0.75 to 0.5 (an octave below) | Distortion burst (amount 16 → 36) | – |
| 1 | **Cavernous Ghost** | `HIGHPASS` → `REVERB` → `DELAY` | Delay feedback swells from 0.5 to 0.95 for near‑endless washes | Floods the reverb | – |
| 2 | **Haunted Radio** | `HIGHPASS` → `LOWPASS` → `RING` → `DIST` | Sweeps the ring‑mod frequency like a radio dial (420 → 1920 Hz) | Burst of static | Random lowpass dropouts |
| 3 | **Spectral Choir** | `HARMONY` → `SPRING` → `REVERB` | Glides the harmony from a fifth up to an octave | Splashes the spring | – |

## White button: samples

| Slot | Sample | Mode | |
|---|---|---|---|
| 1 | **Screwed whisper** | `oneshot` | A real whisper slowed to 0.7× with an octave‑down double and a reverse‑reverb swell |
| 2 | **Anvil** | `oneshot` | A metallic clang with crunch and a dark tail, good for drops |
| 3 | **Reese stab** | `hold` | A detuned C‑minor hoover chord that plays only while you hold the grey button, so you can chop it |
| 4 | **Bell toll** | `oneshot` | A high E bell with a slightly wrong minor third |

All four are mono 16‑bit, at 22.05 kHz except the bell (32 kHz). They take about 767 KB in total.

## Notes

- **The samples play dry.** In this pack `SAMPLE` is the last row of every chain, so the samples are not processed by the effects. To run them through an effect, move `{ "effect": "SAMPLE" }` to the top of that preset's `list`.
- **Cavernous Ghost can run hot.** With the handle fully pushed, its delay feedback reaches 0.95, which is close to self‑oscillation. If it gets out of hand, lower the handle `depth` from `0.45` to `0.35`.
