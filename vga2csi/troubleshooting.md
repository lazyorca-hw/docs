---
layout: default
title: Troubleshooting
nav: Troubleshooting
section: VGA2CSI
order: 5
draft: true
seo_title: "VGA2CSI troubleshooting: no signal, wrong colours, blank monitor"
description: "Fixes for VGA2CSI when the host does not find the board, reports no signal, shows wrong colours, or the loop-out monitor stays blank."
---

## The host does not find the board

`i2cdetect` shows nothing at `0f`, or the driver does not probe.

- **No 5 V on J5.** The board does not take power from the camera connector.
- **Wrong cable type.** Only a Type A FFC works; see [hardware setup](/vga2csi/hardware/#2-camera-cable-j3-to-the-host).
- **Cable not fully inserted or latched**, at either end, or inserted with the contacts facing the wrong way.
- **Wrong I2C bus** in the device tree. Use the bus of the camera connector the cable is in.

## `--query-dv-timings` reports no signal

- The PC is off, asleep, or sending to another output. Check that the monitor on VGA OUT shows a picture.
- The PC is sending a mode above 1920 × 1080 at 60 Hz. Lower it, or check the [EDID](/vga2csi/edid/).

## Colours look wrong

Reds too strong and greens too weak means the software decoded the stream as BT.709. The board always sends **BT.601, limited range**; set that explicitly.

## Some low resolutions do not capture

With some host drivers, low PC modes such as 640 × 480 or 720 × 400 (the text mode most BIOS screens use) capture as a striped picture or stop after the first frame, while 1024 × 768 and above work. This is a buffer setting in the host driver, not a board fault. A fix is being tested and will be published here.

## The monitor on VGA OUT is blank

- The board needs 5 V for the loop-out too.
- The PC chose its mode from the board's EDID, not from the monitor's. If the monitor cannot show that mode, change the [EDID](/vga2csi/edid/).

## The PC offers the wrong resolutions

The PC caches the EDID. After changing it, replug the VGA cable or reboot the PC.

## Still stuck?

Write to [hello@lazyorca.com](mailto:hello@lazyorca.com) with your host board, kernel version and the output of `dmesg | grep -i tc358743`.
