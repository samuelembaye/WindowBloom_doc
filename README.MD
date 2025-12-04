# 🌱 WINDOWBLOOM

**IoT Plant Monitoring & Automated Watering System**  
A Cloud-Connected Embedded System Using ESP32-S3, AWS IoT Core, Lambda, DynamoDB & Amplify

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---


## 📋 Table of Contents
- [Executive Summary](#executive-summary)
- [System Architecture](#system-architecture-overview)
- [Hardware Components](#hardware-components)
- [Firmware Overview](#firmware-overview-esp32-s3)
- [Cloud Backend](#cloud-backend)
- [Data Model](#dynamodb-data-model)
- [Web Dashboard](#amplify--react-vite-dashboard)
- [Discored Notification](#Discored-Notification)
- [Provisioning Features](#provisioning-features)
- [Scalability](#Scalability)
- [Future Enhancements](#future-enhancements)
- [License](#license)

---
## 📦 Main Repositories
- **[Firmware](https://github.com/samuelembaye/Plant_Embedded_iot)** - ESP32-S3 firmware source
- **[Amplify Dashboard](https://github.com/samuelembaye/WindowBloom)** - React web application
## 🚀 Executive Summary

**WindowBloom** is an IoT-enabled plant-care automation system designed to monitor soil moisture, temperature, and humidity while managing watering through electronically-controlled valves and a pump system.

The solution integrates:
1. **Embedded system** (ESP32-S3 DevKitC)
2. **Environmental sensors** (HTU21D)
3. **Analog soil-moisture sensing**
4. **12V water pump & 12V irrigation valves**
5. **AWS IoT Core** for secure device connectivity
6. **AWS Lambda** for ingestion and data transformation
7. **DynamoDB** for real-time and historical storage
8. **AWS Amplify + React (Vite)** for a modern cloud dashboard

The architecture supports multi-device setups, secure provisioning, and trusted-user registration, allowing customers to add devices to their account via a guided onboarding flow.

---

## 🏗️ System Architecture Overview

![System Architecture](Architecture.png)

---

## 🔧 Hardware Components
| Component | Description |
|-----------|-------------|
| **Microcontroller** | ESP32-S3 DevKitC |
| **Environmental Sensor** | HTU21D (Temperature & Humidity) |
| **Soil Moisture Sensor** | Analog capacitive sensor |
| **Water Pump** | 12V DC Submersible Pump |
| **Irrigation Valves** | 12V Solenoid Valves |
| **Power Supply** | 12V DC for actuators, 5V/3.3V for logic |

---

## 💾 Firmware Overview (ESP32-S3)

| Module | Purpose |
|--------|---------|
| `mqtt_comm.c` | MQTT connection & state publishing |
| `htu21.c` | Temperature & humidity readings |
| `analog.c` | Soil moisture sampling |
| `watering.c` | Pump & valve control logic |
| `plant_system.c` | Business logic & decision making |
| `wifi_manager.c` | Provisioning & Wi-Fi onboarding |

---

## ☁️ Cloud Backend

### AWS IoT Core
- Secure MQTT communication using X.509 certificates
- Device shadow for state management
- Rule Engine for data routing

### AWS Lambda Functions
- **Ingestion Handler**: Processes incoming sensor data
- **Watering Controller**: Handles manual/automated watering commands
- **Provisioning Service**: Manages device registration

### Data Storage
- **DynamoDB**: Real-time plant states and recent history
- **Amazon S3**: Long-term cold storage for historical data

---

## 🗄️ DynamoDB Data Model

### `WindowBloomState`
| Key | Type | Description |
|-----|------|-------------|
| `device_id` | Partition Key | Unique device identifier |
| `aws_timestamp` | Sort Key | ISO 8601 timestamp |

### `WindowBloomPlantState`
| Key | Type | Description |
|-----|------|-------------|
| `device_id+plant_id` | Partition Key | Composite key |
| `timestamp` | Sort Key | Measurement time |

### `WindowBloomHistory`
| Key | Type | Description |
|-----|------|-------------|
| `device_id` | Partition Key | Device identifier |
| `timestamp` | Sort Key | Historical entry time |

### `WindowBloomPlantHistory`
| Key | Type | Description |
|-----|------|-------------|
| `device_id+plant_id` | Partition Key | Composite key |
| `timestamp` | Sort Key | Plant-specific history |

---

## 🖥️ Amplify + React (Vite) Dashboard

![Main Dashboard](./bilder/main_dash_board.jpg)
![Plant Configuration](./bilder/plant_config.jpg)

## Discored Notification
![Plant Configuration](./bilder/discord.jpg)
### Features
- ✅ **Real-time plant moisture charts**
- ✅ **Temperature & humidity monitoring**
- ✅ **Watering history timeline**
- ✅ **Manual watering controls**
- ✅ **Device provisioning page**
- ✅ **User authentication (Cognito)**

---

## 🔒 Provisioning Features
- ✔ Device bound to a single trusted user
- ✔ Secure X.509 certificate distribution
- ✔ Automatic AWS IoT Policy attachment
- ✔ Prevents unauthorized devices from publishing state

---
## 📈 Scalability

**Design for Scale:**
- Certificate-based provisioning supports unlimited devices
- Lambda auto-scales with demand
- DynamoDB on-demand capacity
- Multi-region capable

**Cost Optimization:**
- Message aggregation (reduce IoT Core messages)
- S3 for archival (lower cost than DynamoDB)
- TTL on DynamoDB items for auto-cleanup
- Efficient query patterns with composite keys
---


## 🚀 Future Enhancements
- **Automatic over-the-air firmware updates**
- **Multi-tenant organization support**
- **Machine-learning watering predictions**
- **Battery-powered variant**
- **Mobile application (React Native)**
- **Weather integration for smart watering**
- **Plant species database with care profiles**

---



---

## 📄 License

MIT License

Copyright (c) 2024 WindowBloom

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.