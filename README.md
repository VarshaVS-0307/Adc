# LPC1768 LM335 Digital Thermometer (SPI ADC + 7-Segment Display)

Reads an **LM335** temperature sensor through an external **12-bit SPI ADC** connected to the SPI0 peripheral of an **NXP LPC1768**, averages the samples, converts the result to °C and shows it on a **two-digit multiplexed 7-segment display**.

## Features

- Interrupt-driven SPI master transfers (`SPI_IRQHandler`)
- 8-sample averaging for noise reduction (`avg >>= 3`)
- Direct register-level GPIO and PINSEL configuration (no HAL)
- Software multiplexing of two 7-segment digits
- Output clamped to 0–99 °C

## How It Works

The LM335 outputs **10 mV per Kelvin**.

```
voltage_mV = (ADC_count / 4095) × 3300
temp_K     = voltage_mV / 10
temp_C     = temp_K − 273.15
```

Example at 27 °C: 300.15 K → 3001.5 mV → ADC count ≈ 3729.

Per measurement cycle:

1. Pull chip-select low, then send three SPI bytes: `0x01`, `0xC0`, `0x00`.
2. Combine the upper 4 bits and lower 8 bits of the reply into a 12-bit result.
3. Repeat 8 times and average.
4. Convert to °C, clamp to 0–99, split into tens and units.
5. Multiplex the two digits for a fixed time, then measure again.

## Pin Mapping

| Function | LPC1768 pin | Notes |
|----------|-------------|-------|
| SCK0 | P0.15 | SPI clock (PINSEL0) |
| SSEL (GPIO) | P0.16 | Chip-select, driven manually (`0x00010000`) |
| MISO0 | P0.17 | SPI data from ADC (PINSEL1) |
| MOSI0 | P0.18 | SPI data to ADC (PINSEL1) |
| Segment data a–g, dp | P0.4 – P0.11 | `DATAPORT = 0x0FF0` |
| Digit 1 select (tens) | P0.19 | `DISP1` |
| Digit 2 select (units) | P0.20 | `DISP2` |

## Hardware

- LPC1768 board (e.g. mbed LPC1768 or an LPC1768 development kit)
- LM335 temperature sensor with a bias resistor, wired as per its datasheet
- 12-bit SPI ADC (MCP320x-style protocol; confirm the command bytes and channel selection against your part's datasheet)
- Two-digit 7-segment display (digit-select lines on P0.19 and P0.20)
- 3.3 V reference (`VREF = 3300` mV)

## SPI Configuration

| Register | Value | Meaning |
|----------|-------|---------|
| `SPCR` | `0xA0` | Master mode, SPI interrupt enabled |
| `SPCCR` | `0x1E` | SPI clock divider = 30 |
| `SPINT` | `0x01` | Clears the SPI interrupt flag |

## Segment Table (`Disp[]`)

Digits 0–9 are stored as bit patterns on P0.4–P0.11, for example `0x3F0` for "0" and `0x060` for "1".

## Build & Flash

Any ARM toolchain that provides `LPC17xx.h` (CMSIS) works:

- **Keil µVision**: create an LPC1768 project, add `main.c`, build, then flash with ULINK/J-Link, or use the ISP serial bootloader with Flash Magic.
- **MCUXpresso IDE**: import as an LPC1768 C project and flash with the on-board debugger.
