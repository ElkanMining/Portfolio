# ESP32-CAM Gesture Controller

> Real-time hand gesture recognition over WiFi — ESP32-CAM streams video to a Python/MediaPipe inference server, which classifies gestures and drives GPIO outputs back on the device.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-ESP32-00979D?logo=arduino&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-FF6F00)
![License](https://img.shields.io/badge/License-MIT-green)

---

## System architecture

```
┌──────────────────────┐       MJPEG over WiFi        ┌────────────────────────┐
│    ESP32-CAM         │ ─────────────────────────────▶│  Python server (PC)    │
│  (AI-Thinker board)  │                               │  Flask + OpenCV        │
│                      │◀─────────────────────────────│  MediaPipe Hands       │
│  GPIO 4/12/13/14     │       POST /led (HTTP)        │  Gesture classifier    │
└──────────────────────┘                               └────────────────────────┘
```

The ESP32-CAM handles **capture + output** only. All ML inference runs on your PC so you get full MediaPipe accuracy without fitting a model into 320 KB of SRAM.

---

## Gestures supported

| Gesture      | Fingers extended | LED pin |
|:-------------|:-----------------|:--------|
| Fist         | none             | GPIO 4  |
| One          | index only       | GPIO 12 |
| Two (peace)  | index + middle   | GPIO 13 |
| Open palm    | all five         | GPIO 14 |

The classifier is **rule-based by default** (no training required). A drop-in `scikit-learn` kNN upgrade path is included in `gesture_classifier.py` for custom gestures.

---

## Hardware

| Part | Notes |
|:-----|:------|
| AI-Thinker ESP32-CAM | ~$6–10 on Shopee/Tokopedia |
| FTDI USB-UART adapter | For flashing (3.3 V) |
| 4× LEDs + 330 Ω resistors | Or any 3.3 V-compatible load |
| Jumper wires | |

### Wiring

```
ESP32-CAM        →  Component
─────────────────────────────
GPIO  4          →  LED 0 (anode) → 330Ω → GND
GPIO 12          →  LED 1
GPIO 13          →  LED 2
GPIO 14          →  LED 3
GND              →  Common GND
5V / 3.3V        →  VCC rail
IO0              →  GND  (flashing mode only — remove after flash)
```

> **Note**: The built-in flash LED on GPIO 4 is very bright. Use a resistor or swap to an external LED.

---

## Getting started

### 1 — Flash the ESP32-CAM

1. Open `firmware/esp32cam_gesture.ino` in **Arduino IDE 2**.
2. Install board support: *File → Preferences → Additional boards URL* →
   `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
3. Board: **AI Thinker ESP32-CAM**
4. Partition: **Huge APP (3MB No OTA / 1MB SPIFFS)**
5. Edit `WIFI_SSID` and `WIFI_PASSWORD` in the sketch.
6. Plug IO0 → GND, power on, upload.
7. Open Serial Monitor (115200 baud) and note the assigned IP.

### 2 — Run the Python server

```bash
cd server
pip install -r requirements.txt

python server.py --esp32 <ESP32_IP>
# With live preview window:
python server.py --esp32 192.168.1.42 --display
```

Open **http://localhost:5000** for the live dashboard.

---

## Project structure

```
esp32cam-gesture/
├── firmware/
│   ├── esp32cam_gesture.ino   # Arduino sketch
│   └── camera_pins.h          # AI-Thinker pin map
├── server/
│   ├── server.py              # Flask + inference loop
│   ├── gesture_classifier.py  # Rule-based + kNN upgrade path
│   ├── html_ui.py             # Dashboard HTML template
│   └── requirements.txt
└── README.md
```

---

## How it works

1. **ESP32-CAM** serves a multipart MJPEG stream at `http://<IP>/stream`.
2. `server.py` opens the stream with `urllib`, decodes JPEG frames with OpenCV.
3. Each frame is passed to **MediaPipe Hands**, which returns 21 3D landmarks.
4. `GestureClassifier.predict()` normalises the landmarks (wrist at origin, scale by palm diagonal) and applies finger-extension heuristics.
5. The matched gesture triggers a `POST /led?pin=N&state=1` back to the ESP32.
6. The ESP32 sets the corresponding GPIO high, turning on the LED.

---

## Extending the project

| Idea | Where to edit |
|:-----|:-------------|
| Add a new gesture | `gesture_classifier.py` → extend rule table or retrain kNN |
| Control a servo instead of LEDs | Replace `handleLED()` in firmware with PWM logic |
| Add more gesture classes | Collect landmark data with `--display`, label, train kNN |
| Deploy inference on-device | Export to TFLite and flash with ESP-NN; reduces WiFi dependency |
| Log gesture events | Append to SQLite in `server.py`; plot with matplotlib |

---

## Tech stack

- **ESP32-CAM (Arduino)** — camera init, MJPEG server, HTTP command listener
- **Python 3.10+** — inference orchestration
- **MediaPipe Hands** — 21-landmark hand pose estimation (Google, Apache 2.0)
- **OpenCV** — JPEG decode, frame annotation
- **Flask** — live dashboard + video proxy endpoint

---

## License

MIT — free to use, modify, and redistribute. Attribution appreciated.

---

*Built by Elkan — part of an ESP32/IoT + ML portfolio.*
