# Validation of the shipping model

**Kind: retrospective.** Every recording used here has played some part in building this model or an earlier one, or has been scored before. No unused, legally
usable recordings of the hardware were found (searched again on 2026-12-31: every hit leads back to the two datasets of docs/DATASET_SOURCE.md, or to files without
a licence). An independent validation needs new recordings; "What an independent test needs" says which.

## What is frozen

The model of release 0.1.0, commit `318c0df`: photocell, panel, sidechain valve, driver limit, filters, dial gains, Limit resistor, amplifier level and the unit's
frequency response. `docs/validation/manifest-0.1.0.json` lists every fitted number with the checksums of the parameter file and of the model's source files.
`tools/validation/frozen.py manifest` makes that list from a checkout of the tag. Later code counts as the same model only while its output is identical, sample for sample. An outside review compiled 0.1.0 and 0.1.2 separately and compared 5,282,400 output samples (both modes, four dial positions, 44.1 to
192 kHz, every factor allowed): all bit-identical. Code has been added to `Source/dsp/` since, above all the 25 units of 0.3.0, but at Tolerance 0 % the sound is the same: 0.1.0 and 0.3.2, compiled separately, gave identical output in 480 combinations of sample rate (44.1 to 192 kHz), oversampling, mode, stereo link, dial position and gain (81,048,000 samples, none different; `tools/validation/compare_versions.py`, report `docs/validation/identity-0.1.0-0.3.2.json`; 0.3.0 had given the same). At other Tolerance settings the units differ from the frozen model on purpose.

What keeps it that way: a test compares the shipped constants with the fitted file (`FittedConstantsTests.cpp`), and `tools/release/package.sh` repeats the comparison with 0.1.0 before it packs a Mac release. For judging a later model, everything is
in files a program can read: the constants (`manifest-0.1.0.json`), all scores (`frozen-0.1.0.json`), what each part of the model contributes (`ablation-0.1.0.json`). What was tried and refuted is in docs/HYPOTHESES.md.

## Rules (written and committed before the run)

1. Nothing in the model is fitted, chosen or changed because of this run. The numbers are published whatever they are.
2. Error = level of the model minus level of the recording, 10 ms frames, in dB; positive means too little reduction. Left out: input below -50 dBFS, frames masked by the
   rules of docs/DATASET_SOURCE.md and docs/SECOND_UNIT_CHECK.md, the first second.
3. Every score is given above 15 Hz and for the full band.
4. Four tiers, never mixed:

| Tier | Recordings scored | What is adjusted to the recordings scored |
|---|---|---|
| **1. Frozen, first unit** | Its test recordings, 22 x 61 s | Nothing at all. The unit's other recordings made the model |
| **2. Dial matched, first unit** | The same after 20 s, beside tier 1 on the same seconds | One sidechain gain per dial position, on the first 20 s |
| **3. Frozen, second unit** | Series 3c, music after 790 s, 41 x 6 min | Only the level without compression. Dial numbers are taken literally: 50 is 5.0 |
| **4a. Dial matched, second unit** | The same | One sidechain gain per dial position, on seconds 0 to 120 |
| **4b. Calibrated to the second unit** | The same | Its own constants ("u2." in `tools/fit/params/e.txt`), fitted earlier on other seconds of 3c, and the dial as in 4a |

5. Tiers 1 and 3 are given for the finished model at 4x oversampling and for the fitting tool; the others for the fitting tool.
6. Groups: mode, dial position, depth of the recorded reduction; **onsets** = the first 30 ms after the input rises 10 dB above its loudest 10 ms of the last 100;
   **recovery** = the second after the input's level over 200 ms falls by 10 dB or more. Onsets and recovery only from dial 30 up.
7. **Harmonics:** second and third, size and phase, on the first unit's two sine sweeps (70 Hz to 2.5 kHz), finished model at 4x with its amplifier. These sweeps were used in
   the fit, so this shows how well the model describes them, not how well it predicts. The second unit has no sweeps: unavailable.
8. For each group: signed mean, median and 95th percentile of the size, RMS, largest, number of frames.

# Results (2026-12-31)

Everything, by mode, dial position and depth, is in `docs/validation/frozen-0.1.0.json`; `frozen.py table` prints it. dB; negative = too much reduction.

## Level, all frames

| Tier | RMS above 15 Hz | Mean | Median | 95 % | Largest | RMS full band | Mean | Frames |
|---|---|---|---|---|---|---|---|---|
| **1. Frozen, first unit**, finished plugin | 0.259 | -0.078 | 0.074 | 0.588 | 4.1 | 0.328 | -0.112 | 109,213 |
| The same, fitting tool | 0.259 | -0.084 | 0.074 | 0.593 | 3.7 | 0.331 | -0.117 | 109,213 |
| 1 on the seconds of 2 | 0.277 | -0.088 | 0.079 | 0.634 | 3.7 | 0.359 | -0.130 | 78,071 |
| **2. Dial matched, first unit** | 0.276 | -0.024 | 0.077 | 0.626 | 3.5 | 0.329 | -0.057 | 78,071 |
| **3. Frozen, second unit**, finished plugin | 4.495 | -3.161 | 1.961 | 8.512 | 12.3 | 4.509 | -3.177 | 1,130,608 |
| The same, fitting tool | 4.497 | -3.163 | 1.963 | 8.513 | 12.6 | 4.511 | -3.179 | 1,130,608 |
| 3b. One level matched (added later, see below) | 0.536 | -0.065 | 0.084 | 1.272 | 5.3 | 0.551 | -0.077 | 1,130,608 |
| **4a. Dial matched, second unit** | 0.256 | -0.064 | 0.064 | 0.588 | 4.6 | 0.296 | -0.074 | 1,130,608 |
| **4b. Calibrated to the second unit** | 0.164 | -0.015 | 0.036 | 0.333 | 5.2 | 0.221 | -0.024 | 1,130,608 |

## Onsets, recovery and depth, above 15 Hz: RMS (mean)

| Tier | Onsets | Median / 95 % | Recovery | Median / 95 % | 3-6 dB | 10-15 dB | Over 15 dB |
|---|---|---|---|---|---|---|---|
| **1. Frozen, first unit**, finished plugin | 0.57 (-0.20) | 0.19 / 1.24 | 0.28 (-0.10) | 0.13 / 0.60 | 0.24 (-0.10) | 0.35 (-0.13) | 0.52 (-0.19) |
| The same, fitting tool | 0.57 (-0.21) | 0.20 / 1.28 | 0.28 (-0.10) | 0.13 / 0.61 | 0.24 (-0.11) | 0.35 (-0.14) | 0.52 (-0.21) |
| 1 on the seconds of 2 | 0.65 (-0.27) | 0.24 / 1.44 | 0.29 (-0.10) | 0.14 / 0.62 | 0.25 (-0.12) | 0.37 (-0.13) | 0.55 (-0.18) |
| **2. Dial matched, first unit** | 0.62 (-0.19) | 0.21 / 1.39 | 0.29 (-0.02) | 0.13 / 0.61 | 0.24 (-0.09) | 0.37 (+0.02) | 0.56 (+0.06) |
| **3. Frozen, second unit**, finished plugin | 5.56 (-4.80) | 5.15 / 8.93 | 4.43 (-3.53) | 2.93 / 8.18 | 7.66 (-7.54) | 6.61 (-6.46) | 5.74 (-5.54) |
| The same, fitting tool | 5.55 (-4.79) | 5.12 / 8.93 | 4.44 (-3.54) | 2.94 / 8.19 | 7.58 (-7.42) | 6.64 (-6.50) | 5.70 (-5.51) |
| 3b. One level matched (added later, see below) | 0.95 (-0.04) | 0.42 / 1.88 | 0.59 (-0.09) | 0.18 / 1.32 | 0.82 (-0.39) | 0.98 (+0.70) | 1.45 (+1.35) |
| **4a. Dial matched, second unit** | 0.56 (+0.04) | 0.22 / 1.06 | 0.29 (-0.08) | 0.11 / 0.60 | 0.41 (-0.21) | 0.43 (+0.09) | 0.68 (+0.39) |
| **4b. Calibrated to the second unit** | 0.65 (-0.32) | 0.12 / 1.43 | 0.24 (-0.07) | 0.08 / 0.45 | 0.24 (-0.01) | 0.30 (-0.01) | 0.32 (-0.02) |

Counted: 1,928 onset frames and 61,422 recovery frames in tier 1, 12,604 and 151,005 in tier 3. Frames in a row depend on each other and all rows share one programme, so
the number of independent observations is far smaller; no margins of error are given.

## By dial position, above 15 Hz, RMS

| Dial | 0-20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 100 |
|---|---|---|---|---|---|---|---|---|---|
| **1. Frozen, first unit**, finished plugin | 0.03 | 0.10 | 0.15 | 0.21 | 0.26 | 0.29 | 0.33 | 0.42 | 0.48 |
| **2. Dial matched, first unit** | 0.03 | 0.12 | 0.15 | 0.23 | 0.28 | 0.31 | 0.33 | 0.45 | 0.52 |
| **3. Frozen, second unit**, finished plugin | 0.06 | 0.93 | 2.16 | 3.52 | 4.88 | 6.53 | 7.14 | 6.44 | 6.30 |
| 3b. One level matched (added later, see below) | 0.06 | 0.09 | 0.20 | 0.21 | 0.34 | 0.91 | 0.84 | 0.67 | 0.94 |
| **4a. Dial matched, second unit** | 0.06 | 0.08 | 0.12 | 0.16 | 0.18 | 0.23 | 0.31 | 0.46 | 0.56 |
| **4b. Calibrated to the second unit** | 0.02 | 0.06 | 0.11 | 0.14 | 0.16 | 0.20 | 0.23 | 0.26 | 0.27 |

## Harmonics of the first unit's sweeps, finished plugin at 4x (used in the fit)

| | Windows | Recorded, median | Size: RMS (mean) | Median / 95 % | Phase: RMS (mean) | Median / 95 % |
|---|---|---|---|---|---|---|
| Second, dial 0-10 | 400 | -66 dB | 0.7 dB (-0.0) | 0.3 / 1.6 | 8° (-2) | 2 / 10 |
| Second, dial 20-100 | 1800 | -60 dB | 5.2 dB (-1.3) | 1.8 / 11.5 | 45° (-9) | 13 / 117 |
| Second, dial 20 | 200 | -66 dB | 1.9 dB (+0.9) | 0.5 / 4.1 | 10° (-1) | 3 / 14 |
| Second, dial 40 | 200 | -61 dB | 4.1 dB (-0.6) | 0.6 / 9.2 | 32° (-11) | 6 / 79 |
| Second, dial 60 | 200 | -57 dB | 4.6 dB (-1.8) | 2.1 / 10.4 | 47° (-8) | 17 / 109 |
| Second, dial 80 | 200 | -57 dB | 6.1 dB (-2.3) | 2.9 / 11.3 | 52° (-15) | 26 / 124 |
| Second, dial 100 | 200 | -52 dB | 7.7 dB (-3.2) | 4.0 / 14.0 | 60° (-10) | 27 / 152 |
| Third, dial 0-10 | 400 | -85 dB | 8.3 dB (-1.6) | 6.5 / 14.8 | 97° (+17) | 51 / 172 |
| Third, dial 20-100 | 1800 | -48 dB | 1.7 dB (-0.4) | 1.1 / 3.4 | 10° (-4) | 8 / 20 |
| Third, dial 20 | 200 | -62 dB | 2.1 dB (-0.2) | 1.6 / 3.6 | 12° (-11) | 12 / 20 |
| Third, dial 40 | 200 | -49 dB | 1.9 dB (-1.0) | 1.6 / 3.3 | 10° (-8) | 9 / 18 |
| Third, dial 60 | 200 | -54 dB | 1.1 dB (+0.3) | 0.9 / 1.6 | 11° (+2) | 6 / 25 |
| Third, dial 80 | 200 | -42 dB | 1.1 dB (-0.2) | 0.9 / 2.2 | 7° (-2) | 6 / 12 |
| Third, dial 100 | 200 | -37 dB | 2.1 dB (-0.8) | 0.9 / 5.6 | 14° (-1) | 11 / 26 |

Without compression the third harmonic, about -85 dB, is mostly in the recorded input already, so its row says little.

## What is kept apart

| Question | What speaks to it here |
|---|---|
| Hardware variation | Tier 4a against 4b: what the dial can't account for, 0.26 to 0.16 dB |
| Calibration of the recording | **Can't be separated** from how sensitive a unit is: tier 3 against 3b, 10.8 dB. Needs levels in dBu |
| Calibration of the dial | Tier 3b against 4a, 0.54 to 0.26 dB |
| The photocell itself | Never measured. Recovery and onsets are its traces in the sound |
| Retrospective validation | Everything on this page |
| Independent validation | None yet |

The second unit's 10.8 dB stay out of the plugin, and the two units aren't averaged: two units say nothing about a typical one, and the mean would be a unit that doesn't exist.

## What it means

- **On the unit it was made from, the frozen model predicts the level within 0.26 dB RMS (median 0.07) on recordings not used in the fit**, with nothing adjusted, not even the dial. Earlier versions
  had been scored on them, so it isn't a blind test. In the full band it is 0.33 dB; the last version scored there had 0.37.
- **Matching the dial hardly helps there** (0.277 to 0.276 above 15 Hz): the dial gains from the training recordings hold.
- **The plugin and the fitting tool agree** within 0.003 dB in every total. The oversampling isn't a source of error.
- **With nothing matched, the model does not predict the second unit: 4.5 dB RMS, on average 3.2 dB too much reduction,** and 6 to 7 dB from 65 up. Nobody may claim that a dial number on the plugin gives what the
  same number gives on another unit.
- **Nearly all of that is one number.** Tier 3b wasn't in the rules; it was added when tier 3 came out. Taking 10.8 dB off the sidechain, for all positions alike, brings 4.50 to 0.54 dB. What the 10.8 dB are can't be told
  from the recordings: how sensitive the unit is and what level digital full scale stood for look the same.
- **The shape of the dial** does the next step (0.54 to 0.26), the unit's own constants the last one (0.26 to 0.16), mostly beyond 15 dB of reduction (0.68 to 0.32).
- **Onsets are the weakest point everywhere:** 0.56 to 0.65 dB, usually too much reduction. The second unit's own constants make them worse (0.56 to 0.65), not better: they were fitted to
  music, where onsets are rare.

## One correction

The first run gave 0.36 dB for the finished plugin in tier 1 above 15 Hz, and 0.26 dB at dial 0, where nothing is reduced. The mistake was in the scoring: the model had gone through one 15 Hz filter and the recording through
another. Both now go through the same one. No other row changed, and neither did the model.

## The first sound after loading (plugin, not model)

Two instances with the same settings and units: one gets them before `prepareToPlay()`, the other after it, before any sound. Largest difference of the two outputs in 0.3.1, dBFS, for a loud tone that
starts at once (48 kHz, 4x, 6 s):

| Prepared with the defaults, then loaded | First 20 ms | 20 to 100 ms | Later | Above -100 dBFS for |
|---|---|---|---|---|
| Gain +20 dB | 10.4 | -22.1 | -39.6 | 0.38 s |
| Peak Reduction 70 | -11.1 | -44.5 | -64.4 | 0.49 s |
| Peak Reduction 100 | -16.0 | -52.3 | -82.2 | 0.18 s |
| Limit, Peak Reduction 80 | -11.7 | -47.2 | -70.8 | 0.27 s |
| Dual-Mono, Peak Reduction 80 | -12.3 | -47.8 | -70.1 | 0.28 s |
| Linked, Peak Reduction 80 | -12.4 | -47.1 | -69.3 | 0.31 s |
| Mono | -9.9 | -43.0 | -61.4 | 1.09 s |
| Mono, left and right opposite | -4.2 | -83.3 | -103.2 | 0.09 s |
| Bypass | none | none | none | 0.00 s |
| Tolerance 0 | -11.3 | -44.6 | -63.4 | 0.49 s |
| Tolerance 50 | -11.2 | -44.1 | -62.4 | 0.53 s |
| Everything | 3.6 | -34.2 | -58.9 | 2.14 s |

Since then the two are bit-identical, and report the same latency, in every combination tested. Also found: after a call without samples 0.3.1 ignored the oversampling of a loaded state.

**What the tests cover.** Each row runs every combination of its second column and holds the rest still. The product of all rows isn't tested.

| Test | Every combination of | Held still | Comparisons |
|---|---|---|---|
| Settings | the 12 rows above; loaded as a state, as a state and then a reset, or set one by one; no transport, stopped, playing, offline | 48 kHz, 4x | 144 |
| Oversampling | prepared at 2x, 4x, 8x; loaded with 2x, 4x, 8x; a call without samples before, after, both, neither; no transport, playing, offline | "Everything", loaded as a state, 48 kHz | 108 |
| Sample rate | 44.1, 96, 192, 384 kHz; playing, offline | "Everything", loaded as a state, 8x chosen (runs at 8x, 4x, 2x, 1x) | 8 |
| CLAP: a change inside the first block | Gain, Peak Reduction, Mode, Stereo, Mono; at sample 0, 1, 2, 100, 257, 511; a call without samples before it or not | Tolerance 0, 48 kHz, 4x, playing | 60 |
| CLAP: values that come with a call without samples | the same five controls | the same | 5 |
| CLAP: Oversampling chosen at the first sample | 2x, 8x; stopped, playing; with the samples, after an empty call, with the empty call | Tolerance 0, 48 kHz | 12 |

The first three run the plugin's code in stereo and blocks of 256 (`FirstBlockTests.cpp`), the others the finished CLAP file in blocks of 512 (`AutomationTests.cpp`). A change at sample 0 counts at once; from sample 1 on it glides, as sound has begun.
Oversampling chosen while the transport plays waits, because it moves the latency; a loaded state's doesn't. One routine sets all starting values, whatever the rate and factor, so "Everything" stands for the other rows there.
Not tested for the first block: the other eleven rows at other factors and rates, 88.2 and 176.4 kHz, mono tracks, other block sizes, the VST3 file by itself, hosts other than REAPER.

Nothing else changed. This was measured once, on 2027-01-01, and isn't part of the tests: 180 runs of the plugin before and after (five rates, every factor, Tolerance 0, 50 and 100 %, controls moved on the way), 22 million samples, are bit-identical where the settings came first, and so are 62 files rendered in REAPER,
where the fault never showed. Units are drawn at random for each run, so the figures move a little. Repeat: `EburklangLevelerPluginTests "[first-block-report]"`.

## Who has used the test recordings

The one record for Eburklang Leveler and Eburklang Opto, which share these recordings: the test part of the LA-2A recordings by Simionato and Fasciani (`LA2A_analog_test.pickle`, 22 recordings of 61 s: dial 0 to 10,
Compress and Limit; docs/DATASET_SOURCE.md). Written on 2027-01-02 from both projects' documents and commit dates; nothing was opened or scored for it.

**All 22 have been scored, so none can give an independent result any more, for either plugin.** A frozen model can still be scored on them, but the result is retrospective.

| Date | Plugin | What was scored | Recordings | Adjusted to them | Result, RMS dB |
|---|---|---|---|---|---|
| 2026-12-30 | Leveler | Models A, B and C, once. B is Opto's earlier Fix/2A recovery, refitted | All 22 | Nothing | 0.825, 0.581, 0.598 |
| 2026-12-30 | Leveler | Model D, once. Added after the scores of A to C were known; the reason came from the training recordings | All 22 | Nothing | 0.419 |
| 2026-12-31 | Leveler | Model E, an early version, as part of its final score (docs/DEEP_REDUCTION.md). Seventeen changes followed, none prompted by it | All 22 | Nothing | 0.368 |
| 2026-12-31 | Opto | Fix/2A with its old and its new release, when the new one was finished | 16: dial 3 to 10 | Threshold, ratio and knee | 0.856 old, 0.679 new |
| 2026-12-31 | Opto | The same two again, after an outside review, with the tool that is in use now; also in groups, with the places of the largest errors | The same 16 | Matched: threshold, ratio and knee. Frozen: nothing | Matched 0.861 and 0.677, frozen 1.102 and 0.885 |
| 2026-12-31 | Leveler | The model of 0.1.0, tiers 1 and 2 of this page. Run again after a mistake in the scoring ("One correction") | All 22 | Tier 1: nothing. Tier 2: one gain per dial position | Tier 1: 0.259 above 15 Hz, 0.328 full band |

Leveler's first three rows are for the full band. Opto's figures come from another tool with other rules for which frames count, so they can't be compared with Leveler's. Apart from scoring, Leveler looked at the test part when it prepared the
recordings: ranges, levels and alignment, and the frames that are unusable at dial 0.

Both projects write that they chose nothing by these scores. Opto's frozen result is retrospective too: its fit hadn't seen the recordings, but Leveler had scored them the day before, and Opto itself in its first, matched score. Until 2027-01-02 Opto's documents called it independent; the figures are the same.

**What the records leave open**

- The time of day. Only the dates are written down; the order within 2026-12-31 is taken from the commits, which came after the runs.
- How often a tool was started. "Once" is what the documents say about A to D and about Opto's new release; repeated runs of the same model aren't counted anywhere.
- Whether anyone listened to the test recordings or looked at their waveforms.
- When Opto's 95 % intervals were worked out, which draw on the same 16 recordings.

Since then neither project's documents mention another use. The converted recordings were removed on 2026-12-31; later that day Opto noted that it couldn't repeat its score for that reason.

### Reservations

Before opening any of the test recordings, in either project: add a row here, and only then open them. One project at a time: while a row has no outcome, the other one waits. Afterwards fill in the outcome and add a row to the table above.

| Date | Plugin | Purpose | Which recordings | Outcome |
|---|---|---|---|---|

None so far.

## What an independent test needs

The recording plan, with test signals and rules: docs/CAPTURE_PROTOCOL.md. In short: a unit nobody has fitted, its level calibration written down (dBu for digital full scale), recorded once and kept closed until the model and the rules are fixed:
one hour with tones and music at five dial positions in both modes, isolated onsets after 10 s of quiet, 20 s of a quiet tone after 10 s of a loud one, a sweep at two levels and both polarities, and ten minutes in the dark before one
of the passages. A resistance reading of R7 and a photograph of the board would answer more than any of it.

## Repeat it

```bash
<python with NumPy> -I tools/validation/frozen.py run build data/converted <work folder> out.json
```
