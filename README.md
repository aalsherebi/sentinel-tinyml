# SENTINEL tinyML

> Air-gapped anomaly detection for unmanned power substations — running on a $10 microcontroller with no network dependency.

**Language:** Python (training) + C++ / Arduino (deployment) &nbsp;|&nbsp; **Hardware:** ESP32-S3 &nbsp;|&nbsp; **ML:** Isolation Forest → TFLite

---

## The Problem

AusNet operates 200+ unmanned zone substations across Victoria. Every one communicates over DNP3 / Modbus back to a centralised SCADA system in Cremorne. If the network is severed — or the central node is compromised — every substation goes dark simultaneously. There is no on-site intelligence. The RTUs report data; they don't decide anything.

Three gaps identified in the ASD's CI Fortify directive (2025):

1. **Network dependency** — central SCADA fails exactly when an attacker severs connectivity.
2. **Single point of compromise** — one compromised master node exposes all 200+ sites at once.
3. **Response lag** — anomalies at remote substations require a technician driving 30–120 minutes.

---

## The Solution

SENTINEL places a sub-$100 node at each substation that:

- **Decides locally** — a TFLite Isolation Forest runs entirely on-chip, with no server or network required.
- **Cross-validates sensors** — five independent channels (winding temperature, load current, SF6 pressure, vibration, humidity) are checked simultaneously. A spoofed single sensor can't fool a multi-channel consistency check.
- **Has no inbound attack surface** — alerts are sent over LoRa (transmit-only, 915 MHz / AS923). SENTINEL has no IP address, no open port, and no command channel.
- **Resists physical reset** — restoring a tripped node requires a physical NFC badge swipe AND a rotating daily PIN.
- **Logs immutably** — all events are written to on-device flash, air-gapped from the network.

**Bill of materials per node: $97.**

---

## Repository Contents

| File | Description |
|---|---|
| `train_sentinel_model.py` | Training pipeline — generates `sentinel_model.h` from normal operating data |
| `PITCH_DECK_NOTES.md` | Full speaker script from the ICA Engineering IT Innovation Pitch Competition 2026 |

The Arduino sketch (`sentinel_tinyml.ino`) and hardware schematics live separately in the embedded firmware repository.

---

## How the Training Pipeline Works

`train_sentinel_model.py` does four things:

1. **Generates synthetic normal operating data** representing a typical DNP3-controlled zone substation — tap changes during business hours, switching events spaced well apart, temperatures correlated with load.

2. **Trains an Isolation Forest** tuned for microcontroller deployment:
   - `n_estimators=10` — 10 trees fit comfortably in ~10 KB of Flash on an ATmega328P.
   - `max_samples=32` — small sub-samples keep trees shallow and RAM usage minimal.
   - `contamination=0.05` — assumes 5% of training samples may be edge-cases.

3. **Runs a sanity check** — injects known-bad anomaly samples (e.g., tap to maximum position while temperature is critically high) and verifies the model scores them as anomalous.

4. **Exports a C++ header** (`sentinel_model.h`) using `micromlgen`, ready to drop into an Arduino sketch.

### Features fed to the model

| Index | Feature | Range |
|---|---|---|
| `x[0]` | `tap_position` | 1–16 |
| `x[1]` | `delta_t_seconds` | 0–3600 (seconds since last command) |
| `x[2]` | `command_type` | 0 = TAP, 1 = SW_OPEN, 2 = SW_CLOSE |
| `x[3]` | `temperature_c` | 0–120 °C |

**Before deploying on a real substation**, replace the synthetic dataset with logged data from your test rig in the same 4-column format.

---

## Setup

```bash
pip install scikit-learn micromlgen numpy
```

```bash
python train_sentinel_model.py
# Outputs: sentinel_model.h
```

Copy `sentinel_model.h` into your Arduino sketch folder, then upload `sentinel_tinyml.ino` via Arduino IDE.

---

## Live Demo Flow

1. Node is live on the bench — all five sensor channels reading normal. No server. No network.
2. Inject a false temperature reading (94 °C at 14 A load on a 22 °C ambient day — physically impossible).
3. TFLite flags the cross-channel inconsistency in **under 200 milliseconds**.
4. Relay trips. LED fires. A LoRa packet reaches the depot laptop: node ID, anomaly type, timestamp.
5. Software reset attempted — rejected. NFC badge + rotating daily PIN required for restore.

---

## Compliance Context

SENTINEL's outbound-only LoRa architecture directly satisfies the CI Fortify network isolation mandate:

- **SOCI Act 2018** — requires a Critical Infrastructure Risk Management Program for listed responsible entities.
- **CI Fortify (ASD, 2025)** — mandates isolating vital OT from all networks while maintaining critical services. SENTINEL is isolated by design.
- **ASIO Annual Threat Assessment 2025** — names active state-sponsored pre-positioning in Australian critical infrastructure (Volt Typhoon, APT40).

---

## Presented At

ICA Engineering IT Innovation Pitch Competition 2026
