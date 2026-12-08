# Vol. II: Nola Drift, *The Static Oracle*

*Abandoned cathedrals, voices through the walls, ancient machines, a twin that sings with you.* The first pack introduced the sound. This one opens the door.

Four effects (orange button) and four samples (white button). Install it on its own; see the [main README](../README.md#install-a-pack).

## At a glance

| Slot | Preset | At rest | Handle (push) | Shake | LFO |
|---|---|---|---|---|---|
| 1 | **Black Sacrament** | A slightly wrong voice ~3 semitones under yours | Under-voice sinks to a full octave down | Distortion burst | Slow random drift of the inharmonic shift |
| 2 | **Cathedral Collapse** | Clear voice in an enormous room | Your dry voice dissolves until only the wash is left | Feedback surge, capped so it can't run away | Very slow sine on the final lowpass: the ruin darkens and opens like weather |
| 3 | **Flesh Transmission** | Voice buzzes and chops with the machine | Voice turns metallic and inharmonic, like through a bell | Signal corruption: a distortion burst | Square wave on the ring mix: the machine's duty cycle |
| 4 | **The Hollow Twin** | A twin ~26 cents flat, slowly drifting | Twin walks up through dissonant intervals to a fifth | Both voices jump +180 Hz: a sudden spectral swap | Slow sine on the twin's pitch, so it never quite agrees with you |

## Presets

### Slot 1: Black Sacrament
`HARMONY → SSB → EQUALISER → DIST → SAMPLE` (samples play dry)

*Almost human, but not entirely.* A second voice sits under yours, three semitones down and slightly out of tune, filled out with a low-mid resonance. It sounds like a larger throat speaking with you.

- **Handle:** HARMONY pitch goes from 0.84 to 0.5. Under-voice sinks to a full octave down.
- **Shake:** DIST amount goes from 8 to 34. Distortion burst.
- **LFO:** random (speed 0.5) moves SSB frequency ±12, from -30 to -6. Slow random drift of the inharmonic shift.
- **Use it for:** spoken word, slow verses, possession moments. Push the handle at the end of a phrase and the voice sinks out from under you.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HARMONY` | pitch 0.84, dry-level 0.35 |
| 1 | `SSB` | frequency -18 |
| 2 | `EQUALISER` | CUTOFF 0.25, Q 0.6, GAIN 0.35 |
| 3 | `DIST` | amount 8, lowpass-cutoff 0.55, highpass-cutoff 0.03, mix 0.45 |
| 4 | `SAMPLE` | (defaults) |

</details>

### Slot 2: Cathedral Collapse
`SAMPLE → REVERB → DELAY → LOWPASS` (samples go through the effects)

*The room keeps going after you stop.* Thin spring reflections, a reverb near its longest time, then a dark, cross-fed delay. Samples go through it too.

- **Handle:** REVERB dry-level goes from 0.9 to 0.1. Your dry voice dissolves until only the wash is left.
- **Shake:** DELAY echo goes from 0.35 to 0.59. Feedback surge, capped so it can't run away.
- **LFO:** sine (speed 0.2) moves LOWPASS cutoff ±0.2, from 0.5 to 0.9. Very slow sine on the final lowpass: the ruin darkens and opens like weather.
- **Use it for:** breakdowns and transitions. Fire Iron Cathedral or Mourning Bell here and they fall into the same space as your voice.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `SAMPLE` | (defaults) |
| 1 | `REVERB` | dry-level 0.9, wet-level 0.6, time 0.75, spring-mix 0.25, highpass-cutoff 0.3 |
| 2 | `DELAY` | time 0.75, lowpass-cutoff 0.35, highpass-cutoff 0.12, wet-level 0.5, dry-level 1, echo 0.35, cross-feed 0.15, balance 0.5 |
| 3 | `LOWPASS` | cutoff 0.7 |

</details>

### Slot 3: Flesh Transmission
`SAMPLE → RING → SSB → EQUALISER → DIST` (samples go through the effects)

*A voice pushed through an ancient machine.* A 60 Hz ring mod (mains hum) switched on and off by a square LFO, a frequency shifter for metallic shimmer, a resonant EQ honk and distortion. Samples are transmitted too.

- **Handle:** SSB frequency goes from 0 to 700. Voice turns metallic and inharmonic, like through a bell.
- **Shake:** DIST amount goes from 14 to 38. Signal corruption: a distortion burst.
- **LFO:** square (speed 6) moves RING mix ±0.25, from 0.1 to 0.6. Square wave on the ring mix: the machine's duty cycle.
- **Use it for:** industrial percussion textures. Feed it Void Pulse or hit the mic body; chanting through the walls.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `SAMPLE` | (defaults) |
| 1 | `RING` | frequency 60, mix 0.35 |
| 2 | `SSB` | frequency 0 |
| 3 | `EQUALISER` | CUTOFF 0.5, Q 0.8, GAIN 0.4 |
| 4 | `DIST` | amount 14, lowpass-cutoff 0.5, highpass-cutoff 0.25, mix 0.6 |

</details>

### Slot 4: The Hollow Twin
`HARMONY → SSB → DELAY → REVERB → SAMPLE` (samples play dry)

*Someone else is singing with you.* A near-unison double drifts slowly against your pitch and sits slightly behind you through a short cross-fed delay. Not a chorus pedal: a doubled voice that is slightly wrong.

- **Handle:** HARMONY pitch goes from 0.985 to 1.5. Twin walks up through dissonant intervals to a fifth.
- **Shake:** SSB frequency goes from 0 to 180. Both voices jump +180 Hz: a sudden spectral swap.
- **LFO:** sine (speed 0.4) moves HARMONY pitch ±0.012, from 0.973 to 0.997. Slow sine on the twin's pitch, so it never quite agrees with you.
- **Use it for:** sung hooks, call-and-response, whispering in two voices. Hold the handle partway to park on a dissonant interval.

<details><summary>All parameter values</summary>

| Row | Effect | Settings |
|---|---|---|
| 0 | `HARMONY` | pitch 0.985, dry-level 0.8 |
| 1 | `SSB` | frequency 0 |
| 2 | `DELAY` | time 0.15, lowpass-cutoff 0.6, highpass-cutoff 0.15, wet-level 0.45, dry-level 1, echo 0.2, cross-feed 0.55, balance 0.5 |
| 3 | `REVERB` | dry-level 0.9, wet-level 0.35, time 0.6 |
| 4 | `SAMPLE` | (defaults) |

</details>

## What the samples play (white button)

Press the **white button** to pick a sample, then the **grey button** to play it.

- **oneshot:** plays once, all the way through.
- **hold:** plays while you hold the grey button.
- **startstop:** press once to start it looping, press again to stop.

All four are mono, 16-bit, 22.05 kHz, pitched around **D minor** so they sit together. The four total **788 KB**, under the ~1 MB limit.

| Slot | File | Sound | What it is | Length | Mode |
|---|---|---|---|---|---|
| 1 | `1.wav` | **Ritual Breath** | Nola's own exhale slowed to 0.8×, with a reversed octave-down ghost, through resonators tuned to D–F–A so the air hums a low D-minor drone. Loops seamlessly. | 5.0 s | startstop |
| 2 | `2.wav` | **Iron Cathedral** | A deep impact on a massive plate or beam: inharmonic plate modes from 55 Hz, a 38 Hz boom, partials that beat and sag flat, then a long dark room. | 6.0 s | oneshot |
| 3 | `3.wav` | **Void Pulse** | A short distorted D bass stab with a fast pitch-drop punch, a sub an octave below and analog-style grit. Short enough to fire repeatedly. | 0.8 s | oneshot |
| 4 | `4.wav` | **Mourning Bell** | A detuned medieval bell on D4 with a sharp hum and flat tierce and quint. At 2.9 s a distant bell answers about a semitone flat. | 6.5 s | oneshot |

## Notes

**Where SAMPLE sits.** Effects after `SAMPLE` process it; putting it last plays it dry. Cathedral Collapse and Flesh Transmission put it first, so the samples become part of the effect. Black Sacrament and The Hollow Twin put it last, so Void Pulse stays punchy over a processed voice.

**What the hardware can't do, and what's used instead:**
- **Formant shifting:** no formant effect, so Black Sacrament combines `HARMONY` pitch, a resonant `EQUALISER` peak (a bigger throat) and a small `SSB` shift.
- **Chorus:** none, so The Hollow Twin uses an LFO on `HARMONY` pitch plus a short cross-fed `DELAY`.
- **Layered reverbs:** `REVERB` is allowed once per chain, so Cathedral Collapse puts the spring inside its one `REVERB` (`spring-mix`) and follows it with a `DELAY`. There is no separate `SPRING` effect on the EP-2350.
- **BUS routing and `trigger`** appear in the guide but aren't fully documented, so they're left out to keep the pack stable.

**Worth checking by ear:** LFO `speed` has no documented units (values here are 0.2–6.0, in line with the guide's examples). EQUALISER units aren't documented, so treat its values as starting points. If the shake on Black Sacrament or Flesh Transmission is too loud, lower that shake's `depth`. Whether `startstop` loops seamlessly on the device is untested; the file itself loops cleanly.

## Install

1. Connect the FX-MIC to your computer with USB-C while it's on. A disk called **fx-mic** appears.
2. Copy `config.json`, `1.wav`, `2.wav`, `3.wav` and `4.wav` from this folder to the **root** of the disk.
3. Eject the disk. The mic restarts with the pack loaded.

Check edits first with `python3 tools/validate.py vol-2-nola-drift/config.json` from the repo root.
