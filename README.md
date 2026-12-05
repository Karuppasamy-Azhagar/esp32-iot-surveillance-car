# ESP32-CAM IoT Surveillance Car

A Wi-Fi-controlled rover project based on an ESP32-CAM, with browser-based movement controls and a camera interface. This repository contains a modified version of an upstream open-source camera-car project.

## Project Overview

- **Controller / camera:** ESP32-CAM
- **Connectivity:** Wi-Fi access-point mode
- **Control interface:** Browser dashboard
- **Actuation:** Motor driver and DC motors
- **Camera movement:** Pan and tilt servos
- **Firmware:** Arduino IDE

## Features in the Modified Firmware

- Live JPEG camera streaming to a browser over WebSocket.
- Wi-Fi access-point mode and browser dashboard.
- Forward, backward, left, right and stop commands.
- Motor speed and onboard light brightness controls.
- Pan and tilt servo positioning.
- Touchscreen and mouse pointer controls.
- Stop command on pointer release and browser focus loss.
- Firmware timeout to stop motion if drive updates stop arriving.
- WebSocket connection checks and serial startup diagnostics.
- PWM helper functions for Arduino-ESP32 core 2.x and 3.x.

## Repository Files

- `esp32_surveillance_car_modified.ino` — modified rover firmware.
- `IMG_20231016_200936.jpg` and `IMG_20231019_173540.jpg` — project photographs.
- `LICENSE` — MIT license and attribution.
- `library.properties` — repository metadata.

## Required Software

- Arduino IDE
- ESP32 Arduino core
- ESP32 camera support included with compatible board packages
- ESPAsyncWebServer
- AsyncTCP
- ESP32Servo

Use library versions compatible with the installed ESP32 Arduino core.

## Build and Demonstration

1. Open `esp32_surveillance_car_modified.ino` in Arduino IDE.
2. Select the exact ESP32-CAM board variant used by the hardware.
3. Install the required libraries.
4. Review the pin definitions and verify them against the physical wiring.
5. Upload using the correct programming method for the board.
6. Connect a phone or computer to the configured Wi-Fi access point.
7. Open the access-point address printed by the firmware.
8. Test movement with the rover safely supported and wheels clear of the floor.

## Hardware and Safety Notes

The source retains a pin map that must be checked against the exact ESP32-CAM board, camera pin allocation, motor driver and servo wiring. Never connect motors directly to ESP32 GPIO pins. Use an appropriately rated motor driver and suitable power supply. Verify boot-strapping and serial-pin conflicts before powering the circuit.

Change default Wi-Fi credentials before sharing or deployment.

## Source Attribution

This modified project is based on **CameraCarWithPanTiltControl** by Ujwal Nandwar:

- Original repository: https://github.com/un0038998/CameraCarWithPanTiltControl
- License: MIT

The original copyright and MIT license notice must be retained. This repository acknowledges the upstream work and does not claim the original project as wholly original.

## Validation Status

The supplied firmware has not been represented as tested on the user's physical hardware. Verify camera operation, motor direction, servo movement and power stability before a controlled demonstration.

## Project Author

Karuppasamy Azhagar — Second-Year B.E. Electronics and Communication Engineering Student.

## Source-Code GPIO Pin Mapping

The assignments below are taken from `esp32_surveillance_car_modified.ino`. They describe the supplied firmware, not a guarantee that every combination is electrically conflict-free on every ESP32-CAM revision.

### AI-Thinker camera interface

| Camera signal | GPIO |
|---|---:|
| PWDN | 32 |
| RESET | -1 (not connected) |
| XCLK | 0 |
| SIOD / SCCB SDA | 26 |
| SIOC / SCCB SCL | 27 |
| Y9, Y8, Y7, Y6 | 35, 34, 39, 36 |
| Y5, Y4, Y3, Y2 | 21, 19, 18, 5 |
| VSYNC / HREF / PCLK | 25 / 23 / 22 |

### Rover peripherals

| Function | GPIO assignment in source |
|---|---|
| Pan servo | 14 |
| Tilt servo | 15 |
| Right motor enable (PWM) | 2 |
| Right motor IN1 / IN2 | 12 / 13 |
| Left motor enable (PWM) | 2 (shared enable pin in source) |
| Left motor IN3 / IN4 | 1 / 3 |
| On-board light output | 4 |

**Important pin review:** GPIO1 and GPIO3 are the default UART0 TX/RX pins, GPIO2 is shared by both motor-enable definitions, and GPIO4 is commonly connected to the ESP32-CAM flash LED. These source assignments can create programming, boot, or peripheral conflicts depending on the exact board and wiring. Confirm the actual schematic and motor-driver interface before connecting power; do not treat this table as an independently validated wiring design.

## Circuit Diagram

A dedicated circuit diagram image is not currently present in this repository. The GPIO table above is a firmware reference only; it is not a verified physical wiring diagram. Add the original circuit image when available.

## Real-Time Working Images

![ESP32-CAM IoT surveillance car real-time working image](REAL%20TIME%20IMAGES%20(5).jpeg)
