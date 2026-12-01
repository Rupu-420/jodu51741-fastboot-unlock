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

## 🚀 Paid VIP / Full Custom Services

While the **basic bootloader / Fastboot & Root ADB unlock** in this repository is completely free, advanced turnkey solutions and custom firmware mods are available as a **paid service** directly via Telegram: **[@dc_voltage_network](https://t.me/dc_voltage_network)**.

| Feature | Free Public Repo | Paid VIP Service |
|---|---|---|
| Clean Boot & Recovery Images | ✅ Included | ✅ Included |
| Root ADB & Persistent Shell (`unlocked_recoveryfs.ubi`) | ✅ Included | ✅ Included |
| **One-Click GUI Unlock Tool** | ❌ | ✅ Included |
| **Custom Web UI** | ❌ | ✅ Included |
| **ACS Off (TR-069 / CWMP Disabled)** | ❌ | ✅ Included |
| **Multi-SIM APN Configuration** | ❌ | ✅ Included |

📩 **Interested in VIP / Full Custom Services?** Message **[@dc_voltage_network](https://t.me/dc_voltage_network)** on Telegram.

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
