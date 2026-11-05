The Grapevine is Concord's directory of public servers. It's opt-in and spread out: servers choose to list themselves on a **hub**, hubs can link up to share their listings, and anyone can run a hub. The official one is `https://grapevine.concordchat.cc`, and its listings are also shown on [concordchat.cc](https://concordchat.cc/grapevine).

![The Grapevine browser](images/grapevine.png)

## Browsing it

People browse from Concord itself: **Ctrl+G** on the login screen, or **Settings → Manage Servers → B**. The keys are in [[First Steps]] and [[Shortcuts and Commands]].

## Listing your server

Say yes to the Grapevine question in the installer or the server's setup wizard, or add this to `concord-server.toml` and restart:

```toml
[grapevine]
enabled = true
hub_url = "https://grapevine.concordchat.cc"
public_host = "chat.example.com"   # how people reach you: a domain or public IP
public_port = 8080                 # 443 if it's behind an https proxy
description = "Board games and bad puns"
category = "Tabletop"
tags = ["friendly", "games"]
```

The server then registers with the hub and checks in every 30 seconds with how many members it has and how many are online. If the hub forgets it (a reset, or a move to a different hub), the server registers again by itself. Every setting is in the [[Configuration Reference]].

**Your server has to be reachable** at `public_host` and `public_port` from the internet: when someone joins, the hub checks with your server first. A server only reachable on your home network can't be listed usefully.

To stop listing it, set `enabled = false` and restart.

**Servers on Tor aren't listed** unless their owner asks (`[tor] grapevine = true`), and then only by their normal address: a listing would tell everyone the server exists. See [[Running a Server on Tor]].

## How joining keeps your address private

A listing shows the server's name, description, category, tags and member counts, **never its address**. When someone joins:

1. their Concord asks the hub to join that server;
2. the hub contacts your server with a **one-time pass** (which also proves the address really is your server's), and only then gives the joiner the address and the pass;
3. their Concord hands the pass to your server (it's only good for 35 seconds, once), adds the server to their list, and opens the sign-in screen.

So the address goes only to people actually joining, not to everyone browsing. Joining is also rate-limited per address, to stop anyone harvesting server addresses.

Everything between your server and the hub is signed with a secret the hub gave your server when it registered (kept in `concord-server.toml` as `registration_secret`), so nobody else can update or remove your listing.

## Running your own hub

A hub is its own small program, `concord-hub`, with its own database. Install it with the installer (pick **Hub**), with Docker (see [[Running a Server with Docker]]), or run it by hand: the first run walks through a setup wizard.

```sh
concord-hub              # run it (the setup wizard the first time)
concord-hub --setup      # the wizard again
concord-hub --dashboard  # live stats, the servers listed, and recent activity
```

It listens on port 7777. Point your servers at it with `hub_url`, and people add it to their Grapevine browser with **+**. Its settings are in the [[Configuration Reference]].

## Linking hubs together

Linked hubs share their listings: your servers show up on theirs, and theirs on yours.

**To link with another hub,** list it in `grapevine-hub.toml` (the installer adds the official hub for you):

```toml
public_url = "https://hub.example.com"   # where other hubs reach yours

[[peer_hubs]]
name = "Concord Official"
url = "https://grapevine.concordchat.cc"
```

With `public_url` set, your hub announces itself to its peers:
- each checks that your hub really answers there, at a public address, and adds it back;
- your hub's servers then appear across the Grapevine, and on concordchat.cc.

Listings fetched from a peer are marked with the hub they came from, and joining one of them goes through that hub.

**Housekeeping:**
- hubs fetch each other's listings every 5 minutes (`federation_sync_minutes`);
- a server that's been offline for 30 days is dropped;
- a hub that added itself is dropped after a week of not answering.

**Controlling who links to you:**
- `accept_peer_announcements = false` stops other hubs adding themselves.
- With an `admin_token` set, you can block a hub with an authenticated `DELETE /v1/hubs/{id}`, and add peers with `POST /v1/hubs`.
