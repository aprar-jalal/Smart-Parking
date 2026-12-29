# Smart University Parking System

A small smart car park built with an ESP32: ultrasonic sensors detect free spots, an RFID gate lets in only
approved cards, and a website shows everything live. It runs in the **Wokwi simulator** and on a **real ESP32**.

IoT group project, An-Najah National University

**Team:** Saja Dwaikat · Hana Izzadeen · Aprar Jalal · Jana Jawabreh

| Live website | Real model |
|---|---|
| ![Live page with the 3D parking lot](docs/images/website-live.jpg) | ![Desk model with two toy cars and red lights](docs/images/real-model.jpg) |

```
HC-SR04 sensors ┐                                        ┌─► Node-RED ─► PostgreSQL
RFID + servo    ├─ ESP32 ──MQTT──► Mosquitto (1883/9001) ┤      ▲ gate decision, web API
RGB LEDs        ┘     │                                  └─► Website (React, 3D live page)
                      └────HTTP──► ThingSpeak (charts and history)
```

## Architecture

![Five-layer architecture](docs/images/architecture.png)

## What it does

- Shows each spot as free (green LED) or occupied (red LED)
- Opens the gate only for an approved card, only when a spot is free, and never twice for the same person
- Saves every event and shows a dashboard, a live 3D page and analytics
- Detects a **broken sensor** ("Sensor fault" on the website) and an **offline ESP32** (MQTT Last Will)
- Keeps working without Wi-Fi, broker or server: the ESP32 then decides with its own card list

## Contents

1. [Install](#1-install-one-time)
2. [Configure](#2-configure-one-time)
3. [Run](#3-run-every-time-in-this-order)
4. [Demo](#4-demo)
5. [Test results](#5-test-results)
6. [Screenshots](#6-screenshots)

## 1. Install (one time)

Download the project first (after Git is installed):

```powershell
git clone https://github.com/aprar-jalal/Smart-Parking.git
cd Smart-Parking
```

Programs:

```powershell
winget install Microsoft.VisualStudioCode
winget install EclipseFoundation.Mosquitto
winget install OpenJS.NodeJS.LTS
winget install Git.Git
code --install-extension platformio.platformio-ide
code --install-extension wokwi.wokwi-vscode
npm install -g node-red
```

Also install **PostgreSQL** (with pgAdmin) from <https://www.postgresql.org/download/>.
Start `node-red` once, stop it with `Ctrl+C`, then add the two extra packages:

```powershell
cd "$HOME\.node-red"
npm install @flowfuse/node-red-dashboard node-red-contrib-postgresql
```

Wokwi needs a free license: in VS Code press `F1` → **Wokwi: Request a new License**.

## 2. Configure (one time)

1. **Secrets:** copy `src/secrets.example.h` to `src/secrets.h` and fill in the Wi-Fi name and password, the laptop's IP
   and the ThingSpeak write key. `secrets.h` is never uploaded to GitHub.
2. **ThingSpeak:** create a channel with field 1 = P1 status, field 2 = P2 status, field 4 = P1 distance,
   field 5 = P2 distance (status: 1 = occupied, 0 = free, -1 = sensor fault). Copy its *Write API Key* into `secrets.h`.
3. **Database:** in pgAdmin create a database `SmartParking`, then run `schema.sql` and `schema-update.sql` in the Query Tool.
   Set a password for the role `parking`.
4. **Node-RED:** start it (step 3.2 below), open the PostgreSQL configuration node, enter the user `parking` and its password, Deploy.
5. **Website:** `cd web`, then `npm install`.

## 3. Run (every time, in this order)

1. **Broker:** right-click `start-broker.bat` → *Run as administrator*
2. **Node-RED:** double-click `start-node-red.bat` (editor <http://localhost:1880>, dashboard <http://localhost:1880/dashboard>)
3. **Website:** `cd web` and `npm run dev`, then open <http://localhost:5173>
   (phone on the same Wi-Fi: `npm run dev -- --host` and open the network address it prints)
4. **ESP32**, one of the two:

| | Simulator (Wokwi) | Real board |
|---|---|---|
| Environment in the VS Code status bar | **`env:esp32dev`** | **`env:real`** |
| Build | `Ctrl+Alt+B` | - |
| Start | open `diagram.json`, `F1` → *Wokwi: Start Simulator* | `Ctrl+Alt+U` (upload, COM5) |
| Occupied when | distance ≤ 100 cm | distance ≤ 10 cm |

## 4. Demo

1. Create an account on the website. **The first account is the administrator.** Create a second one and approve it on *Users*.
2. On *Users*, link a card to the second account. In Wokwi the blue card is `01:02:03:04`.
3. Tap the card: the gate opens for 5 seconds and a car drives in on the live page.
4. Move the P1 distance below 100 cm: LED red, "Parked in P1".
5. Tap the same card again: refused, "Already inside".
6. Move the distance back above 100 cm: the spot is free again.

## 5. Test results

Results of a software test on 29 December 2026: the real firmware ran with simulated sensors, card reader and servo,
together with Node-RED, an MQTT broker, PostgreSQL and the website. TC-08 also gives the result on the real model.

| ID | Test | Expected | Actual |
|---|---|---|---|
| TC-01 | Normal state | both LEDs green, "2 of 2 spots free" | as expected |
| TC-02 | Car parks | LED red, P1 occupied, ThingSpeak field 1 = 1 | LED red after 0.7 s, "Occupied", field 1 sent as 1 |
| TC-03 | Car leaves | LED green, spot free again | LED green after 1.1 s |
| TC-04 | Approved card | gate opens, closes after about 5 s | opened after 0.7 s, closed 5.7 s later |
| TC-05 | Same card twice | gate stays closed, "Already inside" | as expected |
| TC-06 | Unknown card | gate stays closed, "Card refused" | as expected |
| TC-07 | Lot full | gate stays closed, "Lot full" | as expected |
| TC-08 | Broken sensor | "Sensor fault", not counted as free; the LED of the model stays green | model: fault shown, LED green; software test: fault after 1.2 s |
| TC-09 | ESP32 offline | "Sensors offline", last known state only | as expected, live again 0.5 s after the restart |

## 6. Screenshots

| Analytics (administrator, sample data) | Sensor fault (sample data) |
|---|---|
| ![Analytics page](docs/images/website-analytics.jpg) | ![Live page with a sensor fault on P2](docs/images/website-sensor-fault.jpg) |

| Node-RED flow | Node-RED dashboard |
|---|---|
| ![Node-RED flow Smart Parking](docs/images/node-red-flow.png) | ![Dashboard with the free spots](docs/images/node-red-dashboard.png) |

**Wokwi circuit**

![Circuit of the simulation](docs/images/wokwi-circuit.png)

## MQTT topics (after `najah/parking/A`)

| Topic | From | Content |
|---|---|---|
| `/P1`, `/P2` | ESP32 | `{"status":"occupied","distance":5.2}`: `occupied`, `free` or `unknown` (sensor fault), retained |
| `/gate` | ESP32 | `opened`, `closed`, `denied`, `full`, `inside` |
| `/device` | ESP32 / broker | `online`, `offline` (Last Will), retained |
| `/gate/request` | ESP32 | `{"uid":"01:02:03:04","free":1}` |
| `/gate/decision` | Node-RED | `open`, `denied`, `full`, `inside` |

## Pins

| Part | Pins |
|---|---|
| P1 sensor | TRIG 19, ECHO 21 |
| P2 sensor | TRIG 5, ECHO 18 |
| P1 LED | red 25, green 26 (swapped in code on the real board) |
| P2 LED | red 32, green 33 (swapped in code on the real board) |
| RFID (MFRC522, 3.3 V) | SDA 4, SCK 16, MISO 17, MOSI 23, RST 27 |
| Servo (gate) | PWM 13 |

On the real board each ECHO line needs a voltage divider (1 kΩ in series, 2 kΩ to GND), because ECHO gives 5 V.

## Files

| File | Purpose |
|---|---|
| `src/main.cpp` | ESP32 firmware |
| `diagram.json`, `wokwi.toml` | Wokwi circuit and firmware path |
| `platformio.ini` | the two builds and the libraries |
| `flows.json` | Node-RED flows: *Smart Parking* and *Website API* |
| `schema.sql`, `schema-update.sql`, `assign-real-cards.sql` | database |
| `web/` | React website (see `web/README.md`) |
| `hardware-tests/` | small test programs for single parts |
| `docs/images/` | pictures in this README |
| `subscriber.py`, `watch-messages.bat` | print the MQTT messages |
| `node-red-*.json` | older or partial exports of the flows; `flows.json` is the current one |

## Troubleshooting

| Problem | Fix |
|---|---|
| Wokwi does not start or shows old behaviour | build `env:esp32dev` first; `env:real` is a different build |
| `MQTT failed, state = -2` | start the broker; allow `mosquitto.exe` in the firewall; run `setup-real-wifi.bat` if the laptop's IP changed |
| `Brownout detector was triggered`, the board keeps restarting | not enough power: give the servo its own 5 V supply with a shared GND |
| Port 1883 already in use | `net stop mosquitto` as administrator |
| Website says "Cannot reach Node-RED" | run `start-node-red.bat` |
| A change in `flows.json` has no effect | restart Node-RED |
