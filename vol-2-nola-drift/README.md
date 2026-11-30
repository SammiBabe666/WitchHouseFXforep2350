# NOLA DRIFT — WITCH HOUSE FX VOL. II
### EP–2350 FX‑MIC custom pack · *The Static Oracle*

The first pack introduced the sound. This one opens the door.

---

## Install

1. Connect the EP–2350 to your computer over USB‑C. The **fx-mic** disk appears.
2. Copy `config.json`, `1.wav`, `2.wav`, `3.wav` and `4.wav` from this folder to the root of the disk. You don't need to copy this README. The new files replace whatever pack is on the mic now.
3. Eject the disk. The mic reloads with the new pack.
4. If it ever freezes on a bad file, connect it to the computer and **hold white + grey while it starts up** to repair it.

**Controls:** orange button = effect slots 0–3 (pos 0–3) · white button = sample slot · grey button = play sample · handle = sweep · shake = burst.

---

## Orange button: four instruments

### 0 · BLACK SACRAMENT
*Almost human, but not entirely.* A second voice sits under yours, three semitones down and slightly out of tune, and filled out with a low‑mid resonance. It sounds like a larger throat speaking with you.

| | |
|---|---|
| **Chain** | `HARMONY` → `SSB` → `EQUALISER` → `DIST` → `SAMPLE` (samples play dry) |
| **Rest** | The under‑voice at pitch 0.84 (≈ −3 st), dry voice at 0.35, light saturation |
| **Handle** | Sinks the under‑voice from 0.84 to **0.5, a full octave down**. It descends continuously, through intervals that never settle. |
| **Shake** | Distortion amount jumps from 8 to **34** for a moment |
| **LFO** | Random drift of the SSB shift between about −30 and −6 Hz, slow. This stops the voice from ever locking into a natural harmonic series. |

**Use it for:** spoken word, slow verses, and possession moments. Push the handle at the end of a phrase and the voice sinks out from under you.

### 1 · CATHEDRAL COLLAPSE
*The room keeps going after you stop.* A thin layer of spring reflections, then a reverb set close to its longest time, then a dark, cross‑fed delay.

| | |
|---|---|
| **Chain** | `SAMPLE` → `SPRING` → `REVERB` → `DELAY` → `LOWPASS` (samples go **through** the void) |
| **Rest** | Your voice is clear, standing in an enormous room (reverb dry 0.9, wet 0.7, time 0.98) |
| **Handle** | Pulls the reverb's **dry level from 0.9 down to 0.1**. Your voice dissolves until only the wash is left. |
| **Shake** | Delay feedback surges from 0.5 to **0.85**, a collapse that keeps echoing but is capped so it can't run away |
| **LFO** | A very slow sine on the final lowpass (0.5–0.9). The ruin darkens and opens like weather. |

**Use it for:** breakdowns and transitions. Fire **Iron Cathedral** or **Mourning Bell** while this is active and they fall into the same space as your voice.

### 2 · FLESH TRANSMISSION
*A voice pushed through an ancient machine.* A 60 Hz ring modulator, like mains hum, is switched on and off by a square LFO so the machine cycles. A frequency shifter adds metallic shimmer, a resonant EQ honk adds a horn sound, and distortion adds crunch.

| | |
|---|---|
| **Chain** | `SAMPLE` → `RING` → `SSB` → `EQUALISER` → `DIST` (samples are transmitted too) |
| **Rest** | The voice buzzes and chops in time with the machine. SSB is at 0, so the voice is still recognizable. |
| **Handle** | SSB shift sweeps from **0 to +700 Hz**. Every harmonic moves by the same number of Hz, so the voice turns metallic and inharmonic, like it's coming through a bell. |
| **Shake** | Distortion amount from 14 to **38**, a burst of signal corruption |
| **LFO** | A square wave on the ring‑mod mix (0.1 ↔ 0.6) at speed 6, the machine's duty cycle |

**Use it for:** industrial percussion textures. Feed it **Void Pulse** or hit the mic body, and use it for chanting through the walls.

### 3 · THE HOLLOW TWIN
*Someone else is singing with you.* A near‑unison double drifts slowly against your pitch and sits slightly behind you in space through a short cross‑fed delay.

| | |
|---|---|
| **Chain** | `HARMONY` → `SSB` → `DELAY` → `REVERB` → `SAMPLE` (samples play dry) |
| **Rest** | The twin at pitch 0.985 (≈ −26 cents) with a slow sine wobble (±0.012). It sounds like a doubled voice that is slightly wrong, not like a chorus pedal. |
| **Handle** | Walks the twin **up from just below unison to a fifth (1.5)**, through a minor second, a minor third, a tritone and so on. Hold the handle partway to keep it on a dissonant interval. |
| **Shake** | Both voices jump **+180 Hz** inharmonically, a sudden spectral swap |
| **LFO** | A slow sine on the twin's pitch, so it never quite agrees with you |

**Use it for:** sung hooks, call‑and‑response, and whispering in two voices.

---

## White button: four samples

All four are mono, 16‑bit, 22.05 kHz, and pitched around **D minor** so they sit together. They take **788 KB** in total, under the ~1 MB limit.

| Slot | Sample | Length | Mode | What it is |
|---|---|---|---|---|
| 1 | **Ritual Breath** | 5.0 s | `startstop` | Nola's own exhale, slowed to 0.8×, with a reversed octave‑down ghost underneath. It is played through a bank of resonators tuned to D–F–A, so the air hums a low D‑minor drone. It loops seamlessly: **press once to start the breathing, press again to stop.** |
| 2 | **Iron Cathedral** | 6.0 s | `oneshot` | A deep impact on a massive plate or beam: inharmonic circular‑plate modes from 55 Hz, a 38 Hz boom, and partials that beat against each other and sag slightly flat as the metal settles, followed by a long dark room. |
| 3 | **Void Pulse** | 0.8 s | `oneshot` | A short distorted D bass stab with a fast pitch‑drop punch, a sub an octave below, and asymmetric saturation for analog‑style grit. It's short enough to fire repeatedly. |
| 4 | **Mourning Bell** | 6.5 s | `oneshot` | A detuned medieval bell on D4. The hum is sharp, and the tierce and quint are flat, so it sounds a little wrong. Its partials beat slowly and the pitch sags. At 2.9 s a **distant bell answers about a semitone flat**. |

---

## Technical notes

**Where the parameters come from.** Every effect name, parameter name and range comes from the table in the official EP–2350 guide. A validator checked each preset to confirm:
- every effect and parameter exists, and every base value is in range
- DELAY, HARMONY, REVERB and SSB appear at most once per chain
- every handle, shake and LFO targets a real parameter on its row, and base + depth stays inside the documented range (LFOs were checked as ±depth)
- delay feedback can never pass **0.85**, including shake (my own safety rule)
- every chain includes `SAMPLE`, so no slot goes silent

**What the hardware can't do, and what I used instead:**
- **Formant shifting.** There's no formant effect. Black Sacrament gets close with `HARMONY` (pitch), a resonant `EQUALISER` peak (a bigger throat) and a small `SSB` shift (broken harmonics).
- **Chorus.** There's no chorus. The Hollow Twin uses an LFO on `HARMONY` pitch plus a short cross‑fed `DELAY`, which gives a doubled voice that drifts.
- **Layered reverbs.** `REVERB` is allowed only once per chain, so Cathedral Collapse layers `SPRING` → `REVERB` → `DELAY` instead.
- **More than one handle target.** Each preset gets one handle, one shake and one LFO. No example in the guide uses more, so every assignment here was chosen to give the clearest journey.
- **BUS routing and the `trigger` block** appear in the guide but aren't fully documented, so I left them out to keep the pack stable.

**Where SAMPLE sits.** Per the guide, effects listed after `SAMPLE` process it, and putting `SAMPLE` last plays it dry. Cathedral Collapse and Flesh Transmission put it first, so the samples become part of the effect. Black Sacrament and The Hollow Twin put it last, so Void Pulse stays punchy over a processed voice.

**Unconfirmed, and worth checking by ear:**
- The guide gives no units or defaults for LFO `speed`. The values here (0.2–6.0) are in line with the guide's examples (2.0 and 4.0), but they may need adjusting.
- EQUALISER units aren't documented (`CUTOFF` 0.25 and 0.5, `Q`, `GAIN`), so treat its values as starting points.
- Output gain inside the device couldn't be measured. If the shake on Black Sacrament or Flesh Transmission is too loud, lower that shake's `depth`.
- Whether `startstop` loops seamlessly on the device hasn't been tested. The file itself is built to loop cleanly.

---

*Original sounds: Ritual Breath comes from Nola Drift's own recording. Everything else is synthesized from scratch, with no sample‑library material.*
