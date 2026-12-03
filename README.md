# Jio JODU51741 5G ODU — Permanent Fastboot Unlock Guide

[![Author](https://img.shields.io/badge/Author-DC%20Voltage-blue?style=for-the-badge&logo=github)](https://github.com/dc-voltage)
[![Telegram](https://img.shields.io/badge/Telegram-%40dc__voltage__network-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/dc_voltage_network)
[![License](https://img.shields.io/badge/Method-100%25%20Free-success?style=for-the-badge)](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock)
[![Target](https://img.shields.io/badge/Hardware-Jio%20JODU51741%20(SDX65)-orange?style=for-the-badge)](#)

> [!CAUTION]
> **SCAM ALERT — THIS REPOSITORY IS 100% FREE!**  
> This basic Fastboot & Root ADB unlock method is published **100% free** by **DC Voltage** ([`@dc_voltage_network`](https://t.me/dc_voltage_network)).  
> **DO NOT PAY SCAMMERS** who are reselling this public repository, its firmware images, or these instructions. If someone charges you for this free Fastboot unlock method, you are being scammed.

---

## 💖 Support the Developer / Donate

If this free guide saved you time or helped unlock your device, consider supporting future research and releases!

- **UPI ID:** `dcvoltage@ptaxis`
- **Official Telegram:** [@dc_voltage_network](https://t.me/dc_voltage_network)

<p align="center">
  <img src="donate-qr.png" alt="Donate via UPI - dcvoltage@ptaxis" width="240" />
  <br />
  <sub>Scan to donate via UPI: <code>dcvoltage@ptaxis</code></sub>
</p>

---

## 📋 Overview

> **Author:** [DC Voltage](https://github.com/dc-voltage)  
> **Telegram Community & Support:** [https://t.me/dc_voltage_network](https://t.me/dc_voltage_network)  
> **Target Hardware:** Reliance Jio JODU51741 5G ODU (Qualcomm SDX65 NAND)

This repository contains **only** the clean firmware images, unlocked UBI root filesystem, and beginner-friendly step-by-step instructions to permanently unlock the **Jio JODU51741 5G ODU** (Root ADB & persistent shell) via Fastboot.

> [!WARNING]
> **Hardware Risk Disclaimer:**  
> Follow every step carefully and double-check all file names and commands before flashing. **Incorrect flashing, power interruption during flashing, or using these files on a different device model can brick or permanently damage your ODU.** Proceed at your own risk—this guide is provided for educational and authorized engineering purposes only.

---

## 📦 Step 1: Download the Required Files

Download these files into **one folder** on your PC:

| File | Size | Direct Download | Description |
|---|---|---|---|
| `stock_boot_11m.img` | 11.5 MiB | [Download](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock/raw/main/stock_boot_11m.img) | Clean 11 MB stock boot kernel image |
| `stock_recovery_11m.img` | 11.5 MiB | [Download](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock/raw/main/stock_recovery_11m.img) | Clean 11 MB stock recovery kernel image |
| `unlocked_recoveryfs.ubi` | 85.2 MiB | [Download](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock/raw/main/unlocked_recoveryfs.ubi) | Root ADB & persistent shell enabled UBI container |
| `JODU51741_Fastboot_Unlock_Guide.docx` | 37 KB | [Download](https://github.com/dc-voltage/JODU51741-Fastboot-Unlock/raw/main/JODU51741_Fastboot_Unlock_Guide.docx) | Printable Word document version of this guide (optional) |

> **Or clone with Git LFS:**
> ```bash
> git lfs install
> git clone https://github.com/dc-voltage/JODU51741-Fastboot-Unlock.git
> cd JODU51741-Fastboot-Unlock
> ```
> *(If you download files manually, verify `unlocked_recoveryfs.ubi` is ~**85.2 MB**, not a ~130-byte text pointer.)*

---

## 💻 Step 2: Install Fastboot on Your PC

### Windows
1. Download **Android SDK Platform Tools** from Google: [platform-tools](https://developer.android.com/tools/releases/platform-tools).
2. Extract the ZIP and copy `fastboot.exe`, `AdbWinApi.dll`, and `AdbWinUsbApi.dll` into the same folder as your 3 downloaded image files.
3. If Windows does not detect the device in Fastboot mode, install **Qualcomm / Google USB Drivers** via Device Manager.
4. Open the folder, click the address bar at the top, type `cmd`, and press **Enter**.

### Linux (Ubuntu / Debian)
```bash
sudo apt update && sudo apt install -y fastboot adb
cd /path/to/JODU51741-Fastboot-Unlock
```

---

## 🔌 Step 3: Put the ODU into Fastboot Mode

1. Make sure the **JODU51741 ODU is powered OFF** (power unplugged).
2. Press and **hold the Reset button** on the **back side** of the ODU.
3. While still holding the Reset button, **connect power** to turn on the ODU (and connect the USB cable to your PC).
4. Release the Reset button after a few seconds, then check your terminal:
   ```bash
   fastboot devices
   ```
   You should see your device ID (for example: `f00849fc    fastboot`).

---

## 🛠️ Step 4: Flash the Unlock Images (Run in Order)

### 1. Clear Recovery Boot Loop
Reset the `misc` partition to clear any pending recovery boot flags:
```bash
fastboot erase misc
```

### 2. Flash Clean 11 MB Boot Kernel
```bash
fastboot flash boot stock_boot_11m.img
```

### 3. Flash Clean 11 MB Recovery Kernel
```bash
fastboot flash recovery stock_recovery_11m.img
```

### 4. Flash Unlocked Root & ADB UBI Image (`recoveryfs` & `system`)
Flash the unlocked UBI container to **both** `recoveryfs` and `system` partitions:
```bash
fastboot flash recoveryfs unlocked_recoveryfs.ubi
fastboot flash system unlocked_recoveryfs.ubi
```

### 5. Reboot the Device
```bash
fastboot reboot
```

---

## 🔒 Step 5: Jio Access Permanently OFF (Beginner Guide)

> [!IMPORTANT]
> **Why do this after unlocking?**  
> Even after unlocking via Fastboot, the ODU still runs Jio's background remote-management and telemetry services (`cwmpCPE`, `jio_edc`, `jio_heartbeat`). Blocking them permanently prevents Jio from remotely pushing firmware updates, changing settings, or locking your ODU again.

Wait ~30 seconds after `fastboot reboot` for the ODU to boot completely, then run these steps in your terminal (with USB connected):

### 1. Check ADB Connection
Make sure your PC detects the ODU:
```bash
adb devices
```
You should see your device ID followed by `device` (for example: `3382e69b    device`).

### 2. Switch ADB to Root (`adb root` + `sleep 2`)
- By default, `adb shell` logs in as a normal user (`uid=2000`), which does **not** have permission to edit system files or disable services.
- `adb root` restarts the ADB service on the ODU as **`uid=0(root)`**.
- `sleep 2` waits 2 seconds so ADB finishes restarting before your next command runs.

```bash
adb root
sleep 2
```

### 3. Permanently Disable Jio Services & Block Jio Servers
Copy and paste this entire block into your terminal and press **Enter**:

```bash
adb shell '
set -e
mount -o remount,rw /
trap "mount -o remount,ro / 2>/dev/null || true" EXIT

# 1. Stop & Mask Jio services (symlinks them to /dev/null so they never start on boot)
systemctl stop jio_edc.service jio_heartbeat.service cwmpCPE.service cwmpscript.service 2>/dev/null || true
systemctl mask jio_edc.service jio_heartbeat.service cwmpCPE.service cwmpscript.service

# 2. Block Jio ACS, Heartbeat, and EDC domains in /etc/hosts
sed -i "/acs\.oss\.jio\.com\|jiodeviceheartbeat\|jfdca\.net\|jiophone\.net/d" /etc/hosts
printf "127.0.0.1 acs.oss.jio.com cr.acs.oss.jio.com\n" >> /etc/hosts
printf "127.0.0.1 jiodeviceheartbeat-v6.jio.com dev.jiodeviceheartbeat.jio.com wfr.dinj.jfdca.net jpsit.jpdc.jiophone.net jpsit1.jpdc.jiophone.net\n" >> /etc/hosts

# 3. Disable CWMP / ACS in config files and NVRAM
sed -i "s/^EnableCWMP=1$/EnableCWMP=0/; s/^PeriodicInformEnable=1$/PeriodicInformEnable=0/" /etc/cfg/main/cwmp_V01.cfg /foxusr/broker/cwmp_V01.cfg 2>/dev/null || true
/bin/cfg -a CWMPENABLE=0 2>/dev/null || true
/bin/cfg -a CWMPPERIODICINFORMENABLE=0 2>/dev/null || true
/bin/cfg -a ACSSERVERURL=127.0.0.1 2>/dev/null || true
/bin/cfg -c 2>/dev/null || true

sync
'
```

**What this does (explained simply):**
- `mount -o remount,rw /` — Temporarily unlocks the read-only system partition so changes can be saved (and `trap ... EXIT` locks it back to `ro` safely when done).
- `systemctl stop` & `systemctl mask` — Stops Jio's remote management (`cwmpCPE`, `cwmpscript`) and telemetry (`jio_edc`, `jio_heartbeat`) services and permanently blocks them from starting on reboot.
- `/etc/hosts` — Redirects Jio's ACS/telemetry domains to `127.0.0.1` (nowhere).
- `/bin/cfg` & `cwmp_V01.cfg` — Turns off TR-069 (`CWMPENABLE=0`) in the ODU's saved configuration.

### 4. Verify Jio Access is Completely OFF
Run this check:
```bash
adb shell "systemctl list-unit-files | grep -iE 'jio|cwmp'; ps | grep -iE 'rjiledc|jio_hb|cwmp' | grep -v grep || echo 'JIO_LOCK_OK'"
```
All 4 Jio/CWMP services should show **`masked`**, and the last line should print **`JIO_LOCK_OK`**.

---

## ⚡ Quick All-in-One Copy-Paste Sequence

Once `fastboot devices` detects your ODU:

```bash
fastboot erase misc
fastboot flash boot stock_boot_11m.img
fastboot flash recovery stock_recovery_11m.img
fastboot flash recoveryfs unlocked_recoveryfs.ubi
fastboot flash system unlocked_recoveryfs.ubi
fastboot reboot
```

---

## ❓ Troubleshooting

- **`< waiting for any device >`**: Power off the ODU, hold the **Reset** button on the back, power it on while holding Reset, then check `fastboot devices` again. On Windows, ensure the Android/Qualcomm Fastboot driver is installed in Device Manager. On Linux, try `sudo fastboot devices`.
- **`error: cannot load 'unlocked_recoveryfs.ubi'`**: Make sure your terminal is inside the exact folder where the `.img` and `.ubi` files are located.
- **File size is only ~130 bytes**: You downloaded a Git LFS pointer instead of the binary. Use the **Direct Download** links in Step 1 above, or run `git lfs pull`.

---

## 💬 Support & Community

- **Telegram:** [https://t.me/dc_voltage_network](https://t.me/dc_voltage_network)
- **GitHub:** [https://github.com/dc-voltage](https://github.com/dc-voltage)
- **UPI Donations:** `dcvoltage@ptaxis`
