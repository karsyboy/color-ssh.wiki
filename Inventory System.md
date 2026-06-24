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

## TUI Editing Behavior

The TUI can create, edit, duplicate, move, and delete hosts and folders.

Host editing:

- New entries are written to the selected inventory source file.
- Existing entries update known fields and preserve unknown custom keys.
- Duplicate creates a new entry named `<name> (copy)`.
- Move writes the host under the selected destination folder.
- Delete requires confirmation.

Folder editing:

- Create folder writes an empty folder under the selected parent.
- Rename folder can also move it to a different parent.
- Delete folder removes all nested hosts and folders after confirmation.
- Folder names cannot be empty and cannot contain `/`.
- A folder cannot be moved into itself or one of its descendants.

Folder paths in the editor use this format:

```text
/
/Datacenter/
/Datacenter/Core/
```

The TUI watches the inventory and included files. When they change on disk, the host tree reloads and shows a status toast.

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
