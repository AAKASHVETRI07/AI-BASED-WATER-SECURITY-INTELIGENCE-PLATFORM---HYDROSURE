# 💧 HYDROSURE – AI-Based Water Security Intelligence Platform

### Smart Water Monitoring | Leak Detection | Water Quality Screening | AI-Based Risk Analysis

![Project](https://img.shields.io/badge/Project-HYDROSURE-blue)
![Domain](https://img.shields.io/badge/Domain-Water%20Security-green)
![Controller](https://img.shields.io/badge/Controller-ESP32-red)
![AI](https://img.shields.io/badge/AI-Isolation%20Forest-orange)
![Status](https://img.shields.io/badge/Status-Phase%202%20Completed-yellow)

## 📌 Project Overview

HYDROSURE is an AI-based IoT water security monitoring platform developed to address common water management problems such as tank overflow, hidden pipeline leaks, excessive water consumption and unexpected changes in water quality.

The system uses an ESP32 microcontroller integrated with multiple sensors to continuously monitor water tank levels, flow rates, temperature, Total Dissolved Solids (TDS), pH and turbidity.

Sensor readings are displayed locally, stored on a MicroSD card and uploaded to ThingSpeak for remote monitoring.

A Python-based AI analysis system processes the collected data, detects abnormal patterns using rule-based conditions and Isolation Forest, and generates a Water Security Score ranging from 0 to 100.

## 🎯 Problem Statement

Conventional automatic water tank controllers mainly focus on switching pumps ON and OFF. They do not provide comprehensive monitoring of water consumption, hidden leaks, water-quality changes or historical usage patterns.

HYDROSURE aims to address these limitations through an integrated embedded and AI-based monitoring solution.

## 💡 Key Features

- **Smart Tank Monitoring:** Measures overhead tank water levels using a waterproof ultrasonic sensor.
- **Overflow Protection:** Uses a backup float switch to identify full-tank conditions.
- **Water Usage Tracking:** Measures real-time flow rate and cumulative water consumption.
- **Leak Detection:** Identifies abnormal water flow, including potential overnight leaks.
- **Water Quality Screening:** Monitors temperature, TDS, pH and turbidity as early-warning indicators.
- **Offline Data Logging:** Stores sensor readings in CSV format using a MicroSD card during Wi-Fi interruptions.
- **Cloud Monitoring:** Uploads sensor data to ThingSpeak for remote visualization.
- **AI-Based Anomaly Detection:** Uses Isolation Forest to identify unusual combinations of sensor readings.
- **Water Security Score:** Generates an understandable risk score between 0 and 100.
- **Interactive Dashboard:** Displays readings, trends, alerts and resident feedback through Streamlit.

## 🏗️ System Architecture

HYDROSURE follows a four-layer architecture:

1. **Sensor Layer:** Collects water level, flow, temperature and water-quality readings.
2. **Embedded Controller Layer:** ESP32 processes sensor data, controls the optional demonstration pump, updates the LCD and stores readings.
3. **Cloud Layer:** ThingSpeak receives sensor data and provides online visualization.
4. **AI & Dashboard Layer:** Python processes CSV records, detects anomalies and displays water security information.

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main microcontroller |
| JSN-SR04T | Water level measurement |
| YF-S201 | Water flow measurement |
| Float Switch | Overflow backup |
| TDS Sensor | Dissolved solids indication |
| pH Sensor | Acidity/alkalinity indication |
| Turbidity Sensor | Water cloudiness indication |
| DS18B20 | Water temperature |
| 20×4 I2C LCD | Local monitoring |
| MicroSD Module | Offline data logging |
| Relay and DC Pump | Optional pump control |

## 💻 Software and Technologies

**Embedded Development**
- ESP32
- Arduino IDE
- Embedded C/C++
- Sensor interfacing
- Wi-Fi communication
- SPI and I2C

**AI and Data Processing**
- Python
- Pandas
- Scikit-learn
- Isolation Forest
- CSV-based data analysis

**Dashboard and Cloud**
- Streamlit
- ThingSpeak
- MicroSD data logging

## 🤖 AI-Based Water Security Analysis

The platform combines rule-based detection with an unsupervised machine learning algorithm.

The system identifies potential risks such as:

- Tank overflow.
- Low water reserve.
- Abnormal midnight water flow.
- Unexpected pH and turbidity changes.
- High TDS readings.
- Sensor disconnection.
- Unusual sensor-data combinations.

### Water Security Score

| Score | Status |
|---|---|
| 80–100 | Secure |
| 50–79 | Watch |
| 0–49 | Alert |

The score is calculated using predefined risk penalties and anomaly detection.

## 📊 Phase 2 Simulation Results

The Python analysis pipeline was tested using 200 simulated data records.

| Parameter | Result |
|---|---:|
| Total records processed | 200 |
| Offline records preserved | 8 |
| Records lost | 0 |
| Average Water Security Score | 95.5/100 |
| Flagged records | 29 |

The simulation covered overflow conditions, overnight leaks, unusual turbidity, high TDS, disconnected sensors and simulated Wi-Fi outages.

**Note:** These are software simulation results, not physical hardware test results.

## 🚀 Development Progress

### Phase 2 – Design and Software Development
- System architecture designed.
- ESP32 firmware developed and syntax-checked.
- Sensor interfacing and safe voltage-divider design completed.
- Python AI analysis implemented.
- Streamlit dashboard developed.
- 200-record software simulation completed.
- Bill of Materials prepared.

### Phase 3 – Planned Hardware Implementation
- Hardware procurement and circuit assembly.
- Sensor calibration and integration.
- IP65 enclosure fabrication.
- Physical tank and flow testing.
- Real-world data collection and validation.

## 🔮 Future Improvements

- Real-time cloud dashboard integration.
- Advanced water consumption prediction.
- Automated maintenance notifications.
- Multi-tank monitoring.
- Improved AI-based leak prediction.
- Deployment in homes, hostels and apartment buildings.

## 👥 Team Members

**Team Leader:** Aakash V – System Design and Embedded Firmware

**Team Members:**
- Nitish N
- Mohit V
- Nagulpranav J
- Gowsika M
- Sachin B A

**Institution:** Bannari Amman Institute of Technology

**Hackathon:** HACKSPRINT – Phase 2

**Title ID:** WS_MP_03

## ⚠️ Important Disclaimer

HYDROSURE provides preliminary water-quality screening using sensor readings. It does not detect all biological or chemical contaminants and does not certify water as safe for drinking. Laboratory testing is still necessary for potability assessment.

## 📬 Project Vision

Our vision is to develop an affordable and intelligent water security solution that helps households and institutions monitor their water resources, identify potential problems early and reduce unnecessary water wastage.

**HYDROSURE – Monitor Water. Detect Risks. Secure Every Drop.**
