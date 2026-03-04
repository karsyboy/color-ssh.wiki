# CLI Usage

## Top-Level Usage

```bash
cossh [OPTIONS] [COMMAND]
```

Without a subcommand, `cossh` starts the interactive TUI.

## Global Options

- `-d, --debug...` enable debug logging (`-d` safe, `-dd` raw)
- `-l, --log` enable SSH session logging
- `-P, --profile <profile>` use a config profile
- `-t, --test` ignore config logging flags, use CLI logging flags only
- `--pass-entry <name>` override vault entry for direct protocol launch
- `--migrate` import `~/.ssh/config` into YAML inventory

## Commands

### SSH

```bash
cossh ssh <ssh_args>...
```

Examples:

```bash
cossh ssh user@example.com
cossh -P network ssh prod-fw
cossh ssh user@host -G
```

### RDP

```bash
cossh rdp [OPTIONS] <target> [rdp_args]...
```

Options:

- `-u, --user <user>`
- `-D, --domain <domain>`
- `-p, --port <port>`

Examples:

```bash
cossh rdp desktop01
cossh --pass-entry office_rdp rdp desktop01
cossh rdp --user administrator --domain ACME desktop01 /f
```

### Vault

```bash
cossh vault <COMMAND>
```

Commands:

- `init`
- `add <name>`
- `remove <name>`
- `list`
- `unlock`
- `lock`
- `status`
- `set-master-password`

Examples:

```bash
cossh vault add office_rdp
cossh vault unlock
cossh vault status
```

## Migration

```bash
cossh --migrate
```

Imports SSH hosts into `~/.color-ssh/cossh-inventory.yaml`.
