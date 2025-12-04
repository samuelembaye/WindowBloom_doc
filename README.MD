# 🌱 WINDOWBLOOM

**IoT Plant Monitoring & Automated Watering System**  
A Cloud-Connected Embedded System Using ESP32-S3, AWS IoT Core, Lambda, DynamoDB & Amplify

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 💡 Solution Overview

**Automated Monitoring**  
24/7 soil moisture, temperature & humidity tracking

**Smart Watering**  
Waters automatically when plants need it

**Remote Control**  
Check and water plants from anywhere

**Peace of Mind**  
Plants survive vacations and busy periods

✅ **No dead plants**  
✅ **Water conservation**  
✅ **Saves time**  
✅ **Easy to use**

---

## 📋 Table of Contents
- [Executive Summary](#executive-summary)
- [System Architecture](#system-architecture-overview)
- [Hardware Components](#hardware-components)
- [Firmware Overview](#firmware-overview)
- [Cloud Backend](#cloud-backend)
- [Data Model](#data-model)
- [Web Dashboard](#web-dashboard)
- [Discord Notifications](#discord-notifications)
- [Provisioning Features](#provisioning-features)
- [Scalability](#scalability)
- [Future Enhancements](#future-enhancements)
- [Repositories](#repositories)
- [License](#license)

---

## 🚀 Executive Summary

**WindowBloom** is an IoT-enabled plant-care automation system that monitors soil moisture, temperature, and humidity while managing watering through electronically-controlled valves and a pump system.

**Technology Stack:**
- **Hardware**: ESP32-S3, HTU21D sensor, soil moisture sensor, 12V pump/valves
- **Cloud**: AWS IoT Core, Lambda, DynamoDB, S3
- **Frontend**: React (Vite) + AWS Amplify

Supports multi-device setups, secure provisioning, and trusted-user registration via guided onboarding.

---

## 🏗️ System Architecture

![System Architecture](./bilder/Architecture.png)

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

## 💾 Firmware Overview

| Module | Purpose |
|--------|---------|
| `mqtt_comm.c` | MQTT connection & state publishing |
| `htu21.c` | Temperature & humidity readings |
| `analog.c` | Soil moisture sampling |
| `watering.c` | Pump & valve control |
| `plant_system.c` | Business logic & decision making |
| `wifi_manager.c` | Provisioning & Wi-Fi onboarding |

---

## ☁️ Cloud Backend

**AWS IoT Core**
- Secure MQTT communication with X.509 certificates
- Device shadow for state management
- Rule Engine for data routing

**AWS Lambda Functions**
- **Ingestion Handler**: Processes incoming sensor data
- **Watering Controller**: Manages watering commands
- **Provisioning Service**: Handles device registration

**Data Storage**
- **DynamoDB**: Real-time states and recent history
- **Amazon S3**: Long-term cold storage

---

## 🗄️ Data Model

**Tables:**
- `WindowBloomState` - Device states (device_id + timestamp)
- `WindowBloomPlantState` - Plant-specific states
- `WindowBloomHistory` - Device history
- `WindowBloomPlantHistory` - Plant-specific history

**Features:**
- Composite keys for efficient queries
- TTL for automatic data cleanup
- Optimized for time-series data access

---

## 🖥️ Web Dashboard

![Main Dashboard](./bilder/main_dash_board.jpg)
![Plant Configuration](./bilder/plant_config.jpg)

**Features:**
- ✅ Real-time plant moisture charts
- ✅ Temperature & humidity monitoring
- ✅ Watering history timeline
- ✅ Manual watering controls
- ✅ Device provisioning
- ✅ User authentication (Cognito)

---

## 🔔 Discord Notifications

![Discord Notifications](./bilder/discord.jpg)

Receive alerts for:
- Low soil moisture levels
- Successful watering events
- System status updates
- Device connectivity issues

---

## 🔒 Provisioning Features

- Device bound to single trusted user
- Secure X.509 certificate distribution
- Automatic AWS IoT Policy attachment
- Prevents unauthorized device publishing

---

## 📈 Scalability

**Designed for Scale:**
- Certificate-based provisioning supports unlimited devices
- Lambda auto-scales with demand
- DynamoDB on-demand capacity mode
- Multi-region capable architecture

**Cost Optimization:**
- Message aggregation reduces IoT Core usage
- S3 for archival (lower cost than DynamoDB)
- TTL on DynamoDB for automatic cleanup
- Efficient query patterns

---

## 🚀 Future Enhancements

- Automatic OTA firmware updates
- Multi-tenant organization support
- Machine-learning watering predictions
- Battery-powered variant
- Mobile application (React Native)
- Weather integration for smart watering
- Plant species database with care profiles

---

## 📦 Repositories

- **[Firmware](https://github.com/samuelembaye/Plant_Embedded_iot)** - ESP32-S3 firmware
- **[Web Dashboard](https://github.com/samuelembaye/WindowBloom)** - React application

---

## 📄 License

MIT License

Copyright (c) 2024 WindowBloom

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files, to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.