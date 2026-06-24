# Troubleshooting

## Profile not found

Error pattern:

- `Configuration profile '<name>' not found`

Fix:

- Confirm file exists in one of:
  - `~/.color-ssh/<name>.cossh-config.yaml`
  - `~/<name>.cossh-config.yaml`
  - `./<name>.cossh-config.yaml`

## Vault not initialized

Error pattern:

- `password vault is not initialized`

Fix:

```bash
cossh vault init
# or create first entry (auto-initializes)
cossh vault add my_entry
```

## Vault locked

Error pattern:

- `password vault is locked; run \`cossh vault unlock\``

Fix:

```bash
cossh vault unlock
```

## Vault entry missing

Error pattern:

- `password vault entry '<name>' was not found`

Fix:

```bash
cossh vault add <name>
```

Then set `vault_pass: <name>` in inventory or pass `--pass-entry <name>`.

## RDP binary missing

Error pattern:

- `xfreerdp3/xfreerdp ... not found in PATH`

Fix:

- Install `xfreerdp3` or `xfreerdp`.
- Confirm it is on `PATH`.

## RDP username required

Error pattern:

- `RDP username is required`
- `RDP username cannot be empty`

Fix:

- Set `user` on the inventory host, or
- pass `cossh rdp --user <user> <target>`, or
- fill `User` in the TUI RDP credentials modal.

## RDP password prompt appears

This is expected when no vault password is available.

Options:

- Type the password into the FreeRDP prompt.
- Add `vault_pass: <entry>` to the inventory host and run `cossh vault unlock`.
- Use `cossh --pass-entry <entry> rdp <target>` for one launch.

## Inventory parse errors

Error pattern:

- `failed to parse inventory YAML ...`
- `duplicate inventory host '<name>'`

Fix:

- Validate YAML structure (`inventory` should be a list).
- Ensure host `name` values are unique across all included files.

## Empty TUI host list

Checks:

- Does `~/.color-ssh/cossh-inventory.yaml` exist?
- Is `inventory:` empty?
- Are all hosts marked `hidden: true`?
- Did include globs match any files?

## Config reload not applying

Checks:

- You edited the active config file for the current profile.
- The file is valid YAML and schema-valid.
- Watch stderr or the TUI status toast for `[color-ssh] Config reload failed: ...` messages.

## TUI inventory changes not visible

Checks:

- Confirm the inventory file is valid YAML.
- Confirm host names remain unique across included files.
- Watch the TUI status toast for inventory reload errors.

## Need deeper diagnostics

Use safe debug first:

```bash
cossh -d ...
```

Use raw debug only for short troubleshooting sessions:

```bash
cossh -dd ...
```

Raw debug may include sensitive terminal content.
