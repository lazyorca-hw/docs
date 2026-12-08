---
layout: default
title: Connect the hardware
nav: Hardware setup
section: VGA2CSI
order: 2
draft: true
seo_title: "Connect VGA2CSI: camera cable, 5 V power and VGA"
description: "Mount VGA2CSI and connect the 22-pin CSI-2 camera cable to the host, 5 V power, the PC's VGA output and an optional monitor."
---

<figure>
  <div class="frame">{% include wf/connection.svg %}</div>
</figure>

Do all wiring with the host, the PC and the 5 V supply switched off.

## 1. Mount the board

Use the four M3 holes with standoffs. Keep metal away from the bottom side. Leave room on the right for the VGA plugs and on the left for the camera cable.

## 2. Camera cable (J3 to the host)

Use the **Type A** FFC from the box. On a Type A cable the exposed contacts are on the same side at both ends. A Type B cable reverses the pin order, which connects the host's 3.3 V to ground. Do not use one.

<figure>
  <div class="frame">{% include wf/ffc-type.svg %}</div>
  <figcaption>Look at both ends: on Type A the bare contacts face the same way.</figcaption>
</figure>

1. Lift the latch on J3.
2. Insert the cable with its **bare contacts facing the board**, square and fully home.
3. Press the latch down.
4. At the host, insert the other end into the camera connector the way the host's manual shows for a camera module, and latch it.

> **Pin 1** of J3 is at the end nearest the top edge of the board in the board map (the same edge as the J2 VGA OUT end).

## 3. Power (J5)

<figure class="small">
  <div class="frame">{% include wf/j5-power.svg %}</div>
</figure>

Plug the included power cable into J5. Pin 1 is **5 V**, pin 2 is **GND**; the board is marked "5V" and "GND" next to the connector. Connect the other end to a regulated 5 V supply.

> The board needs this supply even though it is connected to the host's camera connector. The camera connector only carries signals.

## 4. VGA

1. PC VGA output to **J1 VGA IN**.
2. Optional: a monitor to **J2 VGA OUT**. It shows the same picture as long as the board has 5 V, whether or not the host is capturing.

## 5. Power up

Switch on the 5 V supply and the host, then the PC. The PC reads the board's EDID over the VGA cable and picks its output mode from it; see [EDID](/vga2csi/edid/) to change the modes it offers.

Next: [Linux setup](/vga2csi/linux/).
