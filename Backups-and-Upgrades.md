Keeping a copy of your server, and moving it to new versions safely.

## What to back up

Everything is in the server's folder (with Docker, `server-data/`):

| File | What it is |
| --- | --- |
| `concord.db` (with `concord.db-wal` and `concord.db-shm` while it runs) | The database: accounts, channels, roles, messages, game records |
| `concord-server.toml` | The settings, including mail and relay passwords |
| `plugin-secrets.key` | The key to plugins' stored secrets. Without it, those secrets can't be read. |
| `Plugins/` | The installed plugins |
| `PluginData/` | What plugins have saved: game records, boards, and so on |

A hub has its own `grapevine.db` and `grapevine-hub.toml`.

Keep backups somewhere other than the server's own disk, and treat them like the server itself: they hold password hashes, email addresses and messages.

## Backing up while it runs

The database is SQLite in WAL mode, so copying `concord.db` while the server is writing can catch it half-way. Two safe ways:

**Stop, copy, start.** The simplest:

```sh
docker compose stop server      # or stop the service the installer set up
cp -a server-data /backups/concord-$(date +%F)
docker compose start server
```

**Or use SQLite's own backup, with no downtime.** `sqlite3`'s `.backup` makes a consistent copy while the server runs. Install the `sqlite3` command line tool (`apt install sqlite3`), then:

```sh
#!/bin/sh
# Nightly Concord backup. Run from cron, e.g.:  30 4 * * *  /usr/local/bin/concord-backup
set -e
src=/opt/concord/server-data           # the server's folder
dst=/backups/concord/$(date -u +%F)
mkdir -p "$dst"

sqlite3 "$src/concord.db" ".backup '$dst/concord.db'"
cp "$src/concord-server.toml" "$src/plugin-secrets.key" "$dst/"
tar czf "$dst/plugins.tar.gz" -C "$src" --exclude='Plugins/.staging' Plugins PluginData
gzip "$dst/concord.db"

# keep two weeks
find /backups/concord -mindepth 1 -maxdepth 1 -type d -mtime +14 -exec rm -rf {} +
```

The official server runs a script like this every night, and also copies each night's backup to off-site storage (Cloudflare R2, with `rclone`). Some plugins keep SQLite databases of their own in `PluginData/`: back those up with `.backup` too, if you rely on them.

## Restoring

1. Stop the server.
2. Put the files back in its folder: `concord.db` (unzipped), `concord-server.toml`, `plugin-secrets.key`, `Plugins/` and `PluginData/`. Remove any old `concord.db-wal` and `concord.db-shm` first.
3. With Docker, make sure the files belong to the container's user: `sudo chown -R 10001:10001 server-data`.
4. Start the server.

Members' clients reconnect by themselves.

## Upgrading the server

New versions are on the [Releases](https://github.com/JMThomas00/Concord/releases) page.

| Installed with | Upgrade by |
| --- | --- |
| **The installer** | **Ctrl+U → U** on the client's login screen (it updates everything the installer put on that computer, server included), or running the one-liner again |
| **Docker** | `git pull`, `docker compose build`, `docker compose up -d` in the repo |
| **By hand** | Stopping the server, replacing `concord-server` with the new one, and starting it |

Upgrades keep your settings and data. A new version brings any database changes it needs with it, applied automatically when it starts.

**Before upgrading:**
- **Back up first.** Database changes go one way: an older version may not run on a database a newer one has upgraded.
- **Read the release notes** for anything to do by hand.
- **Plan for the clients:** new features sometimes need everyone on a current client (voice in particular: older clients can't play newer audio). People update with **Ctrl+U** on their login screen.

## Upgrading plugins

Plugins update on their own schedule, from inside Concord: **Ctrl+B → Plugins**, select one, **U**, **Enter**. If the new version won't start, Concord puts the old one back. See [[Managing Plugins]].

## Moving to another computer

Back up as above, install the server on the new machine (the installer, Docker, or by hand), stop it, restore the files into its folder, and start it. If its address changes, tell your members (or update `public_host` for the Grapevine). Their saved logins carry over, since the accounts come with the database.
