# Tunes

Tune files (`.msq`) for the MSPNP-Pro, one file per change. File names start with the date.

**In the ECU now:** most likely `2026-12-28_step17-idle-pullaway.msq`. It was loaded on 2026-12-28 with the key on and the engine off, and the tune TunerStudio saved afterwards matches it. The engine has not been run on it, so neither the load nor the burn is confirmed from a log.

**Last tune the engine ran on:** `2026-12-28_step16-ve-drive4.msq`, burned 2026-12-28. The ECU restarted before the drive home and still ran it.

Every file listed below is in this folder.

## History

| File | Change from the one before |
|---|---|
| `2026-12-28_step17-idle-pullaway.msq` | **Latest loaded** (2026-12-28, engine off; not yet run). For the pull-away stall, built on step 16. Close Delay (`pwmidle_close_delay`) 3 → 0 s, so the idle valve no longer shuts while the throttle is open. Also VE Table 1 at 1,800 rpm: 90 kPa 71.6 → 73.7 and 100 kPa 73.8 → 76.0 (+3%). Three values, nothing else. Two kinds of change in one file on purpose: the two cells are too small to be worth a separate load and cannot affect a pull-away |
| `2026-12-28_step16-ve-drive4.msq` | Burned and driven 2026-12-28. Heavy-load fuel from the fourth drive (`2026-12-28_15.44.47.mlg`), built on step 15. Only VE Table 1 differs, 9 cells, all richer, as kPa / rpm: 70/1800 68.5 → 69.9, 70/2300 66.7 → 68.9, 70/2900 69.8 → 72.2, 80/1800 68.1 → 71.1, 80/2300 69.1 → 71.0, 80/2900 70.3 → 73.1, 90/2900 73.4 → 75.3, 100/2900 74.9 → 76.7, 110/2900 75.0 → 77.1. A judgement call: each cell had only 0.7–3.8 s of data, from a looser steady filter, and the fitted corrections were applied in full because every band read lean |
| `2026-12-28_step15-ve-drive3.msq` | Loaded and driven 2026-12-28. From the third drive (`2026-12-28_15.32.02.mlg`), built on step 14. Only VE Table 1 differs, 6 cells: 25/2900 48.1 → 49.0, 30/2300 50.4 → 49.5, 45/2900 61.0 → 62.8, 50/2900 62.2 → 66.4, 60/2900 66.6 → 69.8, 70/2900 68.0 → 69.8. The 70/2900 cell had only 1.7 s of data and was raised by the full fitted amount so it does not sit below the 60 kPa cell |
| `2026-12-28_step14-ve-drive2.msq` | Burned and driven 2026-12-28. From the second drive (`2026-12-28_15.08.20.mlg`), built on step 13. Only VE Table 1 differs, 19 cells: 20/1500 37.4 → 36.6, 20/1800 35.0 → 32.6, 20/2300 37.4 → 35.3, 25/1800 40.7 → 41.4, 25/2300 43.6 → 41.7, 30/1800 50.8 → 52.7, 30/2300 51.4 → 50.4, 30/3400 53.9 → 52.4, 35/2300 54.8 → 55.8, 35/2900 53.4 → 57.7, 35/3400 57.8 → 53.2, 40/1500 56.8 → 57.9, 40/1800 58.1 → 59.3, 40/2900 56.6 → 60.6, 45/2300 64.9 → 63.3, 45/2900 58.3 → 61.0, 50/2300 65.2 → 63.9, 50/2900 60.2 → 62.2, 60/2900 65.2 → 66.6. New method: each steady sample is spread over the four cells around it with the ECU's own interpolation weights and the corrections are fitted together, then scaled by data (none under 1 s, full at 5 s), with anything under 1.5% dropped and an 8% cap. Idle samples are left out |
| `2026-12-20_step13-ve-drive1.msq` | Burned 2026-12-20, driven 2026-12-28. First fuel-table correction from a drive (`firstdrive.mlg`), built on step 12. Only VE Table 1 differs, 16 cells, as kPa / rpm: 20/1500 37.8 → 37.4, 20/1800 37.4 → 35.0, 20/2300 39.7 → 37.4, 25/1500 39.9 → 39.4, 25/2300 44.4 → 43.6, 30/1800 51.6 → 50.8, 30/2300 54.0 → 51.4, 35/1500 51.0 → 52.6, 35/1800 52.4 → 53.0, 35/2900 52.1 → 53.4, 40/1200 51.4 → 52.0, 40/1500 54.5 → 56.8, 40/1800 57.6 → 58.1, 40/2900 53.4 → 56.6, 45/2900 57.0 → 58.3, 60/2300 63.5 → 64.3. Each cell moves by its measured error scaled by how much steady data it had (full weight at 5 s, none under 1 s, errors under 1.5% left alone). The idle cells are untouched |
| `2026-12-20_step12-idle-fuel.msq` | Loaded, burned and driven on 2026-12-20. Idle fuel, built on step 11. VE Table 1 at 500 / 700 / 1200 rpm: 30 kPa row 38.9 / 39.5 / 40.0 → 42.4 / 43.1 / 43.6, 35 kPa row 46.1 / 47.9 / 49.5 → 47.5 / 49.1 / 51.0. AFR Table 1 at 800 and 1100 rpm, 30 and 40 kPa rows: 14.5 → 14.2. Ten cells, nothing else. Aimed at a warm idle near 14.2 (about 14.4 heat-soaked) and a flatter VE slope across the idle range, to cut the idle hunt. Two tables in one file, because both move the same thing, the idle mixture |
| `2026-12-18_step11-idle-hang.msq` | Loaded 2026-12-20. Idle hang after a rev. Closed-loop idle initial values looked up by coolant instead of intake temperature; the table's temperature axis 20 / 50 / 80 / 110 / 140 → 20 / 60 / 100 / 160 / 200°F; the 160 and 200°F rows 37.6 / 41.9 / 45.9 / 49.8 / 53.7% → 26.7 / 31.0 / 34.9 / 38.8 / 42.7% for targets 800–1,600 rpm. The 20, 60 and 100°F rows are unchanged |
| `2026-12-18_step10-cat-fuel-cut.msq` | For the catalytic converter: overboost protection "Both" → "Fuel Cut", and the AFR-safety spark-kill time 0.5 → 0.0 s. Nothing else changes: the cut stays at 115 kPa with 10 kPa hysteresis and AFR safety stays on |
| `2026-12-15_step9-boost-guard.msq` | Overboost cut 191 → 115 kPa (fuel and spark cut, 10 kPa hysteresis unchanged), so the engine cannot make more than about 2 psi by accident during no-boost tuning. Raise it to about 170 kPa for the first boost run |
| `2026-12-15_step8-crank-rpm.msq` | Cranking RPM 700 → 400. Fixes the hot-restart stall |
| `2026-12-13_step7-timing-set.msq` | Use Table, Trigger Angle -19 |
| `2026-12-13_step6-use-table.msq` | Fallback only (Use Table with Trigger Angle -17). Superseded |
| `2026-12-13_step5-timing-check.msq` | Timing → Fixed 10° for the timing-light check |
| `2026-12-13_step4-offidle.msq` | VE at 1800–2300 rpm: ×1.25 (30–40 kPa), ×1.20 (45 kPa), ×1.10 (50 kPa). 1500 rpm × 30–40 kPa set to the midpoint of its neighbours |
| `2026-12-13_idle-step3.msq` | VE ×1.10 at 500–1500 rpm × 35–40 kPa |
| `2026-12-13_idle-step2.msq` | Idle RPM timing correction curve mirrored (was backwards) |
| `2026-12-13_idle-step1.msq` | VE ×1.06 at 700–1200 rpm × 45–50 kPa. Timing "Fixed" → "Use Table" |

## Backups

| File | Taken |
|---|---|
| `2026-12-11_15.19.34_backup.msq` | Before the December sessions |
| `2026-11-13_22.08.55.msq` | After the wideband and IAT wiring day |
| `PreFirmwareUpgrade_2026-10-17_18.03.21.msq` | Before the MS3 1.6.1 firmware upgrade |

## Changes between the Oct 17 backup and Nov 13

Only 11 values changed; none were trigger or decoder settings.

- EGO 1 Port: Analog In 1 → O2 In
- EGO algorithm: PID → No correction
- Cranking timing: 13° → 10°
- TPS recalibrated (min 105 → 116, max 757 → 780)
- The rest are TunerStudio port-usage bookkeeping

## Adding a tune

1. Copy the `.msq` in here. Keep the name it was written with.
2. Add a row at the top of the History table saying what changed from the file before it.
3. Update "In the ECU now" once it has been burned.
4. Add a line to the [change log](../CHANGELOG.md).
