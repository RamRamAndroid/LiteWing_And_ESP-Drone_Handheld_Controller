# LiteWing and CodeMatrix ESP32 Drone and ESP-Drone Handheld Controller

DIY ESP32-based handheld transmitter for LiteWing / CodeMatrix ESP32 Drone / ESP-Drone / ESPeedy drones using the official ESP-Drone Wi-Fi UDP protocol.

This project recreates the behavior of the official ESP-Drone mobile app using a physical ESP32 controller with analog joysticks and an OLED display.

---

# Features

- ESP32 handheld transmitter
- Compatible with LiteWing / CodeMatrix ESP32 Drone / ESP-Drone / ESPeedy firmware
- Uses official ESP-Drone UDP + CRTP Commander protocol
- OLED live telemetry display
- Smooth joystick filtering
- Stable Wi-Fi reconnect logic
- Automatic arming sequence
- Proper thrust lock handling
- Fast responsive controls
- Full -100% to +100% axis range
- Low jitter analog filtering
- Open-source and customizable

---

# Hardware Required

## Main Controller

- ESP32 Dev Module

## Display

- SSD1306 128x64 I2C OLED

## Inputs

- 2 analog joysticks or potentiometer gimbals

---

# Wiring

## OLED Display

| OLED Pin | ESP32 Pin |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO18 |

---

## Joystick Wiring

### Throttle

| Signal | ESP32 |
|---|---|
| VRx | GPIO34 |

### Yaw

| Signal | ESP32 |
|---|---|
| VRx | GPIO35 |

### Pitch

| Signal | ESP32 |
|---|---|
| VRx | GPIO33 |

### Roll

| Signal | ESP32 |
|---|---|
| VRx | GPIO32 |

All joystick grounds must connect to ESP32 GND.

All joystick VCC pins must connect to 3.3V.

---

# Drone Compatibility

Compatible with:

- LiteWing
- CodeMatrix ESP32 Drone
- ESP-Drone firmware
- ESP32 drone projects using ESP-Drone Commander packets

---

# Protocol Information

This controller uses:

- Wi-Fi UDP transport
- ESP-Drone CRTP Commander packets
- UDP source port: `2399`
- Drone destination port: `2390`

Packet structure:

| Byte(s) | Description |
|---|---|
| 0 | CRTP header |
| 1-4 | Roll float |
| 5-8 | Negative pitch float |
| 9-12 | Yaw float |
| 13-14 | Thrust uint16 |
| 15 | Checksum |

---

# How It Works

## 1. Wi-Fi Connection

The ESP32 connects directly to the drone Wi-Fi network.

Example:

```cpp
const char* WIFI_SSID = "LiteWing_XXXXXXXX";
const char* WIFI_PASS = "12345678";
```

---

## 2. Pre-Arm Wait

After connecting, the controller waits 10 seconds before arming.

This mimics the official ESP-Drone app behavior and improves reliability.

---

## 3. Arming Sequence

The controller sends zero-throttle commander packets continuously to unlock the ESP-Drone thrust lock.

---

## 4. Live Control

Once armed:

- throttle controls motor power
- pitch controls forward/back tilt
- roll controls left/right tilt
- yaw controls rotation

---

# OLED Interface

## Startup

```text
LiteWing
```

## Connecting

```text
Connecting...
```

## Arming

```text
Arming...
```

## Live Display

```text
THR 45%
YAW -12%

PIT 8%
ROL -4%
```

---

# Installation

## 1. Install Arduino IDE

Download:
https://www.arduino.cc/en/software

---

## 2. Install ESP32 Board Package

Arduino IDE:

```text
File -> Preferences
```

Add:

```text
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

Then:

```text
Tools -> Board -> Boards Manager
```

Install:

```text
esp32 by Espressif Systems
```

---

## 3. Install Libraries

Install from Library Manager:

- Adafruit SSD1306
- Adafruit GFX Library

---

## 4. Open Firmware

Open the `.ino` file.

---

## 5. Configure Wi-Fi

Edit:

```cpp
static constexpr char WIFI_SSID[] = "LiteWing_XXXXXXXX";
static constexpr char WIFI_PASS[] = "12345678";
```

---

## 6. Upload

Board:

```text
ESP32 Dev Module
```

Upload speed:

```text
921600
```

---

# Joystick Calibration

Current calibration:

```cpp
YAW_CENTER   = 1903
ROLL_CENTER  = 1903
PITCH_CENTER = 1840
```

You may need to adjust these values for your hardware.

---

# Recommended Power

Use a stable USB power source.

Poor USB power can cause:
- Wi-Fi instability
- ADC noise
- control lag
- disconnects

---

# Safety Warning

REMOVE PROPELLERS BEFORE TESTING.

This firmware directly controls motor thrust.

Incorrect configuration can cause:
- sudden motor spin
- flyaways
- crashes
- injury

Test carefully.

---

# Troubleshooting

## Drone Does Not Connect

- verify SSID/password
- reboot drone
- reboot controller
- wait for Wi-Fi network to appear fully

---

## Motors Do Not Start Evenly

Increase:

```cpp
APP_MIN_THRUST_PERCENT
```

---

## Controls Feel Sticky

Adjust:

```cpp
AXIS_ALPHA_MOVE
AXIS_ALPHA_CENTER
```

---

## Too Much Joystick Jitter

Increase:

```cpp
AXIS_DEADZONE
```

or ADC averaging count.

---

# Credits

Based on:

- Espressif ESP-Drone
- Crazyflie CRTP Commander protocol
- ESP-Drone Android app behavior

Official repositories:

- https://github.com/espressif/esp-drone
- https://github.com/EspressifApps/ESP-Drone-Android

---

# License

MIT License

Feel free to modify and improve.
