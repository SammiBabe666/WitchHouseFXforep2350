# WitchHouseFXforep2350

A set of original witch house FX and sample packs for the handheld microphone from Teenage Engineering, the **EP–2350 FX‑MIC**.

Each pack replaces the mic's four orange‑button effects and four white‑button samples.

| Pack | Vibe | Folder |
|---|---|---|
| **Vol. I: Witch House** | Chopped‑and‑screwed demons, cavernous ghosts, cursed radio, a metallic choir | [`vol-1-witch-house/`](vol-1-witch-house/) |
| **Vol. II: Nola Drift, *The Static Oracle*** | Abandoned cathedrals, voices through the walls, ancient machines, a twin that sings with you | [`vol-2-nola-drift/`](vol-2-nola-drift/) |

Each folder has its own README covering every effect, handle move, shake and sample.

---

## How to install a pack

1. **Download** this repo: click **Code → Download ZIP** and unzip it.
2. **Connect** the EP–2350 to your computer with a USB‑C cable. A disk called **fx-mic** appears.
3. **Copy** these five files from the pack folder you want to the **root** of the fx‑mic disk, not into a subfolder:
   ```
   config.json
   1.wav
   2.wav
   3.wav
   4.wav
   ```
   They replace whatever is on the mic. If you want to keep the current pack, back up those files first.
4. **Eject** the disk. The mic reloads and the pack is live.

To switch packs, copy the other folder's five files over and eject again.

---

## How to play it

| Control | What it does |
|---|---|
| **Orange button** | Cycles through no effect → slot 0 → 1 → 2 → 3 |
| **Handle** | The main expressive control. Pushing it sweeps each effect's key parameter. |
| **Shake** | A momentary burst of chaos, such as distortion, a feedback surge or a spectral jump |
| **White button** | Picks one of the four samples |
| **Grey button** | Plays the selected sample. `oneshot` plays once, `hold` plays while you hold the button, and `startstop` loops until you press again. |
| **Orange pot (under the lid)** | Output volume |

The mic is made to plug into a mixer or a K.O.II. Turn the volume down before using headphones, because the output is loud.

---

## How to tweak a pack

Everything lives in `config.json`. Open it in any text editor.

- **Effect chains** are the `list` inside each preset and run top to bottom. Effect names must be **UPPERCASE**.
- **Handle, shake and lfo** each target one parameter: `row` (the position in `list`, counting from 0), `param` (the parameter name) and `depth` (how much is added). A negative depth turns the parameter down.
- **SAMPLE position matters.** Effects listed *after* `{ "effect": "SAMPLE" }` process the samples, and putting it last plays them dry. Every preset needs a SAMPLE row or the grey button goes silent.
- **The JSON must be valid.** Use double quotes on all text, and put a comma after every item except the last. A broken file can freeze the mic (see Troubleshooting).

### Check your edits before loading them

`tools/validate.py` checks a config against the effects, parameters and ranges in the official guide. It catches unknown effects and parameters, out‑of‑range values, handle, shake or LFO sweeps that leave the legal range, effects used twice where only one is allowed, missing SAMPLE rows, delay feedback that could run away, and samples that exceed the 1 MB limit.

```bash
python3 tools/validate.py vol-2-nola-drift/config.json
```

It needs Python 3 and no other packages.

### Use your own samples

Samples must be WAV files, mono or stereo, 8/16/24‑bit or 32‑bit float, up to 96 kHz, and all four together must fit in **about 1 MB**. Mono 16‑bit at 22.05 kHz gives you about 23 seconds in total. To convert any audio file with [ffmpeg](https://ffmpeg.org):

```bash
ffmpeg -i my-sound.m4a -ac 1 -ar 22050 -sample_fmt s16 1.wav
```

Name the files `1.wav` to `4.wav` and set each one's `playmode` in the `samples` block of `config.json`.

---

## Troubleshooting

- **The mic freezes or won't start after loading a pack:** connect it to the computer and **hold the white and grey buttons while it starts up** to repair the file. Then run the validator on your config.
- **"Not enough disk space" on an empty disk:** reformat the fx‑mic disk as FAT.
- **A shake or handle move is too loud:** lower that block's `depth` in `config.json`.

---

## Credits

Sound design by **Nola Drift**. Every sample is original: the breath and whisper samples are Nola's own voice, and everything else is synthesized from scratch, with no sample‑library material. Effect parameters follow the official [EP–2350 guide](https://teenage.engineering/guides/ep-2350).

EP–2350 is made by Teenage Engineering. This is an unofficial fan project.
