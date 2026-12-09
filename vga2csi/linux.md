---
layout: default
title: Linux setup
nav: Linux setup
section: VGA2CSI
order: 3
draft: true
seo_title: "VGA2CSI Linux setup: device tree, tc358743 driver and v4l2 capture"
description: "Add VGA2CSI to the device tree, check that the tc358743 driver finds it, read the PC's video mode and capture frames with v4l2-ctl."
---

VGA2CSI appears to the host as a `tc358743` HDMI-to-CSI-2 bridge. The driver is part of mainline Linux (`CONFIG_VIDEO_TC358743`), so the host needs a device tree entry for it and nothing else.

## 1. Device tree

Add a node for the bridge on the I2C bus of the camera connector you used, and link its endpoint to the host's CSI-2 receiver. The board-side values are fixed:

| Property | Value |
|---|---|
| I2C address | `0x0f` |
| Reference clock | 27 MHz, on the board (declare a fixed clock) |
| Data lanes | 4, in order, no swaps |
| Clock lane | non-continuous |
| Link frequency | 297 MHz (594 Mbit/s per lane, enough for 1080p60) |
| Reset, interrupt | Not connected; leave both out (the driver polls) |

```dts
refclk_27m: vga2csi-refclk {
    compatible = "fixed-clock";
    #clock-cells = <0>;
    clock-frequency = <27000000>;
};

&i2c_camera {                 /* the camera connector's I2C bus on your host */
    status = "okay";

    vga2csi: tc358743@f {
        compatible = "toshiba,tc358743";
        reg = <0x0f>;
        clocks = <&refclk_27m>;
        clock-names = "refclk";

        port {
            vga2csi_out: endpoint {
                remote-endpoint = <&csi_in>;   /* your host's CSI-2 input */
                data-lanes = <1 2 3 4>;
                clock-lanes = <0>;
                clock-noncontinuous;
                link-frequencies = /bits/ 64 <297000000>;
            };
        };
    };
};
```

The names `i2c_camera` and `csi_in` depend on the host. Start from the host's own camera overlay and replace its sensor node with this one.

> **Raspberry Pi 5 and KickPi K1 Mini:** ready-made settings for the tested hosts will be published on this page.

## 2. Check that the board is found

```sh
dmesg | grep -i tc358743
v4l2-ctl --list-devices
media-ctl -p | grep -A3 tc358743
```

If the driver did not bind, look for the bridge on the camera bus (replace `N` with the bus number):

```sh
sudo i2cdetect -y N    # expect 0f, or UU when the driver holds it
```

Nothing at `0f` usually means no 5 V on J5 or a problem with the camera cable; see [troubleshooting](/vga2csi/troubleshooting/).

## 3. Read the PC's video mode

With the PC on and sending a picture, ask the bridge what it sees. Use the sub-device that `media-ctl -p` lists for `tc358743`:

```sh
v4l2-ctl -d /dev/v4l-subdev0 --query-dv-timings
v4l2-ctl -d /dev/v4l-subdev0 --set-dv-bt-timings query
```

The first command prints the resolution and refresh rate the PC is sending. The second makes the bridge use them. Run both again whenever the PC changes mode.

## 4. Capture

On hosts that route the camera through a media pipeline, set the same size on every pad first (see the host's camera documentation). Then capture 60 frames:

```sh
v4l2-ctl -d /dev/video0 \
  --set-fmt-video=width=1920,height=1080,pixelformat=UYVY \
  --stream-mmap --stream-count=60 --stream-to=capture.yuv
```

View the result:

```sh
ffplay -f rawvideo -pixel_format uyvy422 -video_size 1920x1080 capture.yuv
```

Or show it live with GStreamer:

```sh
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! autovideosink
```

## Colour

The stream is YCbCr 4:2:2 with the **BT.601** matrix and **limited** range, at every resolution including 1080p. Software that assumes BT.709 for HD sizes shows reds too strong and greens too weak; set BT.601 explicitly when converting.
