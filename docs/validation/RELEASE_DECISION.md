# Release decision — ECHOLIVITY SDD-3000 v1.0.2-rc9

## Decision: CONDITIONAL PASS — **not ready for v1.0.2 production release**

No critical defect has been **reproduced**. Ableton Live validation is **partial**:
- The owner ran selected checklist items in Live 12 Suite on Windows on rc3/rc4 (see "Owner's Live 12 results" below).
- The rc6 SEND / RTN routing menus passed all **7** native checks in Live 12.4.6 / Max 9 (`RC6_SEND_RTN_LIVE_TEST.md`).
- The rc7 REVERSE modes passed 11 of 13 Live checks (Live 12.4.6, 2026-11-14, owner-reported). Checks 1 and 2 are not run.
- The rc8 LFO pointers passed all 6 Live checks (`LFO_POINTER_LIVE_TEST.md`).
- rc9 (2026-12-04, Live 12.4.6) fixed two defects found in Live: every on/off switch came up inverted at load, and re-clicking M discarded edits (D-2). On rc9 these checks passed:
  - in full: L-1, L-7a, L-7b and L-8;
  - display only: L-6, L-6b and L-11;
  - in part: L-4 (Delay Time lane only) and L-14 (reported latency only).
  
  L-12 was only partly observed. Details are in `CHANGELOG.md` and `docs/LIVE_VALIDATION_CHECKLIST.md`.
- Every other checklist item is still **not run**.

D-1 (`.adv` hot-load), predicted as likely high-severity from the shipped wiring, was **not reproduced**: on rc9, L-7a restored the saved values.

The rc6 result covers **routing only**. It is not evidence about sound quality. rc7 adds REVERSE but leaves the forward signal path bit-identical to rc6, so HW-1 (alias images) and HW-2/HW-3 are exactly as open as before.

*Earlier status (before the owner's rc3 testing, kept for the record):* every mandatory Live item was BLOCKED because no Live/Max environment was available and the requester's computer was not linked. This no longer describes the current state.

**Production release requires all of:**
1. `docs/LIVE_VALIDATION_CHECKLIST.md` executed in Live 12 (L-1 … L-15) with results recorded in `LIVE_INTEGRATION_REPORT.md`.
2. **L-7a (D-1)** passes: the fix is applied in rc3, so the hot-loaded `.adv` must restore TIME 500 / FEEDBACK 6. If it still shows 380 / 3, the decision becomes **FAIL** for preset functionality. *rc9: PASS (2026-12-04).*
3. **L-5d (CAL / LOOP COMP)**, **L-6b (triplets)** and the UI-2 console check pass in rc5 or later. (L-5b and L-5c passed in rc4.)
4. **L-7b (D-2)** run and dispositioned the same way. *rc9: D-2 reproduced on rc8, fixed in rc9, PASS (2026-12-04).*
5. Decide on D-3: defer to v1.0.3 (recommended) or fix now (changes start-up output only).
6. **REVERSE** native checks (`REVERSE_LIVE_TEST.md`) pass.
7. A recorded decision on **HW-1** (see "Hardware-reference validation" below), backed by a listening review.

## Release-blocker status (rc9)

| Item | Status | Evidence that closes it |
|---|---|---|
| rc9 switch flip at load, D-2 | **PASS** (Live 12.4.6, 2026-12-04): fresh device shows every switch at its default (L-1); re-clicking M keeps edits (L-7b) | Closed |
| rc8 LFO pointers | **PASS** (6/6, Live 12.4.6) | Closed: `LFO_POINTER_LIVE_TEST.md` |
| rc7 REVERSE (OFF / REV / ALT / ALT R) | **Partial:** checks 3–13 PASS in Live 12.4.6 (owner-reported; CPU values not recorded). Not run: 1 (Max Console with the device open in Max), 2 (OFF identical to rc6 by ear). Offline: OFF bit-identical to rc6 | Checks 1 and 2 recorded |
| rc6 SEND / RTN routing menus | **PASS** (7/7, Live 12.4.6 / Max 9, device at `c03aabb`) | Closed: `RC6_SEND_RTN_LIVE_TEST.md` |
| L-1 load, L-2, L-7, L-9, L-15, L-5b, L-5c, L-13 (no dropouts) | **PASS** on rc4 (owner, Windows) | Closed for rc4. rc6 changed the panel (new menus), so L-15 is worth a re-look on rc6 |
| UI-2 console flood (fixed in rc5) | **Not formally confirmed.** rc6 test 1 reported a clean Max for Live console on load | Run the L-1 console check on rc6 with the device open in Max, and record it |
| L-7a (D-1 `.adv` hot-load) | **PASS rc9** (2026-12-04): hot-loaded `.adv` restored TIME 500 / FB 6 / PRE off / BYPASS on. Program-3 variant: open | Program-3 variant |
| L-7b (D-2 program re-select) | **PASS rc9** (2026-12-04): M stays 500 (rc8 failed: 380). In program 3, re-clicking reverts unsaved edits, by design | Closed |
| D-3 (first 25 ms after creation) | **Open, decision pending** | Owner decision: defer to v1.0.3 or fix |
| L-5d CAL / LOOP COMP, L-6b triplets | L-5d: **open, not run in Live** (simulation only). L-6b: display part **PASS rc9** (1/8T 167, 1/16T 83, 1/32T 42 ms); echo spacing by ear and rc4-Set recall open | L-5d result; L-6b by ear |
| L-8 Set save / reopen | **PASS rc9** (2026-12-04): panel and edited program 1 restored after reopening twice | Closed (ramps at load by ear: open) |
| L-4, L-6, L-11, L-14 | **Partial PASS rc9:** L-4 Delay Time lane; L-6 and L-11 display parts; L-14 reported latency 0 | Other L-4 lanes and recorded moves; L-6 by ear; L-11 noise burst by ear; L-14 dry-path null test |
| L-12 invalid input | **Partial rc9:** no latch after a NaN/inf source stops; "valid audio returns" not confirmed | L-12 completed |
| L-3, L-5, L-10; L-13 CPU % | **Open, not run** | Checklist results |
| HW-1 alias images | **Open, not fixed in rc6 / rc7 / rc8 / rc9** | A fix merged after its own audit, native test and listening review; or a recorded decision to ship with it documented |
| HW-2, HW-3 | **Open, minor** | Disposition (fix or document) |
| Reproducibility | **PASS 7/7** (2026-11-24, rc8 tree). `experiments/hw1/bench_hw1.c` is hand-written benchmark source, now allowed like `tests/bench_engine.c` | Closed |

## What was verified (executed)

| Area | Result |
|---|---|
| rc1 package integrity | archive hash matches the published value; 63/63 manifest entries verified |
| DSP regression (C translation of the exact gen~ code) | 43/44 PASS; 1 known minor (D-3, pre-existing since v1.0); all 41 rc1 measurements identical |
| v1.0.1 → rc1 A/B | 47/47 scenarios bit-identical apart from the two intended fixes |
| Static device checks | 20/20 (rc3: +LFO Mod mapping, +D-1 wiring and order; rc4: +UI-1, 4-channel I/O) |
| EXT regeneration loop (C build, simulated routing) | INT bit-identical to rc3; EXT −3.01 dB/pass at RETURN 5 (= FEEDBACK 5); bounded; NaN-safe; click-free switching |
| **Live 12 Suite, Windows (owner)** | device loads, Max Console clean; UI-1 (blank panel) found and fixed, panel now displays |
| **Live 12.4.6 / Max 9 (owner), rc6** | SEND / RTN routing menus 7/7 PASS (`RC6_SEND_RTN_LIVE_TEST.md`) |
| **Live 12.4.6 / Max 9, rc9** (2026-12-04, run by Claude on the owner's machine) | switch-flip and D-2 fixes confirmed; L-1, L-7a, L-7b, L-8 PASS; L-4, L-6, L-6b, L-11, L-14 partial PASS; L-12 partial (`CHANGELOG.md` rc9) |
| Parameter / preset compatibility vs v1.0.1 (static) | 158/158 definitions identical; factory programs unchanged since v1.0 |
| CPU (C build) | flat across block sizes, automation and HOLD + FB 10; same as v1.0.1 |
| Latency | PDC 0 declared; direct path 0 samples (C build) |
| Reproducibility | 7/7 (`docs/REPRODUCIBILITY.json`, rc8 tree; `docs/TEST_REPORT.md` regenerated) |

## Hardware-reference validation (added after rc5; device unchanged)

Against the 1982 Korg documentation, not an original unit (`HARDWARE_REFERENCE.md`): 28 measurements consistent, 5 inconsistent, 9 without a usable documented reference.

- **HW-1 (significant):** the clock-domain conversion creates in-band alias images, for example a 1 kHz image only 10 dB below a 17 kHz tone at a 48 kHz host. Total distortion + noise at 1 kHz is 0.28 % against the SM's 0.03 % typical.
  - Not a functional defect, and the existing engine and static results don't change.
  - It is the largest measured deviation from the documented hardware, and it could colour bright material.
  - **Recommendation:** listen for it (cymbals and hats through long feedback) and decide on a resampler investigation before a production release.
  - **Status at rc6:** not fixed. Remediation candidates exist on separate branches and are not merged; rc6 does not contain them. The rc6 routing validation does not bear on HW-1.
- **HW-2 and HW-3 (minor):** the HIGH cut's top-octave slope, and 17 kHz response marginally beyond −3 dB at 48 / 96 kHz.

Every feature remains **HARDWARE UNVERIFIED**: no original unit was available. The decision stays **CONDITIONAL PASS**.

## Owner's Live 12.4.6 results (rc6)

SEND / RTN menus: load with a clean console, destination and source lists, full EXT loop from the menus, following routing changes made in Live, routing persistence across save / reopen, track rename / add / delete, and unchanged INT mode and factory programs: **7/7 PASS** (`RC6_SEND_RTN_LIVE_TEST.md`). No other checklist item was run in this session.

## Owner's Live 12 results (rc3/rc4)

Load, panel, sound without clicks, HOLD, program memory, LFO Mod mapping, external loop routing and 8 instances without dropouts: **PASS** (`LIVE_INTEGRATION_REPORT.md`). Found and fixed: UI-1 (blank panel, rc4), UI-2 (console flood, rc5). Still open: D-1 `.adv` hot-load (L-7a), automation, Set reopen, sample-rate change, and the new rc5 items.

## What changed in rc8

- **Feature (owner request):** LFO pointers. A click-through Max `dial` (Needle mode) over each of the 13 knobs follows the value the knob sends to the DSP, so Mod-mode modulation is visible on the knob. Geometry measured from the owner's Live screenshot.
- **Unchanged:** DSP, all 163 parameters, Push banks and factory programs identical to rc7.
- **Validation:** static checks 20/20; Live 12.4.6 6/6 PASS. REVERSE: 11 of 13 Live checks PASS.

## What changed in rc7

- **Feature (owner request):** REVERSE menu: REV (every repeat backwards), ALT (forwards first, then alternating), ALT R (backwards first). A separate reverse memory and D/A path, computed only while a mode is on.
- **Unchanged:** REVERSE OFF is bit-identical to rc6 on all outputs; 162/162 existing parameters, Push banks and factory programs identical. One new parameter (Reverse, 163 total) and a new Push bank, not stored in programs.
- **Offline:** engine tests 56/57 (6 new; D-3 known), static checks 20/20, preset compatibility vs rc6 6/6. **Not yet tested in Live.**

## What changed in rc6

- **Feature (owner request):** SEND / RTN menus on the panel select the external-loop send and return tracks through the Live Object Model (`v8.codebox`, Live 12.2+ / Max 9). Live saves the routing with the Set.
- **Unchanged:** gen~ DSP byte-identical to rc5; 162/162 parameters, Push banks and factory programs identical. Engine tests 50/51 (known D-3), static checks 20/20, mock routing test 10/10.
- **Interface:** the WRITE help text moved to the manual to make room for the menus.

## What changed in rc5

- **UI-2 fix** (console flood).
- **Owner requests:** triplet divisions (1/16T, 1/32T appended; musician labels), LOOP COMP + CAL for the external loop. LOOP COMP 0 / old divisions are bit-identical to rc4.
- **Documentation** from the musical evaluation (P1, P3, P5, P6).

## What changed in rc4

- **UI-1 fix** (blank panel in Live, confirmed fixed by the owner).
- **Feature (owner request):** external regeneration loop, FB ROUTE / RETURN, device in/out 3-4. DSP changed only on that path; INT is bit-identical to rc3.

## What changed in rc3

- **Feature (owner request):** Modulation Mode *Additive* on the 13 continuous knobs, so Live's LFO and modulators can map them in **Mod** mode.
- **D-1 fix:** one cord in the start-up sequence plus recall order (Program first).
- **Unchanged:** GenExpr/DSP (byte-identical; all 44 engine tests give the same results), sound, factory programs, parameter names, types, ranges and initial values, interface (`docs/ui_preview.png` byte-identical). Static checks: 19/19.
