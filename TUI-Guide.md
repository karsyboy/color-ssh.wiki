# TUI Guide

This guide explains how to use the interactive TUI (session manager) in `color-ssh` (`cossh`) as an end user.

## Start the TUI

Use one of these commands:

```bash
cossh
cossh -d
cossh -dd
```

Notes:

- `cossh` starts the interactive session manager.
- `cossh -d` also starts the session manager, with safe debug logging enabled.
- `cossh -dd` starts the session manager with raw debug logging enabled for troubleshooting regex/highlighting issues.
- If you run the SSH subcommand (for example `cossh ssh user@host`), `cossh` runs direct connection mode instead of opening the TUI.
- Raw debug logging may capture terminal content, CLI arguments, and secrets in `~/.color-ssh/logs/cossh.log`.

## Understand the Layout

The TUI has these areas:

- Host panel (left): inventory host tree and optional host info pane.
- Main pane (right): host details (when no tabs are open) or terminal tabs (when sessions are open).
- Tab bar: appears at the top of the main pane when tabs are open.
- Status bar (bottom): active context and key hints.

Focus matters:

- Manager focus: keys control host tree and manager UI.
- Terminal focus: keys mostly go to the active SSH terminal tab.

Switch focus:

- `Shift+Tab`: toggle between manager and terminal focus (when tabs exist).

## Host Manager Basics

Typical flow:

1. Use arrow keys to select a host or folder.
2. Press `Enter` on a host to open it in a new tab.
3. Press `Shift+Tab` to move focus to the terminal tab.

Manager keybindings:

| Key | Action |
| --- | --- |
| `Up` / `Down` | Move selection |
| `PageUp` / `PageDown` | Move by page |
| `Home` / `End` | Jump to top/bottom |
| `Left` | Collapse selected folder |
| `Right` | Expand selected folder |
| `Enter` | Toggle folder, or open selected host |
| `c` | Collapse/expand all folders (when no filter is active) |
| `i` | Toggle host info pane |
| `q` | Open Quick Connect modal |
| `v` | Unlock the shared password vault, or view its status if already unlocked |
| `/` / `Ctrl+F` | Start host search mode |
| `n` | Create a new host entry |
| `Ctrl+N` | Create a new folder |
| `e` | Edit selected host |
| `Ctrl+C` | Duplicate selected host |
| `Ctrl+X` | Move selected host to a folder |
| `Ctrl+R` | Rename selected folder |
| `Ctrl+D` | Delete selected host or folder |
| `Ctrl+Left` / `Ctrl+Right` | Resize host panel width |
| `Shift+Tab` | Switch focus to terminal tabs |
| `Ctrl+Q` | Quit TUI |

Filter clearing:

- In manager mode, `Ctrl+C` clears the current host filter if one exists.

## Host Search Mode

Enter host search from manager focus with `/` or `Ctrl+F`.

Host search keys:

| Key | Action |
| --- | --- |
| `Type text` | Update filter |
| `Backspace` | Delete one character |
| `Enter` | Exit search mode and keep current filter |
| `Esc` | Exit search mode and clear filter |
| `Ctrl+C` | Exit search mode and clear filter |

Search behavior:

- Matches inventory `name`, `host`, and `user`.
- Matching is case-insensitive.
- Uses strict contiguous matching first; falls back to fuzzy matching if needed.
- Matching folders auto-expand during search.

## Inventory Editing

The TUI can edit `~/.color-ssh/cossh-inventory.yaml` and included inventory files.

Host actions:

| Key | Action |
| --- | --- |
| `n` | Create host |
| `e` | Edit selected host |
| `Ctrl+C` | Duplicate selected host as `<name> (copy)` |
| `Ctrl+X` | Move selected host to another folder |
| `Ctrl+D` | Delete selected host after confirmation |

Folder actions:

| Key | Action |
| --- | --- |
| `Ctrl+N` | Create folder under the selected folder or host folder |
| `Ctrl+R` | Rename selected folder or move it to another parent |
| `Ctrl+D` | Delete selected folder after confirmation |

Right-click also opens a context menu:

- Host rows: edit, duplicate, move, delete, connect.
- Folder rows: new entry, new folder, rename folder, delete folder.
- Empty host panel space: new entry or new folder.

## Host Editor

Host editors open as tabs. They use the same tab bar as terminal sessions.

Sections:

- Basic: name, description, protocol, host, user, port.
- Authentication: profile, vault pass, identity file, identities only.
- Proxy & Forwarding: proxy jump, proxy command, forward agent, local/remote forwards.
- Advanced SSH: raw `ssh_options`.
- RDP: domain and extra FreeRDP args.
- Placement: folder path for new entries.

Editor keys:

| Key | Action |
| --- | --- |
| `Tab` / `Down` | Next field |
| `Shift+Tab` / `Up` | Previous field |
| `Enter` | Toggle/cycle selected field, open folder picker, or save |
| `Space` | Toggle collapsible sections and tri-state fields |
| `Left` / `Right` | Move cursor or cycle protocol/profile/vault choices |
| `Ctrl+A` | Select all text in the current text field |
| `Ctrl+E` | Move to end of the current text field |
| `Ctrl+D` | Delete entry in edit mode |
| `Esc` | Cancel and close editor |

Notes:

- Switching protocol updates the default port (`22` for SSH, `3389` for RDP) unless you already typed a custom port.
- List/map fields accept YAML-compatible values, such as `["~/.ssh/id_ed25519"]` or `{StrictHostKeyChecking: ask}`.
- Saving an existing host updates known fields and preserves unknown custom keys.
- Selecting profile `default` removes the `profile` key from the saved host.

## Terminal Tabs

After opening a host, a tab appears in the main pane. Host editor tabs can appear in the same tab bar.

Terminal/tab keybindings:

| Key | Action |
| --- | --- |
| `Shift+Tab` | Move focus back to manager |
| `Alt+Left` / `Alt+Right` | Switch active tab |
| `Ctrl+Left` / `Ctrl+Right` | Move tab left/right (reorder) |
| `Ctrl+W` | Close current tab |
| `Ctrl+B` | Show/hide host panel |
| `Shift+PageUp` / `Shift+PageDown` | Scroll terminal scrollback |
| `Ctrl+F` | Start terminal search mode (unless remote app mouse mode captures it) |
| `Alt+C` | Copy current selection to clipboard |
| `Enter` | Reconnect if session exited; otherwise send Enter to terminal |
| `Ctrl+O` | Exit TUI and open current host in direct `cossh` mode |

Behavior notes:

- Most keys are forwarded to the remote SSH session while terminal has focus.
- When you type in terminal focus, scrollback view resets to live output.
- `Ctrl+Q` does not quit from terminal focus. Use `Shift+Tab`, then `Ctrl+Q`.

## Terminal Search Mode

Enter terminal search with `Ctrl+F` in terminal focus.

Terminal search keys:

| Key | Action |
| --- | --- |
| `Type text` | Update search query |
| `Backspace` | Delete one character |
| `Enter` / `Down` | Next match |
| `Up` | Previous match |
| `Esc` | Clear and exit terminal search |

Search behavior:

- Literal, case-insensitive search over terminal buffer.
- All matches are highlighted.
- Current match is highlighted separately and the viewport jumps to it.

## Quick Connect Modal

Open Quick Connect with `q` from manager focus.

Quick Connect starts in SSH mode. Change `Protocol` to switch between SSH and RDP.

SSH fields:

- `User` (optional)
- `Host` (required)
- `Profile` (from discovered config profiles)
- `SSH Logging`

RDP fields:

- `User` (required)
- `Host` (required)
- `Port` (optional)
- `Domain` (optional)
- `Password` (optional)

Quick Connect keys:

| Key | Action |
| --- | --- |
| `Tab` / `Down` | Next field |
| `Shift+Tab` / `Up` | Previous field |
| `Left` / `Right` | Change protocol/profile or move within text |
| `Space` | Toggle protocol or SSH logging when selected |
| `Enter` | Field-dependent action (toggle/cycle/submit) |
| `Esc` | Cancel and close modal |

Notes:

- Host is always required.
- RDP requires `User`.
- Profile list is discovered from config filenames like `*.cossh-config.yaml` in the active config directory.
- `default` profile means no `-P` is passed.
- SSH profile and logging options do not apply to RDP quick connects.
- For RDP, leave `Password` blank to use the FreeRDP password prompt.

## RDP Credentials Modal

When an RDP host is opened from the TUI, `cossh` may ask for launch-time credentials.

The modal opens when:

- the RDP host has no username, or
- there is no unlocked vault password available for the launch.

Fields:

- `User` (required)
- `Domain` (optional)
- `Port` (optional)
- `Password` (optional)

Leave `Password` blank to continue with the unlocked vault entry when one is available, or with the FreeRDP password prompt otherwise.

## Mouse Controls

Host panel:

- Click a row to select.
- Click a folder to expand/collapse.
- Double-click a host to open a tab.
- Right-click a host, folder, or empty area to open the context menu.
- Mouse wheel over host list moves selection.
- Drag host list scrollbar thumb to scroll long lists.
- Drag vertical divider between host panel and main pane to resize width.
- Drag horizontal divider above info pane to resize info pane height.

Tab bar:

- Click tab title to focus tab.
- Click `x` on a tab to close it.
- Drag a tab title to reorder tabs.
- Click overflow markers (`<` / `>`) to scroll tab strip.
- Mouse wheel over tab bar switches tabs.

Terminal pane:

- Drag to select text.
- Right-click to copy the current selection to clipboard (selection is then cleared).
- Mouse wheel scrolls scrollback when local mouse handling is active.
- If the remote app enables mouse reporting (for example full-screen TUIs), mouse events go to the remote app.
- In remote mouse mode, hold `Shift` (or `Alt`) while dragging to force local text selection.

## Related Setup Docs

This guide focuses on interactive behavior and keybindings. For setup details:

- Inventory format and includes: [Inventory System](https://github.com/karsyboy/color-ssh/wiki/Inventory-System)
- TUI-related config keys: [Configuration](https://github.com/karsyboy/color-ssh/wiki/Configuration)
- First-run flow and minimal examples: [Getting Started](https://github.com/karsyboy/color-ssh/wiki/Getting-Started)
- Vault and command reference: [CLI Usage](https://github.com/karsyboy/color-ssh/wiki/CLI-Usage)
