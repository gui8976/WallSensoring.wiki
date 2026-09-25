# Install

## Requirements

**Hardware**
- 2× ESP32 boards (Arduino Nano ESP32, per the pin labels used in the sketches) — one wired to the "left" sensor set, one to the "right"
- Raspberry Pi 5 (or any machine on the same network) to run the broker and the database subscriber
- Sensors: DFR0028 (tilt), DFR0026 (light), SEN0114 (soil moisture) ×2, KY-015 (DHT11 temp/humidity), KY-013 (NTC thermistor)

**Software**
- Arduino IDE 2.x, with the ESP32 board package installed
- Python 3.9+ on the Raspberry Pi 5

---

## 1. ESP32 firmware (Arduino IDE)

1. Install the ESP32 board package
   in Arduino IDE: `File → Preferences → Additional Boards Manager URLs`, add:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
   Then `Tools → Board → Boards Manager`, search **esp32** (Espressif Systems) and install it.

2. Install the required libraries
   `Tools → Manage Libraries…`, install:
   - `PubSubClient` (Nick O'Leary) — MQTT client
   - `DHT sensor library` (Adafruit) — only needed for `esp32_right.ino` (KY-015 sensor); also install its dependency `Adafruit Unified Sensor`

   `WiFi.h` and `math.h` ship with the ESP32 core, no separate install needed.

3. Select the board
   `Tools → Board → esp32 → Arduino Nano ESP32`, and pick the correct `Tools → Port`.

4. Edit the config block before flashing, in both `esp32_left.ino` and `esp32_right.ino`:
   ```cpp
   const char* WIFI_SSID     = "your-network";
   const char* WIFI_PASSWORD = "your-password";
   const char* MQTT_SERVER   = "192.168.x.x";  // IP of the Raspberry Pi 5 running broker.py
   ```
   `CLIENT_ID` is already set uniquely per sketch (`ESP32_left` / `ESP32_right`) keep it that way if you add more boards later.

5. Flash each sketch to its respective board (`Sketch → Upload`), then open `Tools → Serial Monitor` at 9600 baud to confirm Wi-Fi and MQTT connect successfully.

---

## 2. Raspberry Pi 5 (Python)

1. Install dependencies
   ```bash
   pip install amqtt paho-mqtt
   ```
   (`sqlite3` and `asyncio` are part of the Python standard library.)

2. Start the MQTT broker
   ```bash
   python broker.py
   ```
   This starts an MQTT broker on port `1883` and logs every message it sees, on any topic, to the console, useful for confirming the ESP32s are publishing before you run the database subscriber.

3. Start the database subscriber in a second terminal:
   ```bash
   python NEW_BASE.py
   ```
   This connects to the broker, subscribes to `esp32/sensorReadings`, and writes incoming readings into `sensor_data.db` (SQLite), creating one table per `device_id` and adding columns automatically as new sensor appear.

4. Verify with both scripts running and the ESP32 boards powered on, you should see `[MQTT MESSAGE]` lines from `broker.py` and `Received from ESP32_left/right` lines from `NEW_BASE.py` every 5 seconds. Query the database to confirm rows are landing:
   ```bash
   sqlite3 sensor_data.db "SELECT * FROM device_ESP32_left ORDER BY id DESC LIMIT 5;"
   ```