# ESP8266 MQTT to RF 433MHz Bridge

This project acts as a bidirectional gateway between **MQTT** and **433MHz Radio Frequency** signals. It allows you to control RF-based lights or outlets via MQTT and monitors incoming RF codes to report them back to your home automation system (e.g., Home Assistant).

## 🚀 Features
* **WiFi & MQTT**: Automatic connection with robust reconnection logic.
* **RF 433MHz**: Transmission (TX) and Reception (RX) of 24-bit codes.
* **Heartbeat**: Periodic "online" status updates published to MQTT.
* **Security**: Credentials managed via a separate, non-versioned header file.

## 🛠 Hardware Requirements
* **Microcontroller**: ESP8266 (NodeMCU or Wemos D1 Mini).
* **Transmitter**: 433MHz RF Transmitter (connected to PIN `D2`).
* **Receiver**: 433MHz RF Receiver (connected to PIN `D1`).
* **MQTT Broker**: A running broker like Mosquitto (e.g., on a Raspberry Pi).

## 🔐 Configuration & Security

To compile this project, you must create a file named `secrets.h` in the root directory. This file stores your private credentials and is ignored by Git to prevent security leaks.

### `secrets.h` Example:
```cpp
// Wi-Fi Credentials
#define WIFI_SSID "YOUR_WIFI_NAME"
#define WIFI_PASS "YOUR_WIFI_PASSWORD"

// MQTT Broker Settings
#define MQTT_HOST "192.168.1.XX" // Your Raspberry Pi IP address
#define MQTT_PORT 1883
#define MQTT_USER "your_mqtt_username"
#define MQTT_PASS "your_mqtt_password"
```

> **Note**: Ensure `secrets.h` is added to your `.gitignore`.

## 📡 MQTT Topics
* **`433/send`**: Publish a raw code (e.g., `1234567`) here to trigger an RF transmission.
* **`433/receive`**: The ESP publishes any intercepted RF codes to this topic.
* **`433/status`**: Device lifecycle messages (`boot`, `online`).

## 🛠 Compilation & Flash

Using `arduino-cli` is the recommended way to build and flash:

```bash
# Compile the project
arduino-cli compile --fqbn esp8266:esp8266:nodemcuv2 .

# Upload to the ESP8266
arduino-cli upload -p /dev/cu.usbserial-XXXX --fqbn esp8266:esp8266:nodemcuv2 .
```

## 📚 Dependencies
* `ESP8266WiFi`
* `PubSubClient` (by Nick O'Leary)
* `rc-switch`

