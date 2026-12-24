# PC-side servo tools (bench and legacy)

The working teleop pipeline is **PICO controller → XRoboToolkit → laptop → MQTT → ESP32 → servos**. Its code is in [../servos/](../servos/) (`laptop_script.py` and the ESP32 firmware) and its setup is in [../SETUP.md](../SETUP.md).

This folder holds Python tools that talk to the Feetech servos **directly over a USB adapter** from a PC, without the ESP32. They are useful for bench bring-up.

**Status:** `feetech_bus.py` and `bench_test.py` are bring-up tools. Register addresses in `feetech_bus.py` come from the STS3215 memory table and should be verified on first power-up.

**Legacy:** `teleop_receiver.py` receives the old Unity UDP packet (`"seq,t_ms,idx,mid,thumb,base"`, values 0..1). That Unity sender was removed, and the final system does not use this path. It is kept for reference, and its helpers (`clamp01`, `to_position`, `rate_limit`, logging, safety timeout) can be reused.

## Contents
- `feetech_bus.py`: Feetech serial protocol over a USB adapter (PC-side)
- `bench_test.py`: scan / set-id / read / sweep for bringing up servos over USB
- `teleop_receiver.py`: legacy UDP receiver (see above)
- `config.json`: servo IDs, limits, open/closed positions for the legacy tools (placeholders, calibrate before attaching tendons)
- `tests/`: offline unit tests

## Setup
```
pip install -r requirements.txt
python -m unittest discover -s tests -v
```

## Bench bring-up over USB (no tendons, one servo at a time)
1. `python bench_test.py scan`: lists responding IDs. New servos default to ID 1.
2. `python bench_test.py set-id 1 2`: give each servo a unique ID.
3. `python bench_test.py read 1`: live position/load/current/temp.
4. `python bench_test.py sweep 1 --lo 1900 --hi 2200`: small slow sweep at the low torque limit.
5. Calibrate `open_pos` / `closed_pos` per finger into `config.json`. Raise `torque_limit` gradually.

## Safety
Torque is off after 0.2 s without data and on exit, with a per-servo over-temperature cutoff, a capped slew rate and a low hardware torque limit at start. The final firmware has its own failsafe: the servos return to zero after about 0.8 s without fresh messages (see SETUP.md section 5).
