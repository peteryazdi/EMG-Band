# EMG Band

A multi-channel EMG armband that reads muscle signals from the forearm and adapts to different bionic devices. This version is designed for BioTron's bionic arm.

<p align="center">
  <img src="docs/images/system-block-diagram.png" width="860" alt="System block diagram">
</p>

## How EMG works

When a muscle contracts, nerve signals make its fibres fire small electrical pulses. Electrodes on the skin pick up the combined activity as a signal of a few millivolts or less. Each channel measures the voltage difference between two electrodes over a muscle, and a reference electrode on a bony spot holds the body at a steady voltage relative to the circuit. The band amplifies and digitizes these signals so software can tell which muscles are working and how hard.

For a short illustrated introduction, including the data rates and where the electrodes go, see [docs/EMG_Theory.pdf](docs/EMG_Theory.pdf).

## Hardware

Everything is on a single control board in a housing on the outside of the band. The band holds 8 electrode pods, one per channel, each with two electrodes fixed 2 cm apart, so the spacing is the same every time the band goes on. Only the reference pad leaves the band, on a lead to the wrist bone. Firmware sets how many channels are active. The board runs from USB-C or a rechargeable battery, switching between them automatically, and charges the battery whenever USB-C is plugged in. Firmware chooses whether data goes out over USB or Bluetooth Low Energy.

<p align="center">
  <img src="docs/images/control-board-topology.png" width="900" alt="Control board topology">
</p>

- **Electrodes:** 8 pods with 2 electrodes each (16 total), plus 1 shared reference pad on a lead. The band uses disposable Kendall foam solid-gel snap electrodes
- **EMG front end:** Texas Instruments ADS1298, an 8-channel, 24-bit analog-to-digital converter made for biopotential signals, with built-in programmable gain and a right-leg drive amplifier for the reference electrode. It samples all 8 channels at 2,000 samples per second, which passes signals up to 524 Hz and covers the full EMG band
- **Input protection:** every electrode line has an ESD clamp (TPD4E1B06, four lines per chip) followed by an RC low-pass filter with a 6.8 kHz cutoff
- **Microcontroller:** STM32WB55RGV6 with a built-in Bluetooth Low Energy radio; reads the ADS1298 over SPI and streams the data over USB or Bluetooth. Pin assignments are in [control-board/firmware/pin_map.md](control-board/firmware/pin_map.md)
- **Motion sensing:** LSM6DSV16X 6-axis IMU (accelerometer and gyroscope)
- **Battery management:** BQ24074 charger with power path: on USB the board's circuits are powered first and only the spare current charges the battery, and the board still runs with a flat or missing battery; charges at about 250 mA with the USB input limited to about 470 mA; DW01A and FS8205A battery protection against overcharge, overdischarge and overcurrent; MAX17048 fuel gauge, which estimates the battery's charge from its voltage alone; an NTC thermistor on the board that pauses charging when it's too hot or cold
- **Power management:** slide switch that turns the regulators off (the battery still charges with the switch off), TLV75533 3.3 V low-dropout regulator, and a separate low-noise 3.0 V regulator (LP5907) for the ADS1298's analog side
- **USB-C input:** resettable fuse, surge and ESD protection, 5 V only
- **User interface:** reset, BOOT0 and user buttons; power, charge and status LEDs
- **Debug and expansion:** Tag-Connect TC2030 footprint for SWD programming (no connector on the board), a 2 × 10 header with the 16 spare MCU pins, and 14 test pads for the power rails and the ADS1298 signals

## Specifications

### Board

| Specification | Value |
|---|---|
| Channels | 8 (firmware sets how many are active) |
| Electrodes | 16 in 8 fixed pods (2 cm apart), plus 1 shared reference |
| Resolution | 24-bit |
| Sample rate | 2,000 samples per second per channel |
| Bandwidth | 524 Hz (−3 dB) |
| EMG data rate | 48 kB/s for 8 channels (8 × 24 bits × 2,000 samples/s) |
| Power | USB-C (5 V) or single-cell LiPo battery |
| Data | USB 2.0 full speed or Bluetooth Low Energy (2 Mbps mode) |
| PCB | One rigid 4-layer board, 50 × 50 mm |

### Microcontroller: STM32WB55RGV6

| Specification | Value |
|---|---|
| Cores | Arm Cortex-M4 at 64 MHz with FPU and DSP instructions; Arm Cortex-M0+ at 32 MHz runs the radio |
| Memory | 1 MB flash, 256 KB RAM |
| Radio | Bluetooth Low Energy 5 with 2 Mbps mode, up to +6 dBm; 4.5 mA receive, 5.2 mA transmit at 0 dBm |
| Interfaces | USB 2.0 full speed, 2 × SPI, 2 × I2C, USART, LPUART |
| I/O | 49 GPIO, 12-bit ADC with 16 external channels |
| Supply | 1.71 to 3.6 V |
| Package | VFQFPN68, 8 × 8 mm |

### EMG front end: ADS1298

| Specification | Value |
|---|---|
| Channels | 8, sampled simultaneously |
| Resolution | 24-bit delta-sigma |
| Gain | Programmable: 1, 2, 3, 4, 6, 8 or 12 |
| Data rate | 250 to 32,000 samples per second |
| Noise | 4 µV peak to peak, input-referred (150 Hz bandwidth, gain 6) |
| Extras | Right-leg drive amplifier, lead-off detection, test signals, internal reference and oscillator |
| Supplies | Analog 2.7 to 5.25 V (here 3.0 V), digital 1.65 to 3.6 V |

### Power budget (estimate)

Battery at 3.7 V, all 8 channels streaming over Bluetooth:

| Block | Current from the battery |
|---|---|
| ADS1298 analog, 8 channels | ~2.8 mA |
| ADS1298 digital and right-leg drive | ~0.6 mA |
| MCU running at 64 MHz | ~5.0 mA |
| Bluetooth radio while streaming | ~1.3 mA |
| IMU | ~0.7 mA |
| LEDs (power and one blinking status) | ~2.5 mA |
| Fuel gauge, charger, regulators and protection | ~0.1 mA |
| **Total** | **~13 mA (about 47 mW)** |

With 30% margin the budget is about 17 mA, so a 500 mAh battery gives about 30 hours of streaming. The full breakdown is in [control-board/power_budget.csv](control-board/power_budget.csv). Over USB the radio is off and the USB peripheral is on, so the total is similar. These numbers are calculated from datasheet typical values.

## Repository layout

```
control-board/BOM.csv            Parts list with LCSC codes and prices
control-board/power_budget.csv   Current and power for each part
control-board/datasheets/        Datasheets for the parts on this board
control-board/firmware/          STM32WB55 firmware and pin map
control-board/pcb/               KiCad project for the control board (see its README)
mech/                            Band layout drawing and enclosure CAD
docs/                            EMG theory guide and block diagrams
```

## Getting the files

```bash
cd ~/Desktop
git clone https://github.com/peteryazdi/EMG-Band.git
```

This works in Terminal on macOS and Linux and in PowerShell on Windows. Open the `.kicad_pro` file in `control-board/pcb` with KiCad 10.

## Safety

This is an educational project, not a certified medical device, and it is not intended for diagnostic or clinical use.

When the band is worn and streaming over USB, the laptop must run on battery, unplugged from its wall charger, so the wearer is never connected to mains wiring through the USB cable. For the same reason, the band must be off the arm while it charges from a wall adapter. The battery must be a single-cell LiPo with its own built-in protection circuit, wired with positive on pin 1 of the JST PH connector.

## License

MIT. See [LICENSE](LICENSE).

## Author

Peter Yazdi, [peteryazdi@gmail.com](mailto:peteryazdi@gmail.com)
