# Universal Manipulation Interface (UMI) for Training Dexterous Robotic Grippers

<img width="932" height="720" alt="Untitled Project_Camera_SOLIDWORKS Viewport" src="https://github.com/user-attachments/assets/bc0e58ba-8c1c-4d21-afe6-3ca010295e9e" />

> ## 🎥 Watch the Project Video
> ### **[▶ See the full demo on YouTube](https://www.youtube.com/watch?v=jvnukD1Wy6g)**
>
> [![Project video](https://img.youtube.com/vi/jvnukD1Wy6g/maxresdefault.jpg)](https://www.youtube.com/watch?v=jvnukD1Wy6g)

A wearable demonstration interface for the Unitree Dex3-1 three-fingered hand (G1 humanoid), built so MERL can collect Dex3-1 training data without the robot present. Full details are in the [final report](FINAL%20REPORT%20-%20Senior%20Design%20Interface%20for%20Robotic%20Gripper.pdf).

- 3D-printed Dex3-1 replica on an aluminum forearm frame, with a RealSense D405 wrist camera.
- Controller triggers close the fingers and the thumbstick bends and swivels the thumb.
- Three winch servos in a hip pack pull the fingers through braided-line tendons in PTFE Bowden tubes. A palm servo rotates the thumb base.

## Signal Path

PICO controller → XRoboToolkit (headset) → laptop → MQTT → ESP32 → Feetech STS3215 servos

![Signal path block diagram](docs/signal_path_block_diagram.png)

## Layout

| Folder | Contents |
|---|---|
| [servos/](servos/) | ESP32 MicroPython firmware (`main.py`, `sts.py`), servo setup scripts, `laptop_script.py` (controller forwarding and episode recording), wiring notes |
| [software/](software/) | PC-side Python for bench bring-up over USB, plus a legacy UDP receiver |
| [docs/](docs/) | Signal path block diagram |

See [SETUP.md](SETUP.md) for full setup, controller mapping and data recording and [DESIGN_NOTES.md](DESIGN_NOTES.md) for design background.

## Team

Jude Vamenta, Keizo Katayama, Victor Anavian, Yuta Kaneko

## Acknowledgments

ME 74 Senior Design Capstone, Department of Mechanical Engineering, **Tufts University**.

Sponsored by **Mitsubishi Electric Research Laboratories (MERL)**, Cambridge, MA. Thank you to Dr. Toshiaki Koike-Akino, Dr. Jing Liu, Dr. Ye Wang and Kei Suzuki.
