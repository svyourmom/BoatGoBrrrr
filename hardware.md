# Dual-PMAC Marine Propulsion System — Hardware Specification

## 1. System Overview
* **Application:** Dual-motor electric boat engine drop-in replacement with sailing hydro-regeneration.
* **Mechanical Coupling:** Two identical PMAC motors mounted on a single shared driveshaft, with one motor mounted in reverse. Both motors are mechanically locked and must spin together.
* **Control Strategy:** Both motor controllers must operate in **Torque (Current) Control Mode** (not Speed/RPM mode) so their internal PID loops do not fight each other on the shared shaft. Direction is inverted in software on the reversed motor's controller.
* **Supervisory Controller:** LILYGO T-CAN485 (ESP32) hosting a dedicated Wi-Fi Access Point and WebSocket touchscreen dashboard for a helm tablet (Start, RPM gauge, FWD/NEU/REV, adjustable sailing regen).
* **Marine Telemetry:** Hardwired integration with a Victron Cerbo GX for battery SoC/voltage, VRM logging, and NMEA 2000 chartplotter bridging.

---

## 2. Propulsion Motors (x2)
*Identified from motor housing laser etching.*

* **Manufacturer & Model:** Motenergy **ME1616 Rev-A** (Liquid-cooled IPM / Brushless PMAC)
* **Inspected Unit Serial / Date:** Serial `22.05.0070` | Date Code `220516` (May 16, 2022) | Made in Wisconsin, USA
* **Voltage Range:** 48V–96V nominal (100V–120V max)
* **Current / Power Rating (per motor):** 250A continuous (~20 kW) | 600A peak (~48 kW)
* **Magnetic Poles:** 5 pole pairs (10 magnets)
* **Rotor Position Sensor:** 5V analog Sin/Cos magnetic encoder (8-pin Metri-Pack 150 connector)
* **Temperature Sensor:** Built-in `KTY84-130` thermistor
* **Cooling:** Sealed liquid-cooled housing requiring **4–10 L/min** coolant flow

---

## 3. Motor Controllers / Inverters (x2)
*Identified from chassis barcode label. Both aft and forward controllers are identical.*

* **Manufacturer & Model:** Sevcon Gen4 Size 6 (G8055)
* **Part Number:** `634A85203`
* **Inspected Unit Details:** `Rev.C` | Date Code `1525` (Week 25, 2015) | Serial `01341560000009`
* **Voltage Rating:** 72V/80V nominal (39.1V–118V DC operating range)
* **Current Rating:** 220A continuous (60 min) | 550A peak (2 min) | 660A boost (10 sec)
* **Encoder Hardware:** Native **Sin/Cos** support (`203` suffix), plus UVW and AB incremental; programmable 5V/10V encoder supply.
* **Configuration / DCF Notes:**
  * Units are unsupported/direct-purchase (no vendor DCF support).
  * **Primary Path (No DCF edit needed):** Sniff the existing working helm display on the CAN bus using SavvyCAN/ESP32RET to record baud rate, Node IDs, and command PDOs, then have the ESP32 mimic the helm display.
  * **Secondary Path (Direct CANopen):** Bypass Sevcon DVT using raw CANopen SDOs (Access Level 4 login + Pre-Operational mode) via `canopen` (Python), `Twizy-Cfg`, or ESP32 firmware—*assuming controllers are not OEM-locked*.

---

## 4. Magnetic Sin/Cos Encoder Boards
*Identified from PCB front/back inspection.*

* **Stock PCB Markings:** `XLCBMQ V1.6` | `2015.11.27` | `兴利科技` (Xingli Technology Magnetic Encoder) | Back side marked `P46L`.
* **Circuit Architecture:**
  * 2-channel differential analog Sin/Cos magnetic encoder reading a diametric magnet on the motor shaft end.
  * Center 8-pin magnetic sensor IC flanked by symmetrical op-amp/driver stages (`R1/R2` mirroring `R16/R17`; `R8/R15` mirroring `R21/R26`).
  * Top-center SOT-223 voltage regulator with adjacent yellow tantalum filter capacitor.
  * 8-pin rectangular connector on the reverse side (VCC, GND, Sin+, Sin-, Cos+, Cos-, plus thermistor/shield pins).
* **Known Vulnerability:** The 6-pin SOT-23-6 footprint labeled **`TVS`** at the top-right is **unpopulated**, leaving the board vulnerable to power-rail transients.
  * *DIY Protection Upgrade:* Populate with a 4-line 5V ESD/TVS array (e.g., `SRV05-4`, SOT-23-6) after verifying with a multimeter that pad 2 = GND and pad 5 = 5V.
* **Mechanical Alignment Spec:** **2.5 mm – 3.0 mm** air gap between shaft magnet and sensor face; must output $\ge 2\text{ V}_{pp}$ swing over a 360° rotation.
* **Replacement / Upgrade Options:**
  * **Drop-in Bare PCB:** Motenergy 29 mm Replacement Sine-Cosine Encoder Board (apply marine conformal coating before installation).
  * **Industrial Sealed Upgrade:** RLS `RM44AC0001S10F2F96` (5V analog Sin/Cos, metal housing, moisture/EMC rated; requires mounting bracket and matching diametric magnet).
  * **Single-Encoder Fallback (Not Recommended for Redundancy):** Sevcon Gen4 cannot run PMAC sensorless. If forced to share one good encoder across both controllers, use an **active Sin/Cos buffer/splitter** (never passive Y-splicing), power the sensor from only one Sevcon, ensure zero-backlash coupling, and calibrate each Sevcon's electrical zero offset independently via oscilloscope back-EMF measurement.

---

## 5. Existing Wiring & CAN Bus Topology
*Identified from 35-pin AMPSEAL connector photos and physical trace.*

* **Bus Topology:** Standard CANopen daisy-chain:
  `Aft Sevcon (Bus End) <---> Forward Sevcon (Middle) <---> Helm Display (Bus End)`
* **35-Pin AMPSEAL Connector Observations:**
  * Only ~8–10 of 35 cavities are populated, confirming a **CAN-controlled architecture** rather than hardwired analog throttle/FNR switches.
  * **Pin Numbering Orientation** (looking at wire-entry side with latch on top and molded `24` at bottom-left):
    * Top Row: `1–12` (left to right)
    * Middle Row: `13–23` (left to right)
    * Bottom Row: `24–35` (left to right)
  * **Sevcon Gen4 Size 6 Key Pins:**
    * **CAN High:** Pin `13` (mid-row, col 1) and Pin `16` (mid-row, col 4)
    * **CAN Low:** Pin `24` (bot-row, col 1) and Pin `27` (bot-row, col 4)
    * **Internal 120 $\Omega$ Terminator:** Pin `2` (top-row, col 2) jumpered to Pin `24` on end-of-bus units
    * **Keyswitch (Full Pack Voltage!):** Pin `10`
    * **Sin/Cos & Thermistor Zone:** Right side of plug (Pins `31`, `33`, `35`, etc.)
  * **Visual Notes from Aft Controller Plug:**
    * Cavities `24–26` appear empty (pink internal seal visible).
    * Thin red and blue wires enter near column 4 (Pin `16` / Pin `27` CAN zone).
    * Green, white, and black wires populate the right side (encoder/thermistor/keyswitch zone).
* **Mandatory Multimeter Verification Before Tapping CAN:**
  * **Power OFF:** Resistance between CAN-H and CAN-L should read **~60 $\Omega$** (both ends terminated) or **~120 $\Omega$** (one end terminated).
  * **Key ON:** Voltage to battery negative (`B-`) should read **2.5V–3.5V** on CAN-H and **1.5V–2.5V** on CAN-L. *(Do not connect ESP32 if pack voltage 72V/80V is present.)*

---

## 6. Supervisory Controller (LILYGO T-CAN485)
* **MCU:** `ESP32-D0WDQ6-V3` (Dual-core, 4MB Flash)
* **Onboard CAN Transceiver (`SN65HVD231`, non-isolated):**
  * `CAN_TX`: **GPIO 27**
  * `CAN_RX`: **GPIO 26**
  * `CAN_SE` (Standby/Enable): **GPIO 23** — *Firmware MUST pull `GPIO 23` **LOW** to wake the transceiver.*
* **Onboard RS-485 Transceiver:** **GPIO 21** / **GPIO 22** (available for Cerbo GX serial bridge or BMS)
* **Storage:** Built-in MicroSD (TF) card slot.
  * *Flash Management:* Serve the tablet dashboard HTML/JS/CSS from the MicroSD card (or use a `min_spiffs` partition table) to avoid exhausting the 4MB flash with Wi-Fi + WebSockets + CANopen.
* **Power & Isolation (CRITICAL):**
  * Board input is rated **5–12V DC**. Do **not** wire directly to the boat's 12V house bank (14.4V+ charging voltage and marine transients will damage it).
  * Power via an **isolated 5V or 9V DC-DC converter** to protect the regulator and prevent ground loops through the non-isolated CAN transceiver.
* **Firmware Task Allocation:**
  * **Core 0:** Dedicated Wi-Fi Access Point (for helm tablet) + Async Web Server / WebSockets.
  * **Core 1:** CANopen RX/TX, torque/regen control logic, and safety watchdogs.

---

## 7. Victron Cerbo GX & NMEA 2000 Integration
*Design Goal: Hardwired link between propulsion and Cerbo GX (no Wi-Fi dependency so router failure never breaks telemetry). Cerbo GX stays on main boat Wi-Fi for screen sharing.*

### Option A: Native VE.Can (Venus OS v3.70+)
* Connect Sevcon CAN bus directly to a spare VE.Can port on the Cerbo GX using a cut Cat5e/Cat6 cable:
  * **RJ45 Pin 7 (White/Brown):** CAN-H
  * **RJ45 Pin 8 (Brown):** CAN-L
  * **RJ45 Pin 3:** CAN GND
* Set VE.Can profile to `CANopen E-drive` (250 or 500 kbit/s) or `VE.Can & CANopen E-drive` (250 kbit/s only, if sharing with a VE.Can inverter).
* *Hardware Caveats:* Original Cerbo GX (MK1) has only 1 VE.Can port (BMS-Can does not support E-drive). Cerbo MK2/MK3 have 2 VE.Can ports. If the Cerbo sits in the middle of a shared bus, **do not** install a blue VE.Can terminator at the Cerbo.

### Option B: Isolated RS-485 / USB Serial Bridge (Recommended for Physical Bus Isolation)
* Connect T-CAN485 RS-485 (`GPIO 21/22`) to a Cerbo GX USB port via an **isolated USB-to-RS485 converter** (or connect USB-C via an `ADuM3160` USB isolator).
* Run **Venus OS Large** with **Node-RED** on the Cerbo GX to:
  1. Ingest JSON telemetry (RPM, watts consumed/generated, temps) from the ESP32 and publish to a Victron Virtual Device (populates GX screen, VRM, and NMEA 2000).
  2. Send live battery SoC, voltage, and current back to the ESP32 for the helm tablet dashboard.

### NMEA 2000 Backbone Connection
* Connect Cerbo GX VE.Can to an NMEA 2000 Micro-C tee using a Victron VE.Can-to-NMEA 2000 cable (`ASS030520200`).
* **Pull the inline power fuse** on the cable so house/Cerbo power does not backfeed the NMEA 2000 backbone. Do not add a VE.Can terminator at the Cerbo when dropping into an already-terminated NMEA 2000 backbone.

---

## 8. Active Faults & Bench Troubleshooting Checklist

### Current Active Fault: 11 Green Flashes (One Sevcon Controller)
* **Meaning:** Encoder / motor-feedback fault.
  * `F41101` (CANopen `0x52C1`): Encoder wire-off / missing signal.
  * `F11101` / `F11105` (CANopen `0x52C5`): Encoder electrical alignment out of spec.
  * `F41102` / `F41104`: DSP overcurrent / overspeed (typically only under load).
* **Diagnostic Steps:**
  1. **Bench-test bad encoder PCB:** Power with a 5V current-limited (100mA) supply. Compare SOT-223 regulator output voltage and current draw against the known-good board.
  2. **Magnet sweep test:** Rotate a magnet 360° above the center IC while probing Sin/Cos outputs for smooth 90°-shifted voltage swings.
  3. **Check magnet gap:** Verify 2.5 mm – 3.0 mm air gap on the motor shaft.
  4. **Swap test:** Plug the known-good encoder into the 11-flash controller and cycle key power to confirm the LED turns solid green.
  5. **CAN bus capture:** Connect T-CAN485 (`ESP32RET` + `SavvyCAN`) to log the exact emergency fault code and capture working helm display commands.

---

## 9. Marine Safety Requirements (Mandatory for Firmware & Wiring)
1. **Hardwired Physical E-Stop:** Must physically cut keyswitch/enable power (Pin 10) to both Sevcons independently of the ESP32 or tablet.
2. **WebSocket Heartbeat Watchdog:** ESP32 must immediately zero throttle / drop to Neutral if the helm tablet stops sending heartbeat pings.
3. **Sevcon CAN Watchdog:** Ensure Sevcon's internal CAN timeout is active so both inverters zero torque immediately if the ESP32 hangs or loses power.
4. **Physical Docking Backup:** Strongly recommended to retain a hardwired throttle/FNR fallback in case of wet-screen glitches or Wi-Fi interference during docking.


