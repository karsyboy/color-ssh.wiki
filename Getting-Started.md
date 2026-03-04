# Getting Started

This is the fastest path from install to a working session.

## 1) Run once to create defaults

```bash
cossh
```

If no config exists, `cossh` creates `~/.color-ssh/cossh-config.yaml`.

## 2) Create a minimal inventory

Create `~/.color-ssh/cossh-inventory.yaml`:

```yaml
inventory:
  - name: prod-fw
    protocol: ssh
    host: 10.0.0.10
    user: admin

  - name: desktop01
    protocol: rdp
    host: rdp01.example.com
    user: administrator
    vault_pass: office_rdp
```

## 3) Launch from TUI

```bash
cossh
```

- Select a host with arrow keys.
- Press `Enter` to open a tab.

Full keymap: [TUI Guide](https://github.com/karsyboy/color-ssh/wiki/TUI-Guide).

## 4) Launch direct SSH

```bash
cossh ssh admin@10.0.0.10
# or by inventory alias
cossh ssh prod-fw
```

## 5) First vault + RDP flow

```bash
cossh vault add office_rdp
cossh vault unlock
cossh rdp desktop01
```

`cossh rdp` needs a vault entry either from `vault_pass` in inventory or `--pass-entry`.
