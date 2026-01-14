# pcscd LIBUSB_ERROR_BUSY Crash Fix

## Problem

**Error Message:**

```
pcscd[XXXX]: 00000000 ../ccid-1.7.0/src/ccid_usb.c:740:OpenUSBByName() Can't claim interface 3/5: LIBUSB_ERROR_BUSY
pcscd[XXXX]: YubiKey OTP+FIDO+CCID init failed
```

**Symptoms:**

- pcscd crashes immediately after starting
- YubiKey Authenticator shows "YubiKey not found"
- `gpg --card-status` fails or hangs
- SSH/GPG key operations don't work

## Root Cause

The YubiKey has **multiple USB interfaces**:

- **Interface 0-2**: OTP/FIDO2 (used by `libfido2`, `yubico-authenticator`)
- **Interface 3**: CCID/Smartcard (needed by `pcscd` for GPG/SSH keys)

**The Conflict:**
When `yubico-authenticator` (the GUI app) opens the YubiKey for FIDO2 operations, it can lock down the entire USB device. Then `pcscd` tries to open interface 3 and gets `LIBUSB_ERROR_BUSY` (interface already claimed).

**Note:** `pam-u2f` (for sudo authentication) does NOT cause this issue. It's a kernel PAM module that works locally without opening USB; it only triggers the `pcscd`/CCID stack when needed. The conflict is specifically with `yubico-authenticator` (FIDO2 app) or other processes using `libfido2` directly.

## Solutions

### Quick Fix (Immediate)

Just restart pcscd:

```fish
sudo systemctl restart pcscd
```

This works temporarily. pcscd will run until something blocks it again (usually on next reboot or when yubico-authenticator starts).

### Permanent Fix (Recommended)

Install the udev rule that prioritizes CCID access over FIDO2:

```fish
# Run the fix script
sudo fish /home/oliver/git/TL40-Dots/scripts/system-setup/yubikey-pcscd-fix.sh
```

This creates a higher-priority udev rule (`/etc/udev/rules.d/55-yubikey-ccid.rules`) that ensures pcscd can always access the CCID interface.

## How It Works

The fix uses **udev rule priority**:

- `55-yubikey-ccid.rules` (this fix) - **Higher priority** (runs first)
- `60-fido-id.rules` (from libfido2) - Lower priority (runs later)

Since `55` < `60`, the CCID rule applies first and prevents interface conflicts.

## Verification

Test that everything works:

```fish
# Check pcscd is running
systemctl status pcscd

# Test with GPG (requires YubiKey plugged in)
gpg --card-status

# Test YubiKey Authenticator
yubico-authenticator
```

Expected output for `gpg --card-status`:

```
Reader       : Yubico YubiKey OTP+FIDO+CCID 00 00
Application ID : D2760000240102000005000003C01000
Version      : 3.4
Manufacturer : Yubico
Serial number : [your serial]
...
```

## If It Still Doesn't Work

1. **Unplug and replug the YubiKey** while pcscd is running

2. **Force restart everything:**

   ```fish
   sudo killall yubico-authenticator 2>/dev/null
   sudo systemctl restart pcscd
   ```

3. **Check the udev rule was applied:**

   ```fish
   cat /etc/udev/rules.d/55-yubikey-ccid.rules
   ```

4. **Check pcscd logs:**

   ```fish
   sudo journalctl -u pcscd -n 30 --no-pager
   ```

5. **Check AppArmor isn't blocking (if enabled):**
   ```fish
   sudo systemctl status apparmor
   sudo dmesg | grep -i apparmor | tail -5
   ```

## Additional Notes

- The fix only affects how udev handles the YubiKey
- It does **not** disable FIDO2 functionality
- Both CCID and FIDO2 can coexist; the rule just ensures proper ordering
- Safe to apply on systems without a YubiKey (rule simply doesn't match any device)

## Related Files

- **Fix script:** `scripts/system-setup/yubikey-pcscd-fix.sh`
- **Udev rule (created):** `/etc/udev/rules.d/55-yubikey-ccid.rules`
- **pcscd systemd config:** `/usr/lib/systemd/system/pcscd.service`
- **libfido2 udev rules:** `/usr/lib/udev/rules.d/60-fido-id.rules`

## Troubleshooting Matrix

| Issue                           | Cause                  | Solution                     |
| ------------------------------- | ---------------------- | ---------------------------- |
| `LIBUSB_ERROR_BUSY`             | libfido2 blocks CCID   | Run `yubikey-pcscd-fix.sh`   |
| pcscd still crashes             | Udev rule not reloaded | `sudo udevadm trigger`       |
| GPG card not detected           | pcscd not running      | `sudo systemctl start pcscd` |
| YubiKey Authenticator complains | pcscd crashed          | Check logs with journalctl   |
| AppArmor blocks pcscd           | AppArmor policy        | See AppArmor section         |

## See Also

- [Git + GPG/YubiKey Setup](../git/git-setup.md) - GPG configuration
- [YubiKey Sudo (PAM)](./yubikey-sudo.md) - YubiKey for sudo authentication
- [System Security Tools](./security-tools.md) - Other security-related setup
