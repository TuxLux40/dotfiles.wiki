# GitHub Copilot Instructions for TL40-Dots Wiki

## Project Overview

This is a **personal reference wiki** - a collection of troubleshooting guides and configurations for recurring Linux setup problems. Quick, practical documentation for one user (not meant to be comprehensive or tutorial-style).

**Main repository**: TuxLux40/TL40-Dots (this wiki documents that codebase)

## Content Structure

Problem-focused guides organized by category:

**System Setup**
- `dotfiles.md` - Symlink management for config files
- `scripts.md` - All setup and maintenance scripts  
- `config.md` - Configuration file structure reference
- `os-detection.md` - Cross-distro OS detection utility

**Security & Authentication**
- `yubikey-sudo.md` - YubiKey PAM for sudo without passwords
- `secureboot.md` - UEFI Secure Boot configuration

**Development**
- `git-setup.md`, `git.md` - Git configuration

**Backups**
- `borg-backup.md` - Borg mount commands

**Other**
- `Home.md` - Quick reference index
- `misc.md`, `output.md` - Miscellaneous notes

## Documentation Conventions

### File Naming
- **Simple kebab-case**: `yubikey-sudo.md`, `secureboot.md`, `borg-backup.md`
- **Problem-focused**: Name after what you're trying to fix, not the tool
- Keep `Home.md` capitalized (GitHub wiki convention)

### Content Style
- **Concise and direct** - this is reference documentation, not tutorials
- Skip lengthy explanations unless the problem is truly complex
- Focus on commands that work, minimal theory
- Include "just run this" examples prominently

### Code Block Conventions
- **Shell**: Fish shell (user's default) - use `fish` or `bash` in code blocks
- Always specify language: ` ```bash`, ` ```fish`
- Absolute paths: `~/Projects/TL40-Dots/`
- Show the actual command to run, not theory

## Key Technical Patterns

### Dotfile Management
- **Symlinks not copies** for version control (source in `config/`, links to `~/.config/`)
- Script: `scripts/dotfile-symlinks.sh` (supports `--dry-run`, `--force`)
- Exception: secrets-containing files are copied
- Idempotent: safe to re-run

### OS Detection
Script pattern - **source it, don't execute**:
```bash
source "$SCRIPT_DIR/detect-os.sh"
echo "Running on: $OS_DISTRO"
```
Exports: `OS_TYPE`, `OS_DISTRO`, `PKG_MANAGER`, `IS_WSL`, `AUR_HELPER`

### Bootstrap
```fish
curl -fsSL https://raw.githubusercontent.com/TuxLux40/TL40-Dots/main/install.sh | bash
```

## When Updating Documentation

- **Be concise** - user already knows their system, just needs the command
- **Problem → Solution** - lead with "how to fix X" not "what is X"
- **Commands first** - show the fix, explain if needed
- Keep technical deep-dives in separate sections for reference
