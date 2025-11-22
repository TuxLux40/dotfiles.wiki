# Git with GPG/Yubikey for Verified Commits

This guide shows how to set up your Yubikey with GPG for signed Git commits.

## Prerequisites

- Yubikey with GPG key already configured
- `gpg`, `git` installed
- Yubikey plugged in

## Step 1: Retrieve Public Key from Yubikey

If you don't have your public key yet, you can export it as follows:

```fish
# Display Yubikey card status
gpg --card-status

# Fetch public key from keyserver (if stored there)
# Replace KEY_ID with your Signature Key ID
gpg --recv-keys 72EAE34C7119DCD6B14AED47E4DDE05DB3D40497

# OR: Import public key from file
gpg --import /path/to/public-key.asc
```

### Fetch Public Key from Yubikey Stubs

```fish
# Enter GPG card editor
gpg --card-edit

# Type the following command:
# gpg/card> fetch
# gpg/card> quit
```

If `fetch` doesn't work, you'll need a backup of your public key.

## Step 2: Determine GPG Key ID

```fish
# List all keys with long key IDs
gpg --list-secret-keys --keyid-format LONG
```

The output will look something like:

```
sec>  nistp256/E4DDE05DB3D40497 2025-07-06 [SC]
      72EAE34C7119DCD6B14AED47E4DDE05DB3D40497
      Card serial no. = 0006 30641903
```

The Key-ID is: `E4DDE05DB3D40497` (after the `/`)

## Step 3: Configure Git

```fish
# Set GPG signing key (replace with your key ID)
git config --global user.signingkey E4DDE05DB3D40497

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
   gpg --armor --export E4DDE05DB3D40497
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

## Your Current Yubikey Details

Signature Key: `72EAE34C7119DCD6B14AED47E4DDE05DB3D40497`
Key-ID: `E4DDE05DB3D40497`

## See Also

- `docs/yubikey-pam-u2f.md` - Yubikey for sudo without password
- `git/.gitconfig` - Base Git configuration
