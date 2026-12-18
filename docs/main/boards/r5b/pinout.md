---
title: "R5B board-to-board pinout"
sidebar_label: "Board-to-board pinout"
sidebar_position: 2
slug: "/r5b-pinout"
---

# R5B board-to-board pinout

TBoard R5B exposes the RK3588S resource through three **100-pin board-to-board
connectors** on the back of the module: **J1**, **J2** and **J3**. This page
documents the signal assignment of those three connectors.

Signal names follow the RK3588S datasheet naming. The carrier board is
responsible for level shifting and ESD protection on exposed ports. Power rails
are supplied **to** the module from the carrier board; the 3.3 V and 1.8 V
rails are **outputs** of the module for the carrier board's IO references.

:::caution
`Reserved` pins are floating — do not connect anything to them. `PWRON_L`,
`PMIC_RESET_L` and the `SARADC_INx` pins are active control/analog signals, not
general-purpose GPIO.
:::

## Connector overview

| Connector | Main signal groups |
|---|---|
| J1 | GPIO banks 0/1/4, UART2 console, SDMMC (microSD), SARADC, power/control |
| J2 | Type-C USB2 OTG, MIPI CSI0 (D-PHY RX), MIPI DSI0 (D-PHY TX), HDMI 2.1 TX |
| J3 | USB2 host, Type-C SS/DP, MIPI CSI1, GMAC (RGMII), I2S0, PCIe2/SATA, GPIO bank 3 |

## J1 (100-pin) — GPIO, SDMMC, power and control

| Pin | Signal | Description |
|---|---|---|
| 1 | GND | Ground |
| 2 | GND | Ground |
| 3 | Reserved | Floating — do not connect |
| 4 | Reserved | Floating — do not connect |
| 5 | Reserved | Floating — do not connect |
| 6 | Reserved | Floating — do not connect |
| 7 | GND | Ground |
| 8 | GND | Ground |
| 9 | Reserved | Floating — do not connect |
| 10 | Reserved | Floating — do not connect |
| 11 | Reserved | Floating — do not connect |
| 12 | Reserved | Floating — do not connect |
| 13 | GND | Ground |
| 14 | GND | Ground |
| 15 | Reserved | Floating — do not connect |
| 16 | Reserved | Floating — do not connect |
| 17 | Reserved | Floating — do not connect |
| 18 | Reserved | Floating — do not connect |
| 19 | Reserved | Floating — do not connect |
| 20 | Reserved | Floating — do not connect |
| 21 | GPIO4_A4 | 3.3 V GPIO — I2C3_SCL_M2 / UART0_RX_M2 / SPI2_MISO_M1 |
| 22 | GND | Ground |
| 23 | GND | Ground |
| 24 | GPIO1_C0 | 3.3 V / 1.8 V GPIO — I2C3_SDA_M0 / UART3_RX_M0 / SPI4_MISO_M0 |
| 25 | GPIO1_B0 | 3.3 V / 1.8 V GPIO — PDM1_SDI1_M1 / SPI2_CS1_M0 |
| 26 | GPIO1_C1 | 3.3 V / 1.8 V GPIO — I2C3_SCL_M0 / UART3_TX_M0 / SPI4_MOSI_M0 |
| 27 | GPIO1_B1 | 3.3 V / 1.8 V GPIO — PDM1_SDI2_M1 / SPI0_MISO_M2 |
| 28 | GPIO1_A2 | 3.3 V / 1.8 V GPIO — I2C4_SDA_M3 / UART6_RTSN_M1 / PWM0_M2 / SPI4_CLK_M2 |
| 29 | GPIO1_B2 | 3.3 V / 1.8 V GPIO — PDM1_SDI3_M1 / UART4_RX_M2 / SPI0_MOSI_M2 |
| 30 | GPIO1_A3 | 3.3 V / 1.8 V GPIO — I2C4_SCL_M3 / UART6_CTSN_M1 / PWM1_M2 / SPI4_CS0_M2 |
| 31 | GPIO1_B3 | 3.3 V / 1.8 V GPIO — PDM1_CLK1_M1 / UART4_TX_M2 / SPI0_CLK_M2 |
| 32 | GND | Ground |
| 33 | GND | Ground |
| 34 | GPIO1_A4 | 3.3 V / 1.8 V GPIO — SPI2_MISO_M0 |
| 35 | GPIO1_D6 | 3.3 V GPIO — MIPI_CAMERA3_CLK_M0 / I2C8_SCL_M2 / UART1_RTSN_M1 / PWM14_M2 |
| 36 | GPIO1_D7 | 3.3 V GPIO — MIPI_CAMERA4_CLK_M0 / I2C8_SDA_M2 / UART1_CTSN_M1 / PWM15_IR_M3 |
| 37 | GPIO1_B4 | 3.3 V / 1.8 V GPIO — PDM1_CLK0_M1 / UART7_RX_M2 / SPI0_CS0_M2 |
| 38 | GPIO1_A5 | 3.3 V / 1.8 V GPIO — HDMI_TX0_HPD_M0 / SPI2_MOSI_M0 |
| 39 | GPIO1_B5 | 3.3 V / 1.8 V GPIO — UART7_TX_M2 / SPI0_CS1_M2 |
| 40 | GPIO1_A6 | 3.3 V / 1.8 V GPIO — SPI2_CLK_M0 |
| 41 | GPIO1_B6 | 3.3 V / 1.8 V GPIO — MIPI_CAMERA1_CLK_M0 / SPDIF0_TX_M0 / I2C5_SCL_M3 / UART1_TX_M1 |
| 42 | GND | Ground |
| 43 | GND | Ground |
| 44 | GPIO1_A7 | 3.3 V / 1.8 V GPIO — PDM1_SDI0_M1 / PCIE20X1_1_PERSTN_M2 / PWM3_IR_M3 / SPI2_CS0_M0 |
| 45 | GPIO1_B7 | 3.3 V / 1.8 V GPIO — MIPI_CAMERA2_CLK_M0 / SPDIF1_TX_M0 / I2C5_SDA_M3 / UART1_RX_M1 / PWM13_M2 |
| 46 | GPIO1_C4 | 3.3 V / 1.8 V GPIO — PDM0_CLK1_M0 / I2C2_SDA_M3 / PWM11_IR_M2 / SPI4_CS1_M0 |
| 47 | GPIO0_C2 | 3.3 V / 1.8 V GPIO — PMIC_SLEEP4 |
| 48 | GPIO1_C6 | 3.3 V / 1.8 V GPIO — PDM0_CLK0_M0 / I2C4_SDA_M4 / PWM15_IR_M2 |
| 49 | GPIO1_D5 | 3.3 V / 1.8 V GPIO — PDM0_SDI0_M0 / SPI1_CS1_M2 |
| 50 | GPIO1_D0 | 3.3 V / 1.8 V GPIO — I2S0_SDO1 / I2C7_SCL_M0 / UART6_TX_M2 / SPI1_MISO_M2 |
| 51 | UART2_RX_M0 | 3.3 V / 1.8 V GPIO (GPIO0_B6) — debug console RX; I2S1_SCLK_M1 / JTAG_TMS_M2 / I2C1_SDA_M0 |
| 52 | GND | Ground |
| 53 | GND | Ground |
| 54 | GPIO1_D1 | 3.3 V / 1.8 V GPIO — I2S0_SDO2 / I2S0_SDI3 / PDM0_SDI1_M0 / I2C7_SDA_M0 / UART6_RX_M2 / SPI1_MOSI_M2 |
| 55 | UART2_TX_M0 | 3.3 V / 1.8 V GPIO (GPIO0_B5) — debug console TX; I2S1_MCLK_M1 / JTAG_TCK_M2 / I2C1_SCL_M0 |
| 56 | GPIO1_D2 | 3.3 V / 1.8 V GPIO — I2S0_SDO3 / I2S0_SDI2 / PDM0_SDI2_M0 / I2C1_SCL_M4 / UART4_TX_M0 / PWM0_M1 / SPI1_CLK_M2 |
| 57 | SDMMC_CLK | SD card clock — PDM1_CLK0_M0 / TEST_CLKOUT_M0 / CAN0_RX_M1 / UART5_TX_M0 (GPIO4_D5) |
| 58 | GPIO1_D3 | 3.3 V / 1.8 V GPIO — I2S0_SDI1 / PDM0_SDI3_M0 / I2C1_SDA_M4 / UART4_RX_M0 / PWM1_M1 / SPI1_CS0_M2 |
| 59 | GND | Ground |
| 60 | GND | Ground |
| 61 | SDMMC_D3 | SD card data 3 — PDM1_SDI0_M0 / JTAG_TMS_M0 / I2C8_SDA_M0 / UART5_RTSN_M0 / PWM10_M1 (GPIO4_D3) |
| 62 | SDMMC_CMD | SD card command — PDM1_CLK1_M0 / MCU_JTAG_TCK_M0 / CAN0_TX_M1 / UART5_RX_M0 / PWM7_IR_M1 (GPIO4_D4) |
| 63 | SDMMC_D0 | SD card data 0 — PDM1_SDI3_M0 / JTAG_TCK_M1 / I2C3_SCL_M4 / UART2_TX_M1 / PWM8_M1 (GPIO4_D0) |
| 64 | Reserved | Do not connect |
| 65 | GND | Ground |
| 66 | GND | Ground |
| 67 | SDMMC_D1 | SD card data 1 — PDM1_SDI2_M0 / JTAG_TMS_M1 / I2C3_SDA_M4 / UART2_RX_M1 / PWM9_M1 (GPIO4_D1) |
| 68 | SARADC_IN1 | 12-bit ADC input, max 1.8 V — internally pulled up via 10 K to 1.8 V (RECOVERY) |
| 69 | SDMMC_D2 | SD card data 2 — PDM1_SDI1_M0 / JTAG_TCK_M0 / I2C8_SCL_M0 / UART5_CTSN_M0 (GPIO4_D2) |
| 70 | Reserved | Floating — do not connect |
| 71 | GND | Ground |
| 72 | Reserved | Floating — do not connect |
| 73 | Reserved | Do not connect |
| 74 | GND | Ground |
| 75 | SDMMC_PWREN | SD card power-switch enable (GPIO4_B4, 3.3 V) — SPI2_CLK_M2 / PMU_DEBUG |
| 76 | GPIO0_A4 | 1.8 V GPIO — SDMMC_DET (SD card detect) |
| 77 | VBUS | 4.75–5.25 V main power input |
| 78 | GPIO_VREF | IO reference input — 3.3 V for 3.3 V GPIO, 1.8 V for 1.8 V GPIO |
| 79 | VBUS | 4.75–5.25 V main power input |
| 80 | I2C6_SCL_M3 | I2C clock (GPIO4_B1, 3.3 V) — MIPI_CAMERA0_CLK_M0 / I2S1_SDO0_M0 / UART8_RX_M0 |
| 81 | VBUS | 4.75–5.25 V main power input |
| 82 | I2C6_SDA_M3 | I2C data (GPIO4_B0, 3.3 V) — CIF_CLKIN / I2S1_SDI3_M0 / UART8_TX_M0 / SPI2_CS1_M1 |
| 83 | VBUS | 4.75–5.25 V main power input |
| 84 | VCC_3V3_S3 | 3.3 V ±2.5 % power output, 300 mA per pin |
| 85 | VBUS | 4.75–5.25 V main power input |
| 86 | VCC_3V3_S3 | 3.3 V ±2.5 % power output, 300 mA per pin |
| 87 | VBUS | 4.75–5.25 V main power input |
| 88 | VCC_1V8_S3 | 1.8 V ±2.5 % power output, 300 mA per pin |
| 89 | Reserved | Floating — do not connect |
| 90 | VCC_1V8_S3 | 1.8 V ±2.5 % power output, 300 mA per pin |
| 91 | Reserved | Floating — do not connect |
| 92 | PMIC_RESET_L | Bidirectional reset — drive low to reset the SoC |
| 93 | SARADC_IN0_BOOT | 12-bit ADC input, max 1.8 V — internally pulled up to 1.8 V |
| 94 | SARADC_IN3 | 12-bit ADC input, max 1.8 V |
| 95 | GPIO4_B6 | 3.3 V GPIO — BT1120_D12 / SATA0_ACT_LED_M0 / I2C5_SCL_M1 / PWM13_M1 / SPI3_MOSI_M1 |
| 96 | SARADC_IN2 | 12-bit ADC input, max 1.8 V |
| 97 | GPIO4_A7 | 3.3 V GPIO — CIF_D7 / I2S1_SDI2_M0 / I2C5_SDA_M2 / SPI2_CS0_M1 |
| 98 | GND | Ground |
| 99 | PWRON_L | Power key — drive low to power on/off; internally pulled up to VBUS |
| 100 | GPIO4_A5 | 3.3 V GPIO — CIF_D5 / I2S1_SDI0_M0 / I2C3_SDA_M2 / UART3_TX_M2 / SPI2_MOSI_M1 |

## J2 (100-pin) — Type-C USB2, MIPI CSI0, MIPI DSI0, HDMI

| Pin | Signal | Description |
|---|---|---|
| 1 | TYPEC0_USB20_OTG_ID | Type-C USB2 OTG ID |
| 2 | GPIO1_A0 | 3.3 V GPIO — PCIE_CLKREQN / DP0_HPDIN_M2 / I2C2_SDA_M4 / UART6_RX_M1 / SPI4_MISO_M2 |
| 3 | TYPEC0_USB20_OTG_DM | Type-C USB2 OTG D− |
| 4 | GPIO1_A1 | 3.3 V GPIO — PCIE_WAKEN / I2C2_SCL_M4 / UART6_TX_M1 / SPI4_MOSI_M2 |
| 5 | TYPEC0_USB20_OTG_DP | Type-C USB2 OTG D+ |
| 6 | GPIO4_A6 | 3.3 V GPIO — CIF_D6 / I2S1_SDI1_M0 / I2C5_SCL_M2 / UART3_RX_M2 / SPI2_CLK_M1 |
| 7 | GND | Ground |
| 8 | GND | Ground |
| 9 | GPIO4_A2 | 3.3 V GPIO — PCIE20_PERSTn_3V3_L / CIF_D2 / I2S1_LRCK_M0 / PCIE20X1_1_PERSTN_M1 / SPI0_CLK_M1 |
| 10 | PCIE20_2_REFCLKP | PCIe2 reference clock + |
| 11 | Reserved | Floating — do not connect |
| 12 | PCIE20_2_REFCLKN | PCIe2 reference clock − |
| 13 | GND | Ground |
| 14 | GND | Ground |
| 15 | MIPI_CSI0_D0N | MIPI CSI0 RX lane 0 − |
| 16 | SATA30_2_RXP | SATA3 / PCIe2 RX + |
| 17 | MIPI_CSI0_D0P | MIPI CSI0 RX lane 0 + |
| 18 | SATA30_2_RXN | SATA3 / PCIe2 RX − |
| 19 | GND | Ground |
| 20 | GND | Ground |
| 21 | MIPI_CSI0_D1N | MIPI CSI0 RX lane 1 − |
| 22 | SATA30_2_TXP | SATA3 / PCIe2 TX + |
| 23 | MIPI_CSI0_D1P | MIPI CSI0 RX lane 1 + |
| 24 | SATA30_2_TXN | SATA3 / PCIe2 TX − |
| 25 | GND | Ground |
| 26 | GND | Ground |
| 27 | MIPI_CSI0_CLK0N | MIPI CSI0 RX clock − |
| 28 | MIPI_DPHY0_RX_D0N | MIPI D-PHY0 RX lane 0 − / C-PHY0 trio0 |
| 29 | MIPI_CSI0_CLK0P | MIPI CSI0 RX clock + |
| 30 | MIPI_DPHY0_RX_D0P | MIPI D-PHY0 RX lane 0 + / C-PHY0 trio0 |
| 31 | GND | Ground |
| 32 | GND | Ground |
| 33 | MIPI_CSI0_D2N | MIPI CSI0 RX lane 2 − |
| 34 | MIPI_DPHY0_RX_D1N | MIPI D-PHY0 RX lane 1 − / C-PHY0 trio0 |
| 35 | MIPI_CSI0_D2P | MIPI CSI0 RX lane 2 + |
| 36 | MIPI_DPHY0_RX_D1P | MIPI D-PHY0 RX lane 1 + / C-PHY0 trio1 |
| 37 | GND | Ground |
| 38 | GND | Ground |
| 39 | MIPI_CSI0_D3N | MIPI CSI0 RX lane 3 − |
| 40 | MIPI_DPHY0_RX_CLKN | MIPI D-PHY0 RX clock − / C-PHY0 trio1 |
| 41 | MIPI_CSI0_D3P | MIPI CSI0 RX lane 3 + |
| 42 | MIPI_DPHY0_RX_CLKP | MIPI D-PHY0 RX clock + / C-PHY0 trio1 |
| 43 | Reserved | Floating — do not connect |
| 44 | GND | Ground |
| 45 | MIPI_CSI0_CLK1N | MIPI CSI0 RX clock 1 − |
| 46 | Reserved | Floating — do not connect |
| 47 | MIPI_CSI0_CLK1P | MIPI CSI0 RX clock 1 + |
| 48 | Reserved | Floating — do not connect |
| 49 | GPIO4_B5 | 3.3 V GPIO — HDMI0_TX_ON_H / UART9_RX_M1 / PWM12_M1 / SPI3_MISO_M1 |
| 50 | GND | Ground |
| 51 | HDMI_TX0_CEC_M0 | HDMI CEC (GPIO4_C1, 3.3 V) — BT1120_D15 / SPDIF1_TX_M2 / I2C8_SDA_M3 / PWM6_M1 |
| 52 | Reserved | Floating — do not connect |
| 53 | HDMI_TX0_SBDN | HDMI SB data − / eDP AUX − |
| 54 | Reserved | Floating — do not connect |
| 55 | GND | Ground |
| 56 | GND | Ground |
| 57 | MIPI_DPHY0_TX_D0N | MIPI DSI0 TX lane 0 − / C-PHY0 TX trio0 |
| 58 | HDMI_TX0_SBDP | HDMI SB data + / eDP AUX + |
| 59 | MIPI_DPHY0_TX_D0P | MIPI DSI0 TX lane 0 + / C-PHY0 TX trio0 |
| 60 | Reserved | Floating — do not connect |
| 61 | GND | Ground |
| 62 | GND | Ground |
| 63 | MIPI_DPHY0_TX_D1N | MIPI DSI0 TX lane 1 − / C-PHY0 TX trio0 |
| 64 | Reserved | Floating — do not connect |
| 65 | MIPI_DPHY0_TX_D1P | MIPI DSI0 TX lane 1 + / C-PHY0 TX trio1 |
| 66 | Reserved | Floating — do not connect |
| 67 | GND | Ground |
| 68 | GND | Ground |
| 69 | MIPI_DPHY0_TX_CLKN | MIPI DSI0 TX clock − / C-PHY0 TX trio1 |
| 70 | HDMI_TX0_D2P | HDMI TX lane 2 + / eDP lane 2 + |
| 71 | MIPI_DPHY0_TX_CLKP | MIPI DSI0 TX clock + / C-PHY0 TX trio1 |
| 72 | HDMI_TX0_D2N | HDMI TX lane 2 − / eDP lane 2 − |
| 73 | GND | Ground |
| 74 | GND | Ground |
| 75 | MIPI_DPHY1_TX_D0N | MIPI DSI1 TX lane 0 − / C-PHY1 TX trio0 |
| 76 | HDMI_TX0_D1P | HDMI TX lane 1 + / eDP lane 1 + |
| 77 | MIPI_DPHY1_TX_D0P | MIPI DSI1 TX lane 0 + / C-PHY1 TX trio0 |
| 78 | HDMI_TX0_D1N | HDMI TX lane 1 − / eDP lane 1 − |
| 79 | GND | Ground |
| 80 | GND | Ground |
| 81 | MIPI_DPHY1_TX_D1N | MIPI DSI1 TX lane 1 − / C-PHY1 TX trio0 |
| 82 | HDMI_TX0_D0P | HDMI TX lane 0 + / eDP lane 0 + |
| 83 | MIPI_DPHY1_TX_D1P | MIPI DSI1 TX lane 1 + / C-PHY1 TX trio1 |
| 84 | HDMI_TX0_D0N | HDMI TX lane 0 − / eDP lane 0 − |
| 85 | GND | Ground |
| 86 | GND | Ground |
| 87 | MIPI_DPHY1_TX_CLKN | MIPI DSI1 TX clock − / C-PHY1 TX trio1 |
| 88 | HDMI_TX0_D3P | HDMI TX lane 3 + / eDP lane 3 + |
| 89 | MIPI_DPHY1_TX_CLKP | MIPI DSI1 TX clock + / C-PHY1 TX trio1 |
| 90 | HDMI_TX0_D3N | HDMI TX lane 3 − / eDP lane 3 − |
| 91 | GND | Ground |
| 92 | GND | Ground |
| 93 | MIPI_DPHY1_TX_D2N | MIPI DSI1 TX lane 2 − / C-PHY1 TX trio2 |
| 94 | MIPI_DPHY1_TX_D3N | MIPI DSI1 TX lane 3 − / C-PHY1 TX trio2 |
| 95 | MIPI_DPHY1_TX_D2P | MIPI DSI1 TX lane 2 + / C-PHY1 TX trio2 |
| 96 | MIPI_DPHY1_TX_D3P | MIPI DSI1 TX lane 3 + (no C-PHY use) |
| 97 | GND | Ground |
| 98 | GND | Ground |
| 99 | HDMI_TX0_SDA_M0 | HDMI DDC SDA (GPIO4_C0, 3.3 V) — BT1120_D14 / PCIE20X1_2_WAKEN_M1 / I2C8_SCL_M3 |
| 100 | HDMI_TX0_SCL_M0 | HDMI DDC SCL (GPIO4_B7, 3.3 V) — BT1120_D13 / PCIE20X1_2_CLKREQN_M1 / I2C5_SDA_M1 |

## J3 (100-pin) — USB2 host, Type-C SS/DP, MIPI CSI1, GMAC, I2S0, PCIe/SATA

| Pin | Signal | Description |
|---|---|---|
| 1 | USB20_HOST1_DP | USB2 host 1 D+ |
| 2 | TYPEC0_SSTX2P | Type-C SS TX 2 + / DP0 TX 3 + |
| 3 | USB20_HOST1_DM | USB2 host 1 D− |
| 4 | TYPEC0_SSTX2N | Type-C SS TX 2 − / DP0 TX 3 − |
| 5 | GND | Ground |
| 6 | GND | Ground |
| 7 | TYPEC0_SBU1 | Type-C SBU 1 / DP0 AUX + |
| 8 | TYPEC0_SSRX2P | Type-C SS RX 2 + / DP0 TX 2 + |
| 9 | TYPEC0_SBU2 | Type-C SBU 2 / DP0 AUX − |
| 10 | TYPEC0_SSRX2N | Type-C SS RX 2 − / DP0 TX 2 − |
| 11 | GND | Ground |
| 12 | GND | Ground |
| 13 | USB20_HOST0_DP | USB2 host 0 D+ |
| 14 | TYPEC0_SSTX1N | Type-C SS TX 1 − / DP0 TX 1 − |
| 15 | USB20_HOST0_DM | USB2 host 0 D− |
| 16 | TYPEC0_SSTX1P | Type-C SS TX 1 + / DP0 TX 1 + |
| 17 | GND | Ground |
| 18 | GND | Ground |
| 19 | TYPEC0_SSRX1N | Type-C SS RX 1 − / DP0 TX 0 − |
| 20 | GPIO3_C6 | 1.8 V GPIO — CIF_D10 / SPI3_MISO_M3 |
| 21 | TYPEC0_SSRX1P | Type-C SS RX 1 + / DP0 TX 0 + |
| 22 | GPIO3_C7 | 1.8 V GPIO — CIF_D11 / PCIE20X1_2_CLKREQN_M0 / HDMI_TX0_SCL_M2 / I2C5_SCL_M0 / SPI3_MOSI_M3 |
| 23 | GND | Ground |
| 24 | GPIO3_D1 | 1.8 V GPIO — CIF_D13 / PCIE20X1_2_PERSTN_M0 / UART4_TX_M1 / PWM9_M2 / SPI0_MISO_M3 |
| 25 | MIPI_DPHY1_RX_CLKP | MIPI CSI1 RX clock + / C-PHY1 RX trio1 |
| 26 | GPIO3_D5 | 1.8 V GPIO — MCU_JTAG_TMS_M1 / UART9_TX_M2 / PWM11_IR_M3 / SPI0_CS1_M3 |
| 27 | MIPI_DPHY1_RX_CLKN | MIPI CSI1 RX clock − / C-PHY1 RX trio1 |
| 28 | GPIO3_D2 | 1.8 V GPIO — CIF_D14 / I2C7_SCL_M2 / UART9_RTSN_M2 / SPI0_MOSI_M3 |
| 29 | GND | Ground |
| 30 | GPIO3_D4 | 1.8 V GPIO — HDMI_TX0_HPD_M1 / MCU_JTAG_TCK_M1 / UART9_RX_M2 / SPI0_CS0_M3 |
| 31 | MIPI_DPHY1_RX_D1P | MIPI CSI1 RX lane 1 + / C-PHY1 RX trio1 |
| 32 | GND | Ground |
| 33 | MIPI_DPHY1_RX_D1N | MIPI CSI1 RX lane 1 − / C-PHY1 RX trio0 |
| 34 | GPIO3_B7 | 1.8 V GPIO — GMAC1_PTP_REF_CLK / I2C3_SCL_M1 / SPI1_MOSI_M1 |
| 35 | GND | Ground |
| 36 | GPIO3_C5 | 1.8 V GPIO — CIF_D9 / FSPI_CS1N_M2 / CAN2_TX_M0 / UART5_RX_M1 / SPI3_CS1_M3 |
| 37 | MIPI_DPHY1_RX_D0P | MIPI CSI1 RX lane 0 + / C-PHY1 RX trio0 |
| 38 | GPIO3_C4 | 1.8 V GPIO — CIF_D8 / FSPI_CS0N_M2 / CAN2_RX_M0 / UART5_TX_M1 / SPI3_CS0_M3 |
| 39 | MIPI_DPHY1_RX_D0N | MIPI CSI1 RX lane 0 − / C-PHY1 RX trio0 |
| 40 | GPIO3_D3 | 1.8 V GPIO — CIF_D15 / I2C7_SDA_M2 / UART9_CTSN_M2 / PWM10_M2 / SPI0_CLK_M3 |
| 41 | GND | Ground |
| 42 | GPIO3_A1 | 1.8 V GPIO — GMAC1_TXD3 / SDIO_D1_M1 / I2S3_SCLK / FSPI_D2_M2 / I2C6_SCL_M4 / PWM11_IR_M0 / SPI4_MOSI_M1 |
| 43 | GPIO3_D0 | 1.8 V GPIO — PCIE20x1_2_WAKEn_M0 / CIF_D12 / HDMI_TX0_SDA_M2 / I2C5_SDA_M0 / UART4_RX_M1 / PWM8_M2 / SPI3_CLK_M3 |
| 44 | GND | Ground |
| 45 | GND | Ground |
| 46 | GPIO3_B3 | 1.8 V GPIO — GMAC1_TXD0 / I2S2_SDO_M1 / UART2_RTSN |
| 47 | GPIO3_A0 | 1.8 V GPIO — GMAC1_TXD2 / SDIO_D0_M1 / I2S3_MCLK / FSPI_D0_M2 / I2C6_SDA_M4 / PWM10_M0 / SPI4_MISO_M1 |
| 48 | GPIO3_B2 | 1.8 V GPIO — GMAC1_TXER / I2S2_SDI_M1 / UART2_RX_M2 / PWM3_IR_M1 |
| 49 | GPIO3_B4 | 1.8 V GPIO — GMAC1_TXD1 / I2S2_MCLK_M1 / UART2_CTSN |
| 50 | GPIO3_C1 | 1.8 V GPIO — GMAC1_PPSCLK / UART7_RX_M1 / SPI1_CLK_M1 |
| 51 | GPIO3_B5 | 1.8 V GPIO — GMAC1_TXEN / I2S2_SCLK_M1 / CAN1_RX_M0 / UART3_TX_M1 / PWM12_M0 |
| 52 | GPIO3_A6 | 1.8 V GPIO — ETH1_REFCLKO_25M / MIPI_CAMERA1_CLK_M1 / I2C4_SCL_M0 |
| 53 | GPIO3_C3 | 1.8 V GPIO — GMAC1_MDIO / MIPI_TE1 / I2C8_SDA_M4 / UART7_CTSN_M1 / PWM15_IR_M0 / SPI1_CS1_M1 |
| 54 | GND | Ground |
| 55 | GND | Ground |
| 56 | GPIO3_B0 | 1.8 V GPIO — GMAC1_RXD1 / MIPI_CAMERA3_CLK_M1 / PWM9_M0 |
| 57 | GPIO3_B6 | 1.8 V GPIO — GMAC1_MCLKINOUT / I2S2_LRCK_M1 / CAN1_TX_M0 / UART3_RX_M1 / PWM13_M0 |
| 58 | GPIO3_A5 | 1.8 V GPIO — GMAC1_RXCLK / SDIO_CLK_M1 / MIPI_CAMERA0_CLK_M1 / FSPI_CLK_M2 / I2C4_SDA_M0 / UART8_CTSN_M1 |
| 59 | GPIO3_B1 | 1.8 V GPIO — GMAC1_RXDV_CRS / MIPI_CAMERA4_CLK_M1 / UART2_TX_M2 / PWM2_M1 |
| 60 | GPIO3_A7 | 1.8 V GPIO — GMAC1_RXD0 / MIPI_CAMERA2_CLK_M1 / PWM8_M0 |
| 61 | GPIO3_A2 | 1.8 V GPIO — GMAC1_RXD2 / SDIO_D2_M1 / I2S3_LRCK / FSPI_D2_M2 / UART8_TX_M1 / SPI4_CLK_M1 |
| 62 | GPIO3_A4 | 1.8 V GPIO — GMAC1_TXCLK / SDIO_CMD_M1 / I2S3_SDI / UART8_RTSN_M1 / SPI4_CS1_M1 |
| 63 | GPIO3_A3 | 1.8 V GPIO — GMAC1_RXD3 / SDIO_D3_M1 / I2S3_SDO / FSPI_D3_M2 / UART8_RX_M1 / SPI4_CS0_M1 |
| 64 | GND | Ground |
| 65 | GND | Ground |
| 66 | GPIO0_B0 | 1.8 V GPIO — SPI2_CS1_M2 / I2C1_SCL_M1 / UART0_RX_M1 |
| 67 | GPIO0_A0 | 1.8 V GPIO — REFCLK_OUT |
| 68 | I2S0_MCLK | I2S0 master clock (GPIO1_C2, 1.8 V) — I2C6_SDA_M1 / UART3_RTSN / PWM3_IR_M2 / SPI4_CLK_M0 |
| 69 | I2S0_LRCK | I2S0 frame clock (GPIO1_C5, 1.8 V) — I2C2_SCL_M3 / UART4_RTSN |
| 70 | I2S0_SDO0 | I2S0 serial data out (GPIO1_C7, 1.8 V) — I2C4_SCL_M4 / UART4_CTSN |
| 71 | I2S0_SCLK | I2S0 bit clock (GPIO1_C3, 1.8 V) — I2C6_SCL_M1 / UART3_CTSN / PWM7_IR_M2 / SPI4_CS0_M0 |
| 72 | GPIO3_C0 | 1.8 V GPIO — GMAC1_PPSTRIG / I2C3_SDA_M1 / UART7_TX_M1 / SPI1_MISO_M1 |
| 73 | I2S0_SDI0 | I2S0 serial data in (GPIO1_D4, 1.8 V) |
| 74 | GND | Ground |
| 75 | GND | Ground |
| 76 | PCIE20_0_REFCLKP | PCIe2 port 0 / SATA0 reference clock + |
| 77 | GPIO0_D5 | 1.8 V GPIO — I2S1_SDO3_M1 / CPU_BIG1_AVS / I2C1_SDA_M2 / CAN2_TX_M1 / HDMI_TX0_SCL_M1 / SPI3_CS1_M2 / SATA_MP_SWITCH |
| 78 | PCIE20_0_REFCLKN | PCIe2 port 0 / SATA0 reference clock − |
| 79 | GPIO0_C7 | 1.8 V GPIO — I2S1_SDI2_M1 / PDM0_SDI0_M1 / I2C6_SDA_M0 / UART1_RTSN_M2 / PWM6_M0 / SPI0_MISO_M0 |
| 80 | GND | Ground |
| 81 | GPIO0_D4 | 1.8 V GPIO — I2S1_SDO2_M1 / PDM0_SDI2_M1 / PWM3_IR_M0 / I2C1_SCL_M2 / CAN2_RX_M1 / HDMI_TX0_SDA_M1 / SPI3_CS0_M2 / SATA_CPDET |
| 82 | PCIE20_0_TXP | PCIe2 port 0 / SATA0 TX + |
| 83 | GPIO0_C4 | 1.8 V GPIO — PDM0_CLK1_M1 / PWM2_M0 / UART0_RX_M0 / I2C4_SDA_M2 / DP0_HPDIN_M1 |
| 84 | PCIE20_0_TXN | PCIe2 port 0 / SATA0 TX − |
| 85 | GPIO0_D3 | 1.8 V GPIO — LITCPU_AVS / SPI3_CLK_M2 |
| 86 | GND | Ground |
| 87 | GND | Ground |
| 88 | PCIE20_0_RXN | PCIe2 port 0 / SATA0 RX − |
| 89 | GPIO0_D0 | 1.8 V GPIO — I2S1_SDI3_M1 / PDM0_SDI1_M1 / I2C6_SCL_M0 / UART1_CTSN_M2 / PWM7_IR_M0 / SPI3_MISO_M2 |
| 90 | PCIE20_0_RXP | PCIe2 port 0 / SATA0 RX + |
| 91 | GPIO3_C2 | 1.8 V GPIO — GMAC1_MDC / MIPI_TE0 / I2C8_SCL_M4 / UART7_RTSN_M1 / PWM14_M0 / SPI1_CS0_M1 |
| 92 | GND | Ground |
| 93 | GPIO4_A3 | 3.3 V GPIO — CIF_D3 / BT1120_D3 / I2S1_SCLK_M0 / UART0_TX_M2 |
| 94 | GPIO0_C5 | 1.8 V GPIO — I2S1_SDI0_M1 / GPU_AVS / UART0_TX_M0 / I2C4_SCL_M2 / PWM4_M0 |
| 95 | GPIO4_B3 | 3.3 V GPIO — CAN1_TX_M1 / CIF_VSYNC / I2S1_SDO2_M0 / PCIE20X1_2_BUTTON_RSTN / I2C7_SDA_M3 / UART8_CTSN_M0 / PWM15_IR_M1 |
| 96 | GPIO0_B2 | 1.8 V GPIO — CLK32K_IN / CLK32K_OUT0 |
| 97 | GPIO4_B2 | 3.3 V GPIO — CAN1_RX_M1 / CIF_HREF / I2S1_SDO1_M0 / PCIE20X1_1_BUTTON_RSTN / I2C7_SCL_M3 / UART8_RTSN_M0 / PWM14_M1 / SPI0_CS0_M1 |
| 98 | GPIO0_C6 | 1.8 V GPIO — I2S1_SDI1_M1 / NPU_AVS / UART0_RTSN / PWM5_M1 / SPI0_CLK_M0 / SATA_CP_POD |
| 99 | GND | Ground |
| 100 | GND | Ground |

## Signal groups carried on the connectors

| Group | Signals |
|---|---|
| Display | HDMI 2.1 TX (D0–D3, SB, SDA/SCL, CEC, HPD), DP (via Type-C SS lanes), MIPI DSI0/DSI1 TX |
| Camera | MIPI CSI0 (D-PHY0 RX, 4 lanes + 2 clocks), MIPI CSI1 (D-PHY1 RX) |
| Network | GMAC1 RGMII (TXD0–3, TXCLK, TXEN, TXER, RXD0–3, RXCLK, RXDV, MDIO, MDC, MCLK) |
| USB | USB2 host 0/1, Type-C USB2 OTG, Type-C SuperSpeed TX/RX ×2 |
| Audio | I2S0 (MCLK/SCLK/LRCK/SDO0/SDI0), I2S1/2/3 via GPIO mux |
| Storage | SDMMC (CLK/CMD/D0–D3/DET/PWREN), PCIe2 port 0/2 + SATA0/2, SDIO mux |
| Debug and control | UART2 console, UART3/4/6/7/8/9, JTAG, PMIC_RESET_L, PWRON_L, SARADC_IN0–3 |
| Power | VBUS (in), VCC_3V3_S3 (out), VCC_1V8_S3 (out), GPIO_VREF, GND |

## Notes

- **Power rails.** VBUS (4.75–5.25 V) is the main input supplied by the carrier
  board. `VCC_3V3_S3` and `VCC_1V8_S3` are module outputs (300 mA per pin, 600 mA
  total per rail) for the carrier board's IO reference. `GPIO_VREF` selects the
  reference for the shared GPIO banks (3.3 V or 1.8 V).
- **Control pins.** `PWRON_L` (active low power key), `PMIC_RESET_L` (active low
  reset), and `SARADC_IN0_BOOT` / `SARADC_IN1` (RECOVERY) are system pins, not
  GPIO. Drive them only through the intended circuit.
- **Reserved pins** float; leave them unconnected.
- The carrier board is responsible for level shifting and ESD protection on
  exposed ports, and must check the current budget of each rail before design.
