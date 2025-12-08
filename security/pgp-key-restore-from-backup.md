# GPG Private Key Import Guide

Quick reference for importing GPG private keys from encrypted backups and configuring Git signing.

## Import Private Key

```bash
# Decrypt and import
gpg --decrypt ~/Downloads/backup_YYYY-MM-DD.sec.pgp | gpg --import

# Verify import
gpg --list-secret-keys --keyid-format=long
```

## Configure Git Signing

```bash
# Set signing key (use your key ID)
git config --global user.signingkey YOUR_KEY_ID

# Enable auto-signing
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# Set email (must be verified on GitHub)
git config --global user.email "your@email.com"
```

## Add Key to GitHub

```bash
# Export public key
gpg --armor --export YOUR_KEY_ID
```

Add to GitHub: https://github.com/settings/keys → "New GPG key"

**Important:** Email in key must be verified on GitHub.

## Re-sign Commits (if needed)

```bash
# Re-sign last 3 commits
git rebase --exec 'git commit --amend --no-edit -n -S' -i HEAD~3

# Force push
git push --force-with-lease
```

## Troubleshooting

### GitHub Rejects Signed Commits

Check verified emails:

```bash
curl -s https://api.github.com/users/YOUR_USERNAME/gpg_keys | \
  jq '.[] | select(.key_id == "YOUR_KEY_ID") | .emails'
```

Use a verified email in git config and re-sign commits.

### Smartcard + Local Key

- `sec>` = Smartcard stub
- `sec` = Local key
- "card reference is overridden by key material" = Both present (normal)

GPG prefers smartcard when available, falls back to local key when removed.

## Backup/Restore

```bash
# Backup all keys
gpg --export-secret-keys --armor --output ~/all-secret-keys.asc
gpg --export-ownertrust > ~/ownertrust.txt

# Restore
gpg --import ~/all-secret-keys.asc
gpg --import-ownertrust ~/ownertrust.txt
```

## References

- [GitHub GPG Signature Verification](https://docs.github.com/en/authentication/managing-commit-signature-verification)
- [Git Signing Commits](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)