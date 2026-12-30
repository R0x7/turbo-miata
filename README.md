# Claude is tuning my car

This is a 1994 Miata with a Flyin' Miata turbo kit (Garrett GT2560R), a rebuilt 1.8 and a MegaSquirt ECU (MSPNP-Pro). I bought the turbo kit in 2023 and the ECU in mid-2026. Somewhere in between I decided to see how far I could get tuning it with Claude.

There's no plugin wiring Claude into the laptop. Each session I go out to the car, start it, record a log in TunerStudio and bring the files back inside. Claude reads the log and tells me what it thinks is going on, and when the tune needs a change it writes a new tune file listing exactly what's different. I load that, burn it to the ECU and go record another log. I handle anything that needs hands or eyes, like the timing light, the idle screw or the multimeter.

I don't know yet whether this is a good way to tune a car, and finding out is half the point. This repo is where I'm keeping notes along the way.

## Contents

- [How it's gone so far](#how-its-gone-so-far)
- [Some ground rules](#some-ground-rules)
- [Where the information comes from](#where-the-information-comes-from)
  - [Sources used so far](#sources-used-so-far)
- [Where it's headed](#where-its-headed)
- [Current status](#current-status)
- [Next steps](#next-steps)
- [What's in here](#whats-in-here)
- [Recording a change](#recording-a-change)

## How it's gone so far

So far, the obvious explanation has usually been wrong.

**It wouldn't start.** The first time, the ECU saw no RPM at all while cranking. The battery was sagging so far under the starter that the trigger signal disappeared, and fully charging it fixed that. After that the engine synced but still wouldn't fire, and a timing light showed why: it was about 26° retarded, sparking after top dead center when the ECU was asking for 10° before. The cam angle sensor is from a 1.6 on a later head, and that combination is clocked differently from what the ECU expects. We confirmed true TDC on the crank pulley (the zip-tie test), then walked the Trigger Angle setting from 10 to -19 until the light agreed with the ECU. The sensor is paint-marked now so it can't move unnoticed.

**The idle hunted** between about 820 and 1,350 rpm every couple of seconds. We chased it with fuel at first, and that probably left a patch of the fuel table too rich (the wideband lags, so the lean reading was likely from a different cell). It's flagged to recheck. The real cause was the idle timing correction curve. It was backwards: it took timing away when the idle dropped and added it when the idle rose, so it kept pushing the engine further off target. It had been like that since before I started. Mirroring the curve stopped the hunt.

**Hot restarts stalled** unless I touched the throttle. The log showed the engine firing to about 735 rpm, dipping to 698, and then the ECU switching back to cranking mode. Cranking RPM was set to 700, so anything below that counted as cranking. Timing, dwell and fuel all jumped to cranking values on a running engine and it died. A throttle start got past 700 in one go, which is why it worked. The starter only turns the engine at 200–240 rpm, so dropping the setting to 400 fixed it, and every hot start since has been clean.

**The idle sat too high,** over 1,100 rpm against a 950 target, with the idle valve already fully closed. The ECU had nothing left to pull, so I turned the idle air screw in. Now it idles at 950 with the valve around 30% open and room to work in both directions.

**The alternator looked dead.** The ECU only saw about 12.5 V, but a meter across the battery read 14.2 V, so the alternator was fine and something between the battery and the ECU was losing voltage. In the logs the ECU voltage drops about a volt every time the fuel pump runs. That means resistance in the shared power feed to the ECU, injectors and fuel pump. More meter tests showed the ground side is good and the loss wandered from minute to minute, which pointed to a bad contact. The main relay was the first suspect, but it was the fuses: the 80 A main fuse had been cracked and the injector fuse was corroded. New fuses brought the ECU from 12.5 V to 13.7 V, and the fuel pump now pulls it down about a third of a volt instead of a full volt.

**The dead-time test gave an impossible answer.** To measure injector dead time I stepped the idle mixture target and watched how far the wideband moved. It only moved about two-thirds as far as commanded. The first run couldn't say more than that, because the idle valve kept adjusting and the airflow changed between steps. So we pinned the valve and ran it again. That gave a clean straight line pointing at a dead time of about 0.1 ms, which no injector has. Something is adding fuel that doesn't respond to the ECU. The oil has a slight fuel smell, probably from a flood a while back that I never changed the oil after, and fuel boiling out of hot oil into the intake would do exactly this. So I changed the oil and we ran the pinned test again on 2026-12-20. It barely moved. The mixture still follows only about three-quarters of a commanded change, and the line now points at about 0.25 ms, which still isn't a dead time. So it wasn't the oil, or not mainly. What's left is a real dead time shorter than the one in the tune, a small steady fuel leak, or the wideband, and idle data can't tell those apart. The curve stays as it is until the driving logs, where the pulses are longer.

**The idle hung after a rev.** After a throttle blip it sat at 1,350–1,550 rpm for six to eight seconds. Whenever the throttle opens, the ECU parks the idle valve at a preset opening, and that preset (44%) was left over from before I turned the idle screw in. The engine only needs about 29% now. Lowering the warm preset got the return to idle down to about two seconds.

**A small idle hunt came back,** about 50 rpm either side of 950, enough to hear. This time it's fuel. The idle was running leaner than its target, and the logs from the dead-time steps show the swing shrinking as the idle gets richer (about ±20 rpm at 14.0 against ±48 at 14.8). The fuel table is also too steep right where the idle sits, so a small rise in manifold pressure adds more fuel than the extra air needs. Richening the idle to 14.2 and flattening that corner of the table steadied the mixture and got rid of a dip after each rev. The rpm swing itself only shrank a little.

**Then I drove it.** The first drive on the new ECU was seven and a half minutes of light throttle on 2026-12-20. It stalled once pulling away with about 2% throttle. The mixture was on target, so it wasn't fuel; the log shows the idle valve closing as the throttle comes off idle, which probably doesn't help. The fuel table turned out to be close already: within about 5% of target nearly everywhere the drive reached, which wasn't far (light throttle, under 3,000 rpm). That log became a first correction of 16 cells.

**Then five more drives in one afternoon.** On 2026-12-28 I'd drive for ten minutes or so, stop, have the log read and a corrected fuel table written, load it and go again. The first of those logs showed the table 7–9% lean around 2,900 rpm and too rich when coasting. The earlier correction had only half fixed that lean spot, and the reason was the method: each reading was being booked to its nearest cell in the table, when most driving sits between cells. Spreading each reading over the four cells around it fixed the spot in one pass. Three corrections later, the drive home averaged 1% off target.

**I made boost by accident.** I was trying to hold 75–95 kPa to fill in the heavier-load cells, and it turns out that at 2,500 rpm this turbo is already past atmospheric at a quarter throttle or less. The log shows about eleven seconds in boost, up to about 3 psi, and the 115 kPa guard that was set for exactly this cut the fuel three times. The mixture was fine. The timing up there is still the untested base map, on 91 octane with no knock sensor, so I'm staying out of boost until the boost tune is written.

**The pull-away stall has a cause.** Every one of those drives had a near-stall pulling away gently, always with the mixture on target. The logs show the idle valve shutting over exactly three seconds every time the throttle opens, 35 times out of 35, which takes idle air away just as the clutch loads the engine. It's a setting called Close Delay, and the ECU maker's own idle guide says to start with it at 0. That change is loaded, but I haven't driven on it yet.

**That fix wasn't enough, and the next log said why.** On 2026-12-29 I drove on it and the revs still dropped every time I came to a stop, once to 392 rpm. The valve no longer shut when I touched the throttle. But with the valve left open, coasting in gear pulls less vacuum, just enough to cross the line where the ECU stops calling it "overrun" and starts calling it "idling". So the idle control saw an engine "idling" at 1,800 rpm and shut the valve itself to bring the revs down. One threshold moved from 20 to 30 kPa and the stops went to 800–965 rpm, the pull-aways on the road were clean, and the fuel cut on the overrun started working again. It cost something: a rev in neutral now dips to about 700 rpm on the way back down. The change for that is written and waiting.

**The voltage drop is back.** The same day a meter showed 14.4 V at the battery and 13.6 V at the engine feed, with the ECU reading 13.3 V. That's 0.8 V lost where it was 0.2–0.3 V right after the new fuses. I fitted the new main relay and nothing changed, and the main fuse measures clean, so it isn't either of those. What's left is the injector fuse and its socket, the relay socket and the wiring between them. This one has to be found before boost, because that feed runs the fuel pump and the injectors.

**The headlights gave away the idle screw.** At the end of the last drive I switched the headlights off while it idled. In the log the manifold pressure drops, and the idle valve winds all the way shut with the revs still a little over target. So with nothing switched on, the engine idles slightly fast on the idle screw alone and the ECU has nothing left to take away. The same thing shows up after a cold start, where the idle ran up to 140 rpm fast with the valve fully closed. The screw needs to come in a bit more.

Most of these were found by going through a log sample by sample, not by guessing.

## Some ground rules

These came out of the first few sessions, mostly from things going sideways:

- One change per tune file. If the next log is worse, there's only one thing to undo. The files are named by date and step, so the [tune history](tunes/README.md) reads in order.
- Compare each new tune with the one it came from before loading it.
- Don't touch `CurrentTune.msq`. TunerStudio rewrites it.
- Only tune fuel when the engine is fully warm.
- When something in these notes turns out to be wrong (it's happened with the octane and the rev limit), fix it and say when.
- Mark guesses as guesses. Some numbers in here, like injector duty in boost, are calculated rather than measured, and they say so.

## Where the information comes from

Most of what Claude works from is the car itself. That means the TunerStudio logs, the tune files and whatever I measure with a meter, a timing light or a gauge. Claude reads the `.mlg` logs directly rather than looking at screenshots of graphs, so it can see every sample of RPM, MAP, AFR, timing, pulse width and voltage. The tune files are plain XML, and a new tune is always built from the one that's actually in the ECU.

When a question can't be answered from the car, it goes looking. Roughly in this order of trust:

1. **Factory documents.** The 1994 wiring diagrams, the component locator and the fuse chart settled where the main relay is and what's on its circuit. The diagram's own label puts the relay on the wrong side of the engine bay, and the locator and other owners both disagree with it. So even the factory paperwork gets checked against something.
2. **The ECU maker's documentation.** The AMP install guide for this exact unit (pinouts, jumpers) and the MS3Pro manual (for example, don't use spark cut with a catalytic converter).
3. **Forums.** Mostly miataturbo.net and forum.miata.net, plus a Grassroots Motorsports thread on the charging circuit. This is where other people's real-world numbers come from, like how much voltage drop is normal, injector dead times, and where the same kit on the same injectors ran out of fuel. On 2026-12-18 it went through about 45 threads, read signed in. Earlier searches could only see excerpts, and the notes say which threads were read in full and which weren't.
4. **General tuning references.** DIYAutoTune, the MegaSquirt manual and HP Academy, used to check that the order of work made sense.
5. **Parts vendors.** Flyin' Miata, mainly for part numbers and what their own kit is rated at.

The rule is that a forum post is a data point, not an answer. Where sources disagree, or there's only one of them (the purple-top dead time is a single forum figure), the plan is to measure it on the car instead.

The build history comes from my own paperwork: about 29 order receipts from 2023 to 2026, the machine shop invoice and my compression test numbers. That's what [docs/parts-and-costs.md](docs/parts-and-costs.md) and [docs/build.md](docs/build.md) are built from.

### Sources used so far

Factory and ECU documents:

- [1994 system wiring diagrams](https://www.mellens.net/mazda/Mazda-Miata-1994/wiring.pdf)
- [1994 electrical component locator](https://www.mellens.net/mazda/Mazda-Miata-1994/electrical_component_locations.pdf)
- [1994 fuses and circuit breakers](docs/reference/1994-fuses-and-circuit-breakers.pdf) (a copy is kept in this repo)
- [AMP MM9495 install guide](https://ampenginemanagement.com/blogs/mspnp-pro-documentation/pro-mm9495-installation)
- [MS3Pro manual, firmware 1.6.1](https://cdn.shopify.com/s/files/1/0960/0014/7754/files/MS3Pro_User_Manual_Firmware_1.6.1_MSPNP.pdf)
- [DIYAutoTune MSPNP-Pro MM9495 page](https://www.diyautotune.com/product/mspnppro-mm9495/)
- [DIYAutoTune: MS3Pro closed-loop idle, PWM valve](https://www.diyautotune.com/support/closed-loop-idle-pwm/) (Close Delay of 0 as the starting value)

Forum threads:

- [OEM ECU wiring circuit: is voltage drop on 12V-IGN to ECU intended behavior?](https://www.miataturbo.net/ecus-tuning-54/oem-ecu-wiring-circuit-voltage-drop-12v-ign-ecu-intended-behavior-79223/)
- [Voltage discrepancy on 12V+ to Megasquirt](https://www.miataturbo.net/megasquirt-18/voltage-discrepancy-12v-megasquirt-problem-61837/)
- [14.6V at battery, MS reporting 13.2V](https://www.miataturbo.net/megasquirt-18/14-6v-battery-ms-reporting-13-2v-102009/)
- [Main relay failure](https://www.miataturbo.net/general-miata-chat-9/main-relay-failure-91002/)
- [Main relay gets very hot](https://forum.miata.net/vb/showthread.php?t=698380)
- [Ignition switch story (burning main relays)](https://www.miataturbo.net/general-miata-chat-9/ignition-switch-story-burning-main-relays-108742/)
- [An NA6 build thread, page 3](https://www.miataturbo.net/build-threads-57/bartons-na6-85627/page3/)
- [How to find your injector dead time](https://www.miataturbo.net/ecus-tuning-54/how-find-your-injector-dead-time-56061/)
- [Miata charging circuit](https://grassrootsmotorsports.com/forum/grm/miata-charging-circuit-need-some-learning/258297/page1/) (Grassroots Motorsports)
- [Cleaning the ignition switch](https://www.miata.net/garage/CleaningIgnitionSwitch.html) (miata.net garage)

Parts:

- [Flyin' Miata stock main relay](https://flyinmiata.com/products/stock-main-relay)
- [Flyin' Miata fuel pump rewire kit](https://www.flyinmiata.com/products/trackspeed-fuel-pump-rewire)

The rest of the threads from the 2026-12-18 search are summarized in the [change log](CHANGELOG.md) rather than listed one by one.

## Where it's headed

The goal is roughly 200 hp, but I'd rather have a car that's safe than hit a number. So boost stays on the wastegate spring (around 7 psi), with no boost controller and conservative timing. There's no knock sensor (I may revisit that) and the fuel is 91 octane, so timing in boost will stay well under the base map. The stock-size injectors are staying for now, which caps the boost phase at 5,500 rpm.

Boost on purpose is close but not here. The fuel table off boost is done for now and the stops and pull-aways are sorted. Next is finding the voltage drop, the rest of the drivability work, then a boost leak test and a conservative first-boost tune. Then boost comes in small steps. The full order is in [docs/tuning-roadmap.md](docs/tuning-roadmap.md).

This isn't a professional tune and there's no dyno. If something in here looks wrong to you, it might be.

## Current status

_Last updated: 2026-12-29_

| | |
|---|---|
| Running? | **Starts hot and cold without throttle, idles on target and drives.** Eight drives on the new ECU so far (2026-12-20, 2026-12-28 and 2026-12-29), about 75 minutes in all. One stall, on the first. The dips when stopping and pulling away are fixed on the road since step 18 (2026-12-29); slipping the clutch at parking speed can still pull it down to 350–700 rpm (about 300 miles of break-in before that were on the old piggyback) |
| Warm idle | ~950 rpm, swinging about ±30 rpm; 15–45 rpm high with no electrical load, where the idle valve is already shut. AFR against the 14.2 target depends on the intake temperature: 1.5% lean heat-soaked, up to 6% rich on a cool evening. After a cold start it idles 20–140 rpm fast from about 95 to 180°F |
| Fuel table | **Done for now off boost** (steps 13–16). On the last drive steady running averaged 1% lean: within 1.5% at 65–85 kPa from 2,000 to 3,600 rpm, within 4% in the mid range. Little data under 2,000 rpm at heavy load or above 3,600 rpm. The boost rows are untested |
| Ignition timing | Verified with a timing light, Trigger Angle **-19**, on "Use Table" |
| Tune in the ECU | `2026-12-29_step18-overrun-threshold.msq`, loaded and driven 2026-12-29; burn not confirmed. Step 17 is confirmed burned. `2026-12-29_step19-fuel-cut-delay.msq` is written and not loaded |
| Electrical | **Voltage drop back: about 0.8 V on 2026-12-29** (battery 14.4 V, diagnostic box +B 13.6 V, ECU 13.3 V at idle). It was 0.2–0.3 V after a cracked 80 A main fuse and a corroded injector fuse were replaced on 2026-12-18. A new main relay changed nothing and the main fuse reads 0 V across it. Still to check: the injector fuse and its socket, the relay socket, the wiring either side. To be fixed before boost |
| Power goal | About 200 hp, safety first: wastegate spring only (~7 psi), no boost controller, conservative timing |
| Fuel and limits | 91 octane (California pump premium). Catalytic converter fitted. No knock sensor for now (to be revisited). The 265 cc injectors stay for now, so the boost phase is limited to 5,500 rpm |
| Oil | Changed 2026-12-20, after a slight fuel smell was found on 2026-12-18 (probably from an earlier flood) |
| Injector dead time | Unresolved. Two pinned sweeps, before and after the oil change, give 0.1–0.25 ms, which is not a real dead time. The tune's curve is unchanged |
| Boost | **None on purpose.** About 11 s of unplanned boost on 2026-12-28, up to 122 kPa (about 3 psi), caught by the 115 kPa fuel-cut guard. Nothing wrong in the log, but the boost timing is untested. The turbo passes 100 kPa on 18–30% throttle at 2,500–3,000 rpm |

## Next steps

1. **Check which tune is in the ECU.** If TunerStudio reports a difference between the ECU and the project on connecting, step 18 was not burned.
2. **Find the voltage drop.** Battery negative off, pull the injector fuse and the main relay, look at the contacts in both sockets, clean and tighten. Then battery against +B at idle again; the target is under 0.3 V.
3. **Load step 19** (fuel-cut delay 1.0 s) and check that a rev in neutral lands at about 900 rpm or above, and that the stops and pull-aways are still good.
4. **Idle screw in a little,** fully warm with the headlights and fan off, until the idle valve sits at about 35–40% at 950 rpm. Then a new landing table for the valve: warm rows up to match, cold rows down.
5. **Stay under 100 kPa.** At 2,500 rpm and above that means less than about 18% throttle. The 115 kPa guard is still set.
6. **The rest of the drivability pass:** accel enrichment (lean on every throttle opening), warm-up and afterstart, the intake-temperature correction, then closed-loop EGO back on.
7. **Recheck timing at ~3,000 rpm** with Trigger Angle -19.
8. **Before any boost on purpose:** the voltage drop fixed, a boost leak test and the first-boost tune (lower boost timing, richer boost rows, 5,500 rpm limit). The fuel pressure gauge check is optional since 2026-12-29: worth doing when convenient, for the real base pressure and a leak-down reading.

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
