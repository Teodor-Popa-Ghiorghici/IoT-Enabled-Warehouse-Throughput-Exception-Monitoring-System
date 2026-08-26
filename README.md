# 🏭 Conveyor Product Counter — ThingWorx IoT System

> **ThingWorx 9.3 + Raspberry Pi 5 + Breakbeam IR Sensor**  
> Automated product counting on an industrial conveyor line with real-time monitoring, alert detection, and web dashboard.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Hardware Requirements](#hardware-requirements)
- [ThingWorx Setup](#thingworx-setup)
- [Raspberry Pi Setup](#raspberry-pi-setup)
- [Configuration](#configuration)
- [Dashboard (Mashup)](#dashboard-mashup)
- [Services Reference](#services-reference)
- [Known Issues & Bugs](#known-issues--bugs)
- [References](#references)

---

## Project Overview

This project implements an **automated product counting system** for an industrial conveyor belt. A breakbeam infrared sensor detects each product passing through the beam. A Raspberry Pi 5 reads the sensor and sends state updates to PTC ThingWorx via REST API. ThingWorx handles all counting logic, rate calculations, blockage detection, and visualization through a responsive Mashup dashboard.

**Key capabilities:**

- Rising-edge detection (counts only on beam break, not while beam stays interrupted)
- Automatic blockage detection with system error state
- Production rate calculation (products/min, rolling average over 5 minutes)
- Property history logging with Value Stream persistence
- Full web dashboard with live charts, a data grid, and control buttons
- Start/Stop/Reset controls callable from the Mashup or via REST API

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Raspberry Pi 5                       │
│                                                         │
│  GPIO 17 ◄── Breakbeam Sensor (IR receiver)            │
│                                                         │
│  main.py polls sensor @ 100ms intervals                 │
│  On state change → PUT /Things/Conveior__Speed/         │
│                        Properties/* (beamBroken)        │
└─────────────────────────┬───────────────────────────────┘
                          │ HTTPS REST (AppKey auth)
                          ▼
┌─────────────────────────────────────────────────────────┐
│              ThingWorx Platform 9.3                     │
│                                                         │
│  Thing: Conveior__Speed                                 │
│   └── Template: speedrun template                       │
│        └── Shape: Speedrun_Shape                        │
│             ├── Properties (beamBroken, numarProduse…)  │
│             ├── Subscription: incrementare              │
│             │    └── Counts rising edge 0→1             │
│             └── Subscription: detectieBlocaj            │
│                  └── Detects beam stuck + line off      │
│                                                         │
│  Value Stream: ValueStreamSpeedrun                      │
│   └── Persists property history (PostgreSQL)            │
│                                                         │
│  Mashup: mashup speedrun                                │
│   └── Responsive dashboard UI                           │
└─────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
conveyor-product-counter/
│
├── README.md                          # This file
├── .gitignore
│
├── raspberry-pi/
│   └── main.py                        # Sensor polling + ThingWorx REST client
│
├── thingworx/
│   ├── Projects_Speedrun_Conveior.xml       # Project container
│   ├── ThingShapes_Speedrun_Shape.xml       # Properties, subscriptions, alerts
│   ├── ThingTemplates_speedrun_template.xml # Template (extends GenericThing)
│   ├── Things_Conveior__Speed.xml           # Main Thing with service logic
│   ├── Things_ValueStreamSpeedrun.xml       # Value Stream (history persistence)
│   ├── Mashups_mashup_speedrun.xml          # Dashboard UI definition
│   └── ApplicationKeys_SpeedrunKey.xml      # API key (do not share publicly)
│
└── docs/
    ├── referat_proiect.docx           # Full technical report (Romanian)
    └── fisa_laborator_tema_10.pdf     # Lab assignment brief (Romanian)
```

> **Import order for ThingWorx:** Project → ValueStream → ThingShape → ThingTemplate → Thing → Mashup

---

## Hardware Requirements

| Component | Details |
|---|---|
| **Raspberry Pi 5** | ARM Cortex-A76, 4 GB RAM; GPIO managed via RP1 chip |
| **Breakbeam IR sensor** | Emitter + receiver pair; signal on GPIO 17 |
| **Pull-up resistor** | Internal or external; sensor uses inverted logic (beam free = HIGH) |
| **Power supply** | 5V/5A for Pi 5; 3.3V/5V rail for sensor |

**GPIO pin mapping:**

| Signal | GPIO Pin |
|---|---|
| Breakbeam sensor output | GPIO 17 (digital input, pull-up) |
| *(Optional)* Status LED | GPIO 27 (digital output) |
| *(Optional)* Buzzer | GPIO 22 (digital output) |

---

## ThingWorx Setup

### Prerequisites

- ThingWorx Foundation 9.x running and accessible
- PostgreSQL persistence provider configured
- A user account with sufficient design-time permissions

### Import Steps

1. Log in to ThingWorx Composer.
2. Go to **Import/Export → Import**.
3. Import the XML files **in the following order** (dependency order matters):

```
1. Projects_Speedrun_Conveior.xml
2. Things_ValueStreamSpeedrun.xml
3. ThingShapes_Speedrun_Shape.xml
4. ThingTemplates_speedrun_template.xml
5. Things_Conveior__Speed.xml
6. Mashups_mashup_speedrun.xml
```

4. Optionally import `ApplicationKeys_SpeedrunKey.xml` — but generating a new key in ThingWorx Composer is recommended.

### What Gets Created

| Entity | Type | Purpose |
|---|---|---|
| `Speedrun Conveior` | Project | Groups all entities |
| `ValueStreamSpeedrun` | Value Stream | Persists property history to PostgreSQL |
| `Speedrun_Shape` | Thing Shape | Declares all properties, subscriptions, and alerts |
| `speedrun template` | Thing Template | Extends GenericThing, implements Speedrun_Shape |
| `Conveior__Speed` | Thing | Runtime instance with all service implementations |
| `mashup speedrun` | Mashup | Responsive web dashboard |

---

## Raspberry Pi Setup

### Install dependencies

```bash
sudo apt update && sudo apt upgrade -y
pip3 install gpiozero requests
```

### Configuration

Open `raspberry-pi/main.py` and update these constants:

```python
THINGWORX_URL = "https://<your-server>:<port>/Thingworx/Things/Conveior__Speed/Properties/*"
APP_KEY       = "<your-application-key>"
```

Also check:
```python
PIN_SENSOR          = 17     # GPIO pin for breakbeam receiver
SENSOR_POLL_INTERVAL = 0.1   # seconds between sensor reads (100 ms)
```

### Run

```bash
python3 raspberry-pi/main.py
```

The script polls the sensor every 100 ms and sends a `PUT` request to ThingWorx **only when the beam state changes**, minimising unnecessary network traffic.

### Sensor logic

The breakbeam sensor uses inverted logic via `gpiozero.Button` with `pull_up=True`:

```
sensor.is_active == True  →  beam is FREE  (circuit closed)
sensor.is_active == False →  beam BROKEN   (product passing)

beam_broken = not sensor.is_active
```

---

## Configuration

### Debounce

The Python script sends every state change immediately (no debounce on the Pi side). Debounce is handled on the ThingWorx side via the `debounceMs` property, which can be set dynamically without restarting anything.

The `incrementare` subscription on ThingWorx only counts a **rising edge** (beam goes from free → broken), so a product is counted once per passing regardless of how long the beam stays interrupted.

### Blockage detection

The `detectieBlocaj` subscription fires whenever `beamBroken` changes. If:
- `beamBroken == true` **AND** `linieActiva == false`

then `stareSistem` is set to `"EROARE"` and `mesaj` shows a warning. The state clears automatically when the beam is released.

---

## Dashboard (Mashup)

Access the Mashup in your browser:

```
https://<thingworx-host>:<port>/Thingworx/Mashups/mashup%20speedrun
```

### Displayed properties

| Widget | Property | Type |
|---|---|---|
| Value Display | `numarProduse` | Total products counted |
| LED Display | `beamValue` | Current beam state (0 / 1) |
| Value Display | `stareSistem` | ACTIV / OPRIT / EROARE |
| Value Display | `linieActiva` | true / false |
| Value Display | `rataProduse` | Products/min (5-min rolling average) |
| Value Display | `ultimaTrecere` | Timestamp of last product |
| Value Display | `produseUltimulMinut` | Products in the last 60 s |
| Value Display | `mesaj` | Latest status message |
| Line Chart | `numarProduse` history | Product count over time |
| Line Chart | `beamValue` history | Beam state (0/1) over time |
| Grid | Full property history | All logged properties |

### Control buttons

| Button | Service called | Effect |
|---|---|---|
| **Start Linie** | `StartLine` | `linieActiva = true`, `stareSistem = "ACTIV"` |
| **Stop Linie** | `StopLine` | `linieActiva = false`, `stareSistem = "OPRIT"` |
| **Reset Contor** | `ResetCounter` | Sets all counters and rates to 0 |
| **Test Senzor** | `TestSenzor` | Writes current sensor values to `mesaj` |

The dashboard **auto-refreshes every 1 second** via the `autorefresh-68` widget.

---

## Services Reference

All services are implemented on `Conveior__Speed` (Things):

| Service | Returns | Description |
|---|---|---|
| `IncrementCounter` | NUMBER | Increments `numarProduse`, updates `ultimaTrecere`, calls `CalculeazaRata` |
| `ResetCounter` | BOOLEAN | Resets `numarProduse`, `produseUltimulMinut`, `rataProduse` to 0 |
| `StartLine` | BOOLEAN | Sets `linieActiva = true`, `stareSistem = "ACTIV"` |
| `StopLine` | BOOLEAN | Sets `linieActiva = false`, `stareSistem = "OPRIT"` |
| `CalculeazaRata` | NUMBER | Queries property history for last 1 min and 5 min to compute rates |
| `TestSenzor` | BOOLEAN | Writes debug info to `mesaj`; returns current `beamBroken` |

---

## Known Issues & Bugs

### Bug in `main.py` — dunder name mangling

The source file `cod-siiot.txt` (and therefore `main.py`) has a formatting issue where `__name__` and `__main__` are rendered with single underscores. The corrected lines should read:

```python
# Line ~18 — was: log = logging.getLogger(_name_)
log = logging.getLogger(__name__)

# Last lines — was: if _name_ == "_main_":
if __name__ == "__main__":
    main()
```

### `CalculeazaRata` — typo in parameter name

In the 5-minute history query inside `CalculeazaRata`, the parameter key is `endDate` but should be `endTime` to match the ThingWorx `QueryPropertyHistory` API:

```javascript
// Current (incorrect):
var params5m = { ..., endDate: acum, ... };

// Should be:
var params5m = { ..., endTime: acum, ... };
```

### SSL verification disabled on Raspberry Pi

`verify=False` is set in the `requests.put()` call, which suppresses SSL certificate warnings. This is acceptable for a lab environment with a self-signed certificate but should be replaced with a proper CA bundle in production.

---

## References

- [PTC ThingWorx Documentation](https://developer.thingworx.com/)
- [gpiozero Documentation](https://gpiozero.readthedocs.io/)
- [Raspberry Pi GPIO Pinout](https://pinout.xyz/)
- [Adafruit Breakbeam Sensor Guide](https://learn.adafruit.com/ir-breakbeam-sensors)
- [Flask Documentation](https://flask.palletsprojects.com/) *(used in extended version)*

---

*Project by: Teodor Popa-Ghiorghici — ThingWorx 9.3 build b2636*
