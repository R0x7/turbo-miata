# Turbo Miata

A 1994 Mazda Miata (NA8) with a Flyin' Miata Stage 1 turbo kit (Garrett GT2560R), a rebuilt +1 mm 1.8 with a 1999–2000 solid-lifter head, and an MSPNP-Pro (MS3) ECU tuned in TunerStudio.

This repo is the record of the car: what's on it, how it's wired, every tune revision, and every change along the way.

## Current status

_Last updated: 2026-12-15_

| | |
|---|---|
| Running? | **Starts, idles steadily and free-revs.** Not yet driven |
| Warm idle | ~950–1,050 rpm, AFR ~14.0–14.2 |
| Ignition timing | Verified with a timing light, Trigger Angle **-19**, on "Use Table" |
| Tune in the ECU | `2026-12-13_step7-timing-set.msq` |
| Open fault | **Alternator is not charging** (charge light on) |
| Power goal | About 200 hp, safety first: wastegate spring only (~7 psi), no boost controller, conservative timing |
| Boost | None yet. Base tune first |

## Next steps

1. **Fix the charging fault.** Check the alternator plug, the heavy B+ cable on its stud and the main/alternator fuses, then test or replace the alternator. The car can't be driven until this is fixed.
2. **Wideband cross-check.** Compare the AEM gauge and TunerStudio AFR at a steady 2,000 rpm hold. All fuel tuning rests on this.
3. **Log a hot restart** on the current tune to see whether the hot-start problem is gone now that timing is correct.
4. **Off-idle fuel corrections** from a fresh warm log.
5. **Idle valve duty / idle screw** recheck with the corrected timing.
6. **Recheck timing at ~3,000 rpm** with Trigger Angle -19.
7. **Verify fuel pressure at idle**, vacuum line on and off.
8. Then gentle light-load driving logs for the rest of the VE table. No boost yet.

Details for each are in [docs/open-issues.md](docs/open-issues.md) and [docs/tuning-roadmap.md](docs/tuning-roadmap.md).

## What's in here

| Path | What it holds |
|---|---|
| [CHANGELOG.md](CHANGELOG.md) | Every change to the car and the tune, newest first |
| [docs/build.md](docs/build.md) | Build sheet: engine, turbo, fuel, ignition, electrical, parts waiting to go on |
| [docs/ecu-and-wiring.md](docs/ecu-and-wiring.md) | ECU details, option connector pinout, wideband and IAT wiring, tune settings |
| [docs/tuning-roadmap.md](docs/tuning-roadmap.md) | The ordered plan from first start to boost |
| [docs/tuning-workflow.md](docs/tuning-workflow.md) | How tune changes are made, how to read the logs, file format notes |
| [docs/open-issues.md](docs/open-issues.md) | Open faults and things still to verify |
| [docs/parts-and-costs.md](docs/parts-and-costs.md) | Parts bought and what they cost |
| [sessions/](sessions/) | Notes from each tuning or wrenching session |
| [tunes/](tunes/) | Tune files (`.msq`) and the history of what each one changed |
| [logs/](logs/) | Datalogs (`.mlg`) worth keeping |

## Recording a change

1. Do the work or load the new tune.
2. Add a line to [CHANGELOG.md](CHANGELOG.md) under today's date.
3. If it was a tune change, save the `.msq` into [tunes/](tunes/) and add a row to the table in [tunes/README.md](tunes/README.md).
4. If it changed what's on the car, update [docs/build.md](docs/build.md).
5. Tick off or add items in [docs/open-issues.md](docs/open-issues.md).
6. Commit with a message that says what changed, for example `tune: +10% VE at idle cells` or `build: replace alternator`.
