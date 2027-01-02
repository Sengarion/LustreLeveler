# Eburklang Leveler

A free, open-source optical levelling amplifier for macOS, Windows and Linux (VST3 and CLAP), modelled on a classic American tube unit.

![The plugin with its analysis open](docs/figures/interface.jpg)

**[Download](https://github.com/Sengarion/EburklangLeveler/releases)** for macOS, Windows and Linux.

**This is an early version.** It passes its tests, but nobody has used it in real projects yet, and its sound may still change between
versions. Reports are welcome under Issues.

- **Gain reduction fitted to recordings of a real unit.** On other recordings of the same unit the finished plugin's level is within 0.26 dB RMS (median 0.07 dB,
  above 15 Hz), with nothing adjusted. Earlier versions had been scored on those recordings, so this isn't a blind test.
- **Units differ.** A second recorded unit reacts 10.8 dB less strongly, or was recorded at another level. With the dial matched to it the model is within 0.26 dB, without
  it 4.5 dB off: don't expect a hardware setting to carry over by its number. [Validation](docs/VALIDATION.md) has all figures, and
  [Accuracy and limits](docs/ACCURACY_AND_LIMITS.md) says what they do and don't show.
- **Distortion** compared with recorded sweeps, in size and phase: the third harmonic is within about 2 dB, the second one
  within about 4 dB at heavy settings.
- **Frequency response** measured from the recordings: without compression the waveform is within -54 dB of the unit's.
- **Attenuator and output amplifier** calculated from the published schematic.
- **Light on the processor:** a stereo track at 4x oversampling takes about 1 % of one core of a recent Mac (0.8 to 1.1 % on two Apple Silicon machines, 48 kHz;
  2x about 0.6 %, 8x about 2 %). [How that was measured](docs/ARCHITECTURE.md#processor-load).
- **Five photocell models** compared on the same recordings: [Measurements](docs/MEASUREMENTS.md).

## Requirements

- **macOS:** 12 or later, Apple Silicon or Intel
- **Windows:** 64-bit Windows 10 or later
- **Linux:** x86-64 with glibc 2.35 or later, as in Ubuntu 22.04
- A host that loads VST3 or CLAP plugins

It is developed on an Apple Silicon Mac. The Windows and Linux versions are built and tested automatically only.

The Mac plugins are signed ad hoc, not notarized by Apple, so macOS may block a downloaded copy until you allow it in System Settings >
Privacy & Security. INSTALL.txt in the download explains the steps.

## Formerly Lustre Leveler

Eburklang Leveler was called Lustre Leveler up to version 0.1.0, and Orlume Leveler in version 0.1.1 only. It is the same plugin
under a new name: projects saved with either open with Eburklang Leveler, with their settings. Remove the old files when you
upgrade. [Details and steps](docs/BRAND_MIGRATION.md).

## Controls

Turn up Peak Reduction until the meter moves, then set the level with Gain. That is all most tracks need.

| Control | What it does |
|---|---|
| **Peak Reduction** (0 to 100) | How much the unit reduces. It drives the sidechain harder; there is no separate threshold or ratio |
| **Gain** (-20 to +40 dB) | The level afterwards. It doesn't change the reduction |
| **Compress / Limit** | Limit flattens the curve at heavy settings: up to a few dB more reduction |
| **Linked / Dual-Mono / Mono** | See below. Linked is the default |
| **Tolerance, units, Redraw** | How much the two units differ, as real ones do. See below |
| **Meter** | Gain reduction, or output level with 0 VU at -18 dBFS |
| **Tab at the lower edge** | Opens the analysis: the harmonics, or the gain reduction over time. See below |
| **Oversampling** | 4x is recommended. 2x saves processor load, 8x is for the most demanding cases |

### Analysis

The tab at the front's lower edge slides a drawer out beneath the plugin; another click slides it back. Click HARMONICS or GAIN REDUCTION in its title line to choose the view.
It only shows: the sound is the same, bit for bit, with it open or closed.

- **Harmonics:** what the circuit adds (amber), next to the clean signal (grey). Clean means: the same sound, turned down just as much, by a circuit that adds nothing. Two
  parts of the circuit add something. The valves make mostly the second harmonic. The photocell follows each cycle of a low note a little, which makes mostly the third, and changes the
  note itself by as much. Sudden starts of a reduction show up for a moment too. Below about 40 Hz the photocell's part is shown too small: the third harmonic by about 1 dB at 30 Hz and 4 dB at 20 Hz.
  The view is the mean of left and right (mid): what is opposite in the two cancels. Fully bypassed, it shows the input.
- **Gain Reduction:** the gain reduction of the last 10 seconds over the input's level; left and right apart, except in Mono.

### Stereo: Linked, Dual-Mono and Mono

A stereo track runs through two units. **Linked** joins them the way the original's schematic does: both hear the *mean* of left and right and are reduced alike,
so the image stays where it is, but for the small differences below. This has two consequences that differ from most modern compressors:

- A sound on **one side only** counts half, so it is reduced less than the same sound in the middle.
- Sounds of **opposite polarity cancel**. Very wide material, or a track with one channel inverted, may hardly be reduced at all, however loud it is.

If a wide track doesn't react as it should, choose **Dual-Mono** (called Separate up to 0.2.1): each channel then follows its own level, and the image can move a little.

**Mono** is one unit: it hears the mean of left and right, and both sides play the same. Sounds of opposite polarity cancel here too, and then they are gone. Bypass stays stereo.

### No two units are alike

Every new instance draws two of 25 modelled units, one for the left and one for the right; Mono and mono tracks use the first. They differ a little in light sensitivity, attack, release and distortion, but
not in the level of a quiet signal. Only when Gain drives the tubes far into saturation do they also differ in level (up to 0.9 dB at +40 dB in one test), as they do in harmonics. Their numbers stand at the lower right and are saved with the project, which therefore always sounds the same.

- **Tolerance** sets how far they differ. At 100 % two units are 0.1 to 0.2 dB of gain reduction apart on average, at most about 0.5 dB, and for a moment up to 1.2 dB (at the first sound after silence up to 2.6 dB). At 0 % all are the same.
- **Redraw** gives an instance two others. A copied plugin keeps the original's units until you do.
- Projects made before there were units open at 0 % and sound as they did.

The differences are design values, not measurements: how much real units usually differ isn't known here. On a linked stereo track they can move the image a little; set Tolerance to 0 % if it mustn't.

### Automation: VST3 or CLAP

In the CLAP version every change takes effect exactly where it is drawn. The VST3 version takes one value per block of sound, so a change can come up to a block early (about 11 ms at 512
samples and 48 kHz). Every change is then spread over 20 ms, so that nothing clicks. For slow moves the two are alike; use the CLAP where the exact place matters.

### Oversampling: what is running

The processing rate stays within 384 kHz. At 96 kHz the most is therefore 4x, at 192 kHz 2x, and at 384 kHz the model runs at the session's own rate. When something
other than your choice is running, the plugin says so next to the buttons, and why: the sample rate allows no more, or the change waits until playback stops. While playback
is stopped, a change is made without interrupting what you hear. An offline render keeps the same setting from start to end.

## Build and test

You need CMake 3.22 or later, Ninja and Clang (macOS: Xcode; Windows: Visual Studio with clang-cl). The first configure downloads Catch2.

```bash
cmake -S . -B build -G Ninja
```
```bash
cmake --build build
```
```bash
ctest --test-dir build
```

Render a WAV file through the model (macOS and Linux). Here Peak Reduction counts from 0 to 10, so 6 is 60 on the plugin's dial:

```bash
build/leveler-render in.wav out.wav --peak-reduction 6 --mode compress
```

### The plugin

```bash
cmake -S . -B build-plugin -G Ninja -DEBURKLANGLEVELER_BUILD_PLUGIN=ON
```
```bash
cmake --build build-plugin
```

On a Mac this makes plugins for macOS 15 and later; for macOS 12, as in the downloads, add `-DCMAKE_OSX_DEPLOYMENT_TARGET=12.0`.

This also downloads JUCE and the CLAP wrapper. The plugins end up in `build-plugin/EburklangLeveler_artefacts/Release`; nothing is installed.
On Windows, configure in an x64 developer prompt and add `-DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl`. On Linux, add
`-DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++`, after installing the packages listed in
[.github/workflows/build.yml](.github/workflows/build.yml). The Windows and Linux tests need these options too.

## Help wanted

Try it in your host ([what to try](docs/HOST_TESTS.md)), or record a hardware unit for a test nobody has fitted to ([how](docs/CAPTURE_PROTOCOL.md)).

## Documents

[Circuit](docs/CIRCUIT.md), [photocell model](docs/OPTICAL_MODEL.md), [code structure](docs/ARCHITECTURE.md),
[recordings and how to get them](docs/DATASET_SOURCE.md), [validation of the frozen model](docs/VALIDATION.md),
[hypotheses about the circuit, tested](docs/HYPOTHESES.md), [real hosts](docs/HOST_TESTS.md), [open questions](docs/RESEARCH.md). No recordings are included here.

## The name

*Ebur* comes from the Eburones, the ancient people of the region around Tongeren in Belgium, where the developer has his roots. *Klang* is German for
sound: he now lives near Mount Rigi, in German-speaking Switzerland. **Belgian roots. Swiss precision.**

## AI tools

Eburklang Leveler is a human-supervised collaboration with AI tools. Most of the work was done with Claude (Anthropic), supported by GPT (OpenAI),
which did reviews and assessments, and Gemini (Google), which gave occasional assessments and help with the signal processing.
The decisions about sound, design and releases are the developer's.

## Licence

[AGPLv3](LICENSE.md). [Credits](CREDITS.md) for the recordings and libraries, and the [licences of the libraries](THIRD_PARTY_NOTICES.md).

This is an independent project, not affiliated with or endorsed by any maker of audio equipment or plugins. VST is a registered trademark of
Steinberg Media Technologies GmbH.
