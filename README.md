# ESP32-CAM IoT Surveillance Car — Modified Version

This repository contains a modified project version based on the open-source
`CameraCarWithPanTiltControl` project by Ujwal Nandwar.

## Features in this modified version

- ESP32-CAM live JPEG streaming to a browser over WebSocket
- Wi-Fi access-point mode and browser dashboard
- Forward, backward, left, right and stop controls
- Motor speed and onboard light brightness sliders
- Pan and tilt servo positioning
- Responsive pointer controls for touchscreens and mouse
- Repeated drive commands while a direction button is held
- Stop command on pointer release and browser focus loss
- Firmware timeout that stops motion if drive updates stop arriving
- WebSocket connection checks and camera object-URL cleanup
- PWM helper functions for Arduino-ESP32 core 2.x and 3.x
- Serial startup diagnostics

## Source and attribution

Based on:

- Project: CameraCarWithPanTiltControl
- Original author: Ujwal Nandwar
- Original repository: https://github.com/un0038998/CameraCarWithPanTiltControl
- License: MIT

This version has been modified for this project. The original copyright and
MIT license notice must be retained. The modifications are documented in the
source header. Do not represent the upstream code as wholly original work.

## Files

- `esp32_surveillance_car_modified.ino` — modified firmware
- `LICENSE` — MIT license notice and attribution

## Required libraries

- ESP32 Arduino core
- ESP32 Camera driver (included with supported ESP32 board packages)
- ESPAsyncWebServer
- AsyncTCP
- ESP32Servo

Install compatible versions of the asynchronous web server libraries for
your installed ESP32 Arduino core.

## Important hardware warning

The supplied source's pin map has been retained, not independently verified.
Before powering the rover, check every GPIO against your exact ESP32-CAM board,
camera pin mapping, motor driver, servo wiring and boot-strapping requirements.
In particular, the source assigns GPIO 1 and GPIO 3 to motor direction signals,
and GPIO 14/15 to servos; these pins can have board-specific serial, boot or
microSD implications. The motor-enable definitions also share GPIO 2. Confirm
that this matches your actual wiring. Never connect motors directly to ESP32
GPIO pins; use a suitable motor driver and appropriate motor power supply.

The code's default Wi-Fi AP credentials are placeholders from the supplied
source. Change them before deployment and do not publish private credentials.

## Build and test

1. Open the `.ino` file in Arduino IDE.
2. Select the exact ESP32-CAM board variant used by your hardware.
3. Install the required libraries.
4. Verify the pin map against your wiring before upload.
5. Upload using the correct programming method for your ESP32-CAM board.
6. Connect a phone/computer to the configured Wi-Fi access point.
7. Open the access-point IP shown in Serial Monitor.
8. Test wheels with the rover safely lifted so the wheels cannot propel it.

## Notes

This file has not been verified on the user's physical hardware. Test the
camera, motor driver, servo power supply and GPIO assignments individually
before running the vehicle on the ground.
