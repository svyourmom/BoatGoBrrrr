---
description: Project continuity, safety guidelines, and repo hygiene for BoatGoBrrrr
---

# BoatGoBrrrr — Agent Instructions

## Session Continuity (`PROGRESS.md`)
This repository is often opened directly in Antigravity without access to parent-folder non-public files or prior chat history.

1. **At the start of a session:** Read `PROGRESS.md` and `hardware.md` to get current project state, active hardware faults, next steps, and open decisions.
2. **At the end of meaningful work:** Update `PROGRESS.md`:
   - Refresh **Current Status**, **Next Up**, and **Open Decisions & Unknowns** as needed.
   - Prepend a concise, dated entry under **Last Actions Log** summarizing what changed (files, bench results, CAN captures, firmware milestones).

## Repo Hygiene
- Keep secrets, credentials, Wi-Fi passwords, private keys, and personal/non-public notes **out of this repository**.

## Key Hardware & Marine Safety Invariants (see `hardware.md`)
- **Torque (Current) Control Mode only** on both Sevcon Gen4 inverters (mechanically coupled shared shaft; reverse motor direction inverted in software). Never run independent speed/RPM PID loops against each other.
- **Hardwired Physical E-Stop** must cut Sevcon keyswitch/enable (Pin 10) independently of ESP32/tablet.
- **Watchdogs required** on both WebSocket heartbeat (tablet -> ESP32) and Sevcon CAN timeout (ESP32 -> Sevcons) to zero torque immediately on loss of comms.
- **LILYGO T-CAN485:** Pull `GPIO 23` (`CAN_SE`) **LOW** to enable the `SN65HVD231` transceiver (`CAN_TX=27`, `CAN_RX=26`). Power via an **isolated** 5V/9V DC-DC converter (never direct 12V house bank).
- **Pre-tap check:** Always verify CAN-H/CAN-L resistance and voltage with a multimeter before connecting the ESP32.
