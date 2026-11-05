A Concord server is one program, `concord-server`, with a settings file and a database in its own folder. It's light: a home PC, a Raspberry Pi or a small VPS runs it comfortably. This page sets one up with the installer. For containers, see [[Running a Server with Docker]].

## Choosing a setup

| Setup | Good for | How |
| --- | --- | --- |
| **The installer** | A PC or home server you use, a VPS with a desktop-style login | This page |
| **Docker** | A VPS or home lab that already runs containers | [[Running a Server with Docker]] |
| **By hand** | Anything else: download `concord-server`, run it once, answer its setup wizard | The [README](https://github.com/JMThomas00/Concord#running-a-server-by-hand) |

The official server, `server.concordchat.cc`, runs in Docker on a small VPS, behind a Cloudflare Tunnel.

## Installing with the installer

Run the same one-liner as for the client (see [[Installing]]), and pick **Server** (with or without the client) when it asks what to install. Then it asks:

1. **What's your server called?** People see this when they join. You can change it later.
2. **Which port should it listen on?** 8080 suits most people. The installer checks nothing else on the computer is using it.
3. **Your email, to make you its admin.** Optional. The first person to sign up becomes the owner anyway; the account with this email is also made an admin (once it's verified, if your server sends email).
4. **Connect your server to the Concord hub?** That lists it on the Grapevine, the public server directory. If you say yes, it also asks:
   - the address people use to reach your server (a domain name or your public IP, not `localhost`);
   - one line about it, what it's about (categories), and any tags of your own.

   Leave it off for a private server; people join it by address instead.
5. **When should your server run?**
   - **Always: in the background from when the computer starts.** Up for everyone, even before anyone signs in. Windows asks for permission once; macOS and Linux ask for your password once.
   - **While I'm signed in.** It starts when you sign in to the computer.
   - **Only when I start it myself.**

   Linux without systemd (WSL, for instance) offers the last one only.

After the review, the installer writes the server's settings, starts it, and checks it answers. On Windows in "always" mode it also adds a firewall rule for the port. The summary at the end shows the addresses people can use.

## Your first steps as owner

1. **Sign in first.** The **first account created on a new server becomes its owner**, so join it yourself before you share the address. The installer offers to add it to your client.
2. **Open Server Settings** with **Ctrl+B** while you're on your server.

![Server Settings](images/server-settings.png)

| Section | What it's for |
| --- | --- |
| **Channels** | Create, rename, reorder (**Shift+↑/↓**), move and delete channels and groups; per-channel permission overrides (**P**) |
| **Roles** | Create roles from presets (text, moderator, admin), set their permissions and order |
| **Members** | Everyone who's joined: roles, kick, ban, mute; filter (**F**) and search (**S**) |
| **Messages** | How long messages are kept, per server and per channel, and pruning |
| **Plugins** | Install, update and configure plugins (below) |
| **About** | The server's version and build |

Each section lists its keys at the bottom. **Tab** moves between the section list and its contents; **Esc** closes. Roles are explained in [[Roles and Permissions]], and members and messages in [[Moderation]].

3. **Invite people.** Give them the address and port, and tell them whether TLS is on (below). Or list the server on the Grapevine so anyone can find it.

## Letting people reach it

- **On your own network:** people use your computer's local address (like `192.168.1.20`) and the port, with TLS off. The installer's summary shows the address.
- **Across the internet, the simple way:** forward the port on your router to the server's computer, and give people your public IP or a domain name. Connections aren't encrypted this way.
- **Across the internet, with HTTPS:** put the server behind a reverse proxy that does TLS (Caddy, nginx, or a Cloudflare Tunnel, as the official server does). People then connect on port 443 with TLS on. Behind a proxy, tell the server which header carries each visitor's real address, so its rate limits and sign-in logs see the right one:

  ```toml
  real_ip_header = "CF-Connecting-IP"   # Cloudflare; "X-Forwarded-For" for most others
  ```

  Only set this when the server can be reached **only** through the proxy. Otherwise anyone could send the header and pretend to be someone else. Examples for Caddy, nginx and Cloudflare are in [[Behind a Proxy]].

- **Over Tor, with nothing to forward:** give the server a `.onion` address. It works behind any router, hides where the server is, and only people with an invite can find it. See [[Running a Server on Tor]].

## Adding plugins

Plugins add channels with games, boards or bots. You need to be the owner, or have the **Manage Plugins** permission.

![Server Settings → Plugins](images/server-plugins.png)

1. **Ctrl+B → Plugins**, then press **I** (install).
2. Type the plugin's GitHub repo, such as `JMThomas00/concord-chess`, and press **Enter**. Concord picks the build for your server's system, verifies it, and starts it, with no restart.
3. Create a channel of the plugin's type in **Channels** (**C**), or press **Enter** on the plugin for its page: its settings, and **+ New channel**.

Other keys in the list:
- **U** updates a plugin; a failed update rolls back by itself.
- **R** restarts it, **T** turns it on or off, and **X** (twice) uninstalls it.

> A plugin is a program your server runs with its own permissions. Only install plugins you trust.

Everything else about plugins (settings, instances, updates, installing by hand) is in [[Managing Plugins]].

The plugins made alongside Concord are tic-tac-toe, checkers, Tak, chess, Four in a Row, dominoes, Grape Race (a typing race), Reflex (a quick-draw game), Tukan (a kanban board) and Mynah (AI personas). They're all under [JMThomas00](https://github.com/JMThomas00?tab=repositories&q=concord).

## Settings file

The server's settings are in `concord-server.toml`, in its folder. The installer writes it, and **Ctrl+U → C** in the client goes through the questions again without touching anything else in the file. A typical one:

```toml
host = "0.0.0.0"
port = 8080
server_name = "My Concord"
database_path = "concord.db"
plugins_dir = "Plugins"
admin_email = "you@example.com"

[grapevine]                       # optional: list it on a hub
enabled = true
hub_url = "https://grapevine.concordchat.cc"
public_host = "chat.example.com"
public_port = 8080
description = "Board games and bad puns"
```

Optional sections add email (`[mail]`, for verification codes and password resets: see [[Mail and Accounts]]) and voice relays (`[voice]`, so calls work for people behind strict routers: see [[Voice Across Networks]]). The [[Configuration Reference]] covers every setting.

The folder also holds:
- `concord.db`: the database, with accounts, channels and messages;
- `Plugins/`: installed plugins;
- `PluginData/`: their saved data, kept when a plugin is updated or reinstalled;
- `plugin-secrets.key`: the key that encrypts plugin passwords and API keys.

Back these up together: see [[Backups and Upgrades]].

## Updating and removing

- **Update:** **Ctrl+U** on the client's login screen, then **U**, updates everything the installer put on this computer, the server included. The server is stopped, swapped for the new version and started again, keeping its settings and data. Running the one-liner again does the same.
- **Uninstall:** **Ctrl+U**, then **X**. This deletes the server's folder, **including its database**, so back it up first if you might want it again.

## Useful flags

`concord-server` on its own runs the server. These flags change that:

| Flag | What it does |
| --- | --- |
| `--reconfigure` | Run the setup wizard again |
| `--dashboard` | A live dashboard in place of the log (`--hybrid`: both, side by side) |
| `--debug` | More detailed logging |
| `--test-mail <address>` | Send a test email with your `[mail]` settings, then exit |
| `--reset-password <email>` | Give that account a temporary password and sign it out everywhere, then exit. For servers without email. |
