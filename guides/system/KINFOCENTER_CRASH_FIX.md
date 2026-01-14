# KInfoCenter Crash Fix

## Problem

KInfoCenter (KDE System Information) crashes on startup with the following error:

```
Process <PID> (kinfocenter) of user <UID> dumped core.
Signal: 6 (ABRT)
```

### Symptoms

- KInfoCenter does not start or crashes immediately
- systemd-coredump reports a crash
- Stack trace shows issue in `kcm_about-distro.so`
- Error occurs in Qt6 debug handler, followed by `abort()`

### Affected Versions

- **KInfoCenter:** 6.5.5-1.1
- **Plasma Workspace:** 6.5.5-1.1
- **Qt6:** 6.10.1-1.1
- **Distribution:** CachyOS (and possibly other Arch-based distributions)

### Stack Trace Analysis

```
#7  0x00007f078509622f n/a (libQt6Core.so.6 + 0x9622f)
#8  0x00007f078510ae8e _ZN6QDebugD1Ev (libQt6Core.so.6 + 0x10ae8e)
#9  0x00007f0754f27402 n/a (kcm_about-distro.so + 0xb402)
#10 0x00007f0754f316e5 n/a (kcm_about-distro.so + 0x156e5)
#11 0x00007f0754f36a6e n/a (kcm_about-distro.so + 0x1aa6e)
```

The problem is in the **KCM About-Distro Module**, which is supposed to display distribution information. This module apparently has an issue when reading or processing distribution information.

## Cause

The `kcm_about-distro` module attempts to read information about the distribution from `/etc/os-release` and other sources. With certain configurations or missing information, this leads to a Qt debug message that results in an `abort()` call.

Possible causes:

- Incompatibility with CachyOS-specific distribution information
- Faulty error handling in the module
- Qt6 version 6.10.x specific issues

## Solution

### Quick Fix (Automated Script)

The repository contains a script to manage the workaround:

```bash
# Disable module (recommended)
sudo ./scripts/fixes/fix-kinfocenter-crash.sh disable

# Check status
./scripts/fixes/fix-kinfocenter-crash.sh status

# Re-enable module (when the issue is fixed)
sudo ./scripts/fixes/fix-kinfocenter-crash.sh enable
```

### Manual Solution

The faulty module can be disabled by renaming it:

```bash
# Disable module
sudo mv /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so \
        /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so.disabled

# Re-enable module
sudo mv /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so.disabled \
        /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so
```

### Impact

**After Disabling:**

- ✅ KInfoCenter starts without crashing
- ✅ All other system settings work normally
- ❌ The "About Distro" section in KInfoCenter shows no information

**Alternative Ways to Get Distribution Information:**

- `neofetch` or `fastfetch` in terminal
- `cat /etc/os-release`
- `lsb_release -a`

## Recovery

If the problem is fixed by an upstream update:

```bash
# Check for updates
sudo pacman -Syu

# Re-enable the module
sudo ./scripts/fixes/fix-kinfocenter-crash.sh enable
```

## Workaround Persistence

**Important:** The workaround must be reapplied after every `kinfocenter` package update, as pacman restores the original file.

### Pacman Hook (Optional)

To automatically apply the workaround after updates, a Pacman hook can be created:

```bash
sudo tee /etc/pacman.d/hooks/kinfocenter-crash-fix.hook << 'EOF'
[Trigger]
Operation = Install
Operation = Upgrade
Type = Package
Target = kinfocenter

[Action]
Description = Applying KInfoCenter crash workaround...
When = PostTransaction
Exec = /bin/sh -c 'if [ -f /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so ]; then mv /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so /usr/lib/qt6/plugins/plasma/kcms/kcm_about-distro.so.disabled; fi'
EOF
```

## Status

- **Date:** 2026-01-14
- **Status:** Workaround active
- **Upstream Bug:** To be checked in KDE Bugtracker
- **Tracking:** [KDE Bugs](https://bugs.kde.org/)

## Further Links

- [KDE Plasma Bugs](https://bugs.kde.org/describecomponents.cgi?product=plasmashell)
- [CachyOS Forum](https://discuss.cachyos.org/)
- [Arch Linux Wiki - KDE](https://wiki.archlinux.org/title/KDE)

## Debugging

If the problem needs further investigation:

```bash
# Show coredump details
coredumpctl info <PID>

# Load complete coredump
coredumpctl dump <PID> | less

# Show journald errors
journalctl -b -p err | grep kinfocenter

# Start KInfoCenter with debug output
QT_LOGGING_RULES="*.debug=true" kinfocenter
```

## Notes

- The problem does not occur on all distributions
- Other Arch-based distributions might be affected
- The solution is a workaround, not a permanent fix
- A proper solution requires an update of the `kinfocenter` package
