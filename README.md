<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="NeuroSense ICP Monitor Banner" src="docs/assets/banner-light.svg">
</picture>

<p align="left">
  <img src="https://img.shields.io/badge/MCUs-STM32F407%20%2B%20ESP32-1E3A8A?style=flat-square" alt="Dual MCU"/>
  <img src="https://img.shields.io/badge/Edge%20Server-Raspberry%20Pi%205%20%7C%20Flask-0EA5E9?style=flat-square" alt="Raspberry Pi 5"/>
  <img src="https://img.shields.io/badge/Telemetry-MQTT%20QoS%200%2F1%20%2B%20GPS-334155?style=flat-square" alt="MQTT Telemetry"/>
  <img src="https://img.shields.io/badge/Status-IP%20Protected%20Showcase-475569?style=flat-square" alt="IP Showcase"/>
</p>

> [!NOTE]
> **Intellectual Property Notice:** This repository serves strictly as a **public engineering & architecture showcase**. Complete STM32/ESP32 firmware, Flask backend source code, custom PCB schematics, and ear-probe CAD models remain in a private repository during ongoing development.

**NeuroSense** is a portable, **non-invasive Intracranial Pressure (ICP) monitoring system** engineered for pre-hospital ambulance care and rural clinics—detecting minute tympanic membrane (eardrum) movements via an in-ear acoustic probe to compute real-time brain pressure (`mmHg`) and `P2/P1` compliance ratios during the critical "Golden Hour."

---

## Clinical Problem & Approach

- **Invasive Gold Standard:** Clinical ICP monitoring typically requires surgical ventriculostomy (drilling into the skull), carrying high infection and hemorrhage risks and restricting quantitative ICP assessment to neurosurgical ICUs.
- **Pre-Hospital Blind Spot:** Paramedics transporting Traumatic Brain Injury (TBI) or stroke patients currently lack objective ICP waveforms and compliance metrics prior to hospital arrival.
- **Non-Invasive Tympanic Coupling:** NeuroSense leverages the anatomical fluid coupling between intracranial pressure waves and tympanic membrane micro-displacements, combining an isolated in-ear `ICP-10111` probe, dual-MCU embedded DSP, and a Raspberry Pi 5 hospital triage server.

---

## End-to-End System Architecture

```mermaid
flowchart LR
    subgraph PROBE["In-Ear Sensing (Isolated 1.8V Rail)"]
        EAR["Acoustic Ear Probe<br/>ICP-10111 + Low-Noise AFE"]
        LVL["PCA9306 Level Shifter<br/>(1.8V ↔ 3.3V I2C)"]
    end

    subgraph AMB["Ambulance Unit (Dual-MCU)"]
        STM["STM32F407VET6<br/>Digital Filtering &<br/>P1/P2/P3 Extraction"]
        ESP["ESP32-WROOM-32E<br/>25-Sample Batching &<br/>Adaptive Wi-Fi TX"]
        UI["1.8 in SPI TFT LCD +<br/>NEO-6M GPS Module"]
    end

    subgraph HOSP["Hospital Edge Server (Raspberry Pi 5)"]
        SRV["Flask + SQLite +<br/>SciPy Peak Analysis"]
        TRIAGE["Automated Triage<br/>NORM / WARN / CRIT"]
        ALERT["Multi-Tier Alerts<br/>Dashboard + GPIO LED + ntfy.sh"]
    end

    EAR --> LVL
    LVL --> STM
    STM -- "UART" --> ESP
    ESP --> UI
    ESP -- "MQTT QoS 0/1 +<br/>HTTP GPS (5s)" --> SRV
    SRV --> TRIAGE
    TRIAGE --> ALERT
```

---

## Hardware & Power Architecture

- **Isolated Analog Front-End (`1.8 V`):** Dedicated `XC6219` low-noise `1.8 V` LDO powers the `ICP-10111` ear sensor and analog front-end, bridged safely to the `3.3 V` digital domain via a `PCA9306DCUR` I2C level translator.
- **Dual-MCU Partitioning:** Offloads real-time digital filtering and `P1 / P2 / P3` pulse-morphology feature extraction to an **`STM32F407VET6`**, while an **`ESP32-WROOM-32E`** manages Wi-Fi connectivity, `NEO-6M` GPS geolocation, and local `1.8"` SPI TFT waveform rendering.
- **Ambulance-Grade Power & Failover:** Accepts `12 V DC` vehicle power via a `TPS54331DR` buck converter (`5 V`), paired with a `BQ24072RGTR` charger for seamless `3.7 V Li-Po` battery backup and an `XC6220` `3.3 V` digital LDO.

---

## Measured Telemetry & Edge Performance

| Performance Metric | Verified Result | Engineering Mechanism |
| :--- | :---: | :--- |
| **End-to-End Network Latency** | **`250 ms`** | Local Raspberry Pi 5 edge server (zero cloud hop) |
| **Telemetry Packet Loss** | **`0%`** | Hybrid **MQTT QoS 0** (waveforms) + **QoS 1** (doctor commands) |
| **Bandwidth Overhead Reduction** | **`96%`** | Edge batching: buffers 25 samples @ `40 ms` → `1 JSON packet/sec` |
| **Adaptive Wi-Fi TX Power** | **`11 – 19.5 dBm`** | Dynamic RSSI scaling (`11 dBm` strong / `15 dBm` nominal / `19.5 dBm` weak) |
| **ESP32 Free Heap RAM** | **`213.8 KB`** | Zero-fragmentation sequential JSON serialization + `WIFI_PS_MIN_MODEM` |
| **Automated Triage Threshold** | **`ICP ≥ 22 mmHg` or `P2/P1 ≥ 1.05`** | Real-time `SciPy find_peaks` morphology analysis |

---

## Multi-Tier Clinical Alerting

1. **Tier 1 — Ambulance Bedside:** Live ICP waveform, Mean/Max ICP (`mmHg`), `P2/P1` compliance ratio, GPS coordinates, and hospital readiness indicator on a `1.8"` SPI TFT display.
2. **Tier 2 — Hospital Reception Hardware:** Dedicated **Raspberry Pi 5 GPIO** high-visibility hardware alarm LED with bidirectional dashboard silence control.
3. **Tier 3 — On-Call Clinician Mobile Push:** Instant push notifications via **`ntfy.sh`** linking directly to the patient's live triage dashboard.

---

## Contact

For research collaboration or technical inquiries: **weerapurawtn9@gmail.com**
