# Supported Protocols

## Protocol Matrix

| Protocol | Command | Notes |
| --- | --- | --- |
| SSH | `cossh ssh ...` or TUI | Forwards to `ssh`, with optional inventory-based argument synthesis. |
| RDP | `cossh rdp <target>` or TUI | Uses `xfreerdp3` or `xfreerdp`; requires vault-backed password. |

## SSH Behavior

Direct SSH launches can resolve inventory host settings by alias or hostname match.

When a host is resolved, inventory defaults are injected only if CLI does not already set them.

Precedence is:

1. Explicit CLI flags/`-o` options
2. Explicit destination user (`user@host`)
3. Inventory host values

Examples of synthesized fields:

- `-l <user>`
- `-p <port>`
- `-i <identity_file>`
- `-o ProxyJump=...`
- `-o ProxyCommand=...`
- `-o ForwardAgent=...`
- `-o IdentitiesOnly=yes|no`
- `-L` / `-R` forwards

### Non-interactive SSH passthrough

If forwarded SSH args include one of these flags, `cossh` uses passthrough mode:

- `-G`
- `-V`
- `-O`
- `-Q`

## RDP Behavior

`cossh` builds a FreeRDP command and sends arguments through stdin (`/args-from:stdin`).

RDP launch requires a password entry from:

- `--pass-entry <name>`, or
- inventory `vault_pass`

RDP username is required. Provide it with:

- inventory `user`, or
- `cossh rdp --user ...`

If no `/cert` flag is provided, `cossh` adds `/cert:tofu`.

## Binary Resolution

`cossh` validates command paths and resolves:

- `ssh`
- `xfreerdp3` (fallback: `xfreerdp`)
