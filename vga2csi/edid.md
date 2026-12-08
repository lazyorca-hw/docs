---
layout: default
title: EDID
nav: EDID
section: VGA2CSI
order: 4
draft: true
seo_title: "VGA2CSI EDID: set the resolutions the PC sees"
description: "Read and write the EDID EEPROM on VGA2CSI to choose which VGA resolutions and refresh rates the PC offers, up to 1080p60."
---

The PC reads an **EDID** over the VGA cable to learn which resolutions the "display" supports, and picks its output mode from it. On VGA2CSI that EDID is stored on the board, not taken from the monitor on VGA OUT. You only need this page if you want the PC to offer different modes.

## The default EDID

The board is meant to ship with an EDID that advertises:

| Mode | |
|---|---|
| 1920 × 1080 at 60 Hz | Preferred |
| 1280 × 1024, 1280 × 720, 1024 × 768, 800 × 600, 640 × 480 at 60 Hz | Also offered |

A download of this default image will be added here, so you can restore it after experimenting.

## Header J4

<figure class="small">
  <div class="frame">{% include wf/j4-edid.svg %}</div>
</figure>

| Pin | Name | Connect to |
|---|---|---|
| 1 | VIO | The host's 3.3 V (must match the host's I2C level) |
| 2 | GND | Ground |
| 3 | SDA | Host I2C data |
| 4 | SCL | Host I2C clock |
| 5 | WE | Write enable: high to write, otherwise leave open |

The memory is a 256-byte, 24C02-compatible I2C EEPROM at address `0x50`. SDA and SCL have pull-ups to VIO on the board. **WE** has a pull-down, so the EDID is read-only unless you raise it; connect it to a GPIO, or to VIO only while writing.

## Write a new EDID

1. Unplug the VGA cable from J1 (or switch the PC off). The PC uses the same memory and can disturb a write.
2. Wire J4 to the host's I2C pins as above. The board needs its 5 V supply.
3. Check that the memory answers (replace `N` with the I2C bus number):

   ```sh
   sudo i2cdetect -y N    # expect 50
   ```

4. Register it with the kernel's `at24` driver and save the current contents:

   ```sh
   echo 24c02 0x50 | sudo tee /sys/bus/i2c/devices/i2c-N/new_device
   sudo cat /sys/bus/i2c/devices/N-0050/eeprom > edid-backup.bin
   edid-decode edid-backup.bin
   ```

5. Check your new image. It must be 128 or 256 bytes, and every 128-byte block must end with a correct checksum:

   ```sh
   edid-decode --check my-edid.bin
   ```

6. Raise WE, write, then lower WE again:

   ```sh
   sudo dd if=my-edid.bin of=/sys/bus/i2c/devices/N-0050/eeprom bs=256 conv=fsync
   ```

7. Read it back and compare:

   ```sh
   sudo cat /sys/bus/i2c/devices/N-0050/eeprom | head -c $(stat -c %s my-edid.bin) | cmp - my-edid.bin && echo OK
   ```

8. Reconnect the VGA cable. The PC keeps its old copy until it detects the display again: replug the cable, reboot, or wake it from sleep.

> While WE is high, the PC on J1 can also write to the EDID. Keep WE low in normal use.

## Choosing modes

- The board captures up to **1920 × 1080 at 60 Hz**. Do not advertise anything higher.
- Offer the modes you want the PC to use, and put the one you want by default first (the preferred timing).
- Low modes such as 640 × 480 and 720 × 400 (BIOS text mode) depend on the host driver; see [troubleshooting](/vga2csi/troubleshooting/).
