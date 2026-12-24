# Interface for Training a Robotic Gripper

<img width="932" height="720" alt="Untitled Project_Camera_SOLIDWORKS Viewport" src="https://github.com/user-attachments/assets/bc0e58ba-8c1c-4d21-afe6-3ca010295e9e" />

> ## 🎥 Watch the Project Video
> ### **[▶ See the full demo on YouTube](https://www.youtube.com/watch?v=jvnukD1Wy6g)**
>
> [![Project video](https://img.youtube.com/vi/jvnukD1Wy6g/maxresdefault.jpg)](https://www.youtube.com/watch?v=jvnukD1Wy6g)

Senior design project: a motorized tendon-drive hand interface for collecting data to train a robotic gripper (UMI / DexUMI / YUBI style). Design background is in [DESIGN_NOTES.md](DESIGN_NOTES.md).

## Signal Path

PICO controller → XRoboToolkit → PC → ESP32 → Feetech STS3215 servos

![Signal path block diagram](docs/signal_path_block_diagram.png)

- **PICO data:** XRoboToolkit provides the controller data (trigger, grip, joystick, IMU) to the PC.
- **ESP32:** Receives finger targets from the PC and drives the servos (MicroPython).

The PC-to-ESP32 link is not built yet (see the status note in [software/README.md](software/README.md)).

## Layout

| Folder | Contents |
|---|---|
| [servos/](servos/) | ESP32 MicroPython: bus driver (`sts.py`), ID setup (`set_id.py`), demo (`main.py`), wiring notes |
| [software/](software/) | PC-side Python: Feetech USB driver, bench tests, legacy teleop receiver |
| [docs/](docs/) | Block diagram of the signal path |
