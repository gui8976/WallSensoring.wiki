# System Configuration
 
This page covers everything that happens **after** both ESP32 boards are flashed (see `INSTALL` section of the WIKI): physically wiring the sensors, setting up the Raspberry Pi 5 as the hub, and setting up Grafana to visualize the data.
 
Data flow:
`ESP32 (left)` + `ESP32 (right)` → Wi-Fi → `MQTT broker (Pi 5)` → `database.py` → `sensor_data.db` (SQLite) → `Grafana`
---
 
## 1. Physical Assembly: Breadboard Wiring
 
Each ESP32 gets its own breadboard. Go slowly, double-check every wire before powering on, and always insert/remove wires with the board **unplugged** from USB.
 
### 1.1 Right ESP32: Moisture + DHT11 + Thermistor
 
**Parts needed:** 1× ESP32 Nano, 1× breadboard, 1× SEN0114 soil moisture sensor, 1× KY-015 (DHT11), 1× KY-013 thermistor, jumper wires.
 
**Step by step:**
1. Place the breadboard flat on your table, with the long power rails running along the top.
2. Take the ESP32 Nano and place it in the **middle** of the breadboard so it straddles the center gap half its pins in the top section, half in the bottom section. This keeps every pin on its own row.
3. Take a red jumper wire and connect the ESP32's `3V3` pin to the **red (+) power rail** at the top of the board.
4. Take a black jumper wire and connect the ESP32's `GND` pin to the **blue/black (−) power rail**.
5. Place the **SEN0114 moisture sensor** module to the left of the ESP32 (or off-board with header wires, if it's the probe type).
   - Wire its `VCC` pin to the red (+) rail.
   - Wire its `GND` pin to the blue (−) rail.
   - Wire its `AOUT` pin directly to the ESP32's `A0` pin.
6. Place the **KY-015 (DHT11)** module next.
   - Wire its `+`/`VCC` pin to the red (+) rail.
   - Wire its `−`/`GND` pin to the blue (−) rail.
   - Wire its `S`/`OUT` (data) pin directly to the ESP32's `D2` pin.
7. Place the **KY-013 thermistor** module last.
   - Wire its `+`/`VCC` pin to the red (+) rail.
   - Wire its `−`/`GND` pin to the blue (−) rail.
   - Wire its `S`/`OUT` pin directly to the ESP32's `A1` pin.
8. Check every wire against the pin table below before plugging in the USB cable.
**Pin table:**
 
| Sensor | Sensor pin | ESP32 Nano pin |
|---|---|---|
| SEN0114 (moisture) | VCC | 3V3 |
| SEN0114 (moisture) | GND | GND |
| SEN0114 (moisture) | AOUT | A0 |
| KY-015 (DHT11) | VCC | 3V3 |
| KY-015 (DHT11) | GND | GND |
| KY-015 (DHT11) | OUT / DATA | D2 |
| KY-013 (thermistor) | VCC | 3V3 |
| KY-013 (thermistor) | GND | GND |
| KY-013 (thermistor) | OUT | A1 |
 
**Diagram:**

<img width="800" alt="esp32_right_breadboard drawio" src="https://github.com/user-attachments/assets/9931bc77-2c5e-4995-a9e3-7c14aa2af9b3" />
 
---
 
### 1.2 Left ESP32: Tilt + Light + Moisture
 
**Parts needed:** 1× ESP32 Nano, 1× breadboard, 1× DFR0028 tilt sensor, 1× DFR0026 light sensor, 1× SEN0114 soil moisture sensor, jumper wires.
 
**Step by step:**
1. Place a second breadboard flat on your table.
2. Place the ESP32 Nano in the middle, straddling the center gap, same as before.
3. Connect the ESP32's `3V3` pin to the red (+) power rail.
4. Connect the ESP32's `GND` pin to the blue (−) power rail.
5. Place the **DFR0028 tilt sensor**.
   - Wire `VCC` to the red (+) rail.
   - Wire `GND` to the blue (−) rail.
   - Wire `DO` (digital out) directly to the ESP32's `D2` pin.
6. Place the **DFR0026 light sensor**.
   - Wire `VCC` to the red (+) rail.
   - Wire `GND` to the blue (−) rail.
   - Wire `AOUT` directly to the ESP32's `A0` pin.
7. Place the **SEN0114 moisture sensor**.
   - Wire `VCC` to the red (+) rail.
   - Wire `GND` to the blue (−) rail.
   - Wire `AOUT` directly to the ESP32's `A1` pin.
8. Re-check every wire against the pin table below, then plug in USB power.
**Pin table:**
 
| Sensor | Sensor pin | ESP32 Nano pin |
|---|---|---|
| DFR0028 (tilt) | VCC | 3V3 |
| DFR0028 (tilt) | GND | GND |
| DFR0028 (tilt) | DO | D2 |
| DFR0026 (light) | VCC | 3V3 |
| DFR0026 (light) | GND | GND |
| DFR0026 (light) | AOUT | A0 |
| SEN0114 (moisture) | VCC | 3V3 |
| SEN0114 (moisture) | GND | GND |
| SEN0114 (moisture) | AOUT | A1 |
 
**Diagram:**

<img width="800" alt="esp32_left_breadboard drawio" src="https://github.com/user-attachments/assets/4e7969cf-217f-4898-a4f8-f3fdd924b24d" />
 
> **Sanity check for both boards:** power up over USB, open the Arduino IDE Serial Monitor at 9600 baud, and confirm you see `[Wi-Fi] Connected successfully!` followed by `[MQTT] Successfully connected to broker!`. If it hangs on Wi-Fi, re-check `WIFI_SSID`/`WIFI_PASSWORD`. If Wi-Fi connects but MQTT doesn't, re-check `MQTT_SERVER` (must be the Pi's IP) and that `broker.py` is running.
 
---
 
## 2. Raspberry Pi 5 Setup
 
The Pi 5 is the hub: both ESP32 boards talk to it over Wi-Fi (MQTT), it stores everything in SQLite, and it runs Grafana.
 
1. **Connect the Pi to the same Wi-Fi network** the ESP32 boards use (`SYSTEC-FoF_Collab` in the firmware, or whatever you set it to).
2. **Find the Pi's IP address:**
```bash
   hostname -I
```
   Use this address as `MQTT_SERVER` in both `.ino` files (see `INSTALL.md`).
3. **Confirm the required ports are reachable on the LAN:**
   - `1883` MQTT broker
   - `3000` Grafana web UI (set up in section 3)
   If you have `ufw` enabled: `sudo ufw allow 1883` and `sudo ufw allow 3000`.
4. **Run the two Python services.** Two options:
   - **Quick/manual :**
```bash
     python broker.py       # terminal 1
     python database.py     # terminal 2
```
   - **Persistent:** create a `systemd` service for each so they survive reboots and crashes, e.g. `/etc/systemd/system/mqtt-broker.service` and `/etc/systemd/system/sensor-db.service`, each running `python3 /path/to/script.py` with `Restart=always`, then:
```bash
     sudo systemctl daemon-reload
     sudo systemctl enable --now mqtt-broker.service sensor-db.service
```
5. **Verify data is arriving:**
```bash
   sqlite3 sensor_data.db ".tables"
   sqlite3 sensor_data.db "SELECT * FROM device_ESP32_left ORDER BY id DESC LIMIT 3;"
   sqlite3 sensor_data.db "SELECT * FROM device_ESP32_right ORDER BY id DESC LIMIT 3;"
```
 
---
 
## 3. Grafana Setup
 
Grafana runs on the Pi 5 alongside the broker and reads straight from `sensor_data.db`. The dashboard and its panels are already built, this section is about installing Grafana and pointing it at the existing database, not creating panels from scratch.
 
1. **Install Grafana OSS on the Pi:**
```bash
   sudo apt-get install -y apt-transport-https software-properties-common wget
   sudo mkdir -p /etc/apt/keyrings
   wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
   echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
   sudo apt-get update
   sudo apt-get install -y grafana
```
2. **Start and enable it:**
```bash
   sudo systemctl enable --now grafana-server
```
   Grafana is now reachable at `http://<pi-ip>:3000` (default login: `admin` / `admin`, you'll be asked to change it).
3. **Install the SQLite data source plugin** (Grafana doesn't read SQLite natively):
```bash
   sudo grafana-cli plugins install frser-sqlite-datasource
   sudo systemctl restart grafana-server
```
4. **Add the data source:**
   - In the Grafana UI: `Connections → Data sources → Add data source → SQLite`.
   - Set **Path** to the absolute path of `sensor_data.db` on the Pi (e.g. `/home/pi/mqtt-framework/sensor_data.db`). The `device_ESP32_left` and `device_ESP32_right` tables already exist in this file Grafana just needs to be told where to find them.
   - Click **Save & test**.
5. **Open the existing dashboard** and confirm each panel is pulling from the data source you just added since the panels (moisture, DHT temperature/humidity, thermistor, tilt, light) were already created, you shouldn't need to write any new queries, just re-point them at this data source if a panel shows "no data" or a broken data-source reference.
6. **Check the dashboard's auto-refresh** (top-right corner, e.g. every 10s–30s) so new readings show up live as `database.py` writes them.