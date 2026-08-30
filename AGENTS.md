# Agent Guidelines

- This is a GNU Stow dotfiles repository. Preserve each package's home-directory layout.
- Support both macOS and Linux unless a file is explicitly platform-specific.
- Do not run installation scripts, `stow`, or system package commands unless explicitly requested.
- Never add secrets, credentials, or machine-specific state.
- Preserve unrelated local changes.
- Validate modified shell scripts and configuration files when practical.
