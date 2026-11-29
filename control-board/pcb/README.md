# Control board PCB

KiCad 10 project for the EMG Band control board: 50 × 50 mm, 4 layers, assembled by JLCPCB.

## Folder layout

```
EMG_Band.kicad_pro       KiCad project
EMG_Band.kicad_sch       Root schematic: one block per sheet, nothing else
EMG_Band.kicad_pcb       Board layout
sheets/                  The five schematic sheets below
lib/EMG_Band.kicad_sym   Project symbols
lib/EMG_Band.pretty/     Project footprints
lib/3d/                  STEP models
production/              Gerbers, drill files, BOM and placement files for JLCPCB
```

## Schematic sheets

The sheets follow the circuit blocks in [../BOM.csv](../BOM.csv).

| Sheet | File | Contents |
|---|---|---|
| Power | `sheets/power.kicad_sch` | USB-C input, ESD and surge protection, fuse, BQ24074 charger, battery connector and NTC, DW01A and FS8205A protection, MAX17048 fuel gauge, power switch, TLV75533 (+3V3), LP5907 (+3V0_A) |
| MCU | `sheets/mcu.kicad_sch` | STM32WB55, 32 MHz and 32.768 kHz crystals, SMPS inductors, MLPF-WB55 filter and chip antenna, decoupling, reset and BOOT0 |
| EMG circuit | `sheets/emg.kicad_sch` | ADS1298, 8 pod connectors and the reference connector, input filters and ESD, right-leg drive network, reference and bypass capacitors |
| Sensors | `sheets/sensors.kicad_sch` | LSM6DSV16X IMU |
| Debug | `sheets/debug.kicad_sch` | SWD (Tag-Connect TC2030), buttons, status LEDs, 2 × 10 expansion header, test pads |

## Net names

Power rails use KiCad power symbols, so they connect on every sheet:

| Rail | Source | Feeds |
|---|---|---|
| VBUS | USB-C, after the fuse | BQ24074 input |
| VBAT | Battery, after protection | BQ24074 battery pin, fuel gauge |
| VSYS | BQ24074 output, through the power switch | Both regulators |
| +3V3 | TLV75533 | MCU, IMU, ADS1298 digital side, LEDs |
| +3V0_A | LP5907 | ADS1298 analog side only |
| GND | One solid ground plane | Everything |

Signals between sheets use hierarchical labels named by chip and function, for example `ADS_SCLK`, `ADS_DRDY`, `IMU_CS`, `USB_DP`. Which MCU pin each one uses is in [../firmware/pin_map.md](../firmware/pin_map.md).
