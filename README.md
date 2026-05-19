# ESP32 IoT Control System with MQTT

An IoT project built on the ESP32 microcontroller that reads environmental data and enables remote control of actuators via MQTT over WiFi. Developed and simulated using PlatformIO and Wokwi.

---

## 🔧 Features

- 🌡️ **Temperature & Humidity Monitoring** — Reads real-time data from a DHT22 sensor and publishes it to an MQTT broker every second
- 💡 **Remote LED Control** — Toggle an LED on/off via MQTT message
- 🔄 **Servo Motor Control** — Rotate a servo to any angle (0–180°) via MQTT
- 🌈 **NeoPixel RGB LED Strip** — Set custom RGB colors on a 16-LED WS2812 strip via MQTT
- 📡 **WiFi + MQTT Communication** — Uses HiveMQ public broker for cloud-based messaging

---

## 🛠️ Hardware Components

| Component | Pin |
|---|---|
| DHT22 Temperature & Humidity Sensor | GPIO 12 |
| LED | GPIO 26 |
| Servo Motor | GPIO 2 |
| WS2812 NeoPixel LED Strip (16 LEDs) | GPIO 4 |

---

## 📚 Libraries Used

| Library | Purpose |
|---|---|
| Adafruit Unified Sensor | Sensor abstraction layer |
| DHT Sensor Library | DHT22 temperature/humidity readings |
| PubSubClient | MQTT client for ESP32 |
| ESP32Servo | Servo motor control |
| FastLED | WS2812 NeoPixel LED control |
| WiFi (built-in) | ESP32 WiFi connectivity |

---

## 🚀 Getting Started

### Prerequisites
- [VS Code](https://code.visualstudio.com/)
- [PlatformIO Extension](https://platformio.org/)
- [Wokwi Simulator Extension](https://marketplace.visualstudio.com/items?itemName=Wokwi.wokwi-vscode) (for simulation)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ESP32-IoT-MQTT.git
   cd ESP32-IoT-MQTT
   ```

2. Open in VS Code with PlatformIO installed

3. PlatformIO will automatically install all dependencies defined in `platformio.ini`

4. Build the project:
   - Click the **✓ Build** button in the bottom status bar, or
   - Run `platformio run` in the terminal

### Simulation (Wokwi)

1. Open `diagram.json` in VS Code
2. Press the **▶ Play** button to start the Wokwi simulation
3. Monitor serial output in the terminal — temperature and humidity will be published every second

---

## 📡 MQTT Topics

| Topic | Direction | Payload Example | Description |
|---|---|---|---|
| `Tempdata` | Publish | `26.20,25.00,` | Temperature and humidity data |
| `lights` | Subscribe | `ON` / `OFF` | Toggle LED |
| `servo` | Subscribe | `90` | Set servo angle in degrees |
| `lights/neopixel` | Subscribe | `255,0,128` | Set RGB color of LED strip |

### Testing MQTT

You can use [MQTT Explorer](http://mqtt-explorer.com/) or any MQTT client to:
- Subscribe to `Tempdata` to receive live sensor readings
- Publish to `lights`, `servo`, or `lights/neopixel` to control actuators

**Broker:** `broker.hivemq.com` | **Port:** `1883`

---

## 📁 Project Structure

```
├── src/
│   └── main.cpp          # Main application code
├── diagram.json           # Wokwi circuit diagram
├── platformio.ini         # PlatformIO configuration and dependencies
└── wokwi.toml            # Wokwi simulator configuration
```

---

## ⚙️ platformio.ini

```ini
[env:esp32doit-devkit-v1]
platform = espressif32
board = esp32doit-devkit-v1
framework = arduino

lib_deps =
    adafruit/Adafruit Unified Sensor @ ^1.1.14
    adafruit/DHT sensor library @ ^1.4.6
    knolleary/PubSubClient @ ^2.8
    madhephaestus/ESP32Servo @ ^3.0.5
    fastled/FastLED @ ^3.7.0
```

---

## 👨‍💻 Author

This project was built by following a YouTube tutorial on ESP32 MQTT IoT systems. I adapted the code, debugged library and toolchain errors, configured PlatformIO, and simulated it using Wokwi.   

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
