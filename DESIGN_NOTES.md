# Design Notes

Condensed design record for the Dex3-1 demonstration interface. Section numbers refer to the [final report](FINAL%20REPORT%20-%20Senior%20Design%20Interface%20for%20Robotic%20Gripper.pdf), which has the full analysis.

## Goal

A UMI-style wearable interface for the Unitree Dex3-1 (three fingers, four DoF, on the G1 humanoid) so MERL can collect Dex3-1 demonstrations without the robot. No existing system covers a three-fingered hand (report 2.3).

## Final Design (Prototype #2)

- **Forearm assembly:** 3D-printed Dex3-1 replica on a 10 mm aluminum T-slot frame, a handheld PICO 4 controller under the frame, and a RealSense D405 wrist camera (the same camera the G1 uses).
- **Hip pack:** three Feetech 30 kg·cm serial bus winch servos, the servo driver board, an ESP32 and a 12 V battery.
- **Tendons:** braided fishing line (SpiderWire Stealth, 50 lb) on 10 mm spools, routed through PTFE Bowden tubes to 20 mm finger pulleys. A small palm servo swivels the thumb base.
- **Controls:** two triggers close the two fingers. The thumbstick's up-down axis bends the thumb and its left-right axis swivels it.
- **Data path:** PICO controller → XRoboToolkit → laptop → MQTT → ESP32 → servos. The host logs controller input and 6-DoF pose at 60 Hz and writes one combined row per camera frame at 30 Hz. See [docs/signal_path_block_diagram.png](docs/signal_path_block_diagram.png).

## Key Decisions

| Decision | Chosen | Why |
|---|---|---|
| Motion transmission (Prototype #1) | Forearm gauntlet with finger-loop cables | No joint alignment, light, quick to build. Needed high finger effort, had no sensors, and the shell was not accurate enough. |
| Actuation (Prototype #2) | Hip-mounted motors + handheld controller (score 4.45 vs 3.10 for the others) | Removes grip effort and motor mass from the wrist. Costs reliability (more parts). |
| Tendon | Braided fishing line | 1/32 in steel rope was too stiff to wrap the 10 mm spool. Braid bends easily but stretches. |
| Motor | Feetech 30 kg·cm (2.94 N·m) | Worst-case torque is 2.03 N·m, which a 20 kg·cm servo (1.96 N·m) cannot meet. |

## Key Numbers

- Design load 35 N at the fingertip gives 122.5 N tendon tension (tip radius 70 mm, pulley radius 20 mm).
- Capstan loss (μ = 0.08) gives a worst-case motor torque of 2.03 N·m at 360° of total bend.
- Wrist torque is 1.00 N·m (limit 1.2). The motors are at the hip because three servos at the wrist would add 0.57 N·m.

## Test Results (report 2.7)

| Requirement | Target | Result |
|---|---|---|
| Trigger force | ≤ 3.5 N | < 1 N |
| Onboarding | ≤ 5 min | 1–2 min (20–30 first-time users) |
| Reliability | n/a | 2+ hours, no failures |
| Unit cost | ≤ $300 | ≈ $259 |
| Mass | 0.65 kg | 0.804 kg (controller is 0.164 kg) |
| Fingertip force | ≥ 25 N | ≈ 4–5 N (index + thumb still held a 1 kg bottle) |
| Finger position error | ≤ 6° | ≈ 21° at 2.9 N |
| Latency | ≤ 50 ms | ≈ 210–250 ms |

Not tested: data stream rate, repeatability, range of motion, IPX4 splash protection.

## Next Steps (priority order)

1. **Less tendon stretch:** try 7×19 stainless rope or a heavier low-stretch braid, and add joint-angle sensors (magnetic encoders) so the data records real finger pose.
2. **Lower latency:** send controller input to the ESP32 directly (wired or Bluetooth), skipping headset, laptop and Wi-Fi. Cut the servo-state interval from 50 ms to 33 ms or less.
3. **Reliability:** add strain relief and locking connectors, monitor battery voltage and servo temperature, and make the fingers fail safe if the wireless link drops.
4. **Serviceable, sealed hand:** replaceable finger links, a gasketed palm housing for IPX4.
5. **Force feedback and inputs:** per-trigger resistance from motor current, and support for any controller with two analog triggers and a thumbstick (also lighter).
