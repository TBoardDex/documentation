---
title: "26-pin header"
sidebar_label: "26-pin header"
sidebar_position: 8
slug: "/r5b-orangepi-cm5-tablet-26pin"
---

# 26-pin header

The reference carrier exposes a **26-pin GPIO expansion header** (`CON1`,
`DIP26-254`, 2.54 mm pitch). Signals are read from the schematic
`OPI CM5 BASE-TABLET_V1_1_SCH.pdf`, sheet 13 "EXT I/O".

Power pins are `VCC3V3_OUT` (3.3 V, 1 A) and `VCC5V0_OUT` (5 V, 5 A). All IO
pins are 3.3 V logic and are **not** 5 V tolerant. Every GPIO pin can be used
as plain GPIO; the functions listed under each signal name are optional muxed
options. One pin carries one function at a time.

## Pinout

`GPIO no.` is the Linux global (sysfs) number: `32 × bank + 8 × port + pin`,
for example GPIO1_B7 = 32×1 + 8×1 + 7 = **47**. The `_M0/_M1/_M2 …` suffix in
alternate functions is the pin-mux index used when editing the device tree.

Odd pins on the left, even pins on the right; the second line under each
signal name lists the pin's alternate functions.

| Signal (odd) | GPIO no. | Pin | Pin | GPIO no. | Signal (even) |
|---:|:---:|:---:|:---:|:---:|:---|
| <PinFunc kind="power">3V3</PinFunc> | — | <PinNum>1</PinNum> | <PinNum>2</PinNum> | — | <PinFunc kind="power">5V0</PinFunc> |
| <PinFunc>GPIO1_B7</PinFunc><br/><PinFunc>MIPI_CAMERA2_CLK_M0</PinFunc> · <PinFunc>SPDIF1_TX_M0</PinFunc> · <PinFunc>I2C5_SDA_M3</PinFunc> · <PinFunc>UART1_RX_M1</PinFunc> · <PinFunc>PWM13_M2</PinFunc> | 47 | <PinNum>3</PinNum> | <PinNum>4</PinNum> | — | <PinFunc kind="power">5V0</PinFunc> |
| <PinFunc>GPIO1_B6</PinFunc><br/><PinFunc>MIPI_CAMERA1_CLK_M0</PinFunc> · <PinFunc>SPDIF0_TX_M0</PinFunc> · <PinFunc>I2C5_SCL_M3</PinFunc> · <PinFunc>UART1_TX_M1</PinFunc> | 46 | <PinNum>5</PinNum> | <PinNum>6</PinNum> | — | <PinFunc kind="gnd">GND</PinFunc> |
| <PinFunc>GPIO1_A3</PinFunc><br/><PinFunc>I2C4_SCL_M3</PinFunc> · <PinFunc>UART6_CTSN_M1</PinFunc> · <PinFunc>PWM1_M2</PinFunc> · <PinFunc>SPI4_CS0_M2</PinFunc> | 35 | <PinNum>7</PinNum> | <PinNum>8</PinNum> | 56 | <PinFunc>GPIO1_D0</PinFunc><br/><PinFunc>I2S0_SDO1</PinFunc> · <PinFunc>I2C7_SCL_M0</PinFunc> · <PinFunc>UART6_TX_M2</PinFunc> · <PinFunc>SPI1_MISO_M2</PinFunc> |
| <PinFunc kind="gnd">GND</PinFunc> | — | <PinNum>9</PinNum> | <PinNum>10</PinNum> | 57 | <PinFunc>GPIO1_D1</PinFunc><br/><PinFunc>I2S0_SDO2</PinFunc> · <PinFunc>I2S0_SDI3</PinFunc> · <PinFunc>PDM0_SDI1_M0</PinFunc> · <PinFunc>I2C7_SDA_M0</PinFunc> · <PinFunc>UART6_RX_M2</PinFunc> · <PinFunc>SPI1_MOSI_M2</PinFunc> |
| <PinFunc>GPIO1_D2</PinFunc><br/><PinFunc>I2S0_SDO3</PinFunc> · <PinFunc>I2S0_SDI2</PinFunc> · <PinFunc>PDM0_SDI2_M0</PinFunc> · <PinFunc>I2C1_SCL_M4</PinFunc> · <PinFunc>UART4_TX_M0</PinFunc> · <PinFunc>PWM0_M1</PinFunc> · <PinFunc>SPI1_CLK_M2</PinFunc> | 58 | <PinNum>11</PinNum> | <PinNum>12</PinNum> | 34 | <PinFunc>GPIO1_A2</PinFunc><br/><PinFunc>I2C4_SDA_M3</PinFunc> · <PinFunc>UART6_RTSN_M1</PinFunc> · <PinFunc>PWM0_M2</PinFunc> · <PinFunc>SPI4_CLK_M2</PinFunc> |
| <PinFunc>GPIO1_D3</PinFunc><br/><PinFunc>I2S0_SDI1</PinFunc> · <PinFunc>PDM0_SDI3_M0</PinFunc> · <PinFunc>I2C1_SDA_M4</PinFunc> · <PinFunc>UART4_RX_M0</PinFunc> · <PinFunc>PWM1_M1</PinFunc> · <PinFunc>SPI1_CS0_M2</PinFunc> | 59 | <PinNum>13</PinNum> | <PinNum>14</PinNum> | — | <PinFunc kind="gnd">GND</PinFunc> |
| <PinFunc>GPIO1_B0</PinFunc><br/><PinFunc>PDM1_SDI1_M1</PinFunc> · <PinFunc>SPI2_CS1_M0</PinFunc> | 40 | <PinNum>15</PinNum> | <PinNum>16</PinNum> | 36 | <PinFunc>GPIO1_A4</PinFunc><br/><PinFunc>SPI2_MISO_M0</PinFunc> |
| <PinFunc kind="power">3V3</PinFunc> | — | <PinNum>17</PinNum> | <PinNum>18</PinNum> | 38 | <PinFunc>GPIO1_A6</PinFunc><br/><PinFunc>SPI2_CLK_M0</PinFunc> |
| <PinFunc>GPIO1_B2</PinFunc><br/><PinFunc>SPI0_MOSI_M2</PinFunc> · <PinFunc>UART4_RX_M2</PinFunc> · <PinFunc>PDM1_SDI3_M1</PinFunc> | 42 | <PinNum>19</PinNum> | <PinNum>20</PinNum> | — | <PinFunc kind="gnd">GND</PinFunc> |
| <PinFunc>GPIO1_B1</PinFunc><br/><PinFunc>SPI0_MISO_M2</PinFunc> · <PinFunc>PDM1_SDI2_M1</PinFunc> | 41 | <PinNum>21</PinNum> | <PinNum>22</PinNum> | 39 | <PinFunc>GPIO1_A7</PinFunc><br/><PinFunc>PWM13_IR_M3</PinFunc> · <PinFunc>SPI2_CS0_M0</PinFunc> · <PinFunc>PDM0_SDI0_M1</PinFunc> · <PinFunc>PCIE20X1_1_PERSTN_M2</PinFunc> |
| <PinFunc>GPIO1_B3</PinFunc><br/><PinFunc>SPI0_CLK_M2</PinFunc> · <PinFunc>UART4_TX_M2</PinFunc> · <PinFunc>PDM1_CLK1_M1</PinFunc> | 43 | <PinNum>23</PinNum> | <PinNum>24</PinNum> | 44 | <PinFunc>GPIO1_B4</PinFunc><br/><PinFunc>SPI0_CS0_M2</PinFunc> · <PinFunc>UART7_RX_M2</PinFunc> · <PinFunc>PDM1_CLK0_M1</PinFunc> |
| <PinFunc kind="gnd">GND</PinFunc> | — | <PinNum>25</PinNum> | <PinNum>26</PinNum> | 45 | <PinFunc>GPIO1_B5</PinFunc><br/><PinFunc>SPI0_CS1_M2</PinFunc> · <PinFunc>UART7_TX_M2</PinFunc> |

## Buses exposed

| Bus | Pins | GPIO |
|---|---|---|
| I2C5 | 3 (SDA), 5 (SCL) | GPIO1_B7, GPIO1_B6 |
| UART6 | 8 (TX), 10 (RX) | GPIO1_D0, GPIO1_D1 |
| SPI0 | 19 (MOSI), 21 (MISO), 23 (CLK), 24 (CE0), 26 (CE1) | GPIO1_B2, GPIO1_B1, GPIO1_B3, GPIO1_B4, GPIO1_B5 |
| Power | 1, 17 (3.3V); 2, 4 (5V) | — |
| Ground | 6, 9, 14, 20, 25 | — |
