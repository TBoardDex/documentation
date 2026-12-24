---
title: "7-inch DSI Display"
sidebar_label: "7-inch DSI Display"
sidebar_position: 4
slug: "/7inch-dsi-display"
---

# 7-inch DSI Display

The 7-inch DSI display is an **800 × 480 IPS** panel with a **MIPI DSI (2-lane)**
input on a **15-pin FFC**. It plugs into the R5A's MIPI DSI connector (CON15).

<img class="img-center" alt="7-inch DSI display" src="/img/7inch-dsi-display.png" />

## Specifications

<table class="camera-table">
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Size</td><td>7 inch</td></tr>
    <tr><td>Resolution</td><td>800 × 480</td></tr>
    <tr><td>Panel</td><td>IPS</td></tr>
    <tr><td>Interface</td><td>MIPI DSI (2-lane)</td></tr>
    <tr><td>Connector</td><td>15-pin FFC</td></tr>
    <tr><td>Backlight</td><td>External backlight header</td></tr>
  </tbody>
</table>

## Pinout (15-pin FFC)

<table class="camera-table">
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>3.3V</td><td>Power</td></tr>
    <tr><td>2</td><td>3.3V</td><td>Power</td></tr>
    <tr><td>3</td><td>GND</td><td>Ground</td></tr>
    <tr><td>4</td><td>I2C_SDA</td><td>I2C data</td></tr>
    <tr><td>5</td><td>I2C_SCL</td><td>I2C clock</td></tr>
    <tr><td>6</td><td>GND</td><td>Ground</td></tr>
    <tr><td>7</td><td>MIPI_D0+</td><td>MIPI DSI data lane 0 positive</td></tr>
    <tr><td>8</td><td>MIPI_D0-</td><td>MIPI DSI data lane 0 negative</td></tr>
    <tr><td>9</td><td>GND</td><td>Ground</td></tr>
    <tr><td>10</td><td>MIPI_CLK+</td><td>MIPI DSI clock positive</td></tr>
    <tr><td>11</td><td>MIPI_CLK-</td><td>MIPI DSI clock negative</td></tr>
    <tr><td>12</td><td>GND</td><td>Ground</td></tr>
    <tr><td>13</td><td>MIPI_D1+</td><td>MIPI DSI data lane 1 positive</td></tr>
    <tr><td>14</td><td>MIPI_D1-</td><td>MIPI DSI data lane 1 negative</td></tr>
    <tr><td>15</td><td>GND</td><td>Ground</td></tr>
  </tbody>
</table>

## Compatibility

### R5A (RK3588S)

The display plugs into the R5A's MIPI DSI FPC connector (CON15). Its 2-lane DSI
plus I2C4 (mux M3) signals match the R5A's `&dsi0` (VP3) and I2C4 M3 wiring. It
is the 7" 800 × 480 touchscreen the stock image configures by default (a TC358762
DSI→DPI bridge), so no device-tree change is needed. See
[Display (R5A)](/r5a-display).

<img class="img-center" alt="R5A connected to the 7-inch DSI display" src="/img/r5a-7inch-display-wiring.jpg" />

## Related

- [Display](/display) — DSI wiring rules and status checks.
- [Display (R5A)](/r5a-display) — DSI connector and panel DTS.
- [IMX219 Camera](/imx219-camera) and [OV13855 Camera](/ov13855-camera) — camera
  accessories.
