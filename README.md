# ElderAid 🩺⌚

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Hardware: Open Source](https://img.shields.io/badge/Hardware-ESP32%20%7C%20Arduino-green.svg)](#hardware--bom)
[![Status: Active Prototype](https://img.shields.io/badge/Status-Active%20Prototype-orange.svg)](#roadmap)

**ElderAid** is an affordable, open-source wearable health-monitoring and emergency fall-detection bracelet designed for elderly people who live alone or spend long hours without supervision. 

> Commercial medical alert devices often require expensive proprietary hardware and recurring monthly subscriptions that are out of reach for many families—especially in developing regions. ElderAid solves this by providing a fully reproducible, subscription-free alternative built with accessible off-the-shelf components.

---

## 🎯 Origin & Impact

ElderAid was originally designed and built for my grandmother in Kazakhstan to monitor her safety and notify caregivers instantly in case of an emergency while she was home alone. The prototype's practical viability and social impact were validated by winning **2nd Place out of 16 projects at a National Business Plan Competition**.

As an Electrical Engineering student at UNIST, my goal is to evolve ElderAid from a working prototype into a reliable, power-efficient, open-hardware platform that makers, students, and families worldwide can build, customize, and deploy for their own loved ones.

---

## ✨ Key Features

- **Automated Fall Detection:** Uses a 6-axis motion sensor (`MPU6050`) to detect sudden acceleration spikes and orientation changes characteristic of falls.
- **Instant Cellular Alerts:** Sends automated emergency SMS notifications directly to a designated caregiver's phone via GSM/LTE (`SIM800L` / `A7672S`)—no smartphone pairing or Wi-Fi required.
- **Low-Power Architecture:** Built on `ESP32`/`Arduino` with deep-sleep routines in active development to maximize battery life on a wearable form factor.
- **Subscription-Free:** Zero cloud lock-in or recurring service fees—only a standard local SIM card is needed.

---

## 🛠️ Hardware & BOM (Bill of Materials)

| Component | Recommended Model | Purpose |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32-DevKitC-32 / Arduino | Core processing & power management |
| **Motion Sensor** | MPU6050 (GY-521) | 3-axis accelerometer & gyroscope for fall detection |
| **Cellular Module** | SIM800L or A7672S | Emergency SMS/call transmission |
| **Power Supply** | Li-Po Battery (3.7V) + TP4056 | Rechargeable portable power |

---

## 📁 Repository Structure

```text
ElderAid/
├── firmware/          # C++ / Arduino IDE source code for ESP32 & sensors
├── hardware/          # Wiring diagrams, schematics, and BOM notes
├── docs/              # Testing logs, calibration guides, and assembly steps
├── LICENSE            # MIT Open Source License
└── README.md
