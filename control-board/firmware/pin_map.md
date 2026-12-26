# Control board pin map

MCU: STM32WB55RGV6, VFQFPN68 package (8 x 8 mm, 0.4 mm pitch), 49 GPIO.
Pin numbers and alternate functions are from ST datasheet DS11929, Table 16.

All 49 GPIO are accounted for: 29 are used on the board, 16 go to the expansion header and 4 are not connected.

## ADS1298 (EMG front end) on SPI1

| MCU pin | Name | Function | ADS1298 pin |
|---|---|---|---|
| 19 | PA4 | GPIO output (chip select) | CS |
| 20 | PA5 | SPI1_SCK | SCLK |
| 21 | PA6 | SPI1_MISO | DOUT |
| 22 | PA7 | SPI1_MOSI | DIN |
| 18 | PA3 | GPIO input, interrupt (EXTI3) | DRDY |
| 17 | PA2 | GPIO output | START |
| 16 | PA1 | GPIO output | RESET |
| 15 | PA0 | GPIO output | PWDN |

Every signal in this table except START has a test pad on the board (TP7 to TP13).

ADS1298 pins not connected to the MCU:

| ADS1298 pin | Connection |
|---|---|
| CLKSEL | Tied high to DVDD (internal 2.048 MHz oscillator) |
| CLK | Not connected (tri-stated when the internal clock is used) |
| GPIO1 to GPIO4 | Tied to DGND (unused, as the datasheet says) |
| TESTP_PACE_OUT1, TESTN_PACE_OUT2 | Tied to AVDD (unused, as the datasheet says) |
| WCT | 1 nF to AVSS (datasheet Figure 106) |
| DAISY_IN, RESV1 | Tied to DGND |
| RLDOUT | Reference electrode, through a 390 kΩ resistor |
| RLDINV | 1 MΩ and 1.5 nF in parallel to RLDOUT (datasheet Figure 94) |
| RLDIN | Tied to AVDD (unused) |
| RLDREF | Not connected (internal mid-supply reference, set in firmware) |
| AVDD, AVDD1 | +3V0 |
| AVSS, AVSS1 | GND |
| DVDD | +3V3 |
| VREFP, VREFN, VCAP1 to VCAP4 | Capacitors as in the datasheet |
| IN1P to IN8N | Electrode inputs through the input filters |

## LSM6DSV16X (IMU) on SPI2

| MCU pin | Name | Function | IMU pin |
|---|---|---|---|
| 46 | PB12 | GPIO output (chip select) | CS |
| 47 | PB13 | SPI2_SCK | SCL/SPC |
| 48 | PB14 | SPI2_MISO | SDO |
| 49 | PB15 | SPI2_MOSI | SDA/SDI |
| 50 | PC6 | GPIO input, interrupt (EXTI6) | INT1 |
| 58 | PC10 | GPIO input, interrupt (EXTI10) | INT2 |

## Battery management

| MCU pin | Name | Function | Connects to |
|---|---|---|---|
| 6 | PB8 | I2C1_SCL | MAX17048 SCL |
| 7 | PB9 | I2C1_SDA | MAX17048 SDA |
| 59 | PC11 | GPIO input with internal pull-up, interrupt on falling edge (EXTI11) | MAX17048 ALRT |
| 61 | PD0 | GPIO input | BQ24074 PGOOD (USB power present) |

SCL and SDA have 4.7 kΩ pull-ups to +3V3 on the board. ALRT is open-drain and active low with no pull-up on the board, so firmware turns on the PC11 internal pull-up.

The charger's settings are fixed in hardware, so it uses no other MCU pins: CE and EN1 are tied to GND and EN2 to VSYS. It always charges at about 250 mA (set by the ISET resistor) with the USB input limited to about 470 mA (set by the ILIM resistor). The MCU reads whether USB power is present from PGOOD and the battery level from the fuel gauge.

## USB, debug, clocks and radio

| MCU pin | Name | Function | Connects to |
|---|---|---|---|
| 52 | PA11 | USB_DM | USB-C D− (through ESD array) |
| 53 | PA12 | USB_DP | USB-C D+ (through ESD array) |
| 54 | PA13 | SWDIO | SWD pad |
| 56 | PA14 | SWCLK | SWD pad |
| 63 | PB3 | SWO (trace output) | SWD pad |
| 8 | NRST | Reset | RESET button, SWD pad |
| 5 | PH3-BOOT0 | Boot select | BOOT0 button with pull-down |
| 3 | PC14-OSC32_IN | LSE | 32.768 kHz crystal |
| 4 | PC15-OSC32_OUT | LSE | 32.768 kHz crystal |
| 35 | OSC_IN | HSE | 32 MHz crystal |
| 34 | OSC_OUT | HSE | 32 MHz crystal |
| 31 | RF1 | Radio | MLPF-WB55-01E3 filter, pi tuning network, then Johanson 2450AT18A0100001E chip antenna |

## User interface

| MCU pin | Name | Function | Connects to |
|---|---|---|---|
| 2 | PC13 | GPIO input, interrupt (EXTI13) | USER button |
| 38 | PB0 | GPIO output | STATUS 1 LED |
| 27 | PB2 | GPIO output | STATUS 2 LED |

The POWER LED runs from +3V3 and the CHARGE LED from the BQ24074 CHG pin, so neither uses an MCU pin.

## Not connected

PB1 (39), PE4 (40), PC12 (60) and PD1 (62) have no connection and get no-connect flags.

## Expansion header (16 spare GPIO)

A 2 x 10 header at 1.27 mm pitch carries the 16 pins below, plus +3V3 and three GND pins.

| MCU pin | Name | Useful alternate functions |
|---|---|---|
| 23 | PA8 | TIM1_CH1, MCO, ADC1_IN15 |
| 24 | PA9 | USART1_TX, I2C1_SCL, SPI2_SCK, ADC1_IN16 |
| 51 | PA10 | USART1_RX, I2C1_SDA |
| 57 | PA15 | TIM2_CH1, SPI1_NSS |
| 64 | PB4 | I2C3_SDA, USART1_CTS |
| 65 | PB5 | USART1_CK, LPUART1_TX |
| 66 | PB6 | USART1_TX, I2C1_SCL |
| 67 | PB7 | USART1_RX, I2C1_SDA |
| 28 | PB10 | I2C3_SCL, LPUART1_RX, TIM2_CH3 |
| 29 | PB11 | I2C3_SDA, LPUART1_TX, TIM2_CH4 |
| 9 | PC0 | I2C3_SCL, LPUART1_RX, ADC1_IN1 |
| 10 | PC1 | I2C3_SDA, LPUART1_TX, ADC1_IN2 |
| 11 | PC2 | ADC1_IN3 |
| 12 | PC3 | ADC1_IN4 |
| 25 | PC4 | ADC1_IN13 |
| 26 | PC5 | ADC1_IN14 |

This gives a spare UART (USART1 on PB6/PB7 or PA9/PA10), a spare I2C bus (I2C3 on PB10/PB11 or PC0/PC1), timer outputs for PWM, and six analog inputs.

## Clock, power and ADS1298 settings for firmware

- LSE: 32.768 kHz crystal (Epson FC-135, 7 pF load) with 8.2 pF load caps. Its critical gm is about 0.76 µA/V, so set LSEDRV to medium-high (limit 1.70 µA/V); medium-low (0.75) is not enough.
- HSE: 32 MHz NDK NX2016SA, the crystal ST validated. No external load caps; trim the frequency with XOTUNE.
- SMPS: 10 µH inductor, so run the SMPS clock at 4 MHz (2.2 µH would need 8 MHz).
- ADS1298: CONFIG1 = 0x84 selects high-resolution mode at 2,000 samples per second (524 Hz bandwidth). CONFIG3 = 0xCC turns on the internal 2.4 V reference and the right-leg drive with its internal mid-supply reference; all three are off after reset.

## Power pins

| MCU pin | Name | Connection |
|---|---|---|
| 30, 45, 68 | VDD | +3V3 |
| 1 | VBAT | +3V3 |
| 14 | VDDA | +3V3 |
| 13 | VREF+ | +3V3 (VREFBUF stays off) |
| 55 | VDDUSB | +3V3 |
| 33 | VDDRF | +3V3 |
| 32 | VSSRF | GND |
| 44 | VDDSMPS | +3V3 |
| 43 | VLXSMPS | 10 nH then 10 µH in series to VFBSMPS |
| 41 | VFBSMPS | SMPS output, 4.7 µF to GND |
| 42 | VSSSMPS | GND |
| 36, 37 | AT0, AT1 | Reserved, left unconnected (datasheet) |
| Exposed pad | VSS | GND |
