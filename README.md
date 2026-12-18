# Turbo Miata

A 1994 Mazda Miata (NA8) with a Flyin' Miata Stage 1 turbo kit (Garrett GT2560R), a rebuilt +1 mm 1.8 with a 1999–2000 solid-lifter head, and an MSPNP-Pro (MS3) ECU tuned in TunerStudio.

This repo is the record of the car: what's on it, how it's wired, every tune revision, and every change along the way.

## Current status

_Last updated: 2026-12-18_

| | |
|---|---|
| Running? | **Starts hot and cold without throttle, idles steadily and free-revs cleanly.** Not yet driven |
| Warm idle | ~950 rpm, AFR ~14.1–14.5 |
| Ignition timing | Verified with a timing light, Trigger Angle **-19**, on "Use Table" |
| Tune in the ECU | `2026-12-15_step9-boost-guard.msq` |
| Open fault | **The switched power feed to the ECU, injectors and fuel pump runs about 1.3–1.7 V below battery voltage** (roughly 0.25 Ω of resistance; the main relay and its socket are the first suspects). The alternator itself is charging (14.2 V at the battery) |
| Power goal | About 200 hp, safety first: wastegate spring only (~7 psi), no boost controller, conservative timing |
| Fuel and limits | 91 octane (California pump premium). Catalytic converter fitted. No knock sensor for now (to be revisited). The 265 cc injectors stay for now, so the boost phase is limited to 5,500 rpm |
| Boost | None yet. Base tune first |

## Next steps

1. **Trace the voltage drop in the switched engine feed.** Six checks with the engine idling, listed in [docs/open-issues.md](docs/open-issues.md): diagnostic box +B to bare engine metal, diagnostic box GND to bare engine metal, across the main relay plug, feel the relay and INJ fuse for heat, a meter across each engine fuse, then the ignition switch feed at the ENGINE fuse. Likely fix: a new main relay and a cleaned socket. Fix it before boost, and preferably before the first drive.
2. **Step 10 before the first drive.** The car has a catalytic converter, so overboost protection goes to fuel cut only and the AFR-safety spark-kill time to 0 s. Not yet written.
3. **Fuel pressure and dead-time checks, before the first drive.** Fuel pressure at idle with the regulator hose on and off, plus a 7 psi hand-pump test of the regulator; and a five-step mixture sweep at idle to measure injector dead time. The fuel table is built on both.
4. **First light-load drive with a log running**, for the rest of the VE table. No boost: the overboost cut is set to 115 kPa as a guard. Light throttle only, under about 3,500 rpm and under about 90 kPa MAP, with steady cruises of 10 s or so at a few speeds. Watch coolant. AFR safety is on: a lean stretch under load above 2,500 rpm stops the engine until the throttle is lifted.
5. **Recheck timing at ~3,000 rpm** with Trigger Angle -19.
6. **Drivability pass before any boost:** accel enrichment, overrun fuel cut, warm-up and afterstart (the mixture reads 15–16 for about 10 s after a hot start), then closed-loop EGO back on.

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
| [docs/reference/](docs/reference/) | Factory and service reference documents (1994 fuse and circuit breaker chart) |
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
