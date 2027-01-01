# BoatGoBrrrr — Project Progress & Last Actions

> **Note:** This file lives in the public/synced repository so Antigravity (and contributors) have full continuity when working directly on `BoatGoBrrrr` without access to local non-public files. **Never store secrets, credentials, Wi-Fi passwords, or private files here.**

## Current Status
- **Phase:** Hardware discovery & bench diagnostics (pre-firmware).
- **Hardware documented:** Full baseline hardware spec added in [hardware.md](hardware.md) covering dual Motenergy ME1616 Rev-A motors, dual Sevcon Gen4 Size 6 (`634A85203`) inverters, Xingli `XLCBMQ V1.6` Sin/Cos encoder boards, 35-pin AMPSEAL CAN topology, LILYGO T-CAN485 (ESP32), Victron Cerbo GX / NMEA 2000 options, and marine safety requirements.
- **Active Fault:** One Sevcon controller is flashing **11 green flashes** (encoder / motor-feedback fault — likely `F41101` wire-off or `F11101`/`F11105` alignment).

## Next Up
1. **Resolve 11-flash encoder fault** (see [hardware.md §8](hardware.md#8-active-faults--bench-troubleshooting-checklist)):
   - Bench-test suspect `XLCBMQ V1.6` encoder board at 5V (100mA limit) vs. known-good board.
   - Perform magnet sweep test (verify smooth 90°-shifted Sin/Cos ≥ 2 Vpp) and check 2.5–3.0 mm shaft air gap.
   - Swap known-good encoder onto the faulting Sevcon to confirm LED turns solid green.
2. **Verify CAN bus wiring with multimeter** (power off: ~60 Ω or ~120 Ω between CAN-H/CAN-L; key on: 2.5–3.5V CAN-H / 1.5–2.5V CAN-L — confirm no 72V/80V pack voltage before connecting ESP32).
3. **Sniff live CAN bus** with LILYGO T-CAN485 (`ESP32RET` + `SavvyCAN`) to capture baud rate, Node IDs, active fault code, and existing helm display command PDOs.
4. **Scaffold ESP32 firmware & helm dashboard** once CAN protocol details are captured.

## Open Decisions & Unknowns
- **Sevcon CAN protocol / lock state:** Confirm baud rate, Node IDs, PDO map, and whether controllers are OEM-locked or accept direct CANopen SDO config (Access Level 4).
- **Encoder path:** Repair/upgrade `XLCBMQ V1.6` (populate `SRV05-4` TVS + conformal coat), drop-in Motenergy 29 mm replacement PCB, or sealed RLS `RM44AC0001S10F2F96`.
- **Cerbo GX telemetry bridge:** Option A (native VE.Can `CANopen E-drive`) vs. Option B (isolated RS-485/USB serial bridge + Venus OS Large Node-RED — currently recommended for bus isolation).
- **Helm docking backup:** Decide physical fallback wiring for throttle/FNR alongside the tablet WebSocket dashboard.

## Last Actions Log

### 2027-01-01
- Committed and pushed [hardware.md](hardware.md) (initial dual-PMAC propulsion hardware specification) to `main`.
- Added [PROGRESS.md](PROGRESS.md) to track project status, next steps, open decisions, and session handoffs inside the repo.
- Added [AGENTS.md](AGENTS.md) so Antigravity automatically reads and updates `PROGRESS.md` when opened directly on this repository.
