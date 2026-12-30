# Build sheet

What's on the car. ECU and wiring details are in [ecu-and-wiring.md](ecu-and-wiring.md).

## Vehicle

| Item | Detail |
|---|---|
| Car | 1994 Mazda Miata (NA, 1.8L) |
| Miles on the rebuild | About 300, from the break-in period on the old piggyback. Not yet driven on the new ECU |
| Fuel | **91 octane**, California pump premium (confirmed 2026-12-17; this record said 93 until then) |
| Catalytic converter | **Fitted.** The ECU's protections must not cut spark while fuel is still flowing; see [open-issues.md](open-issues.md) |
| Where it's tuned | Southern California, ~850 ft (close enough to sea level; ~101 kPa baro assumption is fine) |
| Power goal | **About 200 hp, safety first.** The exact number doesn't matter; conservative beats pushing it |
| Boost plan | Wastegate spring only (~7 psi, roughly 200 crank / 170 wheel hp), no boost controller, conservative timing and a rich mixture in boost |

### Injector limit

The 265 cc injectors reach 85% duty at roughly 140–155 crank hp and are flat out at roughly 165–180, at the fuel use normally assumed for a rich boost mixture, 0.55–0.60 lb per hp per hour (re-estimated 2026-12-17; the earlier figures of 150–175 and 190–205 assume a leaner mixture, about 0.50). Flyin' Miata rates its own Stage 1 kit at ~175 wheel hp on the stock 94–95 injectors run to their limit.

Forecast from the tune's own tables at 150 kPa (about 7 psi), 110°F intake air and 13.8 V. The boost rows of the VE table are untested, so this is a forecast:

| rpm | Duty, tune as it is | Duty if real VE is 10% higher and the target is 11.8 |
|---|---|---|
| 4,500 | 69% | 78% |
| 5,000 | 78% | 88% |
| 5,500 | 85% | 96% |
| 6,000 | 93% | 105% (full) |
| 6,500 | 100% (full) | full |

An airflow estimate agrees: at 6,000 rpm and 150 kPa the engine moves about 18 lb/min of air, which needs about 940 cc/min of fuel at 11.8:1, against about 1,000 cc/min from four 265s fully open.

**The current injectors are staying for now** (decided 2026-12-15, confirmed 2026-12-17). So boost has to stay within what they can feed: a 5,500 rpm limit for the boost phase, injector duty logged on every pull, and no pull extended past 85% duty. About 200 hp with a safety margin waits for bigger injectors.

## Engine

| Area | Work / part | Notes |
|---|---|---|
| Block | +1 mm overbore | Machined at Steve's Machine Shop, Azusa (June 2024): bored and honed to new hypereutectic pistons, Hastings chrome rings file-fit to the shop's "Mild Turbo" gap, deck resurfaced, crank reground and balanced (.25 mm / .25 mm bearings), rods resized with ARP rod bolts. Ring gaps were set a bit larger than stock for turbo use on the machinist's advice; exact figures not recorded |
| Compression test | **155 / 152 / 155 / 162 psi** cold, cylinders 1–4 | Taken about 100–150 miles after the rebuild (June 2025). Spread 10 psi, about 6%. Static compression ratio not recorded |
| Head | 1999–2000 (NB1) cylinder head | Rebuilt as a solid-lifter head: valves ground, seats cut, resurfaced, Supertech springs with titanium retainers, Supertech black-nitrided stainless exhaust valves |
| Fasteners | ARP head studs (218-4701), ARP main studs (218-5401), ARP rod bolts | |
| Oiling | Boundary Engineering Stage 1 oil pump; oil pan baffle kit | |
| Cooling | Hawley Performance MX-5 Premium coolant reroute kit | The FM turbo kit was ordered with FM's reroute connection kit. Fan confirmed running 2026-12-13; the tune switches it on at 190°F and off at 185°F |
| Engine mounts | Mazda Competition mounts | |
| Timing belt | Gates TCK179 kit (belt, idler, tensioner), Feb 2025 | A Gates T179RB belt was bought April 2026; not confirmed which is fitted |
| EGR | Delete kit for 1999–2000 (intake block-off plates, exhaust plug) | |
| Intake manifold | 1999–2000 with VICS butterflies **installed but not hooked up** | Delete, or confirm open and secure the screws, before boost. A loose butterfly screw can be ingested |

## Turbo system

| Area | Work / part | Notes |
|---|---|---|
| Kit | Flyin' Miata Stage 1 turbo system for the NA8 chassis (July 2023) | |
| Turbo | **Garrett GT2560R**, ball bearing | Spools early and hard; full boost expected in the low 3,000s rpm |
| Intercooler | Flyin' Miata, from the kit | |
| Oil feed | -4AN stainless braided line, with the kit's feed restrictor installed | |
| Oil drain | | Must run downhill with no kinks |
| Wastegate | Stock kit spring, "pretty light" | Assumed ~7 psi until a boosted datalog confirms it |
| Boost control | None. Solenoid kit on hand, not installed | |

## Fuel system

| Item | Detail |
|---|---|
| Pump | DeatschWerks 165 L/h (Flyin' Miata NA8/NB kit, Jan 2025), with a new fuel filter |
| Rail | Modified to a return-type system |
| Feed line | Factory 5/16" (8 mm) hard line, then one continuous 5/16" fuel-injection hose to the rail. Leak-checked 2026-12-13: none. Return line size not confirmed |
| Injectors | NB2 "purple top", 265 cc. Harness plugs are the stock grey 2-pin Denso type (broken originals replaced like-for-like with HiSport pigtails, Jan 2026). Injectors sold as plug-in for this car fit; EV6/USCAR injectors need Denso adapters |
| Dead times | Voltage curve in the tune (0.915 ms @ 14 V). No reliable published purple-top data was found (2026-12-17); the one forum figure is 0.6 ms at 13.2 V, against about 1.0 ms on this curve. Swept at idle twice on 2026-12-18 and again on fresh oil on 2026-12-20 without a usable result (the fits give 0.1–0.25 ms, which points to something other than dead time); see [open-issues.md](open-issues.md) |
| Regulator | Type not confirmed. A return-style rail needs a boost-referenced 1:1 regulator |
| Pressure | Key-on prime ~40 psi, held ~33.5 psi (2026-12-11). Idle pressure and the vacuum-reference check were never done; the inline gauge was removed because it seeped. The gauge check was a gate before boost from 2026-12-18 and is optional since 2026-12-29; the hose-pull check on the wideband passed on 2026-12-20 |

## Ignition and trigger

| Area | Work / part | Notes |
|---|---|---|
| Trigger | Stock NA CAS **from a 1.6** on the NB head; no crank trigger wheel | Tune uses 4G63 mode, wasted spark. This CAS clocking on this head needs **Trigger Angle -19** |
| Crank damper | **Fluidampr** 521001 | Two paint marks: **yellow = true TDC** (zip-tie test) and a white mark about 10° ahead of it. At 10° BTDC the yellow mark sits on the cover's 10 line and the white mark on T |
| Timing cover scale | T line painted yellow; the long line is 10° BTDC | Read it straight across the pulley edge; from above the marks look shifted |
| Coil | Stock NA coil pack (wasted spark, 1-4 / 2-3) | |
| Plugs | NGK BKR7E gapped 0.026" | One step colder with a tight gap, right for boost. NGK 9160 plug wires |
| Timing | **Verified with a timing light 2026-12-13** at fixed 10°, Trigger Angle -19 | CAS paint-marked to the head. Recheck at ~3,000 rpm, and whenever the CAS is disturbed |

## Intake and sensors

| Area | Work / part | Notes |
|---|---|---|
| MAF | Stock 94–95 hot-wire MAF still in place as a spacer to locate the air filter, **unplugged** | Plan: replace with a PA6-CF 3D-printed spacer. The stock MAF restricts pre-turbo airflow; fine at low boost |
| IAT | GM open-element sensor in the tube between intercooler outlet and throttle body | Wired into the harness MAF plug. Reads ambient |
| Wideband | **AEM X-Series 30-0300** (Bosch LSU 4.9) in one of the two FM downpipe bungs | The old narrowband sits in the other bung, unplugged |
| Load sensing | ECU's internal 4-bar MAP, speed density | |

## Drivetrain

| Area | Work / part | Notes |
|---|---|---|
| Clutch | 949 Racing (Supermiata) 4-puck | Should hold FM turbo power |
| Clutch hydraulics | Exedy slave, LuK master, Techna-Fit stainless line (April 2026) | |

## Electrical

| Item | Detail |
|---|---|
| Battery | Duralast 8AMU1R-DL (group U1R), replaced June 2026. Was weak in November 2026, which caused a no-RPM fault. Cranks at only 7.9–8.9 V at the ECU. No charger is needed for tuning sessions now that the alternator is known to charge |
| Alternator | **Remy 14243** remanufactured unit, the correct type for a 94 1.8 (not a 1999+ ECU-controlled unit). **Charging: 14.2 V across the battery terminals at idle (2026-12-15).** It was thought dead on 2026-12-13 because the ECU showed only 12.5–13.5 V; the low reading comes from a voltage drop in the switched feed, not from the alternator. The charge light goes out once the car idles |
| Switched engine feed | **Open fault (2026-12-15):** about 1.3–1.7 V lower than the battery with the engine running (12.4–12.7 V at the diagnostic box +B, 12.5–12.6 V at the ECU). Roughly 0.25 Ω of resistance in the feed; the main relay and its socket are the first suspects, not yet measured. See [open-issues.md](open-issues.md) |

## Body and chassis

- Hardtop, with 5X Racing bracket set
- Shifter rebuild kit (1990–97)
- New taillamp gaskets and trunk seal

## On hand, not yet installed

All came with the ECU order. Planned pins refer to the option connector in [ecu-and-wiring.md](ecu-and-wiring.md).

| Item | Purpose | Planned wiring |
|---|---|---|
| LDM 0–150 psi pressure sensor (15 ft cable) | Oil pressure input for engine protection | 5 V → **H**, ground → **A**, signal → **C** (Analog Input 2) |
| GM closed-element coolant/oil temp sensor | Second coolant temp for protection | Signal → **D** (Analog Input 1, reassigned from MAF), other wire → **A** |
| Electronic boost control solenoid kit | Closed-loop boost control | Switched side → **R** (High Current 2), other wire → switched 12 V. Only after the base tune is solid on spring pressure |
| AMP wideband controller with sensor | Spare. The AEM is staying | Could feed the ECU over CAN (pins G/I) if ever needed |

## Build notes

- **Knock risk:** with the GT2560R the mid-range around peak torque is the most knock-sensitive area. Timing should be most conservative there.
- **Spark table** is the base map's and untested under load. Review the boost rows before any boost. Reviewed 2026-12-17: 17° at 150 kPa from 3,488 rpm up. On 91 octane with no knock sensing, the first-boost tune takes 4° out at and below about 4,400 rpm and 3° out above, and the timing stays there unless the car goes on a load-bearing dyno.
- **Injector headroom:** duty cycle will likely limit boost before the turbo does. See the forecast under Injector limit.
- **Fuel pressure relief:** the 94 fuel pump relay is the circuit opening relay, on a bracket behind the driver's side of the dash. Pull-relay-and-run only works when the engine runs; otherwise disconnect battery negative and crack the hose slowly into a rag.
- **ECU safeties in place:** overboost fuel cut (115 kPa since 2026-12-15 as a guard for no-boost driving; fuel cut only since step 10 on 2026-12-18, because of the catalytic converter; raised in stages for boost: 135, then 155, then 170 kPa), AFR safety (on), coolant-based rev limit (7,200 rpm warm; 5,500 planned for the boost phase). Oil-pressure shutdown waits for the sensor to be fitted.
- **No knock sensor** is fitted or planned (decided 2026-12-17), so nothing measures knock margin. That is why boost timing goes in conservative and stays there. The question will be revisited later (2026-12-18).
- **Old FM piggyback splices** remain in the factory harness near the ECU. Disturbing them can break factory circuits.
- A crank trigger wheel is a possible later upgrade for steadier timing.
