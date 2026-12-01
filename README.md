# Racing Drone 🛸

> Custom 5" racing quad. Built, configured, flown, and debugged from its own flight logs.
> **Status:** flies comfortably in Angle mode. ESCs reflashed to Bluejay with bidirectional DShot (RPM filter) on Nov 30. Next: one logged check flight, then PID tuning from blackbox data.

<p align="center">
  <img src="images/drone_finished.jpeg" width="60%" />
</p>

---

## ⚡ at a glance

| | |
|---|---|
| **Build start** | April 2026 |
| **Frame size** | 5" (225mm) |
| **Battery config** | 4S |
| **Firmware** | Betaflight 2026.6.2 (cloud build, GPS enabled) |
| **ESC firmware** | Bluejay 0.21.0 (48 kHz), bidirectional DShot600 |
| **Current phase** | RPM filter on → check flight → PID tuning |
| **Next milestone** | First PID tune from blackbox logs |
| **Long-term goal** | Autonomy (GPS assist → H743 + ArduPilot + ROS 2) |

---

## 🔧 Bill of Materials (BOM)

### Drone hardware
| Component | Part | Notes |
|---|---|---|
| **Frame** | FPVDrone 225mm Carbon Fiber Freestyle Frame Kit | 5" quad, includes lipo battery strap |
| **Motors** | iFlight XING-E Pro 2207 2450KV (×4) | Brushless, 4S |
| **FC + ESC Stack** | SoloGood F722 FC + 4-in-1 60A BLS8 ESC | 30.5×30.5mm, dual BEC 5V/10V. ESC layout J-H-40, shipped BLHeli_S 16.7, now Bluejay |
| **Receiver** | RadioMaster RP1 ELRS Nano (2.4GHz) | 65mm UFL T-antenna |
| **Props** | HQProp Ethix S5 Light Grey 5×4×3 (16pcs) | Tri-blade, 4S/6S compatible |
| **Connectors** | ZHOFONET XT60 (M+F, 12AWG) | 3 pairs w/ 5cm silicone wire |
| **Cable mgmt** | Skalon 8" Zip Ties (100 pack, 40lbs) | — |

### Radio / control
| Component | Part | Notes |
|---|---|---|
| **Transmitter** | Radiomaster Pocket (ELRS, Mode 2) | Hall gimbals, foldable antenna |

### Power / charging
| Component | Part | Notes |
|---|---|---|
| **Battery** | Zeee 4S 1500mAh 14.8V 120C Graphene LiPo (×2) | XT60 plug |
| **Charger** | ISDT 608PD Smart Charger | DC 240W / USB-C 100W, 1–6S LiPo |
| **LiPo safety** | Tenergy Fire-Retardant LiPo Bag (7×9") | For charging + storage |

### Tools
| Component | Part | Notes |
|---|---|---|
| **Soldering Iron** | 80W 110V LCD Digital Soldering Kit | 5 tips, stand, solder wire, paste, sponge |

### Planned
| Component | Part | Notes |
|---|---|---|
| **GPS + compass** | M10 GPS module with magnetometer | For GPS Rescue, altitude hold, position hold |
| **Autonomy FC** | H743 flight controller | Needed for ArduPilot (F722 doesn't have enough flash) |

> Estimated build cost so far: **~$550** (drone hardware + tools)

---

## 🛠️ config & setup log

*Tracking the software/firmware side of the build.*

- [x] Flash Betaflight to SoloGood F722 (2026.6.2, full chip erase)
- [x] Configure ports: Serial RX on UART1, CRSF protocol
- [x] Fix receiver wiring: RP1 TX/RX crossed to FC RX1/TX1, power moved to a 5V pad
- [x] Bind RadioMaster RP1 receiver to Pocket TX
- [x] Motor protocol DSHOT600, 4 kHz PID loop, 14 motor poles
- [x] Arming switch
- [x] First flight 🎉 (unstable, see below)
- [x] Angle mode on (full range)
- [x] Blackbox logging + first log analysis (see below)
- [x] Throttle curve + throttle limit (saved and confirmed in the log headers)
- [x] Level trim from the logs (`acc_trim`) instead of a re-calibration
- [x] Steady hover in Angle mode
- [x] Flash Bluejay on the ESC + turn on bidirectional DShot (RPM filter)
- [ ] Check flight with the RPM filter + new trims
- [ ] PID tuning from blackbox logs

---

## ✈️ first flight (Nov 2026)

It flew! It was also really hard to control:

- **It changed direction on its own.** It drifted off without any stick input.
- **It bounced,** both in the air and on landing.
- **The throttle was all or nothing.** It either shot up or dropped straight down, and there was almost no point where it just hovered.
- **It was very hard to keep in one place.**

### what was going on

| Symptom | Likely cause |
|---|---|
| Drifting / changing direction | It was flying in **Acro mode**. The full chip erase cleared every mode except ARM, and Acro never levels the quad by itself. The **accelerometer calibration was also wiped**, so even Angle mode would drift. |
| Shoots up / drops | A 5" quad on 4S hovers at only ~25–35% throttle, and the Pocket's throttle stick has no spring. A tiny stick movement makes a big change in thrust. |
| Bouncing | **Airmode** keeps the motors pushing at low throttle, which makes landings bouncy. Loose props, a shifting battery, or the default PIDs on an unfiltered setup (no RPM filter yet) can add wobble. |
| Can't hold position | Expected. Angle mode only keeps the quad level. It doesn't hold altitude or position, so the pilot still corrects drift. |

### the fix plan

**1. Flight mode + sensors** (props off)
- Modes tab: put **ANGLE** on the full 900–2100 range so it's always on while learning.
- Setup tab: **calibrate the accelerometer** on a flat surface, then tilt the quad by hand and make sure the 3D model follows.
- Center the roll and pitch trims on the Pocket. Receiver tab should read ~1500 with the sticks centered.

**2. Throttle + Airmode** (CLI, values updated after the log analysis below)
```
set thr_mid = 20
set thr_expo = 50
set throttle_limit_type = SCALE
set throttle_limit_percent = 80
feature -AIRMODE
save
```
The board must reboot after `save`, or nothing was stored.

> **Current values (Nov 30):** `thr_mid 37`, `thr_expo 70`, `throttle_limit_percent 50`, `throttle_boost 0`, `acc_trim_pitch 9`, `acc_trim_roll 15`, Airmode off. The logs below explain each change.

**3. Bounce**
- Turn **Airmode off** for now.
- Check props are tight and on the right motors, and the motor screws are snug.
- **Mount the receiver to the frame.** Right now the RP1 is taped to the battery (see photo), so it moves every time the pack is swapped and the wires get tugged.
- Strap the battery tight and centered so the center of gravity doesn't shift in flight.
- If it still shakes in the air, drop the PID master slider one notch.

**4. Stick time**
- Practice hovering in a simulator (Liftoff / Velocidrone / Uncrashed) with the Pocket as a USB joystick.
- Next real flights: Angle mode, over grass, low, hover only.

---

## 📊 blackbox log analysis (Nov 21, 2026)

The onboard 16 MB flash had recorded every flight: 28 logs. I decoded them with a small Python decoder written for this repo ([tools/](tools/)) and summarized each flight.

| Finding | Evidence from the logs |
|---|---|
| **Logs 1–19 were flown in Acro** | ANGLE mode was active 0% of the time. Three of them ended in automatic **RUNAWAY TAKEOFF** disarms. From log 20 on, ANGLE was active 100% of the time. |
| **One battery was over-discharged** | Logs 13–20 were all on one pack, which started log 20 at 12.4 V at rest and dropped to ~6 V under load (~1.5 V/cell). That pack is retired. The other pack sags normally (14.8 → 14.5 V at hover). |
| **CLI throttle changes and Airmode-off never saved** | Every log header still shows `thr_mid 50`, `thr_expo 0`, throttle limit 100%, AIRMODE on. |
| **Hover throttle is ~20%** | Steady hover at throttle stick ≈1185–1207 (out of 1000–2000), motors ≈17–21%. So `thr_mid` should be 20, not 30. |
| **Drift right and back = accelerometer offset** | In Angle mode I had to hold roll ≈8% **left** and pitch ≈3–4% **forward** the whole hover. On the ground, the FC read roll −1.6° and pitch +0.8°. So when it holds what it thinks is "level", the quad is really leaning right and back. |
| **Weight balance** | Left/right is even (<0.3% motor difference). Rear motors run ~2.4% higher than front, so it's slightly tail-heavy → move the battery forward a bit. |
| **Bounce** | Low-frequency vertical bobbing at ~1–1.5 Hz (throttle over-correction with no expo around a 20% hover point), plus Airmode spinning the motors up on the ground at takeoff and landing. |
| **Noise / vibration** | Fine. Filtered gyro RMS is under ~10 °/s in a steady hover, so filters and PIDs aren't the problem yet. |

Fix: re-enter the throttle/Airmode CLI block in the fix plan above (now with `thr_mid = 20`), then recalibrate the accelerometer on a surface checked with a level, move the battery ~5–10 mm forward, erase the flash, and log a new hover to confirm.

## 📊 log analysis, round 2 (Nov 21 evening, 6 logs)

The CLI settings were saved this time (`thr_mid 20`, `thr_expo 50`, 80% SCALE limit, Airmode off).

| Finding | Evidence |
|---|---|
| **`thr_mid` 20 was too low** | Hover is ~20.7% at the mixer, but the 80% SCALE limit sits in between, so the stick-side hover point is ~26%. I'd forgotten the scale. |
| **Drift had flipped to back-left** | The pilot was holding pitch +45 and roll +25 (of ±500) to stay in place. |
| **Batteries weren't full** | Packs started at ~14.7 V (3.67 V/cell, which is storage charge). One flight sagged 14.4 → 8.8 V in 65 s and ended in a failsafe; another armed at 11.2 V and was dragged to 6.1 V. |

Changes made: level trim through `acc_trim` instead of the Pocket's stick trims (pitch 18 → 12, roll 9, units of 0.1°), quick takeoffs to the hover point so the I-term doesn't wind up on the ground, and a softer beginner throttle: `throttle_limit_percent 50`, `thr_mid 41`, `thr_expo 70`, `throttle_boost 0`.

## 📊 log analysis, round 3 (Nov 22, 8 flights on one pack)

Now flying comfortably. The remaining complaint was bouncing with the throttle left alone.

| Finding | Evidence |
|---|---|
| **Batteries fixed** | 16.6 V at arm (full charge), `vbat_scale 110` is correct. ~3 min of airtime per pack, landing at 15.6 V at rest. |
| **Hover point** | Throttle command ~1360 (motors ~18%). Betaflight's throttle curve pivots at stick = `thr_mid`, so hover sat on the steep part of the curve → `thr_mid 37`. |
| **The bounce is pilot input, not the FC** | In the one flight with the throttle untouched (stick s.d. ≈1), the motors stayed flat and vertical acceleration s.d. was 0.04 g. In the other flights, 85–87% of vertical acceleration is explained by throttle-stick moves and tilt. Attitude follows the sticks (r ≈ 0.95, ~107 ms lag), so the PIDs are tracking fine. |
| **Trim overdone** | Attitude with centered sticks went from 1.5° right / 1.2° forward (flight 1) to ~2.7° / 2.5° (flights 2–8), and the pilot held back-left stick every flight. The average lean actually needed was ~0.9° forward. → `acc_trim_pitch 9`, `acc_trim_roll 15`. |
| **One hard hit** | ~11 g at 18 s in flight 2 after pitching 22°. Gyro noise didn't rise afterwards, so the props are probably fine, but worth checking. |
| **ALTHOLD is in the firmware** | The log header lists `alt_hold_*` / `ap_*` settings. The baro reads ~5 m off once the props spin (prop wash), so it needs foam before alt hold is usable. |

**Nov 29:** the next download was byte-identical to the Nov 22 dump. The 16 MB flash was full (99.98%) and was never erased, so nothing after Nov 22 was recorded.

---

## ⚙️ Bluejay + bidirectional DShot (Nov 30)

The ESC came with **BLHeli_S 16.7** (layout J-H-40), which can't send RPM back to the FC. Reflashed all four to **Bluejay 0.21.0, 48 kHz** with [esc-configurator.com](https://esc-configurator.com) through the FC (Betaflight closed so the COM port is free, LiPo plugged in, props off). Motor directions carried over (ESC 1 and 4 reversed).

Then in Betaflight: `dshot_bidir = ON`, `motor_poles = 14`. In the Motors tab, motor 1 at 1063 read **3357 RPM with 0.00% errors**, and all four ESCs report temperature.

**Why:** with per-motor RPM, Betaflight's **RPM filter** puts narrow notches exactly on the motor noise frequencies as they move with throttle. That gives a cleaner gyro with less filter delay, which allows higher PID gains, cooler motors and better prop-wash handling. That's why this step comes before PID tuning: the right PIDs depend on the filter delay.

**Next:** check motors 2–4 the same way, erase the flash, set `debug_mode = GYRO_SCALED`, and fly one pack (hands-off hover + gentle moves). That log checks the new trims, shows how much noise the RPM filter removes, and is the baseline for PID tuning.

---

### running the analysis
```
pip install -r tools/requirements.txt
python tools/analyze.py logs/                # every log in the folder
python tools/analyze.py logs/btfl_028.bbl    # one log
python tools/analyze.py logs/BTFL_BLACKBOX_LOG_20261122_184806_SOLOGOODF722.BBL   # full flash dump, one line per flight
```
`tools/bbdecode.py` is a standalone decoder for the Betaflight blackbox format (headers, I/P/S/E frames, all field encodings and predictors). It can also be imported to get the raw data as a numpy array. `split_sessions()` splits a full flash dump ("Save flash to file") into its individual flights.

---

## 🗺️ roadmap

PID tuning and autonomy only work on a quad that already flies cleanly, so the order matters:

1. **Steady hover** in Angle mode ✅ (Nov 22)
2. **Bluejay + bidirectional DShot** → RPM filter cleans up motor noise ✅ (Nov 30, check flight pending)
3. **Blackbox logging** → real flight data ✅ (three rounds of analysis above)
4. **PID tuning** from logs (PIDtoolbox / Blackbox Explorer). This sets how hard and fast the FC corrects errors, so a good tune means less wobble, less bounce-back, cooler motors, and a solid base for the hold modes.
5. **GPS pilot assist** on the current F722: add the M10 GPS + compass, then GPS Rescue, **altitude hold** and **position hold**. This needs ALTHOLD/POSHOLD enabled in the firmware build.
6. **Real autonomy:** the F722 only has ~512 KB of flash, which rules out ArduPilot and PX4. The plan is to swap to an **H743 FC running ArduPilot**, which adds waypoint missions, EKF3 state estimation, MAVLink and ROS 2.
   - Start early in **ArduPilot SITL + Gazebo + ROS 2** on a laptop, so the software is ready before the hardware.
   - Validate my own state estimation (robot_localization) against ArduPilot's EKF3 using flight logs.
   - Later: a companion computer (Raspberry Pi / Jetson) for offboard control.

---

## 📓 build notes

### Soldering the ESC + power leads
First time soldering on a 4-in-1 ESC. Took a few attempts to get clean joints — flux is your friend.

<p align="center">
  <img src="images/drone_back_soldering.jpeg" width="60%" />
</p>

### Receiver wiring
The original wiring had RP1 TX → FC TX, so the FC never saw the receiver. TX and RX have to **cross** (RX TX → FC RX1, RX RX → FC TX1). The receiver was also moved to a 5V pad. It only powers up with a LiPo plugged in, not over USB.

<p align="center">
  <img src="images/drone_front_esc.jpeg" width="60%" />
</p>

*(Photo shows the original receiver wiring, before the fix.)*

---

## 💡 lessons learned

- **Soldering takes practice.** First few joints looked rough. More flux, more heat, less solder than you'd think.
- **Plan your wire routing before you solder.** Cut wires too short the first time and had to redo a joint.
- **Tin everything first.** Pre-tin pads + wire ends → joints come out way cleaner.
- **Check motor wire order before final mounting.** Motor direction in Betaflight is easier to fix in software, but knowing CW/CCW up front saves headaches.
- **LiPo safety isn't optional.** Always charge in the bag. Always.
- **UART TX goes to RX.** Serial lines always cross.
- **A full chip erase wipes *everything*.** Modes, accelerometer calibration, all of it. Redo the setup checklist after flashing, not just the ports.
- **Know what mode you're flying in.** Acro on a first flight feels like the drone has a mind of its own. Learn in Angle mode first.
- **CLI changes only count after `save`.** If the board doesn't reboot, nothing was stored. Check with `get <setting>`.
- **Watch pack voltage.** Land at ~14.0 V (3.5 V/cell). Flying a pack down to ~1.5 V/cell ruins it.
- **The logs know more than you do.** "Drifts right" turned out to be a ~1.6° accelerometer offset, visible as constant left-stick correction in the blackbox.
- **Erase the blackbox flash after every download.** Once it's full it silently stops recording, and a week of flights was lost that way.
- **Know what sits between the stick and the motors.** A throttle limit in SCALE mode moves the hover point on the stick, so `thr_mid` has to be worked out after the scale.
- **Trims add up.** Stick trim plus `acc_trim` plus another flick overshot the level by ~2°. Change one thing, then fly and log.
- **"It bounces" can be the pilot.** The flight with the throttle left alone was flat; the logs separated stick input from FC behavior.
- **Fly well before tuning, tune before automating.** PIDs and autonomy can't fix a setup problem or a lack of stick time.

---

## 📫 contact

Neal Mehta — Mechanical Engineering @ Virginia Tech
[LinkedIn](https://linkedin.com/in/your-handle) · neal4146 on GitHub
