# Autonomous Raspberry Pi Robot Truck — Plant Care

**Short name:** Robot Plant Care  
**Platform:** Raspberry Pi 4 Model B (64-bit Raspberry Pi OS)  
**Status:** Prototype / Lab-tested components. See `test_sensors.py` for per-sensor checks.

---

## Project overview

This project implements an autonomous robot truck that follows a human instructor (forward/back only), carries heavy items passively, detects fires and humidity anomalies, waters plants (mini pump), assesses plant health via a USB camera color check, and alerts using a buzzer + RGB LED. It displays status messages on a 16×2 LCD.

All behavior, pins, thresholds and files follow the exact specification used during development.

---

## Features

- Distance-following via **HC-SR04** ultrasonic sensor (forward/back/stop rules).
- **Flame detection** (primary) via flame sensor (active low).
- **DHT22** temperature & humidity (backup fire detection via rapid temp rise, and humidity alerts).
- **Water pump** controlled by a relay (3 s activation on fire).
- **Plant health** check using USB camera color detection (HSV green mask).
- Alerts using **active buzzer** and **RGB LED**.
- Status and warnings on **16×2 LCD** (truncate to 16 chars per line).
- Loop runs every ~0.1 s; safe cleanup on exit.

---

## Hardware (exact parts)

- Raspberry Pi 4 Model B (64-bit OS)
- L298N motor driver (four DC motors wired as two pairs)
- HC-SR04 ultrasonic sensor
- Flame sensor ref **0900690** (digital D output, active low)
- DHT22 sensor
- Active buzzer ref **0900590**
- USB camera (USB)
- RGB LED (common anode; ports: GND, R, G, B — code assumes HIGH lights)
- Mini water pump + relay module (one of 4 relays)
- 16×2 LCD (4-bit wiring or I²C expander; code defaults to 4-bit GPIO per spec)
- Breadboard, resistors (voltage divider for HC-SR04 Echo), wires
- External battery for motors/pump (5–12 V); Pi powered via USB
- Ensure **common ground** between Pi and external battery

---

## Exact GPIO pin mapping (BCM mode — DO NOT CHANGE)

- **Motors (L298N)**  
  - IN1 → `GPIO 5`  
  - IN2 → `GPIO 6`  
  - IN3 → `GPIO 13`  
  - IN4 → `GPIO 19`

- **Flame sensor (digital D)** → `GPIO 18` (input; **active low**)  
- **Pump relay** → `GPIO 17` (output; HIGH activates relay)  
- **Buzzer (active high)** → `GPIO 22` (output)  
- **HC-SR04** → TRIG=`GPIO 23` (output), ECHO=`GPIO 24` (input via voltage divider)  
- **DHT22 Data** → `GPIO 4`  
- **RGB LED** → R=`GPIO 11`, G=`GPIO 9`, B=`GPIO 10` (output; HIGH lights)  
- **16×2 LCD (4-bit wiring)** → RS=`GPIO 8`, E=`GPIO 7`, D4-D7=`GPIO 12`, `GPIO 16`, `GPIO 20`, `GPIO 25`  

> **Important echo protection:** Use a voltage divider on the HC-SR04 Echo pin (e.g., 1 kΩ series and 2.2 kΩ to ground) to reduce 5V → ~3.3V.

---

## Thresholds & Behavior (exact)

- **Humidity low:** `40.0 %`  
- **Distances (cm):**
  - Too far: `> 150` → STOP
  - Ideal: `50–100` → FORWARD (buzzer if `< 60`)
  - Close: `30–50` → BACKWARD (buzzer)
  - Danger: `< 30` → STOP, continuous buzzer, PLANT CHECK
- **Temp rise for fire:** `> 10.0 °C` per loop (loop ~0.1 s) triggers backup fire routine
- **Green % healthy:** `> 50.0 %` with HSV bounds `lower=[35,50,50]`, `upper=[85,255,255]`
- **Pump on fire:** `3 s`
- **Buzzer alerts:** short `0.5–1 s`, continuous during danger
- **LED flash:** `3` times at `0.5 s` per on/off for sick/fire alerts

---

## Repository layout (exact)

```
~/myproject/
├─ requirements.txt
├─ run_robot.sh
└─ src/
   ├─ app.py                # main loop
   ├─ gpio_config.py        # pins + thresholds
   ├─ robot_controller.py   # GPIO control
   ├─ lcd_display.py        # CharLCD wrapper (4-bit)
   ├─ dht22_sensor.py       # Adafruit_DHT wrapper
   ├─ camera_utils.py       # capture + color check
   ├─ test_sensors.py       # per-sensor test runner
   └─ diseases.json         # messages
```

---

## Software installation (exact commands)

> Run these on the Pi **outside** the virtualenv first:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y i2c-tools
# libgpiod (some distros use libgpiod2 or libgpiod3)
sudo apt install -y libgpiod2 || sudo apt install -y libgpiod3 || true

# If libgpiod.so.2 missing but libgpiod.so.3 exists, create symlink:
sudo ln -s /usr/lib/aarch64-linux-gnu/libgpiod.so.3 /usr/lib/aarch64-linux-gnu/libgpiod.so.2 2>/dev/null || true
# (adjust path to libgpiod.so.3 if necessary)
```

Create and activate Python virtual environment, then install Python packages:

```bash
cd ~/myproject
python3 -m venv env
source env/bin/activate
pip install --upgrade pip setuptools wheel
pip install -r requirements.txt
```

> If `tflite-runtime==2.14.0` fails to install on the Pi, **remove that line** from `requirements.txt` and run `pip install -r requirements.txt` again. (tflite is included for completeness only.)

---

## Run & test

Activate venv then run tests and main app:

```bash
cd ~/myproject
source env/bin/activate

# quick sensor tests - run and inspect terminal + LCD
python3 src/test_sensors.py

# then run main robot loop
python3 src/app.py
```

To run the quick demo script that only alerts on flame or humidity (fast for recording):

```bash
# from src/
python3 alert_lcd.py   # if present (demo script)
```

---

## Typical troubleshooting & fixes

- **`libgpiod.so.2` or PulseIn errors**: install `libgpiod2` or `libgpiod3` and create symlink from `.so.3` → `.so.2` (paths vary).
- **`tflite-runtime` not found**: remove `tflite-runtime` from `requirements.txt` (not used by project).
- **Adafruit_DHT `Unknown platform`**: ensure you installed `Adafruit_DHT` in the same venv and `libgpiod` is installed; sometimes use the older wheel or use `read_retry` wrapper already in code.
- **RPLCD i2c error (smbus2)**: `pip install smbus2` in the venv (or use the 4-bit wiring path).
- **HC-SR04 reporting huge distances**: ensure Echo is wired via voltage divider and use the built-in timeout/clamping in ultrasonic code (returns `None` for invalid readings).
- **LCD shows nothing**: verify wiring (4-bit pins vs I2C) and `i2cdetect -y 1` if using I2C.
- **GPIO warnings**: call `GPIO.setwarnings(False)` (already used in code) or ensure no competing processes.

---

## Quick recording tips (for deadline / demo video)

1. Point camera to show both the **LCD** and **RGB LED** (and buzzer sound audible).  
2. Use `python3 src/test_sensors.py` to run a short, repeatable sequence.  
3. To simulate a flame safely: wave a small candle briefly in front of the flame sensor at a safe distance, or short the sensor input temporarily to simulate active-low.  
4. To simulate low humidity quickly: temporarily force a low value in `dht22_sensor.py` or in `app.py` before recording. (Remember to revert.)

---

## Contributing

This repository follows a concept spec. If you make changes, keep the **exact pin mapping and thresholds** documented here unless you update the README.

---

## License

This project is provided as-is for prototyping and educational purposes. If uploading to GitHub, use an appropriate license (suggested MIT).

---
