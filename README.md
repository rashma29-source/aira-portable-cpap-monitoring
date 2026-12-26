# AIRA — Smart Portable CPAP Monitoring System

**Prototype Name:** AIRA — Every Breath Matters (*Apnea Insight & Regulated Airflow*)  
**Submission:** B.E. Project Phase II (7th Semester), Department of Biomedical Engineering, Rajiv Gandhi Institute of Technology (RGIT), Bengaluru (VTU), 2026–2027  
**Author:** Rashma V 

---

## Overview
AIRA is an ESP32-based embedded monitoring companion prototype for educational and research demonstrations. It coordinates optical PPG sensing, digital pressure-channel reads, I²S audio capture, RTC timestamping, OLED UI rotation, threshold-based buzzer alerts, and removable CSV data logging.

> **Scope & Disclaimer:** Educational and research prototype only — not a clinical diagnostic device or closed-loop CPAP controller. In the current revision, blower actuation, closed-loop pressure regulation, calibrated $\text{cmH}_2\text{O}$ pressure conversion, validated snore/apnea classification, and live battery-voltage measurement are not implemented (therapy and `12.0 V` battery views are UI placeholders).

---

## Report Contents
- **Full Report:** [`AIRA project report .pdf`](./AIRA%20project%20report%20.pdf) (62 pages)
- **Chapter 1 — Introduction:** OSA/PSG background, problem statement, aim, objectives, scope, significance, report organization, and contributions
- **Chapter 2 — Literature Review:** Sleep apnea, CPAP, $SpO_2$/PR, snoring, pressure, and microcontroller concepts; 11 related studies (2012–2026), comparison tables, research gap, and summary
- **Chapter 3 — System Design & Development:** Functional, hardware, software, mechanical, and power requirements; 7-unit architecture; component profiles; 3S Li-ion (11.1 V nominal / 12.6 V full) + LM2596 power design; sensor interfaces; GPIO/pin tables; circuit diagram; and interconnection summaries
- **Chapter 4 — Software & Algorithm Development:** Arduino-style C/C++ firmware architecture, `setup()`/`loop()` responsibilities, initialization sequence, sensor handling, RTC + microSD logging, and workflow diagram
- **Chapter 5 — Prototype Testing & Results:** Proposed bench validation plan (`UT-01`–`UT-12`, `IT-01`–`IT-08`, `ST-01`–`ST-10`), test-record template, and prototype photograph
- **Chapter 6 — Discussion:** Advantages and documented limitations
- **Chapter 7 — Conclusion, Future Scope & References:** Summary, roadmap, and 9 numbered references

---

## System Architecture & Firmware Flow
- **Initialization (`setup()`):** Starts Serial (`115200` baud), sets buzzer output low, brings up I²C (`400 kHz`), DS3231 RTC, microSD (VSPI with fallback speeds), OLED, HX710B baseline calibration (up to 30 startup samples), INMP441 I²S driver, and MAX30102
- **Runtime Loop (`loop()`):** Computes HX710B baseline difference, calculates I²S audio RMS, buffers 100 red/IR PPG samples for HR/$SpO_2$ estimation with validity flags, tracks a 10-second experimental low-activity rule, drives buzzer alerts on valid HR/$SpO_2$ thresholds, refreshes OLED every `~250 ms` (rotating pages every `~2.5 s`), and writes CSV rows to `/sleep_data.csv` every `~1 s`

---

## Hardware & Pin Mapping Summary
| Module / Function | Interface | Pins / Notes in Report |
| :--- | :--- | :--- |
| **MAX30102** | I²C | `GPIO21` (SDA), `GPIO22` (SCL), 3.3 V |
| **OLED (SSD1306 / SH1106)** | I²C | `GPIO21` (SDA), `GPIO22` (SCL) |
| **DS3231 RTC** | I²C | `GPIO21` (SDA), `GPIO22` (SCL), backup battery |
| **INMP441** | I²S | `GPIO25` (WS), `GPIO26` (SCK), `GPIO32` or `GPIO27` (SD)* |
| **QBM / HX710B** | Digital Serial | `GPIO13`/`GPIO16` (SCK), `GPIO27`/`GPIO34` (DOUT)* |
| **MicroSD Module** | SPI (VSPI) | `GPIO18` (SCK), `GPIO23` (MOSI), `GPIO19` (MISO), `GPIO5` (CS) |
| **Active Buzzer** | Digital Out | `GPIO4` or `GPIO33`* |

*\*Documentation note: The report contains alternate GPIO assignments across tables, text, and diagrams (e.g., buzzer `GPIO4` vs. `GPIO33`, HX710B and INMP441 pins, SSD1306 vs. SH1106 naming, and a Chapter 1.8 outline mentioning Chapters 1–9). Verify against the final firmware header.*

---

## Firmware Libraries & CSV Schema
- **Libraries:** `Wire`, `SPI`, `SD`, `RTClib`, `HX710B`, `MAX30105`, Maxim $SpO_2$ algorithm, `U8g2`, ESP32 I²S driver
- **CSV Fields (`/sleep_data.csv`):** Timestamp, pressure raw count, pressure difference, audio RMS, IR & Red readings, HR, HR-valid flag, $SpO_2$, $SpO_2$-valid flag, finger-detected flag, low-activity flag, and latest event

---

## Limitations & Future Scope
- **Current Limits:** Uncalibrated pressure counts, RMS-only audio (no snore classifier or AHI), motion/placement-sensitive PPG estimates, fixed `12.0 V` battery UI placeholder, no connected blower/PID loop, and unexecuted Chapter 5 test records
- **Planned Upgrades:** Calibrated differential/airflow sensor, filtered ML snore detection, PPG motion/SQI handling, synchronized raw logging, optional IMU/effort channel, desktop/mobile CSV viewer, and PSG-referenced validation
