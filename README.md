# LineFollowerGOAT (`L-V2.0`)

A high-speed competitive line-follower robot PCB designed in **KiCad 10.0**.  
The project is panelized on a single **2-layer FR4 board** with mouse-bites (`2.54 mm` slots), containing **three breakaway PCBs**:

1. **16-Channel Curved IR Sensor Array** (`TCRT5000L` + `74HC4067` multiplexer)
2. **Main Controller & Power Board — BlackPill Variant** (`STM32F411` BlackPill)
3. **Main Controller & Power Board — Bare IC Variant** (`STM32F103C8Tx` LQFP-48)

Designed by **RM 17 ELEC** — Nikunj, Jaishnu, Tanya, Kapilmeet, and Daivik.

---

## Key Features

- **Dual MCU Board Options** (snap apart along the mouse-bites and build either variant):
  - **BlackPill Variant (`Control Unit` + `Power Unit`)**: Drop-in socket for an `STM32F411` BlackPill (`40-pin`), `AP62300TWU` `3.3 V` buck converter, `AMS1117-5.0` `5 V` LDO, `TB6612` motor driver module, and `HC-05` Bluetooth header.
  - **Bare IC Variant (`Control Unit IC` + `Power Unit IC`)**: Onboard `STM32F103C8Tx` (`LQFP-48`), external SMD crystal (`Y1`) with `33 pF` load capacitors, `USB-C` (`16-pin`) with `5.1 kΩ` CC resistors and `1.5 kΩ` `D+` pull-up, `4-pin` SWD debug header, `RESET` tactile button, `BOOT0` SPDT selector, plus an extra `AMS1117-3.3` regulator for `VBUS` USB power (selectable via solder jumpers `JP2`/`JP3`).
- **16-Channel Arc IR Sensor Array (`Sensor Unit`)**:
  - `16× TCRT5000L` reflective optical sensors arranged in a symmetric curved V-arc (`~160 mm` span) for early turn detection.
  - `74HC4067` 16:1 analog multiplexer with **parallel dual-footprint support** (`U23` `SOIC-24W` and `U24` `TSSOP-24` — populate whichever package you have).
  - Connects to the main board via a `20-pin 0.5 mm` FFC/FPC connector (`Amphenol F32Q-1A7x1-11020`).
- **Power Distribution & Protection**:
  - `XT30` (`XT30UPB-M`) battery input and dedicated `XT30` ESC power output (for a brushless suction/EDF fan).
  - `1808` SMD fuse on the ESC power rail, `SS34` Schottky diode, SPDT main slide kill switch, and an `0805` resettable polyfuse protecting the MCU `+3.3V` rail.
  - `AP62300TWU` synchronous buck regulator (`3.3 µH` inductor, `33.2 kΩ` / `10 kΩ` feedback divider) for the `+3.3V` rail and `AMS1117-5.0` for the `+5V` rail.
  - Onboard battery voltage monitor (`10 kΩ` / `3.3 kΩ` divider → `PB1` ADC).
- **Motor Drive, Fan ESC & Telemetry**:
  - `TB6612` dual DC motor driver breakout socket with an independent SPDT motor power switch, `2× 47 µF` decoupling capacitors, and `2-pin JST-PH` (`2.0 mm`) motor connectors (`M1`, `M2`).
  - `2-pin JST-PH` (`2.0 mm`) `ESC_PWM` signal header for fan/ESC control.
  - `HC-05` `6-pin` (`2.54 mm`) Bluetooth UART header for wireless telemetry and PID tuning.
  - `2×` hardware-debounced user push buttons and status LEDs (Power, Motor Driver Power, and MCU-controlled Battery/Status LED).

---

## Hardware Specifications

| Parameter | Specification |
| :--- | :--- |
| **CAD Tool** | KiCad `10.0` |
| **Layers** | 2-layer (`F.Cu`, `B.Cu`) |
| **Board Thickness** | `1.6 mm` FR4 (`0.035 mm` / 1 oz copper) |
| **Panel Dimensions** | `164.09 × 103.29 mm` |
| **Min Trace / Clearance** | `0.2 mm` trace/space (`0.5 mm` zone clearance) |
| **Mounting Holes** | `M3` (`3.0 mm`) across all three sub-boards |
| **Main Power & ESC Connectors** | `XT30UPB-M` (Vertical) |
| **Motor & ESC Signal Connectors** | `JST PH` `1×02`, `2.00 mm` pitch |
| **Sensor Array Interconnect** | `20-pin` FFC/FPC, `0.5 mm` pitch |

---

## Repository Structure

```text
.
├── LineFollowerGOAT.kicad_pro      # KiCad 10 project file
├── LineFollowerGOAT.kicad_sch      # Root hierarchical schematic
├── LineFollowerGOAT.kicad_pcb      # Panelized 2-layer PCB layout (with mouse-bites)
├── untitled.kicad_sch              # Sheet 2: Power Unit (BlackPill variant)
├── untitled1.kicad_sch             # Sheet 3: Control Unit (BlackPill variant)
├── untitled2.kicad_sch             # Sheet 4: Sensor Unit (16× TCRT5000L + 74HC4067)
├── untitledIC.kicad_sch            # Sheet 5: Control Unit IC (STM32F103C8Tx variant)
├── untitledPIC.kicad_sch           # Sheet 6: Power Unit IC (STM32F103C8Tx variant)
├── fp-lib-table                    # Local footprint library table
├── CustomLibrary.pretty/           # Custom footprints (BlackPill, TB6612, TCRT5000L, USB-C, etc.)
└── gerber/                         # Ready-to-manufacture Gerber & drill files (+ gerber.rar)
```

---

## MCU Pinout Reference

### 1. STM32F411 BlackPill Variant (`BlackPill1`)

| Signal | BlackPill Pin | Function |
| :--- | :---: | :--- |
| `SNSR1` – `SNSR8` | `PA0` – `PA7` | Sensor FFC signals (ADC / Mux control) |
| `SNSR9` | `PB0` | Sensor FFC signal (Mux `S2` when using muxed array) |
| `BAT_SNS` | `PB1` | Battery voltage divider (`10 kΩ` / `3.3 kΩ`) |
| `PWMA` / `PWMB` | `PA8` / `PA11` | `TB6612` Motor A & B PWM |
| `AIN1` / `AIN2` | `PB7` / `PB5` | `TB6612` Motor A direction |
| `BIN1` / `BIN2` | `PB8` / `PB9` | `TB6612` Motor B direction |
| `ESC_PWM` | `PA15` | Brushless suction fan ESC PWM signal (`J18`) |
| `MCU_TX` / `MCU_RX` | `PA9` / `PA10` | `HC-05` Bluetooth UART (`J16`) |
| `EN` | `PB6` | `HC-05` Enable / AT-mode pin |
| `BatteryLED` | `PA12` | Programmable status LED (`D4`) |
| `Button1` / `Button2` | `PB3` / `PB4` | User push buttons (`SW2` / `SW3`) |

### 2. STM32F103C8Tx Bare IC Variant (`U12`)

| Signal | STM32F103 Pin | Function |
| :--- | :---: | :--- |
| `SNSR1I` – `SNSR8I` | `PA0` – `PA7` | Sensor FFC signals (ADC / Mux control) |
| `SNSR9I` | `PB0` | Sensor FFC signal (Mux `S2` when using muxed array) |
| `BAT_SNSI` | `PB1` | Battery voltage divider (`10 kΩ` / `3.3 kΩ`) |
| `PWMAI` / `PWMBI` | `PA8` / `PA9` | `TB6612` Motor A & B PWM |
| `AIN1I` / `AIN2I` | `PB13` / `PB12` | `TB6612` Motor A direction |
| `BIN1I` / `BIN2I` | `PB14` / `PB15` | `TB6612` Motor B direction |
| `ESC_PWMI` | `PB5` | Brushless suction fan ESC PWM signal (`J19`) |
| `MCU_TXI` / `MCU_RXI` | `PB10` / `PB11` | `HC-05` Bluetooth UART (`J17`) |
| `ENI` | `PB6` | `HC-05` Enable / AT-mode pin |
| `BatteryLEDI` | `PA10` | Programmable status LED (`D26`) |
| `Button1I` / `Button2I` | `PB3` / `PB4` | User push buttons (`SW9` / `SW10`) |
| `USB_D-` / `USB_D+` | `PA11` / `PA12` | USB-C data (`J1`, `1.5 kΩ` pull-up on `D+`) |
| `SWDIO` / `SWCLK` | `PA13` / `PA14` | SWD programming header (`J2`) |
| `HSE_IN` / `HSE_OUT` | `PD0` / `PD1` | External crystal (`Y1`) |
| `NRST` / `BOOT0` | `NRST` / `BOOT0` | Reset button (`SW5`) / Boot selector (`SW1`) |

---

## Sensor Array & FFC Wiring Notes

The `20-pin` FFC connector on the Sensor Unit (`J9`) uses a **reversed (pin `N` ↔ `21 - N`, Type-B / opposite-side contact) FFC cable** relative to the controller FFC connectors (`J7` on BlackPill, `J10` on STM32F103):

| Sensor Board (`J9`) | Controller Board (`J7` / `J10`) | Signal | MCU Pin (Both Variants) |
| :---: | :---: | :--- | :--- |
| Pin 1, 19, 20 | Pin 20, 2, 1 | `+3.3V` | `3V3` power |
| Pin 4 | Pin 17 | `S1_mux` (`SNSR7`) | `PA6` |
| Pin 6 | Pin 15 | `S0_mux` (`SNSR6`) | `PA5` |
| Pin 8 | Pin 13 | `COM_mux` (`SNSR5`) | `PA4` (ADC) |
| Pin 10 | Pin 11 | `S2_mux` (`SNSR9`) | `PB0` |
| Pin 12 | Pin 9 | `S3_mux` (`SNSR4`) | `PA3` |
| Pins 3, 5, 7, 9, 11, 13–18 | Pins 18, 16, 14, 12, 10, 8, 6, 4 | `GND` | Ground |

### Multiplexer & Assembly Notes

- **Dual `74HC4067` Footprints**: `U23` (`SOIC-24W`) and `U24` (`TSSOP-24`) are wired in parallel on the Sensor Unit. **Only solder one of them.**
- **Sensor Channel Mapping (`Q1`–`Q16`)**: Left-to-right across the curved sensor array (`U3` → `U18`), the `TCRT5000L` sensors map to multiplexer channels in this order:
  `Q1` (`U3`), `Q2` (`U4`), `Q3` (`U5`), `Q7` (`U6`), `Q8` (`U7`), `Q9` (`U8`), `Q12` (`U9`), `Q13` (`U10`), `Q14` (`U11`), `Q4` (`U20`), `Q5` (`U21`), `Q6` (`U22`), `Q10` (`U27`), `Q11` (`U16`), `Q15` (`U17`), `Q16` (`U18`). Map these indices in firmware when reading the array.
- **Direct 9-Sensor Compatibility**: `J7` and `J10` also break out `SNSR1`–`SNSR9` (`PA0`–`PA7`, `PB0`) on the odd FFC pins, allowing a non-multiplexed 9-sensor array to be connected directly.
- **TB6612 Logic Supply**: The `TB6612` breakout socket (`TB1` / `TB2`) connects `VCC` and `STBY` to `+3.3V` and `VM` to the switched `BAT+_Driver` rail.
- **Bare IC Variant USB Power**: `JP2` (bridges `VBUS` from USB-C to `AMS1117-3.3`) and `JP3` (bridges `VDD` to `+3.3V`) are solder jumpers—verify jumper state before powering simultaneously from USB and battery.

---

## Manufacturing & Opening in KiCad

### Ordering the PCB
Pre-generated Gerber and Excellon drill files are available in [`gerber/`](gerber/) (or packaged as [`gerber/gerber.rar`](gerber/gerber.rar)).  
Upload the Gerber archive to any PCB fab (JLCPCB, PCBWay, etc.) with default **2-layer, 1.6 mm FR4** settings. Once fabricated, snap the panel along the mouse-bites into the three individual boards.

### Opening the Design Files
1. Install **KiCad 10.0** (or newer).
2. Clone the repository:
   ```bash
   git clone https://github.com/NikunSinghal/LineFollower-.git
   ```
3. Open `LineFollowerGOAT.kicad_pro` in KiCad. Custom footprints are automatically resolved via `fp-lib-table` (`${KIPRJMOD}/CustomLibrary.pretty`).
