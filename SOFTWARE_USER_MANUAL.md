# CAM-AR0234-GS — Software User Manual (Raspberry Pi 5)

The CAM-AR0234-GS series is supported on Raspberry Pi by **Kurokesu's
open-source software stack**. Installation and configuration are documented
in the Kurokesu repository — **please follow its README to set up the
system**:

- **Driver & documentation (main reference)**:
  <https://github.com/Kurokesu/ar0234-rpi-driver>
- libcamera fork (only needed when building from source):
  <https://github.com/Kurokesu/libcamera> (`kurokesu` branch)

> **Tested configuration** (2026-12-21): Raspberry Pi 5, Raspberry Pi OS
> (Debian 13 Trixie), kernel 6.18.65+rpt-rpi-2712, one CAM-AR0234-GS-M
> (mono) on CAM0 and one CAM-AR0234-GS-C (color) on CAM1, both 4-lane.
> Both sensors detected and dual live preview verified using the Kurokesu
> stack installed from their apt archive (section "Install" in the
> Kurokesu README).

## 1. Installation (summary)

Follow the **Install** section of the Kurokesu README
(<https://github.com/Kurokesu/ar0234-rpi-driver#install>):

1. Power off the Pi, connect the camera(s) to the CSI port(s), then power on.
2. Update the system: `sudo apt update && sudo apt full-upgrade -y`, reboot.
3. Enable the Kurokesu apt archive and run:

   ```bash
   sudo apt install -y ar0234-rpi-dkms rpicam-apps
   ```

4. In `/boot/firmware/config.txt` set `camera_auto_detect=0`, add the
   `dtoverlay=ar0234` line(s) as described below, then `sudo reboot`.

The DKMS driver rebuilds automatically on kernel updates. If your kernel is
exactly `6.12.47+rpt-rpi-2712`, the precompiled package in
[raspberry_pi_driver/precompiler-driver](raspberry_pi_driver/precompiler-driver)
can be used instead.

## 2. Using two cameras (dual setup)

This is the only step that differs from the single-camera instructions in
the Kurokesu README: **each camera needs its own overlay line** in the
`[all]` section of `/boot/firmware/config.txt` — one plain line for the
CAM1 port, one with `cam0` for the CAM0 port:

```ini
[all]
dtoverlay=ar0234,cam0
dtoverlay=ar0234
```

(Append options per camera as needed, e.g. `dtoverlay=ar0234,cam0,4lane`.
Both Pi 5 CSI ports support 4-lane.) Then reboot.

Verify both sensors are detected:

```bash
rpicam-hello --list-cameras    # two "ar0234" entries must appear
dmesg | grep -i ar0234         # chip id, link frequency, lanes, mono/color
```

Select a camera by its index from the list (`0`/`1`; in the tested system
index 0 = CAM0 port, 1 = CAM1 port):

```bash
rpicam-hello -t 0 --camera 0          # preview camera 0
rpicam-hello -t 0 --camera 1          # preview camera 1
rpicam-still --camera 1 -n -o cam1.jpg

# both cameras at the same time (independent devices):
rpicam-vid -t 10000 --camera 0 -o cam0.h264 &
rpicam-vid -t 10000 --camera 1 -o cam1.h264 &
wait
```

Mono and color modules are **auto-detected** by the driver, and libcamera
selects the matching tuning file automatically — no extra configuration is
required.

## 3. Common commands

Preview/stills/video/high-frame-rate and raw V4L2 command examples are
summarized in
[raspberry_pi_driver/AR0234_COMMANDS.md](raspberry_pi_driver/AR0234_COMMANDS.md).
