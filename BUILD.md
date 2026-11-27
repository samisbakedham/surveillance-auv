# Rev B Build Instructions

How to build the Rev B Autonomous Surveillance AUV: a 6" aluminum pressure hull, a flooded tail with pressure-rated fin servos, ARK NDAA avionics, split power rails and a side-scan sonar payload. Part numbers, prices and the reasoning behind each choice are in [`auv-redesign.html`](auv-redesign.html), the design review.

These steps replace the Blueprint Rev A instructions. **Do not use** Rev A steps 1.2, 1.4, 1.5, 2.1–2.6, 3.1–3.4, 4.1, 4.2 or 4.4. They call for the 4" hull, magnetic couplings, printed electronics pods, the Matek/Pixhawk/Savox wiring or ArduSub.

## Ground rules

- **No electronics in 3D prints.** Prints are only for flooded, unloaded fairings: nose, tailcone, stator, fins and the mast fairing. Everything electronic sits inside the pressure hull or is solid-potted.
- **Prints must flood or be solid.** Any sealed air pocket will crush at depth. Give every printed fairing flood and drain holes at its high and low points, or print it at 100% infill.
- **Run sonar, DVL, modem and thruster in water only.** Bench tests use a bucket or tank. The T200's bearings are water-lubricated, so a dry spin should last seconds at most.
- **Label every cable with its penetrator ID** (F1–F15 forward, A1–A15 aft) as soon as it is cut.
- **First power-up is from a current-limited bench supply** (16 V, 2 A limit), never straight from a pack.

## Tools

- 3D printer for ASA or PETG-CF (fairings only)
- Soldering station, wire strippers, crimpers for JST-GH, Micro-Fit and XT90
- Heat gun and adhesive-lined heat shrink
- Multimeter; current-limited bench supply (0–20 V, ≥5 A)
- Hex keys, a torque driver, deburring tool, needle files
- Molykote 111 (ships with the BR flanges) and lint-free wipes
- Vacuum pump with the BR vacuum plug and gauge
- Tef-Gel, nylon isolating washers
- Two-part potting epoxy or polyurethane, silicone molds, a vacuum chamber for degassing
- Antenna analyzer or VNA (to check VSWR before and after potting)
- 4S balance charger, fireproof charging bag
- Test tank or pool, plus brass trim slugs and a kitchen scale

## Software prerequisites

- Ubuntu host with the PX4 toolchain, QGroundControl and Gazebo (SITL)
- ROS 2 on the host and the Jetson (Humble or Jazzy, matched to the Jetson's JetPack/ARK-OS release)
- Micro XRCE-DDS Agent (PX4 ↔ ROS 2 bridge)
- MOOS-IvP plus a MOOS↔ROS 2 bridge
- Ground Control Cloudloop account for RockBLOCK 9704 airtime

---

## 0. Before ordering

Settle these with vendors first. Each one changes a part number or a regulator setting.

- [ ] **0.1** Confirm the locking-series tube (BR-106281-500), locking flanges (BR-102201) and the chosen 6" aluminum end cap are compatible. The 15× M10 cap BR-102205-004 is rated to 150 m and sets the vehicle depth rating.
- [ ] **0.2** Get the Blue Trail SER-201X operating voltage and stall current. Set the servo BEC voltage from the first, and check that 4× stall fits within the BEC's **continuous** rating.
- [ ] **0.3** Confirm WetLink penetrators and Bar30 sensors are rated ≥150 m.
- [ ] **0.4** Confirm the ARK PAB power module delivers ≥6 A continuous at 5 V. If it doesn't, use a 5 V / 10 A buck instead.
- [ ] **0.5** Get the Omniscan electronics module dimensions from BR's 2D drawing. Both modules must fit the mezzanine, which is about 70 mm wide.
- [ ] **0.6** Order the M16 **Extended (RS422, 10–30 V)** version, two units: one for the vehicle, one topside.
- [ ] **0.7** Collect NDAA or country-of-origin letters from every vendor except ARK.

## 1. Fabricate

- [ ] **1.1 Machined parts (6061-T6).** Make the sled plate (3 mm), two battery cradles with 1 mm neoprene pads, the Orin heat saddle with its R75 face, the Omniscan mezzanine, the tail servo frame, the DVL belly saddle and the drop-weight bracket. Anodize, or alodine the mating faces. Check the sled against the measured free bore. The axial budget has about 8 mm of slack.
- [ ] **1.2 Printed fairings (ASA or PETG-CF).** Print the nose (pockets for the camera, M16 and foam), the tailcone shell, the 5-vane stator ring, four X-tail fins (80 × 90 mm) and the foil mast fairing. Add flood holes and deburr. Check that each fin bore fits the Blue Trail Ti hub.
- [ ] **1.3 Hall kill puck.** Wire an omnipolar Hall switch to a 3-core cable. Pot it in degassed epoxy in a 25 mm puck mold. Once cured, check that it switches with the tagged magnet at 5 mm.
- [ ] **1.4 Potted mast.** Measure VSWR on the GNSS, Iridium and Wi-Fi antennas with their LMR-195 leads. Cast all three in polyurethane inside the mast fairing, then measure again. If the potting has detuned any antenna past about 2:1, re-trim or swap that antenna before going on.
- [ ] **1.5 Drop weight.** Make a ≈400 g weight that hangs from a burn-wire loop. Put a galvanic timed release in series, sized to the longest mission plus margin. Bench-fire the burn-wire with a spare link and time it.
- [ ] **1.6 End caps.** Deburr the holes. Fit WetLinks per the penetrator schedule (F1–F9, A1–A10), torqued to BR's spec. Fit Bar30 #1 and #2 in A6 and A7 and the vent plug in A10. Blank every unused hole.

## 2. Wire (on the bench, outside the hull)

- [ ] **2.1 Power deck.** Wire each pack through its own 40 A fuse to a common bus, then through the INA228 shunt to the main MOSFET switch. Take the safety-rail tap (1 A fuse, low-quiescent LDO) **upstream** of the main switch.
- [ ] **2.2 Kill switch.** Wire the Hall puck (F6) to the main switch's enable input. Logic is magnet on = OFF. Wire the watchdog's kill line in parallel.
- [ ] **2.3 Rails.** From switched VBAT, wire the 5 V logic supply (≥6 A), the servo BEC (set to the servo voltage from step 0.2 using Castle Link), the 12 V / 3 A sensor buck, and the 3 A-fused direct feed to the DVL. Keep servo power and compute power on separate regulators and separate return wires, tied at one star ground.
- [ ] **2.4 Propulsion.** Run ARK 4IN1 channel 1 to the T200 through A1, and connect DShot from the ARKV6X.
- [ ] **2.5 Servos.** Run BEC power and four PWM outputs from the ARKV6X to A2–A5. Only signal ground goes to the autopilot.
- [ ] **2.6 Autopilot sensors.** VN-100 to a UART, Bar30 #1 to I²C, GNSS to a UART, INA228 to I²C, leak probes to a GPIO.
- [ ] **2.7 Ethernet.** Connect the GbE switch to the Jetson, the DVL (F4), both Omniscan modules and the service pigtail (F9). The switch, Omniscan and M16 run off the 12 V rail.
- [ ] **2.8 Jetson peripherals.** exploreHD (F1) over USB, M16 (F5) over an RS422-USB adapter, RockBLOCK 9704 over UART, Wi-Fi coax (F8). Run the GNSS and Iridium coax from A8 and A9.
- [ ] **2.9 Safety logic.** Power the watchdog MCU from the safety rail. Wire its inputs: Bar30 #2, the leak probes, and the ARKV6X heartbeat GPIO. Wire its outputs: the burn-wire MOSFET (F7) and the kill line.
- [ ] **2.10 Checks.** Before connecting any loads, run continuity and short checks on every rail. With no pack attached, check that each rail is isolated from the others.

## 3. Bring-up (bench supply first, then a pack)

- [ ] **3.1 Power sequence.** With the magnet on, the safety rail should be live and everything else dead. Remove the magnet and each rail should come up. Measure each rail under load. Put the magnet back and everything except the safety rail should drop.
- [ ] **3.2 PX4.** Flash current stable PX4 to the ARKV6X. Build the custom UUV airframe: 1 motor and 4 control surfaces in X-tail allocation. Enable the VectorNav driver (check it supports the VN-100 on your PX4 release), Bar30, GNSS and INA228. Check each sensor in QGroundControl.
- [ ] **3.3 Jetson.** Flash ARK-OS/JetPack. Install ROS 2 and the XRCE-DDS agent, and confirm PX4 topics reach the Jetson. Set the Orin to its 7 W mode for all bench work, since the hull can't shed heat in air.
- [ ] **3.4 Payload (sensors in a water bucket).** Bring up the DVL web UI over Ethernet. Get pings from both Omniscan channels. Check the exploreHD H.264 stream and that the ROS 2 loggers write to the SSD.
- [ ] **3.5 Comms.** Exchange 2-byte packets between the M16 pair in a tank. Send and receive a RockBLOCK message under open sky. Connect to the vehicle over Wi-Fi from the topside laptop.
- [ ] **3.6 Actuators.** Check each fin's direction, travel limits and X-tail mixing, including roll. Spin the thruster only in water, and check its direction and the reverse response.
- [ ] **3.7 Failsafe tests** (dummy burn link, weight removed):
  - Wet a leak probe: the watchdog should fire.
  - Stop the PX4 heartbeat for 30 s: it should fire.
  - Spoof Bar30 #2 past 120 m: it should fire.
  - Drop the bench supply to 13.2 V: it should fire.
  - Send the acoustic abort code: it should fire.
- [ ] **3.8 Simulation.** In Gazebo SITL, run MOOS-IvP through waypoint, constant-depth and lawnmower missions into PX4 offboard. Tune the depth and heading loops here before getting wet. Budget 2–4 weeks for this step.

## 4. Assemble and seal

- [ ] **4.1 Sled.** Mount the Jetson PAB stack, VN-100, GbE switch, ESC, RockBLOCK, GNSS and watchdog on the upper deck. Mount the Omniscan modules on the mezzanine and the power deck aft. Seat the packs in their padded cradles. Fit the gap pad and heat saddle against the Orin.
- [ ] **4.2 Cable dressing.** Coil cables in the 45 mm zones at each end, with bend radius at least 5× cable OD. Place the leak probes at the lowest point of each zone.
- [ ] **4.3 Seal.** Clean and inspect every O-ring. Apply a thin film of Molykote 111. Slide in the sled, fit the caps and install the locking cords.
- [ ] **4.4 Vacuum test.** Pull vacuum through the A10 vent to BR's recommended level and hold for 15 minutes. Any loss means you open the hull and find the leak before going further.
- [ ] **4.5 External assembly.** Put Tef-Gel on every stainless-into-aluminum thread. Fit the tail servo frame (nylon isolators), servos, Ti hubs, fins, stator, T200 and tailcone, then the zinc anode. Fit the DVL saddle, the Omniscan transducers port and starboard (**without** the M14 adapter, which derates them to 50 m), and the nose with camera, M16 and foam. Fit the mast, the Hall puck and the drop weight.

## 5. Wet testing

- [ ] **5.1 Trim.** In a tank, trim to +0.1 to +0.2 kg buoyant with the drop weight fitted, level in pitch and roll. Adjust with foam and brass. Record the final trim sheet.
- [ ] **5.2 Soak.** Hold at 1–2 m for 30 minutes, then open and inspect for moisture.
- [ ] **5.3 Surface runs.** Log watts against DVL speed at 1, 2 and 3 kn, and replace the endurance model with the measured numbers. Check that roll stays near zero at 3 kn. If it doesn't, adjust the stator pitch.
- [ ] **5.4 Live drop-weight test** in shallow water: fire the burn-wire for real and confirm the vehicle ascends.
- [ ] **5.5 Depth steps.** Run autonomous missions at 5, 20, 50 and 100 m. Do a vacuum test and inspect the O-rings between steps. Never exceed 100 m operating depth (150 m rated).
