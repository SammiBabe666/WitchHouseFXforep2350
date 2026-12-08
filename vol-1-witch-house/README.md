# Vol. I: Witch House

*Chopped-and-screwed demons, cavernous ghosts, cursed radio, a haunted choir.* The first pack: pitched-down demons, cavernous ghosts, cursed radio and a haunted choir.

Four effects (orange button) and four samples (white button). Install it on its own; see the [main README](../README.md#install-a-pack).

## At a glance

| Slot | Preset | At rest | Handle (push) | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **Dragged Demon** | A fourth-down demon voice, gritty and dark | Pitch drags down to a full octave below | Distortion burst | — |
| 2 | **Cavernous Ghost** | Huge reverb into dark echoes | Echo feedback swells into long, dark washes that always fade | Reverb floods | — |
| 3 | **Haunted Radio** | Narrow, crunchy radio voice | Ring mod sweeps like a radio dial | Burst of static | Random lowpass dropouts |
| 4 | **Spectral Choir** | A fifth-down ghost choir under your voice, dark and drowned in reverb | The choir sinks to a full octave below you | Reverb floods | — |

## Presets

### Slot 1: Dragged Demon
`HARMONY → DIST → LOWPASS → SAMPLE` (samples play dry)

A voice dragged down into a demon: a harmony a fourth below, heavy grit and a dark lowpass, with very little of your dry voice left.

- **Handle:** HARMONY pitch goes from 0.75 to 0.5. Pitch drags down to a full octave below.
- **Shake:** DIST amount goes from 16 to 36. Distortion burst.
- **No LFO.** The handle and shake carry the movement.
- **Use it for:** growled spoken word, villain lines, screwed hooks.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HARMONY` | pitch 0.75, dry-level 0.1 |
| 1 | `DIST` | amount 16, lowpass-cutoff 0.5, highpass-cutoff 0.05, mix 0.7 |
| 2 | `LOWPASS` | cutoff 0.45 |
| 3 | `SAMPLE` | (defaults) |

</details>

### Slot 2: Cavernous Ghost
`HIGHPASS → REVERB → DELAY → SAMPLE` (samples play dry)

A long reverb feeding a dark, cross-fed feedback delay. Every word becomes a ghost wandering the cave.

- **Handle:** DELAY echo goes from 0.31 to 0.59. Echo feedback swells into long, dark washes that always fade.
- **Shake:** REVERB wet-level goes from 0.48 to 0.6. Reverb floods.
- **No LFO.** The handle and shake carry the movement.
- **Use it for:** single words left to ring, ambient intros, transitions. **Feedback:** at full handle the feedback reaches 0.59: long trails that always fade.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HIGHPASS` | cutoff 0.1 |
| 1 | `REVERB` | dry-level 0.6, wet-level 0.48, time 0.75 |
| 2 | `DELAY` | time 0.8, lowpass-cutoff 0.4, highpass-cutoff 0.1, wet-level 0.6, dry-level 1, echo 0.31, cross-feed 0.15, balance 0.5 |
| 3 | `SAMPLE` | (defaults) |

</details>

### Slot 3: Haunted Radio
`HIGHPASS → LOWPASS → RING → DIST → SAMPLE` (samples play dry)

A narrow radio band with a faint ring mod and crunch. Random dropouts make the signal flicker like a cursed broadcast.

- **Handle:** RING frequency goes from 420 to 1920. Ring mod sweeps like a radio dial.
- **Shake:** DIST mix goes from 0.5 to 1. Burst of static.
- **LFO:** random (speed 2) moves LOWPASS cutoff ±0.15, from 0.4 to 0.7. Random lowpass dropouts.
- **Use it for:** horror interludes, distant announcements, voices from the other side.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HIGHPASS` | cutoff 0.35 |
| 1 | `LOWPASS` | cutoff 0.55 |
| 2 | `RING` | frequency 420, mix 0.2 |
| 3 | `DIST` | amount 12, lowpass-cutoff 0.6, highpass-cutoff 0.3, mix 0.5 |
| 4 | `SAMPLE` | (defaults) |

</details>

### Slot 4: Spectral Choir
`HARMONY → LOWPASS → REVERB → SAMPLE` (samples play dry)

A second voice a fifth below yours, darkened by a lowpass and drowned in a long reverb: a low, hollow ghost choir that sings under you instead of squeaking over you.

- **Handle:** HARMONY pitch goes from 0.667 to 0.5. The choir sinks to a full octave below you.
- **Shake:** REVERB wet-level goes from 0.45 to 0.6. Reverb floods.
- **LFO:** slow sine on the LOWPASS cutoff (±0.12, speed 0.3), so the choir breathes in and out of the dark.
- **Use it for:** sung lines, long vowels, hooks.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HARMONY` | pitch 0.667, dry-level 0.75 |
| 1 | `LOWPASS` | cutoff 0.5 |
| 2 | `REVERB` | dry-level 0.8, wet-level 0.45, time 0.75 |
| 3 | `SAMPLE` | (defaults) |

</details>

## What the samples play (white button)

Press the **white button** to pick a sample, then the **grey button** to play it.

- **oneshot:** plays once, all the way through.
- **hold:** plays while you hold the grey button.
- **startstop:** press once to start it looping, press again to stop.

All four are mono 16-bit, at 22.05 kHz except the bell (32 kHz). The four total **767 KB**, under the ~1 MB limit.

| Slot | File | Sound | What it is | Length | Mode |
|---|---|---|---|---|---|
| 1 | `1.wav` | **Screwed Whisper** | A real whisper slowed to 0.7× with an octave-down double and a reverse-reverb swell. | 4.0 s | oneshot |
| 2 | `2.wav` | **Anvil** | A metallic clang with crunch and a dark tail, good for drops. | 3.2 s | oneshot |
| 3 | `3.wav` | **Reese Stab** | A detuned C-minor hoover chord that plays only while you hold the grey button, so you can chop it. | 1.9 s | hold |
| 4 | `4.wav` | **Bell Toll** | A high E bell with a slightly wrong minor third. | 6.0 s | oneshot |

## Notes

- **The samples play dry.** `SAMPLE` is the last row of every chain, so the effects don't process them. To run them through an effect, move `{ "effect": "SAMPLE" }` to the top of that preset's `list` and add 1 to its `row` numbers.
- **Feedback is capped.** Every delay in this pack stays at echo ≤ 0.6 and echo + cross-feed ≤ 0.75, and every reverb at time ≤ 0.75 and wet ≤ 0.6, even with the handle fully pushed and a shake, so the echoes and tails always fade out.

## Install

1. Connect the FX-MIC to your computer with USB-C while it's on. A disk called **fx-mic** appears.
2. Copy `config.json`, `1.wav`, `2.wav`, `3.wav` and `4.wav` from this folder to the **root** of the disk.
3. Eject the disk. The mic restarts with the pack loaded.

Check edits first with `python3 tools/validate.py vol-1-witch-house/config.json` from the repo root.
