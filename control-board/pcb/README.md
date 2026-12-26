# Control board PCB

KiCad 10 project for the EMG Band control board: one rigid 4-layer board, 50 × 50 mm, assembled by JLCPCB.

## Folder layout

```
EMG_Band.kicad_pro       KiCad project
EMG_Band.kicad_sch       Root schematic: one block per sheet
*.kicad_sch              The schematic sheets below
EMG_Band.kicad_pcb       Board layout
lib/*.kicad_sym          Project symbols
lib/EMG_Band.pretty/     Project footprints
lib/3d/                  3D models
production/              Gerbers, drill files, BOM and placement files for JLCPCB
```

## Schematic sheets

| Sheet | File | Contents |
|---|---|---|
| Power | `power.kicad_sch` | USB-C input with fuse, surge and ESD protection; BQ24074 charger with power path; battery connector; NTC thermistor; DW01A and FS8205A battery protection; MAX17048 fuel gauge; power switch; TLV75533 (+3V3) and LP5907 (+3V0) regulators |
| MCU | `mcu.kicad_sch` | STM32WB55, 32 MHz and 32.768 kHz crystals, SMPS inductors, RF filter and chip antenna, decoupling |
| EMG | `emg.kicad_sch` | ADS1298, 8 electrode pod connectors and the reference connector, TPD4E1B06 ESD protection on all 16 electrode lines, input filters, right-leg drive, reference and bypass capacitors |
| Sensors | `sensors.kicad_sch` | LSM6DSV16X IMU on SPI |
| Debug | `debug.kicad_sch` | Tag-Connect TC2030 SWD footprint, reset, BOOT0 and user buttons, power and status LEDs, 2 × 10 expansion header, 14 test pads (TP1 to TP14) for the power rails and the ADS1298 SPI and control signals |

## Power rails

| Rail | Source | Feeds |
|---|---|---|
| VBUS | USB-C, after the fuse | BQ24074 input |
| VBAT | Battery + (protection sits on the battery's negative side) | BQ24074 battery pin, fuel gauge |
| VSYS | BQ24074 output: 4.4 V on USB, battery voltage otherwise | Both regulators (the power switch drives their EN pins) |
| +3V3 | TLV75533 | MCU, IMU, ADS1298 digital side, LEDs |
| +3V0 | LP5907 | ADS1298 analog side only |
| GND | One solid ground plane | Everything |

## Conventions

- Every part has a Value, a Footprint and an `LCSC` field, with values written like `10 kΩ, 1%` or `4.7 µF, 16 V`. JLC Basic parts where possible. Test pads, the Tag-Connect footprint and the two unfitted antenna tuning capacitors have no LCSC number.
- Resistors are 0402; capacitors are 0402 up to 100 nF and 0603 above that. The exceptions are the 4.7 nF C0G input filter capacitors (0603) and the 22 µF tantalum on the ADS1298 VCAP1 pin (3216).
- Power rails come from power symbols. Signals between sheets use hierarchical labels named by function, for example `ADS_DRDY`, `IMU_CS`, `FG_SDA`. The MCU pin for each one is in [../firmware/pin_map.md](../firmware/pin_map.md).
- Unused pins get a no-connect flag.
