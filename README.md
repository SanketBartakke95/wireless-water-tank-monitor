# LoRa Dual-Node Water Tank Monitor

**Long-range, wireless water tank level telemetry and web monitoring powered by ESP8266 and LoRa UART.**

---

## Overview

Monitoring water levels in remote, rooftop, or underground storage tanks often fails because standard WiFi cannot penetrate concrete walls or span long distances to the tank location. Running long sensor cables back to a router is impractical and prone to signal degradation.

This project solves that connectivity gap by splitting the system into two specialized **ESP8266** nodes communicating over **LoRa (SoftwareSerial UART)**:
* **ESP2 (Sensor Node):** Sits at the water tank, reads distance data from a waterproof ultrasonic sensor, and broadcasts telemetry packets over LoRa.
* **ESP1 (Host Node):** Sits indoors within WiFi range, receives incoming LoRa packets, manages network credentials via an onboard captive portal, and serves a live web dashboard.

**Built for:** IoT hobbyists, smart-home builders, agricultural operators, and embedded developers looking for a resilient, zero-cloud, long-range telemetry template.

---

## Interface Preview

![Live Tank Level Dashboard](dashboard.png)
![WiFi and System Settings View](settings.png)
![Access Point Configuration Portal](ap-setting.png)
![ESP1 Host Node Hardware Setup](hardware-esp1.jpeg)
![ESP2 Sensor Node Hardware Setup](hardware-esp2.jpeg)

*(Place your five images in an `assets/` folder at the root of your repository using the filenames above, or rename them to match your files.)*
---

## Key Features

* **Dual-Node LoRa Telemetry:** Decouples sensing from network connectivity using `SoftwareSerial` UART over LoRa, enabling reliable long-range communication without WiFi at the tank.
* **Checksum-Verified Ultrasonic Sensing:** Parses 4-byte binary frames (`0xFF` header + 16-bit millimeter distance + checksum) from waterproof sensors like the **JSN-SR04T** and **DYP-A06** using non-blocking `micros()` timing.
* **Zero-Hardcode WiFi Provisioning:** Automatically falls back to an Access Point (`ESP8266_Config_AP`) with an embedded HTML configuration form if no valid WiFi credentials are found or connection times out.
* **Persistent EEPROM Storage:** Saves and retrieves SSID and password credentials in flash memory across power cycles.
* **Physical Button & LED Diagnostics:** Supports single-click AP mode switching and a 3-second long-press factory reset, paired with dedicated Red, Green, and Orange status LEDs.
* **Auto-Refreshing Web Dashboard:** Serves a lightweight, mobile-friendly dashboard on port `80` that updates tank distance readings every 3 seconds alongside WiFi configuration controls.

---

## Tech Stack

* **Microcontrollers:** 2× ESP8266 (NodeMCU / Wemos D1 Mini)
* **Wireless Communication:** LoRa Transceiver Modules (UART / Transparent Transmission Mode)
* **Sensor Hardware:** Waterproof Ultrasonic Sensor (JSN-SR04T / DYP-A06)
* **Firmware & Libraries:** Arduino C++, `ESP8266WiFi`, `ESP8266WebServer`, `EEPROM`, `SoftwareSerial`
* **Frontend:** Embedded HTML5 / CSS3 / Vanilla JavaScript (served directly from ESP8266 flash)

---

## Installation & Usage

### 1. Hardware Wiring

#### ESP2 — Sensor Node
| Component | Pin | ESP8266 Pin |
| :--- | :--- | :--- |
| **Ultrasonic Sensor** | TX | --- |
| **Ultrasonic Sensor** | RX | --- |
| **LoRa Module** | TX | --- |
| **LoRa Module** | RX | --- |

#### ESP1 — Host Node
| Component | Pin | ESP8266 Pin |
| :--- | :--- | :--- |
| **LoRa Module** | TX | --- |
| **LoRa Module** | RX | --- |
| **Relay (Optional)** | IN | --- |
| **Red LED (AP Mode)** | Anode (+) | --- |
| **Green LED (WiFi OK)** | Anode (+) | --- |
| **Orange LED (Reserved)** | Anode (+) | --- |
| **Config Button** | Signal | --- ( Active LOW) |

> **Note:** Ensure both LoRa modules are pre-configured to the **same RF channel/frequency** and **9600 bps UART baud rate**.

---
