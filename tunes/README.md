# Tunes

Tune files (`.msq`) for the MSPNP-Pro, one file per change. File names start with the date.

**In the ECU now:** `2026-12-18_step10-cat-fuel-cut.msq`

Every file listed below is in this folder.

## History

| File | Change from the one before |
|---|---|
| `2026-12-18_step10-cat-fuel-cut.msq` | **Latest.** For the catalytic converter: overboost protection "Both" → "Fuel Cut", and the AFR-safety spark-kill time 0.5 → 0.0 s. Nothing else changes: the cut stays at 115 kPa with 10 kPa hysteresis and AFR safety stays on |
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
