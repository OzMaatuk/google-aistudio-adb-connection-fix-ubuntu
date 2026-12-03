# WebUSB vs. adb on Ubuntu: fixing `Failed to claim interface 0: Device or resource busy (16)`

Technical notes on getting Google AI Studio's **Install on Device** (Android apps) to work from Chrome on Ubuntu.

| | |
|---|---|
| **Last updated** | 2026-12-03 |
| **Status** | Root cause identified and confirmed with diagnostics. Chrome connected once (while adb was blocked). The day-to-day workflows in section 7 are proposed but **not yet verified end to end**. |
| **Keywords** | WebUSB, adb, usbfs, EBUSY, Chrome, Ubuntu, Google AI Studio, Lenovo 17ef:7513 |

## Contents

1. [TL;DR](#1-tldr)
2. [Environment](#2-environment)
3. [Symptom and requirements](#3-symptom-and-requirements)
4. [Background: who can own a USB interface](#4-background-who-can-own-a-usb-interface)
5. [Investigation log](#5-investigation-log)
6. [Root cause](#6-root-cause)
7. [Workflows (what to do day to day)](#7-workflows-what-to-do-day-to-day)
8. [Diagnostic toolkit](#8-diagnostic-toolkit)
9. [Pitfalls and things that do not help](#9-pitfalls-and-things-that-do-not-help)
10. [Open questions](#10-open-questions)
11. [References](#11-references)
12. [Appendix A: raw outputs](#appendix-a-raw-outputs)

---

## 1. TL;DR

- **Symptom.** AI Studio's *Install on Device* cannot connect to the phone. `chrome://device-log` shows `Failed to claim interface 0: Device or resource busy (16)`.
- **Cause.** An **adb server** already owned the phone's ADB interface (USB class `ff/42/01`) through `usbfs`. A USB interface has exactly one owner, so Chrome's WebUSB claim fails with `EBUSY`. At diagnosis time the owner was a *root-owned* adb server (PID 109499). Starting adb as the normal user does not help: any adb server behaves the same way.
- **Red herrings.** udev permissions, how Chrome was installed, extensions, `/etc/hosts`, and the kernel's `usb-storage` driver (it is bound to interface `1.4`, not to the ADB interface `1.0`).
- **Fix.** Make sure no adb server holds the Lenovo while AI Studio installs: `adb kill-server`, or, to keep adb running for other devices, `adb detach <SERIAL>`.

```bash
# Before using AI Studio "Install on Device"
adb kill-server
ps -C adb -o pid,user,etime,args     # must print only the header line
# Now click "Install on Device". Do not run any adb command (or adb-based tool) until it finishes.
```

---

## 2. Environment

| Item | Value |
|---|---|
| Host | Laptop , Ubuntu Linux |
| User | `user`. Chrome is launched as `user`, not via sudo |
| Browser | Google Chrome (WebUSB) |
| Target device | Lenovo Android device, USB ID `17ef:7513`, adb serial `3ac4df167d03` |
| USB location | Bus 3, port 4, i.e. `/sys/bus/usb/devices/3-4`. The device node was `/dev/bus/usb/003/033` during diagnosis (the number changes on every replug) |
| adb | `/usr/lib/android-sdk/platform-tools/adb` (apt package `android-sdk-platform-tools`) |
| udev | Custom `/etc/udev/rules.d/51-android.rules` (mode `0666`, group `plugdev`, `TAG+="uaccess"`) |

---

## 3. Symptom and requirements

### 3.1 Symptom

Clicking **Install on Device** in AI Studio and selecting the phone fails. `chrome://device-log` shows:

```text
[12:46:47] Failed to claim interface 0: Device or resource busy (16)
```

### 3.2 What AI Studio needs

Per Google's AI Studio Android documentation, installing on a physical device works through WebUSB in the browser. The documented prerequisites are a WebUSB-capable Chrome or Edge, an Android device with Developer Options and USB debugging enabled, and a USB cable. The flow is: click *Install on Device* in the preview panel, choose the device in the browser's USB picker, the APK is transferred and installed, and the app launches. Nothing in that flow uses a local adb server, which is why a local adb server that is also talking to the phone gets in the way.

---

## 4. Background: who can own a USB interface

### 4.1 One owner per interface

Linux exposes each USB device as a node under `/dev/bus/usb/<bus>/<device>` (usbfs). A userspace program that wants to talk to an interface opens that node and claims the interface (`USBDEVFS_CLAIMINTERFACE`). The kernel allows exactly **one owner per interface**: either a kernel driver or a single usbfs client. The adb server and Chrome's WebUSB service are both usbfs clients, so they compete for the same interface.

### 4.2 Reading the error code

| errno | Meaning in this context |
|---|---|
| `EACCES (13)` | Chrome could not open the device node: a permissions or udev problem |
| `EBUSY (16)` | The node opened fine, but the interface is already owned by someone else |

The log said `16`, so permissions were never the problem and the udev rules were not the cause.

### 4.3 Which interface is which

- **ADB** is a vendor-specific interface with class/subclass/protocol `ff/42/01`. No in-tree kernel driver normally claims it, so its usual owner is a usbfs client (the adb server).
- **Mass storage** is class `08`. The kernel's `usb-storage` driver binds it. WebUSB also refuses to claim "protected" classes such as mass storage, so AI Studio only ever needs the ADB interface.

### 4.4 How the adb server behaves

The adb server watches for USB devices, opens every ADB-capable device it has permission for, and claims its ADB interface, whether the device state is `unauthorized` or `device`. Most adb client commands start the server if it is not already running (`* daemon not running; starting now at tcp:5037`), including harmless-looking ones such as `adb devices` or `adb forward --list`. Running the server as `user` instead of root changes nothing: the exclusivity is the same.

### 4.5 sysfs shows the owner

`/sys/bus/usb/devices/<bus>-<port>:1.<n>/driver` is a symlink to the current owner of interface `n`: a kernel module name (for example `usb-storage`), `usbfs` when a userspace process has claimed it, or missing when nobody owns it.

---

## 5. Investigation log

### 5.1 Starting point (from the original hand-off)

- Chrome cache, cookies, site data and stored WebUSB permissions (`chrome://settings/content/usbDevices`) cleared; extensions disabled; `/etc/hosts` checked; Chrome confirmed to run as `user`.
- udev rules added in `/etc/udev/rules.d/51-android.rules` (mode `0666`, group `plugdev`, `TAG+="uaccess"`) and reloaded with `udevadm control --reload-rules`.
- A root-owned adb server that kept coming back was killed, and a new server was started as `user` (`adb start-server`). This was declared "resolved".
- Manual unbinding of kernel drivers via `/sys/bus/usb/drivers/.../unbind` was attempted.
- Working theory: the kernel's `usb-storage` driver holds interface 0. Proposed next step: blacklist `usb-storage` or otherwise stop it from grabbing the device.

### 5.2 Why the `usb-storage` theory did not hold

Reasoned before the evidence arrived, then confirmed by it:

- `usb-storage` binds mass-storage (class `08`) interfaces. ADB is `ff/42/01`.
- Chrome reported interface **0** and the error was `EBUSY`, not `EACCES`. Chrome had opened the device, so something else owned the interface.
- Moving adb from root to `user` cannot free an interface. Any adb server holds it.

### 5.3 Decisive diagnostic

Run right after a failed attempt in Chrome (full output in [Appendix A](#appendix-a-raw-outputs)):

```bash
D=/sys/bus/usb/devices/3-4
for i in $D:1.*; do echo "$(basename $i) class=$(cat $i/bInterfaceClass)/$(cat $i/bInterfaceSubClass)/$(cat $i/bInterfaceProtocol) driver=$(basename "$(readlink $i/driver)")"; done
sudo fuser -v $(printf '/dev/bus/usb/%03d/%03d' $(cat $D/busnum $D/devnum))
ps -C adb -o pid,ppid,user,etime,args
sudo ss -tlnp | grep -E ':(5037|8081)\b'
sudo ss -tnp state established '( sport = :5037 or dport = :5037 )'
```

What it showed:

1. Interface `1.0` is ADB (`ff/42/01`) and its owner is `usbfs`, i.e. a userspace process.
2. `fuser` named the holder: a **root-owned `adb`**, PID 109499.
3. That process was `adb -L tcp:5037 fork-server server --reply-fd 4`, parent PID 1, running for 5 min 17 s. The `--reply-fd` flag means an adb client (auto-start or `start-server`) run as root spawned it. Its parent is PID 1 only because that client exited (normal daemonization).
4. The same server listened on `127.0.0.1:5037` and also on `127.0.0.1:8081`, which is a host-side `adb forward tcp:8081 ...` rule. Port 8081 is Metro/Expo's default port, so a dev tool may have created it (unconfirmed).
5. `usb-storage` was bound to interface `1.4`: a different interface, irrelevant to the failure.
6. No established client connections to port 5037 at that moment.

### 5.4 Interface map of the Lenovo (`17ef:7513`)

| Interface | Class/Sub/Proto | Owner at diagnosis | Role |
|---|---|---|---|
| `3-4:1.0` | `ff/42/01` | `usbfs` (root adb, PID 109499) | ADB |
| `3-4:1.1` | `ff/ff/ff` | none | vendor-specific (unidentified) |
| `3-4:1.2` | `ff/00/00` | none | vendor-specific (unidentified) |
| `3-4:1.3` | `ff/00/00` | none | vendor-specific (unidentified) |
| `3-4:1.4` | `08/06/50` | `usb-storage` | Mass storage (SCSI transparent command set, bulk-only transport) |

### 5.5 Mitigation that made Chrome connect (blunt, diagnostic)

```bash
A=$(sudo readlink -f /proc/$(pgrep -xo adb)/exe); echo "$A"
sudo chmod a-x "$A"; sudo pkill -9 -x adb; sleep 2; pgrep -a adb || echo "adb is gone"
sudo grep -rIlw adb /etc/udev/rules.d /lib/udev/rules.d /etc/systemd /lib/systemd /etc/cron* /var/spool/cron /etc/rc.local 2>/dev/null
systemctl list-units --all | grep -i adb
```

- **Effect.** With the execute bit removed, no adb client can auto-start the server, so nothing claims the interface. **Chrome then connected to the Lenovo.**
- **Side effect.** adb stopped working for every device, so other phones could no longer connect.
- **Restore** (use the path printed by `echo "$A"`):

```bash
sudo chmod 755 /usr/lib/android-sdk/platform-tools/adb
```

The output of the `grep` and `systemctl` lines in this block was not captured.

### 5.6 Follow-up experiments

| # | Action | Result | Conclusion |
|---|---|---|---|
| 1 | `adb kill-server; sleep 60; ps -C adb -o pid,user,etime,args` (device apparently unplugged) | Header only, no adb process after 60 s | No always-on respawner at that time |
| 2 | `journalctl -b` filtered for "adb"; `grep adb` in `~/.bashrc`, `~/.bash_aliases`, `~/.profile` | Only hex hashes from `sbkeysync`; no alias | No sign of a launcher in the journal or shell config |
| 3 | `adb forward --list` | `* daemon not running; starting now at tcp:5037`, empty list | The command itself auto-started a server as `user`. Forwards live in the server's memory, so the list could not reveal who created the 8081 forward |
| 4 | Earlier `ss -tanp` filtered for ports 5037/8081 | Long list of `TIME-WAIT` entries on 8081 | Normal closed-connection state (about 60 s). Harmless, not holding the USB interface. It only shows that a client repeatedly connected through the 8081 forward |
| 5 | Phone plugged in. `adb kill-server`, then `ps -C adb ...`, then `adb devices` | `ps` showed no adb. `adb devices` auto-started a server and listed `3ac4df167d03  unauthorized`, then `device` after the RSA prompt was accepted. AI Studio could not reach the device | A running server claims the phone immediately. Plugging in did not seem to start adb by itself (one observation) |

---

## 6. Root cause

1. An adb server (any owner) claims the phone's ADB interface as soon as it sees the device and holds it exclusively.
2. Chrome's WebUSB tries to claim the same interface and the kernel returns `EBUSY`.
3. At diagnosis the holder was a root-owned server. Running the server as `user` (the hand-off's "fix") would have the same effect.
4. Every adb command that auto-starts the server re-creates the conflict, which is why the problem kept coming back.
5. **Unknown:** what originally launched the root-owned server (see [section 10](#10-open-questions)).

---

## 7. Workflows (what to do day to day)

| Workflow | Status |
|---|---|
| A. `adb kill-server` before using AI Studio | Proposed. The mechanism is confirmed (adb gone means Chrome connects). A full run without the chmod trick has not been reported yet |
| B. `adb detach` / `adb attach` | Proposed from adb's documentation. Not tried yet |
| C. Pin the server to another device with `--one-device` | Untested |
| D. Block adb with `chmod a-x` | **Verified** (it worked), but it breaks adb for every device. Emergency use only |

### A. Stop the server (simplest)

```bash
adb kill-server
ps -C adb -o pid,user,etime,args     # header only = nothing running
```

Then unlock the phone, open AI Studio, click **Install on Device** and pick the device. A fresh "Allow USB debugging?" prompt for the browser's own key is expected on the phone (separate from the key approved for adb; expected, not yet observed). Accept it.

Do not run any adb command or adb-based tool (Android Studio, scrcpy, IDE plugins) until the install finishes: each of them restarts the server, which re-claims the phone. Afterwards use adb as usual.

### B. Release only the Lenovo and keep adb for other devices

```bash
adb kill-server
ADB_LIBUSB=1 adb start-server       # detach/attach need the libusb backend
adb devices -l                      # first column = serial (Lenovo: 3ac4df167d03)
adb detach 3ac4df167d03             # releases only this device
# ... AI Studio -> Install on Device ...
adb attach 3ac4df167d03             # optional: hand it back to adb
```

Notes:

- Per adb's man page, `detach SERIAL` releases one USB device so other processes can use it, `attach SERIAL` takes it back, and both are only valid with the libusb backend. `ADB_LIBUSB=1` selects that backend; `adb server-status` shows the active USB backend on versions that have it.
- Check that your adb has the commands: `adb help 2>&1 | grep -E 'attach|detach'`.
- Re-run `detach` after replugging the phone or restarting the server.
- To make terminal-started servers use libusb: `echo 'export ADB_LIBUSB=1' >> ~/.bashrc`. Servers started by GUI tools (for example Android Studio) do not read `~/.bashrc`, and a server without the libusb backend will not support `detach`.
- If `detach` errors, fall back to workflow A.

### C. Pin the server to one other device (untested)

```bash
adb kill-server
adb --one-device <OTHER_DEVICE_SERIAL> start-server
```

Per the man page, `--one-device SERIAL|USB` makes the server connect to only one USB device (given by serial or USB address) and is only valid with `start-server` or `server nodaemon`. Useful only if adb is always used with one specific other device.

### D. Emergency hammer: block adb entirely

Commands in [section 5.5](#55-mitigation-that-made-chrome-connect-blunt-diagnostic). Restore with `sudo chmod 755 <adb path>`. Remember to restore it, or every other device will fail to connect.

---

## 8. Diagnostic toolkit

### 8.1 Find the device in sysfs

```bash
for d in /sys/bus/usb/devices/*; do
  [ "$(cat $d/idVendor 2>/dev/null)" = 17ef ] && [ "$(cat $d/idProduct 2>/dev/null)" = 7513 ] && echo "$d"
done
```

Use the printed path (for example `/sys/bus/usb/devices/3-4`) as `D` in the block in [section 5.3](#53-decisive-diagnostic).

### 8.2 How to read the results

| Output | Meaning |
|---|---|
| `driver=usbfs` on the ADB interface | A userspace process owns it. Identify it with `fuser` |
| `driver=usb-storage` or another kernel module | A kernel driver is bound. Only a problem if it is on the interface Chrome tries to claim |
| `driver=` (empty) | Nobody owns the interface |
| `fuser` lists `adb` | The adb server holds the device |
| `fuser` lists `chrome` | Another Chrome tab or profile, or DevTools USB discovery, holds it |
| `ss -tlnp` shows `adb` listening on a port other than 5037 | An `adb forward` rule created by some client |
| `ss` shows `TIME-WAIT` lines | Closed connections that expire on their own. Do not try to clean them up |

### 8.3 Decision tree

```text
Chrome device-log error?
|
+-- permission denied (13)   -> udev/uaccess rules or group membership (not our case)
|
+-- "Device or resource busy (16)" on "claim interface N"
    |
    +-- readlink /sys/bus/usb/devices/<bus-port>:1.N/driver
        |
        +-- usbfs             -> userspace owner: sudo fuser -v /dev/bus/usb/BBB/DDD
        |                        +-- adb     -> adb kill-server, or adb detach <serial>   (this case)
        |                        +-- chrome  -> other tab/profile, chrome://inspect "Discover USB devices"
        |                        +-- other   -> stop that program (scrcpy, Android Studio, gvfs, ...)
        +-- <kernel module>   -> unbind that one interface:
        |                        echo <bus-port>:1.N | sudo tee /sys/bus/usb/drivers/<module>/unbind
        +-- (empty)           -> not owned at sysfs level: replug, recheck the interface number
```

### 8.4 Quick state checks

```bash
pgrep -a adb                                   # is a server running? (does not start one)
ps -C adb -o pid,ppid,user,etime,args          # as which user, and since when
sudo ss -tlnp | grep -E ':(5037|8081)\b'       # who listens on adb's ports
adb devices -l                                 # WARNING: starts a server if none is running
```

### 8.5 Chrome-side pages

- `chrome://device-log`: USB errors such as the `EBUSY` line.
- `chrome://settings/content/usbDevices`: stored WebUSB permissions.
- `chrome://inspect/#devices`: "Discover USB devices" can claim the ADB interface. Keep this page closed while using AI Studio.

---

## 9. Pitfalls and things that do not help

1. **The root-adb "resolution" was not a resolution.** Moving the server from root to `user` leaves the conflict intact. The server itself is the problem, not its owner.
2. **The `usb-storage` theory was wrong.** It is bound to a different interface (`1.4`). Do not blacklist `usb-storage` or unbind kernel drivers for this issue. Blacklisting is system-wide and would break USB storage for no benefit.
3. **udev rules were not the issue.** The error was `EBUSY`, not a permission error. The custom rules are harmless and can stay.
4. **Most adb commands start the server.** `adb devices`, `adb forward --list`, IDE plugins and device monitors all do. Check with `pgrep -a adb` before testing in Chrome.
5. **Never run adb with `sudo`.** It creates a root-owned server that later blocks everything. A running server can usually be stopped with a plain `adb kill-server` (it is a socket command to port 5037, so it works regardless of owner), or with `sudo pkill -x adb`.
6. **`TIME-WAIT` entries are noise.** They are not holding the USB interface.
7. **The chmod trick is a diagnostic hammer.** It proves adb is the blocker but breaks adb for every device.
8. **Replugging changes the device number** (`/dev/bus/usb/003/033` becomes another number). Recompute the path each time, as the toolkit commands do.
9. **Keep the phone unlocked** during pairing. The browser's authorization prompt is separate from the one adb already got.

---

## 10. Open questions

1. **What launched the root-owned adb server (PID 109499, parent 1)?** Known: it came from an adb client run as root (`--reply-fd`), possibly an earlier `sudo adb ...` or a root-level tool. Not found: a systemd unit, cron job or udev rule (the output of that search was not captured). After the root server was killed, nothing re-launched it during a 60 s observation with the device unplugged, and no launch was seen when the device was plugged in (one observation). If a root adb ever reappears on its own, capture it with one of these (untested ideas):

   ```bash
   # Option 1: audit execution of the adb binary (sudo apt install auditd)
   ADB=$(readlink -f "$(command -v adb)")
   sudo auditctl -w "$ADB" -p x -k adbexec
   # ... reproduce (replug the phone, reboot, open the suspected tool) ...
   sudo ausearch -k adbexec -i | grep -E 'ppid|pid=|uid=|exe=|comm='

   # Option 2: live exec tracing (sudo apt install bpfcc-tools linux-headers-$(uname -r))
   sudo execsnoop-bpfcc -T | grep --line-buffered -w adb
   ```

2. **What created the `8081` forward?** Likely a dev tool (Metro/Expo default port), unconfirmed. Forward rules vanish when the server is killed.
3. **Does `adb detach` work with the installed adb build?** The adb version and active USB backend were not captured. Run `adb version` and `adb help 2>&1 | grep -E 'attach|detach'`.
4. **Does workflow A work end to end** (kill-server, replug, AI Studio install, with no chmod trick)? Not yet reported.

---

## 11. References

- Google AI Studio, building Android apps and installing on a device over WebUSB: https://ai.google.dev/gemini-api/docs/aistudio-android
- `adb(1)` man page (`detach`, `attach`, `--one-device`, environment variables): https://dyn.manpages.debian.org/unstable/adb/adb.1.en.html and https://man.archlinux.org/man/adb.1.txt
- WebUSB specification (protected interface classes): https://wicg.github.io/webusb/

---

## Appendix A: raw outputs

### A.1 Decisive diagnostic (root adb holding the interface)

```text
3-4:1.0 class=ff/42/01 driver=usbfs
3-4:1.1 class=ff/ff/ff driver=
3-4:1.2 class=ff/00/00 driver=
3-4:1.3 class=ff/00/00 driver=
3-4:1.4 class=08/06/50 driver=usb-storage
                     USER        PID ACCESS COMMAND
/dev/bus/usb/003/033:
                     root      109499 F.... adb
    PID    PPID USER         ELAPSED COMMAND
 109499       1 root           05:17 adb -L tcp:5037 fork-server server --reply-fd 4
LISTEN 0      4096       127.0.0.1:8081      0.0.0.0:*    users:(("adb",pid=109499,fd=10))
LISTEN 0      4096       127.0.0.1:5037      0.0.0.0:*    users:(("adb",pid=109499,fd=9))
Recv-Q   Send-Q   Local Address:Port   Peer Address:Port   Process     <- header only, no established clients
```

(Spacing normalised.)

### A.2 After restoring adb: quiet test and server auto-start (device unplugged)

```text
$ adb kill-server; sleep 60; ps -C adb -o pid,user,etime,args
    PID USER         ELAPSED COMMAND

$ adb forward --list
* daemon not running; starting now at tcp:5037
* daemon started successfully
```

`journalctl -b` filtered for "adb" returned only `sbkeysync` hex-hash lines. No `adb` alias in `~/.bashrc`, `~/.bash_aliases` or `~/.profile`.

### A.3 Phone plugged in: adb claims it, AI Studio cannot reach it

```text
$ adb kill-server
$ ps -C adb -o pid,user,etime,args
    PID USER         ELAPSED COMMAND
$ adb devices
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
3ac4df167d03	unauthorized

$ adb devices
List of devices attached
3ac4df167d03	device
```

AI Studio could not reach the device while this server was running.
