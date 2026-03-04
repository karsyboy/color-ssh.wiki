# Installation

## Supported Platforms

- Linux
- macOS
- Windows via WSL

## Requirements

- `ssh` (required)
- `xfreerdp3` or `xfreerdp` (only required for `cossh rdp`)

## Install

### Prebuilt binary (recommended)

Download from [GitHub Releases](https://github.com/karsyboy/color-ssh/releases/).

### Cargo

```bash
cargo install color-ssh
```

### Build from source

```bash
git clone https://github.com/karsyboy/color-ssh.git
cd color-ssh
cargo build --release
```

## Verify

```bash
cossh --version
cossh --help
```

## Optional: shell completion

Completion scripts for fish and zsh are in [shell-completion/README.md](https://github.com/karsyboy/color-ssh/blob/main/shell-completion/README.md).
