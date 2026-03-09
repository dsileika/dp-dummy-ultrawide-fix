# DP Dummy Plug Ultrawide 120Hz Fix

Force **3440x1440 @ 120Hz** on NVIDIA GPUs with cheap DisplayPort dummy plugs for [Sunshine](https://github.com/LizardByte/Sunshine)/[Moonlight](https://github.com/moonlight-stream) game streaming.

## The Problem

Cheap DP dummy plugs (like NÖRDIC DP1080P60) are detected as **DVI/TMDS adapters**, forcing the NVIDIA driver to use the TMDS transmitter with a **165 MHz pixel clock cap**. This limits you to 1920x1080@60Hz — no ultrawide, no high refresh rate.

```
DFP-1: Internal DisplayPort → 2670 MHz max (unused!)
DFP-2: Internal TMDS        →  165 MHz max (dummy plug lands here)
```

`ModeValidation` overrides can't help — this is a hardware transmitter limit, not a software check.

## The Fix

Force the NVIDIA driver to use the **DP native transmitter** (DFP-1, 2670 MHz) instead of TMDS (DFP-2, 165 MHz) via `ConnectedMonitor = "DFP-1"`, combined with a custom EDID containing the ultrawide mode and full `ModeValidation` overrides.

## Requirements

- NVIDIA GPU (tested on RTX 4080, should work on any modern NVIDIA GPU)
- NVIDIA proprietary driver installed
- DisplayPort dummy plug
- Linux with X11 (tested on Linux Mint 22)

## Install

```bash
sudo bash setup-dp-dummy-uw120.sh
sudo reboot
```

After reboot, verify:

```bash
xrandr | head -3
# Should show: 3440x1440 @ 120Hz on DP-0

apply-uw120
# Helper to check/apply the mode
```

## Revert

```bash
sudo bash setup-dp-dummy-uw120.sh --revert
sudo reboot
```

Or quick fix via SSH if display is broken:

```bash
sudo rm /etc/X11/xorg.conf.d/10-nvidia-dummy.conf
sudo systemctl restart display-manager
```

## What It Installs

| File | Purpose |
|------|---------|
| `/etc/X11/xorg.conf.d/10-nvidia-dummy.conf` | Xorg config: forces DFP-1, custom EDID, ModeValidation overrides |
| `/etc/X11/edid/dp1-uw120.bin` | Custom 256-byte EDID with 3440x1440@120Hz, HDMI 2.0 VSDB |
| `/usr/local/bin/apply-uw120` | Helper script to verify/apply display mode |

## Custom EDID Contents

| Mode | Pixel Clock | Purpose |
|------|-------------|---------|
| 1920x1080@60Hz | 148.50 MHz | Preferred/fallback |
| 3440x1440@120Hz | 654.72 MHz | Target streaming mode |
| 1920x1080@120Hz | 297.00 MHz | Fallback high refresh |
| 2560x1440@60Hz | 241.50 MHz | Standard QHD |
| 3440x1440@60Hz | 319.24 MHz | Ultrawide fallback |

Includes HDMI 1.4 + 2.0 Vendor Specific Data Blocks (600 MHz TMDS max, SCDC) and display range limits (660 MHz max, 200 Hz V-refresh).

## Troubleshooting

**Display broken after install:**
SSH in and remove the config (see Revert above).

**Still stuck on TMDS/165 MHz:**
Your dummy plug may use a different DFP index. Check the log:
```bash
grep -i "Internal DisplayPort\|Internal TMDS" /var/log/Xorg.0.log
```
Edit the `ConnectedMonitor` value in the xorg config to match the `Internal DisplayPort` DFP number.

**Mode available but not auto-selected:**
```bash
apply-uw120
```

**Check full mode validation log:**
```bash
grep -iE 'reject|validated|DFP|TMDS|pixel clock' /var/log/Xorg.0.log
```

## How It Works (Technical Details)

1. DP dummy plugs often wire hot-plug detect pins for TMDS compatibility (DP++ passive adapter mode)
2. NVIDIA driver sees TMDS → routes to Internal TMDS transmitter (165 MHz single-link DVI cap)
3. `ConnectedMonitor = "DFP-1"` overrides detection, forcing the Internal DisplayPort transmitter (2670 MHz)
4. `CustomEDID` provides modes the dummy plug's original EDID doesn't include
5. `ModeValidation` with `NoExtendedGpuCapabilitiesCheck` and `NoGpuTimingCheck` bypasses remaining hardware checks
6. The display output is on **DP-0** (DP native path) instead of DP-1 (TMDS path) — same physical port

## License

MIT
