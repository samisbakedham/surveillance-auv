# Autonomous Surveillance AUV, Rev B

A torpedo-style AUV for underwater surveillance surveys: side-scan sonar plus a low-light camera, rated to 150 m and operated to 100 m, with about 4.6 h endurance at 3 kn.

| | |
|---|---|
| Hull | Blue Robotics 6" locking aluminum tube, 500 mm, 150 mm ID, aluminum end caps |
| Propulsion | 1× T200 with a stator ring, X-tail with 4× Blue Trail pressure-rated servos in a flooded tail |
| Avionics | ARK Jetson PAB carrier: Jetson Orin Nano 8GB + ARKV6X (PX4); VectorNav VN-100 AHRS |
| Payload | Cerulean Omniscan 450 SS side-scan, DeepWater Exploration exploreHD 3.0, Water Linked DVL A50 |
| Comms | Water Linked M16 acoustic modem (vehicle + topside), RockBLOCK 9704, Wi-Fi, all on a potted mast |
| Power | 2× BR 4S 18 Ah Li-ion (533 Wh); separate 5 V logic, 20 A servo and 12 V sensor rails |
| Safety | External Hall kill switch, leak probes, independent watchdog, burn-wire drop weight, galvanic backup release |
| Software | PX4 (inner loops) · ROS 2 · MOOS-IvP (mission autonomy) |
| BOM | ≈ $29.4k (≈ $21.1k without the DVL) |

## Files

- [`auv-redesign.html`](https://samisbakedham.github.io/surveillance-auv/auv-redesign.html): the design review ([source](auv-redesign.html)). It holds the price-checked BOM with sources, the internal layout and clearance checks, the penetrator schedule, the power budget, the roll-torque and trim estimates, and the power and data diagrams.
- [`BUILD.md`](BUILD.md): step-by-step build instructions for Rev B. They replace the Blueprint Rev A instructions.

## Status

Design stage, no hardware built yet. Prices were checked on 27 Nov 2026. Open items are listed in BUILD.md step 0.
