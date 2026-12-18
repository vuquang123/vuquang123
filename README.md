# Hi, I'm Vu Duc Quang 👋

**Electronics & Telecommunications Student @ VNU-HCM University of Science (HCMUS)**  
Focused on **Embedded Firmware**, **Wireless / BLE IoT**, **Digital RTL Design**, and **Hardware–Software Integration**.

---

## Core Technical Skills

| Domain | Technologies & Experience |
| :--- | :--- |
| **MCUs & Hardware** | Silicon Labs `EFR32xG21`, `ESP32` / `ESP32-WROOM-32E`, `STM32F103`, `Verilog HDL` (RTL & Testbench), `AHT20` (`I2C`), `DS18B20` (`1-Wire`), `sEMG` Biofeedback |
| **Protocols & Buses** | `BLE` (Legacy Advertising / 31-Byte Manufacturer Data), `UART` (Framed `@PAYLOAD*CRC16`), `I2C`, `SPI`, `1-Wire` |
| **Software & Apps** | `Embedded C99` (Non-blocking FSM, `NVM3`), `Win32 C` (`GDI`, `WinHTTP`, `SQLite WAL`), `Flutter / Dart`, `React / TypeScript` |
| **Toolchains & Cloud** | `Simplicity Studio 5`, `ESP-IDF`, `MinGW-w64 GCC`, `GitHub Actions CI/CD`, `Supabase` (`PostgreSQL` + `RLS`) |

---

## Featured Projects

| Project | Architecture & Stack | Engineering Highlights |
| :--- | :--- | :--- |
| [**efr32-ble-telemetry-ips**](https://github.com/vuquang123/efr32-ble-telemetry-ips) | `EFR32xG21` • `Embedded C99` • `Win32 C` • `SQLite WAL` • `Flutter` • `Supabase` | Multi-node sensor telemetry (`AHT20` + `DS18B20`), atomic `< 65 µs` 1-Wire, idempotent cloud sync, and 3-beacon BLE RSSI indoor localization (`Hampel → 1D Kalman → OneEuro2D`).<br/>[![C CI](https://github.com/vuquang123/efr32-ble-telemetry-ips/actions/workflows/ci_c_tests.yml/badge.svg)](https://github.com/vuquang123/efr32-ble-telemetry-ips/actions/workflows/ci_c_tests.yml) [![Flutter CI](https://github.com/vuquang123/efr32-ble-telemetry-ips/actions/workflows/build_ble_apk.yml/badge.svg)](https://github.com/vuquang123/efr32-ble-telemetry-ips/actions/workflows/build_ble_apk.yml) |
| [**SmartHome_BLE_Remote**](https://github.com/vuquang123/SmartHome_BLE_Remote) | `Android` • `ESP32 (ESP-IDF)` • `STM32F103` • `BLE` • `UART` | Multi-MCU control pipeline: Android BLE Advertising → ESP32 gateway → `UART 115200 8N1` (`ACK/NACK`) → STM32 Relay, PWM & Servo SG90. |
| [**smart-semg-trainer**](https://github.com/vuquang123/smart-semg-trainer) | `ESP32-WROOM-32E` • `sEMG` • `Embedded C` • `React` • `TypeScript` | Real-time single-channel surface EMG biofeedback hardware & PWA for contraction counting, DSP monitoring, and training data export. |
| [**alu_8bit**](https://github.com/vuquang123/alu_8bit) | `Verilog HDL` • `RTL` • `Testbench` | Modular 8-bit ALU (`ADD`, `SUB`, Logic, Shift) with combinational flag generation (`zero`, `carry`, `overflow`, `negative`) and self-contained testbench. |
| [**CSMA-CA**](https://github.com/vuquang123/CSMA-CA) | `React` • `TypeScript/Vite` • `Recharts` • `Mermaid` | Interactive IEEE 802.11 CSMA/CA network simulator visualizing `DIFS`/`SIFS`/`ACK`, binary exponential backoff, sliding-window Goodput, and Collision Rate. |

---

## Connect

- **LinkedIn:** [linkedin.com/in/quang-vũ-71506036a](https://www.linkedin.com/in/quang-v%C5%A9-71506036a)
- **GitHub:** [github.com/vuquang123](https://github.com/vuquang123)
