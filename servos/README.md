# Servos and Laptop Script

ESP32 MicroPython firmware and the laptop-side script for the hip-pack winch servos. Full system setup, controller mapping and data recording are in [../SETUP.md](../SETUP.md). This page covers the servo hardware and what each file is for.

## Hardware

- 3x Feetech STS3215 serial bus servos (30 kg·cm), IDs 1, 2, 3, one per finger winch, via a URT-2 adapter.
- 1x micro servo (PWM) for the thumb swivel, on GPIO19.
- ESP32 (Cytron Robo ESP32) running MicroPython.

## Wiring

- **Servo power:** 12 V supply into the URT-2 power terminals (not USB, not the ESP32). Budget about 2 A per STS3215 under load. A 12 V, 5–6 A supply is comfortable for three. Servos daisy-chain off the TTL-BUS connector.
- **ESP32 to URT-2 UART header:**
  - G → GND
  - ESP32 TX (GPIO17) → URT TX
  - ESP32 RX (GPIO16) → URT RX
  - Feetech quirk: MCU TX goes to adapter TX and RX to RX (not crossed). If the servos don't respond, swap the two wires (safe).
- Set the URT-2 signal level to **3.3 V**. The ESP32 is not 5 V tolerant.
- **Unplug the URT-2 USB cable** while the ESP32 drives it, so the onboard USB chip doesn't fight the bus.
- **Micro servo:** signal → GPIO19, powered from a separate 5 V supply whose ground is tied to the ESP32 ground. It is not on the bus.

## Files

| File | Purpose |
|---|---|
| `sts.py` | Bus driver: ping, move, sync move, read position/load/temp, change ID. Goes on the ESP32. |
| `set_id.py` | Assign unique IDs. Connect one servo at a time, set `OLD_ID` / `NEW_ID`, run from Thonny. Also scans the bus. |
| `spool_adjust.py` | Spool or unspool each servo by hand-typed command to remove tendon slack. |
| `set_zero.py` | Saves each servo's open position to `zero.json` on the ESP32. |
| `main.py` | Teleop firmware: controller → MQTT → servos, publishes servo state. See the note below. |
| `laptop_script.py` | Runs on the laptop. Reads the PICO controller, forwards it over MQTT, records episodes (video, depth, controls, servo state, latency). |
| `servo_test_main.py`, `TEST_analog.py` | Bench demos: a motion-pattern test and an older analog-input version of `main.py`. |

**Note on `main.py`:** [../SETUP.md](../SETUP.md) calls the firmware `gripper_main.py`. Save `main.py` from this folder onto the board under that name, and keep the board's own `main.py` empty during development (`import gripper_main` for untethered use).

## Bring-up order

1. Give every servo a unique ID with `set_id.py` (new STS3215s all ship as ID 1 at 1,000,000 baud).
2. Tension the tendons with `spool_adjust.py`, then run `set_zero.py` with the fingers open.
3. Run the firmware and the laptop script as described in [../SETUP.md](../SETUP.md).

`LIMIT_DEG` must match between `main.py` and `set_zero.py`. See the travel-limit table in SETUP.md section 4.

## Troubleshooting ("NOT FOUND")

1. Is the 12 V supply on and connected to the URT-2?
2. Are TX and RX swapped?
3. Does each servo have its unique ID?
4. Is the URT-2 USB cable unplugged?

If the ID scan finds nothing even after swapping TX/RX, raise `timeout_ms` to 50 in `STSBus(...)`.
