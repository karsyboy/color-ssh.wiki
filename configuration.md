# Configuration

## Config File Discovery

`cossh` searches for config files in this order:

1. `~/.color-ssh/[profile].cossh-config.yaml`
2. `~/[profile].cossh-config.yaml`
3. `./[profile].cossh-config.yaml`

Without `-P/--profile`, the filename is `cossh-config.yaml`.

If no default config exists, `cossh` creates `~/.color-ssh/cossh-config.yaml`.

## Profile Name Rules

Profile names allow:

- letters
- numbers
- `_`
- `-`

Example:

```bash
cossh -P network ssh prod-fw
```

## Top-Level Schema

```yaml
settings: {}
auth_settings: {}
interactive_settings: {}
palette: {}
rules: []
```

Unknown top-level keys are rejected.

## `settings`

- `show_title` (default: `true`)
- `debug_mode` (default: `false`)
- `ssh_logging` (default: `false`)
- `remove_secrets` (optional list of regex patterns)

## `auth_settings`

- `unlock_idle_timeout_seconds` (default: `900`)
- `unlock_absolute_timeout_seconds` (default: `28800`)
- `direct_password_autologin` (default: `true`)
- `tui_password_autologin` (default: `true`)

## `interactive_settings`

- `history_buffer` (default: `1000`)
- `host_tree_uncollapsed` (default: `false`)
- `info_view` (default: `true`)
- `host_view_size` (clamped `10..70`, default `25`)
- `info_view_size` (clamped `10..80`, default `40`)
- `allow_remote_clipboard_write` (default `false`)
- `remote_clipboard_max_bytes` (clamped `64..1048576`, default `4096`)

## `palette` and `rules`

- `palette` maps color names to hex values (`#RRGGBB`).
- Each rule uses `regex`, `color`, optional `description`, optional `bg_color`.
- Invalid regex patterns are skipped at load time.
- Missing palette references fall back to reset styling.

## Hot Reload

`cossh` watches the active config directory and reloads when the active config file is created or modified.

On reload:

- compiled highlight rules are replaced
- compiled secret redaction patterns are replaced
- config version is incremented
- a reload status line is printed

If reload fails, runtime keeps the previous valid config.
