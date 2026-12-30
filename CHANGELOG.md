# Change log

Every change to the car and the tune, newest first. Tune file details are in [tunes/README.md](tunes/README.md).

## 2026-12-29

**The cold start logged, the stop and pull-away dips fixed at the second attempt, and the voltage drop back.** Full numbers in [sessions/2026-12-29.md](sessions/2026-12-29.md).

- **Step 17 was burned** (Close Delay 0); the cold-start log shows the ECU booting with it.
- **Cold start at 61°F logged for the first time since the idle work: clean.** Fires within about a second, flares to 2,045 rpm, on the 1,100 rpm target by about 13 s.
- **The warm-up idle runs fast with the idle valve fully closed:** 20–140 rpm over target from about 95 to 180°F after a cold start. Below about 22–25% duty the valve does nothing, so the air is coming from somewhere else. Not explained; it fades once the engine is heat-soaked.
- **After a blip on a warming engine the idle takes 5–6 s to settle** at 100, 121 and 141°F (3.7 s hot). The valve lands at 37–46% where the engine needed 22% or less.
- **Voltage drop back:** 14.4 V at the battery, 13.56–13.6 V at diagnostic box +B, 13.3 V at the ECU, engine idling with the fan off. About 0.8 V lost, against 0.2–0.3 V after the fuses were replaced on 2026-12-18.
- **New main relay fitted** (the aftermarket copy). **No change in the readings.** The 80 A main fuse reads 0 V across it. The injector fuse could not be probed.
- **Charcoal canister vacuum line found disconnected, with the engine-side nipples capped.** No leak, and no purge vapour reaching the intake, so that is ruled out of the dead-time question and the pinch test is dropped.
- **Step 17 driven: the dips stayed.** Eight clutch-in stops fell to 392–725 rpm and three pull-aways to 504–687. With the valve left open, coasting sits at 20–28 kPa, above the 20 kPa overrun threshold, so the ECU classed the engine as idling and shut the valve itself. The overrun fuel cut worked for only about 8 s of the drive.
- **Step 18 loaded and driven** (`2026-12-29_step18-overrun-threshold.msq`): overrun MAP threshold 20 → 30 kPa, and the highest speed at which fuel returns after a cut 1,400 → 1,700 rpm. **Clutch-in stops now bottom out at 801–965 rpm and road pull-aways at 895–1,091.** The overrun fuel cut works again (116 s of the drive). Burn not confirmed.
- **Side effect of step 18:** neutral blips undershoot to 676–817 rpm before recovering. **Step 19 written, not loaded** (`2026-12-29_step19-fuel-cut-delay.msq`): fuel-cut delay 0.5 → 1.0 s.
- **Parking-speed clutch work** pulled the engine down to 351 rpm once, with the idle valve open throughout.
- **Headlights:** switching them off at idle dropped manifold pressure from 33 to 31 kPa and sent the idle valve to its floor with the revs still 15–45 over target. With no electrical load the warm engine idles slightly high on the idle screw alone. The screw wants turning in a little.
- **Fuel read 3–6% rich on the first drive (intake 76–92°F) and 1–3% rich an hour later (90–101°F),** on a table that read 1% lean on 2026-12-28 at 112–124°F. Read as the intake-temperature correction, not the table; not proven. No VE change.
- **Tip-in still lean:** 15.3–17.6 on throttle openings.

Earlier the same day: **the fuel pressure gauge check is no longer a gate before boost.** A decision, with no work on the car and no tune change.

- **Why:** the hose-pull check on 2026-12-20 already showed the regulator follows manifold pressure, a static test at idle cannot show the pump falling behind under load, and the wideband, the lean-safety cut and the staged approach to boost cover what is left.
- **What only a gauge still tells:** the real base pressure (the injector limit assumes about 43.5 psi; the key-on prime read about 40) and a leak-down reading, which would point to a weeping injector in the dead-time question. So it stays on the list as worth doing when a loaner gauge is to hand.
- **Dropped:** the 7 psi step with a bicycle pump.
- **Still required before boost on purpose:** the boost leak test, the first-boost tune and the staged approach.
- **Not measured:** that the regulator follows boost the way it follows vacuum. The staged boost logs will show it.

## 2026-12-28

**Five drives, three fuel-table corrections, first boost by accident, and the pull-away stall explained.** Full numbers in [sessions/2026-12-28.md](sessions/2026-12-28.md).

- **Step 13 confirmed running,** then driven for 12 minutes. Lean by 7–9% around 2,900 rpm at light to medium load (a dip in the table that step 13 only half filled), rich by 9–13% coasting with the throttle closed, within 2% around 2,300 rpm.
- **Step 14 burned** (`2026-12-28_step14-ve-drive2.msq`): 19 VE cells. The corrections are now fitted across the four cells around each sample instead of booking each sample to its nearest cell. The light-load lean spot at 2,900 rpm went from 9% to 1.5%.
- **Step 15 loaded** (`2026-12-28_step15-ve-drive3.msq`): 6 VE cells, for 2,450–3,300 rpm at 42–65 kPa, which was still 3–7% lean.
- **First boost on this ECU, not planned.** On a drive aimed at 75–95 kPa the engine spent about 11 s above 100 kPa, peaking at 122 kPa (about 3 psi), once at full throttle. The 115 kPa guard cut fuel three times and worked. AFR in boost 12.5–13.4 against a 12.5–12.8 target, spark 17–24°, injector duty at most 33%. Nothing looks wrong in the log, but it cannot show knock, and that part of the spark table is untested. At 2,500–3,000 rpm the turbo reaches 100–114 kPa on 18–30% throttle.
- **Step 16 burned** (`2026-12-28_step16-ve-drive4.msq`): 9 VE cells at 70–110 kPa, 2–4.4% richer. Applied on thin data because every heavy-load band read lean.
- **The fuel table off boost is done for now.** On the drive home steady running averaged 1.0% lean; 65–85 kPa from 2,000 to 3,600 rpm is within 1.5% and the mid range within 4%. What is left reads lean only with a hot intake (112–125°F), which is a temperature-correction question and not a table one.
- **Pull-away stall explained.** The idle valve shuts over exactly 3 s every time the throttle opens, so it takes idle air away as the clutch bites. The setting is Close Delay. The same thing causes the dips when coming to a stop.
- **Step 17 written and loaded, not yet run** (`2026-12-28_step17-idle-pullaway.msq`): Close Delay 3 → 0 s, plus two VE cells at 1,800 rpm.
- **Step 11 on a warming engine:** fine at 153°F (under 1,100 rpm in 1.9 s after a blip), a little hang left at 140°F (4.4 s).
- **Wideband gauge matches TunerStudio at idle.**
- **Noticed, not explained:** the ECU reads 13.0–13.2 V while driving, against 13.7 V after the fuse fix.
- **Not done:** the cold start was not logged, and the purge-hose pinch test was skipped.

## 2026-12-20

Evening: **step 12 in, first drive on the new ECU, step 13 written from it.** Full numbers in [sessions/2026-12-20.md](sessions/2026-12-20.md).

- **Regulator hose was dry** at the hose-pull check, so the regulator passes: right mixture response and no fuel in the hose.
- **Step 12 loaded and burned** (`2026-12-20_step12-idle-fuel.msq`). Warm idle 14.17–14.26 against the 14.2 target (14.86 on step 10). The mixture swing at idle is nearly halved; the rpm swing is only a little smaller (about ±20 against ±23). After a blip the dip is gone: lowest 940–975 rpm, against 729–862 on step 11 alone.
- **First drive,** 7.6 minutes, gentle: up to 2,972 rpm, 14.8% throttle, about 81 kPa. Coolant 192–203°F with the fan on. No overboost or lean-safety cut.
- **One stall,** pulling away from a stop with about 2% throttle. The mixture was on target (13.9–14.3), so it was not fuel. A near-stall the same way earlier (304 rpm).
- **The fuel table is close.** Over 205 s of steady running the mixture averaged within 1% of target, and nearly every cell reached was within about 5%. Rich: closed-throttle coasting (6–12%) and 25–30 kPa at 2,300 rpm (about 5%). Lean: 35–40 kPa at 1,500 rpm and the 2,900 rpm column at 35–45 kPa (5–6%). Almost no data above 50 kPa.
- **Step 13 loaded and burned** (`2026-12-20_step13-ve-drive1.msq`): 16 VE cells moved by 1–6%, nothing else. Not yet run.
- **Left for the drivability pass:** lean spikes to 16.3–17.9 on throttle openings, rich coasting (11.0–11.9) with the overrun fuel cut flickering, and the idle valve winding shut while the throttle is barely open.

Earlier: **Oil changed, the dead-time test repeated, the regulator checked, step 11 loaded and step 12 written.** Full numbers in [sessions/2026-12-20.md](sessions/2026-12-20.md).

- **Oil and filter changed** before the session.
- **Pinned dead-time sweep repeated on fresh oil: almost no change.** From the 13.0 step to the 10.5 step the ECU commanded 20.7% more fuel and the mixture showed 15.7% more (19.2% and 14.0% on 2026-12-18). The line fit gives 0.23–0.28 ms, against 0.01–0.07 ms for the 2026-12-18 run put through the same script. Fuel in the old oil was not the main cause. The dead-time curve is unchanged.
- **Regulator hose-pull check: the mixture response passes.** Hose off and plugged, the AFR went from about 15.4 to 14.4 while the ECU shortened the pulse about 6%, so fuel per millisecond rose roughly 10%. Whether the hose and nipple were dry was not recorded.
- **Step 11 loaded** (`2026-12-18_step11-idle-hang.msq`). After a blip the idle valve lands at 34.5% instead of 43.9%, and the engine is under 1,100 rpm in about 2 s instead of 4.5–5.4 s. A brief dip to 729–862 rpm is left. The tune TunerStudio saved at the end of the session matches step 11; whether it was burned is not confirmed.
- **Small idle hunt explained.** About ±50 rpm on a 2 s cycle. The idle runs lean of its 14.5 target (14.9 with a cool intake, 15.3–15.5 heat-soaked) and the swing shrinks as the idle gets richer. The VE table is also about 1–1.5% per kPa too steep between 30 and 35 kPa at idle speed.
- **Step 12 written, not loaded** (`2026-12-20_step12-idle-fuel.msq`): six VE cells and four AFR target cells in the idle corner. See [tunes/README.md](tunes/README.md).
- **Added to the repo:** the step 11 tune and the 2026-12-18 sweep and idle-hang logs, which were missing.

## 2026-12-18

Late night: **two dead-time sweeps at idle, and fuel found in the oil.** No tune change; the dead-time curve is as it was. Full numbers in [sessions/2026-12-18.md](sessions/2026-12-18.md).

- **The mixture follows only about two-thirds of a commanded change.** First sweep, closed-loop idle on: targets 15.5 to 11.5 gave 14.80 to 12.16.
- **Second sweep with the idle valve pinned** (closed-loop duty limits narrowed to 72–73 steps, about 28%), so the idle air flow stays constant and the fit needs no airflow model. A clean line, intercept 0.07 ms (likely range 0.00–0.16 ms) against the 0.97 ms in the tune.
- **0.1 ms is not a real dead time** (0.5–0.8 ms is normal), so something adds fuel that does not scale with the pulse, or flattens the response another way: fuel-diluted oil venting through the PCV, a leaking injector or regulator diaphragm, injectors that are non-linear at short pulses, or the wideband.
- **A slight fuel smell in the oil,** most likely from an earlier flood; the oil has not been changed since. Oil and filter change before driving, then three of the pinned steps again.
- **Idle hang after a rev diagnosed.** The closed-loop initial duty (43.9% with the dashpot adder) is far above the 28–29% the engine has needed since the idle screw was set. A step 11 tune is written and not loaded; it is not in the repo yet.
- **Record corrected:** the rebuilt engine has about 300 miles on it from break-in on the old piggyback. "Not yet driven" is true only of the new ECU.
- **Tools for the fuel pressure gauge check:** a loaner test kit and a bicycle pump for the 7 psi step, not a bought hand pump.

Later: **fuel pressure gate moved from before the driving logs to before boost.** No work on the car and no tune change.

- **Why:** the first drives stay under 90 kPa, so the regulator's boost reference is not used. Key-on prime read ~40 psi on 2026-12-11, in the stock range, and the idle tuned normally. The wideband and AFR safety cover a lean mixture.
- **What it costs:** the fuel table absorbs whatever the pressure is doing. If the gauge check later finds the regulator not following vacuum, the low-load cells (about 10% off at idle) are logged again after the fix.
- **Added before the first drive:** a hose-pull check with no gauge. At warm idle, pull the regulator's vacuum hose and plug it; the wideband should go about 10% richer (roughly 14.5 → 13.2). No change, or fuel in the hose, stops the drive.
- **Unchanged:** the gauge check and the 7 psi hand-pump test are still required before any boost.

Night: **step 10 burned** (`2026-12-18_step10-cat-fuel-cut.msq`). The car has a catalytic converter, so two protections no longer cut spark: overboost protection went from fuel and spark cut to fuel cut only, and the AFR-safety spark-kill time from 0.5 s to 0 s. The overboost cut stays at 115 kPa and AFR safety stays on. Confirmed from the tune TunerStudio saved after the burn. The engine has not been run on it yet.

Evening: **voltage drop fixed.** New engine fuses fitted in the under-hood block. The main relay is still the original. No tune change.

- **What was found:** the old 80 A MAIN fuse had no plastic cover and had been cracked at some point, and the old INJ 30 A fuse had blue-green corrosion on its element. The rest looked sound.
- **After, engine idling:** battery 14.2–14.3 V, diagnostic box +B 14.0 V (a 0.2–0.3 V drop, inside the target), ECU 13.7 V steady (was 12.5–12.6 V).
- **Fuel pump prime now costs about 0.3–0.4 V** at the ECU, against about 1.1 V before (log `2026-12-18_20.24.21.mlg`). The pump's own relay is no longer needed on voltage grounds.
- **Idle mixture held:** AFR mean 14.5 at 13.7 V against 14.75 at 12.86 V before, with the ECU shortening the pulse width about 0.17 ms. The dead-time voltage correction is roughly right; the dead-time sweep is still planned.
- Still to do: a cover for the MAIN fuse, clean the INJ socket, genuine Mazda main relay later. See [docs/open-issues.md](docs/open-issues.md).

Desk review of the tuning method against published practice (DIYAutoTune, the MegaSquirt manual, HP Academy, Miata turbo forums). The order of work was found sound. No work on the car and no tune change.

- **Fuel pressure is now a gate before the driving logs** for the VE table: idle with the regulator hose on, then off and plugged, then a 7 psi hand-pump test of the regulator. It was "when convenient".
- **Second injector dead-time check added:** step the idle AFR target from 14.5 to 13.0 and see whether the measured mixture follows by the same ratio. Before the driving logs.
- **Drivability pass added before boost:** accel enrichment, overrun fuel cut, warm-up and afterstart, then closed-loop EGO back on.
- **Boost is approached in stages:** part-throttle boost with the overboost cut at 135 kPa, then full-throttle pulls at 155 and 170 kPa, then one fourth-gear pull. The plan used to go straight from 115 kPa to full-throttle pulls.
- **Knock sensor: still none, but no longer closed.** The question will be revisited later. A one-time check (det cans on the first boost pulls, or pulling the plugs afterwards) has been suggested and not decided.
- All of the above is in [docs/tuning-roadmap.md](docs/tuning-roadmap.md) and [docs/open-issues.md](docs/open-issues.md).

Forum search of miataturbo.net and miata.net the same day, read signed in (about 45 threads). Nothing found contradicts the plan. No work on the car and no tune change.

- **Dead-time check widened from one step to a mixture sweep.** The idle AFR target is stepped through 15.5, 14.5, 13.5, 12.5 and 11.5, and pulse width is plotted against MAP ÷ AFR; where the line meets zero fuel is the dead time. Reason: the one forum figure for the purple-top injectors is 0.6 ms at 13.2 V, against about 1.0 ms at 13.2 V on the tune's curve. One step can only say "too long" or "too short".
- **Ignition switch feed added to the voltage-drop checks** (test 6 in [docs/open-issues.md](docs/open-issues.md)). A melted ignition switch plug is a known fault on these cars. On the 1994 diagram the switch feeds only the main relay's coil, so it is a side check, not the prime suspect.
- **Decision: no AI plugin for TunerStudio.** A plugin released on 2026-12-08 (tunerstudio-mcp) lets an AI read and change the tune through TunerStudio, but needs a registered copy. Reading the logs and writing dated tune files stays the method.
- **Backed up by other owners' reports:** the same kit and turbo on stock injectors ran out of fuel near 5,500 rpm; the NA regulator holds about 35 psi at idle and 45 psi with the hose off; fuel cut, not spark cut, with a catalytic converter; 11.7–11.8 AFR at 125–150 kPa.

## 2026-12-17

Desk review of the tune in the ECU and of the whole setup. No tune change. The only work on the car was the voltage-drop measurements at the end of this entry.

- **Record corrected: the warm rev limit is 7,200 rpm** (7,000 above 90% throttle), not 6,000. The 6,000 is the 120–140°F entry of the coolant curve.
- **Record corrected: the fuel is 91 octane** (California pump premium), not 93.
- **Injector capacity re-estimated.** About 140–155 crank hp at 85% duty and 165–180 flat out with a rich boost mixture. On the tune's own tables at 7 psi the injectors pass 85% duty at about 5,000–5,500 rpm and are fully open by about 6,000–6,500 rpm. See [docs/build.md](docs/build.md).
- **Recorded from the tune:** AFR safety is on; knock control is disabled; the spark table, the AFR targets and the boost rows of the VE table are base-map values that have never run under load; intake-temp timing retard starts at 180°F; engine size is entered as 1,860 cc. See [docs/ecu-and-wiring.md](docs/ecu-and-wiring.md).
- No reliable published dead-time curve was found for the purple-top injectors. To be checked on the car instead.
- **Catalytic converter recorded as fitted.** Overboost protection and AFR safety both cut spark today. A step 10 tune (overboost fuel cut only, AFR-safety spark-kill time 0 s) is needed before the first drive. Not yet written. See [docs/open-issues.md](docs/open-issues.md).
- **Decision: the 265 cc injectors still stay for now.** The boost phase gets a 5,500 rpm limit.
- **Decision: no knock sensor.** None is fitted and none is planned. Boost timing will start 3–4° under the base map and stay there.
- First-boost plan written into [docs/tuning-roadmap.md](docs/tuning-roadmap.md).

Evening: voltage-drop tests on the car (multimeter, engine idling; added to this record on 2026-12-18).

- **The ground side is good; the whole loss is on the positive side.** Diagnostic box GND to bare engine metal read 0 V.
- **The drop wanders: 0.95 V, then about 0.45 V a few minutes later,** against 1.5–1.8 V on 2026-12-15 (battery 14.35 V; diagnostic box +B 13.4 V, then 13.9 V). That points to a poor contact, not wire resistance.
- The main relay is the original (marked B6S8) and is the prime suspect. **A new main relay, an 80 A main fuse, 30 A and 40 A fuse cartridges and a blade fuse assortment were ordered.**
- Under-hood fuse box checked against the 1994 chart from a photo: three positions look odd (5 ABS, 7 AIR BAG empty, 10 RETRACTOR) and need confirming on the car.
- Readings, fuse findings and the steps for when the parts arrive are in [docs/open-issues.md](docs/open-issues.md).

## 2026-12-16

- **1994 wiring diagrams found and read.** They confirm the voltage-drop trace, list everything on the white/red feed, show the diagnostic box and ECU sharing ground G115, and place the main relay in the main fuse/relay block. At least 1 V of the drop is on the positive side. Fuse-by-fuse check added as test 5. No measurements taken on the car yet. See [docs/open-issues.md](docs/open-issues.md).

## 2026-12-15

Full notes: [sessions/2026-12-15.md](sessions/2026-12-15.md)

- **Hot-restart stall fixed: Cranking RPM 700 → 400** (`2026-12-15_step8-crank-rpm.msq`). The engine dipped under 700 rpm just after firing and the ECU dropped back into cranking mode. Three no-throttle hot starts since, all clean.
- **Idle air screw turned in.** Warm idle now holds 950 rpm with the idle valve at 27–33% duty (it was 1,100+ rpm with the valve pinned closed at 10.2%).
- **Wideband cross-check passed:** the AEM gauge matches TunerStudio at a ~1,900 rpm hold as well as at idle.
- Free-rev fuel measured at steady holds: within about 3% lean (1,500 rpm) to 6% rich (3,000 rpm). No fuel change.
- **Alternator confirmed charging:** 14.2 V across the battery terminals at idle, with no charger connected all session. The charge light goes out at idle.
- **Voltage drop found in the switched engine feed:** 12.4–12.7 V at the diagnostic box +B and 12.5–12.6 V at the ECU against 14.15 V at the battery. Not yet traced.
- **Voltage drop researched (no new measurements on the car):** confirmed real and resistive, roughly 0.25 Ω; in the logs the fuel pump alone pulls the ECU feed down about 1 V. Circuit traced from wiring references: the main relay and its socket are the first suspects and the INJ fuse is probably fine. Test plan and fix options are in [docs/open-issues.md](docs/open-issues.md).
- **Boost guard added: overboost cut 191 → 115 kPa** (`2026-12-15_step9-boost-guard.msq`, burned) for no-boost driving.
- Tune files and the datalogs worth keeping copied into this repo.
- **Power goal set at about 200 hp, safety first.** Stay on wastegate spring pressure, no boost controller, conservative timing and a rich mixture in boost.
- **Decision: keep the current 265 cc injectors for now.** Boost will be limited to what they can supply.
- Block notes recorded: ring gaps were set larger than stock for turbo use; cold compression 155 / 152 / 155 / 162 psi (measured June 2025).
- This repo created.

## 2026-12-14

- Parts and costs gathered from receipts (29 orders, July 2023 – July 2026). See [docs/parts-and-costs.md](docs/parts-and-costs.md).

## 2026-12-13

Full notes: [sessions/2026-12-13.md](sessions/2026-12-13.md)

- VE raised around 500–1500 rpm × 45–70 kPa (×1.15, then ×1.10 on part of it) while chasing a hunting idle.
- **Fuel pressure gauge removed** (kept seeping at the gauge thread). Feed line back to one continuous hose; no leaks.
- Tune changes now made as dated `.msq` files (steps 1–7).
- **Idle hunt fixed:** the idle RPM timing correction curve was backwards; mirrored it. Timing mode back to "Use Table".
- Idle VE +10% (500–1500 rpm × 35–40 kPa) → warm idle AFR 14.0–14.2. Off-idle VE raised at 1500–2300 rpm × 30–50 kPa.
- **Ignition timing set with a timing light: Trigger Angle -19.** CAS paint-marked to the head.
- Step 7 loaded and burned: "Use Table" with Trigger Angle -19. Light at warm idle read ~13–14° BTDC against ~14° commanded.
- **Alternator found not charging** (charge light on, belt tight, 12.5–13.5 V running with a charger connected).
- Fan confirmed working; coolant reached 202°F at a long stationary idle.

## 2026-12-11 → 12-13

- **No-RPM fault fixed by fully charging the battery.**
- Fluidampr yellow mark confirmed as true TDC (zip-tie test).
- Timing found ~26° retarded; **Trigger Angle 10 → -15**; engine started.

## 2026-12-11

- **Inline fuel pressure gauge installed** in the feed hose. Key-on prime ~40 psi. Gauge-to-tee thread leaked; retightened, held ~33.5 psi.

## 2026-12-02

- Inline fuel pressure gauge picked out; no-start checklist reordered.

## 2026-11-13

- ECU identified as MSPNP-Pro MM9495. Oil pressure sensor, second coolant temp sensor and boost control solenoid kit are on hand, not installed.
- AEM X-Series 30-0300 wideband already installed; it is the ECU's AFR input. The AMP wideband that came with the ECU order is a spare.
- Corrected the record: 94–95 cars use a hot-wire MAF, not a vane AFM.
- **GM IAT wired** into the MAF harness plug (pin 3 signal, pin 4 ground). MAF unplugged and kept as an air filter spacer.
- **AEM wideband wired to the ECU:** white → old FM piggyback orange wire (on the factory Red/Blue O2 signal), brown → options pin A. Narrowband unplugged.
- EGO 1 Port changed to O2 In, EGO algorithm to No correction. AFR (7.31–19.19) and GM IAT calibrations loaded. TPS recalibrated. Timing set to Fixed 10° for a timing check.
- **No-start:** 0 RPM while cranking, empty tooth logger. Battery died.
- Tune reviewed against the Oct 17 backup: trigger settings unchanged, so the no-start was hardware, wiring or battery.

## 2026-11-05

- Confirmed: GT2560R turbo, oil feed restrictor present, light wastegate spring, 93 octane.

## 2026-10-17 and earlier

- Firmware upgraded to MS3 1.6.1 (backup tune saved first).
- Build as listed in [docs/build.md](docs/build.md): engine rebuilt (2024), turbo kit, fuel system, clutch, coolant reroute.
