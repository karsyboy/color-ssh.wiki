# Inventory System

The inventory file is `~/.color-ssh/cossh-inventory.yaml`.

## Root Keys

- `include`: list of additional inventory files (supports `*` and `?`)
- `inventory`: host and folder entries

## Host and Folder Forms

Host item:

```yaml
- name: prod-fw
  protocol: ssh
  host: 10.0.0.10
  user: admin
```

Folder item:

```yaml
- Datacenter:
    - name: core-sw01
      protocol: ssh
      host: 10.0.1.10
```

## Supported Host Fields

Common fields:

- `name` (required)
- `protocol` (`ssh`, `rdp`, or other string)
- `host`
- `description`
- `user`
- `port`
- `profile`
- `vault_pass`
- `hidden`

SSH fields:

- `identity_file`
- `identities_only`
- `proxy_jump`
- `proxy_command`
- `forward_agent`
- `local_forward`
- `remote_forward`
- `ssh_options` (mapping)

RDP fields:

- `rdp_domain`
- `rdp_args`

## Accepted Key Aliases

The parser accepts common variants and normalizes them. Examples:

- `HostName` -> `host`
- `Vault_pass` -> `vault_pass`
- `IdentityFile` -> `identity_file`
- `ProxyJump` -> `proxy_jump`
- `RdpDomain` -> `rdp_domain`

Unknown host keys are treated as SSH options.

## Include Behavior

- Relative includes resolve from the including file directory.
- Glob matches are loaded in sorted filename order.
- Include cycles are detected and skipped safely.

## Validation Behavior

- Duplicate host names across merged files are rejected.
- Invalid YAML shape returns file-scoped parse errors.
- Empty or missing inventory file yields an empty host list.

## Migrate from OpenSSH Config

```bash
cossh --migrate
```

Migration behavior:

- Reads `~/.ssh/config`
- Writes `~/.color-ssh/cossh-inventory.yaml`
- Creates timestamped backup if inventory exists
- Skips wildcard host aliases (`*`, `?`)
- Reports unsupported `Match` blocks skipped

## Supported SSH Metadata Tags During Migration

Inside SSH config comments:

- `#_Desc <text>`
- `#_Profile <name>`
- `#_pass <vault_entry>`
- `#_Protocol rdp`
- `#_RdpDomain <domain>`
- `#_RdpArgs <args...>`
- `#_hidden true|false`
