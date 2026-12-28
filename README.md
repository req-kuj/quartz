# quartz

A granular texture synth for [norns](https://monome.org/docs/norns/), running the open-source Beads DSP by Emilie Gillet. Feed it audio and it plays it back as overlapping grains, or play its wavetable synth.

![quartz main screen](docs/images/main.png)

## Install

From maiden:

```
;install https://github.com/req-kuj/quartz
```

Then run quartz once. It installs its sound engine and asks for **SYSTEM > RESTART**. Run it again and you're set.

To update, delete `dust/code/quartz` and install again. If an update includes a new sound engine, quartz asks for one more restart. Settings are remembered between sessions.

## Controls

| Control | Does |
|---|---|
| Encoder 1 | page |
| Encoder 2, 3 | the two knobs shown on the page |
| Key 2 | freeze |
| Key 3 | seed: continuous grains on/off |
| Key 1 + key 3 | burst of grains while held |
| Key 1 + key 2 | random patch |
| Hold key 1 | help |

The help screen shows for a 3, 2, 1 countdown at launch, and whenever you hold key 1. Its panel follows the Beads module's layout: every knob shows its value, and the two on your current page light up.

![help while holding key 1](docs/images/help_hold_k1.png)

The screen shows the tape, the way the Beads manual pictures it. The bar on the left is the record head, and your audio flows right as it ages. Each tick is a grain reading from the tape at its time position. Higher pitch drifts toward the record head, lower drifts away. Freeze stops the tape. The synth sources show a live scope of the output instead.

## Pages

Each page is named after its first knob. Source comes first, then the main knobs in the order they sit on Beads, top to bottom and left to right. Time, pitch, size and shape pair the knob with its attenurandomizer.

| Page | Encoder 2 | Encoder 3 |
|---|---|---|
| 1 source | what Quartz plays (below) | octave for synth follow and synth midi, file for sample |
| 2 density | center is silent, left is steady, right is random | dry/wet |
| 3 time | how far back in the recording grains read from | attenurandom |
| 4 pitch | shown as intervals, like `+5th` or `-oct` | attenurandom, starts at zero to stay in tune |
| 5 size | grain length; all the way right is delay mode | attenurandom |
| 6 shape | grain envelope, clicky to soft swells | attenurandom |
| 7 feedback | longer, smeared tails | reverb: subtle below 0.5, a big wash above 0.7 |
| 8 quality | dirty tape, clean tape, vintage digital, digital | input gain |
| 9 patch | randomize: every few clicks rolls a new patch | reset: turn until the bar fills |
| 10 filter | center is off, left is lowpass, right is highpass | resonance |

Randomize leaves the attenurandomizers and the filter alone. Neither randomize nor reset touches your source or MIDI setup.

![patch page](docs/images/patch_reset_half.png)

The filter comes last and shapes everything you hear. It isn't part of Beads: it's a resonant state variable filter with soft clipping, inspired by the one in [eterna](https://github.com/etsuko-fm/eterna). At center it does nothing.

Freeze holds the buffer so you can scrub it with time. Grains keep playing from what's frozen, as on Beads.

## Sources

| Source | What you hear |
|---|---|
| live grains | your live input, turned into grains |
| synth drone | the wavetable synth, playing nonstop at the pitch you set |
| synth follow | the synth playing the notes it hears from your input |
| synth midi | the synth played from a MIDI keyboard or the grid. Sustain pedal freezes |
| sample | a sound file from `dust/audio`, looping into the grains like live input |

With the sample source, encoder 3 opens the file browser. Encoder 2 scrolls, encoder 3 previews, key 3 picks, and key 2 backs out. Arc and MIDI knobs can open it and scroll too. Sample speed is in PARAMS, from -2x to 2x, so reverse works too.

![sample source](docs/images/sample_page_loaded.png)

In the synth sources, the screen relabels knobs that change meaning, page titles included.

![wavetable](docs/images/synth_wavetable.png)

## Grid, arc, MIDI knobs, crow

Grid shows the grains. In synth midi it turns into a keyboard laid out like [doubledecker](https://github.com/sixolet/doubledecker): a semitone per key across, a fourth per row up. C keys are brighter, and held notes light up, including ones from a MIDI keyboard.

Arc lines up with norns sitting above it: ring 1 turns pages, rings 2 and 3 match encoders 2 and 3. Pages and choices sweep like a knob, lower left to lower right.

A MIDI controller with knobs can work like arc. Built for the [EL4P](https://store.engineeringlab.co/products/el4p), but any controller that sends these CCs as absolute values (0 to 127) should work, on any channel:

| CC | does |
| --- | --- |
| 16 | turns pages |
| 17 | same as encoder 2 |
| 18 | same as encoder 3 |

Set "midi device" in PARAMS to the controller's slot in SYSTEM > DEVICES > MIDI. To use a keyboard and knobs together, set "midi device 2" to the other one's slot. Knobs nudge a value from where it is, so nothing jumps when you change pages. If a knob is at its end, turn it back a little and then forward again. On the patch page, use the norns encoders. Extra knobs can be assigned in PARAMETERS > MAP.

Crow is set up in PARAMS > crow. Inputs: seed clock, freeze gate, CV to any knob, or V/oct to pitch. Outputs: followed pitch, the envelope of the sound, random CV, or a freeze gate.

## Known limits

- Synth follow tracks single notes. Chords confuse it, and bass tracks best.
- Crow support hasn't been tested on hardware yet.
- Samples must be WAV, AIFF, or FLAC. MP3 won't load. The whole file loops.
- Live grains uses about 35% CPU on a stock norns, more with high density and big grains.
- The tape's audio and the scope are live from the engine, but the grain ticks are drawn from your settings, so they show the overall pattern rather than each actual grain.
- Plug in grid and arc before powering norns. Hot-plugging can brown it out. If either runs iii firmware, hold its key (top-left on grid) while plugging in and look for the "particles" pattern to switch it to standard mode.

## Building the sound engine

`src/` has the SuperCollider UGen wrapper and the vendored DSP. `bin/quartz-plugin` is a prebuilt binary for norns. To rebuild on norns: `./build.sh g++ Quartz.so`, with SuperCollider headers available.

## Credits

The DSP is Mutable Instruments' Beads by Emilie Gillet, MIT license (see the headers in `src/third_party`). quartz is not affiliated with or endorsed by Mutable Instruments.
