Every setting in a server's `concord-server.toml` and a hub's `grapevine-hub.toml`.

**Where the files are:**
- Each file sits in its program's folder (with Docker, in `server-data/` and `hub-data/`).
- The setup wizard writes it the first time the program runs. The installer writes it for you, and **Ctrl+U → C** in the client goes through the installer's questions again, changing only the settings they cover.

**Editing by hand:** stop the program, edit the file, and start it again. Settings are read once, when it starts.

## The server: `concord-server.toml`

### Basics

| Setting | Default | What it does |
| --- | --- | --- |
| `host` | `"0.0.0.0"` | The address to listen on. `0.0.0.0` is every network interface; `127.0.0.1` is this computer only (for a server behind a proxy on the same machine). |
| `port` | `8080` | The port to listen on |
| `server_name` | `"Concord Server"` | The server's name when it's created, and its name on the Grapevine and in emails. **Changing it later renames the Grapevine listing and emails, but not the name members already see.** |
| `database_path` | `"concord.db"` | The SQLite database, relative to the server's folder |
| `plugins_dir` | `"Plugins"` | Where plugins are installed. Their saved data goes in `PluginData/` next to it. |
| `admin_email` | (none) | The account with this email is made an admin, once its email is verified (on servers that send email). The first account created is the owner either way. |
| `real_ip_header` | (none) | The header a proxy puts each visitor's address in, such as `"CF-Connecting-IP"`. Only set it when the server can be reached **only** through that proxy. See [[Behind a Proxy]]. |
| `max_connections` | `1000` | Shown on the server's dashboard. It isn't a hard limit. |
| `debug` | `false` | More detailed logging (the same as `--debug`) |
| `terms_accepted` | | Set by the setup wizard when you accept the server terms |

### `[message_pruning]`

Deletes old messages, following the retention rules set in **Server Settings → Messages** (see [[Moderation]]).

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Run the automatic pruning |
| `interval_hours` | `24` | How often |

With no retention rules set, pruning deletes nothing.

### `[grapevine]`

Lists the server on a Grapevine hub, the public server directory. See [[The Grapevine]].

| Setting | Default | What it does |
| --- | --- | --- |
| `enabled` | `false` | List the server |
| `hub_url` | | The hub, e.g. `"https://grapevine.concordchat.cc"` (the official one) |
| `public_host` | | The address people reach the server at: a domain name or public IP. Needed when `host` is `0.0.0.0` or a private address. |
| `public_port` | `0` (= `port`) | The port people reach it on. `443` means it's reached over https, behind a TLS proxy. |
| `description` | | One line about the server |
| `category` | | Such as `"Gaming"`, `"Technology"`, `"Art"`, `"Tabletop"`, `"General"` |
| `tags` | `[]` | Words people search by, e.g. `["friendly", "english"]` |
| `max_members` | `1000` | Shown on the listing |
| `heartbeat_interval_seconds` | `30` | How often the server tells the hub it's up and how many people are on |
| `server_id`, `registration_secret` | | Written by the server when it registers. **Don't edit them.** |

### `[mail]`

Optional outgoing email, for sign-up codes and password resets. See [[Mail and Accounts]].

| Setting | Default | What it does |
| --- | --- | --- |
| `smtp_host` | | Your mail provider's SMTP server |
| `smtp_port` | 587 (`starttls`), 465 (`tls`) | Its port |
| `security` | `"starttls"` | `"starttls"`, `"tls"` (usually port 465), or `"none"` (only for a mail relay on the same machine) |
| `smtp_username`, `smtp_password` | | The login. With Gmail and similar, use an app password. |
| `from` | | The sender, e.g. `"Concord <you@example.com>"` |
| `require_verification` | `true` | New accounts confirm their email before they can sign in. `false` keeps password resets, but never holds up sign-in. |

This file then holds a password: keep it readable only by the account the server runs as.

### `[voice]`

How voice calls get through difficult networks. See [[Voice Across Networks]].

| Setting | What it does |
| --- | --- |
| `stun_urls` | STUN servers, which help people connect directly. Default: Google's public one. |
| `turn_urls`, `turn_username`, `turn_password` | A TURN relay with a fixed login |
| `turn_urls`, `turn_secret` | Your own coturn relay, with `use-auth-secret` |
| `cloudflare_turn_key_id`, `cloudflare_turn_token` | Cloudflare's TURN service |

Use at most one of the three TURN options.

### A complete example

```toml
host = "0.0.0.0"
port = 8080
server_name = "The Vineyard"
database_path = "concord.db"
plugins_dir = "Plugins"
admin_email = "you@example.com"

[message_pruning]
enabled = true
interval_hours = 24

[grapevine]
enabled = true
hub_url = "https://grapevine.concordchat.cc"
public_host = "chat.example.com"
public_port = 443
description = "Board games and bad puns"
category = "Tabletop"
tags = ["friendly", "games"]

[mail]
smtp_host = "smtp.example.com"
smtp_port = 587
smtp_username = "concord@example.com"
smtp_password = "an app password"
from = "The Vineyard <concord@example.com>"

[voice]
cloudflare_turn_key_id = "..."
cloudflare_turn_token = "..."
```

### Command-line flags

| Flag | What it does |
| --- | --- |
| `--reconfigure` | Run the setup wizard again |
| `--dashboard` | A live dashboard in place of the log |
| `--hybrid` | The dashboard and the log, side by side |
| `--debug` | More detailed logging |
| `--test-mail <address>` | Send a test email with the `[mail]` settings, then exit |
| `--reset-password <email>` | Give that account a temporary password and sign it out everywhere, then exit |

## The hub: `grapevine-hub.toml`

| Setting | Default | What it does |
| --- | --- | --- |
| `host` | `"0.0.0.0"` | The address to listen on |
| `port` | `7777` | The port to listen on |
| `hub_name` | `"Grapevine Hub"` | The hub's name, shown in clients' hub tabs |
| `database_path` | `"grapevine.db"` | The hub's database |
| `heartbeat_timeout_seconds` | `90` | How long a server can go quiet before it's shown offline |
| `federation_sync_minutes` | `5` | How often to fetch listings from peer hubs |
| `public_url` | (none) | The address other hubs reach this one at, e.g. `"https://hub.example.com"`. When set, the hub announces itself to its peers, so they add it back and share its listings. |
| `accept_peer_announcements` | `true` | Let other hubs add themselves as peers (once they answer at a public address) |
| `admin_token` | (none) | A secret for the hub's admin requests (adding or blocking hubs). Without it, those are turned off. |
| `real_ip_header` | (none) | As for the server: only behind a proxy that's the only way in |
| `debug` | `false` | More detailed logging |

Peer hubs are listed like this:

```toml
[[peer_hubs]]
name = "Concord Official"
url = "https://grapevine.concordchat.cc"
```

**Hub flags:** `--setup` runs the setup wizard again; `--dashboard` shows live stats, the listed servers and recent activity.
