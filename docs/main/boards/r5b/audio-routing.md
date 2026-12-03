---
title: "Audio routing (R5B)"
sidebar_label: "Audio routing"
sidebar_position: 6
slug: "/r5b-audio"
---

# Audio routing (R5B)

TBoard R5B carries no audio connector and no audio codec. The RK3588S audio
interfaces sit on the module; codec, amplifier, jacks and speakers belong to the
carrier board.

## Who provides what

| Item | On the module | On the carrier board |
|---|---|---|
| I2S controllers | RK3588S I2S | — |
| Audio codec | — | ES8388 / NAU8822 class codec |
| Analog output | — | Amplifier plus speaker or headphone jack |
| Microphone input | — | Analog mic into the codec, or a PDM digital mic |
| HDMI audio | Embedded in the HDMI stream | Nothing extra — audio rides the HDMI link |
| S/PDIF | SoC S/PDIF | Optical or coaxial line driver, if used |

## Bus structure

| Signal | Purpose |
|---|---|
| SCLK (BCLK) | Bit clock |
| LRCK | Frame / word clock |
| SDO / SDI | Serial data out / in |
| MCLK | Master clock, typically 12.288 MHz or 24.576 MHz |
| I2C | Codec register control |
| PDM CLK / DATA | Digital microphone pair, if PDM mics are used |

## Design notes

- **Decide master and slave first.** Either the SoC generates BCLK / LRCK /
  MCLK and the codec follows, or the codec is master. Getting this backwards is
  the most common bring-up failure: no sound, and nothing useful in `dmesg`.
- BCLK = sample rate × bit depth × channels. For 48 kHz, 32-bit, stereo that is
  3.072 MHz. Check the codec datasheet accepts that ratio before committing.
- Route MCLK as its own net, with a series resistor, away from the data lines.
  A noisy MCLK shows up as clicks and pops, not as silence.
- Amplifier enable and headphone detect are SoC GPIOs. They have to reach the
  carrier board and be defined in the overlay.
- Keep analog audio traces away from switching regulators and the RGMII 125 MHz
  clock — both are strong noise sources on a small baseboard.

## Device tree

1. Add a `simple-audio-card` node in the carrier board overlay.
2. Create a `dai-link` that binds the SoC I2S node to the codec node.
3. Put the codec I2C address, amplifier enable and headphone-detect GPIOs in
   the overlay.
4. HDMI audio needs no extra work — it is part of the display stream.

## Pin assignment

The I2S, PDM and S/PDIF groups are part of the 100-pin connector definition.
See [Board-to-board pinout](/r5b-pinout); the connector table stays pending
until the module schematic with the connector pages is available.

## Related

- [Display routing](/r5b-display) — HDMI and DP, including embedded audio.
- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [Hardware notes](/r5b-hardware-notes) — measurements still to be taken.
