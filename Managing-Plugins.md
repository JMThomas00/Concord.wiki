Plugins are separate programs your server runs alongside itself. They add channels with games, boards and bots. Installing, updating and removing them happens from inside Concord, with no restart and no files to edit.

You need to be the owner, or have the **Manage Plugins** permission.

> **Only install plugins you trust.** A plugin is a program running on your server's computer with the server's own access. Concord limits what it's given (below), but it can't make an untrustworthy program safe.

## The Plugins page

**Ctrl+B → Plugins** lists every plugin installed, its version and whether it's running.

![Server Settings → Plugins](images/server-plugins.png)

| Key | What it does |
| --- | --- |
| **I** | Install a plugin |
| **U** | Update the selected plugin |
| **R** | Restart it |
| **T** | Turn it on or off |
| **X** | Uninstall it (press twice) |
| **S** | Rescan the Plugins folder, for plugins copied in by hand |
| **M** | Adopt an older hand-copied persona as an instance (below) |
| **Enter** | The plugin's page: its settings, instances and channels |

Every change shows up for everyone straight away: a newly installed plugin's channel types are offered at once, with nobody needing to reconnect.

## Installing

Press **I** and type where the plugin comes from. Usually that's just its GitHub repository:

```text
JMThomas00/concord-chess
```

Concord also understands:
- the repo's full GitHub address, or any page in it (its Releases page, a file);
- a particular release's page (`…/releases/tag/v0.2.1`), for that version;
- a direct link to a release file, or to any `.zip` on an `https` address.

Concord then:
1. picks the zip built for your server's system (Linux, macOS or Windows; Intel or ARM);
2. **checks it**, with the checksum GitHub publishes for each release file, or a `.sha256` file next to the download, or failing both, by downloading only over `https`. The result says which check was used;
3. unpacks it, checks its manifest, and starts it.

Then create a channel of the plugin's type: **Ctrl+B → Channels → C**, or **+ New channel** on the plugin's page.

## Settings

Press **Enter** on a plugin for its page:
- **Settings:** the plugin's own options, as a form. Concord checks every value before saving, and marks any it can't accept.
- **Channels:** every channel using the plugin. **Enter** edits one, and **+ New channel** makes another.

Settings for a single channel (a game's seating mode, a bot's persona) sit behind **Configure…** on that channel's create or edit form.

**Secrets** (API keys, passwords) are stored encrypted, with `plugin-secrets.key` in the server's folder. Admins only see whether a secret is set; the plugin receives its value. Back the key up with the database: without it, the secrets can't be read.

## Updating

Select the plugin and press **U**, then **Enter**: with nothing typed, Concord updates from where the plugin says it comes from. You can also type a source, as for installing.

Concord keeps the current version aside, swaps in the new one and starts it. **If the new version doesn't start within about 20 seconds, Concord puts the old one back** and starts it again. The failed version is kept in `Plugins/.backup/` for a look.

## Uninstalling

**X**, twice. Only the plugin's program goes: what it saved (game records, boards), its account and its channels are kept, so reinstalling picks up where it left off. Delete its channels yourself if you don't want them.

## Instances: several copies of one plugin

Some plugins can run as several named copies of one install: AI personas such as Mynah's "Alice" and "Burt", for example. Each instance has its own name, account, settings, channels and saved data, and they all update together.

On the plugin's page:
- **+ Add instance** makes one;
- **N** renames it (its account is renamed too);
- **R** restarts it, and **T** turns it on or off;
- **X** (twice) removes it, keeping its account, settings and channels.

**Adopting:** if you made personas the old way, by copying a plugin's folder under a new ID, select the copy in the list and press **M**. It becomes an instance of the original, keeping its account, channels and settings.

## Bots that answer mentions

A chat bot can answer in channels it doesn't own, when someone @mentions it. Plugins that support it have three settings:
- **mention enabled:** on or off;
- **trigger:** the name to @mention (the plugin's own name, if empty);
- **channels:** where it listens (everywhere, if empty).

Owning channels and answering mentions combine, so a bot can be dedicated to its own channels, mention-only, or both.

## Installing by hand

Each plugin is a folder in the server's `Plugins/` folder, holding its program and a `plugin.toml`:

```text
Plugins/
  concord-chess/
    plugin.toml
    concord-chess        (concord-chess.exe on Windows)
    client/              (pictures and sounds, if it has any)
```

Copy a plugin's folder in (from a release zip), then press **S** on the Plugins page to pick it up. Folders starting with a dot (`.staging`, `.backup`) are Concord's own working space.

## What Concord gives a plugin

- **An account of its own** (a service account), which it signs in with, the way a person would. Its messages appear under the plugin's name.
- **Only the channels it owns:** it can't draw in or post as anyone in other channels.
- **A trimmed environment:** a plugin starts with only a short list of the server's environment variables (paths, locale, temp folders, certificates, proxies), plus anything its manifest asks for. Your server's secrets in its environment stay out of reach.
- **A data folder:** `PluginData/<id>/` next to the Plugins folder, kept across updates and reinstalls.
- **Restarts:** a plugin that crashes is restarted, waiting longer each time.

To build your own, see [[Plugin Quick Start]].
