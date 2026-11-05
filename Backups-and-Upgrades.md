Keeping a copy of your server, and moving it to new versions safely.

## Built-in backups (v0.2.0)

Since v0.2.0 the server backs itself up, **encrypted**:

- **Every 24 hours** by default (`[backups] every_hours`; `0` turns it off), starting ten minutes after it starts.
- **Whenever an administrator asks:** **Server Settings → About → B**.

Each backup is one file in `backups/` beside the database, `concord-backup-<date>.tar.gz.age`. It holds the database, the settings file, `plugin-secrets.key`, `PluginData/`, and the server's Tor address and access keys if it has them. The newest ten are kept.

**The backup key.** Backups are encrypted with [age](https://age-encryption.org) to the server's **backup key**, `backup.key` beside the database, made with the first backup. It's never put inside a backup and never written to the log.
- Administrators see it on **Server Settings → About → K** (**C** copies it). `concord-server --backup-key` prints it.
- **Keep a copy somewhere other than the server.** Without it, the backups can't be opened. With it, anyone can open them.

**Copying backups off the server** is still up to you: `rclone`, `rsync` or a cloud folder can take `backups/` as it is, since the files are already encrypted.

## The database key (v0.2.0)

New servers keep their **database encrypted** on disk. The server reads the key from a file when it starts:

| Installed with | The key is at |
| --- | --- |
| **The installer** | `~/.concord/keys/concord-database.key`, outside the server's folder |
| **Docker** | `server-secrets/concord-database.key`, a folder beside `server-data/` |
| **By hand** | `concord-database.key` beside `concord-server.toml` (or `[database] key_file`) |

**Back the key up separately, and keep it safe.** Without it the database can't be read, not even by you. Server Settings → About shows whether the database is encrypted and, to administrators, where the key is.

**A passphrase instead of a file:** `[database] ask_passphrase = true` has the server ask for a passphrase every time it starts (twice when it makes a new database). A seized machine that's switched off is then unreadable, but the server can't restart by itself after a crash, a reboot or an update. [[What Concord Protects]] explains the difference.

**Encrypting an existing server.** Servers from before v0.2.0 keep working unencrypted until you convert them:

```sh
# stop the server first
concord-server --encrypt-database
```

It writes an encrypted copy, checks it holds every message, keeps the original as `concord.db.unencrypted-<date>`, and makes the key. Start the server, check everything's there, then **delete the unencrypted original**. `--decrypt-database` turns it back. With Docker, run them in a one-off container with the same folders the compose file mounts.

## What to back up

The built-in backups cover the server's data. Keep these too, somewhere else:

| File | What it is |
| --- | --- |
| `backup.key` | Opens the backups |
| The database key (above) | Opens the database |
| `Plugins/` | The installed plugins (they can be installed again from their source) |

A hub has its own `grapevine.db` and `grapevine-hub.toml`, which aren't encrypted or backed up automatically.

Treat backups and keys like the server itself: together they hold password hashes, email addresses and messages.

## Restoring

**Unpack the backup** with the backup key:

```sh
concord-server --open-backup backups/concord-backup-20261105-162203.tar.gz.age --to restored --key backup.key
```

`--key` takes the key file or the key itself (`AGE-SECRET-KEY-…`); without it, the server's own `backup.key` is used. The `age` tool works too: `age -d -i backup.key concord-backup-….tar.gz.age | tar xz`.

Then:
1. Stop the server.
2. Put the files back in its folder: `concord.db`, `concord-server.toml`, `plugin-secrets.key`, `PluginData/`, and `tor/` if the server is on Tor. Remove any old `concord.db-wal` and `concord.db-shm` first.
3. With Docker, make sure the files belong to the container's user: `sudo chown -R 10001:10001 server-data`.
4. Start the server. Members' clients reconnect by themselves.

**The restored database is unencrypted.** Inside the (encrypted) backup, the database is a plain copy, so it opens on any server. To encrypt it again: stop the server, move the old database key file aside, run `concord-server --encrypt-database` (which makes a new key), and start it. Server Settings → About says *not encrypted* until you do.

## Backups from before v0.2.0

Servers before v0.2.0 had no encrypted backups. **Back up now** wrote an unencrypted folder, and a copy could be taken with SQLite's own backup while the server ran:

```sh
sqlite3 concord.db ".backup '/backups/concord.db'"
```

That doesn't work on an **encrypted** database: the `sqlite3` tool can't read it. Use the built-in backups instead. Old unencrypted backup folders still count towards the ten kept, and About marks them *not encrypted*.

## Upgrading the server

New versions are on the [Releases](https://github.com/JMThomas00/Concord/releases) page.

| Installed with | Upgrade by |
| --- | --- |
| **The installer** | **Ctrl+U → U** on the client's login screen (it updates everything the installer put on that computer, server included), or running the one-liner again |
| **Docker** | `git pull`, `docker compose build`, `docker compose up -d` in the repo |
| **By hand** | Stopping the server, replacing `concord-server` with the new one, and starting it |

Upgrades keep your settings and data. A new version brings any database changes it needs with it, applied automatically when it starts.

**Before upgrading:**
- **Back up first** (**B** on About). Upgrading to v0.2.0 also changes how message times are stored; the server converts them by itself when it starts. Database changes go one way: an older version may not run on a database a newer one has upgraded.
- **Read the release notes** for anything to do by hand.
- **Plan for the clients:** new features sometimes need everyone on a current client (voice in particular: older clients can't play newer audio). People update with **Ctrl+U** on their login screen.

## Upgrading plugins

Plugins update on their own schedule, from inside Concord: **Ctrl+B → Plugins**, select one, **U**, **Enter**. If the new version won't start, Concord puts the old one back. See [[Managing Plugins]].

## Moving to another computer

Back up as above, install the server on the new machine (the installer, Docker, or by hand), stop it, restore the files into its folder, and start it. Take the backup key with you to open the backup. A server on Tor keeps its `.onion` address as long as you restore `tor/`. If its address changes, tell your members (or update `public_host` for the Grapevine). Their saved logins carry over, since the accounts come with the database.
