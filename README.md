**Fixing, slimming down and debugging the Optoma CinemaX P2 after the manufacturer stopped.**

The CinemaX P2 is a 4K laser ultra-short-throw projector that Optoma has discontinued. Its last firmware (System C13.2 / DDP C04 / MCU C07, July 2021) still has bugs that make it frustrating to use every day. This repo records what's inside the firmware and how to get access. It also lists what has been changed so far, what the logs and crash dumps show, and which experiments are next.

> ⚠️ **Disclaimer.** Not affiliated with Optoma or Coretronic. Everything here is done at your own risk on hardware you own. Nothing in this repo modifies the bootloader. Every change listed so far can be undone without reflashing. **Back up your unit-specific partitions before changing anything** (see [Backup first](#backup-first)).

---

## Contents

1. [Symptoms](#symptoms)
2. [Key findings so far](#key-findings-so-far)
3. [Device facts](#device-facts)
4. [How the P2 is built](#how-the-p2-is-built)
5. [Inside the firmware file](#inside-the-firmware-file)
6. [Getting a shell](#getting-a-shell)
7. [Backup first](#backup-first)
8. [Optimization: startup bloat and boot speed](#optimization-startup-bloat-and-boot-speed)
9. [Crash history (tombstones)](#crash-history-tombstones)
10. [Diagnostics so far](#diagnostics-so-far)
11. [Settings database findings](#settings-database-findings)
12. [HDMI, HDR and the Apple TV](#hdmi-hdr-and-the-apple-tv)
13. [Logging: catching the bugs](#logging-catching-the-bugs)
14. [Open hypotheses and next experiments](#open-hypotheses-and-next-experiments)
15. [Security notes](#security-notes)
16. [Undo everything](#undo-everything)
17. [Contributing logs](#contributing-logs)

---

## Symptoms

All three appear with the latest official firmware, **at power-on**:

| # | Symptom | Workaround today |
|---|---|---|
| 1 | **Half the image** shows (one side of the picture missing or black) | Reboot |
| 2 | **HDR doesn't engage** with an HDR source | Reboot or replug |
| 3 | **Reboots on its own** right after power-on | Wait for it to come back |

---

## Key findings so far

- **The firmware is wide open:** a `userdebug` build with signature checking off (`verify=n`), SELinux permissive, unauthenticated root ADB on port 5555, and Android security patch level **2017-12-01**.
- **Startup was badly overloaded.** About a dozen preinstalled apps started at every boot, and one froze. Removing them made the projector visibly faster. Boot to the home screen is now **21.5 s**, down from 23.7 s after the first round of removals.
- **Lead for symptom 3, startup reboots:** the crash history shows **SurfaceFlinger (Android's display server) crashing during boot while it had the panel timing file open** (`UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini`). When SurfaceFlinger crashes, Android restarts its whole interface, which looks exactly like a reboot.
- **Lead for symptom 2, no HDR:** an HDR table-load step in the video processor (`FireAutoDownload ... CLIENT_HDR`) sometimes fails right after HDR switches on. HDMI-CEC and EDID auto-switching could also break the startup handshake with the source.
- **Lead for symptom 1, half-screen:** the picture goes from the SoC to the DLP controller over an **8-lane V-by-One** link. Its startup timing (`m_wPanelOnTiming1 = 30 ms`) and spread-spectrum clocking are the candidate settings.
- **Ruled out:** heat (85–87 °C, with limits at 120/130 °C), worn flash storage (0–10% wear), a stuck video processor thread, and a RAM shortage (about 900 MB free at idle).

---

## Device facts

| Item | Value |
|---|---|
| System firmware | C13.2 (Optoma version string `TVOS-04.24.010.04.01`) |
| DDP firmware | C04 (confirmed by `com.coretronic.ddpdownloader` at boot) |
| MCU firmware | C07 (confirmed by `com.coretronic.mcudownloader` at boot) |
| Build ID / path | `P1_Lite`, `/mnt/build/Daily/P1_Lite/P1_848_Oreo`, built 2021-06-03 |
| Build fingerprint | `MStar/P1_Lite/P1_Lite:8.0.0/OPR5.170623.014/TVOS-04.24.010.04.01:userdebug/test-keys` |
| Android | 8.0.0, **security patch 2017-12-01** |
| Build type | `userdebug`, `SECURITY=OFF`, `verifiedbootstate=orange`, SELinux **permissive** |
| SoC | **MStar M7221**: 2× Cortex-A73 + 2× Cortex-A53, **Mali-G51** GPU |
| RAM | 2 GB (2× 1 GB); about 1.7 GB visible to Linux, no swap |
| Storage | 16 GB eMMC |
| DLP controller | **TI DDP6421**, connected over USB (`0451:6421`, 12 Mbit/s control link) *and* a serial link |
| Wi-Fi / Bluetooth | MediaTek combo chip on USB (`0e8d:76a0`) |
| Picture output | 3840×2160 at 60 Hz over **8-lane V-by-One** directly to the DLP side |
| Sensors (from the device tree) | 2× Capella CM36781 eye-safety proximity sensors, InvenSense MPU-6500 motion sensor, DRV8805 focus-motor driver |
| Thermal limits | 120 °C / 130 °C (passive only, **no critical trip**) |

The P2 runs on the **P1 software platform**. The build is literally named `P1_Lite`.

---

## How the P2 is built

Android is one layer of several, and the layers behind the three bugs are mostly **not** Android.

| Layer | What it is | Responsible for |
|---|---|---|
| **MCU** (C07) | Separate microcontroller | Power sequencing, laser, fans, standby |
| **DDP** (C04) | TI DDP6421 display controller | Takes the finished picture and drives the DLP mirror chip |
| **PM51 / Cortex-M4** | Helper cores inside the SoC (`PM.bin`, `cm4` partition) | Standby, wake-up, IR, power management |
| **MBOOT** | MStar's U-Boot-based bootloader | Boot logo (it brings up the V-by-One link first), USB updates, starting Linux |
| **Linux kernel** | MStar-modified kernel | Drivers for HDMI in, video processor, V-by-One out, Wi-Fi |
| **MStar TV middleware** | `tvos`, `com.mstar.tv.service`, `libtvmanager`, `hwcomposer.m7221` | HDMI inputs, picture processing, **HDR**, panel output, **hardware watchdog** |
| **Android 8.0** | Launcher, apps, menus, SurfaceFlinger | UI, apps, Optoma's menus and overlays |

On an HDMI input, the picture goes **HDMI in → MStar video processor → V-by-One → DDP6421 → DMD**. Android only draws the menus on top.

The hardware watchdog block exists (`wdt` in the device tree), but **no Linux watchdog driver is attached**. MStar's middleware drives it directly, so a watchdog reset leaves no trace in the kernel log.

Updating Android wouldn't fix any of the three bugs.

---

## Inside the firmware file

The update file `P1e_Upgrade.bin` (~2.75 GB) is a standard **MStar USB upgrade image**. The first ~5 KB are a **plain-text script** that the bootloader runs, with the location and size of every partition.

```sh
# macOS head doesn't accept "4M", so give it bytes
head -c 4194304 P1e_Upgrade.bin > header.bin
strings header.bin | less
```

### Notable lines in the script

| Line | Meaning |
|---|---|
| `setenv verify n` | Signature checking of images is **disabled** |
| `console=ttyS0,115200` | Serial console is enabled (UART) |
| `androidboot.selinux=permissive` | SELinux only logs, never enforces |
| `KDebug=1` | Kernel debug features on |

> The script **rewrites `mboot` (the bootloader) on every USB update**. Any custom update package should leave out the mboot lines.

### Extracting the config partitions (C13.2 offsets only)

```sh
dd if=P1e_Upgrade.bin of=tvconfig.img   bs=4096 skip=661715 count=3072   # 12 MB, ext4
dd if=P1e_Upgrade.bin of=tvcustomer.img bs=4096 skip=666835 count=4096   # 16 MB, ext4
```

On Linux: `debugfs -R "rdump / out" tvconfig.img`.

### What's in `tvconfig`

- **`config/sys.ini`** selects the panel file, board file, EDIDs and HDR config.
- **`config/panel/UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini`**: the output timing to the DLP side.

  | Setting | Value | Note |
  |---|---|---|
  | `m_ePanelLinkExtType` | `51` | 8-lane V-by-One |
  | `m_dwPanelDCLK` | 594 MHz | 4K60 |
  | `m_wPanelOnTiming1` | **30 ms** | Delay from panel power to signal start. **Candidate fix for half-screen.** |
  | `m_wPanelOnTiming2` | 200 ms | Delay from signal to light source |
  | `m_wSpreadSpectrumStep/Span` | `0x0019` / **`0x00C0`** | Spread-spectrum clocking is on. **Candidate fix for half-screen.** |
  | `m_bForce_Output_60hz` | 1 | Output always 60 Hz |

- **`config/module/Customer_Module.ini`**: `F_URSA_URSA_TYPE = 0`, so **the Ursa/6M30 companion chip isn't used**. The `frc` partition and `6m30_mode.ini` are leftovers from the reference build.
- **`config/EDID_BIN/Optoma_EDID{1..4}_v2.0_*.bin`**: correctly advertise HDR10, BT.2020, 600 MHz and 4:2:0 at 4K50/60. **No HLG, no Dolby Vision.**
- **`config/EDID_BIN/Optoma_EDID{1..4}_v1.4_*.bin`**: **no HDR, no 4K50/60, 300 MHz max.**
- **`boot.ini`**: boot logo and boot chime (`MUSIC_ON = 1`).
- **`delaymount.sh`**: a dead leftover. Nothing calls it, and the devices it mounts don't exist.

### Partition map

| Partition | Device | Size | In the update file? |
|---|---|---|---|
| `MBOOT` | p1 | 3 MB | yes |
| **`MPOOL`** | p2 | 2 MB | **no**: bootloader environment and unit data |
| `misc` | p3 | 512 KB | no |
| `recovery` | p4 | 32 MB | yes |
| `boot` | p5 | 20 MB | yes |
| `optee` | p6 | 6 MB | yes |
| `armfw` / `RTPM` / `dtb` / `frc` / `cm4` | p7–p11 | <1 MB each | yes |
| `system` | p12 | 1.2 GB | yes |
| `userdata` | p13 | 8.8 GB | yes (wiped) |
| `cache` | p14 | 2.5 GB | yes |
| `vendor` | p15 | 1.6 GB | yes |
| `tvservice` | p16 | 160 MB | yes |
| `tvconfig` | p17 | 20 MB | yes |
| `tvdatabase` | p18 | 8 MB | yes (**overwritten**, which is why updates reset settings) |
| `tvcustomer` | p19 | 16 MB | yes |
| **`tvcertificate`** | p20 | 8 MB | **no**: HDCP keys, eye-safety sensor calibration, factory info |

### Bootloader environment (`MPOOL`, non-identifying values)

`bootdelay=0`, `verify=n`, `UARTOnOff=on`, `db_table=1` (panel settings are rebuilt from the ini at the next boot), `DRAM_SIZE1/2=0x40000000`. The `upgrade_status=ERROR` / `MstarUpgrade_complete=0` flags appear to come from the USB check at every power-on. The installed versions are confirmed correct.

---

## Getting a shell

The P2 exposes **ADB on TCP port 5555 with no authentication** (`ro.adb.secure=0`), and a working `su`.

```sh
# macOS
brew install --cask android-platform-tools

adb connect <projector-ip>:5555
adb root                      # "restarting adbd as root"
adb shell                     # prompt: P1_Lite:/ #
```

Notes:
- Inside `adb shell` you're on the projector. Don't type `adb` there; `exit` gets you back to the Mac.
- After `adb root`, plain `adb shell <cmd>` already runs as root.
- This `su` needs a user first: `su 0 sh -c "<cmd>"`. Plain `su -c` fails with `invalid uid/gid`.
- **Don't paste multi-line blocks into the projector's shell.** The terminal mangles them. Run single-line commands from the Mac with `adb shell '...'`.

---

## Backup first

`tvcertificate` and `MPOOL` are unique to each unit and **aren't in any update file**. If the flash fails, or a bad flash wipes them, nothing can restore them: without `tvcertificate`, protected HDMI content (an Apple TV, for example) won't play.

From the Mac, in one line (about 75 MB in total):

```sh
adb root
adb shell 'mkdir -p /data/local/tmp/bk && cd /data/local/tmp/bk && rm -f * && for x in MBOOT:p1 MPOOL:p2 misc:p3 optee:p6 armfw:p7 RTPM:p8 dtb:p9 frc:p10 cm4:p11 tvconfig:p17 tvdatabase:p18 tvcustomer:p19 tvcertificate:p20 boot0:boot0 boot1:boot1; do n=${x%%:*}; d=/dev/block/mmcblk0${x#*:}; dd if=$d of=$n.img bs=4096 && echo "ok $n"; done; md5sum *.img > MD5SUMS; ls -la'

mkdir -p ~/optoma_backup && cd ~/optoma_backup
adb pull /data/local/tmp/bk .
cd bk && md5 -r *.img && cat MD5SUMS     # hashes must match
adb shell rm -r /data/local/tmp/bk
```

> 🔒 **Keep this backup private.** It probably contains your projector's HDCP keys and identifiers. Never upload `tvcertificate.img`, `MPOOL.img` or `misc.img` anywhere. Keep two copies.

---

## Optimization: startup bloat and boot speed

### Measured boot time

```sh
adb shell "logcat -b events -d | grep boot_progress"
```

`boot_progress_enable_screen` is the time from power-on to the home screen, in ms. `boot_progress_start` is when Android begins starting up. Everything before it (about 10.6 s) is bootloader, kernel and hardware power-up, and can't be changed.

| State | Home screen at |
|---|---|
| After removing LiTV, KKTV, WPS, Chromecast clone, FOTA, Alexa | 23.7 s |
| After also removing eShare + AirPlay | **21.5 s** |

### Removed

| Package | What it is | Method |
|---|---|---|
| `com.js.litv.home` | LiTV, a Taiwanese streaming app (hidden, started every boot; **not** the launcher) | `disable-user` |
| `com.kktv.kktv.tv` | KKTV, a Taiwanese streaming app (hidden, started every boot) | `disable-user` |
| `com.ecloud.emedia` | eShare media player | `disable-user` |
| `com.ecloud.eshare.server` | TapCast/eShare server (persistent, ignores `disable-user`) | `uninstall --user 0` |
| `com.ecloud.eairplay` | AirPlay part of TapCast | `uninstall --user 0` |
| `com.allshare.chromcast.castapp` | Chromecast clone (froze at startup) | `disable-user` |
| `cn.wps.moffice_i18n_TV` | WPS Office plus two push-notification services | `disable-user` |
| `com.optoma.fota` | Firmware updater (no updates will come) | `disable-user` |
| `com.coretronic.corealexa` | Alexa integration | `disable-user` |

### Optional extras

| Package | What it is |
|---|---|
| `com.optoma.screensaver.player` | 4K video screensaver. It **caused several of the media crashes**. Also turn the screensaver off in the menu. |
| `com.android.mcast` | Miracast screen mirroring |
| `com.android.gallery3d` | Photo gallery |
| `cm.aptoidetv.pt.optoma_tv` | Optoma Marketplace (only if you don't install apps from it) |

```sh
# disable (reversible with: adb shell pm enable <pkg>)
adb shell pm disable-user --user 0 <package>

# persistent system apps ignore disable-user, so remove them for user 0
# (reversible with: cmd package install-existing <pkg>)
adb shell su 0 sh -c "pm uninstall --user 0 com.ecloud.eshare.server"
adb shell su 0 sh -c "pm uninstall --user 0 com.ecloud.eairplay"
```

### Precompile apps

`dex2oat` (Android's app compiler) runs during startup. Compiling everything ahead of time once (10–20 minutes, safe to interrupt and rerun):

```sh
adb shell cmd package compile -m speed -a        # undo: cmd package compile --reset -a
```

### Snappier menus

```sh
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5
```

### Don't touch

- `tvos`, anything `com.mstar.*`: picture, inputs, HDR, DDP communication
- `com.coretronic.*` (except `corealexa`): OSD, sensors, DDP/MCU control and updates, service menu
- `com.optoma.*` (except `fota` and optionally `screensaver.player`): launcher, input switching, quick menu
- `coretronic.com.bt_project`: Bluetooth speaker / remote

### Not recommended: suspend to RAM

The firmware has MStar suspend-to-RAM support (`Mstar-utopia2k-str`, `str_ignore_wakelock`), but Optoma turned it off (`STR_ENABLE = 0`). Turning it on could make power-on take a few seconds. But resuming would mean waking the DDP, the laser MCU and the V-by-One link in step, which is exactly where the bugs live. Leave it alone until those are understood.

---

## Crash history (tombstones)

`/data/tombstones/` keeps the last 10 native crash dumps across reboots. DropBox on this build only kept recent StrictMode warnings, so the tombstones are the real crash history.

```sh
adb root
adb shell ls -la /data/tombstones/
adb pull /data/tombstones ./tombstones
```

What was found on one unit:

| Tombstone | Process | Crash | Meaning |
|---|---|---|---|
| **09** | **surfaceflinger** | Null pointer in `sscanf` during boot (before the clock synced), with **`UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini` open** | **Display server crashed while reading the panel config at startup.** Android then restarts its interface, which looks like a reboot. **Leading explanation for symptom 3.** |
| 08 | surfaceflinger | Null pointer in `TvManager::setVideoMute` | Happened during a manual reboot (shutdown-time). Harmless. |
| 00, 01, 04, 06 | media.codec | Null pointer in `libOMX.MStar.so` (`MS_OMX_ComponentStateSet`) | Same video-decoder bug four times. The service restarts quietly. |
| 02, 05 | mediaserver | Null pointer opening an audio decoder | Same pattern |
| 03 | mediaserver | `pthread_create failed: Out of memory`, then crash | Media service ran out of memory |
| 07 | mediaserver | Resource-manager abort while **`ScreensaverPlayer.apk`** opened a 4K MP4 | The video screensaver triggers media crashes |

All of these are inside MStar's closed libraries, so you can't patch the code itself. Reducing load (fewer startup apps, no video screensaver) cuts how often they happen.

---

## Diagnostics so far

| Check | Command | Result | Conclusion |
|---|---|---|---|
| eMMC wear | `cat /sys/class/mmc_host/mmc0/mmc0:*/life_time` and `pre_eol_info` | `0x01 0x01` / `01` | Healthy (0–10% worn) |
| SoC temperature | `cat /sys/class/thermal/thermal_zone0/temp` | 85–87 °C; limits 120/130 °C | Not the cause |
| Memory | `grep MemAvailable /proc/meminfo` | ~915 MB free at idle | Fine at steady state |
| Scaler thread | `grep ctxt /proc/<pid of irq/42-scaler>/status` twice | ~1,000 wakeups/s | Healthy (`D` state is just waiting between frames) |
| HDR table load | `dmesg \| grep -iE "autodownload\|HDR"` | Harmless failure with no signal (~44 s); **a second failure ~0.5 s after HDR switched on** | Lead for symptom 2 |
| Watchdog | `ls /dev/watchdog*` | No Linux device | Run by MStar middleware; resets leave no kernel trace |
| DDP link | `/sys/bus/usb/devices/*/product` | `DDP6421 0451:6421 speed=12` | Connected (control channel only) |
| Boot reason | `getprop`, `/proc/cmdline` | Nothing recorded | Hence persistent logging |

Reference md5 of the live config (C13.2):
```
753f7431ccbd38fb8ef03e188c058bf6  panel/UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini
8e158acfc74ff6882eda872f449150c7  sys.ini
df3395e663479db61eca5996a1a4454a  model/Customer_1.ini
```

---

## Settings database findings

`adb pull /tvdatabase/Database/user_setting.db` (SQLite, 77 tables). Compared against the factory-default copy in `tvconfig/TvBackup/Database/`.

| Table / field | Value | Why it matters |
|---|---|---|
| `tbl_HdmiEdidInfo` | slots 0, 1, 3 = **2.0**; slot **2 = 1.4** | Slot 2 (probably HDMI 3) can't get HDR or 4K60 |
| `tbl_EDIDAutoSwitch.bEDIDAutoSwitch` | **1** | The projector can swap 1.4/2.0 EDIDs by itself, which makes the source reconnect and possibly fall back to SDR. **Lead for symptom 2.** |
| `tbl_HDMI_EQ` | slot 0: auto **off**; slots 1–3: auto | Fixed equalization on HDMI 1 |
| `tbl_SystemSetting.bEnableWDT` | **1** | Hardware watchdog on (no timeout field) |
| `tbl_mstCECSetting` | CEC, auto power-on, auto standby, ARC, amp control all **1** | A common source of handshake trouble at power-on |
| `tbl_SNConfig` | `SSC_ENABLE=1`, `ENABLE_6M30=0`, `STR_ENABLE=0` | Matches the firmware |
| `tbl_MfcMode.eMFC` | 3 → **4** (changed) | PureMotion level. Off is recommended for films. |
| `tbl_SystemSetting.u8ColorRangeMode` | 2 → **0** (changed) | HDMI color range. Set **Auto** in the menu. |
| HDMI 2 picture mode #3 | Noise reduction **off**, DLC off | Good for a clean digital source |

Input source codes (from `setInputSource` in logcat): **`23` = HDMI 1, `24` = HDMI 2, `34` = home screen.** HDMI 3 is presumably `25`.

---

## HDMI, HDR and the Apple TV

The test unit uses **HDMI 2 with an Apple TV 4K** (EDID 2.0, auto equalization).

### Healthy HDR signature

```sh
adb shell "logcat -d | grep -iE 'bHdrVideo|bIsHdrRunning|HDR_ON|Autodown_HDR|FireAutoDownload' | tail -20"
```

| `bHdrVideo` | `bIsHdrRunning` | Meaning | Next step |
|---|---|---|---|
| **0** | 0 | The source isn't sending HDR, so the handshake went wrong | CEC off, EDID auto-switch off |
| **1** | **0** | Source sends HDR, but the projector failed to switch on HDR | Look for `FireAutoDownload ... Fail` |
| 1 | 1 | Both sides say HDR is on | Picture-mode or tone-mapping issue |

`IsOpenHdrVideo` is HDR10/HLG and `IsDolbyHdrVideo` is Dolby Vision. The P2 doesn't advertise Dolby Vision, so expect 0 there.

### When HDR fails, also check the Apple TV

**Settings → Video and Audio → Format:**
- **SDR**, or HDR greyed out: the Apple TV decided the projector can't do HDR (handshake problem)
- **HDR**, but the projector shows SDR: the projector side failed

### Recommended Apple TV settings

- Format **4K SDR 60 Hz** + **Match Content → Match Dynamic Range** on
- Test with **Settings → Remotes and Devices → Control TVs and Receivers** off and projector CEC off. Power the projector on first, wait for the home screen, then wake the Apple TV.
- **Check HDMI Connection** makes the Apple TV re-read the projector's capabilities without a reboot

---

## Logging: catching the bugs

The failures happen **at startup**. A reboot wipes the evidence unless logs are persisted.

### Persistent Android log (set once)

```sh
adb root
adb shell setprop persist.logd.size 16M
adb shell setprop persist.logd.logpersistd logcatd
adb reboot
# check:
adb shell ls -la /data/misc/logd/          # logcat, logcat.001, ...
```

This records from about 7 s into every boot, before ADB and before the picture comes up, so the `tvos` HDR/signal/panel messages at startup are captured.

### Kernel log

`ro.logd.kernel` is set to `false` in the firmware and overrides `persist.logd.kernel`, so logd doesn't capture kernel messages on this build. Options:

1. Check whether `dmesg` now covers the whole boot (with less startup spam, it may): `adb shell "dmesg | head -2"`. If it starts near `[0.000000]`, plain `dmesg` after a failure is enough.
2. Start a kernel logger by hand after each power-on (it misses the first ~30 s):
   ```sh
   adb shell 'nohup sh -c "cat /proc/kmsg | grep -v thread_info_cache >> /data/local/tmp/kmsg.txt" >/dev/null 2>&1 &'
   ```

### After a failure

1. **Half-screen / no HDR:** don't power-cycle. Connect and pull.
2. **Startup reboot:** wait for it to come back, then pull.

```sh
adb connect <projector-ip>:5555
adb root
adb pull /data/misc/logd/ ./projector_logs/
adb pull /data/tombstones ./tombstones
adb shell dmesg > fail_dmesg.txt
```

A new `surfaceflinger` tombstone timed with a restart in the log confirms the display-crash theory for symptom 3.

**Open question for symptom 1:** when the image is half, is the **Optoma boot logo** already split? If yes, the fault is in the bootloader's V-by-One setup (only a UART console would show it). If not, Linux/`tvos` re-initialization is to blame, and the logs above will catch it.

---

## Open hypotheses and next experiments

Ordered from least to most invasive. Change **one thing at a time**, and back up first.

| # | Symptom | Experiment | Risk |
|---|---|---|---|
| 1 | Reboots | Startup bloat removed ✅. Precompile apps. Disable the video screensaver. Watch whether reboots get rarer. | None |
| 2 | HDR, reboots | **HDMI-CEC off** on the projector and the Apple TV ("Control TVs and Receivers") | None |
| 3 | HDR | Apple TV: 4K SDR + Match Dynamic Range. Use "Check HDMI Connection" when HDR fails. | None |
| 4 | HDR | Set `bEDIDAutoSwitch = 0` in `user_setting.db` | Low. Back up the DB first. |
| 5 | Half-screen | Raise `m_wPanelOnTiming1` from 30 to 200–500 ms | **Medium.** SurfaceFlinger parses this file at boot (tombstone 09). A bad edit could crash it on every boot. ADB still comes up, so you can push the original back. |
| 6 | Half-screen | Set `m_wSpreadSpectrumSpan`/`Step` to 0 | Medium (same file) |
| 7 | HDR | If the HDR table-load failure lines up with visible HDR failures, retry the HDR switch from userspace | Research |

Editing the panel ini live (no USB reflash needed):

```sh
adb root
adb shell mount -o remount,rw /tvconfig
adb pull /tvconfig/config/panel/UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini panel.ini.orig
# edit a copy, keep line endings and format identical, then:
adb push panel.ini /tvconfig/config/panel/UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini
adb reboot
# if anything goes wrong:
adb push panel.ini.orig /tvconfig/config/panel/UD_VB1_8LANE_M28DGJ_L30_P1_Lite.ini
```

`db_table=1` in the bootloader environment means the bootloader rebuilds its panel settings from the ini at the next boot.

---

## Security notes

- **Android security patch level: 2017-12-01.** The 2021 build date is when Optoma compiled its own changes. Google's Android security fixes were never merged in.
- **Unauthenticated root ADB on port 5555.** Anyone on your network has full control of the projector, including saved Wi-Fi credentials.
- **Bluetooth:** the patch level predates fixes like BlueFrag (CVE-2020-0022). Bluetooth is on because the remote uses it.
- **WebView:** Chrome/WebView 138 is the last version for Android 8.

Recommendations: put the projector on a **guest network or VLAN**, block port 5555 at the router if you can, and don't sign into important accounts on it.

---

## Undo everything

```sh
# re-enable disabled apps
adb shell pm enable <package>

# restore apps removed for user 0
adb shell su 0 sh -c "cmd package install-existing com.ecloud.eshare.server"
adb shell su 0 sh -c "cmd package install-existing com.ecloud.eairplay"

# undo precompilation
adb shell cmd package compile --reset -a

# turn off persistent logging
adb shell setprop persist.logd.logpersistd ""
adb shell setprop persist.logd.size ""

# animations back to normal
adb shell settings put global window_animation_scale 1
adb shell settings put global transition_animation_scale 1
adb shell settings put global animator_duration_scale 1
```

If anything goes badly wrong, flashing the original `P1e_Upgrade.bin` from USB restores the whole system (and resets settings). It does **not** restore `tvcertificate` or `MPOOL`, which is why the [backup](#backup-first) comes first.

---

## Contributing logs

If you own a P2 with these bugs, logs from a **failed** power-on are the most useful thing you can contribute. Please open an issue with:

- Which symptom (half-screen / no HDR / reboot), and whether the **boot logo** was already affected
- Your source and how it's connected (direct or through an AV receiver; cable type and length), and which HDMI port
- `/data/misc/logd/` contents, `fail_dmesg.txt`, and any **new tombstones**
- Your boot time (`boot_progress_enable_screen`)
- `md5sum` of the three config files in [Diagnostics so far](#diagnostics-so-far)

Remove Wi-Fi SSIDs, account names, IP addresses and serial numbers before posting. **Never upload partition backups.**
