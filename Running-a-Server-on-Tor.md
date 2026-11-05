*New in v0.2.0.*

Give your server a `.onion` address: reachable through [Tor](https://www.torproject.org) from anywhere, without revealing where it is, with no port forwarding, domain or certificate. It works behind a home router, and even on a laptop.

Read [[What Concord Protects]] before relying on it. Tor hides the server's location; it doesn't hide anything from you, the admin, and it doesn't stop members identifying each other by what they write.

## Turning it on

**With the installer:** answer **"Reach it over Tor too?"**:

| Answer | What it means |
| --- | --- |
| **No, just the normal address** | No Tor |
| **Both: Tor and the normal address** | An onion address as well |
| **Tor only: nothing else can reach it** | The server listens on `127.0.0.1` only, so Tor is the only way in |

The installer installs tor if it isn't there (apt, dnf, pacman, zypper or Homebrew; on Windows it points you to the Tor Expert Bundle).

**By hand:** install tor (see [[Using Tor]]), add this to `concord-server.toml`, and restart:

```toml
[tor]
enabled = true
# only = false        # true: reachable through Tor and nothing else
# client_auth = true  # false: anyone who learns the address can reach it
# grapevine = false   # true: list the normal address on the Grapevine anyway
# tor_path = "/usr/bin/tor"
```

**With Docker:** the image includes tor. Add the `[tor]` section to `server-data/concord-server.toml` and `docker compose restart server`. For Tor only, also remove the `ports:` mapping from the server (or your override file), since nothing outside should reach it.

The server runs tor itself, with its own settings in a `tor/` folder beside the database. A tor service already running on the machine is left alone.

## Your onion address

**Server Settings → About** shows the address once tor has started, and whether it's connected to the Tor network yet (the first time takes a minute or two). It looks like `culoz25z…u3qd.onion:8080`.

The address comes from a key in `tor/onion/`. Keep it: a restored backup keeps the same address. **Whoever has that key can pretend to be your server**, so treat it like the database.

## The access key

With `client_auth` on (the default), Tor publishes your server's details encrypted to an **access key**. Without the key, nobody can find the server, even knowing its address: no scanning, no probing, no guessing.

- **Invites carry it.** `/invite` and **Invite People** show a Tor invite ending in `#` and the key, and **O** copies it. Emailed invites include it too (the only invite in the email if the server is Tor only).
- **Members get it when they sign in**, so someone who joined the normal way can switch to Tor (**O** in their Manage Servers).
- **One key for everyone.** It keeps out people who were never invited; bans and kicks still work at sign-in, as on any server.

**If an invite leaks**, make a new key: **Server Settings → About → T**, twice. Members online get it straight away, the rest when they next sign in, and the old key keeps working for a week while they do. After that, the old key stops working.

## The Grapevine

A server with an onion address isn't listed on the Grapevine, since a listing would tell the world it exists. Set `grapevine = true` to list its **normal** address anyway. The onion address is never listed, and a Tor-only server can't be.

## What members notice

Over Tor, voice is off and files go through your server instead of computer to computer (see [[Using Tor]]). Relayed files pass through without being stored, but they do use your server's bandwidth.

## Backups

Backups include `tor/onion/` (the address) and `tor/access.json` (the access keys), so a restored server keeps its address and members keep their keys. See [[Backups and Upgrades]].
