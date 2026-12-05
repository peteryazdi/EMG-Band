# Control board PCB

KiCad 10 project for the EMG Band control board: 50 × 50 mm, 4 layers, assembled by JLCPCB.

## Folder layout

```
EMG_Band.kicad_pro       KiCad project
EMG_Band.kicad_sch       Root schematic: one block per sheet, nothing else
*.kicad_sch              The five schematic sheets below
EMG_Band.kicad_pcb       Board layout
lib/EMG_Band.kicad_sym   Project symbols
lib/EMG_Band.pretty/     Project footprints
lib/3d/                  STEP models
production/              Gerbers, drill files, BOM and placement files for JLCPCB
```

## Schematic sheets

The sheets follow the circuit blocks in [../BOM.csv](../BOM.csv).

| Sheet | File | Contents |
|---|---|---|
| Power | `power.kicad_sch` | USB-C input, ESD and surge protection, fuse, BQ24074 charger, battery connector and NTC, DW01A and FS8205A protection, MAX17048 fuel gauge, power switch, TLV75533 (+3V3), LP5907 (+3V0) |
| MCU | `mcu.kicad_sch` | STM32WB55, 32 MHz and 32.768 kHz crystals, SMPS inductors, MLPF-WB55 filter and chip antenna, decoupling, reset and BOOT0 |
| EMG | `emg.kicad_sch` | ADS1298, 8 pod connectors and the reference connector, input filters and ESD, right-leg drive network, reference and bypass capacitors |
| Sensors | `sensors.kicad_sch` | LSM6DSV16X IMU |
| Debug | `debug.kicad_sch` | SWD (Tag-Connect TC2030), buttons, status LEDs, 2 × 10 expansion header, test pads |

## Net names

Power rails use KiCad power symbols, so they connect on every sheet:

| Rail | Source | Feeds |
|---|---|---|
| VBUS | USB-C, after the fuse | BQ24074 input |
| VBAT | Battery + (protection sits on the battery's negative side) | BQ24074 battery pin, fuel gauge |
| VSYS | BQ24074 output | Both regulators (the power switch drives their EN pins) |
| +3V3 | TLV75533 | MCU, IMU, ADS1298 digital side, LEDs |
| +3V0 | LP5907 | ADS1298 analog side only |
| GND | One solid ground plane | Everything |

Signals between sheets use hierarchical labels named by chip and function, for example `ADS_SCLK`, `ADS_DRDY`, `IMU_CS`, `USB_DP`. Which MCU pin each one uses is in [../firmware/pin_map.md](../firmware/pin_map.md).

## Schematic conventions

- One dashed box per circuit block, with its title just above the top-left corner (bold, 2.54 mm text, Title Case).
- Every part has a Value, a Footprint and an `LCSC` field. Write values like `10 kΩ, 1%` or `4.7 µF, 16 V`. Prefer JLC Basic parts.
- Default sizes: resistors 0402; capacitors 0402 up to 100 nF, 0603 above that.
- Power rails come only from power symbols, using the names in the table above. GND symbols point down, power arrows point up.
- Signals between sheets use hierarchical labels named `CHIP_FUNCTION` (for example `USB_DP`, `ADS_DRDY`, `FG_SDA`), with the shape set to input, output or bidirectional. Each net has one name.
- Every unused pin gets a no-connect flag.
- Take values from the datasheet's typical application circuit. If a value comes from a formula, put a short text note next to it showing the formula.
- Number references with Tools → Annotate Schematic, never by hand.
- Run ERC before every commit.

## Working together

- Each person edits only their own sheets, because KiCad files don't merge well. Power: Chloe. EMG, MCU, Sensors and Debug: Peter.
- `git pull` before you start, commit only the `.kicad_*` files, and push when you're done.

## Power sheet: what's left

USB-C Input and Battery Charger are done. Still to draw:

| Block | Parts (LCSC) | Notes |
|---|---|---|
| Battery Protection | S2B-PH-SM4-TB (C295747), DW01A (C351410), FS8205A (C908265), 100 Ω, 100 nF, 1 kΩ | Follow the DW01A datasheet's typical application circuit. Battery + goes to VBAT. Battery − goes to a net called `BAT_N`, then through the FS8205A to GND. |
| Fuel Gauge | MAX17048G+T10 (C2682616) | Powered from VBAT. Hierarchical labels `FG_SCL`, `FG_SDA` and `FG_ALRT` go to the MCU (PB8, PB9, PC11). The I2C pull-ups go on the MCU sheet. |
| Power Switch | MSK12C02 (C431540) | Rated for only 50 mA, so it switches the EN pins of both regulators, not the power itself. The BQ24074 has no on/off pin. |
| 3.3 V Regulator | TLV75533PDBVR (C404027) | VSYS in, +3V3 out. Capacitors from its datasheet. |
| 3.0 V Analog Regulator | LP5907MFX-3.0/NOPB (C475492) | VSYS in, +3V0 out. Capacitors from its datasheet. |

