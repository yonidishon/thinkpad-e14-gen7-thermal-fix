# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Working Guidelines for Claude Code

**CRITICAL: These are permanent instructions that must be followed in every session:**

1. **Always use `sudo` for system diagnostic commands**:
   - `dmesg` requires root privileges on Ubuntu 24.04
   - When checking kernel logs, always use `sudo dmesg`, never just `dmesg`
   - Verification scripts that check dmesg must use `sudo` to avoid false negatives

2. **Document findings as we work**:
   - Update CLAUDE.md with new discoveries about hardware issues
   - Record attempted fixes and their outcomes
   - Maintain accurate kernel parameter documentation
   - Add new workarounds to the "System Workarounds Applied" section

3. **User preferences**:
   - No unnecessary scripts - provide direct instructions when possible
   - User will run commands manually when given clear guidance
   - Focus on documentation over automation

## Project Overview

This repository contains diagnostic and monitoring tools for analyzing and mitigating system hangs on a ThinkPad E14 Gen 7 (Model 21SX005CIV) running Ubuntu 24.04. The laptop has experienced hangs due to:

1. **ACPI/EC Communication Failure**: ~~ThinkPad ACPI Embedded Controller access fails~~ **RESOLVED 2026-03-19** - BIOS updated via r30uj55wd.iso. EC now fully operational: `/proc/acpi/ibm/fan` and `/proc/acpi/ibm/thermal` available, fan control handled by BIOS automatically.
2. **Intel i915 Graphics Driver Instability**: Arrow Lake-P (Core Ultra 7 255H) graphics have cursor update failures. Mitigated via kernel parameters; may be resolved in kernel 6.17.0-19 (not yet confirmed).

## Core Tools

### System Analysis
- **`analyze_system_hang.py`**: Comprehensive Python script that analyzes system logs (journalctl, dmesg) to identify causes of freezes. Checks for kernel panics, OOM events, graphics issues, hardware errors, thermal problems, disk errors, and CPU lockups.

### Temperature Monitoring
**Note (2026-03-19):** With the BIOS update fixing the EC, `thinkpad_acpi` now provides proper thermal sensors and fan control. The custom monitoring scripts below are no longer necessary for safety - the BIOS controls the fan automatically. They remain in the repo for reference but can be safely ignored.

- **`temp_monitor_gui.sh`**: Background daemon that monitors `/sys/class/thermal/thermal_zone*/temp` every 10 seconds and shows desktop notifications when temperatures exceed thresholds (warning at 85°C, critical at 90°C).
- **`monitor_temps.sh`**: Interactive console monitor that displays real-time temperatures with color-coded output, refreshing every 2 seconds.
- **`cpu_stress_test.py`**: Multi-process CPU stress testing tool using math operations (sqrt, sin, cos, powers) to generate heat for thermal testing.

To check temperatures now use: `cat /proc/acpi/ibm/thermal` or `cat /proc/acpi/ibm/fan`.

### Post-Hang Analysis
- **`post_hang_analysis.py`**: Comprehensive post-reboot analysis script designed to run immediately after a hard reset. Analyzes the previous boot's journalctl logs to identify: i915 GPU errors (cursor failures, atomic update failures, DSB errors, GPU hangs), ACPI/EC thermal failures, lid/suspend state, kernel lockups, OOM events, and network interface churn. Outputs root cause determination with severity rating and actionable recommendations. **[ADDED 2026-09-09] Mutter window-stack check (LP #2064709):** counts `meta_window_set_stack_position_no_sync` assertions per day, reports whether one fired within an hour of the freeze, detects the corroborating alt-tab/stage-view allocation stalls, and records which display backend the session ran under (`session_type`: wayland/x11). Before this the script returned "Unable to determine exact root cause" on every one of the four mutter freezes. Supports `--save` (JSON report to `reports/`) and `--json` (stdout) output modes.

### Installation & Setup
- **`install_temp_monitor.sh`**: Interactive installer that offers systemd service or autostart desktop entry installation methods for the temperature monitor.
- **`temp-monitor.service`**: Systemd user service configuration for running the GUI monitor as a background service.
- **`temp-monitor.desktop`**: XDG autostart desktop entry for starting the monitor on login.

## Architecture

### Temperature Monitoring System
The monitoring system works around broken hardware by reading kernel thermal zones directly:

1. **Data Source**: `/sys/class/thermal/thermal_zone*/temp` (millicelsius format)
2. **State Tracking**: Uses timestamp-based cooldown (`last_warning_time`, `last_critical_time`) to prevent notification spam (5-minute cooldown between repeats)
3. **PID Management**: `temp_monitor_gui.sh` uses a PID file (`~/.temp_monitor.pid`) to prevent multiple instances
4. **Logging**: All events logged to `~/.temp_monitor.log` with timestamps
5. **Notifications**: Multi-method approach using `notify-send` (non-blocking) and `zenity` (blocking for critical alerts)

### System Analysis Workflow
The `analyze_system_hang.py` script follows this pattern:
1. Check if running as root (warns if not, since some logs require privileges)
2. Query system info (CPU, GPU, memory, boot times)
3. Run independent checks in sequence (kernel panics, OOM, hardware errors, graphics, thermal, disk, CPU lockup, suspend/resume)
4. Display last 50 messages from previous boot
5. Color-coded output using ANSI escape codes (red for errors, yellow for warnings, green for success)

## Common Commands

### Post-Hang Analysis (run after hard reset)
```bash
# Full analysis of previous boot that caused the hang
sudo python3 post_hang_analysis.py

# Save report as JSON for future reference
sudo python3 post_hang_analysis.py --save

# Machine-readable JSON output
sudo python3 post_hang_analysis.py --json
```

### Temperature Monitoring
```bash
# Install monitor (interactive - choose systemd or autostart)
./install_temp_monitor.sh

# View real-time console temperatures
./monitor_temps.sh

# Check GUI monitor status (systemd method)
systemctl --user status temp-monitor.service

# View temperature logs
tail -f ~/.temp_monitor.log

# Stop monitor
systemctl --user stop temp-monitor.service  # systemd method
pkill -f temp_monitor_gui.sh                # autostart method

# Manually check current temperatures
cat /sys/class/thermal/thermal_zone*/temp | awk '{print $1/1000 " C"}'
```

### CPU Stress Testing
```bash
# Interactive stress test (will prompt for confirmation)
python3 cpu_stress_test.py -d 60

# Stress specific number of cores
python3 cpu_stress_test.py -c 4 -d 30

# Gradual ramp-up test
python3 cpu_stress_test.py -d 60 --ramp-up

# Quick 10-second test
python3 cpu_stress_test.py --quick
```

## System Workarounds Applied

### Kernel Parameters (GRUB Configuration)

Current kernel parameters in `/etc/default/grub`:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_psr=0 i915.enable_dsb=0 i915.enable_dc=0 split_lock_detect=off"
```

**Removed 2026-03-19:** `acpi_ec_no_wakeup` - EC workaround, no longer needed after BIOS update.

**[APPLIED 2026-06-28]** `split_lock_detect=off` — disables split-lock detection so VMware Windows-VM split-lock traps no longer take a host-wide bus lock that stalls every core. Added after the 2026-06-27 compositor freeze. Confirmed active in `/proc/cmdline`.

**[REQUIRED]** `i915.enable_psr=0` and `i915.enable_dsb=0` — i915 atomic update failures confirmed on kernel 6.17.0-19 (2026-03-20). These params are still needed. Not fixed by kernel update.

**[REQUIRED]** `i915.enable_dc=0` — added 2026-03-22 after kernel panic ~25min post-resume from s2idle. Disables Display C-states (GPU power gating during suspend/resume). Trade-off: slightly higher idle GPU power draw.

After modifying GRUB config, always run:
```bash
sudo update-grub
sudo reboot
```

### Lockup Panic / kdump Capture

**[APPLIED 2026-10-28]** `/etc/sysctl.d/90-lockup-panic.conf`:
```
kernel.hardlockup_panic=1
kernel.softlockup_panic=1
kernel.sysrq=1
```
Applied live with `sudo sysctl --system` and confirmed in `/proc/sys/kernel/` (`hardlockup_panic=1`, `softlockup_panic=1`, `sysrq=1`). Persists across reboots; `90-` sorts after Ubuntu's `10-magic-sysrq.conf` (`sysrq=176`), so it wins.

**Why:** kdump was armed but the defaults (`*_lockup_panic=0`) made the NMI/soft-lockup watchdogs only *log* a lockup, which a frozen system cannot write. The 2026-10-25 and 2026-10-27 idle freezes left no evidence for that reason. Now a detected lockup panics → kdump writes to `/var/crash/`.

**During a freeze:** press **Alt+PrtSc+C without Fn** on the built-in keyboard (forces a crash dump; verified 2026-11-03), wait 3 min, then the power button - works only if the kernel still handles the keyboard. `sysrq=1` enables all SysRq functions (previously 176 = sync/remount/reboot only).

**After the next freeze:** check `ls /var/crash/` for a timestamped dump directory (`dmesg.*` inside holds the panic trace), **and** `sudo ls -R /var/lib/systemd/pstore/` - EFI pstore caught the 2026-12-10 panic when kdump failed. If capslock is blinking, the kernel has already panicked and Alt+PrtSc+C does nothing.

**Revert:** `sudo rm /etc/sysctl.d/90-lockup-panic.conf && sudo sysctl --system`.

### DSB (Display State Buffer) Issue - Diagnosis and Fix

**Problem:** Arrow Lake-P graphics (Core Ultra 7 255H) produces DSB poll errors:
```
[drm] *ERROR* [CRTC:88:pipe A] DSB 0 poll error
```

**Attempted Fix #1 - Mesa Downgrade (UNSUCCESSFUL):**
- Downgraded Mesa from 25.3.4 (Kisak PPA) to 25.2.8 (Ubuntu stable)
- Downgraded XWayland from 24.1.6 to 23.2.6
- Held packages to prevent auto-upgrade
- **Result:** DSB error persisted after downgrade and reboot
- **Conclusion:** DSB issue is in the kernel i915 driver, not Mesa userspace

**Working Fix - Disable DSB in Kernel:**
- Added `i915.enable_dsb=0` to GRUB kernel parameters
- This disables the Display State Buffer feature in i915 driver
- Trade-off: Slightly higher power consumption, but eliminates DSB errors
- **Verification:** After reboot, check with `sudo dmesg | grep -i 'DSB.*error'`

### Mesa/XWayland Package Status

**2026-03-09:** Mesa packages were **unholded and upgraded** from 25.2.8 to 26.0.1 (Kisak PPA). XWayland upgraded from 23.2.6 to 24.1.6. The holds were originally placed during DSB troubleshooting but are no longer needed since the DSB issue is in the kernel i915 driver, not Mesa userspace. Clean boot confirmed with Mesa 26.0.1 — no DSB/atomic/cursor errors.

To re-hold if needed:
```bash
sudo apt-mark hold mesa-vulkan-drivers libegl-mesa0 libgl1-mesa-dri \
  mesa-va-drivers mesa-vdpau-drivers libglx-mesa0 mesa-libgallium xwayland
```

### Auto-Suspend on Idle (Hang Prevention)

**2026-03-09:** Configured GNOME to auto-suspend after 20 minutes of inactivity on both AC and battery. This prevents the i915 GPU from running idle for extended periods (which caused the 2026-03-09 hang).

**[UPDATED 2026-07-08] Timeout raised 20min → 60min** to cut suspend/resume churn. Each resume on the dual-monitor setup (eDP-1 + DP-3) makes mutter re-stack windows across monitors, which pokes the buggy window-stack code (LP #2064709) and accelerates the corruption that freezes the compositor. On the 2026-07-08 boot, 4 of 12 `meta_window_set_stack_position_no_sync` assertions fired within 1–15 min *after* a resume. Raising the timeout to 60min means short work-breaks no longer trigger a suspend cycle, while genuinely-long/overnight idle still suspends — so the i915 idle-GPU-hang protection (the reason auto-suspend exists) is preserved. Tune higher (90/120min) if churn persists.

**Settings applied:**
```bash
# Auto-suspend after 60min idle (AC and battery) — raised from 20min on 2026-07-08
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'suspend'
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-timeout 3600
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type 'suspend'
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-timeout 3600

# Lid close: lock only, no suspend (user preference)
gsettings set org.gnome.settings-daemon.plugins.power lid-close-ac-action 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power lid-close-battery-action 'nothing'
```

**logind.conf** (`/etc/systemd/logind.conf`):
```
HandleLidSwitch=lock
HandlePowerKeyLongPress=poweroff
IdleAction=suspend
IdleActionSec=60min
```

**[UPDATED 2026-10-26]** Removed the invalid `IdleActionIgnoreInhibitors=yes` line and the stray `:` on line 1. Takes effect after the next boot.

**[UPDATED 2026-07-08] `IdleActionSec` raised 20min → 60min.** This is the timeout that actually fires the suspend (`IdleActionIgnoreInhibitors=yes` makes it authoritative over the GNOME gsettings path). Raised to reduce suspend/resume churn feeding the mutter window-stack bug — see the Auto-Suspend rationale above. **Requires reboot to apply** (never restart logind on Wayland).

**[CORRECTION 2026-10-25] `IdleActionIgnoreInhibitors` is not a real logind key - it has been ignored on every boot.** systemd 255 logs `/etc/systemd/logind.conf:46: Unknown key name 'IdleActionIgnoreInhibitors' in section 'Login', ignoring.` (seen on all boots checked, Sep 17 → Oct 21). The suspends credited to it worked for another reason: the inhibitors listed below are `sleep` *delay* locks, which never block `IdleAction` - only `idle` inhibitors do. Line 1 of the file also has a stray `:` (`Assignment outside of section`), harmless. The original rationale is kept below for history:

**`IdleActionIgnoreInhibitors=yes`** is required because multiple apps hold `sleep` inhibitors that block `IdleAction` by default: Google Antigravity, GNOME Shell, gsd-power, gsd-media-keys. Without this, logind will never fire the idle suspend. Use `systemd-inhibit --list` to see active inhibitors.

**CRITICAL:** After editing logind.conf, always **reboot** to apply changes. NEVER run `sudo systemctl restart systemd-logind` on a running Wayland session — it kills the entire graphical session and the resulting GDM login screen will hang (2026-03-12 incident).

**Behavior:** Closing the lid locks the screen. After 20 minutes of inactivity, the system suspends (s2idle) via logind — this bypasses both the GNOME clamshell inhibitor and app sleep inhibitors.

### Suspend Guard for Long-Running Tasks

**2026-04-06:** Since `IdleActionIgnoreInhibitors=yes` bypasses normal sleep inhibitors, a systemd `ExecCondition` override blocks suspend when specific processes (e.g., Shotcut video export) are running.

**Script:** `/usr/lib/systemd/system-sleep/check-exports.sh`
```bash
#!/bin/bash
case $1 in
    pre)
        if pgrep -x melt-7 > /dev/null || pgrep -x ffmpeg > /dev/null; then
            echo "Blocking suspend: video export in progress" | systemd-cat -t check-exports
            exit 1
        fi
        if pgrep -x claude > /dev/null; then
            echo "Blocking suspend: claude process running" | systemd-cat -t check-exports
            exit 1
        fi
        ;;
esac
exit 0
```

**[REMOVED 2026-06-28] The `claude` block:** it blocked idle-suspend during *every* Claude Code session, which defeated the idle-suspend hang-prevention strategy and kept the machine on the extended-uptime compositor-accumulation path. It contributed to the 2026-06-27 hang being unrecoverable (41 idle-suspend attempts skipped). Removed; only the `melt-7`/`ffmpeg` video-export block remains. The script block shown above reflects the historical state — the live script no longer contains the `claude` check.

**Override:** `/etc/systemd/system/systemd-suspend.service.d/check-exports.conf`
```ini
[Service]
ExecCondition=/usr/lib/systemd/system-sleep/check-exports.sh pre
```

**How it works:** `ExecCondition` runs before `systemd-suspend.service` starts. If it returns non-zero, the suspend is skipped entirely. logind will retry after another 20min idle period.

**Note:** The sleep hook scripts in `/usr/lib/systemd/system-sleep/` alone are NOT sufficient — newer systemd versions treat them as informational only and proceed with suspend regardless of exit code. The `ExecCondition` override is required.

**Shotcut details:** Installed via snap (`/snap/shotcut/`). During export, runs `melt-7` (MLT framework renderer), which internally uses ffmpeg. The process name is `melt-7`, not `melt`.

**To add more processes:** Add more `pgrep` checks in the script (e.g., `pgrep -x handbrake`), then `sudo systemctl daemon-reload`.

## Hang Incident Log

### 2026-03-09: i915 GPU Hard Hang During Extended Idle

**Symptom:** Lock screen displayed but keyboard/mouse completely unresponsive. Required hard reset.

**Timeline:**
- Mar 07 18:18 - Boot (kernel 6.17.0-14-generic, all kernel params applied)
- Mar 07 19:03 - First `Cursor update failed: drmModeAtomicCommit: Invalid argument`
- Mar 07 20:39 - `i915 *ERROR* Atomic update failure on pipe B`
- Mar 08 00:09 - Lid closed (final time), system idle on lock screen
- Mar 08 00:11 - Second cursor update failure (USB dock reconnection event)
- Mar 08-09 - System idle for ~31 hours, only network/cron activity
- Mar 09 07:05 - Last log entry (cron job)
- Mar 09 09:55 - Hard reset / new boot

**Root Cause:** i915 GPU driver hard hang during extended idle lock screen operation. The cursor/atomic update failures were early precursors of GPU instability. Over ~37 hours of continuous operation with the lock screen actively rendering on the GPU, the driver entered an unrecoverable state that froze the entire system including journald (no panic logged). Contributing factors: no thermal management (ACPI/EC broken), no suspend triggered (s2idle not activated despite lid being closed), and excessive network interface churn (446 route changes from USB ethernet flapping, each triggering compositor updates).

**Fixes Applied:**
1. Enabled auto-suspend after 20min idle on AC (was set to 'nothing')
2. Upgraded Mesa 25.2.8 → 26.0.1, XWayland 23.2.6 → 24.1.6 (clean boot, no new errors)
3. Removed Mesa/XWayland package holds (no longer needed)

**Analysis:** Run `sudo python3 post_hang_analysis.py` after any future hang. Report saved in `reports/`.

### 2026-03-12 (Morning): GDM Auth Failure After Extended Idle With Lid Closed

**Symptom:** Lock screen visible, **mouse responsive**, keyboard and mouse clicks unresponsive. Required hard reset.

**Timeline:**
- Mar 11 09:01 - Boot
- Mar 11 10:32 - First cursor update failure (i915, pre-existing issue)
- Mar 11 20:33 - Second cursor update failure
- Mar 11 23:37 - Lid closed, system idle overnight
- Mar 12 09:54:05 - Lid opened (user turned on remote screen)
- Mar 12 09:54:13 - gnome-shell begins spamming `Gio.IOErrorEnum: The connection is closed` from GDM auth code
- Mar 12 09:54:24 - Power key pressed (hard reset)
- Mar 12 09:55:58 - New boot

**Root Cause:** GDM authentication service DBus failure triggered 8 seconds after lid open / display reconfiguration. The GPU compositor kept rendering (mouse cursor moved normally), but the unlock dialog's authentication backend was dead — keyboard and mouse clicks could not be processed. This is NOT an i915 GPU hang. The system ran without suspending for ~24h despite lid being closed for 10h because GNOME's auto-suspend was inhibited by the clamshell+external-monitor detection in gsd-power.

**Fixes Applied:**
1. Added `IdleAction=suspend` and `IdleActionSec=20min` to `/etc/systemd/logind.conf` — bypasses clamshell inhibitor
2. Improved `post_hang_analysis.py` to detect GDM auth failures and distinguish from GPU hangs

### 2026-03-12 (Afternoon): Hang Caused by `systemctl restart systemd-logind`

**Symptom:** Ran `sudo systemctl restart systemd-logind` to apply logind.conf changes. This killed the Wayland session, GDM login screen appeared, then hung in the same GDM auth failure state.

**Root Cause:** On Wayland, restarting logind terminates the entire graphical session. The resulting GDM login screen entered the same DBus failure state as the morning incident.

**Lesson:** NEVER run `sudo systemctl restart systemd-logind` on a running Wayland session. Always reboot to apply logind.conf changes.

### 2026-03-17: Extended Idle GPU Hang (Sleep Inhibitors Blocked Suspend)

**Symptom:** System found hanged. Last log Mar 16 07:32:02, reboot Mar 17 14:50:48 — frozen for 1 day 7 hours. Required hard reset.

**Timeline:**
- Mar 12 11:48:42 - Boot (after logind restart incident reboot)
- Mar 12–15 - Normal use; several cursor update failures (pre-existing i915 issue)
- Mar 15 22:40:03 - Lid closed; system idle on lock screen with external monitor
- Mar 16 07:32:02 - Last log entry (system still alive 8.9 hours after lid close)
- Mar 17 14:50:48 - Reboot after hard reset

**Root Cause:** Extended idle GPU hang — identical pattern to the 2026-03-09 incident. Despite `IdleAction=suspend` being configured, the system never suspended because sleep inhibitors blocked it. `systemd-inhibit --list` revealed 4 sleep inhibitors: **Google Antigravity** (unknown Google app installed on system), **GNOME Shell**, **gsd-media-keys**, and **gsd-power**. Antigravity holds a persistent sleep inhibitor even when idle/backgrounded.

**Why script misidentified:** `post_hang_analysis.py` reported "GDM auth failure" because 3 GDM assertion errors existed in the logs — but those were from boot time (Mar 12 11:48:48), not near the hang. Script fixed with timing check (GDM errors must be within 2 hours of hang to count).

**Fixes Applied:**
1. Added `IdleActionIgnoreInhibitors=yes` to `/etc/systemd/logind.conf` — forces suspend after 20min regardless of inhibitors
2. Fixed `post_hang_analysis.py`: GDM timing check, sleep inhibitor detection, improved "never suspended + GPU errors" root cause pattern

### 2026-03-22: Kernel Panic After Resume from s2idle

**Symptom:** System completely unresponsive — no keyboard, no mouse. Capslock LED blinking (kernel panic indicator). Lid was closed. Required hard reset.

**Timeline:**
- Mar 21 19:43 - Boot (kernel 6.17.0-19, i915.enable_psr=0, i915.enable_dsb=0)
- Mar 21 20:25 - i915 cursor update failure (pre-existing issue, not the root cause)
- Mar 21 22:52 - logind idle suspend fired — system suspended (IdleActionIgnoreInhibitors=yes working)
- Mar 22 10:01 - Resumed after 11h sleep — normal
- Mar 22 11:48 - Suspended again (logind idle)
- Mar 22 12:14 - Resumed from second suspend
- Mar 22 12:22 - Login keyring unlocked
- Mar 22 12:39 - Last log entry
- Mar 22 ~12:40-13:00 - Kernel panic (capslock blinking), hard reset

**Root Cause:** Kernel panic ~25 minutes after resume from s2idle. Exact panicking subsystem unknown (no kdump installed at the time, pstore empty). Prime suspect: i915 GPU driver failing to cleanly reinitialize Display C-states after suspend/resume. Capslock blinking confirms kernel-level panic, not a userspace or GPU driver soft hang.

**Note:** `IdleActionIgnoreInhibitors=yes` worked correctly — two successful suspend cycles occurred. This is a resume stability issue, not an idle hang.

**Fixes Applied:**
1. Added `i915.enable_dc=0` to kernel parameters — disables Display C-states to reduce GPU power gating aggressiveness on resume
2. Installed `linux-crashdump` — enables kdump for future kernel panic capture (`/var/crash/`)

### 2026-04-04: gnome-shell Compositor Freeze During Active Use

**Symptom:** System completely unresponsive — no keyboard, no mouse. No capslock blinking (no kernel panic). System was actively in use. Required hard reset.

**Timeline:**
- Mar 22 13:11 - Boot (kernel 6.17.0-20, all three i915 params active)
- Mar 22–Apr 03 - Normal use, 13 days of uptime
- Apr 03 19:15 - Suspended (logind idle)
- Apr 04 17:55 - Resumed cleanly after 22.6h sleep
- Apr 04 18:33 - Chrome begins reporting Wayland presentation feedback errors every minute
- Apr 04 18:42 - Last log entry
- Apr 04 ~19:30 - Hard reset

**Root Cause:** gnome-shell compositor crash/freeze during active use, approximately 47 minutes after resume. No kernel panic (no capslock blink, no kdump written) — `i915.enable_dc=0` successfully prevented the previous kernel panic type. Chrome's repeated `wayland_frame_manager: The server has buggy presentation feedback` errors indicate the Wayland compositor (gnome-shell) was failing to respond to presentation protocol requests in the minutes before the hang. gnome-shell had already crashed once on Apr 2 during the same boot (crash dump in `/var/crash/`). A second crash on Apr 4 likely failed to auto-restart.

**Note:** This is a different crash type from all previous hangs. The i915 kernel params are working (no kernel-level errors). The problem is in userspace (gnome-shell on Wayland). After 13 days of uptime, gnome-shell accumulated state and became unstable.

**Fixes Applied:**
1. Fixed `post_hang_analysis.py` false positives: EC grep pattern, kdump/GPU hang false match, outdated recommendations

**Potential Workaround:**
- Periodic reboots (e.g., weekly) to reset gnome-shell state — avoids long-uptime accumulation
- No definitive fix yet; need more data

### 2026-05-17: Mutter Window-Stack Corruption Compositor Freeze (Task Switcher Hung)

**Symptom:** System completely unresponsive — no keyboard, no mouse, **no capslock blinking** (rules out kernel panic). User reported the alt-tab task switcher was hanging immediately before the full freeze. Required hard reset.

**Timeline:**
- May 10 11:12 - Boot (kernel 6.17.0-23, all three i915 params active, mutter 46.2-1ubuntu0.24.04.15)
- May 10 12:57:26 - First `Invalid window geometry for xdg_surface@59` warning (snap LibreOffice on Wayland)
- May 12 10:01 - First `meta_window_set_stack_position_no_sync: assertion 'window->stack_position >= 0' failed` (mutter window-stack assertion)
- May 12-16 - Assertion fires intermittently; **frequency escalates** (5/day → 8/day on May 16)
- May 17 07:43:43 - Assertion fires (after launching LibreOffice from desktop)
- May 17 07:44:01 - Assertion fires again
- May 17 07:46:05 - Last log entry (Chrome network error — unrelated)
- May 17 07:47:27 - Hard reset (gap: 1m 22s)

**Root Cause:** Mutter internal window-stack bookkeeping corruption. Over 6.8 days of uptime, 25 `meta_window_set_stack_position_no_sync` assertions accumulated, with rate escalating in the final 24h. The assertion lives in mutter's window stack — the same data structure the alt-tab task switcher walks. When the user invoked the switcher, mutter tried to enumerate the corrupted stack and the compositor jammed completely. NOT a kernel panic (no capslock blink, no kdump), NOT an i915 hang (no GPU errors near hang), NOT GDM auth (no GDM activity near hang).

**Known Upstream Bug (no fix released for Noble's mutter 46.x as of 2026-05):**
- LP #2064709 — "Confirmed" since May 2024, still open. Affects mutter 46.x through 50.x on Ubuntu Noble through Questing.
- GNOME mutter #1647 — upstream, no fix merged.
- ubuntu/Tiling-Assistant#329 — same crash signature, closed unresolved ("can't reproduce").
- Documented triggers: moving windows between monitors (especially "throw to top to maximize"), Wayland clients with invalid `xdg_surface` geometry (snap apps), Tiling Assistant tile/untile operations.

**Likely trigger on this machine:** Combination of (a) **Tiling Assistant extension** manipulating window stack across the dual-monitor setup (eDP-1 laptop + DP-3 external), and (b) **snap LibreOffice** emitting invalid `xdg_surface` geometry (logged on May 10). Each invalid op corrupts the stack a bit; corruption accumulates until the switcher hits a negative `stack_position`.

**Fixes Applied:**
1. Documented this as a distinct hang family from the 2026-04-04 generic "gnome-shell freeze" — now we have a specific upstream-bug signature.

**Recommended Fix (in order of risk/effort, do steps 1–3):**

1. **Disable Tiling Assistant** (most targeted fix — direct match to GitHub issue #329):
   ```bash
   gnome-extensions disable tiling-assistant@ubuntu.com
   ```
   GNOME 46 ships builtin tiling (Super+Left/Right, Super+Up to maximize) that covers most of the same use cases. Re-enable only if disabling doesn't help.

2. **Replace snap LibreOffice with the deb** (eliminates the invalid `xdg_surface` warnings):
   ```bash
   sudo snap remove libreoffice
   sudo apt install libreoffice
   ```

3. **Apply pending gnome-shell update** (small patch from 46.0-...13 → 46.0-...14):
   ```bash
   sudo apt install --only-upgrade gnome-shell
   ```

4. **If steps 1–3 don't help over 2+ weeks**, fall back to scheduled weekly reboots — the bug has no upstream fix for mutter 46.x and Noble won't backport mutter 48.

**Leading-indicator signal for future hangs:** Watch the daily count of the assertion. >5/day → degrading; >8/day → consider preemptive reboot:
```bash
journalctl --since "today" | grep -c "meta_window_set_stack_position_no_sync"
```

### 2026-06-23: Short Post-Boot Freeze (Inconclusive — Analysis Completed Retroactively)

**Status:** Analysis was run on Jun 23 (`reports/hang_report_20260623_*.json`, generated 3× seconds apart) but never written up. Documented here for completeness.

**Symptom:** System froze ~4 minutes after boot. Unresponsive gap 0:11:21, then hard reset.

**Timeline:**
- Jun 23 17:37:52 - Boot (kernel 6.17.0-35, all three i915 params active)
- Jun 23 17:41:51 - Last log (only 3:59 uptime)
- Jun 23 17:53:12 - Reboot after hard reset

**Root Cause:** Inconclusive. The freeze logged no clear error. Notable context: a `gnome-shell` crash dump (`/var/crash/_usr_bin_gnome-shell.1000.crash`) and an `inkscape` crash dump exist from earlier that day (15:10 and 18:17). Likely another userspace compositor instability, but too little log data (4-min boot) to confirm. Not reproduced; superseded by the well-evidenced Jun 27 incident below.

### 2026-06-27: gnome-shell Compositor Freeze Under VMware Windows-VM Load

**Symptom:** System completely unresponsive — no keyboard, no mouse, **no capslock blinking** (rules out kernel panic). A Windows VM (VMware Workstation) was running with a software install in progress. Required hard reset.

**Timeline (boot Jun 24 21:34 → reset Jun 28 ~11:25):**
- Jun 24 21:34:58 - Boot (kernel 6.17.0-35, all three i915 params active, VMware modules loaded)
- Jun 27 12:51:03 - VMware Workstation launched; Windows VM started (`vmx-vcpu-*`)
- Jun 27 19:33:46 - Last gnome-shell own log (ibus `Set global engine failed` DBus errors)
- Jun 27 19:44:48–52 - **Burst of 5 split-lock traps from the VM vCPUs** (`x86/split lock detection: #AC: vmx-vcpu-1..5`). Split locks take a global bus lock that stalls every host core.
- Jun 27 19:45:16 - gnome-shell requests fingerprint auth (user at machine)
- Jun 27 19:45:39 - **`gsd-media-keys: Couldn't lock screen: Timeout was reached`** ← first symptom; compositor already unresponsive. **Freeze onset.**
- Jun 27 20:11:13 → Jun 28 11:20:30 - `systemd-logind: Delay lock is active (PID 3062/gnome-shell) but inhibitor timeout is reached`, repeating every ~26 min, **41 times**. gnome-shell frozen holding the suspend delay-inhibitor.
- Kernel, NetworkManager, cron logged continuously until the 11:25 reset.

**Root Cause:** gnome-shell/mutter Wayland compositor hang (same family as 2026-04-04 and 2026-05-17), **not** a kernel panic — confirmed: no oops/hung-task/soft-lockup/rcu-stall anywhere in the boot, pstore empty, and gnome-shell produced **no crash dump** (it deadlocked/hung, it did not segfault). This is **not** the May 17 mutter-stack-assertion bug — those assertions stopped Jun 26 17:54, ~26h before the freeze. **Probable trigger:** the VMware Windows-VM split-lock trap burst ~50s before the first freeze symptom; the host-wide bus-lock stalls under heavy VM load tipped the already-fragile compositor into a hang. Causation not provable (no trace captured), but the established compositor-freeze family + VM-load spike align tightly in time.

**Why recovery failed:** logind tried idle-suspend 41 times but **every attempt was skipped** because `check-exports.sh` had been extended (undocumented) to also block suspend on a running `claude` process: `Blocking suspend: claude process running`. Even had suspend fired, the frozen compositor was holding the delay-lock and would likely have hung the suspend too.

**Fixes Applied:**
1. Documented this as a VM-load-triggered variant of the compositor-freeze family.

**Fixes applied 2026-06-28:**
1. **Disabled split-lock detection** — added `split_lock_detect=off` to `GRUB_CMDLINE_LINUX_DEFAULT`, ran `update-grub`, rebooted. Confirmed active in `/proc/cmdline`. Removes host-wide stalls when running VMs/Windows guests (most targeted fix for this trigger).
2. **Removed the `claude` block from `check-exports.sh`** — idle-suspend is no longer defeated during Claude Code sessions. Only the `melt-7`/`ffmpeg` video-export block remains.

**Still recommended:**
3. **Periodic reboots** still apply — uptime was ~3.4 days (Jun 24→27) at freeze.

### 2026-07-01: Mutter Window-Stack Corruption Compositor Freeze (Recurrence — After Screen Lock)

**Symptom:** Locked the screen, returned ~10 min later to a completely unresponsive system — no keyboard, no mouse, **no capslock blinking** (rules out kernel panic). Required hard reset. Same family as 2026-05-17.

**Timeline (boot Jun 28 13:50 → reset Jul 01 ~09:03):**
- Jun 28 13:50:31 - Boot (kernel 6.17.0-35, all three i915 params + `split_lock_detect=off` active). VMware Workstation running a VM for the whole boot.
- Jun 29 - **122 `meta_window_set_stack_position_no_sync` assertions in one day** (rapid-fire burst 22:45–22:50). Way past the >8/day preemptive-reboot threshold — but no reboot happened.
- Jun 30 - 1 assertion; Jul 01 07:57:07 - 1 assertion (~1h before freeze). **126 total this boot.**
- Jul 01 07:41 - Suspend/resume cycle (unrelated SOF audio `ipc timed out` DSP glitch — red herring).
- Jul 01 08:58:20 - gnome-shell (pid 3064) last message ever (a benign pre-existing cursor-update failure).
- Jul 01 ~09:00 - User locked the screen. Lock/screensaver path walks the corrupted window stack → compositor jammed.
- Jul 01 08:58:54–09:01:20 - Kernel / systemd / cron / chrome keep logging (compositor dead, kernel alive). Last log 09:01:20 (benign Chrome GCM error).
- Jul 01 ~09:03 - Hard reset.

**Root Cause:** Mutter window-stack corruption (LP #2064709), identical signature to 2026-05-17. Over **2d 19h uptime**, 126 `meta_window_set_stack_position_no_sync` assertions accumulated (122 in a single Jun 29 burst). Locking the screen walks the same window-stack structure the alt-tab switcher walks; on the corrupted stack (negative `stack_position`) the compositor jammed. NOT a kernel panic (no oops/BUG/soft-lockup/rcu-stall, NMI watchdog quiet, pstore clean), NOT the Jun 27 VM split-lock trigger (`split_lock_detect=off` confirmed active, zero split-lock traps), NOT i915 GPU hang, NOT GDM auth.

**Key finding — May 17 mitigations held but were insufficient:**
- **Tiling Assistant: confirmed disabled** (`gsettings ... disabled-extensions = ['tiling-assistant@ubuntu.com']`, enabled list empty).
- **Snap LibreOffice: gone** (0 `Invalid window geometry for xdg_surface` warnings this boot).
- The bug still fired 126×, so there is a **remaining trigger on this machine independent of those two.** Probable culprit: **VMware Workstation window operations** across the dual-monitor setup — a VM ran the entire boot and `vmware-tray` logged window-management assertions (`gdk_window_thaw_toplevel_updates`). The mutter stack bug has multiple documented triggers; with Tiling Assistant and snap LibreOffice removed, VMware's window manipulation is the leading remaining one.

**Fixes Applied:**
1. Documented this recurrence and the "mitigations held, VMware is the probable remaining trigger" finding.

**Recommended (no upstream fix for mutter 46.x on Noble):**
1. **Reboot before long VMware sessions** and/or **weekly** — resets the accumulating corruption. Uptime was 2d19h at freeze.
2. **Watch the daily counter** and preempt when it climbs (Jun 29 hit 122):
   ```bash
   journalctl --since today | grep -c meta_window_set_stack_position_no_sync
   ```
   >8/day → reboot before locking/leaving idle.

### 2026-07-08: Mutter Window-Stack Corruption Compositor Freeze (Recurrence — Caught Live, Slow-Accumulation Variant)

**Symptom:** Laptop eDP-1 panel froze during active use; the external DP-3 monitor kept working normally. Unlike prior incidents, this was **caught live** — the machine was not hard-reset before analysis.

**Timeline (boot Jul 02 22:58 → freeze Jul 08 21:13, uptime 5d 22h):**
- Jul 02 22:58 - Boot (kernel 6.17.0-35, all three i915 params + `split_lock_detect=off` active).
- Jul 02–08 - `meta_window_set_stack_position_no_sync` assertions accumulate **gradually**: 2 (Jul02), 2 (Jul04), 2 (Jul05), 3 (Jul06), 1 (Jul07), 2 (Jul08). **12 total this boot, max 3/day.**
- Jul 08 21:13:25 - 3× `Window manager warning: Ping serial ... was reused for window` (gnome-shell window-ping watchdog confused — compositor state degrading).
- Jul 08 21:13:39 - Terminal launched from gnome-shell.
- Jul 08 21:13:40 - `meta_window_set_stack_position_no_sync` assertion fires → **eDP-1 panel jams** (walking the corrupted stack). External DP-3 unaffected.
- Jul 08 21:14+ - gnome-shell (pid 3082) **still alive and logging**; compositor continues servicing DP-3.

**Root Cause:** Mutter window-stack corruption (LP #2064709), identical signature to 2026-05-17 and 2026-07-01. NOT a kernel panic (no oops/BUG/soft-lockup/lockup, kernel healthy), NOT i915 (zero i915/DRM errors this boot), NOT the Jun 27 VM split-lock trigger (`split_lock_detect=off` active; **no VMware VM running** — only idle `vmware-usbarbitrator`/`authd` background services), NOT GDM auth.

**Key finding — slow-accumulation variant evades the >8/day counter:**
- Unlike Jul 01 (126 assertions, 122 in a single burst), this boot accumulated only 12 over ~6 days at max 3/day. **The daily counter never crossed the >8/day preemptive-reboot alarm, so the leading indicator gave no warning.** Corruption can build up slowly on long uptime as well as in bursts.
- Revised guidance: the daily counter is necessary but **not sufficient** on its own. Uptime itself is the more reliable signal — 5d22h here, 2d19h on Jul 01. Reboot weekly regardless of the counter.

**Why this was recoverable (unlike prior incidents):** The compositor had not fully deadlocked — gnome-shell was still alive on the external monitor. This allowed a **clean `systemctl reboot`** instead of a hard reset (kernel/systemd fully healthy). Do NOT restart gnome-shell/gdm on Wayland (kills the session — 2026-03-12 lesson).

**Fixes Applied:**
1. Documented this recurrence and the slow-accumulation-evades-counter finding.

**Recommended (no upstream fix for mutter 46.x on Noble):**
1. **Reboot weekly on uptime alone** — do not rely solely on the >8/day counter; slow accumulation (max 3/day here) still froze the compositor at 5d22h uptime.
2. Keep watching the daily counter as a secondary burst-detector (Jun 29 hit 122 in one day).

### 2026-09-09: Mutter Window-Stack Corruption Compositor Freeze (Recurrence - Window Management Dead, Clean Reboot)

**Symptom:** During active use the compositor stopped handling window management - could not close windows or move them around the screen. Recovered with a clean reboot (no hard reset needed).

**Timeline (boot Sep 07 15:28 → freeze Sep 09 15:39, uptime 2d 0h 11m):**
- Sep 07 15:28:49 - Boot on **kernel 7.0.0-31-generic** (HWE jump from 6.17.0-35). All three i915 params + `split_lock_detect=off` confirmed active in `/proc/cmdline`.
- Sep 07 15:29:20 - First `meta_window_set_stack_position_no_sync` assertion, **31 seconds after boot**.
- Sep 07–09 - Assertions accumulate: 4 (Sep 07), 6 (Sep 08), 3 (Sep 09). **13 total, max 6/day** - again under the >8/day alarm.
- 6 suspend/resume cycles over the boot. Assertion at Sep 08 17:10:02 fired **16 s after** the 17:09:46 resume - same resume-triggered re-stacking pattern noted on 2026-07-08.
- Sep 09 14:58:32 - Chrome launched from gnome-shell → 14:59:14 assertion → 14:59:45 `Can't update stage views actor ... [MetaSurfaceActorWayland] ... needs an allocation`.
- Sep 09 15:02:20 - Assertion, then 15:02:25 the **alt-tab switcher fails to lay out**: `Can't update stage views actor unnamed [Gjs_ui_altTab_WindowSwitcherPopup]` / `[Gjs_ui_altTab_WindowSwitcher]` / `[StLabel]` / `[ClutterText]` - the task switcher walking the corrupted stack, same structure as the 2026-05-17 incident.
- Sep 09 15:39:27 - Final assertion. **Window management dead from here** (user could not close or move windows).
- Sep 09 15:40:03 - User reboots. gnome-shell (pid 6336) logs `Shutting down GNOME Shell`, then `Connection to xwayland lost`, then `GNOME Shell crashed with signal 11` at 15:40:04 - a segfault **on the shutdown path**, after the freeze, not its cause. No crash dump written (`/var/crash` holds only a Sep 03 Chrome dump).
- Sep 09 15:40:07 - Clean `systemd-reboot` completed normally.

**Root Cause:** Mutter window-stack corruption (LP #2064709) - fourth recurrence, identical signature to 2026-05-17, 2026-07-01 and 2026-07-08. NOT a kernel panic (zero oops/BUG/soft-lockup/hung-task/rcu-stall in the boot; clean shutdown proves the kernel was healthy), NOT i915 (6 `Cursor update failed: drmModeAtomicCommit` events, the known benign pre-existing issue - all on Sep 07-08, last one 22:27:57 on Sep 08, ~17 h before the freeze; no GPU hang, reset or atomic-update-failure errors), NOT the Jun 27 VM split-lock trigger (**no VMware VM ran this boot**; 1 unrelated split-lock line, `split_lock_detect=off` active), NOT GDM auth.

**New findings this incident:**
1. **Kernel 7.0.0-31 does not fix it.** The bug is in mutter userspace, unaffected by the 6.17 → 7.0 kernel jump. gnome-shell is still `46.0-0ubuntu6~24.04.14`.
2. **Fires 31 seconds after boot.** The stack code is being hit essentially immediately on this dual-monitor setup (eDP-1 + DP-3, both confirmed connected), not only after long uptime. Corruption starts at login-time window placement.
3. **Froze at only 2d uptime with 13 assertions.** Shorter than Jul 08 (5d22h / 12) and Jul 01 (2d19h / 126). Neither total count nor uptime alone predicts the freeze reliably; the pattern is simply "it will happen within a few days."
4. **The 60min idle timeout did not eliminate suspend churn** - 6 suspend/resume cycles still occurred in 2 days, and one assertion landed 16 s after a resume.
6. **`post_hang_analysis.py` cannot see this bug.** The Sep 09 run returned *"Unable to determine exact root cause"* (severity MEDIUM) because the script has **no check for `meta_window_set_stack_position_no_sync`** - the signature that explains four incidents now. It also reports a misleading `Unresponsive gap: 0:00:18`, since a clean reboot means journald logged right up to shutdown. Its other data corroborated this analysis: no kernel panic, no OOM, GDM failures correctly flagged as not-near-hang, 265 network route changes but only 1 in the 30 min before the freeze (not a factor here, unlike 2026-03-09).
5. **Best recovery yet:** window management was dead but the session still accepted the reboot command, so a clean `systemctl reboot` worked. Keep preferring that over a hard reset. Do NOT restart gnome-shell/gdm on Wayland (2026-03-12 lesson).

**Mitigation status (all still in place, all still insufficient):** Tiling Assistant disabled (`disabled-extensions = ['tiling-assistant@ubuntu.com']`, enabled list empty), snap LibreOffice gone, `split_lock_detect=off` active, idle timeout at 60min.

**Fixes Applied:**
1. Documented this recurrence and the "kernel 7.0 doesn't fix it / fires 31s after boot" findings.

**Recommended (no upstream fix for mutter 46.x on Noble):**
1. **Reboot every 2–3 days**, tightened from weekly - this boot froze at 2d 0h. Uptime remains the most actionable signal even though it is imprecise.
2. The >8/day counter has now missed **three consecutive** freezes (Jul 08: max 3/day, Sep 09: max 6/day). Treat it as a burst detector only, not a warning system.
3. **Worth evaluating:** upgrading past mutter 46.x is the only real fix path. Noble will not backport it, so the options are a newer Ubuntu release or a PPA/backport of mutter 47+. Everything else is scheduling reboots around a bug that has now fired four times.

### 2026-10-25: Whole-System Hard Freeze After 8h Idle Without Suspend (X11 Session)

**Symptom:** User returned to a hung machine. Required hard reset. Capslock state not recorded.

**Timeline (boot Oct 21 11:38 → reset Oct 25 20:31, uptime 4d 9h):**
- Oct 21 11:38:51 - Boot on kernel 7.0.0-38, all three i915 params + `split_lock_detect=off` active. **X11 session.**
- Oct 22-25 - 4 overnight idle suspends, all resumed cleanly. Last resume Oct 25 10:14:34.
- Oct 24 22:13:09 - `i915 *ERROR* Atomic update failure on pipe A` (2nd this boot; first Oct 21 16:08 on pipe B).
- Oct 25 10:47-11:52 - Bluetooth headset (MINOR III) connected in hands-free/SCO mode, disconnected 11:52:59.
- Oct 25 11:52:51 - gnome-shell's last log line. Nothing from gnome-shell/Xorg after this.
- Oct 25 11:53 → 20:10 - **8h 17m with no suspend.** No logind `System idle` line, no gsd-power suspend. Only cron/NetworkManager/fwupd logging.
- Oct 25 20:10:02 - Last log entry (sysstat). Cron runs every 5 min; the 20:15:01 run is missing → **whole system frozen between 20:10:02 and 20:15:01.**
- Oct 25 20:31:53 - Reboot after hard reset.

**Root Cause:** Whole-system hard freeze during extended idle - most consistent with the i915 GPU hard hang family (2026-03-09, 2026-03-17): long idle with display active and no suspend, then everything stops including journald and cron, with no log line. NOT a kernel panic (kdump `ready to kdump`, `/var/crash` empty - no dump written), NOT OOM, NOT mutter window-stack (0 `meta_window_set_stack_position_no_sync` this boot; and in that family the kernel kept logging after the compositor died, here it did not), NOT VMware (no VM ran). No direct GPU error near the freeze, so the i915 attribution is by pattern, not proof - any hard lockup without NMI panic would look the same.

**Why no suspend for 8h:** not determined. The `sleep` delay inhibitors do not block `IdleAction`, so something likely held an `idle` inhibitor (video/audio playback, a browser tab, a call app) - not visible after the reset. Also found that `IdleActionIgnoreInhibitors` was never a valid key (see Auto-Suspend correction).

**X11 trial note:** X11 still shows 0 mutter assertions; this freeze is a different family and does not count against the trial.

**Fixes Applied:**
1. Documented; corrected the `IdleActionIgnoreInhibitors` claim in the Auto-Suspend section.
2. 2026-10-26: removed the invalid `IdleActionIgnoreInhibitors=yes` line and the stray `:` on line 1 from `/etc/systemd/logind.conf`.

### 2026-10-27: Whole-System Hard Freeze After 4h Idle Without Suspend (X11, Recurrence of 2026-10-25)

**Symptom:** Found hung in the morning (Oct 28). Required hard reset.

**Timeline (boot Oct 26 19:41 → reset Oct 28 08:32, uptime 5h at freeze):**
- Oct 26 19:41:43 - Boot on kernel 7.0.0-38, all i915 params + `split_lock_detect=off` active, kdump `ready`. X11 session. First boot with the cleaned-up `logind.conf`.
- Oct 26 20:08-20:34 - Last signs of user activity (terminal launch, Chrome, X11 window actor warnings).
- Oct 26 20:16:21 - `i915 *ERROR* Atomic update failure on pipe B` (only one this boot).
- Oct 26 20:51:02 - **Bluetooth headset MINOR III connects**, then 20:51:07 the audio transport fails: `a2dp_resume() SEP in bad state for resume`, `Acquire ... returned error: org.bluez.Error.NotAuthorized`, `bluez_output... running -> error`, `gsd-media-keys: Unable to get default sink`.
- Oct 26 20:51 → Oct 27 00:45 - **~4h idle, no suspend.** No logind `System idle` line, no gnome-shell output. Only cron/NetworkManager/fwupd.
- Oct 27 00:45:01 - Last log entry (sysstat cron). The 00:50 cron run is missing → **whole system frozen between 00:45:01 and 00:50:01.**
- Oct 28 08:32:03 - Reboot after hard reset (gap 31h 47m).

**Root Cause:** Same as 2026-10-25 - whole-system hard freeze after hours of idle with the display never suspended, i915 hard-hang family by pattern. Kernel-side evidence is again empty: no oops/BUG/lockup/hung-task/rcu-stall, `/var/crash` has no dump. 0 mutter assertions (X11). No VM.

**New finding - the Bluetooth headset precedes both idle freezes, and suspend stops working after it:**

| Boot | MINOR III headset | Idle suspends after it | Outcome |
|---|---|---|---|
| Oct 21-25 (-4) | Connected Oct 25 10:47, HFP disconnect error 11:52 | none (suspends on Oct 23 and 25 00:36 were *before* it) | hard freeze 8h later |
| Oct 25-26 (-3) | not connected | logind suspended normally | clean shutdown |
| Oct 26 (-2) | not connected | - (short boot) | clean shutdown |
| Oct 26-27 (-1) | Connected 20:51, A2DP transport error | none | hard freeze ~4h later |

Logind's `IdleAction` works on X11 (boot -4 logged `System idle. Will suspend now.` twice). After the headset event it never fires again. Probable mechanism (not yet proven): the broken BT audio sink leaves an audio stream "playing", the playing app (likely Chrome) holds a gnome-session `idle` inhibitor, so GNOME never marks the session idle, the screen never blanks, logind never sees `IdleHint=yes`, and the GPU keeps rendering for hours - the exact precondition of the 2026-03-09 / 2026-03-17 i915 idle hangs. n=2, so this is a correlation to test, not a proven cause.

**Why kdump never captures these freezes:** kdump is armed, but `kernel.hardlockup_panic=0` and `softlockup_panic=0` (defaults). The NMI watchdog detects a hard lockup but only *logs* it, and a frozen system cannot write that log. Lockups therefore never panic, kdump never fires, and every idle freeze so far left zero evidence. `kernel.sysrq=176` also blocks Alt+SysRq+C (forced crash dump).

**`post_hang_analysis.py` issues seen this run:** still recommends the invalid `IdleActionIgnoreInhibitors=yes`; its "Last user activity" picked a CRON line; it lists only logind `sleep`-delay inhibitors (which do not block `IdleAction`) and cannot see gnome-session idle inhibitors.

**Test 1 (2026-10-28 10:06-10:27) - did not reproduce:** headset connected (10:06, again 10:12), machine left alone. No gnome-session inhibitors (`GetInhibitors` → `(@ao [],)`). The session *did* go idle and the screen locked: `IdleSinceHint` changed at 10:26:43 (idle → active when the user came back) and the keyring was unlocked at 10:26:50. Caveats: only ~14 min idle (not the 60 min `IdleActionSec`), and only the HFP `Transport endpoint is not connected` error appeared - not the A2DP `SEP in bad state` / `NotAuthorized` transport failure seen on Oct 26. Note `IdleHint` read right after typing is always `no`; `IdleSinceHint` is the useful field.

**Fixes Applied:**
1. Documented; report saved as `reports/hang_report_20261028_094106.json`.
2. 2026-10-28: lockups now panic so kdump can capture the next freeze - see "Lockup Panic / kdump Capture" under System Workarounds Applied.

### 2026-10-28: Whole-System Hard Freeze During Active Use - kdump Armed, Still No Dump (X11)

**Symptom:** Machine hung. User pressed Alt+SysRq+C, then hard reset.

**Timeline (boot Oct 28 08:32 → reset ~12:18, uptime ~3h 25m):**
- Oct 28 08:32:03 - Boot on kernel 7.0.0-38, all i915 params + `split_lock_detect=off`, kdump `ready`. X11 session.
- Oct 28 10:06 / 10:12 - Headset MINOR III connected briefly (idle test 1).
- Oct 28 10:29:56 - `sysctl --system` applied `hardlockup_panic=1`, `softlockup_panic=1`, `sysrq=1` live.
- Oct 28 11:45-11:50:11 - gnome-shell keymap reloads (`Overwriting existing binding of keysym ...`) - user was at the keyboard.
- Oct 28 11:55:01 - Last log entry (sysstat cron). The 12:00 cron run is missing → **whole system frozen between 11:55:01 and 12:00:01**, ~5 min after last sign of activity.
- Oct 28 12:18:22 - Reboot after hard reset.

**Evidence:** no oops/BUG/lockup/hung-task/rcu-stall, no i915 errors this boot, 0 mutter assertions, no suspend, no headset after 10:12, no VM. `/var/crash` has no dump (only `kdump_lock` and `kexec_cmd`). Watchdogs were on (`nmi_watchdog=1`, `watchdog_thresh=10`).

**What this rules in/out:** this is **not** the "idle hours without suspend" pattern of Oct 25/27 - it froze within minutes of active use, after 3.5h uptime. With lockup panic, NMI watchdog, kdump and SysRq+C all armed, no dump was written. So either:
1. The hang is below the kernel's reach - all CPUs stopped including NMI delivery (platform/fabric/firmware-level hang, e.g. GPU or memory controller wedging the SoC). The NMI watchdog and SysRq cannot act on that.
2. kdump fired but the capture kernel hung or was cut off by the hard reset before writing.

Not yet distinguished. Open questions: how long the user waited after SysRq+C; whether `echo c > /proc/sysrq-trigger` produces a dump on this machine (kdump never end-to-end tested here); whether Alt+SysRq reaches the kernel from this keyboard (test with Alt+SysRq+H, then `sudo dmesg | tail`).

**SysRq test (2026-10-28, after the reboot):** works from the **laptop's built-in keyboard** - Alt+SysRq+H logged `sysrq: HELP : ...`. Hold Alt, hold PrtSc, tap the letter, then release. The GNOME screenshot that also fires is harmless. Earlier attempts failed to log anything, so use the built-in keyboard during a freeze.

**kdump end-to-end test (2026-10-28 ~13:35) - FAILED:** forced a crash after the SysRq+H test. The machine hung instead of rebooting through the capture kernel; hard reset. `/var/crash` still holds only `kdump_lock` and `kexec_cmd` - kdump-tools never got far enough to create a dump directory. **So kdump does not work on this machine as configured, and the Oct 28 11:55 freeze tells us nothing about cause 1 vs 2 above.** Before the test, `kdump-config show` said `ready to kdump` and `kexec_crash_loaded=1`, so the capture kernel was loaded; it failed after the jump.

Suspects (not yet distinguished):
1. **The capture kernel inherits the full cmdline** (`quiet splash vt.handoff=7` + i915 params) and loads **i915** on Arrow Lake-P without a clean GPU reset - a known capture-kernel hang. `quiet splash` also hides any output, so the screen looks frozen either way.
2. **`crashkernel` reservation is tight:** 512M reserved (`4G-32G:512M`), `kdump-config` suggests 487M for kernel 7.0.
3. ~~The hard reset came before the dump finished~~ - **ruled out:** waited a couple of hours.

**Screen showed the frozen desktop the whole time.** The capture kernel never drew anything, so it hung before any display output: early in boot, or while i915 was taking over the display before the first modeset. With `quiet splash` there is no output either way.

**[APPLIED 2026-10-28, pending reboot] kdump capture-kernel fix** - addresses suspects 1 and 2 together, since each test costs a hard reset:

1. `/etc/default/kdump-tools` - capture kernel gets a minimal cmdline (no `quiet splash vt.handoff`, no i915 params) and never loads the GPU driver:
   ```
   KDUMP_CMDLINE="root=UUID=e0d2260a-8b7f-4140-bd09-1515a5d6d711 ro"
   KDUMP_CMDLINE_APPEND="reset_devices systemd.unit=kdump-tools-dump.service nr_cpus=1 irqpoll usbcore.nousb nomodeset module_blacklist=i915,xe panic=10"
   ```
   `panic=10` **is** in the file (an earlier note here said it was not added - wrong): a capture-kernel panic reboots after 10 s instead of hanging.
2. `/etc/default/grub.d/kdump-tools.cfg` - reservation raised `4G-32G:512M` → `4G-32G:1024M`, then `sudo update-grub`.

As of 21:03 boot the old values were still live (`/proc/cmdline` 512M, `kexec_crash_size` 536870912, loaded kexec cmdline still has `quiet splash`). **After reboot, verify:** `cat /sys/kernel/kexec_crash_size` → `1073741824`, and `kdump-config show` lists `nomodeset module_blacklist=i915,xe` in the kexec command.

**Verified after reboot (2026-10-28):** `/proc/cmdline` has `4G-32G:1024M`; `kdump-config show` → `ready to kdump`, kexec command line is the minimal one above (no `quiet splash`, no i915 params, with `nomodeset module_blacklist=i915,xe panic=10`). `kexec_crash_size` reads `1342177280` (1280M, not the expected 1073741824). `/proc/iomem` shows **two** `Crash kernel` regions, so this is most likely the 1024M high reservation plus an automatic 256M low region on x86 - not a problem. Confirm with `sudo dmesg | grep -i crashkernel`.

**kdump end-to-end test #2 (2026-10-28 21:16) - SUCCESS.** Forced crash, the capture kernel wrote the dump and the machine rebooted on its own (new boot 21:18:52, ~2-3 min total). `/var/crash/202610282116/` holds `dmesg.202610282116` (114 kB, root-only) and `dump.202610282116` (2.8 GB); apport also wrote `/var/crash/linux-image-7.0.0-38-generic-202610282116.crash`. **kdump now works on this machine** - the next freeze that reaches a panic (lockup watchdog or Alt+SysRq+C) will leave a trace. If a freeze still leaves no dump, that points to suspect 1 of the Oct 28 11:55 freeze: a platform-level hang below the kernel's reach.

**Dump contents checked:** `dmesg.202610282116` ends with `sysrq: Trigger a crash` → `Kernel panic - not syncing: sysrq triggered crash` (CPU 10, `Comm: tee`, `Kdump: loaded`), call trace `write_sysrq_trigger` → `sysrq_handle_crash` → `panic`. The full boot log up to the panic is there, so a real panic will arrive with its context. The `Tainted: [U]=USER` flag is expected: i915 marks `enable_psr`, `enable_dsb` and `enable_dc` as dangerous options (`Setting dangerous option ... - tainting kernel` at boot). Upstream bug reports from this machine will carry that taint.

**Disk use:** each dump is ~2.8 GB. Delete test dumps once read: `sudo rm -r /var/crash/202610282116 /var/crash/linux-image-*-202610282116.crash`.

**Revert:** delete the two `KDUMP_CMDLINE*` lines, set `512M` back in `kdump-tools.cfg`, `sudo update-grub`, reboot.

### 2026-10-29: Whole-System Hard Freeze After ~12h Idle Without Suspend - First Freeze With Working kdump, No Dump (X11, No Headset)

**Symptom:** Found hung on Oct 31. User pressed Alt+SysRq but not the `C` key, then hard reset.

**Timeline (boot Oct 28 21:18 → reset Oct 31 13:02, uptime 1d 1h at freeze):**
- Oct 28 21:18:55 - Boot on kernel 7.0.0-38 (the kdump test #2 reboot). All i915 params + `split_lock_detect=off`, crashkernel 1024M, kdump `loaded kdump kernel`, `hardlockup_panic=1` / `softlockup_panic=1` / `sysrq=1` / `nmi_watchdog=1`. X11 session.
- Oct 28 22:33:13 - logind `System idle. Will suspend now.` → s2idle. Resumed Oct 29 07:47:29. **Only suspend this boot.**
- Oct 29 08:33 - Unlocked. 08:38:07 and 09:02:05 - `i915 *ERROR* Atomic update failure` on pipe B, then pipe A.
- Oct 29 10:23:33 - gnome-shell's last log line (keymap reload). User-session log volume drops from ~350/h to near zero after 10:36 - last sign of user activity.
- Oct 29 10:36 → 22:35 - **~12h idle, no suspend.** No logind `System idle` line. Only cron, NetworkManager, tracker, Chrome background (GCM) logging.
- Oct 29 22:35:41 - Last log entry (NetworkManager dispatcher). Cron ran at 22:35:01; the 22:40 run is missing → **whole system frozen between 22:35:41 and 22:40:01.**
- Oct 31 13:02:15 - Reboot after hard reset (gap 1d 14h 26m).

**Evidence:** no oops/BUG/lockup/hung-task/rcu-stall, no sysrq lines, 0 mutter assertions, no VM, **no Bluetooth headset connected this boot** (bluetoothd logged only boot-time endpoint registration and the 07:47 resume). `/var/crash` has only `kdump_lock` and `kexec_cmd`.

**What this changes:**
1. **The Bluetooth-headset theory is weakened.** This is the third idle-without-suspend freeze (Oct 25, Oct 27, Oct 29) and the first with no headset. Something still keeps the session from going idle (logind suspended fine the night before, after ~1h idle), but it is not only the headset.
2. **This is the first freeze with kdump proven working and lockup panics armed, and it still left no dump.** A soft or hard lockup the kernel could detect would have panicked into kdump. So the hang was either below the kernel's reach (all CPUs/NMI delivery stopped - platform/SoC-level, e.g. GPU or memory fabric wedging) or a stall the watchdogs do not class as a lockup. This supports suspect 1 of the Oct 28 11:55 freeze. Alt+SysRq+C was not pressed, so whether the kernel still handled the keyboard is unknown.
3. **Pattern across the three idle freezes:** each followed hours of idle with the display never suspended, and i915 atomic update failures appeared earlier in each boot. Still correlation, by pattern - no GPU error near the freeze.

**`post_hang_analysis.py` issues seen this run:** "Last user activity" again picked a CRON line (21:00:01); still recommends `IdleActionIgnoreInhibitors=yes`; flags 192 network route changes (wired dock + Wi-Fi swapping default route) as a factor without checking timing.

**Fixes Applied:**
1. Documented; report saved as `reports/hang_report_20261031_130500.json`.

### 2026-10-31 18:10: Kernel Oops Captured by kdump - Corrupted Kernel Code Bytes (Read 2026-11-03)

Found while analyzing the Nov 2 freeze. Boot -4 (Oct 31 13:02 → 18:10:29, kernel 7.0.0-38, uptime 18513 s = 5h 8m) ended in a crash that kdump captured: `/var/crash/202610311811/` (`dmesg.202610311811` 120 kB, `dump.202610311811` 790 MB). makedumpfile logged `The kernel version is not supported` but saved both files.

**It was a real crash, not SysRq:**
```
Oops: invalid opcode: 0000 [#1] SMP NOPTI
CPU: 2 UID: 0 PID: 0 Comm: swapper/2 Kdump: loaded Tainted: G U 7.0.0-38-generic
RIP: 0010:__resched_curr+0x0/0x210
Code: ... 90 90 90 90 90 90 90 90 90 98 90 90 90 90 90 90 90 <40> 1f 44 00 00 55 89 f1 48 89 e5 41 56 41 55 41 55 53 48 83 ec 08
```
CPU 2 was idle (`swapper/2`, in `cpuidle_enter_state`). An APIC timer interrupt fired, `hrtimer_wakeup` → `try_to_wake_up` → `wakeup_preempt_idle` → `resched_curr` called `__resched_curr`, and the CPU hit an invalid instruction at the **first byte** of that function.

**The kernel's own code bytes are wrong.** An x86-64 kernel function starts with 16 bytes of `90` padding, then the 5-byte ftrace NOP `0f 1f 44 00 00`, then the prologue. Three bytes differ from that:

| Position | Expected | Seen | Note |
|---|---|---|---|
| padding byte 10 | `90` | `98` | one bit flipped (0x08) |
| function entry | `0f 1f 44 00 00` | `40 1f 44 00 00` | `40` is not a valid opcode here → the oops |
| 3rd push | `41 54` (push r12) | `41 55` (push r13 again) | one bit flipped (0x01); pushing r13 twice is not something a compiler emits |

Inferred from the standard x86-64 function layout, not yet checked against the 7.0.0-38 image (root-only: `/boot/vmlinuz-7.0.0-38-generic`). The `Code:` line is read from memory when the oops is printed, so the corruption was in memory (or cache), not a one-off decode glitch. Kernel text is mapped read-only, so a stray CPU write would have faulted first.

**What this points to:** hardware-level corruption - RAM, the memory controller, or the CPU/cache. Other candidates are a device writing over kernel memory by DMA (IOMMU is on: `dmar0`, `dmar1` present, which makes this less likely) or a firmware/SMM bug. A software bug in the kernel does not normally change the bytes of the kernel's own read-only code.

**Why this matters for the freezes:** the same kind of fault that, here, happened to hit an instruction and produce a clean oops would, in most other places, corrupt data or wedge the platform silently. That fits the run of whole-system freezes that leave no lockup, no panic and no dump (Oct 25, 27, 28, 29, Nov 2). It is one crash, so it is a strong lead, not proof.

**Other evidence checked (2026-11-03):** EDAC `mc0` `ce_count=0`, `ue_count=0` (laptop RAM is almost certainly non-ECC, so EDAC would not see bit flips anyway). No `mce:` / `Machine check` / `Hardware Error` lines in the kernel log since Oct 1. Earlier in that boot: repeated `workqueue: acpi_ec_event_processor hogged CPU for >10000us` (EC event handling slow, not itself a fault).

The capture kernel's own log showed warnings in `thunderbolt` (`ring_interrupt_active`), `iwlmvm` and `snd_sof_pci_intel_mtl` - expected noise from `reset_devices`/`irqpoll` in a crash kernel, not the original panic.

**Next steps:**
1. **Memory test.** `memtest86+` 7.00 is installed. Reboot, pick "Memory test (memtest86+x64.efi)" in GRUB (hold Shift or press Esc at boot if the menu is hidden), and let it run at least one full pass, ideally overnight. Any error = bad RAM.
2. **The BIOS 1.59 decision is reopened.** Its "revisit if" condition was a hardware-level problem; this is one. 1.58 and 1.59 both ship CPU microcode updates, and the BIOS is the only microcode path for this CPU.
3. Optional: confirm the expected bytes from the 7.0.0-38 image, or compare kernel text in `dump.202610311811` against `vmlinux` with the `crash` tool.

### 2026-11-02: Whole-System Hard Freeze After ~1h20m Idle Without Suspend - SysRq+C Pressed, No Dump (X11)

**Symptom:** Found hung. User pressed Alt+Fn+PrtSc+C, waited 3 minutes, then hard reset.

**Timeline (boot Oct 31 22:48 → reset Nov 3 09:54, uptime ~2d 0h 45m at freeze):**
- Oct 31 22:48:30 - Boot on **kernel 7.0.0-42** (new). All i915 params + `split_lock_detect=off`, crashkernel 1024M, kdump `loaded kdump kernel`, lockup panics and `sysrq=1` on. X11 session.
- Oct 31 23:53 → Nov 1 10:49, Nov 1 22:33 → Nov 2 07:28 - two overnight suspends, both resumed cleanly.
- Nov 1 17:57 - MINOR III headset appeared briefly (AVRCP input device added/removed). No A2DP transport errors.
- Nov 2 08:31 and 10:22 - `i915 *ERROR* Atomic update failure` on pipe A, then pipe B.
- Nov 2 ~22:00-22:14 - last user activity (MarkText, gnome-shell X11 actor warnings at 22:00:23; user-session log volume drops from ~1200/h at 21:00 to 6 at 22:00).
- Nov 2 22:14 → 23:32 - idle, **no suspend** (no logind suspend line).
- Nov 2 23:32:49 - last log entry (anacron). The 23:35 cron run is missing → **whole system frozen between 23:32:49 and 23:35:01.**
- Nov 3 09:54:28 - reboot after hard reset.

**Evidence:** no oops/BUG/lockup/hung-task/rcu-stall, 0 mutter assertions, no VM. `/var/crash` has no new dump directory (only the Oct 31 one above).

**What this shows:**
1. **Fourth idle-without-suspend freeze** (Oct 25, Oct 27, Oct 29, Nov 2), now on kernel 7.0.0-42 as well. Shortest idle so far: ~1h20m, against the 60min `IdleActionSec`.
2. **SysRq+C during the freeze produced no dump, and kdump is proven to work** (test #2 on Oct 28, plus the Oct 31 capture). 3 min is longer than the ~2-3 min a successful dump took. Caveat: the key combo included **Fn**. The combo verified on Oct 28 was Alt+PrtSc+letter **without Fn**, so it is not certain SysRq reached the kernel. Test Alt+Fn+PrtSc+H vs Alt+PrtSc+H and check `journalctl -k -n 5` for `sysrq: HELP`.
3. If SysRq did reach the kernel, the hang is below the kernel's reach (no CPU servicing keyboard interrupts) - consistent with the platform/SoC-level hang suspected on Oct 28 and Oct 29.

**Fixes Applied:**
1. Documented.

**SysRq+C test (2026-11-03 09:58) - SUCCESS without Fn.** Pressed **Alt+PrtSc+C (no Fn)** on the built-in keyboard. The kernel panicked, the capture kernel booted at 09:59:08 (minimal cmdline, no i915), saved `dmesg.202611030959` at 09:59:10 and `dump.202611030959` (820 MB) at 09:59:50, and the machine rebooted on its own at 10:00:17. Under 2 minutes total. Trace confirms the path: `i8042_interrupt` → `atkbd_receive_byte` → `sysrq_filter` → `sysrq_handle_crash` → `panic`.

**The combo for a freeze is Alt+PrtSc+C, without Fn.** The Nov 2 attempt used Alt+Fn+PrtSc+C, so SysRq probably never reached the kernel that night, and point 3 above is unproven. Next freeze: Alt+PrtSc+C, wait 3 min. A dump = the kernel was alive; no dump = hang below the kernel's reach.

**Disk use:** delete the test dump once read: `sudo rm -r /var/crash/202611030959 /var/crash/linux-image-7.0.0-42-generic-202611030959.crash`.

### 2026-11-13 11:00: Kernel Crash Captured by kdump - Stack Overflow Then Corrupted Page Table, ~32 min After Resume (Read 2026-11-15)

Boot -2 (Nov 11 14:31:44 → Nov 13 ~11:00, kernel 7.0.0-42, X11). kdump wrote `/var/crash/202611131100/` (`dmesg.202611131100` 130 kB, `dump.202611131100` **19 GB** - much larger than earlier dumps). The capture kernel ran as boot -1 (11:00-11:07) and rebooted on its own. whoopsie uploaded the `.crash` report on Nov 15.

**Timeline:**
- Nov 12 19:45:02 - logind idle suspend (s2idle).
- Nov 13 10:27:48 - resume (uptime 158166 s). i915 GuC/HuC reload normally, Wi-Fi reassociates. No errors.
- Nov 13 10:56:27 - last journal line (NetworkManager dispatcher).
- Nov 13 ~11:00:00 - crash at uptime 160096 s, **~32 min after resume**.

**What the dmesg shows (CPU 4, in interrupt context `C4`):**
```
BUG: IRQ stack guard page was hit at ffffce71402e8ff8
BUG: #DF stack guard page was hit at fffffe7d846a8ff8   (x13, repeating)
BUG: unable to handle page fault for address: ffff8bb7c031c204
#PF: error_code(0x0009) - reserved bit violation
BUG: unable to handle page fault for address: 00000000983b3e02   (repeating, not-present)
```
The IRQ stack overflowed, the double-fault handler then overflowed its own stack repeatedly, and a kernel read hit a page-table entry with **reserved bits set** (`0x0009` = present + reserved bit). A reserved-bit fault on a kernel direct-map address means a page-table entry itself holds garbage. No clean call trace or `Kernel panic` line made it into the log before the faults recursed.

**What this points to:** same direction as the Oct 31 oops - memory contents changing underneath the kernel. Oct 31 was flipped bits in read-only kernel code; this one is a corrupted page-table entry plus a runaway stack (a corrupted return address or pointer can cause unbounded recursion). Two kdump captures, both showing corrupted kernel memory rather than a logic bug. Still not proof, but the hardware (RAM / memory controller / CPU) lead is stronger.

**Resume timing:** crashed ~32 min after resume from a 14.7 h s2idle. The 2026-03-22 kernel panic was ~25 min after resume. n=2 for that pattern; Oct 31 18:10 not yet checked against its last resume.

**Fixes Applied:**
1. Documented.

**Next steps (unchanged from Oct 31, more urgent):** memtest86+ overnight (not yet run as of 2026-11-15, planned for that night); if RAM is clean, flash BIOS 1.59 for CPU microcode.

**Dump deleted 2026-11-15** after reading the dmesg (the 19 GB vmcore was not analysed with `crash`).

### 2026-11-15 17:47: Whole-System Hard Freeze ~47 min After Resume - Alt+PrtSc+C (No Fn) Pressed, No Dump (X11)

**Symptom:** User locked the screen and came back a bit over an hour later to an unresponsive machine. Pressed **Alt+PrtSc+C**, waited 2 min, then hard reset.

**Timeline (boot Nov 13 11:07 → reset Nov 15 ~19:22, kernel 7.0.0-42, X11):**
- Nov 13 11:07:47 - Boot (the reboot after the Nov 13 capture kernel).
- Nov 13 12:13:18 - logind `System idle. Will suspend now.` → s2idle.
- Nov 15 16:59:56 - Resume after **52h 47m** suspended. New login (session 11, Xorg) at 17:00:00.
- Nov 15 17:00:04-17:01:02 - unattended-upgrade installed kernel 7.0.0-43 (finished 17:01, not running at the freeze).
- Nov 15 17:20:11 - `i915 0000:00:02.0: Using 41-bit DMA addresses` (only kernel line after resume; no i915 errors).
- Nov 15 17:43-17:45 - last user-session lines (Chrome `GetVSyncParametersIfAvailable() failed`, nautilus, tracker).
- Nov 15 17:47:05 - last journal line (tracker-miner). Cron ran 17:45:01; the 17:50 run is missing → **whole system frozen between 17:47:05 and 17:50:01**, ~47 min after resume.
- Nov 15 19:22:19 - boot after hard reset (now on kernel 7.0.0-43).

**Evidence:** no oops/BUG/lockup/hung-task/rcu-stall/mce/sysrq lines, 0 i915 atomic/cursor errors after resume, 0 mutter assertions, no VM. `/var/crash` holds only `kdump_lock` and `kexec_cmd` - no dump.

**What this shows:**
1. **First freeze with SysRq+C pressed the verified way (no Fn) and kdump proven working - and no dump.** The same combo produced a dump in under 2 min on 2026-11-03. So the kernel was no longer handling keyboard interrupts: the hang is below the kernel's reach (platform/SoC level), as suspected on Oct 28 and Oct 29. Caveat: 2 min wait, against ~1m40s for the Nov 3 test. **Re-confirmed 2026-11-15 after the reboot:** Alt+PrtSc+H (no Fn) on the built-in keyboard printed `sysrq: HELP`, on kernel 7.0.0-43.
2. **Third crash/freeze shortly after resume from s2idle:** Mar 22 (~25 min), Nov 13 (~32 min), Nov 15 (~47 min).
3. Fits the hardware lead from the Oct 31 and Nov 13 dumps (corrupted kernel memory). memtest86+ is still the next step.

**Fixes Applied:**
1. Documented.

**Lenovo Memory Self Repair (2026-11-15) - no errors found.** Run from the menu offered when interrupting the boot sequence (Lenovo firmware tool, not memtest86+). It finished successfully and reported nothing. This is a single firmware-level pass, so it does not clear intermittent faults that show up only after hours or under heat. memtest86+ (GRUB entry "Memory test (memtest86+x64.efi)") overnight has still not been run.

### 2026-12-09: Whole-System Hard Freeze ~1h30m After Resume, First Day on Kernel 7.0.0-44 - Alt+PrtSc+C Pressed, No Dump (X11)

**Symptom:** User came back to an unresponsive machine. Pressed Alt+PrtSc+C, waited 2 min, then hard reset.

**Timeline (boot Dec 9 09:56 → reset ~19:49, kernel 7.0.0-44, X11):**
- Dec 9 09:44-09:55 - unattended upgrades, then a clean reboot from 7.0.0-43 into 7.0.0-44. gnome-shell also went `24.04.17` → `24.04.18`.
- Dec 9 12:05:25 - logind idle suspend (s2idle).
- Dec 9 16:30:44 - resume after 4h 25m.
- Dec 9 17:15:31 - last clear user activity in the log (Chrome).
- Dec 9 18:00:44 - last journal line (firmware-notifier snap, AppArmor denial). The 18:05 cron run is missing → **whole system most likely frozen between 18:00:44 and 18:05**, ~1h30m after resume, ~45 min after the last logged activity (so the 60min idle suspend was not yet due).
- Dec 9 19:49:32 - boot after hard reset.

**Evidence:** no oops/BUG/lockup/hung-task/rcu-stall/mce/sysrq lines, no i915 errors, 0 mutter assertions, no VM. CPU ~99% idle and memory fine in sysstat up to 18:00. kdump logged `loaded kdump kernel` that boot. `/var/crash` has no dump.

**What this shows:**
1. **Second freeze with the SysRq+C combo and no dump** (after Nov 15) - consistent with a hang below the kernel's reach.
2. **The previous boot ran 23 days 11h without a freeze** (Nov 15 22:50 → Dec 9 09:55, kernel 7.0.0-43, per `last -x`), including Dec 2 and Dec 3 awake almost around the clock (sysstat samples all day). So long awake time alone does not trigger the freeze.
3. **No freeze is recorded on 7.0.0-43; freezes are on -38, -42 and -44.** Possible kernel difference, or chance with an intermittent hardware fault. Not proven either way.

**Next test:** boot 7.0.0-43 again (GRUB → Advanced options) and change nothing else.

**Fixes Applied:**
1. Documented.

### 2026-12-10 15:48: Kernel Panic Captured by EFI pstore - One Bit Flip Explains the Crash, Corrupted Crash Path Defeats kdump (X11)

**Symptom:** Found unresponsive on Dec 12 with **capslock blinking** (kernel panic). Alt+PrtSc+C on both keyboards did nothing (the kernel had already panicked). Hard reset.

**Timeline (boot Dec 10 12:08:10 → reset Dec 12 17:49, kernel 7.0.0-44, X11):**
- Dec 10 12:08:10 - Boot. kdump `loaded kdump kernel` with the minimal capture cmdline. No suspend this boot.
- Dec 10 ~15:23 - last user-session activity (gnome-shell keymap reload, Chrome).
- Dec 10 15:45:01 - last journal line (cron).
- Dec 10 15:48:41 - panic at uptime 13251 s, CPU 12, idle (`swapper/12`). EFI pstore records stamped 15:48:57.
- Dec 12 17:49:11 - boot after hard reset. systemd-pstore moved the records to `/var/lib/systemd/pstore/1796910537/` and `.../1796910538/` (root-only). Merged panic log: `reports/pstore_panic_20261210_1548.txt`.

**First time a freeze left a trace in pstore.** `/var/crash` has no dump.

**What the panic log shows:**
```
BUG: unable to handle page fault for address: ffff8a4f98bdb00f
traps: PANIC: double fault, error_code: 0x0
RIP: 0010:__down_trylock_console_sem.isra.0+0x1b/0x60
RSP: 0018:0000000000000046      <- stack pointer = 0x46
Oops: invalid opcode: 0000 [#2]
RIP: 0010:machine_crash_shutdown+0x0/0x20
Kernel panic - not syncing: Fatal exception in interrupt
```

**One flipped bit explains the whole first crash.** The `Code:` line for `__down_trylock_console_sem` was printed twice, ~456 ms apart, and the bytes differ:

| | bytes after `9c 58` (pushf; pop rax) |
|---|---|
| 13251.833 (at the crash) | `0f 1f 44 00` `49 89 c4` `fa` `0f 1f 64 00 00` `e8 90 53 00 00` `4a c7 c7 ...` |
| 13252.289 (final panic) | `0f 1f 40 00` `49 89 c4` `fa` `0f 1f 44 00 00` `e8 b0 53 00 00` `48 c7 c7 ...` |

The second read is the valid code: a 4-byte NOP, `mov r12, rax`, `cli`, a 5-byte NOP, `call`, `mov rdi, imm`. In the first read, `40` → `44` (one bit) turns the 4-byte NOP into a 5-byte NOP that swallows the `49` prefix. `49 89 c4` (`mov r12, rax`) becomes `89 c4` (`mov esp, eax`), so RSP = RAX = the flags value **0x46** - exactly the RSP the oops reports. The next `call` pushes onto address ~0x3e, the page fault cannot push its frame onto that stack either, and the CPU double-faults. Three more bytes in the same 32-byte window are also off by one bit (`64`/`44`, `90`/`b0`, `4a`/`48`).

**Why kdump did not capture it:** the double-fault handler called `crash_kexec` → `machine_crash_shutdown`, and that function's code bytes were corrupted too: `1f 1f 44 00 24 55 48 8b 85 73 06 d1 09 48 89 e5 2a 2e 2e ff f0 5d`. The neighbouring function in the same dump shows the intended pattern, `0f 1f 44 00 00 55 48 8b 05 ... d1 01 48 89 e5 2e 2e 2e ff d0 5d`. Six bytes have one or two bits flipped, the leading `1f` is an invalid opcode, so the crash path itself oopsed, the kernel panicked without jumping to the capture kernel, and capslock blinked. Only the pstore write (which runs in `oops_exit` before the kexec) got through.

**What this changes:**
1. **Third captured crash showing flipped bits in read-only kernel code** (Oct 31 `__resched_curr`, Nov 13 corrupted page-table entry, now this). Different CPUs each time (2, 4, 12), so not one bad core.
2. **The same read-only bytes read differently 456 ms apart, and the CPU executed the wrong version.** Kernel text is not written at runtime, and a stray software write would have stuck. A transient wrong read of correct memory fits a hardware fault in the memory path (RAM, memory controller, or cache) much better than a kernel bug.
3. **Explains why most freezes leave nothing:** when the corruption hits the panic/kexec path, or hits somewhere that wedges the machine without an oops, kdump cannot run. A kernel-version comparison (the planned 7.0.0-43 test) cannot explain read-only code bytes changing, so it is now a low-value test.
4. Not resume-related this time (no suspend this boot); ~25 min after last user activity.

**Fixes Applied:**
1. Documented; panic log saved to `reports/pstore_panic_20261210_1548.txt`.

**Next steps:**
1. **memtest86+ overnight** (GRUB entry "Memory test (memtest86+x64.efi)"), still not run. Several passes.
2. If memtest is clean, BIOS 1.59 for the CPU microcode, then a hardware warranty claim with these three captures as evidence.

**memtest86+ result (2026-12-13) - 12 full passes, 0 errors.** memtest86+ v7.00 from the GRUB entry, run for 19h 39m and stopped partway through pass 13. Screen at the end: `Pass: 12`, `Errors: 0`, `Status: Pass`, 30.9 GB tested, CPU temp 74°C (max 90°C), `CPU: 16 Threads (Hybrid)`, `SMP: Disabled`. Rebooted into Linux at 13:42:40.

**What this means:**
1. **The DRAM cells are very unlikely to be the cause.** 12 passes over ~20 h with no errors is a strong clean result for the RAM chips themselves.
2. **It does not clear the CPU, its caches or the memory controller.** memtest86+ ran with `SMP: Disabled`, so it tested from a single core. It does not reproduce the conditions of the crashes: many cores active, deep idle states (all three captures hit an idle CPU - `swapper/2`, `swapper/12`, and an IRQ on CPU 4), resume from s2idle. The Dec 10 capture showed the same read-only bytes reading differently 456 ms apart, which fits a fault in the read path (cache, ring/fabric, memory controller) better than a bad DRAM cell.
3. With RAM cleared, the next step is the CPU microcode in BIOS 1.62 (the newest, which includes the 1.59 microcode - see Firmware & Update Status), then a warranty claim. **BIOS 1.62 flashed 2026-12-13** (see Firmware & Update Status).

## X11 Session Trial (started 2026-09-09) - SUCCESSFUL SO FAR

**Hypothesis:** switching from Wayland to an X11 session reduces or eliminates the mutter window-stack freezes.

**Rationale and limits:** `meta_window_set_stack_position_no_sync` lives in mutter's `MetaStack`, which is shared by
the Wayland and X11 backends - so X11 does **not** remove the buggy code. What it removes is the Wayland-specific
trigger surface (`xdg_surface` geometry from Wayland clients, XWayland handling, the Wayland surface actors). The
Sep 09 logs point at that layer: every assertion was followed within seconds by
`Can't update stage views actor ... [MetaSurfaceActorWayland]` and by the alt-tab actors failing to allocate.

**Why this machine is a reasonable candidate:**
- `ubuntu-xorg.desktop` present, `xserver-xorg-core 21.1.12` installed - nothing to install.
- Both outputs are scale 1 (eDP-1 1920x1200, DP-3 1920x1080), no fractional scaling in `monitors.xml`, so the usual
  mixed-DPI reason to avoid X11 does not apply.
- VMware Workstation behaves better on X11, and VM window operations were the suspected 2026-07-01 trigger.

**Consolation prize regardless of outcome:** on X11 gnome-shell restarts in place (Alt+F2, `r`) without killing the
session. A compositor freeze could become a seconds-long recovery instead of a reboot.

**How to switch:** log out, click the gear icon on the GDM password screen, pick "Ubuntu on Xorg". Per-login choice,
no config edits, reversible at the next login.

**Success check** - the first assertion fired 31 s after boot on Wayland, so the verdict comes in a day, not a week:
```bash
# Use an ABSOLUTE datetime for the X11 login. A bare "16:13" resolves to *today* 16:13,
# which silently shrinks the window to a few hours and returns a meaningless 0.
journalctl -b 0 --since "2026-09-09 16:13:28" | grep -c meta_window_set_stack_position_no_sync
echo $XDG_SESSION_TYPE                                             # confirm 'x11'
```
`journalctl -b 0` alone also spans the Wayland session logged out of earlier in the same boot, so it
double-counts pre-switch assertions - always bound it by the X11 login time or the X11 gnome-shell pid.
Exercise the known triggers while testing: move windows between monitors, alt-tab heavily, lock the screen.

**Verify the right DDX driver got picked** (`xserver-xorg-video-intel` is installed - a 2021 snapshot that predates
Arrow Lake and is known-bad on modern Intel; Xorg should fall back to `modesetting`):
```bash
grep -iE "Loading.*(modesetting|intel)_drv" ~/.local/share/xorg/Xorg.0.log
```
The log is **not** at `/var/log/Xorg.0.log` - Ubuntu 24.04 runs rootless X, so Xorg writes to
`~/.local/share/xorg/Xorg.0.log` instead. If it loaded `intel_drv`, remove the package
(`sudo apt remove xserver-xorg-video-intel`) and log in again.

**Verified 2026-09-09 16:13:** loaded `modesetting_drv.so`; `intel_drv` appears 0 times in the log.
Xorg 21.1.12, only `(EE)` line is a benign `open /dev/fb0: Permission denied`. Nothing to remove.

**Known cost:** touchpad workspace-swipe gestures degrade on X11. Kernel i915 params are unaffected.

**Result (checked 2026-09-13 22:41, 4d 7h into the X11 session): 0 assertions. No freeze.**

- `journalctl -b 0 --since "2026-09-09 16:13:28" | grep -c meta_window_set_stack_position_no_sync` → **0**.
  The only 3 on this boot (15:40:44, 15:40:50, 15:41:51, pid 3062) all predate the X11 login.
- **gnome-shell pid 15112 alive the entire 4d 7h** - no crash, no restart, no signal 11, no crash dump.
- 2 suspend/resume cycles survived. On Wayland a resume was a documented assertion trigger
  (Sep 08 17:10:02 fired 16 s after a resume).
- 0 `Ping serial ... was reused for window`, 0 kernel oops/BUG/soft-lockup/hung-task/rcu-stall,
  1 benign i915 cursor-update failure.
- 83 `Can't update stage views` warnings remain, but they are all paired
  `MetaWindowActorX11`/`MetaSurfaceActorX11` (41 each) - **0 `MetaSurfaceActorWayland` and 0 `altTab` actors.**
  The alt-tab switcher failing to allocate was the freeze-adjacent signature on 2026-05-17 and 2026-09-09;
  it has not occurred once. These X11 warnings appear with no accompanying stack assertion.

**How strong is this?** The four Wayland freezes hit at 2d0h, 2d19h, 5d22h and 6.8d uptime, and the first
assertion always fired within minutes of login (31 s on Sep 07). 4d 7h with **zero** assertions is past two of
those four marks and inside the range of the other two - strong, not yet conclusive. Re-check at ~2 weeks.

**Important caveat:** `meta_window_set_stack_position_no_sync` lives in mutter's `MetaStack`, shared by both
backends, so X11 does **not** remove the buggy code. What it removes is the Wayland trigger surface
(`xdg_surface` geometry, XWayland handling, Wayland surface actors). A future X11-side trigger is possible.

**Cost actually observed:** none noted beyond the known touchpad workspace-swipe degradation.

**Recommendation:** stay on X11. Keep the reboot-every-2-3-days habit until the 2-week mark, then relax it if
the count is still 0. Verify `echo $XDG_SESSION_TYPE` after every login - the Xorg choice is per-login and GDM
silently reverts to Wayland if the gear icon is not set.

**14-day check scheduled for 2026-09-23 10:00** via a systemd *user* timer (set up 2026-09-15):
```
~/.config/systemd/user/x11-trial-check.timer     # OnCalendar=2026-09-23 10:00:00, Persistent=true
~/.config/systemd/user/x11-trial-check.service   # oneshot, command inline - no script file
systemctl --user list-timers x11-trial-check.timer   # confirm it is still armed
```
It fires a desktop notification with the assertion count, session type and uptime. `Persistent=true` means it
catches up at the next login if the laptop is off or asleep at 10:00. It is one-shot - after it fires, the
timer stays enabled but `OnCalendar` is in the past, so it never repeats; remove with
`systemctl --user disable --now x11-trial-check.timer && rm ~/.config/systemd/user/x11-trial-check.*`.

**The check counts across ALL boots, not `-b 0`:**
```bash
journalctl --since "2026-09-09 16:13:28" | grep -c meta_window_set_stack_position_no_sync
```
Dropping `-b 0` matters because the reboot-every-2-3-days habit means the evidence spans many boots, and a
per-boot count would silently reset the trial's history each time. journald storage here is persistent
(`/var/log/journal` exists), so cross-boot queries work. Caveat: this counts *any* session in the window, so a
single Wayland login would contaminate it - check `Session:` in the notification before reading the number.

## Firmware & Update Status

**As of 2026-12-13:**

- **System BIOS (installed):** `R30ET62W` (1.62), dated 2026-11-16 (`/sys/class/dmi/id/bios_version`), EC 1.62. Flashed 2026-12-13 from 1.55 (see below). Still no update in fwupd — `fwupdmgr get-updates` lists `LENOVO 21SX005CIV` under "Devices with no available firmware updates". Lenovo does not publish every E14 Gen 7 BIOS to LVFS; the Lenovo support page for 21SX is the authoritative source (that is the channel used for the `r30uj55wd.iso` flash that fixed the EC in March). A real BIOS capsule flash needs AC power and a charged battery.
- **[NOT APPLIED — identified 2026-09-15] Newer BIOS available: 1.59 (`R30ET59W`), released 2026-08-11.**
  - Download page: https://support.lenovo.com/us/en/downloads/ds574642 (403s to automated fetches).
  - Bootable ISO: **https://download.lenovo.com/pccbbs/mobiles/r30uj59wd.iso** — confirmed live 2026-09-15 (HTTP 200, 106,278,912 bytes, `Last-Modified: 2026-07-28`).
  - Readme (fetchable, unlike the support page): **https://download.lenovo.com/pccbbs/mobiles/r30uj59w.html**
  - The page date reported as `11/08/2026` is **DD/MM = 11 Aug 2026**, the 1.59 release date — so the page is offering **1.59**, not 1.58. (`r30uj58wd.iso` also exists, mtime 2026-06-05 → 1.58; `r30uj60wd.iso` and up are 404.)
  - Covers ThinkPad E14 Gen 7 (21SX, 21SY), E16 Gen 3 (21SR, 21SS), L14p Gen 6 (21UA).

**BIOS 1.59 package contents (from the readme):**

| Component | Version |
|---|---|
| UEFI BIOS | 1.59 (`R30ET59W` / `R31ET59W`) |
| System Firmware | 1.59 (`R30SG59W`) |
| ECP (Embedded Controller Program) | 1.59 (`R30HT59W` / `R31HT59W`) |

**Change history 1.55 → 1.59 (verbatim-ish from the readme):**
- **1.59** — CPU microcode updated (LEN-213835) [Important]; FIT InROM diagnostics → 04.47.000 [New].
- **1.58** — CPU microcode update [Important]; security vulnerability LEN-205821 [Important]; Power Delivery firmware → 1.08 [Important]; Lenovo Cloud firmware update support [New]; diagnostics → 04.46.001.
- **1.57** — copyright → 2026; diagnostics → 04.45.001; UEFI CA updated for Lenovo Cloud; added Microsoft Option ROM UEFI CA 2023.
- **1.55** (installed) — CPU microcode [Important]; security vulnerability LEN-208001 [Important]; diagnostics → 04.44.000; **"Linux ACPI EC access issue fixed" [Fix]** ← this is the entry that corresponds to the 2026-03-19 EC repair documented in this repo.

**Decision notes for 1.59:**
- **Prerequisite met:** the readme states 1.55 must be installed before applying this package. Installed version is exactly 1.55.
- **Irreversible:** "After updating to System Firmware version 1.55, downgrade to previous versions impossible." Already past that gate, but it also means there is no way back from 1.59.
- **Will NOT fix the open issues here.** Nothing in 1.56–1.59 mentions graphics, display, or Arrow Lake-P — so it should not be expected to affect the i915 atomic-update/cursor failures that `i915.enable_psr=0` / `enable_dsb=0` / `enable_dc=0` work around. And the mutter window-stack freezes are userspace, untouchable by firmware.
- **The one real draw is CPU microcode** (updated in both 1.58 and 1.59). The boot log reports `x86/CPU: Model not found in latest microcode list` and `amd64-microcode` is inert on this Intel part — so **a BIOS flash is currently the only microcode path for this CPU.** Plus a security fix (LEN-205821) and an EC bump to 1.59.
- The `.txt`/`.html` readme is published, but no plain-text changelog exists at the `r30uj<NN>wd.txt` path (404 for all variants tried) — use the `.html` readme URL pattern above instead.

**DECISION 2026-09-15: not updating. Staying on 1.55.** Rationale: nothing in 1.56–1.59 addresses any open
issue on this machine (no graphics/display entries; the mutter freezes are userspace), the flash is one-way
(no downgrade past 1.55), and the EC — the component that was broken until the 1.55 flash repaired it — would
be bumped 1.55 → 1.59 with nothing to gain. The CPU-microcode and LEN-205821 security updates are the only
real upside and do not outweigh that risk today.

**[REOPENED 2026-11-03]** The Oct 31 kdump capture shows corrupted bytes in kernel code (see the "2026-10-31 18:10" incident), which points to RAM or CPU-level corruption. That meets the "hardware-level problem" condition below. Run memtest86+ first; if RAM is clean, the 1.58/1.59 CPU microcode updates are the next thing to try. **2026-12-13: memtest86+ ran 12 passes with 0 errors, so the BIOS 1.59 flash is now the next step.**

**[2026-12-13] Newer BIOS: 1.62 (`R30ET62W`), issued 2026-12-08 - flash this instead of 1.59.**
- ISO: https://download.lenovo.com/pccbbs/mobiles/r30uj62wd.iso (HTTP 200, 106,278,912 bytes, `Last-Modified: 2026-11-30`). Readme: https://download.lenovo.com/pccbbs/mobiles/r30uj62w.html
- 1.60 (`r30uj60wd.iso`, issued 2026-10-13) also exists. There is no 1.61 (404), and `r30uj63wd.iso` is 404.
- Each package is a single capsule (UEFI + ECP + MEFW + PDFW), so 1.62 includes the 1.58/1.59 CPU microcode updates.
- Changes after 1.59: **1.60** - security fixes LEN-218239, LEN-218240, LEN-216342; diagnostics → 04.48.000. **1.62** - security fix CVE-2026-97631; Power Delivery firmware 1.08 → 1.09; regulatory info. Neither adds new microcode, and neither lists a stability, graphics or memory fix.
- 1.62 package: UEFI/ECP 1.62, MEFW 18.01.21.2911 (same as 1.59/1.60), PDFW 1.09. Prerequisite is 1.55, which is installed.
- One-way: no downgrade below 1.55, and after 1.58 the MEFW cannot roll back to 18.1.18.2724.

**[FLASHED 2026-12-13] BIOS 1.62 applied.** Verified after the 14:16:59 boot:
- `bios_version` → `R30ET62W(1.62 )`, `bios_date` 11/16/2026, `ec_firmware_release` 1.62.
- **CPU microcode `0x11b` → `0x122`** (`journalctl -k | grep microcode`, previous boot vs. this one). This is the change the flash was for.
- `/proc/cmdline` unchanged: kernel 7.0.0-44, all three i915 params, `split_lock_detect=off`, `crashkernel=...4G-32G:1024M`.
- EC working: `/proc/acpi/ibm/fan` `status: enabled`, `level: auto`; `/proc/acpi/ibm/thermal` reads normally.
- kdump: `kexec_crash_loaded` = 1.
- Next: keep watching for freezes. If they continue on 1.62, warranty claim with the Oct 31, Nov 13 and Dec 10 captures plus the clean memtest.

**USB stick prep (history):**
- Files: `~/Downloads/bios_1.62/r30uj62wd.iso` (106,278,912 bytes, sha256 `21887a6330d2e88a8b90f7b36c4e2141dbdc232ca382307aab2e43f2d5b3a526`) and `~/Downloads/bios_1.62/bios.img` (made with `geteltorito`).
- `bios.img` checked: a single FAT32 partition holding `EFI/Boot/Bootx64.efi`, `FLASH/ShellFlash.efi` and `FLASH/R30SG62W/$0AR3000.SC1`.
- Written with `dd` to the SanDisk Cruzer Blade 57.3 GB stick (it showed up as `/dev/sda`). `lsblk` afterwards: `sda1` 101M `vfat`. The stick held the March 1.55 media before (raw `iso9660`, label `R30ET55W`), now overwritten. **Kept unerased after the flash (2026-12-13)** - the stick still holds bootable 1.62 media.
- To flash: AC power plugged in, battery charged, F12 at the Lenovo logo, pick the USB stick, don't interrupt it.
- **After the flash:** `cat /sys/class/dmi/id/bios_version` should show `R30ET62W (1.62)`. `/proc/cmdline` should still have the i915 params and `split_lock_detect=off`. Then record the flash here, update the "As of" BIOS line above, and keep watching for freezes. If they continue on 1.62, the next step is a warranty claim with the Oct 31, Nov 13 and Dec 10 captures plus the clean memtest.

**Revisit if any of these change:** a future release notes a graphics/display or Arrow Lake-P fix; a microcode
vulnerability becomes relevant in practice; or the EC/thermal misbehaves again (in which case a newer BIOS
becomes a diagnostic option rather than a gamble).
  - **Why it may be worth applying:** every EC/thermal fix on this machine so far came from a BIOS flash (the 2026-03-19 `r30uj55wd.iso` update fixed the EC outright). A newer BIOS could also affect the Arrow Lake-P display/i915 behaviour that `i915.enable_psr=0` / `enable_dsb=0` / `enable_dc=0` work around.
  - **Why it will not fix the main open bug:** the mutter window-stack freezes (LP #2064709) are a userspace mutter defect — a BIOS update cannot affect them. The X11 switch is the mitigation there.
  - **The "Windows 11" OS label on the download page is not a blocker.** Lenovo publishes two payloads for the same BIOS: a Windows `.exe` flasher (what the OS field describes) and a **bootable CD ISO** that runs outside any OS. Confirmed 2026-09-14 that ds574642 still offers the ISO.
  - **If flashed:** record the new version here, re-check `/proc/cmdline` and the i915 workarounds still apply, and note whether the `Cursor update failed` events change.

**BIOS file naming convention (ThinkPad E14 Gen 7, type 21SX):**

The bootable ISO and the resulting version string use different two-letter codes for the same release:

| | Pattern | 2026-03-19 flash | 1.59 |
|---|---|---|---|
| Bootable CD ISO (what to download) | `r30uj<NN>wd.iso` | `r30uj55wd.iso` | `r30uj59wd.iso` |
| Readme (HTML, fetchable) | `r30uj<NN>w.html` | — | `r30uj59w.html` |
| Resulting `/sys/class/dmi/id/bios_version` | `R30ET<NN>W` | `R30ET55W (1.55)` | `R30ET59W (1.59)` |

Both live under `https://download.lenovo.com/pccbbs/mobiles/`. `r30` is the platform prefix and `<NN>` the
version (55 = 1.55); `UJ` marks the bootable-media variant where `ET` appears in the reported version string.
Confirmed against the 1.59 readme, which lists the UEFI BIOS as `R30ET59W`.

**Do not confuse the three component codes** — the readme lists all of them at the same version number:
`ET` = UEFI BIOS (this is what `bios_version` reports), `SG` = System Firmware, `HT` = ECP / embedded
controller. Seeing `R30SG59W` quoted somewhere does not mean the BIOS string changed format.

**Probing for newer versions:** no directory listing exists, but `curl -sI` the URL pattern works —
`curl -sI -o /dev/null -w "%{http_code}\n" https://download.lenovo.com/pccbbs/mobiles/r30uj<NN>wd.iso`.
200 = exists, 404 = does not. Note a file existing on the CDN does not prove it is published on the support
page; check `Last-Modified` and the support page before trusting it.

**Flashing notes:**
- The 2026-03-19 flash went `R30ET38W` (1.12) → `R30ET55W` (1.55) via `r30uj55wd.iso`, **no Windows involved**. See README.md "BIOS Update Status".
- Lenovo BIOS ISOs are **El Torito floppy-emulation images** — `dd`-ing the `.iso` straight to a USB stick does not produce a bootable stick. Convert first:
  ```bash
  sudo apt install genisoimage             # provides geteltorito (not currently installed)
  geteltorito -o bios.img r30uj<NN>wd.iso
  sudo dd if=bios.img of=/dev/sdX bs=4M status=progress && sync
  ```
  (The medium used in March was not recorded — if it was a real CD, the USB path is untested here.)
- Flashing needs **AC power connected and a charged battery**; the flasher refuses otherwise.
- **Do not attempt the Windows `.exe` from the VMware Windows VM** — a guest cannot reach the host's SPI flash.
- fwupd/LVFS is **not** a path for this model's system firmware (`fwupdmgr get-updates` reports no update for `LENOVO 21SX005CIV`); the Lenovo download page is the only channel.
- **Secure Boot:** **disabled** (`mokutil --sb-state` → `SecureBoot disabled`).
- **UEFI dbx:** installed version is now **`20260402`** — the update that was pending as of 2026-06-28 got applied at some point.
- **Pending firmware update (not applied, left intentionally 2026-09-14):** UEFI dbx `20260402 → 20260707` (Microsoft-signed, 17.3 kB, 1 s install, needs reboot). Adds forbidden signatures for vulnerable New Horizon Datasys and EAZ Solution bootloaders. **Moot while Secure Boot is off** — the dbx is only consulted when Secure Boot is enforcing. Apply with `fwupdmgr update` if Secure Boot is ever re-enabled.
- **Microcode:** `amd64-microcode` was upgraded 2026-06-26, but this is an **Intel** Arrow Lake CPU — that package is inert here. Boot log shows `x86/CPU: Model not found in latest microcode list` (no Intel microcode update bundled for this CPU yet).

**Where firmware-update notifications come from:** `fwupd-refresh.service` polls LVFS and writes `/run/motd.d/85-fwupd`, which prints at terminal login ("1 device has a firmware upgrade available"). It scrolls away and is easy to miss — re-read it any time with `cat /run/motd.d/85-fwupd`. The same updates appear in GNOME Software → Updates.

**To review recent updates:**
```bash
# OS packages
grep -E "Start-Date|Commandline|Upgrade:|Install:" /var/log/apt/history.log
# Firmware
fwupdmgr get-history     # past flashes
fwupdmgr get-updates     # pending
cat /run/motd.d/85-fwupd # the login notification, re-read
mokutil --sb-state       # Secure Boot state (decides whether dbx matters)
```

## Temperature Thresholds

| Temperature | Status | Action |
|------------|--------|--------|
| < 85°C | Normal | No action needed |
| 85-90°C | Warning | GUI notification, ensure good ventilation |
| 90-95°C | Critical | Blocking popup, close apps immediately |
| > 95°C | Extreme | System may hang, shut down to prevent damage |

## Key Limitations

- **i915 GPU driver instability**: Atomic update failures confirmed on kernel 6.17.0-19 (2026-03-20). `i915.enable_psr=0`, `i915.enable_dsb=0`, and `i915.enable_dc=0` are all required. Not a kernel-version-fixable issue at this time.
- **i915 resume instability**: Kernel panic ~25min after resume from s2idle (2026-03-22). Mitigated with `i915.enable_dc=0`. `linux-crashdump` installed for future panic capture.
- **Mutter window-stack corruption (Wayland)**: `meta_window_set_stack_position_no_sync` assertion accumulates and eventually freezes the compositor (2026-05-17, recurred **2026-07-01, 2026-07-08, 2026-09-09**). Upstream bug LP #2064709, unfixed in mutter 46.x on Noble. **Kernel 7.0.0-31 does not fix it** (bug is in mutter userspace; gnome-shell still 46.0-0ubuntu6~24.04.14). All mitigations (Tiling Assistant disabled, snap LibreOffice removed, `split_lock_detect=off`, 60min idle timeout) are in place and insufficient. Freeze timing is unpredictable: 2d0h/13 assertions (Sep 09), 5d22h/12 (Jul 08), 2d19h/126 (Jul 01); the first assertion fired 31 s after boot on Sep 07. **Mitigated 2026-09-09 by switching to an X11 session** - 0 assertions in the first 4d 7h on X11 vs. one within 31 s of every Wayland boot (see the X11 Session Trial section). X11 does not remove the buggy `MetaStack` code, only the Wayland trigger surface. Keep rebooting every 2-3 days until the 2-week mark. The >8/day assertion counter missed the last three Wayland freezes - it is a burst detector, not a warning system. When caught live, prefer a clean `systemctl reboot` over a hard reset; never restart gnome-shell/gdm on Wayland (on X11, Alt+F2 `r` restarts the shell in place).
- **Compositor freeze under heavy VM load (Wayland)**: gnome-shell/mutter hangs (no kernel panic) under VMware Windows-VM load; correlated with VM split-lock trap bursts (2026-06-27). Mitigated 2026-06-28: `split_lock_detect=off` kernel param applied, and the `claude`-process block removed from `check-exports.sh` so idle-suspend recovery is no longer defeated.
- ~~**No fan control**~~: **RESOLVED** - EC fix restores BIOS fan control
- ~~**No thinkpad_acpi sensors**~~: **RESOLVED** - `/proc/acpi/ibm/thermal` and `/proc/acpi/ibm/fan` now available
- **thermald**: Still may not support Arrow Lake CPU (less critical now that BIOS handles fan automatically)

## Testing

When modifying monitoring scripts:
1. Test notification system: `notify-send "Test" "This is a test"`
2. Verify thermal zone access: `ls /sys/class/thermal/thermal_zone*/temp`
3. Check log file creation: `tail ~/.temp_monitor.log`
4. Ensure PID file cleanup on exit
5. Test with actual CPU load using `cpu_stress_test.py`

## Dependencies

- **Python 3**: Required for `cpu_stress_test.py` and `post_hang_analysis.py`
- **libnotify-bin**: Required for desktop notifications (`notify-send`)
- **zenity** (optional): Used for blocking critical temperature alerts
- **paplay** (optional): Plays alert sounds for critical warnings

Install missing dependencies:
```bash
sudo apt install libnotify-bin zenity pulseaudio-utils
```

## Documentation Files

- **README.md**: User-facing quick start guide with BIOS update status and current system state
- **SETUP_INSTRUCTIONS.md**: Detailed installation and troubleshooting for temperature monitor (legacy - EC now fixed)
- **Analysis_Process.md**: Technical investigation of the Feb 7, 2026 DSB crash (historical reference)
