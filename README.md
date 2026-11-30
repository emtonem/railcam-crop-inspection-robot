# RailCam: Automated Crop Inspection Robot

A rail-guided greenhouse robot for automated crop inspection. A carriage travels along an aluminium profile rail between crop rows, stops at inspection points and scans the plants with a pan-tilt camera, so no one has to walk every row.

*Team project (3 students), Kazakh-British Technical University, Robotics & Mechatronics.*

![Full assembly in Fusion 360](images/assembly.png)

## How it works
A **Raspberry Pi 5** runs the patrol program in a loop:
1. **Drive:** the carriage moves along the rail for 10 s. The Pi generates step pulses for a **NEMA 17** stepper motor (44-tooth gear) through a **TB6600** microstep driver, accelerating smoothly from 200 to 1100 steps/s.
2. **Stop and scan:** the motor is released so the servos get full power. The **Waveshare 2-axis pan-tilt** head with an **IMX335** camera and LED light tilts from 0° to −80°, then pans from −90° to +90°.
3. **Repeat.**

The pan-tilt servos are driven by the module's ESP32-based driver board, which receives JSON commands from the Pi over UART.

![System block diagram](images/block-diagram.png)

## Hardware
| Part | Role |
|---|---|
| Raspberry Pi 5 | Main computer: patrol program, step pulses, camera commands |
| TB6600 driver (9–42 V DC) | Drives the stepper motor (PUL / DIR / ENA) |
| NEMA 17 stepper + 44-tooth gear | Moves the carriage along the rail |
| Waveshare 360° 2-axis pan-tilt module | Aims the IMX335 camera + LED light |
| 11.1 V 4200 mAh Li-Po (3S) | Power supply |
| UPS module | Battery backup for the electronics |
| 3D-printed carriage + V-groove wheels | Rides on the aluminium profile rail |

## Wiring
| Raspberry Pi 5 | Connects to |
|---|---|
| GPIO 17 | TB6600 PUL (step) |
| GPIO 27 | TB6600 DIR (direction) |
| GPIO 22 | TB6600 ENA (enable) |
| UART `/dev/ttyAMA0`, 115200 baud | Pan-tilt ESP32 driver board |

## Camera commands (JSON over UART)
- `{"T": 133, "X": pan, ...}`: set the pan angle
- `{"T": 101, "joint": 1, "rad": tilt, ...}`: move the tilt joint (angle in radians)

## Run
```bash
pip install -r requirements.txt
python3 patrol.py
```
Press `Ctrl+C` to stop. The motor is released and the GPIO pins are closed on exit.

## Mechanical design
The full assembly (rail, carriage, drive, electronics deck and camera head) was modelled in Autodesk Fusion 360.

![Carriage close-up](images/carriage.png)

## Status and next steps
The drive, stop and scan patrol cycle works. Next steps:
- [ ] Capture images at each scan position
- [ ] AI leaf-analysis model
- [ ] Monitoring display
- [ ] Environmental sensors (DHT22, soil moisture, BH1750)
