1. Import private PGP Key in Keyring (Seahorse etc.)
2. Get the key ID: `gpg --list-secret-keys --keyid-format LONG`
The KeyID is the one behind the string `sec>  nistp256/` near the top.
3. Add KeyID to git config with `git config --global user.signingkey ABCD1234EF567890`
4. Tell VS Code to sign commits: `git config --global commit.gpgsign true`
5. After signing, `git log --show-signature` will show signature details like _"Good signature from..."_ for each signed commit.

More info: [Signing commits - Github Docs](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)