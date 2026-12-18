# Claude is tuning my car

A 1994 Mazda Miata (NA8) with a Flyin' Miata Stage 1 turbo kit (Garrett GT2560R), a rebuilt +1 mm 1.8 with a 1999–2000 solid-lifter head, and an MSPNP-Pro (MS3) ECU tuned in TunerStudio.

I do the wrenching, hold the timing light and turn the key. Claude reads the datalogs, reads and writes the tune files, researches the wiring and the parts, and keeps this record. Neither of us is a professional tuner, and there is no dyno. So the whole project is built around going slowly, measuring everything, and being able to undo any step.

This repo is the record of the car: what's on it, how it's wired, every tune revision, every log a change was based on, and the reasoning behind each decision.

## The approach

### Who does what

| Me, at the car | Claude, at the desk |
|---|---|
| Starts the engine, records a TunerStudio log, describes what it sounds and feels like | Parses the `.mlg` log directly (the binary format is documented in [docs/tuning-workflow.md](docs/tuning-workflow.md)) and reads RPM, MAP, AFR, timing, pulse width, voltage and engine status bits line by line |
| Loads and burns the tune Claude wrote | Writes each change as a **new, dated `.msq`** with a list of exactly what changed, built from the tune actually in the ECU |
| Anything that needs eyes or hands: timing light, idle air screw, multimeter, fuel pressure gauge | Works out what to measure, where to put the probes, and what each reading would mean, before I go out to the car |
| Decides the goals and the risk | Researches parts, wiring diagrams, forum reports and manuals, and says which claims are measured and which are estimates |

Claude cannot hear the engine, smell fuel or feel a hot relay. Every conclusion goes back to a measurement I can take. Claude never connects to the ECU itself: a TunerStudio plugin that would let an AI change the tune directly was looked at on 2026-12-18 and turned down, so every change still passes through a file I load and burn.

### The rules

- **One change per tune file.** If the next log is worse, there is exactly one thing to undo. The [tune history](tunes/README.md) reads as a chain: `idle-step1` → `idle-step2` → … → `step9-boost-guard`.
- **Diff before loading.** Every new tune is compared against the one it was built from, so nothing changes by accident.
- **Never overwrite `CurrentTune.msq`.** TunerStudio owns it.
- **Tune fuel only when fully warm**, and line AFR up against RPM and MAP with the wideband's lag (the sensor is after the turbo).
- **Measure before blaming a part.** A wrong diagnosis costs money and hides the real fault.
- **Write down what was wrong in the record, too.** When an assumption turns out false (octane, rev limit, a "dead" alternator), the correction goes in the change log with the date.

### Safety first, then power

The goal is about 200 hp, but it is a soft goal. Conservative beats a number.

- **Boost on the wastegate spring only** (~7 psi). No boost controller until the base tune is solid.
- **No knock sensor for now** (the question is open again since 2026-12-18), and 91 octane California pump fuel. Nothing measures knock margin, so boost timing goes in 3–4° under the base map and stays there without a load-bearing dyno.
- **The stock-size 265 cc injectors stay for now**, so the forecast injector duty sets the limits: 5,500 rpm for the boost phase, duty logged on every pull, no pull past 85%.
- **ECU protections stay on while tuning:** an overboost cut at 115 kPa so the car cannot make boost by accident during no-boost driving, AFR safety that stops the engine on a lean stretch under load, and a coolant-based rev limit. Because a catalytic converter is fitted, the protections are moving to fuel cut rather than spark cut.
- **Boost comes last**, after fuel pressure and injector dead time are measured, the voltage fault is fixed, the VE table is filled in from light-load driving, a drivability pass is done, and the intake has passed a leak test. Even then it comes in stages: part-throttle boost with the overboost cut at 135 kPa, then full-throttle pulls with the cut at 155 and then 170 kPa. The order is in [docs/tuning-roadmap.md](docs/tuning-roadmap.md).

### Why the logs, not guesses

Most of the progress so far came from reading the data instead of trusting the obvious explanation:

- **"Won't start" was timing, not fuel.** The engine synced but fired about 26° retarded, because a 1.6 cam angle sensor sits on the NB head. A timing light and a Trigger Angle of -19 fixed it.
- **The hunting idle was a backwards correction curve.** The idle timing correction pulled timing when RPM was low and added it when high, so it chased itself every two seconds. It had been that way since before these sessions. Mirroring the curve stopped it.
- **The hot-restart stall was one setting.** The log showed the engine fire to 735 rpm, dip to 698, and the ECU drop back into cranking mode (timing, dwell and fuel all jumping) because Cranking RPM was set to 700. Setting it to 400 fixed it; three clean hot starts since.
- **The "dead alternator" was charging all along.** The ECU read 12.5 V, but the battery read 14.2 V. The logs show the ECU voltage falling about 1 V whenever the fuel pump runs, so the loss is resistance in the switched feed. Meter tests on the car then showed the ground side good and a drop that wanders from minute to minute, which points to a poor contact; the original main relay is the prime suspect and a new one is on order. The readings are in [docs/open-issues.md](docs/open-issues.md).
- **Early fuel changes were partly wrong**, and the record says so. Some cells were raised against a lean reading that, after accounting for wideband delay, belonged to a different row. They are flagged to recheck from driving logs.

### Estimates are labelled

Where something is calculated rather than measured (injector duty at 7 psi, battery voltage while cranking, hp per injector size) the record says it is an estimate and shows how it was worked out. Research cites its sources, and says when a source could only be read in part.

## Current status

_Last updated: 2026-12-18_

| | |
|---|---|
| Running? | **Starts hot and cold without throttle, idles steadily and free-revs cleanly.** Not yet driven |
| Warm idle | ~950 rpm, AFR ~14.1–14.5 |
| Ignition timing | Verified with a timing light, Trigger Angle **-19**, on "Use Table" |
| Tune in the ECU | `2026-12-15_step9-boost-guard.msq` |
| Open fault | **The switched power feed to the ECU, injectors and fuel pump runs below battery voltage:** about 1.5–1.8 V low on 2026-12-15, 0.45–0.95 V low on 2026-12-17. The ground side tested good, so the loss is on the positive side, and it wanders, which points to a poor contact. The original main relay is the prime suspect; a new relay and fuses are on order. The alternator itself is charging (14.2–14.35 V at the battery) |
| Power goal | About 200 hp, safety first: wastegate spring only (~7 psi), no boost controller, conservative timing |
| Fuel and limits | 91 octane (California pump premium). Catalytic converter fitted. No knock sensor for now (to be revisited). The 265 cc injectors stay for now, so the boost phase is limited to 5,500 rpm |
| Boost | None yet. Base tune first |

## Next steps

1. **Fix the voltage drop in the switched engine feed.** Tests on 2026-12-17 put it on the positive side and point to a poor contact. When the parts arrive: note the warm idle AFR and voltages first, fit the new main relay, clean its socket, replace the tired fuse cartridges, then re-measure battery against diagnostic box +B (target under about 0.3 V). Still to do: the fuse voltage drops and the ignition switch feed at the ENGINE fuse. The steps and readings are in [docs/open-issues.md](docs/open-issues.md). Fix it before boost, and preferably before the first drive.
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
