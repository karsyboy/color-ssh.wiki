# Examples

## Use a profile for network devices

```bash
cossh -P network ssh core-sw01
```

## Import from `~/.ssh/config`

```bash
cossh --migrate
```

## Add vault entry and use it for SSH auto-login

```bash
cossh vault add fw_prod
cossh vault unlock
cossh ssh prod-fw
```

## Launch inventory-backed RDP host

Inventory:

```yaml
inventory:
  - name: helpdesk-rdp
    protocol: rdp
    host: rdp01.example.com
    user: administrator
    vault_pass: office_rdp
    rdp_domain: ACME
    rdp_args:
      - /f
      - +clipboard
```

Launch:

```bash
cossh vault unlock
cossh rdp helpdesk-rdp
```

Without `vault_pass`, FreeRDP asks for the password:

```yaml
inventory:
  - name: lab-rdp
    protocol: rdp
    host: rdp02.example.com
    user: administrator
```

```bash
cossh rdp lab-rdp
```

## Override vault entry at launch time

```bash
cossh --pass-entry temp_entry ssh prod-fw
cossh --pass-entry temp_rdp rdp desktop01
```

## Edit inventory from the TUI

```bash
cossh
```

- `n`: create host
- `Ctrl+N`: create folder
- `e`: edit host
- `Ctrl+C`: duplicate host
- `Ctrl+X`: move host
- `Ctrl+R`: rename folder
- `Ctrl+D`: delete host or folder

## Non-interactive SSH passthrough

```bash
cossh ssh user@host -G
cossh ssh -Q cipher
```
