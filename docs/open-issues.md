# Open issues and things to verify

## Open faults

### Voltage drop in the switched engine feed

Found 2026-12-15. With the engine idling:

| Where | Voltage |
|---|---|
| Across the battery terminals | 14.15–14.2 V |
| +B to GND in the under-hood diagnostic box | 12.4–12.7 V |
| At the ECU (TunerStudio) | 12.5–12.6 V |

So the ECU's reading is right, and the feed it measures is about 1.7 V low. That feed is the white/red wire from the main relay; it powers the ECU, the injectors, the idle valve, the cam angle sensor and the fuel pump relay. A loss that size means a poor connection that will run hot, and it will get worse under boost when the injectors and pump draw more.

The heavy cables are probably fine: the alternator is at the front and the battery at the back still sees 14.15 V. Suspects, in order: the main relay and its connector, the INJ 30 A fuse and its contacts in the main fuse block (right rear of the engine bay), then the feed to that fuse or a ground. The main relay being at fault is a guess until it is measured. References disagree on where the relay sits (inside the engine-bay fuse and relay block, or at the left rear of the engine bay), so find it by its white/red wire.

Next test, engine idling, black probe on the diagnostic box GND, red probe on each side of the INJ fuse:

| Reading | Meaning |
|---|---|
| About 14 V on both sides | The fault is after the fuse: the main relay, its connector or the wiring after it |
| About 14 V on one side, 12.5 V on the other | The fuse or its contacts |
| About 12.5 V on both sides | The fault is before the fuse, or on a ground |

Fix before boost, and preferably before the first drive. The tune stays valid either way: the ECU measures the same feed the injectors run on, so its voltage corrections have been right and will follow when the voltage comes up.

### Fuel readings to correct

Steady free-rev holds, fully warm, 2026-12-15 (wideband cross-check passed):

| Where | AFR | Target | |
|---|---|---|---|
| Idle, 950 rpm / 34 kPa | 14.5 (14.1–14.2 above 184°F) | 14.5 | Good |
| ~1,500 rpm / 32 kPa | 14.8–15.5 | 14.7 | About 3% lean |
| ~1,900 rpm / 30 kPa | 14.3–14.6 | 14.7 | Good |
| ~2,500 rpm / 28 kPa | 14.5 | 14.7 | Good |
| ~3,000 rpm / 26 kPa | 13.6–14.0 | 14.7 | About 6% rich |
| 700–1200 rpm × 45–50 kPa | | | Raised early on 2026-12-13 against a lean reading that was probably one row lower. Likely too rich; needs data from driving |

No fuel change was made. These free-rev cells are barely used on the road, so they are left for the driving logs. The big lean readings from 2026-12-13 (15.5 at 1,350 rpm, 16.5 at 2,900 rpm) were taken with retarded timing, which raised MAP for the same revs.

### Afterstart fuel (minor)

After a hot start the mixture reads 15–16 for about 10 s before settling near 14.6. Harmless. Look at afterstart enrichment at the hot end when doing the warm-up work.

### Cooling at a long idle

The fan switches on at 190°F and off at 185°F. At a long stationary idle coolant climbed to 202°F on 2026-12-13 and peaked at about 201°F on 2026-12-15 before coming back down with the fan running. Watch it on the first drive.

## To verify

- [ ] Where the voltage drop in the switched engine feed is (INJ fuse test above)
- [ ] Timing rechecked at ~3,000 rpm with Trigger Angle -19
- [ ] Are the 700–1200 rpm × 45–50 kPa VE cells too rich?
- [ ] Injector dead times match published purple-top data
- [ ] Fuel pressure at idle, vacuum line on vs off
- [ ] Fuel pressure regulator type: is it boost-referenced 1:1?
- [ ] Return line size (measure before buying fittings)
- [ ] How high coolant gets at a long idle and on the road
- [ ] Actual wastegate spring pressure (from the first boosted datalog)
- [ ] Static compression ratio and exact ring gaps (the machine shop may have the figures)
- [ ] Which timing belt is fitted: the Gates TCK179 kit belt (Feb 2025) or the Gates T179RB (April 2026)?
- [ ] Some parts were listed by the vendor for a 1.6 car (valve cover gasket and seals, clutch master and slave). Confirm they went on this car
- [ ] VICS butterflies: resting position; delete or secure before boost

## Resolved

- [x] **Hot-restart stall (2026-12-13 → 2026-12-15)** → Cranking RPM was set to 700 (already so in the Oct 17 backup). On a hot start the engine fires to about 735–750 rpm, then dips to about 700 for a moment; below the Cranking RPM setting the ECU treats the engine as cranking, so it switched back to cranking mode on a running engine (timing 14° → 10°, dwell about 6 → 11 ms, pulse width about 10 → 18 ms) and it died. A throttle start worked because RPM went straight past 700. Cranking RPM 700 → 400 (the starter turns the engine at 200–240 rpm); three no-throttle hot starts at 181–186°F since, all clean. Low timing during the 2026-12-13 timing check was not the cause.
- [x] **"Alternator not charging" (2026-12-13 → 2026-12-15)** → it charges: 14.2 V across the battery terminals at idle, and the charge light goes out once the car idles. The low voltage seen at the ECU comes from the drop in the switched feed (open fault above).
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
