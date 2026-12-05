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

Karuppasamy Azhagar — Second-Year Electronics and Communication Engineering student.
## Circuit Diagram

![ESP32-CAM surveillance car wiring overview](circuit/esp32-iot-surveillance-car.svg)

[Open wiring diagram](circuit/esp32-iot-surveillance-car.svg)
