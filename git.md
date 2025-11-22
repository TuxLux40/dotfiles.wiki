# Git Config

Sample config at `git/.gitconfig`

## Copy & Customize

```fish
cp ~/Projects/TL40-Dots/git/.gitconfig ~/.gitconfig
```

Then edit:

- `user.name`
- `user.email`

## Key Settings

- Editor: `micro`
- Aliases: `st`, `co`, `br`
- `pull.rebase = true`

## GPG Signing

```fish
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
```

See [git-setup](git-setup) for YubiKey details.
