# 🌦 Weather-Station-IOT

An **Arduino-based IoT Weather Station** that measures wind speed and wind direction, displays the data on an LCD, and publishes measurements to an MQTT server via Ethernet.

---

## 📌 Features

- 🌬 Real-time wind speed measurement (anemometer)
- 🧭 Wind direction detection (analog voltage mapping)
- 📊 5-second averaged values
- 📡 MQTT publishing every 5 seconds
- 🖥 20x4 LCD live display
- 🔢 Keypad-controlled display modes
- 🌐 Ethernet (DHCP) connectivity

---

## 🛠 Hardware Requirements

- Arduino (Uno / Mega compatible)
- Ethernet Shield (W5100 / W5500)
- 20x4 LCD (LiquidCrystal compatible)
- 4-button Keypad
- Wind Speed Sensor (pulse output)
- Wind Direction Sensor (analog output)
- Ethernet cable

---

## 📚 Required Libraries

Install via **Arduino Library Manager**:

- LiquidCrystal
- Keypad
- PubSubClient
- Ethernet
- SPI
- Wire

---

## 🌐 Network Configuration

```cpp
byte server[] = { 10, 6, 0, 23 };
unsigned int Port = 1883;
MQTT Broker IP: 10.6.0.23
MQTT Port: 1883
Uses DHCP for automatic IP assignment
```
**MAC Address**
```cpp
static uint8_t mymac[6] = { 0x44, 0x76, 0x58, 0x10, 0x00, 0x69 };

```
## 📡 MQTT Configuration

### Topic

```cpp
#define outTopic "ICT4_out_2020"
char* clientId = "a731fsd9";
char* deviceId = "sonic25";
char* deviceSecret = "tamk";
```
---

## System Workflow

- Ethernet initializes via DHCP
- Device connects to MQTT broker
- Wind pulses measured via interrupt
- Wind direction read via analog input (voltage range <-> direction)
- Sampling every 500ms
- Average calculated every 5 seconds
- Data published to MQTT
- LCD updated continuously

## Tech highlights
- Uses hardware interrupt for accurate pulse counting
- Circular averaging for wind direction
- No-blocking timing using millis()
- MQTT reconnect logic
