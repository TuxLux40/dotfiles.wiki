# Git Commit Signing

Quick steps to enable GPG-based commit signing in Git and VS Code.

1. Import your private PGP key into the keyring (Seahorse or CLI).
2. Get the key ID: `gpg --list-secret-keys --keyid-format LONG` (look after `sec>  nistp256/`).
3. Add the key ID to git config: `git config --global user.signingkey ABCD1234EF567890`.
4. Tell VS Code to sign commits: `git config --global commit.gpgsign true`.
5. Verify: `git log --show-signature` should print _"Good signature from..."_ for each signed commit.

More info: [Signing commits - GitHub Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)
