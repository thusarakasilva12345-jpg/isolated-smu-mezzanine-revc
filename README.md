# Isolated 4-Quadrant SMU Mezzanine (Rev C)

A single-channel **galvanically isolated, 4-quadrant Source-Measure Unit (SMU) mezzanine** designed in **KiCad 10**, featuring programmable Force-Voltage / Force-Current (FV/FI) operation, Kelvin sensing, bidirectional hardware compliance limiting, OVP/UVP latching protection, and built-in fault injection.

![Top and Bottom PCB 3D Render](docs/pcb_top_bottom.png)

---

## Key Highlights

| Parameter | Specification |
|---|---|
| **Architecture** | Single-channel 4-quadrant FV/FI isolated SMU mezzanine |
| **Board Size** | `120 × 80 mm` (`4.72 × 3.15 in`) |
| **Stackup** | 4-layer (`F.Cu` / `In1.Cu` split ground / `In2.Cu` power / `B.Cu`) |
| **Assembly Style** | Single-sided SMT/THT placement (`171` footprints on top side) |
| **Routing & Finish** | Teardrop pads & vias (`823` teardrops), `0.20 mm` min trace, `0.30 mm` min drill |
| **Host Interface (`J1`)** | Molex Micro-Fit 3.0 `43650-0800` (`1×8`, `3.00 mm` pitch, latch-lock) |
| **DUT Kelvin Probe (`J2`)** | Phoenix Contact `MC 1,5/4-GF-3.81` screw terminal with threaded flange |
| **Debug Header (`J3`)** | `1×4` `2.54 mm` SWD header (`SWDIO`, `SWCLK`, `NRST`, `GND_ISO`) |
| **Schematic Hierarchy** | 14 sheets (root index + 13 functional sheets) |
| **Verification** | KiCad ERC `0` violations · KiCad DRC `0` violations / `0` warnings |

---

## System Overview

- **Galvanic Isolation & Power (`isolated_power`, `host_interface`)**
  - Host SPI bus isolated through an **`ADuM1401` (`U1`)** digital isolator with `SRV05-4` (`D13`) ESD protection on `J1`.
  - Isolated DC-DC modules generate `+5V_ISO` (`CRE1S0505S3C`, `U2` → `AMS1117-3.3` `U5` for `+3V3_ISO`) and bipolar **`±15VA`** analog rails (`ISU0205D15`, `U3`), filtered with `600 Ω` ferrite beads (`FB1`/`FB2`) and star-grounded via `R21` (`GND_ANA` ↔ `GND_ISO`).

- **Isolated Controller & Calibration (`mcu_digital`, `temp_cal`)**
  - Local **`STM32F042` (`U4`)** controls DAC setpoints, FV/FI mode switching, fault relays, and fault-latch reset over the isolated bus.
  - Per-mezzanine **`24LC02` (`U16`)** I²C EEPROM stores calibration constants; an **`ADS1115` (`U17`)** monitors a `10 kΩ` NTC thermistor (`TH1`) next to the output buffer.

- **Precision Force & Kelvin Sense Loop (`analog_setpoint_sense`, `sense_amps`, `error_limit_amps`, `output_stage`)**
  - **Force Path:** `MCP4725` 12-bit DAC (`U8`) → `LM358` integrator (`U6A`) → `BUF634` (`U11`, `HSOP-8-1EP` thermal pad) → `1 Ω` `0.1%` precision shunt (`R4`) → `J2` DUT terminal.
  - **Sense & Mode Mux:** Differential `LM358` Kelvin voltage and shunt current amplifiers feed a `CD4053` (`U10`) FV/FI feedback mux and `ADS1115` (`U9`) readout ADC, clamped by `BAT54S` (`D7`/`D8`) to protect `+3V3_ISO` inputs.

- **Hardware Protection & Fault Injection (`fault_injection_dut`, `protection_ovp_uvp`, `protection_tvs_esd`, `fault_latch_reset`)**
  - **Compliance Limiter:** Bidirectional diode-steered limit servo clamps `ERR_IN` automatically when voltage or current hits compliance.
  - **OVP / UVP Latch:** Window comparators monitor `FORCE_HI` over-voltage and `+15VA` under-voltage, triggering a discrete SCR latch (`Q7`/`Q8`) and integrator clamp (`Q4`) until cleared by firmware.
  - **Fault Relays & Surge Protection:** `ULN2003A` (`U12`) drives `G5V-1` SPDT (`K1`) and `G5NB-1A` fault relays with `R20` (`100 Ω 2 W`) load resistor; `SMBJ12CA` TVS diodes (`D9`–`D12`) clamp external transients on all DUT lines.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── pcb_top_bottom.png          # High-resolution top & bottom 3D PCB render
│   └── smu_pages.pdf               # Full 14-page schematic PDF (Rev C)
└── hardware/
    ├── tester.kicad_pro            # KiCad 10 project file
    ├── tester.kicad_pcb            # 4-layer PCB layout (routed + teardrops)
    ├── tester.kicad_sch            # Root schematic sheet (Page 1/14)
    └── *.kicad_sch                 # 13 hierarchical sub-sheets (Pages 2–14)
```

---

## Getting Started

1. Install **KiCad 10** (built with KiCad `10.0.9`, uses standard built-in KiCad symbol and footprint libraries).
2. Clone or download this repository:
   ```bash
   git clone https://github.com/thusarakasilva12345-jpg/isolated-smu-mezzanine-revc.git
   ```
3. Open `hardware/tester.kicad_pro` in KiCad to inspect, edit, export Gerbers/BOM, or run ERC/DRC.
4. Browse [`docs/smu_pages.pdf`](docs/smu_pages.pdf) directly for a full 14-page printable schematic review.
