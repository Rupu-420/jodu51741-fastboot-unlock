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

## 📡 Step 6: Jio ODU Live Status, SMS Inbox & Controls in OpenWrt IDU

If you use an OpenWrt router (such as **JioRouter AX6000 JIDU6J11** at `192.168.31.1`) connected to your ODU (`192.168.225.1`), you can display live **5G/LTE signal metrics, SIM/IMEI info, Network Mode switcher, Reboot ODU button, and ODU SMS Inbox** directly inside OpenWrt LuCI.

<p align="center">
  <img src="images/openwrt_odu_status.png" alt="Jio ODU Live Status in OpenWrt Overview" width="820" />
  <br />
  <sub><b>Status → Overview:</b> Live 5G/LTE signal, cell ID, SIM ICCID, IMEI &amp; ODU Web UI link</sub>
</p>

<p align="center">
  <img src="images/openwrt_odu_sms_controls.png" alt="Jio ODU SMS & Controls in OpenWrt" width="820" />
  <br />
  <sub><b>Status → Jio ODU:</b> Network Mode selector (4G/5G), Reboot ODU &amp; SMS Inbox</sub>
</p>

<p align="center">
  <img src="images/openwrt_system_overview.png" alt="OpenWrt System Overview" width="820" />
  <br />
  <sub><b>OpenWrt IDU:</b> JioRouter AX6000 JIDU6J11 running OpenWrt SNAPSHOT + Argon Theme</sub>
</p>

### Part A: Add Status & Control CGI Scripts on the ODU (`192.168.225.1`)

Connect the ODU via USB, switch ADB to root, and create the two JSON endpoints:

```bash
adb root
sleep 2

adb shell '
cat << "EOF" > /data/www/cgi-bin/odu_status.cgi
#!/bin/sh
printf "Content-Type: application/json\r\nCache-Control: no-store\r\n\r\n"

q() {
  3gcmif "$1" 2>/dev/null | tr "\r\n" " " | sed "s/\"/\\\\\"/g; s/^[[:space:]]*//; s/[[:space:]]*$//"
}

MODEL=$(cat /foxusr/model_name 2>/dev/null | tr -d "\r\n")
UPTIME=$(cut -d" " -f1 /proc/uptime 2>/dev/null | cut -d. -f1)
IMEI=$(q get_imei)
ICCID=$(q get_iccid)
SIM=$(q get_sim_status)
OP=$(q get_operator)
MODE=$(q get_network_mode)
DATA=$(q get_data_status_info)
BAND=$(q get_band_info)
BW=$(q get_bandwidth)
PCI=$(q get_pci)
EARFCN=$(q get_earfcn)
ECGI=$(q get_ecgi)
RSSI=$(q get_rssi)
SINR=$(q get_sinr)
RSRQ=$(q get_rsrq)
NR5G=$(q get_nr5g_cellloc)

printf "{\"model\":\"%s\",\"uptime\":\"%s\",\"imei\":\"%s\",\"iccid\":\"%s\",\"sim_status\":\"%s\",\"operator\":\"%s\",\"network_mode\":\"%s\",\"data_status\":\"%s\",\"band\":\"%s\",\"bandwidth\":\"%s\",\"pci\":\"%s\",\"earfcn\":\"%s\",\"ecgi\":\"%s\",\"rssi\":\"%s\",\"sinr\":\"%s\",\"rsrq\":\"%s\",\"nr5g_cellloc\":\"%s\"}\n" \
  "$MODEL" "$UPTIME" "$IMEI" "$ICCID" "$SIM" "$OP" "$MODE" "$DATA" "$BAND" "$BW" "$PCI" "$EARFCN" "$ECGI" "$RSSI" "$SINR" "$RSRQ" "$NR5G"
EOF
chmod 755 /data/www/cgi-bin/odu_status.cgi

cat << "EOF" > /data/www/cgi-bin/odu_ctrl.cgi
#!/bin/sh
printf "Content-Type: application/json\r\nCache-Control: no-store\r\n\r\n"

ACTION=""
PARAM_MODE=""
PARAM_IDX=""
IFS="&"
for kv in $QUERY_STRING; do
  k=${kv%%=*}
  v=${kv#*=}
  case "$k" in
    action) ACTION="$v" ;;
    mode) PARAM_MODE="$v" ;;
    idx) PARAM_IDX="$v" ;;
  esac
done

esc() {
  printf "%s" "$1" | sed "s/\\\\/\\\\\\\\/g; s/\"/\\\\\"/g" | awk "{printf \"%s\\\\n\", \$0}" | sed "s/\\\\n$//"
}

case "$ACTION" in
  set_mode)
    case "$PARAM_MODE" in
      4|8|10|9|6)
        OUT=$(3gcmif set_mode_preference -p1 "$PARAM_MODE" 2>&1)
        printf "{\"ok\":true,\"mode\":\"%s\",\"out\":\"%s\"}\n" "$PARAM_MODE" "$(esc "$OUT")"
        ;;
      *)
        printf "{\"ok\":false,\"error\":\"invalid mode\"}\n"
        ;;
    esac
    ;;
  del_sms)
    case "$PARAM_IDX" in
      [0-9]|[0-9][0-9])
        OUT=$(3gcmif at_cmd "AT+CMGD=$PARAM_IDX" 2>&1)
        printf "{\"ok\":true,\"out\":\"%s\"}\n" "$(esc "$OUT")"
        ;;
      *)
        printf "{\"ok\":false,\"error\":\"invalid index\"}\n"
        ;;
    esac
    ;;
  reboot)
    printf "{\"ok\":true}\n"
    (sleep 1; /sbin/reboot) >/dev/null 2>&1 &
    ;;
  *)
    MPREF=$(3gcmif get_mode_preference 2>/dev/null | tr -d "\r\n ")
    CPMS=$(3gcmif at_cmd "AT+CPMS?" 2>/dev/null | tr -d "\r\n")
    3gcmif at_cmd "AT+CMGF=1" >/dev/null 2>&1
    SMS=$(3gcmif at_cmd "AT+CMGL=\"ALL\"" 2>/dev/null | tr -d "\r")
    printf "{\"mode_pref\":\"%s\",\"cpms\":\"%s\",\"raw_sms\":\"%s\"}\n" \
      "$(esc "$MPREF")" "$(esc "$CPMS")" "$(esc "$SMS")"
    ;;
esac
EOF
chmod 755 /data/www/cgi-bin/odu_ctrl.cgi
'
```

### Part B: Add LuCI Plugin & `rpcd` Backend on OpenWrt (`192.168.31.1`)

SSH into your OpenWrt router (`ssh root@192.168.31.1`) and run:

```sh
mkdir -p /usr/libexec/rpcd /usr/share/rpcd/acl.d /usr/share/luci/menu.d /www/luci-static/resources/view/status/include

cat << 'EOF' > /usr/libexec/rpcd/odu
#!/bin/sh
case "$1" in
  list)
    echo '{"getStatus":{},"getControl":{},"setMode":{"mode":"str"},"delSms":{"idx":"str"},"rebootOdu":{}}'
    ;;
  call)
    read -r input
    case "$2" in
      getStatus)
        out=$(uclient-fetch --no-check-certificate -T 3 -qO- "https://192.168.225.1/cgi-bin/odu_status.cgi" 2>/dev/null)
        [ -n "$out" ] && echo "$out" || echo '{"error":"ODU unreachable"}'
        ;;
      getControl)
        out=$(uclient-fetch --no-check-certificate -T 4 -qO- "https://192.168.225.1/cgi-bin/odu_ctrl.cgi?action=sms" 2>/dev/null)
        [ -n "$out" ] && echo "$out" || echo '{"error":"ODU unreachable"}'
        ;;
      setMode)
        m=$(echo "$input" | jsonfilter -e '@.mode' 2>/dev/null)
        out=$(uclient-fetch --no-check-certificate -T 4 -qO- "https://192.168.225.1/cgi-bin/odu_ctrl.cgi?action=set_mode&mode=$m" 2>/dev/null)
        [ -n "$out" ] && echo "$out" || echo '{"ok":false}'
        ;;
      delSms)
        i=$(echo "$input" | jsonfilter -e '@.idx' 2>/dev/null)
        out=$(uclient-fetch --no-check-certificate -T 4 -qO- "https://192.168.225.1/cgi-bin/odu_ctrl.cgi?action=del_sms&idx=$i" 2>/dev/null)
        [ -n "$out" ] && echo "$out" || echo '{"ok":false}'
        ;;
      rebootOdu)
        out=$(uclient-fetch --no-check-certificate -T 4 -qO- "https://192.168.225.1/cgi-bin/odu_ctrl.cgi?action=reboot" 2>/dev/null)
        [ -n "$out" ] && echo "$out" || echo '{"ok":false}'
        ;;
    esac
    ;;
esac
EOF
chmod 755 /usr/libexec/rpcd/odu

cat << 'EOF' > /usr/share/rpcd/acl.d/luci-mod-status-odu.json
{
  "luci-mod-status": {
    "description": "Grant access to Jio ODU status and controls",
    "read": { "ubus": { "odu": [ "getStatus", "getControl" ] } },
    "write": { "ubus": { "odu": [ "setMode", "delSms", "rebootOdu" ] } }
  }
}
EOF

cat << 'EOF' > /usr/share/luci/menu.d/luci-mod-status-odu.json
{
  "admin/status/odu": {
    "title": "Jio ODU",
    "order": 2,
    "action": { "type": "view", "path": "status/odu" },
    "depends": { "acl": [ "luci-mod-status" ] }
  }
}
EOF

cat << 'EOF' > /www/luci-static/resources/view/status/include/28_odu.js
'use strict';
'require baseclass';
'require rpc';

var callOduStatus = rpc.declare({ object: 'odu', method: 'getStatus' });

return baseclass.extend({
	title: _('Jio ODU (5G / LTE)'),
	load: function() { return callOduStatus().catch(function() { return {}; }); },
	render: function(data) {
		var d = data || {};
		if (d.error || !d.model) {
			return E('div', { 'class': 'alert-message warning' }, _('ODU unreachable at 192.168.225.1'));
		}
		var uptimeStr = d.uptime ? ('%t'.format(parseInt(d.uptime, 10) || 0)) : '-';
		var fields = [
			_('ODU Model'), d.model || '-',
			_('ODU Uptime'), uptimeStr,
			_('Data Status'), d.data_status || '-',
			_('Operator'), d.operator || '-',
			_('Network Mode'), d.network_mode || '-',
			_('Band / Bandwidth'), (d.band || '-') + ' / ' + (d.bandwidth || '-'),
			_('Signal (RSSI / SINR / RSRQ)'), (d.rssi || '-') + ' dBm / ' + (d.sinr || '-') + ' dB / ' + (d.rsrq || '-') + ' dB',
			_('PCI / EARFCN / ECGI'), (d.pci || '-') + ' / ' + (d.earfcn || '-') + ' / ' + (d.ecgi || '-'),
			_('5G NR Cell'), d.nr5g_cellloc || '-',
			_('SIM / eSIM ICCID'), (d.sim_status || '-') + ' (' + (d.iccid || '-') + ')',
			_('IMEI'), d.imei || '-',
			_('ODU Web UI'), E('a', { href: 'https://192.168.225.1', target: '_blank', rel: 'noopener' }, 'https://192.168.225.1')
		];
		var table = E('table', { 'class': 'table' });
		for (var i = 0; i < fields.length; i += 2) {
			table.appendChild(E('tr', { 'class': 'tr' }, [
				E('td', { 'class': 'td left', 'width': '33%' }, [ fields[i] ]),
				E('td', { 'class': 'td left' }, [ fields[i + 1] ])
			]));
		}
		return table;
	}
});
EOF

cat << 'EOF' > /www/luci-static/resources/view/status/odu.js
'use strict';
'require view';
'require rpc';
'require ui';

var callGetControl = rpc.declare({ object: 'odu', method: 'getControl' });
var callSetMode = rpc.declare({ object: 'odu', method: 'setMode', params: [ 'mode' ] });
var callDelSms = rpc.declare({ object: 'odu', method: 'delSms', params: [ 'idx' ] });
var callRebootOdu = rpc.declare({ object: 'odu', method: 'rebootOdu' });

function parseSms(raw) {
	if (!raw) return [];
	var msgs = [], lines = raw.split(/\r?\n/), cur = null;
	for (var i = 0; i < lines.length; i++) {
		var l = lines[i];
		var m = l.match(/^\+CMGL:\s*(\d+),\"([^\"]*)\",\"([^\"]*)\",[^,]*,\"([^\"]*)\"/);
		if (m) {
			if (cur) msgs.push(cur);
			cur = { idx: m[1], stat: m[2], sender: m[3], time: m[4], body: '' };
		} else if (cur && l !== 'OK' && l !== 'ERROR') {
			cur.body += (cur.body ? '\n' : '') + l;
		}
	}
	if (cur) msgs.push(cur);
	return msgs;
}

return view.extend({
	load: function() { return callGetControl().catch(function() { return { error: 'ODU unreachable' }; }); },
	render: function(data) {
		var d = data || {};
		var modeSelect = E('select', { 'class': 'cbi-input-select', id: 'odu-mode' }, [
			E('option', { value: '10', selected: d.mode_pref === '10' ? 'selected' : null }, _('4G + 5G NR Auto (10)')),
			E('option', { value: '8', selected: d.mode_pref === '8' ? 'selected' : null }, _('5G NR Only (8)')),
			E('option', { value: '4', selected: d.mode_pref === '4' ? 'selected' : null }, _('4G LTE Only (4)'))
		]);
		var ctrlBox = E('div', { 'class': 'cbi-section' }, [
			E('h3', {}, _('Jio ODU Controls')),
			E('div', { 'class': 'cbi-value' }, [
				E('label', { 'class': 'cbi-value-title' }, _('Network Mode')),
				E('div', { 'class': 'cbi-value-field' }, [
					modeSelect, ' ',
					E('button', {
						'class': 'btn cbi-button cbi-button-apply',
						click: ui.createHandlerFn(this, function() {
							return callSetMode(modeSelect.value).then(function() {
								ui.addNotification(null, E('p', _('ODU network mode updated.')), 'info');
							});
						})
					}, _('Apply Mode')), ' ',
					E('button', {
						'class': 'btn cbi-button cbi-button-negative',
						click: ui.createHandlerFn(this, function() {
							if (!confirm(_('Reboot Jio ODU (192.168.225.1) now?'))) return;
							return callRebootOdu().then(function() {
								ui.addNotification(null, E('p', _('ODU rebooting... wait ~30s.')), 'info');
							});
						})
					}, _('Reboot ODU'))
				])
			])
		]);
		var msgs = parseSms(d.raw_sms);
		var smsTable = E('table', { 'class': 'table' }, [
			E('tr', { 'class': 'tr table-titles' }, [
				E('th', { 'class': 'th' }, _('From')),
				E('th', { 'class': 'th' }, _('Time')),
				E('th', { 'class': 'th' }, _('Message')),
				E('th', { 'class': 'th' }, _('Action'))
			])
		]);
		if (msgs.length === 0) {
			smsTable.appendChild(E('tr', { 'class': 'tr placeholder' }, [
				E('td', { 'class': 'td', colspan: 4 }, _('No SMS messages on ODU.') + (d.cpms ? ' (' + d.cpms + ')' : ''))
			]));
		} else {
			msgs.forEach(function(m) {
				smsTable.appendChild(E('tr', { 'class': 'tr' }, [
					E('td', { 'class': 'td' }, m.sender),
					E('td', { 'class': 'td' }, m.time),
					E('td', { 'class': 'td' }, m.body),
					E('td', { 'class': 'td' }, [
						E('button', {
							'class': 'btn cbi-button cbi-button-remove',
							click: ui.createHandlerFn(this, function() { return callDelSms(m.idx).then(function() { location.reload(); }); })
						}, _('Delete'))
					])
				]));
			});
		}
		var smsBox = E('div', { 'class': 'cbi-section' }, [
			E('h3', {}, [ _('ODU SMS Inbox'), ' ', E('button', { 'class': 'btn cbi-button', click: function() { location.reload(); } }, _('Refresh')) ]),
			smsTable
		]);
		return E('div', {}, [ E('h2', {}, _('Jio ODU SMS & Controls')), ctrlBox, smsBox ]);
	},
	handleSaveApply: null, handleSave: null, handleReset: null
});
EOF

/etc/init.d/rpcd restart
rm -rf /tmp/luci-indexcache /tmp/luci-modulecache
```

Hard-refresh your browser (`Ctrl + Shift + R`) on `http://192.168.31.1/cgi-bin/luci/admin/status/overview` and **Status → Jio ODU**.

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
