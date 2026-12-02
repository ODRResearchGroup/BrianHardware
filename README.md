# BRIAN Hardware Firmware

Firmware for the BRIAN e-nose hardware platform (ESP32 + MEMS gas sensors + BME680), built with PlatformIO.

## Getting Started: Using the Hardware with Existing Data Viewers

<img src="https://github.com/user-attachments/assets/94a2b5df-399c-4010-9e0d-b9c586ea3b50" alt="Getting Started" />
<p><em>Reference e-nose test-rig setup used for commissioning and data collection.</em></p>

### Connect a Data Viewer

You can view live sensor data from the **Web interface (GitHub Pages live site)**: https://odrresearchgroup.github.io/BrianWeb/

Code for the web interface and the mobile app under development is available at:

- **Mobile app**: [BrianReactNative](https://github.com/ODRResearchGroup/BrianReactNative)
- **Web interface repo**: [BrianWeb](https://github.com/ODRResearchGroup/BrianWeb)

The firmware publishes data over BLE notifications (including MEMS gas channels and BME680 environmental channels), and the device advertises as `BRIAN`.

### Sensor Handling and Care

- Handle sensor PCBs by the edges only; do not touch sensor caps/membranes.
- Avoid liquid exposure, condensation, dust, and direct contact with adhesives or oils.
- Avoid silicone vapors, solvent fumes, or corrosive gases during storage and non-test operation.
- Keep the enclosure clean and dry; use filtered ambient air for idle/baseline periods.
- Avoid unnecessary power cycling; heater-based MEMS sensors are more stable when run in consistent conditions.
- After high-concentration exposure, allow recovery time in clean air before collecting baseline/reference data.

### Burn-in and Warm-up

- **Initial burn-in (new rig or replaced sensors):** run continuously in clean, well-ventilated air for **24-48 hours** before calibration/measurement campaigns.
- **Session warm-up:** allow at least **30-60 minutes** after power-on before recording critical measurements.
- Track baseline drift during burn-in/warm-up and start formal runs only after readings stabilize.

### Power Requirements and Recommendations

- **USB operation (recommended for bench/testing):**
  - Use the carrier board USB-C input with a stable **5 V** source.
  - Prefer a supply capable of **>=1 A** to avoid brownouts during BLE + sensor operation.
- **Battery operation (field/portable):**
  - Use a protected **3.7 V LiPo/Li-Ion (JST PH 2-pin)** pack (project reference battery: 4400 mAh).
  - Charge via the carrier board charger (MCP73831, up to 450 mA).
- For burn-in and first commissioning, prefer wired USB power over battery to keep supply conditions stable.

### Troubleshooting Checklist

- Firmware flashed and serial output healthy
- All expected sensors detected
- BLE device `BRIAN` visible
- Burn-in/warm-up complete
- Baseline in clean air recorded

## Developing the Hardware/Firmware

### Prerequisites

- [PlatformIO Core](https://docs.platformio.org/en/latest/core/installation/index.html)
- USB-C data cable for the SparkFun MicroMod Data Logging Carrier Board
- Stable bench USB power source (**5 V, >=1 A recommended**) for commissioning and burn-in

### Hardware Setup (Test Rig)

1. Confirm the processor board is fully seated in the MicroMod carrier.
2. Confirm sensor boards are connected to I2C and powered.
3. Confirm BME680 (Qwiic) is connected.
4. Place the device in the enclosure/test fixture shown in the Getting Started image above.
5. Ensure inlet/outlet airflow paths are open and unobstructed.
6. Power on and verify startup logs:
   - ADS boards detected at `0x48`, `0x49`, `0x4A`
   - BME680 detected at `0x77` (or fallback `0x76`)

### Build and Flash Firmware

```bash
pio run
```

```bash
pio run -t upload
```

### Open Serial Monitor

```bash
pio device monitor -b 115200
```

### Development Guidelines

- Keep changes focused and small per PR.
- Preserve BLE UUID compatibility unless there is a coordinated app/web change.
- Verify behavior on hardware after firmware changes (sensor detection, BLE connect/notify, data cadence).
- Update documentation when changing sensor mapping, BLE characteristics, or wiring assumptions.
- Follow existing PlatformIO project structure (`src/`, `include/`, `lib/`, `test/`).

### Hardware Documentation

See the hardware docs in [`hardware/`](./hardware):

- [Hardware Overview (V1)](./hardware/README.md)
- [V2 Design Plans](./hardware/V2_design.md)
- [Heater Power Architecture](./hardware/heater_power.md)
- [PCB Layout Feedback (2026-07-14)](./hardware/pcb_layout_feedback_2026-07-14.md)

### Repository Layout

- `src/` — firmware source code
- `include/` — headers
- `lib/` — private libraries
- `test/` — PlatformIO tests
- `hardware/` — hardware notes and design documents

### BLE Profile (Quick Reference)

- Device name: `BRIAN`
- Standard service: Environmental Sensing Service (`0x181A`)
- Custom service: `de664a17-7db4-449f-97ba-5514e19a9d94`
- Gas frame characteristic (notify, custom service):
  `9f4c8f2b-5e0a-4b8e-9f0d-6d9a1c2e7b34` — fixed 58-byte binary frame every
  5 seconds. The 8-byte header is `u8 version`, `u8 flags`, `u16 cycle`, and
  `u32 timestamp`, all little-endian. It is followed by a `u16` presence mask
  and 12 little-endian float32 slots: HCHO, CH4, VOC, Odor, EtOH, H2S, NO2,
  NH3, CO, Smoke, H2, and unused ADS3 A3. Missing slots are NaN and have a
  cleared mask bit. Bit 0 of flags means the timestamp is Unix time; otherwise
  it is uptime seconds.
- Environmental frame characteristic (notify, custom service):
  `c2d7a8e1-7f34-4d6b-9a02-1b5e8c4f6d70` — fixed 29-byte binary frame with the
  same header, followed by a `u8` presence mask and float32 values in this
  order: temperature (C), pressure (hPa), humidity (%), BME680 gas resistance
  (ohms), and altitude (m). The gas frame requires a negotiated MTU of at least
  61 bytes; when that is unavailable, the device sends the legacy per-sensor
  notifications instead. Gas and environmental frames from one cycle share the
  same cycle counter.
- Battery remains on the standard Battery Service (`0x180F` / `0x2A19`) and
  notifies only when the percentage changes. Board status remains the
  read-only characteristic below. Legacy per-sensor characteristics remain
  readable and notify as the low-MTU fallback.
- Time sync characteristic (write): `a1b2c3d4-e5f6-4a5b-8c9d-0e1f2a3b4c5d`
- Board status characteristic (read, custom service): `407fd299-d6ed-45ed-ab21-437f101c8acd` — 1-byte bitmask, bit 0/1/2 = ADS1/ADS2/ADS3 detected, bit 3 = BME680 detected, captured once at boot

### Troubleshooting

- **`ADS1115 not found` in logs:** check I2C wiring, addresses (`0x48`, `0x49`, `0x4A`), and power rails.
- **No BLE notifications:** confirm the client enabled notifications (CCCD) after connecting.
- **`BME680 not found`:** confirm Qwiic/I2C wiring and address (`0x77`, fallback `0x76`).
