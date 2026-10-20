`plugin.toml` is how Concord knows a plugin: what it's called, which program to start on each system, the channel types it adds, its settings, and its achievements. It sits at the top of the plugin's folder (and its release zip), next to the program.

Admins never edit it. Concord turns its settings into forms, so a plugin never needs settings screens of its own. The scaffolder (`concord-plugin new`, see [[Plugin Quick Start]]) writes one for you to start from.

## A complete example

```toml
[plugin]
id = "concord-dice"            # unique on the server; also the folder name. a-z, 0-9 and -
name = "Dice"                  # shown in Server Settings → Plugins
version = "0.1.0"              # release.go writes the git tag here
description = "Rolls dice."
author = "you"
source_url = "https://github.com/you/concord-dice"   # where U (update) looks, with nothing typed
# instances = true             # admins can run several named copies of this one install

[process]
restart_on_crash = true
max_restarts = 5               # crashes in a row before giving up
# restart_backoff_seconds = 2  # doubles after each crash, up to 60
# startup_timeout_seconds = 20 # an update that hasn't connected by then is rolled back
# [process.env]                # fixed, non-secret values only
# LOG_LEVEL = "info"

[process.entrypoint.linux]
bin = "concord-dice"
[process.entrypoint.darwin]
bin = "concord-dice"
[process.entrypoint.windows]
bin = "concord-dice.exe"
# args = ["--flag"]            # optional, per system

[[channel_kind]]
kind = "dice"                  # unique within the plugin
display_name = "Dice"          # the channel type admins pick
icon = "⚄"                     # shown in the channel list
remote_pane = false            # false: a chat channel; true: a pane the plugin draws

  [[channel_kind.create_field]]     # a per-channel setting
  key = "sides"
  label = "Default die"
  type = "select"
  options = ["6", "20", "100"]
  default = "6"
  help = "Used when someone types just !roll"

[[server_config_field]]             # a server-wide setting
key = "api_key"
label = "API key"
type = "secret"
help = "From your account page at example.com"
```

## `[plugin]`

| Field | What it is |
| --- | --- |
| `id` | The plugin's permanent identity. It names its folder, its data folder and its account, so **never change it**: a new ID is a different plugin. Lowercase letters, digits and `-`. |
| `name` | Its display name |
| `version` | Its version. The scaffolder's `release.go` writes the git tag in for you. |
| `description`, `author` | Shown to admins |
| `source_url` | Where it comes from. **U** (update) with nothing typed installs the latest release from here. |
| `instances` | `true` lets admins run several named copies of the one install (see [Instances](#instances)) |

## `[process]` and the entry points

| Field | Default | What it does |
| --- | --- | --- |
| `restart_on_crash` | | Restart the program if it exits |
| `max_restarts` | | How many crashes in a row before Concord stops trying |
| `restart_backoff_seconds` | `2` | The wait before a restart, doubling each time up to 60 seconds, and reset after a minute of running |
| `startup_timeout_seconds` | `20` | How long an updated version has to connect before Concord rolls back |
| `working_dir` | the plugin's folder | Where the program runs |
| `[process.env]` | | Fixed environment variables. A plugin gets only a few of the server's own (see below), so anything else it needs goes here. **Never put secrets here**: use a `secret` setting. |

`[process.entrypoint.<system>]` names the program to start on `linux`, `darwin` (macOS) and `windows`, relative to the plugin's folder, with optional `args`. Leave a system out if the plugin doesn't run there. An executable script works too, on Linux and macOS (see [[Other Languages]]).

**What the program is given:** Concord starts it with `CONCORD_WS_URL`, `CONCORD_PLUGIN_ID`, `CONCORD_PLUGIN_TOKEN` and `CONCORD_PLUGIN_DATA_DIR` set. From the server's own environment, only paths, locale, temporary folders, certificates and proxy settings are passed on.

## Channel types: `[[channel_kind]]`

Each `[[channel_kind]]` is a type of channel admins can create.

| Field | What it is |
| --- | --- |
| `kind` | Its ID, unique within the plugin |
| `display_name` | What admins pick when creating a channel |
| `icon` | The channel's icon in the list |
| `remote_pane` | `false`: a **chat channel**, whose messages are sent to the plugin. `true`: a **pane**, which the plugin draws, and whose viewers' keys are sent to it. |

A plugin can have several kinds: a game could offer a "table" kind and a "lobby" kind, say.

## Settings

Two kinds of setting, both written as a list of fields:

- `[[server_config_field]]`: **server-wide** settings, on the plugin's page in **Server Settings → Plugins**. They reach the plugin in `OnConfig`, when it connects and every time an admin saves.
- `[[channel_kind.create_field]]`: **per-channel** settings, set when a channel of that kind is created or edited, behind **Configure…** on the channel's form. They reach the plugin in `OnChannel`, in `PluginConfig`.

Every field has a `key`, a `label` and a `type`, and can have a `default`, `required = true`, and a one-line `help` under it (always write one). The types:

| `type` | The value the plugin gets | Notes |
| --- | --- | --- |
| `text` | the text | |
| `number` | a number, as text | checked to be a number |
| `boolean` | `"true"` or `"false"` | |
| `select` | one of `options` | |
| `channel_select` | a channel's ID | admins see and pick it as `#name` |
| `channel_multi_select` | channel IDs, separated by commas; `""` for none | a checklist of text channels |
| `secret` | the value, to the plugin only | **server settings only.** Stored encrypted; admins only see whether it's set. |

Concord checks values against the manifest before saving, and shows admins what's wrong with each field, so a plugin can rely on the type. It should still check the meaning (a sensible range) and fall back to its defaults.

Settings change while the plugin runs: keep the latest values, and use them for each event. Never read settings once at startup.

### Answering @mentions

A chat plugin can answer when it's @mentioned in channels it doesn't own. Declare three server settings with these keys, and Concord does the rest:

```toml
[[server_config_field]]
key = "mention_enabled"
label = "Answer @mentions in other channels"
type = "boolean"
default = "false"

[[server_config_field]]
key = "mention_trigger"
label = "Name to answer to"
type = "text"
help = "Empty: the plugin's own name"

[[server_config_field]]
key = "mention_channels"
label = "Channels to listen in"
type = "channel_multi_select"
help = "None ticked: every channel"
```

## Instances

With `[plugin] instances = true`, an admin can run several named copies of the one install: AI personas such as "Alice" and "Burt", for example. Each instance is its own process, with its own account (named after it), settings, channels and data folder, all from the same files.

Your code doesn't change: write the plugin as if it were the only copy. Use the name it's given (`info.Name` in `OnConfig`) wherever it refers to itself, such as its default @mention trigger.

## Achievements and leaderboards

Declare what members can unlock, and which stat ranks them:

```toml
[[achievement]]
id = "first_win"            # lowercase letters, digits, _ . - (48 at most)
name = "First Victory"      # 60 characters at most
description = "Win a game"  # 160 at most; shown as a hint while locked
tier = "bronze"             # optional: bronze, silver or gold (a medal)
icon = "🏆"                 # optional: shown when there's no tier
secret = false              # true: hidden until unlocked

[leaderboard]
stat = "wins"               # a stat your records send, ranked by its number
label = "Wins"
```

Up to 100 achievements. The plugin then sends each member's record (`Conn.SendRecord`); unlocks of undeclared IDs are ignored. Members see it all on **Settings → About → A**. Games on the table kit get this for free: paste `table.StandardAchievementsTOML` into the manifest (the game template does) and add your own (see [[Building a Game]]).

## Client code: `[client]`

Only for plugins that run code in viewers' Concord (see [[Client Code]]):

```toml
[client]
wasm = "client/plugin.wasm"
capabilities = ["pane", "storage", "server"]
publisher_key = "ed25519:..."
```

Pictures and sounds alone need no `[client]` section.

## What makes Concord refuse a manifest

- A missing `id`, `name` or `version`, or no entry point for the server's system.
- Two channel kinds with the same `kind`, or two fields with the same `key` in one list.
- An unknown field `type`, or a `secret` among a channel's settings (members can see channel settings).
- The entry point's program missing from the zip, or, on an update, a different `id`.
