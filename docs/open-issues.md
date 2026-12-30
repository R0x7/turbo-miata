# Open issues and things to verify

## Open faults

### Voltage drop in the switched engine feed (fixed 2026-12-18, back 2026-12-29)

#### Back, 2026-12-29

**Open again.** Engine idling, fan off, during a warm-up from cold:

- **Meter:** 14.4 V across the battery; 13.56–13.6 V from diagnostic box +B to its ground, and the same to the chassis. About 0.8 V lost (0.2–0.3 V on 2026-12-18). The ground side is still good, so the loss is on the positive side.
- **ECU:** 13.3 V at the same time (log `2026-12-29_17.30.58.mlg`). It reads about 0.3 V under +B, as on 2026-12-18, and about 1.1 V under the battery.
- **New main relay fitted** (the aftermarket copy that was on hand): **no change in the readings.** The relay itself is not the cause.
- **80 A MAIN fuse: 0 V across it** at idle. The INJ 30 A fuse could not be probed.
- **What is left:** the INJ fuse and its socket, the relay socket terminals, and the white/green and white/red wires either side of the relay. The battery sits at a normal 14.4 V, and the alternator's sense wire is on white/green, which hints that the loss is after that point; that reasoning was wrong once before (2026-12-18), so it is a hint and no more.
- **Next:** battery negative off, pull the INJ fuse and the relay, look at the contacts in both sockets for corrosion, browning or looseness, clean and tighten, and measure again.
- **Why it matters:** this feed runs the fuel pump and the injectors, and the loss grows with load. It is to be fixed before any boost on purpose. If it cannot be found, the fuel pump's own battery-fed relay is back on the table.

#### Fixed 2026-12-18

New engine fuses in the under-hood block fixed it. The main relay is still the original.

- **What was found:** the old INJ 30 A fuse had blue-green corrosion on its element. The old 80 A MAIN fuse had no plastic cover and had been cracked at some point. The other cartridges looked sound. Both sit in series in the white/green feed (battery → MAIN → INJ → main relay), so either could explain a drop that wandered. The MAIN fuse was probably the bigger part of it. The earlier reasoning that the INJ fuse was "probably fine" (from the alternator's sense voltage) did not hold.
- **Meter, engine idling:** battery 14.2–14.3 V, diagnostic box +B to engine ground 14.0 V. A 0.2–0.3 V drop, inside the under 0.3 V target (was 0.45–1.8 V).
- **ECU (TunerStudio):** 13.7 V steady at idle (was 12.5–12.6 V). It reads about 0.3 V under the meter's +B; the two agreed on 2026-12-15, so check once with both at the same moment.
- **Fuel pump prime** (log `2026-12-18_20.24.21.mlg`): 11.4–11.5 V while the pump primes, 11.8 V after it stops. The pump now costs about 0.3–0.4 V, against about 1.1 V before. Cranking 8.9–9.0 V (was 7.9–8.9 V).
- **Idle mixture barely moved.** Warm idle at ~180°F: AFR mean 14.5 at 13.7 V and 2.70 ms pulse width, against 14.75 at 12.86 V and 2.87 ms on 2026-12-15 (`2026-12-15_20.45.32.mlg`). The ECU shortened the pulse about 0.17 ms for +0.84 V and the mixture held, so the dead-time voltage correction is roughly right. This does not replace the dead-time sweep.
- **Not needed now:** the fuel pump's own battery-fed relay (it was the fallback if more than about 0.5 V remained).
- **Still to do:** fit a cover on the MAIN fuse, clean the INJ socket terminals, check the MAIN fuse bolts after a drive, and fit the genuine Mazda main relay when it arrives (the aftermarket copy stays a spare). Test 6 (ignition switch plug) is still worth doing as a side check.

The record below is kept as it was while the fault was open.

#### Found 2026-12-15

With the engine idling:

| Where | Voltage |
|---|---|
| Across the battery terminals | 14.15–14.2 V |
| +B to GND in the under-hood diagnostic box | 12.4–12.7 V |
| At the ECU (TunerStudio) | 12.5–12.6 V |

So the ECU's reading is right, and the feed it measures is about 1.3–1.7 V low. That feed is the white/red wire from the main relay; it powers the ECU, the injectors, the idle valve, the cam angle sensor, the diagnostic box +B terminal and, through the circuit opening relay under the dash, the fuel pump.

#### Measured 2026-12-17

Multimeter, engine idling. TunerStudio was not connected, so there is no ECU reading from this day.

| Where | Voltage |
|---|---|
| Across the battery terminals | 14.35 V |
| Diagnostic box +B to bare engine metal (test 1) | 13.4 V, then 13.9 V on a retest a few minutes later |
| Diagnostic box GND to bare engine metal (test 2) | 0 V |

- **The ground side is good, so the whole loss is on the positive side.**
- **The drop wanders:** 0.95 V, then about 0.45 V at the retest (the battery was not re-measured then), against 1.5–1.8 V on 2026-12-15. A drop that moves this much between days and within one session is a poor contact, not wire resistance.
- Test 3 (across the relay) was not done: the backs of the relay wires can't be reached without pulling the fuse box.
- Test 4 was inconclusive. The main relay is the original, marked B6S8 (the 1990–97 Denso part). After idling it felt mildly warm, not hot, and the coil alone warms a relay.
- Not yet done: a wiggle test (meter on +B, press and wiggle the relay and the INJ fuse, watch for a jump), the fuse voltage drops (test 5) and the ignition switch feed (test 6).
- **Verdict: replace the main relay, inspect and clean its socket, then re-measure battery against +B at idle.** Target is under about 0.3 V. A new relay and fuses are on order (see [parts-and-costs.md](parts-and-costs.md)).

**Under-hood fuse box, the same day,** read from a photo against the [1994 fuse chart](reference/1994-fuses-and-circuit-breakers.pdf):

- Matches the chart: 1 HEAD 30 A, 2 INJ 30 A, 3 MAIN 80 A (bolt-in, looks intact), 4 BTN 40 A, 6 COOLING FAN 30 A, 8 AD FAN 20 A, 9 ST SIG 10 A.
- Position 5 (ABS 60 A, ABS cars only): a pale pink cartridge is fitted; its rating has not been read.
- Position 7 (AIR BAG 10 A): the slot looks empty. Not known whether it was pulled on purpose. Leave it empty until that is settled.
- Position 10 (RETRACTOR 30 A): a yellow fuse that looks like a 20 A is fitted.
- These three odd positions were read from a blurry photo and have not been confirmed on the car.
- The cartridges are standard-size female PAL fuses (Littelfuse PAL030BP / PAL040BP, Bussmann BP-FMX-30 / BP-FMX-40), not the mini size.

**When the parts arrive:**

1. Before changing anything, note the warm idle AFR and the battery and +B voltages. The injector dead-time check needs the before and after AFR.
2. Battery negative off. Wait a few minutes before going near the AIR BAG slot.
3. Swap the main relay. Look into its socket for green, browned or loose terminals and clean them.
4. Replace the 30 A cartridges in positions 1, 2 and 6, and the 40 A in position 4. Look hardest at the INJ socket (position 2).
5. Unbolt the MAIN fuse, clean the bolt faces and retighten, or fit the new one if its tabs match.
6. Reconnect, idle, and measure battery against +B again, with TunerStudio connected so the ECU reading is logged too. Note the warm idle AFR.

#### Researched 2026-12-15 (nothing new measured on the car)

**It is real and it is resistance, roughly 0.25 Ω between the battery and the white/red feed.** The datalogs show it: with the key on and the engine off, the ECU reads 10.5–10.8 V during the two-second fuel pump prime and 11.6–12.0 V as soon as the pump stops (`2026-12-15_20.40.19.mlg`, `2026-12-13_13.58.23.mlg`). The pump alone costs about 1.0–1.1 V, and a 165 L/h pump of this type is rated at about 4.2 A. A reading that moves with load like this is not an ECU calibration error.

What follows from that:

- The 7.9–8.9 V the ECU sees while cranking includes this loss, so the battery itself is probably nearer 9.5–10 V while cranking (estimate).
- The loss grows with current. In boost, with injector duty and pump load up, it should pass 2 V (estimate).
- A contact carrying this is how main relays overheat and fail, which stalls the engine.
- The ignition coils are fed separately from the ignition switch, so the ECU is running slightly more dwell than the coils need. Harmless at this level.

**Other owners have had it.** The Miata runs the pump, ECU and injectors through one relay and one feed, and a gap between battery and ECU voltage is a regular forum topic. Reports are usually 0.5–1 V, so this car is at the high end. The closest match is an NA6 whose ECU supply sagged until the main relay melted; moving the fuel pump to its own battery-fed relay left 0.1–0.2 V. No one was found documenting a fix for a case of exactly this size.

**Where it probably is.** The path is battery → 80 A MAIN fuse → INJ 30 A fuse → white/green → main relay → white/red.

- White/green also feeds the alternator's voltage-sense terminal. A bad INJ fuse contact would make the alternator overcharge to compensate (about 15.5 V at the battery), and the battery sits at 14.2 V. So the INJ fuse and everything before the white/green split are probably fine.
- That leaves the main relay contacts, its socket terminals, then the white/red wire up to its first splice.
- On a 94 the main relay is in the main fuse/relay block at the right rear corner of the engine bay, near the firewall, marked FUEL INJ on the lid (1994 component locator). The wiring diagram's own label says "left rear of engine compartment"; the locator and owners both contradict it. Its four wires: white/green (feed), white/red (out), black/white (coil, from the ENGINE 15 A fuse), black (coil ground).

**Checked against the 1994 wiring diagrams on 2026-12-16** (engine performance, two sheets, and charging). They confirm the path above and the white/green wire to the alternator plug, and add:

- **Everything on white/red:** ECU pin 1B, the four injectors, the fuel pump relay (its coil and the pump's own power), diagnostic box +B, CAS, MAF plug, idle valve, purge valve, the two EGR solenoids and the pressure regulator solenoid.
- **Not on white/red:** the ignition coils (blue wire from the ignition switch) and the O2 sensor heater (METER 10 A fuse).
- **Grounds:** the diagnostic box GND and the ECU's power grounds (2A, 2B, 2C) share one point, G115 at the rear of the engine, so those two readings would agree even with a bad G115. The fuel pump grounds separately at G402 in the left rear wheel well. The pump alone moves the ECU reading by about 1 V and its current never passes through G115, so **at least that 1 V is lost on the positive side**. A bad G115 could only explain the remainder; tests 1 and 2 below check it.

The diagrams are schematic and do not show where the white/red splices physically sit in the harness.

**Tests, engine idling** (status 2026-12-17: 1 and 2 done, 3 skipped, 4 inconclusive, 5 and 6 not yet done):

| # | Probes | Reading | Meaning |
|---|---|---|---|
| 1 | Red on diagnostic box +B, black on bare engine metal (alternator case or a lifting hook) | About 12.5 V | The loss is on the positive side |
| | | About 14 V | The diagnostic box / ECU ground is the fault |
| 2 | Black on diagnostic box GND, red on bare engine metal | Under 0.1 V | Ground is good |
| 3 | One probe on the back of the white/green wire at the main relay plug, the other on the back of the white/red wire | Over about 0.3 V | The relay or its socket |
| | | Near zero, with white/green already low | INJ fuse contacts or the fuse block |
| 4 | After ten minutes of idling, feel the relay and the INJ fuse | Noticeably warm | That contact is the bad one |
| 5 | One probe on each side of a fuse: MAIN 80 A, INJ 30 A, COOLING FAN 30 A and ST SIG 10 A under the hood, ENGINE 15 A in the cabin panel | Under about 0.05 V | Healthy |
| | | Over 0.1 V | That fuse or its socket is losing voltage |
| 6 | Red on each of the two test points on top of the ENGINE 15 A fuse in the cabin panel, black on bare metal; compare with the battery | Within about 0.5 V of the battery | The ignition switch feed is healthy |
| | | More than about 0.5 V lower | Look at the ignition switch plug under the steering column |

The relay sits in the fuse block, so if the backs of its wires can't be reached for test 3, skip it and swap the relay. Do test 5 after tests 1–4, so reseating fuses doesn't hide the fault before it has been measured. Afterwards, with battery negative off, pull each fuse and look for corrosion, browned plastic or loose terminals. The MAIN fuse is bolted in; clean the bolt faces and tighten. Replace like for like, never with a higher rating.

Test 6 was added on 2026-12-18 after a forum search. One owner burnt three main relays before finding the ignition switch plug under the dash melted, and a melted switch plug is a known fault on these cars. On the 1994 diagram the switch does not carry the white/red feed; it only powers the main relay's coil through the ENGINE 15 A fuse. So it is a side check, not the prime suspect. To look at the plug: battery negative off and wait a few minutes (air bag); drop the lower steering column cover (on a 1990, four Phillips screws from below, one deeply recessed and one a machine screw that goes back in its own hole; not confirmed for the 1994 column); find the white six-terminal plug on the switch, on the side of the column away from the key; look for browned or melted plastic and discoloured terminals. Leave any yellow connector alone.

Test 4 is weak evidence either way: owners report that a healthy main relay runs hot in normal use.

**Fix.** Fit a new main relay (Mazda B5B4-18-811) and clean or tighten its socket terminals, then measure again. If more than about 0.5 V is still missing, put the fuel pump on its own fused relay fed from the battery (battery and pump are both at the back of the car).

Fix before boost, and preferably before the first drive. The tune stays valid either way: the ECU measures the same feed the injectors run on, so its voltage corrections have been right and will follow when the voltage comes up. Expect the ECU reading to rise to about 14 V and dwell to shorten slightly.

Sources:

- [OEM ECU wiring circuit: is voltage drop on 12V-IGN to ECU intended behavior?](https://www.miataturbo.net/ecus-tuning-54/oem-ecu-wiring-circuit-voltage-drop-12v-ign-ecu-intended-behavior-79223/) (97 Miata, 0.6 V; not by design)
- [An NA6 build thread, page 3](https://www.miataturbo.net/build-threads-57/bartons-na6-85627/page3/) (melted main relay; pump on its own relay left 0.1–0.2 V)
- [Voltage discrepancy on 12V+ to Megasquirt](https://www.miataturbo.net/megasquirt-18/voltage-discrepancy-12v-megasquirt-problem-61837/) (0.5–0.75 V)
- [14.6V at battery, MS reporting 13.2V](https://www.miataturbo.net/megasquirt-18/14-6v-battery-ms-reporting-13-2v-102009/) (MSPNP Pro; no resolution found)
- [Main relay failure](https://www.miataturbo.net/general-miata-chat-9/main-relay-failure-91002/) (contact resistance, heat, relay failure)
- [Miata charging circuit](https://grassrootsmotorsports.com/forum/grm/miata-charging-circuit-need-some-learning/258297/page1/) (what the INJ fuse and main relay feed, 1990 diagram)
- [Flyin' Miata stock main relay](https://flyinmiata.com/products/stock-main-relay) (part number; check the socket for corrosion)
- [Ignition switch story (burning main relays)](https://www.miataturbo.net/general-miata-chat-9/ignition-switch-story-burning-main-relays-108742/) (three relays burnt, switch plug melted; cured by a dedicated fuel pump relay)
- [Main relay gets very hot](https://forum.miata.net/vb/showthread.php?t=698380) (a healthy relay runs hot)
- [Cleaning the ignition switch](https://www.miata.net/garage/CleaningIgnitionSwitch.html) (1990 car: column cover, switch and plug)
- [Flyin' Miata fuel pump rewire kit](https://www.flyinmiata.com/products/trackspeed-fuel-pump-rewire) (a ready-made dedicated pump relay)
- [1994 system wiring diagrams](https://www.mellens.net/mazda/Mazda-Miata-1994/wiring.pdf) (Mitchell set: page 16 and 18 engine performance, page 54 charging)
- [1994 electrical component locator](https://www.mellens.net/mazda/Mazda-Miata-1994/electrical_component_locations.pdf) (main relay and fuse block locations)
- [1994 fuses and circuit breakers](reference/1994-fuses-and-circuit-breakers.pdf) (Mitchell, 7 pages: fuse block locations and what each fuse feeds; copy of [the original](https://www.mellens.net/mazda/Mazda-Miata-1994/fuses.pdf))

The first MiataTurbo thread and the ignition switch thread were read in full on 2026-12-18. The other MiataTurbo threads were read from search excerpts only.

### Protections that cut spark, with a catalytic converter fitted (fixed 2026-12-18)

**Fixed 2026-12-18 by step 10** (`2026-12-18_step10-cat-fuel-cut.msq`, burned): overboost is on fuel cut only and the AFR-safety spark-kill time is 0 s.

Found 2026-12-17 in a review of the tune. The car has a catalytic converter, and two protections that were live in the ECU cut spark:

- **Overboost protection** cuts fuel and spark together (the 115 kPa guard).
- **AFR safety** kills spark for 0.5 s with the injectors still firing, then cuts fuel.

The MS3Pro manual says not to use spark cut for overboost on a car with a catalytic converter, because backfires can damage it, and to set the AFR-safety spark-kill time to 0. Both protections are likely to act on the first drives: the turbo can reach 115 kPa, and an untuned part of the fuel table can trip AFR safety.

**Fix, before the first drive:** a new tune (step 10) with overboost on fuel cut only and the AFR-safety spark-kill time at 0 s. Done 2026-12-18.

### Dead-time sweep reads 0.1–0.25 ms; not the oil

**Repeated on fresh oil, 2026-12-20: almost no change.** Three pinned steps plus a repeat of the first, fully hot. From the 13.0 step to the 10.5 step the ECU commanded 20.7% more fuel flow and the mixture showed 15.7% more (19.2% and 14.0% on 2026-12-18). The line fit gives an intercept of 0.23–0.28 ms (likely range 0.18–0.31), against 0.01–0.07 ms for the 2026-12-18 run put through the same script. The repeated step agreed with the first to about 0.5%. Read as steady fuel, with a real dead time of 0.8 ms, the share fell from about 21% of idle fuel to about 17%. So the oil change removed a small part at most, and fuel boiling out of the oil is not the main cause. Table in [../sessions/2026-12-20.md](../sessions/2026-12-20.md).

Still not told apart: a real dead time shorter than the tune's 0.96 ms together with how these injectors behave at short pulses, a steady fuel source (a leaking injector; the regulator diaphragm is ruled out, since the hose-pull check passed and the hose was dry), or a wideband that compresses its readings. Idle data cannot separate them. **The curve stays as it is, and the question no longer holds up the first drive:** the driving logs have longer pulses, where a steady fuel source would nearly vanish and a dead-time error would not. The idle cells of the VE table will need redoing if the curve ever changes.

**Purge vapour ruled out, 2026-12-29.** The charcoal canister's vacuum line was found disconnected, with the nipples on the engine side capped. Nothing from the canister reaches the intake, so it cannot be the steady fuel source, and the purge-hose pinch test is dropped.

The record below is as written on 2026-12-18.

Found 2026-12-18. Two mixture sweeps at warm idle, the second with the idle valve pinned, both say the fuel delivered at idle behaves like k × (pulse width − about 0.1 ms). The tune's dead time at that voltage is 0.97 ms, and 0.5–0.8 ms is normal for this kind of injector, so 0.1 ms is not a dead time. The mixture follows only about two-thirds of a commanded change. Tables and fits are in [../sessions/2026-12-18.md](../sessions/2026-12-18.md).

Possible causes, not yet told apart:

- **Steady fuel that does not come from the commanded pulse,** 17–28% of idle fuel if the real dead time is 0.65–0.97 ms. The oil has a slight fuel smell (2026-12-18), most likely from an earlier flood, and has not been changed since. Fuel boiling out of hot oil is drawn into the intake through the PCV, and the mixture is known to drift richer as the engine warms. A leaking injector or a regulator diaphragm leaking into its vacuum hose would look the same.
- **Injectors non-linear at short pulses** (about 1.6–2.0 ms of fuel pulse at idle).
- **The wideband compressing its readings.** The gauge and the ECU share one sensor, so their agreement does not rule it out.

**Next:** oil and filter change before driving. Then, fully hot, repeat three pinned steps (13.0, 10.5, 15.5). A response closer to one-for-one means the oil was the cause, and that run gives a usable dead time. No change means the regulator hose and the injectors move up the list. The dead-time curve stays as it is meanwhile; setting it to 0.1 ms would be wrong whatever the cause.

### Idle hangs after a rev (fixed 2026-12-20, one check left)

**Step 11 loaded and tested 2026-12-20.** Five blips to 3,800–4,300 rpm, fully hot: the valve lands at 34.5% (33% was predicted; the difference has not been looked into) and the engine is under 1,100 rpm in 1.9–2.1 s, against 4.5–5.4 s before. Left over: a dip to 729–862 rpm about 2.4 s after the throttle closes, with no stall, then 5–10 s of the idle hunt below. Still to check: a cold start, because the cold rows were left alone.

Found 2026-12-18. After a throttle blip the idle sits at 1,350–1,550 rpm for 6–8 s before closed loop winds it down. Whenever the throttle leaves closed, the idle valve goes to the closed-loop initial-value table plus the dashpot adder: 40.9% + 3.1% = 43.9%. Since the idle screw was set on 2026-12-15 the engine needs only 28–29% to idle at 950, so it lands with far too much air. A step 11 tune is written (initial-value lookup by coolant instead of intake temperature; the 160 and 200°F rows lowered by about 11 points) and **not loaded yet**. The cold rows were left alone, so some hang may remain during warm-up.

### Idle hunt and a lean idle (step 12 burned 2026-12-20)

**Step 12 burned and tested 2026-12-20.** Warm idle 14.17–14.26 against the 14.2 target. The mixture swing is nearly halved (standard deviation 0.09–0.10 against 0.16) and the dip after a rev is gone (lowest 940–975 rpm against 729–862). The rpm hunt is only a little smaller: standard deviation 20–21 against 23. Left over after a blip: one rebound to about 1,100 rpm, settled within about 5 s. Tables in [../sessions/2026-12-20.md](../sessions/2026-12-20.md).

Found 2026-12-20 (`smallIdlehunt.mlg`, 181°F, step 10). The idle swings mostly 25–50 rpm either side of 950 (872–1,015 at worst) on a cycle of about 2 s. It is harmless but audible.

- **The idle is lean of its 14.5 target:** 14.86 with a 76°F intake, 15.3–15.5 after a hot restart with the intake at 97°F and the fan on.
- **The swing follows the mixture.** Pinned steps the same day: about ±18 rpm at AFR 12.1, ±20 at 14.0, ±33 at 15.4; ±48 at 14.84 with the valve free. The 2026-12-18 sweeps show the same order.
- **The VE table is too steep where the idle sits.** At 950 rpm it goes from 39.75 at 30 kPa to 48.7 at 35 kPa, about 4% per kPa. When rpm dips, MAP rises about 2 kPa and the fuel over-responds, while the idle valve and the idle timing correction both chase rpm. From the pinned steps (air flow fixed, fuel taken as it measured), the table is 1–1.5% per kPa too steep.

**Step 12 was written for it** (`2026-12-20_step12-idle-fuel.msq`): the 30 and 35 kPa VE rows raised at 500–1200 rpm, the 30 kPa row more than the 35, and the idle AFR target 14.5 → 14.2. Expected: about 14.2 with a cool intake, about 14.4 heat-soaked. The mixture moves only about three-quarters of what is commanded (the dead-time question above), and the changes allow for that.

### Fuel readings to correct

**After five more drives, 2026-12-28** (steps 14, 15 and 16; numbers in [../sessions/2026-12-28.md](../sessions/2026-12-28.md)). The off-boost table is done for now. On the drive home (`2026-12-28_16.06.21.mlg`, step 16) steady running averaged 1.0% lean.

| Where | Off target | |
|---|---|---|
| Idle | About 1% lean | Left alone |
| 65–85 kPa at 2,000–3,600 rpm | Within 1.5% | Corrected in step 16 on thin data, then confirmed |
| 42–55 kPa at 2,000–3,050 rpm | Within 4% | |
| 2,750–3,050 rpm at 32–52 kPa | Was 8–9% lean on step 13; 1.5% at light load on step 14 | The dip in the 2,900 column, filled by steps 14 and 15 |
| 1,150–1,650 rpm at 22–42 kPa, coasting down with the throttle closed | 6–10% lean with a 112–125°F intake; within 2–4% at 80–100°F | Heat soak, not the table. Not corrected |
| 17–22 kPa right after an overrun fuel cut | Reads 8–15% lean | Not trusted: the AFR swings from 13 to 17.8 for several seconds after a cut. Left alone |
| About 1,800 rpm at 75–110 kPa | About 5% lean on 2.5 s of data | +3% at 90 and 100 kPa in step 17 |
| Heavy load under 2,000 rpm, and above 3,600 rpm | | Little or no data |
| Above 100 kPa | 2–5% lean of a 12.5–12.8 target in about 11 s of unplanned boost | Base-map rows. To be redone in the first-boost tune |

**First drive, 2026-12-20** (`firstdrive.mlg`, steady samples only). Within about 5% of target nearly everywhere it reached. Step 13 moved 16 cells. Kept for the record; the table above supersedes it.

| Where | Off target | |
|---|---|---|
| Idle cells | 1% rich | Left alone |
| 20 kPa at 1,500–2,300 rpm (closed-throttle coasting) | 6–12% rich | Corrected in step 13 by about 1–6% |
| 25–30 kPa at 2,300 rpm | 5–6% rich | Corrected in step 13 |
| 35–40 kPa at 1,500 rpm | 5% lean | Corrected in step 13 |
| 2,900 rpm at 35–45 kPa | 5–6% lean | Corrected in step 13. The table has a dip in this column |
| 45–70 kPa at 2,300 rpm | Within 2% | |
| Above 50 kPa, and above 2,900 rpm | | Almost no data yet |

### Stall pulling away, and the idle valve off idle

Found 2026-12-20 on the first drive. One stall and one near-stall (304 rpm) pulling away from a stop with about 2% throttle. The mixture was on target, so it is not fuel. With the throttle barely open the idle valve winds down from 28% to 19% in about 1.5 s (11.8% in a cruise), which takes air away just as the clutch bites. Coming to a stop, revs dipped to 530–750 rpm nine times without stalling. For now: more throttle when pulling away. Look at the valve's off-idle behaviour in the drivability pass.

**Cause found 2026-12-28: Close Delay, 3 s.** Every drive that day had near-stalls pulling away with 1–3% throttle (481–632 rpm). In 35 throttle openings across the logs the idle valve always reaches its closed position 3.0 s after the throttle passes 1%, whatever duty it starts from and whatever the revs are doing. Closed is 10.2% with the fan off, 11.8% with it on. The clearest case is at 85.8 s in `2026-12-28_15.54.09.mlg`: 31% to 12% while the revs fall to 504. The help text in the ECU's definition file says the timer waits until the revs are 200 above target; the logs do not show that.

The dips when coming to a stop have the same cause. After about 3 s of driving the valve is fully closed, and when the clutch goes in it only creeps open through the closed-loop control as the revs fall (10% to 21% while the revs went from 1,350 to 536 on the drive home).

**Fix: step 17,** Close Delay 3 → 0 s ("do not close", the starting value in [DIYAutoTune's closed-loop idle guide](https://www.diyautotune.com/support/closed-loop-idle-pwm/)). Loaded 2026-12-28 with the engine off; not yet run.

To check on the next drive:

- Pull-aways with light throttle, and stops.
- Lift-offs in gear. With the valve staying open, manifold pressure on the overrun will rise from 15–18 kPa, perhaps to 20–25. The ECU counts it as overrun only below 20 kPa, so the overrun fuel cut may stop working and engine braking will be a little weaker. If so, raise the overrun threshold; idle sits at 32–33 kPa, so there is room.

**Step 17 driven 2026-12-29: not enough by itself.** The valve no longer shuts when the throttle opens. But with it held open, closed-throttle manifold pressure in gear is 20–28 kPa (about 21 at 1,800–2,400 rpm, 23–28 lower down), at or above the 20 kPa overrun threshold. This ECU decides between "idling" and "overrun" from that threshold, so it classed a coasting engine as idling, switched closed-loop idle on after its 1 s delay and wound the valve from about 30% to the 10.2% floor in 1–1.5 s. Eight clutch-in stops dipped to 392–725 rpm and three pull-aways to 504–687 (`2026-12-29_17.55.41.mlg`).

**Fix: step 18,** overrun MAP threshold 20 → 30 kPa (and fuel back at 1,700 rpm instead of 1,400 on a fast fall). Driven the same day (`2026-12-29_18.11.54.mlg`): five clutch-in stops bottomed out at 801–965 rpm, six road pull-aways at 895–1,091, with the valve at 30–34.5% each time. **Fixed on the road.** Burn not confirmed.

Left over:

- **Parking-speed clutch work.** Slipping the clutch at 0.5–2.7% throttle pulled the engine down to 847, 691, 608 and 351 rpm at the end of that drive. Manifold pressure rose to 57–70 kPa, so it is clutch load with almost no throttle; the valve was open at 31–35% throughout. Nothing changed for it yet.
- **A steady closed-throttle descent** at constant revs is not "decelerating", so the valve may still wind down there. Not seen yet.

### Lean on throttle opening, rich on the overrun

Found 2026-12-20 on the first drive. Nineteen lean spikes to 16.3–17.9: 13 on a throttle opening from closed or nearly closed (accel enrichment was active on only 6), 4 at a steady light throttle and 2 after the overrun fuel cut. Coasting with the throttle closed reads 11.0–11.9 at 19–22 kPa and 2,000–2,500 rpm, with the overrun fuel cut flickering on and off. Both belong to the drivability pass, after the VE table.

Seen again 2026-12-28: 17 lean spikes to 16.3–17.6 on the second drive, most on a throttle opening from closed with accel enrichment not active, or at 20–25 kPa while coasting. The coasting cells were leaned in steps 13 and 14 and now read within a few percent between fuel cuts.

2026-12-29: every throttle opening still reads lean, 15.3–16.1 on the road pull-aways and 16.4–17.6 on neutral blips, with accel enrichment at 115–154%. The overrun fuel cut worked for only about 8 s of the step 17 drive (the overrun state flickered at 19–20 kPa) and for 116 s of the step 18 drive, where it now cuts on every lift-off and returns the fuel at about 1,250–1,290 rpm in gear. After a cut the mixture reads 14.5–15.6 for a moment.

The free-rev readings below are from 2026-12-15.

Steady free-rev holds, fully warm, 2026-12-15 (wideband cross-check passed):

| Where | AFR | Target | |
|---|---|---|---|
| Idle, 950 rpm / 34 kPa | 14.5 (14.1–14.2 above 184°F) | 14.5 | Good then. 14.9–15.5 on 2026-12-20: see the section above |
| ~1,500 rpm / 32 kPa | 14.8–15.5 | 14.7 | About 3% lean |
| ~1,900 rpm / 30 kPa | 14.3–14.6 | 14.7 | Good |
| ~2,500 rpm / 28 kPa | 14.5 | 14.7 | Good |
| ~3,000 rpm / 26 kPa | 13.6–14.0 | 14.7 | About 6% rich |
| 700–1200 rpm × 45–50 kPa | | | Raised early on 2026-12-13 against a lean reading that was probably one row lower. Likely too rich; needs data from driving |

No fuel change was made. These free-rev cells are barely used on the road, so they are left for the driving logs. The big lean readings from 2026-12-13 (15.5 at 1,350 rpm, 16.5 at 2,900 rpm) were taken with retarded timing, which raised MAP for the same revs.

### Neutral blips undershoot (step 18 side effect)

Found 2026-12-29. On step 18, three blips to about 3,100 rpm fell through to 676, 763 and 817 rpm before recovering to target in about 1.5 s; on step 17 they landed at 950–1,000. On the way down the engine now counts as on the overrun: fuel is cut from 0.5 s after the throttle closes until 1,700 rpm, and the idle advance (up to 30° at low manifold pressure) does not apply, so it arrives at idle speed still falling at 700–1,250 rpm per second. No stall. **Step 19 is written for it, not loaded:** fuel-cut delay 0.5 → 1.0 s, so a free-rev fall is over before the cut starts. If blips still undershoot with fuel on, the spark on the way down is the other half.

### Boost on part throttle, with untested boost rows

Found 2026-12-28 (`2026-12-28_15.44.47.mlg`). On a drive aimed at 75–95 kPa the engine spent 10.8 s above 100 kPa in eight excursions, peaking at 101–122 kPa (up to about 3 psi) between 2,470 and 3,455 rpm. One was a full-throttle stab at 2,500 rpm; the rest were at 19–57% throttle. At 2,500–3,000 rpm the turbo reaches 100–114 kPa on only 18–30% throttle.

- The 115 kPa overboost guard cut fuel three times (0.3–0.6 s each) and worked. Peaks above 115 kPa are overshoot past the cut.
- In boost before the cuts: AFR 12.5–13.4 against a 12.5–12.8 target, spark 17.4–23.6°, intake 111–117°F, injector duty at most 33%.
- Nothing in the log looks wrong. The log cannot show knock, there is no knock sensor, the fuel is 91 octane, and those spark and fuel rows are base-map values that had never run.

Until the first-boost tune is in: stay under 100 kPa by the MAP gauge, lift at 95, no full throttle. The guard stays at 115 kPa.

### ECU voltage lower than after the fuse fix

Found 2026-12-28. The ECU read 13.0–13.5 V on every drive, mean 13.0–13.2, with the fan off as well as on. It read 13.7 V at idle on 2026-12-18 right after the fuses were replaced, and 13.3 V with the fan off on 2026-12-20. Not explained: the fan, lights or blower, a hot alternator, or the feed contact getting worse again. Check battery against diagnostic box +B with a meter at idle, with TunerStudio connected (target: under 0.3 V apart). The MAIN fuse bolts and the INJ socket were already on the list to look at.

**Measured 2026-12-29: about 0.8 V between battery and +B.** The feed fault is back; see the first section on this page.

### A hot intake leans the idle and the low-flow cells

Found 2026-12-28; first seen at idle on 2026-12-20. Over the afternoon the intake sensor climbed from 78°F to 125°F and the idle went from about 1% rich to 1.5% lean, while closed-throttle running at 1,150–1,650 rpm went from within 2–4% to 6–10% lean. At low air flow the sensor heat-soaks and reads hotter than the air actually reaching the cylinders, so the ECU's air-density correction takes out too much fuel. Not corrected in the VE table on purpose. Look at the intake-temperature correction against air flow with the warm-up work.

**The other side of it, 2026-12-29:** on a cool evening the same table reads rich. Intake 76–92°F: idle 6% rich, cruise 1.5–6% rich. An hour later at 90–101°F: idle 1–3% rich, cruise 0–5% rich. On 2026-12-28 at 112–124°F it averaged 1% lean. The fuel commanded per kPa at idle is the same on both days. So the mixture moves by several percent more than the real air density does as the intake sensor reading changes, across the whole map and not only at low flow. Read as the intake-temperature correction; fuel pressure and the wideband are not ruled out. No VE change, since leaning the table on a cool day would leave it lean when hot.

### Idle hang around 140°F (minor)

Found 2026-12-28. After a blip at 140°F coolant the engine takes 4.4 s to drop under 1,100 rpm (idle valve 37.2%), against 1.9 s at 153°F. The closed-loop initial-value table is interpolated there between the old cold rows and the warm rows changed in step 11. Trim the 100°F row when a cold-start log exists.

**Cold-start log, 2026-12-29:** after a blip the valve lands at 46.3% at 100°F, 40.8% at 121°F and 36.8% at 141°F, and the idle takes about 5.1, 5.6 and 5.5 s to come back within 150 rpm of target (3.7 s hot, after three quick blips). No undershoot. The engine needed 22% or less at those temperatures that day. The cold rows are to be lowered together with the idle screw change below, since that moves every row.

### Idle air with the valve shut (idle screw)

Found 2026-12-29. Two things point the same way:

- **After a cold start the idle runs fast with the valve on its 10.2% floor:** 1,069 rpm against 1,050 at 90–100°F, 1,037 against 984 at 120–130°F, 1,092 against 950 at 160–170°F, 1,032 against 950 at 170–180°F (`2026-12-29_17.30.58.mlg`, started at 61°F). On 2026-12-20 and 2026-12-28, in logs that began at 111–115°F, the same bands were on target with the valve at 17–31%. Air flow with the valve shut was about 14% higher than on 2026-12-28 at the same coolant temperature. The extra air fades as the engine heat-soaks. Where it comes from is not known.
- **Fully warm with no electrical load the idle sits 15–45 rpm over target with the valve shut.** At the end of `2026-12-29_18.11.54.mlg` the headlights were switched off: manifold pressure fell from 33.2 to 31.0 kPa, and the valve wound from 30% to the floor over a minute while the revs stayed at 965–995. With headlights and fan on it needs 32–33%.

The traces after blips show the revs following the valve down to about 22% duty and not at all between 22% and 10%. So the valve's working range starts at roughly 22–25%, and the 27–33% the idle screw was set for on 2026-12-15 is right at the bottom of it.

**To do:** fully warm, headlights and fan off, turn the idle air screw in until the valve sits at about 35–40% at 950 rpm. Then rewrite the landing (initial-value) table: warm rows up by the same amount, cold rows down from the base-map values.

### Afterstart fuel (minor)

After a hot start the mixture reads 15–16 for about 10 s before settling near 14.6. Harmless. Look at afterstart enrichment at the hot end when doing the warm-up work.

### Cooling at a long idle

The fan switches on at 190°F and off at 185°F. At a long stationary idle coolant climbed to 202°F on 2026-12-13 and peaked at about 201°F on 2026-12-15 before coming back down with the fan running. On the first drive (2026-12-20) it ran 192–203°F with the fan on throughout. On 2026-12-28, over five drives with stops in between, 189–206°F.

## To verify

- [ ] Where the voltage drop in the switched engine feed is. The MAIN and INJ fuses were replaced 2026-12-18 (0.2–0.3 V left); **about 0.8 V again on 2026-12-29.** Not the main relay (swapped, no change), not the MAIN fuse (0 V across it). Next: the INJ fuse and socket, the relay socket, the wires either side. Test 6, the ignition switch plug, is still worth doing as a side check
- [x] Oil and filter change before driving: slight fuel smell in the oil (2026-12-18). Done 2026-12-20
- [x] Pinned dead-time sweep repeated on fresh oil (13.0, 10.5 and 15.5 steps), 2026-12-20. Almost no change; see the section above
- [x] Step 11 loaded and the idle checked after a rev, 2026-12-20
- [x] Step 11 burned: it is part of step 12, which was burned 2026-12-20 (the ECU restarted on the first drive and still held it)
- [x] Step 12 (idle fuel) loaded, burned and checked 2026-12-20: idle at 14.2, steadier mixture, rpm hunt only a little smaller
- [x] Step 13 (first VE correction) active: the second drive log (2026-12-28) matches its table
- [x] Steps 14 and 16 burned: the ECU restarted before the third drive and before the drive home and still ran them (2026-12-28)
- [x] Step 17 (Close Delay 0) burned: the ECU booted with it for the cold-start log on 2026-12-29
- [x] Pull-aways, stops and the overrun fuel cut on step 17, 2026-12-29: the dips stayed and the fuel cut almost stopped. Step 18 fixed both on the road
- [ ] Step 18 (overrun threshold 30 kPa) burned? Loaded and driven 2026-12-29; TunerStudio did not rewrite its saved tune. A difference reported at the next connect means it was not
- [ ] Step 19 (fuel-cut delay 1.0 s): neutral blips landing at about 900 rpm or above, stops and pull-aways unchanged
- [x] ECU voltage against the battery with a meter, 2026-12-29: battery 14.4 V, +B 13.6 V, ECU 13.3 V. The feed fault is back (first section)
- [x] Purge-hose pinch test: dropped 2026-12-29. The canister line is disconnected and the nipples capped, so there is no purge flow to pinch
- [x] Step 11 on a cold start, 2026-12-29: 5–6 s to settle after a blip at 100, 121 and 141°F. The cold rows are too high
- [ ] Idle screw turned in so the no-load warm idle needs about 35–40% valve, then a new landing table
- [ ] Where the extra idle air after a cold start comes from (valve shut, idle up to 140 rpm fast between 95 and 180°F)
- [ ] Under-hood fuse positions 5 (ABS), 7 (AIR BAG, looks empty) and 10 (RETRACTOR, looks like a 20 A in a 30 A position): confirm on the car what is fitted and what belongs there
- [x] Step 10 burned 2026-12-18 (overboost fuel cut only, AFR-safety spark-kill time 0 s)
- [ ] Timing rechecked at ~3,000 rpm with Trigger Angle -19
- [ ] Are the 700–1200 rpm × 45–50 kPa VE cells too rich?
- [ ] Injector dead times. **Swept twice on 2026-12-18 and again on fresh oil on 2026-12-20; the result is not a usable dead time (section above). Next look: the driving logs.** Background: no reliable published curve for the purple-top injectors was found (2026-12-17; forum values run from 0.6 ms at 13.2 V to 1.2–1.3 ms in vendor base maps). Check on the car: note warm idle AFR before and after the voltage-drop fix. A shift of more than about 0.3 means the curve's voltage slope is off. Second check (added 2026-12-18 as one AFR-target step, widened the same day to a sweep), before the driving logs: step the idle AFR target through 15.5, 14.5, 13.5, 12.5 and 11.5, holding each for 30–40 s, and plot pulse width against MAP ÷ AFR. The points should lie on a line, and where it meets zero fuel is the dead time at that voltage. The one forum figure for these injectors, 0.6 ms at 13.2 V, is well under the tune's curve (about 1.0 ms at 13.2 V), which is why one step was not enough. Method: [How to find your injector dead time](https://www.miataturbo.net/ecus-tuning-54/how-find-your-injector-dead-time-56061/)
- [x] Regulator hose-pull check at warm idle, read on the wideband (about 10% richer with the hose off and plugged; no fuel in the hose). **Before the first drive** (added 2026-12-18). Run 2026-12-20: the mixture response passes (roughly 10% more fuel per millisecond) and the hose was dry
- [ ] Fuel pressure with a gauge at idle, vacuum line on vs off, plus a 7 psi test of the regulator (a parts-store loaner gauge kit with a 5/16" hose tee, and a bicycle pump kept under 10 psi; decided 2026-12-19). **Optional since 2026-12-29, no longer a gate before boost.** The 7 psi step is dropped. What it still tells: the real base pressure, which the injector limit assumes is about 43.5 psi, and a leak-down reading for the dead-time question. It was a gate before any boost (moved 2026-12-18 from before the driving logs; see [tuning-roadmap.md](tuning-roadmap.md))
- [ ] Knock sensing. None is fitted (decided 2026-12-17); reopened 2026-12-18, to be revisited later. Suggested in the meantime, not decided: a one-time listen with det cans on the first boost pulls, or pulling the plugs afterwards
- [ ] Fuel pressure regulator type: is it boost-referenced 1:1? The hose-pull check (2026-12-20) shows it follows manifold vacuum. That it follows boost the same way is reasoning, not a measurement; the staged boost logs will show it (fuel going leaner as boost rises, and injector duty climbing early, would mean it does not)
- [ ] Return line size (measure before buying fittings)
- [ ] How high coolant gets at a long idle and on the road
- [ ] Actual wastegate spring pressure (from the first boosted datalog). The unplanned boost on 2026-12-28 does not answer it: the 115 kPa cut stopped every excursion
- [ ] Static compression ratio and exact ring gaps (the machine shop may have the figures)
- [ ] Which timing belt is fitted: the Gates TCK179 kit belt (Feb 2025) or the Gates T179RB (April 2026)?
- [ ] Some parts were listed by the vendor for a 1.6 car (valve cover gasket and seals, clutch master and slave). Confirm they went on this car
- [ ] VICS butterflies: resting position; delete or secure before boost
- [ ] Bore oversize: the build sheet says +1 mm (1,884 cc); the tune's engine size is 1,860 cc, which matches +0.5 mm. The machine shop invoice gives no figure

## Resolved

- [x] **Voltage drop in the switched engine feed (2026-12-15 → 2026-12-18)** → a cracked 80 A MAIN fuse and a corroded INJ 30 A fuse. Both replaced; the drop is now 0.2–0.3 V at idle and the ECU reads 13.7 V. Details in the section under Open faults.
- [x] **Rev limit in the record (2026-12-17)** → the tune's warm limit is 7,200 rpm, or 7,000 above 90% throttle. The record said 6,000, which is the 120–140°F entry of the coolant curve. It comes down to 5,500 for the boost phase.
- [x] **Fuel octane (2026-12-17)** → 91, California pump premium. The record said 93 until then.
- [x] **Catalytic converter (2026-12-17)** → fitted.
- [x] **Hot-restart stall (2026-12-13 → 2026-12-15)** → Cranking RPM was set to 700 (already so in the Oct 17 backup). On a hot start the engine fires to about 735–750 rpm, then dips to about 700 for a moment; below the Cranking RPM setting the ECU treats the engine as cranking, so it switched back to cranking mode on a running engine (timing 14° → 10°, dwell about 6 → 11 ms, pulse width about 10 → 18 ms) and it died. A throttle start worked because RPM went straight past 700. Cranking RPM 700 → 400 (the starter turns the engine at 200–240 rpm); three no-throttle hot starts at 181–186°F since, all clean. Low timing during the 2026-12-13 timing check was not the cause.
- [x] **"Alternator not charging" (2026-12-13 → 2026-12-15)** → it charges: 14.2 V across the battery terminals at idle, and the charge light goes out once the car idles. The low voltage seen at the ECU came from the drop in the switched feed (fixed 2026-12-18).
- [x] **Idle valve pinned closed with idle above target** → idle air screw turned in (2026-12-15). Warm idle holds 940–955 rpm at 27–33% idle valve duty.
- [x] **Wideband cross-check off idle** → the AEM gauge matches TunerStudio at a steady ~1,900 rpm hold (2026-12-15).
- [x] **Fan-on temperature** → 190°F on, 185°F off.
- [x] **No RPM while cranking, empty tooth logger (2026-11-13)** → weak battery sagging under cranking. Fixed by fully charging it.
- [x] **Synced but wouldn't start** → ignition timing. The engine was firing about 26° retarded (about 16° ATDC at a commanded 10° BTDC) because of the 1.6 CAS clocking on the NB head. Trigger Angle 10 → -15 got it started; -19 is the final value.
- [x] **Idle hunt (~820–1,350 rpm every ~2 s)** → the idle RPM timing correction curve was backwards. Mirrored.
- [x] Ignition timing verified with a timing light; CAS paint-marked
- [x] TunerStudio AFR matches the AEM gauge at idle
- [x] IAT reads ambient
- [x] Fuel algorithm is Speed Density; trigger and spark settings match NA CAS / wasted spark
