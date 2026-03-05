# OpenHomeBus (OHB) — System Concept

**Version:** 0.1 Draft  
**Date:** 2026-03-02  
**Status:** Concept / Pre-Engineering  
**License:** Open Hardware / Open Protocol (TBD)

---

## 1. Executive Summary

OpenHomeBus (OHB) is an open-source, IP-native building automation bus system designed as a modern alternative to KNX, LON, and similar field-bus technologies. It is purpose-built for deep integration with **Home Assistant** while remaining protocol-agnostic enough for other platforms.

OHB uses a **4-wire bus** carrying **48 V DC power** alongside a high-speed **differential data pair**, enabling cable runs of **up to 1 000 m per segment** without repeaters. The protocol stack is rooted in standard IP networking, making every bus device a first-class network citizen accessible via ordinary TCP/UDP tooling.

---

## 2. Design Goals

| Priority | Goal                                                                                                 |
| -------- | ---------------------------------------------------------------------------------------------------- |
| 1        | **Long range** — ≥ 1 000 m total bus length per segment                                              |
| 2        | **IP-native** — every device has an IP address; no proprietary gateways required                     |
| 3        | **Home Assistant first** — native MQTT discovery, HA add-on for commissioning                        |
| 4        | **Simple wiring** — single 4-wire cable, free topology (line, star, tree)                            |
| 5        | **Open standard** — fully open protocol, open-source reference firmware & hardware                   |
| 6        | **Low cost** — target BOM < €5 per endpoint IC + transceiver                                         |
| 7        | **Safe voltage** — 48 V DC (SELV/PELV) — no electrician certification required in most jurisdictions |
| 8        | **Reliable** — bus-powered devices survive mains failure; deterministic medium access                |

---

## 3. System Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                        HOME ASSISTANT                                │
│   ┌──────────┐   ┌────────────┐   ┌──────────────────────────────┐   │
│   │ MQTT     │   │ OHB Add-on │   │ Auto-Discovery (MQTT/mDNS)   │   │
│   └────┬─────┘   └─────┬──────┘   └──────────────┬───────────────┘   │
│        └───────────────┼─────────────────────────┘                   │
│                        │ TCP/IP (Ethernet / Wi-Fi)                   │
└────────────────────────┼─────────────────────────────────────────────┘
                         │
                ┌────────┴────────┐
                │  OHB Controller │    (Bus Coupler / IP Gateway)
                │  (Line Master)  │    Bridges Ethernet ↔ OHB Bus
                └────────┬────────┘
                         │ 4-Wire OHB Bus
        ┌────────────────┼───────────────────┐
        │                │                   │
   ┌────┴────┐     ┌─────┴────┐        ┌─────┴────┐
   │ Sensor  │     │ Actuator │  ...   │ Actuator │
   │ Node    │     │ Node     │        │ Node     │
   └─────────┘     └──────────┘        └──────────┘
```

### 3.1 Component Roles

| Component          | Role                                                                                                                  |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **OHB Controller** | Line master; bridges Ethernet/Wi-Fi ↔ OHB bus; runs MQTT client; manages addressing, time sync, and bus arbitration   |
| **OHB Node**       | Any sensor, actuator, or input device on the bus; runs a lightweight IP stack; publishes/subscribes via MQTT over OHB |
| **Home Assistant** | User-facing automation platform; discovers OHB devices via MQTT auto-discovery                                        |

---

## 4. Physical Layer Specification

### 4.1 Cable & Wiring

| Parameter                                | Specification                                                                 |
| ---------------------------------------- | ----------------------------------------------------------------------------- |
| **Wire count**                           | **4 wires** (2 × power, 2 × data)                                             |
| **Wire 1 (Red)**                         | **V+** — 48 V DC bus supply                                                   |
| **Wire 2 (Black)**                       | **V−** / GND — power return & data reference                                  |
| **Wire 3 (Yellow)**                      | **Data A** — differential data (+)                                            |
| **Wire 4 (White)**                       | **Data B** — differential data (−)                                            |
| **Recommended cable**                    | Cat.5e UTP or 4 × 0.8 mm² twisted-pair (J-Y(St)Y 2×2×0.8), shielded preferred |
| **Characteristic impedance (data pair)** | 100 Ω ± 15 % (matches Cat.5e)                                                 |
| **Shield**                               | Optional; if present, connect to GND at **one end only**                      |

> **3-Wire Economy Mode:** For short runs (< 200 m, < 10 devices), Data B may share the GND conductor (Wire 2). This reduces noise immunity but halves data-pair wiring. Devices must auto-detect 3-wire mode on start-up.

### 4.2 Power Supply

| Parameter                            | Specification                                                |
| ------------------------------------ | ------------------------------------------------------------ |
| **Nominal voltage**                  | **48 V DC** (SELV — Safety Extra-Low Voltage)                |
| **Allowed range**                    | 36 V – 57 V DC at any point on the bus                       |
| **Minimum device operating voltage** | 24 V DC (allows for drop over long cables)                   |
| **Bus power supply rating**          | 48 V / 2.5 A (120 W) per segment (reference design)          |
| **Max power per device**             | 2 W bus-powered (higher loads require local supply)          |
| **Overcurrent protection**           | Electronic current limiting + self-resetting PTC per segment |
| **Inrush control**                   | Soft-start circuit mandatory on each node (< 100 mA inrush)  |

#### 4.2.1 Voltage Drop Budget

For a 1 000 m cable run using 0.8 mm² copper (≈ 22.5 Ω/km per conductor):

$$V_{drop} = 2 \times R_{cable} \times I_{total} = 2 \times 22.5\,\Omega \times I$$

| Scenario                  | Total Load | Drop (round-trip) | Voltage at End |
| ------------------------- | ---------- | ----------------- | -------------- |
| Light (10 nodes × 50 mA)  | 0.5 A      | 22.5 V            | 25.5 V ✓       |
| Medium (20 nodes × 50 mA) | 1.0 A      | 45.0 V            | 3.0 V ✗        |
| Medium + mid-feed         | 1.0 A      | 22.5 V (half run) | 25.5 V ✓       |

> **Design rule:** For runs > 500 m with > 10 nodes, use **mid-span power injection** or heavier gauge wire (1.5 mm²+). The controller firmware calculates and warns about voltage budgets during commissioning.

### 4.3 Data Signaling

| Parameter                 | Specification                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------- |
| **Signaling standard**    | **RS-485** (TIA/EIA-485) differential, half-duplex                                    |
| **Transceiver**           | Standard RS-485 transceiver (e.g., MAX3485, SP3485, THVD1450)                         |
| **Data rate**             | **500 kbit/s** (default) / 250 kbit/s (long-range mode) / 1 Mbit/s (short-range mode) |
| **Encoding**              | **NRZ** with byte-level framing (8N1)                                                 |
| **Max segment length**    | **1 000 m** @ 500 kbit/s; **1 200 m** @ 250 kbit/s                                    |
| **Termination**           | 120 Ω resistor at each physical end of the bus segment                                |
| **Max nodes per segment** | 64 (RS-485 standard unit loads); expandable to 256 with 1/4 unit load transceivers    |
| **Fail-safe biasing**     | Integrated in transceiver or external 560 Ω pull-up/pull-down on Data A/B             |
| **ESD protection**        | ±15 kV HBM on data lines (TVS diodes on each node)                                    |

### 4.4 Topology

```
Line (recommended for long runs):
  ╶──●──────●──────●──────●──────●──╴
     N1     N2     N3     N4     N5
     ├120Ω                       ├120Ω  (termination)

Star (via junction boxes, < 300 m stubs):
         ●N2
         │
  ●N1 ───┤─── ●N3
         │
         ●N4

Tree (combination):
  ╶──●──────┬──────●──────●──╴
     N1     │      N4     N5
            ├──●N2
            └──●N3

Multi-segment (via Controller or Repeater):
  [Segment 1] ──── [Controller/Repeater] ──── [Segment 2]
```

- **Line** topology is preferred for maximum distance.
- **Star** and **Tree** are supported; stub length must not exceed **30 m** at 500 kbit/s.
- **Segments** are bridged at the IP layer by the controller — cross-segment traffic is standard IP routing.

### 4.5 Connectors

| Location                 | Connector                                                          |
| ------------------------ | ------------------------------------------------------------------ |
| **Field wiring (nodes)** | Spring-cage or screw terminal, 4-position, pitch 3.5 mm or 5.08 mm |
| **Controller uplink**    | RJ-45 (Ethernet) + 4-position terminal (OHB bus)                   |
| **Optional inline**      | M8 4-pin circular (IP67) for outdoor/damp locations                |

---

## 5. Protocol Stack

```
┌──────────────────────────────────────┐
│  Layer 5 — Application               │
│  MQTT 3.1.1 (lightweight broker      │
│  on controller) + HA Discovery       │
├──────────────────────────────────────┤
│  Layer 4 — Transport                 │
│  OHB-TP: Lightweight UDP             │
│  (subset of UDP, 4-byte header)      │
├──────────────────────────────────────┤
│  Layer 3 — Network                   │
│  OHB-Net: IPv4 (10.OHB.x.y/16)       │
│  or IPv6 link-local                  │
├──────────────────────────────────────┤
│  Layer 2 — Data Link                 │
│  OHB-DL: HDLC-like framing,          │
│  deterministic CSMA/CA + token slot  │
├──────────────────────────────────────┤
│  Layer 1 — Physical                  │
│  RS-485, 500 kbit/s, 4-wire bus      │
└──────────────────────────────────────┘
```

### 5.1 Layer 2 — Data Link (OHB-DL)

#### Frame Format

```
┌────────┬──────┬──────┬────────┬───────────┬──────────┬─────────┬────────┐
│  FLAG  │ DEST │ SRC  │ CTRL   │  LENGTH   │ PAYLOAD  │  CRC-16 │  FLAG  │
│ 0x7E   │ 1 B  │ 1 B  │ 1 B    │  2 B      │ 0-1024 B │  2 B    │ 0x7E   │
└────────┴──────┴──────┴────────┴───────────┴──────────┴─────────┴────────┘
```

| Field   | Size         | Description                                                    |
| ------- | ------------ | -------------------------------------------------------------- |
| FLAG    | 1 byte       | Frame delimiter `0x7E`                                         |
| DEST    | 1 byte       | Destination node address (0x00 = broadcast, 0xFF = controller) |
| SRC     | 1 byte       | Source node address                                            |
| CTRL    | 1 byte       | Control field (frame type, ACK request, priority 0-3)          |
| LENGTH  | 2 bytes      | Payload length (big-endian)                                    |
| PAYLOAD | 0–1024 bytes | IP datagram or management frame                                |
| CRC-16  | 2 bytes      | CRC-16/CCITT over DEST..PAYLOAD                                |
| FLAG    | 1 byte       | Frame delimiter `0x7E`                                         |

- **Byte stuffing:** HDLC-style — `0x7E` → `0x7D 0x5E`, `0x7D` → `0x7D 0x5D` within frame body.
- **Max frame size:** 1 033 bytes (before stuffing).

#### Medium Access Control

1. **CSMA/CA** — listen before transmit; random back-off on collision (slot size = 1 bit time).
2. **Priority support** — 4 priority levels (0 = highest). Higher-priority frames have shorter back-off windows.
3. **Optional token-passing mode** — the controller can issue a poll sequence for deterministic latency (< 10 ms guaranteed cycle for up to 64 nodes).
4. **ACK mechanism** — unicast frames request link-layer ACK within 2 ms; up to 3 retries.

### 5.2 Layer 3 — Network (OHB-Net)

| Parameter              | Specification                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| **Addressing**         | IPv4 private: `10.OHB.{segment}.{node}` → `10.187.x.y/16` (OHB = 0xBB = 187)             |
| **IPv6 alternative**   | Link-local `fe80::{segment}:{node}` — auto-derived from bus address                      |
| **Address assignment** | Controller assigns via lightweight DHCP-like handshake at join time                      |
| **Routing**            | Controller acts as default gateway; inter-segment traffic routed via Ethernet backbone   |
| **Broadcast**          | `10.187.x.255` for segment-local broadcast                                               |
| **MTU**                | 1 024 bytes (no fragmentation on-bus; controller fragments/reassembles to/from Ethernet) |

### 5.3 Layer 4 — Transport (OHB-TP)

A **minimal UDP** implementation:

```
┌──────────┬──────────┬──────────┬──────────┐
│ SRC PORT │ DST PORT │  LENGTH  │ CHECKSUM │
│  2 B     │  2 B     │  2 B     │  2 B     │
└──────────┴──────────┴──────────┴──────────┘
```

- Full UDP header (8 bytes) for compatibility.
- **Well-known ports:** 1883 (MQTT), 5353 (mDNS/discovery), 4840 (OHB management).
- TCP is **not required** on the bus; the controller proxies TCP connections from the Ethernet side.

### 5.4 Layer 5 — Application

#### 5.4.1 MQTT Native

Every OHB node runs a minimal MQTT 3.1.1 client. The **OHB Controller** runs an embedded MQTT broker (e.g., Mosquitto, NanoMQ) that bridges to the main Home Assistant broker.

**Topic structure:**

```
ohb/<segment>/<node_id>/<component>/<entity>/state
ohb/<segment>/<node_id>/<component>/<entity>/set
ohb/<segment>/<node_id>/<component>/<entity>/config    ← HA Discovery
```

**Examples:**

```
ohb/1/0A/light/kitchen_ceiling/state        → {"state":"ON","brightness":180}
ohb/1/0A/light/kitchen_ceiling/set          ← {"state":"OFF"}
ohb/1/12/sensor/hallway_motion/state        → {"occupancy":true}
ohb/1/12/sensor/hallway_temperature/state   → {"temperature":21.4,"unit":"°C"}
```

#### 5.4.2 Home Assistant Auto-Discovery

Nodes publish MQTT discovery payloads on first boot and on request:

```json
{
  "name": "Kitchen Ceiling Light",
  "unique_id": "ohb_1_0A_light_kitchen_ceiling",
  "command_topic": "ohb/1/0A/light/kitchen_ceiling/set",
  "state_topic": "ohb/1/0A/light/kitchen_ceiling/state",
  "schema": "json",
  "brightness": true,
  "device": {
    "identifiers": ["ohb_1_0A"],
    "name": "OHB Switch Module 0A",
    "model": "OHB-SW4",
    "manufacturer": "OpenHomeBus",
    "via_device": "ohb_controller_1"
  }
}
```

#### 5.4.3 Device Management

| Function            | Method                                                                |
| ------------------- | --------------------------------------------------------------------- |
| **Firmware update** | OTA over MQTT (chunked binary, CRC-verified)                          |
| **Configuration**   | JSON config via MQTT management topic or Web UI on controller         |
| **Diagnostics**     | Each node reports uptime, bus voltage, signal quality, error counters |
| **Commissioning**   | Physical button on node + controller UI / HA add-on                   |

---

## 6. Addressing & Commissioning

### 6.1 Address Space

| Level         | Range   | Description                                                          |
| ------------- | ------- | -------------------------------------------------------------------- |
| **Segment**   | 1 – 254 | Physical bus segment (each controller manages one segment)           |
| **Node**      | 1 – 253 | Device address on the segment                                        |
| **Component** | String  | Functional block within a device (e.g., `light`, `switch`, `sensor`) |
| **Entity**    | String  | Individual channel (e.g., `ch1`, `kitchen_ceiling`)                  |

**Total addressable devices per installation:** 254 × 253 = **64 262 nodes**.

### 6.2 Commissioning Flow

```
1.  Device powered on → enters DISCOVERY mode (address 0x00)
2.  Device sends JOIN_REQUEST broadcast with unique 48-bit hardware ID
3.  Controller receives request, assigns a bus address (1–253)
4.  Controller sends JOIN_ACCEPT with assigned address + network config
5.  Device stores address in non-volatile memory
6.  Device publishes MQTT discovery payload to controller broker
7.  Home Assistant auto-discovers the device
8.  User names/assigns device in HA UI (or OHB commissioning add-on)
```

**Re-commissioning:** Hold device button for 5 s → factory reset → re-enters DISCOVERY mode.

---

## 7. Timing & Performance

| Metric                              | Value                                                                      |
| ----------------------------------- | -------------------------------------------------------------------------- |
| **Bit rate**                        | 500 kbit/s (default)                                                       |
| **Effective throughput**            | ~400 kbit/s (after framing overhead)                                       |
| **Minimum frame time**              | 200 µs (short status frame, 12 bytes)                                      |
| **Maximum frame time**              | 16.5 ms (full 1024-byte payload)                                           |
| **Typical light switch latency**    | < 5 ms (node-to-node, same segment)                                        |
| **Worst-case latency (token mode)** | < 15 ms (64-node segment, token cycle)                                     |
| **Sensor polling rate**             | Up to 100 Hz per device (limited by bus bandwidth sharing)                 |
| **Bus utilization target**          | < 30 % average to ensure low latency                                       |
| **Time synchronization**            | Controller broadcasts NTP-sourced time every 60 s; ±1 ms accuracy bus-wide |

---

## 8. Electrical Safety & Standards Compliance Targets

| Area                  | Target Standard                                                              |
| --------------------- | ---------------------------------------------------------------------------- |
| **Voltage safety**    | IEC 60364 SELV (< 120 V DC, < 60 V AC — 48 V DC qualifies)                   |
| **EMC emissions**     | EN 55032 Class B (residential)                                               |
| **EMC immunity**      | EN 55035                                                                     |
| **Electrical safety** | EN 62368-1 (power supply), EN 60730 (actuators)                              |
| **RS-485 compliance** | TIA/EIA-485-A                                                                |
| **Installation**      | Low-voltage wiring rules; no licensed electrician required in EU/US for SELV |

---

## 9. Reference Hardware

### 9.1 OHB Controller (Line Master)

```
┌──────────────────────────────────────────┐
│  MCU:    ESP32-S3  (or STM32H7)          │
│  RAM:    512 KB+ (MQTT broker + routing) │
│  Flash:  8 MB (firmware + config)        │
│  ETH:    W5500 or LAN8720 (100 Mbit)     │
│  RS-485: SP3485 or ISO3082 (isolated)    │
│  PSU:    48V → 3.3V DC-DC (isolated)     │
│  USB:    USB-C (debug, initial config)   │
│  Size:   4 DIN-rail units (72 mm)        │
│  Est. BOM: ~€15                          │
└──────────────────────────────────────────┘
```

### 9.2 OHB Node — Generic I/O Module

```
┌──────────────────────────────────────────┐
│  MCU:    STM32G0 / RP2040 / ESP32-C3     │
│  RAM:    64 KB+                          │
│  Flash:  256 KB+ (firmware + config)     │
│  RS-485: SP3485 (half-duplex)            │
│  PSU:    48V → 3.3V DC-DC (non-iso OK)   │
│  I/O:    4× digital in, 4× relay out     │
│          (or 4× 0-10V / PWM dimmer)      │
│  Size:   2 DIN-rail units (36 mm)        │
│  Est. BOM: ~€5                           │
└──────────────────────────────────────────┘
```

### 9.3 OHB Node — Sensor Module (Flush-Mount)

```
┌──────────────────────────────────────────┐
│  MCU:    STM32G0 / ATtiny3227            │
│  RS-485: MAX3485 (low power)             │
│  PSU:    48V → 3.3V buck (< 50 mW)       │
│  Sensors: Temp/Humidity (SHT40)          │
│           PIR motion, ambient light      │
│  Size:   Fits behind wall switch plate   │
│  Est. BOM: ~€4                           │
└──────────────────────────────────────────┘
```

---

## 10. Comparison with Existing Systems

| Feature            | **KNX TP**          | **DALI-2**     | **Modbus RTU**   | **OpenHomeBus**                 |
| ------------------ | ------------------- | -------------- | ---------------- | ------------------------------- |
| Voltage            | 29 V DC             | 16 V DC (DALI) | N/A (ext. power) | **48 V DC**                     |
| Data rate          | 9.6 kbit/s          | 2.4 kbit/s     | up to 115 kbit/s | **500 kbit/s**                  |
| Max segment length | 1 000 m             | 300 m          | 1 200 m          | **1 000 m** (1 200 m low-speed) |
| Protocol           | Proprietary         | Proprietary    | Open (serial)    | **Open, IP-native**             |
| HA integration     | Via gateway         | Via gateway    | Via gateway      | **Native MQTT**                 |
| Device cost        | €€€                 | €€             | €                | **€** (open BOM)                |
| Commissioning      | ETS (paid)          | DALI tools     | Manual           | **Free HA add-on**              |
| IP support         | KNXnet/IP (gateway) | No             | No               | **Native**                      |
| Topology           | Line/Star/Tree      | Line           | Line             | **Line/Star/Tree**              |
| Certification      | Required            | Required       | None             | **Open self-cert**              |
| Power over bus     | Yes (limited)       | Yes (limited)  | No               | **Yes (2W/node)**               |

---

## 11. Home Assistant Integration

### 11.1 OHB Add-on

A dedicated Home Assistant add-on provides:

- **Controller management** — firmware updates, segment monitoring
- **Device commissioning** — name, assign rooms, configure I/O
- **Bus diagnostics** — live bus utilization, voltage map, error log
- **Visualization** — network topology diagram auto-generated from discovery

### 11.2 MQTT Integration

OHB uses the **existing MQTT integration** in Home Assistant — no custom integration needed for basic operation. All entities appear via standard MQTT auto-discovery.

### 11.3 Blueprint Library

Pre-built HA blueprints for common OHB scenarios:

- Light control with dimming
- Blind/shutter control
- HVAC valve control
- Motion-triggered lighting
- Multi-way switching

---

## 12. Firmware Architecture

```
┌─────────────────────────────────────────┐
│               Application               │
│  (Sensor driver, actuator logic, etc.)  │
├─────────────────────────────────────────┤
│             MQTT Client                 │
│  (Connect, Publish, Subscribe)          │
├─────────────────────────────────────────┤
│           OHB-TP (UDP Lite)             │
├─────────────────────────────────────────┤
│         OHB-Net (IPv4/IPv6)             │
├─────────────────────────────────────────┤
│         OHB-DL (Framing + MAC)          │
├─────────────────────────────────────────┤
│         HAL (UART + RS-485 DE/RE)       │
├─────────────────────────────────────────┤
│         Hardware (MCU + Transceiver)    │
└─────────────────────────────────────────┘
```

- Written in **C** (bare-metal or RTOS) for maximum portability.
- Reference implementation on **Zephyr RTOS** (STM32) and **ESP-IDF** (ESP32).
- Flash footprint target: **< 128 KB** for minimal node firmware.
- RAM footprint target: **< 32 KB** for minimal node.

---

## 13. Security

| Feature               | Implementation                                                                    |
| --------------------- | --------------------------------------------------------------------------------- |
| **Bus encryption**    | AES-128-CCM per-frame encryption (optional, enabled by default)                   |
| **Authentication**    | Pre-shared key (PSK) per installation; provisioned during commissioning           |
| **Replay protection** | Monotonic frame counter + time-windowed acceptance                                |
| **Firmware signing**  | Ed25519 signature on OTA firmware images                                          |
| **Physical security** | Bus is internal wiring; physical access = building access (accepted threat model) |
| **Key storage**       | Hardware secure element (ATECC608 or MCU built-in) recommended                    |

---

## 14. Extensibility & Future Roadmap

### Phase 1 — Core (MVP)

- 4-wire bus, 48 V, RS-485 @ 500 kbit/s
- Controller with Ethernet + MQTT broker
- Switch/relay node, dimmer node, sensor node
- Home Assistant add-on for commissioning

### Phase 2 — Ecosystem

- OHB-to-OHB repeater/router for multi-segment buildings
- Wireless bridge (OHB ↔ Thread/Zigbee) for retrofit zones
- Energy metering node (CT clamp + bus-powered)
- Outdoor-rated nodes (IP67 enclosure)
- Scene controller / keypad devices

### Phase 3 — Advanced

- Bus-level multicast groups (publish once → multiple actuators)
- Deterministic real-time mode for HVAC PID loops (< 1 ms jitter)
- On-bus audio intercom (compressed voice over OHB)
- Integration with Matter protocol via controller bridge
- Power-over-bus negotiation for higher-power devices (up to 10 W)

---

## 15. Cable & Installation Guidelines

### 15.1 Recommended Cable Types

| Cable               | Cross-section    | Max Run (at 500 kbit/s) | Use Case                      |
| ------------------- | ---------------- | ----------------------- | ----------------------------- |
| J-Y(St)Y 2×2×0.8    | 0.8 mm²          | 1 000 m                 | Standard installation         |
| Cat.5e UTP          | 0.5 mm² (AWG 24) | 800 m                   | Retrofit / structured cabling |
| NYM-J 4×1.5         | 1.5 mm²          | 1 000 m+                | High power budget / long runs |
| Outdoor PE-sheathed | 0.8–1.5 mm²      | 1 000 m                 | Outdoor / direct burial       |

### 15.2 Installation Rules

1. **Separate from mains wiring** — maintain ≥ 10 cm separation from 230 V / 110 V cables.
2. **Avoid parallel runs** with high-current or VFD cables.
3. **Termination** — install 120 Ω resistors at **both physical ends** of each bus segment.
4. **Max stub length** — keep T-branches under 30 m (500 kbit/s) or 60 m (250 kbit/s).
5. **Grounding** — shield (if used) connected to PE at the **controller cabinet only**.
6. **Labeling** — mark cables as "48 V DC — OHB" per local low-voltage wiring regulations.

---

## 16. Glossary

| Term           | Definition                                                 |
| -------------- | ---------------------------------------------------------- |
| **OHB**        | OpenHomeBus                                                |
| **Segment**    | A single physical bus cable with one controller            |
| **Node**       | Any device connected to the bus                            |
| **Controller** | Line master + IP gateway + MQTT broker                     |
| **SELV**       | Safety Extra-Low Voltage (< 120 V DC)                      |
| **DIN-rail**   | Standard 35 mm mounting rail for electrical cabinets       |
| **HA**         | Home Assistant                                             |
| **DE/RE**      | Driver Enable / Receiver Enable (RS-485 direction control) |
| **CSMA/CA**    | Carrier Sense Multiple Access / Collision Avoidance        |

---

## 17. Summary of Key Specifications

| Specification         | Value                                  |
| --------------------- | -------------------------------------- |
| Bus wires             | 4 (Power+, GND, Data A, Data B)        |
| Bus voltage           | 48 V DC (36–57 V range)                |
| Power per node        | ≤ 2 W (bus-powered)                    |
| Data rate             | 500 kbit/s (default)                   |
| Max segment length    | 1 000 m                                |
| Max nodes per segment | 64 (256 with ¼ UL transceivers)        |
| Protocol              | IP-native (IPv4/IPv6 + UDP + MQTT)     |
| HA integration        | MQTT auto-discovery (zero custom code) |
| Latency (switch)      | < 5 ms typical                         |
| Commissioning         | Free, open-source tools + HA add-on    |
| Firmware              | Open-source, C, Zephyr / ESP-IDF       |
| Hardware              | Open-source reference designs          |
| Target node BOM       | < €5                                   |
| Target controller BOM | ~€15                                   |

---

_OpenHomeBus is an open community project. Contributions, feedback, and reviews are welcome._
