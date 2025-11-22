# Config Directory Reference

Files under `config/` and where they get symlinked.

## Shell

- `.bashrc` → `~/.bashrc`
- `starship.toml` → `~/.config/starship.toml`
- `fish/config.fish` → `~/.config/fish/config.fish`

## Terminal

- `ghostty/config` → `~/.config/ghostty/config`

## Tools

- `fastfetch/` (dir) → `~/.config/fastfetch/`
- `atuin/config.toml` → `~/.config/atuin/config.toml`
- `aichat/config.yaml` → `~/.config/aichat/config.yaml` **(copied, not symlinked - contains secrets)**

## System

- `system.yaml` → `/system.yaml` (blendOS only)

## Secrets

`aichat/config.yaml` references env vars like `${OPENAI_API_KEY}`. Create local `.env` file (gitignored) and `source .env` before running.
