# Supported Protocols

## Protocol Matrix

| Protocol | Command | Notes |
| --- | --- | --- |
| SSH | `cossh ssh ...` or TUI | Forwards to `ssh`, with optional inventory-based argument synthesis. |
| RDP | `cossh rdp <target>` or TUI | Uses `xfreerdp3` or `xfreerdp`; supports vault-backed passwords or the FreeRDP prompt. |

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

Interactive direct SSH uses a PTY-backed terminal renderer so syntax highlighting, resize handling, mouse mode handling, and reload notices behave consistently with TUI terminal tabs.

## RDP Behavior

`cossh` builds a FreeRDP command for `xfreerdp3` or `xfreerdp`.

RDP username is required. Provide it with:

- inventory `user`
- `cossh rdp --user ...`
- the launch-time prompt when running in an interactive terminal

Password sources:

- `--pass-entry <name>`
- inventory `vault_pass`
- RDP credentials modal password in the TUI
- FreeRDP's own password prompt

If no `/cert` flag is provided, `cossh` adds `/cert:tofu`.

When a password is supplied by vault or the TUI, `cossh` passes FreeRDP arguments through stdin. When no password is supplied, it runs FreeRDP in prompt mode.

## Binary Resolution

`cossh` validates command paths and resolves:

- `ssh`
- `xfreerdp3` (fallback: `xfreerdp`)
