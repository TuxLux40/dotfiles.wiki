# Git + GPG/YubiKey Signing

## Get Your Key ID

```fish
# Set GPG signing key (replace with your key ID)
git config --global user.signingkey YOUR_KEY_ID

# Enable automatic signing of all commits
git config --global commit.gpgsign true

# Explicitly set GPG program (if needed)
git config --global gpg.program gpg

# Optional: Also sign tags
git config --global tag.gpgsign true
```

## Step 4: Configure GPG Agent

Make sure the GPG agent is running:

```fish
# Start GPG agent (if not already running)
gpg-connect-agent /bye
```

For a better workflow, you can adjust the PIN cache time:

```fish
# Create or edit ~/.gnupg/gpg-agent.conf
echo "default-cache-ttl 600" >> ~/.gnupg/gpg-agent.conf
echo "max-cache-ttl 7200" >> ~/.gnupg/gpg-agent.conf

# Reload GPG agent
gpg-connect-agent reloadagent /bye
```

## Step 5: Test

```fish
# Test a signed commit
cd /tmp
mkdir test-repo
cd test-repo
git init
echo "test" > test.txt
git add test.txt
git commit -m "Test signed commit"

# Verify the signature
git log --show-signature
```

You should see something like:

```
gpg: Signature made ...
gpg: Good signature from "Your Name <email@example.com>"
```

## Step 6: Add Public Key to GitHub/GitLab

### GitHub

1. Export your public key:

   ```fish
   gpg --armor --export YOUR_KEY_ID
   ```

2. Copy the output (from `-----BEGIN PGP PUBLIC KEY BLOCK-----` to `-----END PGP PUBLIC KEY BLOCK-----`)

3. Go to GitHub → Settings → SSH and GPG keys → New GPG key

4. Paste the key and save

### GitLab

Similar process:

1. GitLab → Preferences → GPG Keys
2. Paste the exported public key

## Troubleshooting

### "gpg: signing failed: No secret key"

- Check if Yubikey is plugged in: `gpg --card-status`
- Make sure the key ID is correct: `gpg --list-secret-keys`

### "gpg: signing failed: Inappropriate ioctl for device"

Set the TTY environment variable:

```fish
# Add to ~/.config/fish/config.fish:
set -x GPG_TTY (tty)
```

Then reload fish: `source ~/.config/fish/config.fish`

### PIN entry not shown

```fish
# Make sure a PIN entry program is installed
# For GUI:
sudo pacman -S pinentry-gnome3
# OR for terminal:
sudo pacman -S pinentry-curses

# Set in ~/.gnupg/gpg-agent.conf:
echo "pinentry-program /usr/bin/pinentry-gnome3" >> ~/.gnupg/gpg-agent.conf
# OR
echo "pinentry-program /usr/bin/pinentry-curses" >> ~/.gnupg/gpg-agent.conf

# Restart GPG agent
gpgconf --kill gpg-agent
gpg-connect-agent /bye
```

### Yubikey not detected

```fish
# Install pcscd (PC/SC daemon for smartcards)
sudo pacman -S pcsclite
sudo systemctl enable pcscd
sudo systemctl start pcscd
```

**If pcscd crashes with `LIBUSB_ERROR_BUSY`:**

See [pcscd LIBUSB_ERROR_BUSY Crash Fix](../system/pcscd-libusb-fix.md) for the solution. This is a known conflict between libfido2 and pcscd; the fix installs a udev rule to resolve it.

```fish
sudo fish /home/oliver/git/TL40-Dots/scripts/system-setup/yubikey-pcscd-fix.sh
```
