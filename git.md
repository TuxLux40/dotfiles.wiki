# Git settings

Table of Contents

1. Overview
2. Highlights
3. Adoption
4. GPG Signing

---

1. Overview

- This repository includes a sample per-user Git configuration at `git/.gitconfig`.
- For GPG/Yubikey signing setup, see `docs/git-gpg-yubikey.md`.

2. Highlights

- User identity (name and email)
- Editor preference: `micro`
- Aliases: `st` (status), `co` (checkout), `br` (branch)
- `pull.rebase = true` for rebasing local changes when pulling

3. Adoption

```fish
cp ~/Projects/TL40-Dots/git/.gitconfig ~/.gitconfig
```

After copying, adjust identity values:

- `user.name`
- `user.email`

4. GPG Signing

For signed commits with GPG/Yubikey:

```fish
# Set your signing key (replace with your key ID)
git config --global user.signingkey E4DDE05DB3D40497

# Enable automatic commit signing
git config --global commit.gpgsign true
```

See `docs/git-gpg-yubikey.md` for complete setup instructions.
