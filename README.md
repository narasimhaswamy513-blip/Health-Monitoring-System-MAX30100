# ❤️ IoT Heart Rate & SpO₂ Monitoring — MAX30100

An ESP32-based pulse-oximeter prototype that reads heart-rate (BPM) and estimated blood-oxygen saturation (SpO₂) values from a MAX30100 sensor and sends readings to Firebase Firestore.

## ✨ Features

- Heart-rate and SpO₂ readings from the MAX30100 sensor
- Wi-Fi connectivity using ESP32
- Updates a live Firestore document
- Appends measurements to a Firestore history collection
- Web visualisation source included in the repository

## 🧰 Hardware

- ESP32 development board
- MAX30100 pulse oximeter sensor
- Breadboard and jumper wires
- USB power supply

## 🛠️ Software & Libraries

- Arduino IDE
- ESP32 board support package
- MAX30100 PulseOximeter library
- `WiFi.h`
- `HTTPClient.h`
- Firebase Cloud Firestore REST API

## 🔄 System Flow

1. The MAX30100 sensor captures pulse-related optical signals.
2. The ESP32 reads BPM and SpO₂ estimates.
3. Valid readings are sent over Wi-Fi to Firestore.
4. The live document is updated and a history record is created.
5. A web interface can retrieve and visualise the stored measurements.

## 📁 Repository Files

| File | Description |
|---|---|
| `max_firestore.ino` | ESP32 sensor acquisition and Firestore upload |
| `bpm.html.txt` | Web visualisation source |

## 🚀 Setup

1. Install ESP32 board support in Arduino IDE.
2. Install a compatible MAX30100 PulseOximeter library.
3. Connect the MAX30100 to the ESP32 I²C interface (check your board's pinout).
4. Configure Wi-Fi and Firebase project settings in the sketch.
5. Review Firestore authentication and security rules before deployment.
6. Upload the sketch and open Serial Monitor at **115200 baud**.

> **Credential safety:** The sketch uses placeholders for Wi-Fi and Firebase configuration. Add your own values locally and do not commit real passwords, private keys or service credentials.

## ⚠️ Important Note

This is an educational prototype, not a medical device. MAX30100 readings can be affected by sensor placement, movement, signal quality and other factors. Do not use this project for diagnosis or treatment decisions.

## 🔭 Possible Improvements

- Add robust HTTP error handling and retry logic
- Add authenticated Firestore access
- Improve dashboard responsiveness and historical filtering
- Add sensor signal-quality checks and clear invalid-reading states

## 👨‍💻 Author

**Narasimha Swamy S** · Electronics & Communication Engineering

---

⭐ If this project is useful, consider starring the repository.
