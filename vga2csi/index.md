---
layout: default
title: "VGA2CSI: VGA to CSI-2 converter"
nav: Overview
section: VGA2CSI
order: 1
draft: true
seo_title: "VGA2CSI: VGA to CSI-2 converter for Raspberry Pi 5 and other SBCs"
description: "VGA2CSI is a VGA to CSI converter for Raspberry Pi 5 and other single-board computers: VGA in up to 1920 × 1080 at 60 Hz, 4-lane MIPI CSI-2 out, VGA loop-out."
---

<p class="lead">VGA2CSI is a VGA to CSI converter: a VGA to MIPI CSI-2 bridge that turns the VGA output of a PC into a camera stream for a single-board computer, and passes the same picture on to a local monitor.</p>

<figure class="photo">
  <div class="frame"><img src="/assets/img/vga2csi-4-ports.jpg" alt="VGA2CSI seen from the VGA connector side" width="1200" height="1200" loading="lazy"></div>
  <figcaption>VGA in and VGA out on one edge; camera, power and EDID connectors on the others.</figcaption>
</figure>

## What you need

- A **host board with a 22-pin, 4-lane MIPI CSI-2 camera connector** (0.5 mm pitch) and a Linux kernel with the `tc358743` driver.
- A **5 V DC supply** for the board. The camera connector does not power it.
- A **VGA cable** from the PC, and optionally a second one to a monitor.

Tested hosts: **Raspberry Pi 5** and **KickPi K1 Mini** (RK3568). Other hosts with a 22-pin 4-lane connector and the same driver are expected to work but have not been tested yet; check the [troubleshooting](/vga2csi/troubleshooting/) page if yours does not.

## In the box

| Item | Use |
|---|---|
| VGA2CSI board | |
| 22-pin 0.5 mm FFC, Type A | Board (J3) to the host's camera connector |
| JST PH 2.0 2-pin power cable | 5 V to the board (J5) |

## Connectors

<figure>
  <div class="frame">{% include wf/board-map.svg %}</div>
  <figcaption>Top view. The shaded parts are the connectors you use.</figcaption>
</figure>

| Connector | Type | Connects to |
|---|---|---|
| J1 VGA IN | D-Sub 15, female | The PC's VGA output |
| J2 VGA OUT | D-Sub 15, female | A monitor (optional) |
| J3 CSI-2 | 22-pin 0.5 mm FFC | The host's camera connector |
| J4 EDID | 5-pin 2.54 mm header | Only for changing the EDID; see [EDID](/vga2csi/edid/) |
| J5 POWER | JST PH 2.0, 2-pin | 5 V DC |

## Dimensions

<figure>
  <div class="frame">{% include wf/board-dimensions.svg %}</div>
  <figcaption>73 × 90.7 mm, four M3 mounting holes on a 66.0 × 83.7 mm grid.</figcaption>
</figure>

## Specifications

| | |
|---|---|
| Video input | VGA, up to 1920 × 1080 at 60 Hz |
| Loop-out | VGA, same signal as the input |
| Video output | MIPI CSI-2, 4 data lanes |
| Colour encoding | YCbCr 4:2:2, BT.601, limited range |
| EDID | EEPROM on the board, empty when shipped, writable through J4, write-protected by default |
| Power | 5 V DC on J5 |
| Radios | None |

Next: [connect the hardware](/vga2csi/hardware/).
