---
title: "USB routing (R5B)"
sidebar_label: "USB routing"
sidebar_position: 5
slug: "/r5b-usb"
---

# USB routing (R5B)

TBoard R5B has no USB connector. The RK3588S USB controllers sit on the module;
connectors, VBUS switches and Type-C logic live on the carrier board.

## Signals that have to reach the carrier board

| Signal group | Notes |
|---|---|
| USB 3.0 SuperSpeed TX / RX pairs | Differential, AC-coupled on the TX pair at the connector |
| USB 2.0 D+ / D- | Differential, shared with the SuperSpeed port on the same connector |
| VBUS (5 V) | Supplied and switched on the carrier board, never tied straight to a module rail |
| ID / OTG role strap | Decides host or device role for the OTG port |
| CC1 / CC2 | Type-C only — the SoC does not drive these, a CC or PD controller does |

The exact number of SuperSpeed and High-Speed ports, and which connector pin
group each one uses, is part of the 100-pin definition — see
[Board-to-board pinout](/r5b-pinout).

## Design notes

**SuperSpeed pairs.** 90 Ω differential, length-matched within the pair, with
AC coupling capacitors (0.1 µF) placed close to the connector on the TX pair.
Add an ESD array at the connector; a SuperSpeed port without ESD protection
fails after the first hot-plug event in the field.

**USB 2.0.** 90 Ω differential, ESD at the connector, and keep the pair away
from the SuperSpeed pairs and the RGMII clock.

**VBUS.** Every host port needs its own current-limited switch (typically 1.5 A
for a standard port) plus reverse-current protection. Do not connect VBUS
directly to a module rail: a device plugged into the port can back-feed it.

**Type-C.** A CC logic or PD controller is required on the carrier board —
the SoC does not drive CC1 / CC2, and without a controller the port stays in
the default role and never negotiates. This controller also decides the port
role, so "USB-C that can be either host or device" is a baseboard decision, not
a module one.

**Type-C with DP alt mode.** If the same connector carries DisplayPort, the
SuperSpeed lanes have to be switched by a mux between the USB controller and
the display path. The SoC side combo PHY provides the DP signal; the mux, the
CC controller and the orientation handling are all carrier board parts.

## Device tree

- `dr_mode` on each USB controller: `host`, `peripheral` or `otg`, matching the
  role the carrier board actually wires.
- Add a Type-C / PD controller node in the carrier board overlay if one is
  fitted, and point the role switch at it.
- Keep the PHY and controller nodes in the module dts.

## Related

- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [Network routing](/r5b-network) — Ethernet and PHY routing.
- [Hardware notes](/r5b-hardware-notes) — measurements still to be taken.
