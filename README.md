# EP-2350 FX-MIC: Witch House FX

📖 **[Open the illustrated guide](https://sammibabe666.github.io/WitchHouseFXforep2350/)**: install steps, controls, every preset, and a player for all 8 samples.

A set of original witch house FX and sample packs for the handheld microphone from Teenage Engineering, the **EP-2350 FX-MIC**. Each pack replaces the mic's four orange-button effects and four white-button samples.

| Pack | Vibe | Effects (orange button 1–4) | Samples (white button 1–4) | Size |
|---|---|---|---|---|
| [**Vol. I: Witch House**](vol-1-witch-house/) | Chopped-and-screwed demons, cavernous ghosts, cursed radio, a haunted choir | Dragged Demon · Cavernous Ghost · Haunted Radio · Spectral Choir | Screwed Whisper · Anvil · Reese Stab · Bell Toll | 767 KB |
| [**Vol. II: Nola Drift, *The Static Oracle***](vol-2-nola-drift/) | Abandoned cathedrals, voices through the walls, ancient machines, a twin that sings with you | Black Sacrament · Cathedral Collapse · Flesh Transmission · The Hollow Twin | Ritual Breath · Iron Cathedral · Void Pulse · Mourning Bell | 788 KB |

Each pack is a complete, independent set. Install one at a time. Each pack folder's README explains every preset with its exact values.

---

## Install a pack

1. Download this repo (**Code → Download ZIP**) and unzip it.
2. Connect the FX-MIC to your computer with USB-C while it's on. A disk called **fx-mic** appears.
3. Back up the `config.json` and `1.wav`–`4.wav` already on the disk if you want to keep them.
4. Copy these five files from **one** pack folder to the **root** of the disk, not into a subfolder:
   `config.json`, `1.wav`, `2.wav`, `3.wav`, `4.wav`
5. Eject the disk. The mic restarts and loads the pack.

To switch packs, copy the other folder's five files over and eject again. If the mic won't start after a bad edit, hold the **white and grey buttons** while powering on with it connected to the computer, then copy a valid `config.json` back.

---

## How to play it

| Control | What it does |
|---|---|
| **Orange button** | Cycles through no effect → slot 1 → 2 → 3 → 4 |
| **Handle** | The main expressive control. Pushing it sweeps each effect's key parameter. |
| **Shake** | A momentary burst, such as distortion, a feedback surge or a spectral jump |
| **White button** | Picks one of the four samples |
| **Grey button** | Plays the selected sample |
| **Orange pot (under the lid)** | Output volume |

The mic is made to plug into a mixer or a K.O.II. Turn the volume down before using headphones, because the output is loud.

---

## At a glance: handle and shake

| Pack | Slot | Preset | At rest | Handle (push) | Shake |
|---|---|---|---|---|---|
| Vol. I | 1 | Dragged Demon | A fourth-down demon voice, gritty and dark | Pitch drags down to a full octave below | Distortion burst |
| Vol. I | 2 | Cavernous Ghost | Huge reverb into dark echoes | Echo feedback swells into long, dark washes that always fade | Reverb floods |
| Vol. I | 3 | Haunted Radio | Narrow, crunchy radio voice | Ring mod sweeps like a radio dial | Burst of static |
| Vol. I | 4 | Spectral Choir | A fifth-down ghost choir under your voice, dark and drowned in reverb | The choir sinks to a full octave below you | Reverb floods |
| Vol. II | 1 | Black Sacrament | A slightly wrong voice ~3 semitones under yours | Under-voice sinks to a full octave down | Distortion burst |
| Vol. II | 2 | Cathedral Collapse | Clear voice in an enormous room | Your dry voice dissolves until only the wash is left | Feedback surge, capped so it can't run away |
| Vol. II | 3 | Flesh Transmission | Voice buzzes and chops with the machine | Voice turns metallic and inharmonic, like through a bell | Signal corruption: a distortion burst |
| Vol. II | 4 | The Hollow Twin | A twin ~26 cents flat, slowly drifting | Twin walks up through dissonant intervals to a fifth | Both voices jump +180 Hz: a sudden spectral swap |

---

## What the samples play (white button)

Press the **white button** to pick a sample, then the **grey button** to play it.

- **oneshot:** plays once, all the way through.
- **hold:** plays while you hold the grey button.
- **startstop:** press once to start it looping, press again to stop.

In Vol. I the samples play dry. In Vol. II, Cathedral Collapse and Flesh Transmission run them through the effects; the other two play them dry.

### [Vol. I: Witch House](vol-1-witch-house/)

| Sample | Sound | What it is | Length | Mode |
|---|---|---|---|---|
| 1 | **Screwed Whisper** | A real whisper slowed to 0.7× with an octave-down double and a reverse-reverb swell. | 4.0 s | oneshot |
| 2 | **Anvil** | A metallic clang with crunch and a dark tail, good for drops. | 3.2 s | oneshot |
| 3 | **Reese Stab** | A detuned C-minor hoover chord that plays only while you hold the grey button, so you can chop it. | 1.9 s | hold |
| 4 | **Bell Toll** | A high E bell with a slightly wrong minor third. | 6.0 s | oneshot |

### [Vol. II: Nola Drift, *The Static Oracle*](vol-2-nola-drift/)

| Sample | Sound | What it is | Length | Mode |
|---|---|---|---|---|
| 1 | **Ritual Breath** | Nola's own exhale slowed to 0.8×, with a reversed octave-down ghost, through resonators tuned to D–F–A so the air hums a low D-minor drone. Loops seamlessly. | 5.0 s | startstop |
| 2 | **Iron Cathedral** | A deep impact on a massive plate or beam: inharmonic plate modes from 55 Hz, a 38 Hz boom, partials that beat and sag flat, then a long dark room. | 6.0 s | oneshot |
| 3 | **Void Pulse** | A short distorted D bass stab with a fast pitch-drop punch, a sub an octave below and analog-style grit. Short enough to fire repeatedly. | 0.8 s | oneshot |
| 4 | **Mourning Bell** | A detuned medieval bell on D4 with a sharp hum and flat tierce and quint. At 2.9 s a distant bell answers about a semitone flat. | 6.5 s | oneshot |

---

## How to tweak a pack

Everything lives in `config.json`. Open it in any text editor.

- **Effect chains** are the `list` inside each preset and run top to bottom. Effect names must be **UPPERCASE**.
- **Handle, shake and lfo** each target one parameter: `row` (the position in `list`, counting from 0), `param` (the parameter name) and `depth` (how much is added). A negative depth turns the parameter down.
- **SAMPLE position matters.** Effects listed *after* `{ "effect": "SAMPLE" }` process the samples, and putting it last plays them dry. Every preset needs a SAMPLE row or the grey button goes silent.
- **The JSON must be valid.** Use double quotes on all text, and put a comma after every item except the last.

### Use your own samples

WAV files, mono or stereo, 8/16/24-bit or 32-bit float, up to 96 kHz, all four together under **about 1 MB**. Mono 16-bit at 22.05 kHz gives about 23 seconds in total. To convert with [ffmpeg](https://ffmpeg.org):

```bash
ffmpeg -i my-sound.m4a -ac 1 -ar 22050 -sample_fmt s16 1.wav
```

Name the files `1.wav` to `4.wav` and set each one's `playmode` in the `samples` block of `config.json`.

---

## Testing: what's verified and what isn't

**Verified by script** (`tools/validate.py`, Python 3, no other packages):
- Both files are valid JSON with exactly four presets at positions 0–3.
- Every effect and parameter name matches the official guide, and every value is in its documented range.
- Every handle, shake and LFO sweep stays inside its range, with LFOs checked as ±depth.
- No once-per-chain effect (DELAY, HARMONY, REVERB, SSB) appears twice, and every preset has a SAMPLE row.
- Samples are under ~1 MB per pack.

```bash
python3 tools/validate.py vol-2-nola-drift/config.json
```

**Not hardware-tested yet.** Things to listen for:
- LFO `speed` and EQUALISER values have no documented units, so expect to adjust them by ear.
- Cavernous Ghost's feedback reaches 0.95 at full handle (the validator warns about this). Lower its handle `depth` if it runs away.
- Distortion shakes can be loud. Start with the volume pot low.

## Troubleshooting

- **The mic freezes or won't start after loading a pack:** connect it and **hold white + grey while it starts up**, then run the validator on your config.
- **"Not enough disk space" on an empty disk:** reformat the fx-mic disk as FAT.
- **A shake or handle move is too loud:** lower that block's `depth` in `config.json`.

## Credits

Sound design by **Nola Drift**. Every sample is original: the breath and whisper samples are Nola's own voice, and everything else is synthesized from scratch, with no sample-library material. Effect parameters follow the official [EP-2350 guide](https://teenage.engineering/guides/ep-2350).

EP-2350 is made by Teenage Engineering. This is an unofficial fan project.

## Compliance

Self-audited for intellectual property, licensing and trademark issues on 14 December 2026: see [COMPLIANCE_AUDIT.md](COMPLIANCE_AUDIT.md).
