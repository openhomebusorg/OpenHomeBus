<p align="center">
  <img src="logo.svg" alt="OpenHomeBus Logo" width="120" />
</p>

<h1 align="center">OpenHomeBus (OHB)</h1>

<p align="center">
  <strong>An open-source, IP-native building automation bus — the modern alternative to KNX.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.1_draft-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/status-concept_%2F_pre--engineering-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/license-CERN--OHL--S_v2_%7C_MIT-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Home_Assistant-native-41BDF5?style=flat-square&logo=homeassistant&logoColor=white" />
</p>

---

## Overview

OpenHomeBus is a 4-wire bus system carrying **48 V DC power** alongside a high-speed **RS-485 differential data pair**, enabling cable runs of **up to 1 000 m** per segment. Every bus device is a first-class IP citizen — no proprietary gateways required. Designed for deep integration with **Home Assistant** while remaining protocol-agnostic.

### Key Specs

| Parameter           | Value                                        |
| ------------------- | -------------------------------------------- |
| Bus voltage         | 48 V DC (SELV)                               |
| Data rate           | 500 kbit/s (default) · 250 kbit/s · 1 Mbit/s |
| Max segment length  | 1 000 m @ 500 kbit/s                         |
| Wiring              | 4-wire (power + differential data)           |
| Topology            | Line, star, tree, or multi-segment           |
| Max nodes / segment | 64 (256 with ¼ UL transceivers)              |
| Target BOM / node   | < €5                                         |

---

## Project Status

> **Phase 1 — Core** is actively in progress.

| Area                   | Status         | Notes                                              |
| ---------------------- | -------------- | -------------------------------------------------- |
| System concept         | ✅ Complete    | Full spec document (`concept.md`)                  |
| Protocol stack design  | ✅ Complete    | IP/UDP/MQTT over RS-485; HDLC-like framing         |
| Controller schematic   | ✅ Complete    | ESP32-S3, isolated RS-485 ↔ Ethernet bridge        |
| I/O Node schematic     | ✅ Complete    | STM32G0B1, 4× DI / 4× relay (10 A)                 |
| Project website        | ✅ Complete    | Next.js 15 + Tailwind 4, interactive topology demo |
| Documentation site     | ✅ Complete    | 12+ pages covering protocol, hardware, security    |
| Reference firmware     | 🔲 Not started | —                                                  |
| PCB layout & Gerbers   | 🔲 Not started | —                                                  |
| Home Assistant add-on  | 🔲 Not started | —                                                  |
| Prototype build & test | 🔲 Not started | —                                                  |

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     HOME ASSISTANT                       │
│      MQTT  ·  OHB Add-on  ·  Auto-Discovery             │
└────────────────────────┬─────────────────────────────────┘
                         │  TCP/IP (Ethernet / Wi-Fi)
                ┌────────┴────────┐
                │  OHB Controller │   Line Master / IP Gateway
                └────────┬────────┘
                         │  4-Wire OHB Bus (48 V + RS-485)
        ┌────────────────┼───────────────────┐
   ┌────┴────┐     ┌─────┴────┐        ┌─────┴────┐
   │ Sensor  │     │ Actuator │  ...   │ Actuator │
   │  Node   │     │  Node    │        │  Node    │
   └─────────┘     └──────────┘        └──────────┘
```

---

## Repositories

The project is split across dedicated repositories under the [OpenHomeBusorg](https://github.com/openhomebusorg) organisation:

| Repository | Description |
| --- | --- |
| **[OpenHomeBus](https://github.com/openhomebusorg/OpenHomeBus)** | Meta — project overview, concept & principles (this repo) |
| **[specifications](https://github.com/openhomebusorg/specifications)** | Technical specs — protocol stack, hardware, security, software architecture |
| **[firmware](https://github.com/openhomebusorg/firmware)** | Embedded firmware — ESP32-S3 controller, STM32G0 I/O node, shared protocol library |
| **[schematics](https://github.com/openhomebusorg/schematics)** | CircuiTikZ hardware schematics for controller and I/O nodes |
| **[home-assistant-addon](https://github.com/openhomebusorg/home-assistant-addon)** | Home Assistant add-on with MQTT bridge, device registry & web dashboard |
| **[website](https://github.com/openhomebusorg/website)** | Project website — Next.js 15, Tailwind 4, interactive demos & docs |
| **[branding](https://github.com/openhomebusorg/branding)** | Logos, icons and wordmarks |

---

## Reference Hardware

### OHB Controller (Line Master)

- **MCU:** ESP32-S3 WROOM-1
- **Bus interface:** Isolated RS-485 transceiver
- **Uplink:** 100 Mbit Ethernet (RJ-45)
- **Form factor:** DIN-rail, 4 TE (72 × 90 mm)
- **Est. BOM:** ~€15

### OHB Node — Generic I/O

- **MCU:** STM32G0B1 (Cortex-M0+ @ 64 MHz)
- **Inputs:** 4× optocoupler-isolated digital inputs
- **Outputs:** 4× relay (NO/COM, 10 A @ 250 VAC)
- **Form factor:** DIN-rail, 2 TE (36 × 90 mm)
- **Est. BOM:** ~€5

---

## Getting Started

### Website (local development)

```bash
cd website
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Schematics

Schematics are authored in LaTeX (CircuiTikZ). Pre-built PDFs are included in `schematics/`.

---

## Roadmap

| Phase                   | Focus                                                             | Status         |
| ----------------------- | ----------------------------------------------------------------- | -------------- |
| **Phase 1 — Core**      | Bus spec, controller + node schematics, HA add-on, KiCad Gerbers  | 🟠 In Progress |
| **Phase 2 — Ecosystem** | Multi-segment repeater, wireless bridge, energy metering, CI/CD   | ⬜ Planned     |
| **Phase 3 — Scale**     | Multicast groups, HVAC PID, Matter bridge, certification (CE/FCC) | ⬜ Future      |

---

## License

- **Hardware:** [CERN Open Hardware Licence v2 — Strongly Reciprocal (CERN-OHL-S v2)](https://ohwr.org/cern_ohl_s_v2.txt)
- **Software & Firmware:** [MIT License](https://opensource.org/licenses/MIT)

---

<p align="center">
  <sub>OpenHomeBus — Open-Source Building Automation · Concept v0.1 · 2026</sub>
</p>
