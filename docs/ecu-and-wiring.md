# ECU and wiring

## ECU

| Item | Detail |
|---|---|
| Unit | **MSPNP-Pro MM9495** (AMP / DIYAutoTune MS3Pro plug-and-play for the 94–95 NA8 1.8, manual trans). Plugs into the factory harness |
| Firmware | MS3 1.6.1 release (2024-11-11), signature MS3 Format 0592.13P. Upgraded 2026-10-17 |
| Bought | July 2026 |
| MAP sensor | Internal 4-bar (jumper J9 default) |
| Tuning cable | M8 serial cable + USB-to-serial adapter (FTDI, 115200 baud) |
| Software | TunerStudio MS Lite 3.3.01, project "BlueMiata". Live tune is `CurrentTune.msq`; logs go in `DataLogs` |
| Jumpers | J4 VTPS (90–93 only), J5 tach out (95.5+), J6 fan (90–93 only), J9 MAP int/ext, J13 5V on DB9 pin 9 |

Docs:

- [AMP MM9495 install guide](https://ampenginemanagement.com/blogs/mspnp-pro-documentation/pro-mm9495-installation)
- [DIYAutoTune product page](https://www.diyautotune.com/product/mspnppro-mm9495/)
- [MS3Pro manual, firmware 1.6.1](https://cdn.shopify.com/s/files/1/0960/0014/7754/files/MS3Pro_User_Manual_Firmware_1.6.1_MSPNP.pdf) (pinouts defer to the install guide)

## Rear option connector (26-pin)

From the AMP MM9495 install page.

| Pin | Function | Default | Notes |
|---|---|---|---|
| A | Sensor Ground | | **AEM brown wired here.** Shared ground for sensors |
| B | Knock Sensor | | Not used. No knock sensor is fitted; to be revisited later (2026-12-18) |
| C | Analog Input 2 | | Planned: oil pressure signal |
| D | Analog Input 1 | MAF | Planned: second coolant temp signal |
| E | IAT | | |
| F | External MAP Sensor | | |
| G | CANL | | |
| H | +5VRef | | Planned: oil pressure sensor 5 V |
| I | CANH | | |
| J | +12V Ignition | | Max 0.5 A |
| K | Digital Freq. In 3 | | |
| L | Digital Freq. In 2 | VSS | |
| M | Digital In 1 | | Flex |
| N | Digital In 2 | Clutch Signal | |
| O | Digital In 12V (DI4) | | |
| P | High Current 1 | | VVT |
| Q | High Current 3 | Nitrous | |
| R | High Current 2 | Boost Control | Planned: boost solenoid |
| S | Ignition D Logic Level | | |
| T | Injector H | | High Z or GPIO only |
| U | Ignition C Logic Level | | |
| V | Injector G | | High Z or GPIO only |
| W | Ignition B Logic Level | | |
| X | Injector F | | High Z or GPIO only |
| Y | Ignition A Logic Level | | |
| Z | Injector E | | High Z or GPIO only |

Notes:

- **There is no dedicated O2 input on this connector.** The wideband signal goes to the factory O2 signal wire.
- The physical connector (wire side) is mirrored relative to AMP's diagram. Confirm pin A by continuity (~0 Ω) to MAF harness plug pin 4 (sensor ground).
- Terminals insert from the wire side, locking tab toward the cavity notch, until they click. Tug-test each one.
- **Sensor grounds:** pin A is shared by several sensors. Splice them together near the connector into one wire into pin A. Sensor grounds go to sensor ground, never chassis.
- Factory ECU pin labels from Flyin' Miata docs ("2N", "2C") are Mazda terminal names and may not match labels on the MSPNP-Pro connectors. Identify wires by color and continuity.

## Wideband: AEM 30-0300 power/IO harness (35-3430)

Wired to the ECU 2026-11-13.

| Wire | Function | Connected to |
|---|---|---|
| Red | Switched 12 V (5 A fuse) | Key-on 12 V |
| Black | Power ground | Chassis ground |
| White | 0–5 V analog output + | Old FM piggyback orange wire → factory **Red/Blue** O2 signal (ECU 2N) |
| Brown | 0–5 V analog output − | Options connector **pin A** (sensor ground) |
| Green/Black | AEMnet− / CANL | Unused, taped off |
| White/Black | AEMnet+ / CANH | Unused, taped off |
| Blue | RS-232 serial out | Unused, taped off |

Calibration in the tune: linear, **0 V = 7.31 AFR, 5 V = 19.19 AFR** (AEM's 7.3125 + 2.375 × V). Matches the gauge at idle within ~0.05 AFR and at a steady ~1,900 rpm hold (confirmed 2026-12-15).

The Flyin' Miata piggyback has been removed. Its orange wire was already spliced to the factory O2 signal wire, so it is reused for the AEM signal.

## IAT

GM open-element sensor, wired 2026-11-13 into the harness MAF plug:

| MAF plug pin | Key-on reading | Use now |
|---|---|---|
| 1 | 11 V | MAF power, unused |
| 2 | 0 | |
| 3 | 5 V | **IAT signal** |
| 4 | 0 | **IAT ground** (sensor ground) |
| 5 | 0 | |

Calibration: GM values (−40 °C 100,700 Ω / 30 °C 2,238 Ω / 99 °C 177 Ω), bias 2490 Ω.

Still to do: fit a proper adapter pigtail, Ballenger CONN-86059 (Yazaki 090II 5-way with male terminals; plugs into the harness MAF plug).

## Tune settings (confirmed in the .msq)

| Setting | Value |
|---|---|
| Fuel and ignition algorithm | Speed Density (secondary algorithms disabled) |
| Spark mode | **4G63** (the MS3 mode for the Miata NA CAS), wasted spark, noise filters off |
| Trigger Angle / Offset | **-19** (was 10 until 2026-12-13). Each point moves timing about 1°; lowering it advances. Only meant to adjust ±20°; anything beyond that should come from rotating the CAS |
| Injectors | 265 cc, required fuel 11.8 ms, 4 cylinders, fully sequential |
| Dead-time curve | 1.935 / 1.410 / 1.115 / 0.915 / 0.850 / 0.785 ms at 8 / 10 / 12 / 14 / 15 / 16 V. No reliable published curve for these injectors was found (2026-12-17); the one forum figure is 0.6 ms at 13.2 V, against about 1.0 ms on this curve. Swept at idle twice on 2026-12-18 and again on fresh oil on 2026-12-20; the fits give 0.1–0.25 ms, which is not a real dead time, so the curve is unchanged (see [open-issues.md](open-issues.md)) |
| EGO | Wide band, 1 sensor, port O2 In, **no correction** (closed loop off for VE tuning) |
| Boost control | Off |
| Overboost cut | **Fuel cut only** at **115 kPa** (about 2 psi). The 115 kPa guard for no-boost driving dates from 2026-12-15; it was 191 kPa. Fuel cut only since step 10 on 2026-12-18 (catalytic converter); it cut fuel and spark before. Raised in stages for boost: 135 kPa for part-throttle boost, then 155 and 170 kPa for the full-throttle pulls |
| Rev limit | Coolant-based curve: 4,500 rpm up to 100°F, 6,000 at 120–140°F, **7,200 at 160–215°F**, 3,000 at 220°F. Fixed hard limit 7,000, which applies instead of the curve above 90% throttle. Progressive retard + fuel cut. (Corrected 2026-12-17: this row used to say 6,000 warm.) Planned: 5,500 for the boost phase |
| Idle | PWM valve, closed loop (Kp 65 / Ki 155 / Kd 15). Targets 1,100 rpm cold → 950 rpm at 160–210°F. Closed duty 10.2%. Since step 11 (loaded 2026-12-20) the initial-value table is looked up by coolant: 26.7 / 31.0 / 34.9 / 38.8 / 42.7% for targets 800–1,600 rpm at 160°F and above, 37.6–53.7% at 100°F and below. After a blip the valve lands at 34.5% warm. **Close Delay 0 s since step 17** (burned; first run 2026-12-29); it was 3 s, which shut the valve over 3 s every time the throttle opened. Dashpot adder 3.1%, fan adder 1.6%. PID delay 1 s. Below about 22–25% duty the valve passes no useful air (2026-12-29) |
| Engine states, overrun and fuel cut | Closed-loop idle is switched by the ECU's engine state, not by road speed. Throttle counts as closed below 1.0%. **Overrun: closed throttle, above 1,200 rpm, manifold pressure below 30 kPa** (20 kPa until step 18, 2026-12-29). In overrun the idle control stays out and the valve holds its landing value; otherwise a closed throttle counts as idling and closed loop takes over after the PID delay. Overrun fuel cut on, after a 0.5 s delay (1.0 s in step 19, not loaded); fuel returns at 1,700 rpm on a fast fall (1,400 until step 18) and 1,300 rpm on a slow one |
| Idle advance | On: 14° at 35 kPa and above, up to 30° at 20 kPa |
| Idle timing assist | Closed loop, on. Curve: +5 / +4 / +3 / +2.5 / 0 / -1 / -2 / -3° over -400 … +300 rpm from target (corrected 2026-12-13) |
| Cranking timing | 10° |
| Cranking RPM | **400** (was 700 until 2026-12-15). Below this the ECU treats the engine as cranking |
| Fixed timing value | 10° (used only for timing-light checks) |
| TPS | Min 116, max 780 |
| Fan | On, PWM Out 2. On at 190°F, off at 185°F |
| AFR safety | **On.** Active above 55 kPa and 2,500 rpm. Trips when the mixture is leaner than target by 1.2 AFR (at 55 kPa) down to 0.9 (at 150 kPa) for 1.0 s. Cuts fuel, with no spark cut first: the spark-kill time is 0 s since step 10 on 2026-12-18 (catalytic converter); it was 0.5 s. Recovers below 20% throttle, 95 kPa and 3,000 rpm |
| AFR targets | 12.7–13.0 at 100 kPa, 12.4 at 125, 12.2 at 150, 12.0 at 175, 11.6 at 200. "Include AFR target" is on, so changing a target changes fuel directly |
| Spark in boost | 150 kPa row: 15.0° at 2,240 rpm, 16.0° at 2,683, 16.5° at 3,092, 17.0–17.5° from 3,488 rpm up. Only three load rows sit above 100 kPa (110, 150, 200), in the spark and VE tables alike |
| Base-map tables | The spark table, the AFR target table and the boost rows of the VE table are identical in every saved tune back to the Oct 17 backup. Never run under load |
| Knock control | Disabled. Filter 4.95 kHz (about 6.8 kHz would suit this bore). No knock sensor is fitted; to be revisited later (2026-12-18) |
| Oil pressure | Input off, shutdown off. Sensor on hand, not fitted |
| Intake-temp timing retard | 0° up to 180°F, 2° at 200°F, 4° at 220°F |
| Dwell | 2.5 ms nominal, 1.0 ms spark duration (3.0 ms in the logs at the 12.6 V the ECU sees) |
| Engine size | 1,860 cc, which matches a +0.5 mm bore. The build sheet says +1 mm (1,884 cc); see [open-issues.md](open-issues.md) |

The rows from AFR safety down were read from `2026-12-15_step9-boost-guard.msq` on 2026-12-17; the overboost and AFR-safety rows were updated for step 10 on 2026-12-18, and the idle and dead-time rows on 2026-12-20. Close Delay was added to the idle row on 2026-12-28, and the engine-state row on 2026-12-29.

A key-on, engine-off AFR reading of ~18 is expected (the sensor sees air), as long as it matches the AEM gauge.
