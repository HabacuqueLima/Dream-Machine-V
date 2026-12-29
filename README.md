# Dream Machine V

**[Open the live app](https://dream-machine-v.pages.dev)** · [Support the project](https://buymeacoffee.com/cafecanela)

A turntable that is a drum sequencer. Each sound lives on its own track of the disc and plays when its point passes the needle. It runs in the browser, with nothing to install.

![Black disc with eight colored tracks over a grainy background, with the controls below](screenshot.jpg)

## Features

- 8 tracks, each with 2 to 32 steps per turn (polyrhythm)
- Strength per point: bigger points play louder
- A second needle (II), with free position, its own volume and a choice of tracks to read
- 15 sound kits: TR-707, TR-808, LinnDrum, CR-78, TR-505, Mini Pops, DMX, Buchla, PO-32, FM Drums, Electroacoustic, Plaits Models (inspired by Mutable Instruments Plaits), Chiptune, Industrial and Hand Percussion
- Scratch anywhere on the spinning disc while the rhythm keeps going behind it, and a vinyl slow-down on stop
- Delay and reverb per track, with the delay locked to the BPM or free; with both on, the echoes pass through the reverb
- Each track can take a sound from any kit, picked from a folder per kit
- Split any beat of any track into 1, 2, 3, 4, 6 or 8 steps
- Stereo pan for each track
- Probability and pitch for needle II, and its angle can be typed
- Metronome with an accent on beat 1
- Mouse, keyboard and touch, including two hands at once on an iPad
- Live recording onto the disc, WAV recording and rhythms shared by link

## How to play

| Action | How |
|---|---|
| Add or remove a point | with the disc stopped, click or tap it |
| Change its strength | hold the point and drag up or down |
| Paint several points | drag from an empty step (on a touchscreen, hold for a moment first) |
| Start and stop | space |
| Play the sounds | keys 1 to 8 |
| Record onto the disc | R, then 1 to 8 |
| Scratch | drag anywhere on the spinning disc (only the rim when it is stopped) |
| Return the disc to the start | with the disc stopped, click or tap the sun in the middle |
| Move needle II | drag its knob, or use the position slider |
| Clear one track | drag its numbered button downwards |
| Reset a slider to its default | double-click it (or double-tap) |
| Undo and redo | Ctrl+Z and Ctrl+Shift+Z |

Your rhythm is saved in the browser. "Copy link" makes an address that opens the same rhythm on another device.

## Live app

The app is published on **Cloudflare Pages** and is ready to use in a browser:

**https://dream-machine-v.pages.dev**

The site is automatically updated from the `main` branch when changes are pushed to this GitHub repository.

## Support

If you find Dream Machine V useful, you can support its development with a voluntary contribution:

**https://buymeacoffee.com/cafecanela**


## Run it on your computer

Opening `index.html` with a double click does not load the sounds, because the browser blocks them. Use a local server in this folder:

```
python3 -m http.server
```

Then open http://localhost:8000.

## Code

Everything is in `index.html`, with no build step and no dependencies; only the Inter font comes from Google Fonts. Steps, needles, machines, tracks, colors and the direction of the spin are set at the top of the script.

## Samples

Recordings of the original machines, in `sounds/`. This project is not affiliated with Roland, Linn, Korg, Oberheim, Buchla or Teenage Engineering; the names only identify the source or inspiration of each sound.

| Machine | Source | Stated terms |
|---|---|---|
| TR-707 | Francois Dion, via [@fluid-music/tr-707](https://www.npmjs.com/package/@fluid-music/tr-707) | public domain, in the author's README.txt |
| TR-808 | Michael Fischer (Technopolis, 1994), via [@fluid-music/tr-808](https://www.npmjs.com/package/@fluid-music/tr-808) | free, with no restrictions in the author's text |
| LinnDrum LM-2 | [oramics/sampled](https://github.com/oramics/sampled), from machines.hyperreal.org | listed as public domain |
| CR-78 | [oramics/sampled](https://github.com/oramics/sampled), from boxedear.com | listed as public domain |
| TR-505 | [oramics/sampled](https://github.com/oramics/sampled), from progsounds.com | listed as public domain |
| Mini Pops | [voxlab on Freesound](https://freesound.org/people/voxlab/packs/37034/), from recordings by schafferdavid (high-quality preview version, with silences trimmed) | CC0 |

The Mini Pops sounds marked with * are recreated by synthesis.

DMX, Buchla and PO-32 use no samples: they are synthesized recreations, made in `index.html` itself (the `SYNTHS` object).
