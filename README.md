<div align="center">

# ECHOLIVITY SDD-3000

### A digital delay with rack-era character. Built for Ableton Live 12.

An independent Max for Live instrument inspired by the sound, signal flow and hands-on workflow of the 1982 Korg SDD-3000.

[**Download the device**](dist/ECHOLIVITY%20SDD-3000.amxd) · [Manual](docs/MANUAL.md) · [Installation](docs/INSTALL.md) · [Listen to examples](#hear-it)

<br>

<img src="docs/echolivity-sdd3000-concept.jpg" alt="Hardware-inspired ECHOLIVITY SDD-3000 concept render" width="860">

<sub>Hardware-inspired concept artwork — not a product photograph or a screenshot of the software.</sub>

<br>

<img src="https://img.shields.io/badge/ABLETON-LIVE%2012-ff764d" alt="Ableton Live 12">
<img src="https://img.shields.io/badge/MAX%20FOR%20LIVE-REQUIRED-cb8b4b" alt="Max for Live required">
<img src="https://img.shields.io/badge/RELEASE-rc9%20conditional-f0a33a" alt="Release candidate 9 conditional pass">
<img src="https://img.shields.io/badge/LICENSE-GPL--3.0-5fc7d6" alt="GPL 3.0">
<a href="https://github.com/Echolivity/echolivity-sdd-3000/actions/workflows/tests.yml"><img src="https://github.com/Echolivity/echolivity-sdd-3000/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>

</div>

---

> **Release status — v1.0.2-rc9 · Conditional pass**
>
> This is a release candidate, **not a production-ready release**. Automated DSP and static checks pass with one documented limitation. Selected workflows have been tested by the owner in Live 12.4.6 / Max 9; other host checks and release blockers remain open. Read the [release decision](docs/validation/RELEASE_DECISION.md) before using it in a critical session.

## The sound of a machine you can play

This is more than a digital repeat button. The independently written gen~ engine puts the delay memory, converter character and feedback path at the centre of the instrument. Shape the repeats as they circulate, push the loop towards self-oscillation, or send it out through other Live effects and bring it back.

| **Play the time** | **Make the loop speak** |
|---|---|
| 0–1023 ms delay, tempo sync, crossfade or pitch-bending glide | Internal, external or combined feedback; polarity inversion and freeze |
| Clock modulation for flanging, vibrato, doubling, stepped jumps and random drift | Regeneration filters, converter clipping and soft saturation |

| **Move beyond the box** | **Make it yours** |
|---|---|
| External send/return loop with calibration and latency compensation | Nine factory programs, editable settings, WRITE, automation and MIDI mapping |
| Four stereo/output modes, width, balance and wet-only operation | Push / Configure banks and Live modulators in Mod mode |

## Built for dub-style feedback work

- **A delay that changes character:** choose straight or synced time, then switch between a short crossfade and a glide that bends pitch during time changes.
- **A living regeneration path:** LOW and HIGH filters sit inside the loop, so each repeat can lose weight and brightness as it fades.
- **Feedback you can push:** raise FEEDBACK into self-oscillation; the converter keeps the loop bounded. HOLD captures the delay memory and repeats it.
- **An effects loop that comes back around:** route repeats through reverb, filtering, EQ or distortion on another Live track. CAL measures the round-trip delay; LOOP COMP offsets it in EXT mode.
- **Modulation with musical range:** TRI, SQR, RND and ENV cover movement from vibrato and doubling to stepped changes and envelope-driven bends.

## See the signal path

<div align="center">
  <img src="docs/img/signal-flow.svg" alt="ECHOLIVITY SDD-3000 signal flow" width="820">
  <p><sub>Signal flow through the delay and regeneration paths.</sub></p>
</div>

<details>
<summary><strong>More engineering views</strong></summary>

### Panel layout

<img src="docs/ui_preview.png" alt="Generated panel layout preview" width="820">

<sub>Generated from the device layout geometry; this is not a capture from Ableton Live.</sub>

### Tone changes inside the loop

<img src="docs/img/regen_filters.png" alt="Regeneration loop filter response" width="820">

<sub>A single click through LOW 500 Hz and HIGH 2 kHz filtering: successive repeats lose top and bottom.</sub>

### Bounded self-oscillation

<img src="docs/img/self_oscillation.png" alt="Self-oscillation level plot" width="820">

<sub>At higher feedback settings the repeats sustain while the converter bounds the level.</sub>

<sub>Plots are rendered from the C build of the shipped gen~ code. They are simulations, not recordings of the device running in Live.</sub>
</details>

## Hear it

Short examples rendered from the project:

| Example | What to listen for |
|---|---|
| [Classic echo](audio_examples/01_classic_echo.wav) | The core delay character |
| [Dub regeneration sync](audio_examples/03_dub_regeneration_sync.wav) | Repeats building in time |
| [Vibrato](audio_examples/06_vibrato.wav) | Clock modulation and pitch movement |
| [Random drift](audio_examples/07_random_drift.wav) | Unsteady, wandering repeats |
| [Filters in the loop](audio_examples/10_filters_in_loop_LOW500_HIGH2k.wav) | Progressive tonal change |

[Musical evaluation and listening notes](docs/validation/MUSICAL_EVALUATION.md)

## Download and install

<div align="center">

### [Download ECHOLIVITY SDD-3000.amxd](dist/ECHOLIVITY%20SDD-3000.amxd)

</div>

1. Download the .amxd device.
2. Drag it onto an audio track or return track in Ableton Live 12.
3. Follow the [installation guide](docs/INSTALL.md), then use the [manual](docs/MANUAL.md) for controls, routing and operating details.

**Requirements:** Ableton Live 12 and Max for Live.

## Current build: rc9

The current release candidate fixes two defects found in Live: every on/off switch came up inverted when the device loaded (since rc3), and clicking **M** while already in M threw away panel edits (D-2). The sound, all 163 parameters and the 120 factory programs are unchanged from rc8. Checked in Live 12.4.6 on 4 Dec 2026 with these results:

- **Passed:** L-1 (clean load), L-7a (`.adv` hot-load, D-1), L-7b (D-2) and L-8 (Set save and reopen).
- **Passed, display only:** L-6 and L-6b (tempo sync and triplets), and L-11 (sample-rate change).
- **Passed in part:** L-4 (Delay Time automation lane only) and L-14 (Live reports 0 samples latency).

Recent milestones:

- **rc9 — switches and D-2:** on/off switches no longer flip at load; re-clicking M keeps edits. The Live checks above passed.
- **rc8 — LFO pointers:** 6/6 owner checks passed in Live 12.4.6.
- **rc7 — REVERSE:** REV, ALT and ALT R modes; 11 of 13 owner checks passed, with two checks still open.
- **rc6 — SEND / RTN menus:** 7/7 native routing checks passed in Live 12.4.6 / Max 9.

These results cover only the named checks. They do not close the remaining release blockers. In particular, the hardware-reference alias-image finding (HW-1) remains open, as do other Live validation items. See the [release decision](docs/validation/RELEASE_DECISION.md), [live checklist](docs/LIVE_VALIDATION_CHECKLIST.md) and [outstanding issues](docs/OUTSTANDING_ISSUES.md).

## Documentation and validation

| Document | What it covers |
|---|---|
| [User manual](docs/MANUAL.md) | Controls, signal flow, operation and external loop |
| [Installation guide](docs/INSTALL.md) | Setup and first run |
| [Release decision](docs/validation/RELEASE_DECISION.md) | Go/no-go status and production requirements |
| [Live validation checklist](docs/LIVE_VALIDATION_CHECKLIST.md) | Remaining manual host tests |
| [Test report](docs/TEST_REPORT.md) | Engine, static, performance and regression evidence |
| [Outstanding issues](docs/OUTSTANDING_ISSUES.md) | Known limitations and unresolved defects |
| [Hardware reference](docs/validation/HARDWARE_REFERENCE.md) | Comparison against documented 1982 specifications |
| [Changelog](CHANGELOG.md) | Version history |
| [Documentation index](docs/README.md) | All project documentation |

### Validation snapshot

| Area | Current evidence |
|---|---|
| Engine tests (C build of exact gen~ code; not Live) | 56 PASS · 1 known-limitation FAIL (D-3) · 57 total |
| Static device checks | 20/20 PASS |
| Reproducibility | 7/7 PASS |
| Hardware-reference suite | 28 consistent · 5 inconsistent · 9 without a documented reference |
| Ableton Live / Max | Selected owner checks passed; remaining items open |
| Release decision | **Conditional pass — not production-ready** |

The test report distinguishes automated evidence from checks performed in Live. C-build CPU figures are not measurements of Live or Max performance. For the full evidence and caveats, read [TEST_REPORT.md](docs/TEST_REPORT.md).

## Rebuild and test

**Toolchain:** Python 3.9+ with NumPy and SciPy, plus a C compiler. The documented toolchain is tested on Linux; Windows (MinGW-w64) and macOS (clang) are not verified.

~~~bash
python3 tools/make_gen.py
python3 tools/build_amxd.py
python3 tests/run_tests.py
python3 tools/inspect_amxd.py
python3 tools/make_report.py
python3 tools/verify_release.py
~~~

The test runner exits non-zero on an unexpected failure. One known pre-existing limitation (D-3) remains documented; this is not an all-pass result.

## Project and licence

ECHOLIVITY SDD-3000 is an independent homage, not a component-level replica or an official Korg product. Korg and SDD-3000 are trademarks of their respective owner. The software is released under the **GNU General Public License v3.0**; see [LICENSE](LICENSE). Provided without warranty.

<div align="center">
  <sub>Built for hands-on delay work, feedback experiments and musical accidents.</sub>
</div>
