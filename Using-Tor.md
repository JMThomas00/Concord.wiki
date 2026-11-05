*New in v0.2.0.*

[Tor](https://www.torproject.org) sends your connection through three volunteer-run relays, so the servers you use don't see your IP address and people watching your network don't see which servers you use. Concord uses the `tor` program installed on your computer.

Before relying on it, read [[What Concord Protects]]: Tor hides **where** you are, not **what** you write.

## Getting tor

The installer asks **"How should Concord connect?"** and installs tor for any answer but *Normally*:

| Answer | What it means |
| --- | --- |
| **Normally** | No Tor. `.onion` servers won't work. |
| **Normally, and through Tor for .onion servers** | Tor only where it's needed. |
| **Everything through Tor** | Every connection Concord makes goes through Tor. |

You can change your mind any time in **Settings → Network**. To install tor yourself:

| System | Command |
| --- | --- |
| Debian, Ubuntu | `sudo apt install tor` |
| Fedora | `sudo dnf install tor` |
| Arch | `sudo pacman -S tor` |
| macOS | `brew install tor` |
| Windows | The **Tor Expert Bundle** from [torproject.org/download/tor](https://www.torproject.org/download/tor/). Put it somewhere without spaces in the path, e.g. `C:\Tor`. |

You don't need to run tor as a service. Concord starts its own copy, with its own settings in `~/.concord/tor`, the first time something needs it.

## Joining a server on Tor

A server on Tor has a `.onion` address, and usually an **access key**: without the key, Tor can't find the server at all. Its invites carry both, after a `#`:

```text
culoz25zlinaintyrcqdrpp3q2vkr2dcdbflmfusgbi3jfbzrmm2u3qd.onion:8080/ABCD2345#KEY…
```

Paste the **whole line** into **Add Server**'s address field. It fills in the address, the port, the invite code and the key. The first connection takes 30 seconds to a minute while Tor finds the server; later ones are quicker.

If an admin makes a new key, your Concord picks it up the next time you sign in.

## Settings → Network

| Setting | Choices |
| --- | --- |
| **Tor** | **Where needed**: `.onion` servers, and servers you switch to Tor. **Everything**: every server, the Grapevine and update checks. |
| **Bridges** | **None**, **Snowflake**, **obfs4**, or **My own bridges** (below) |

The page also shows how tor is doing (connecting, the percentage, connected), which tor program it found, and how many of your servers go over Tor. **T** starts tor now so you can watch it connect.

**Switching one server to Tor:** if a server you already use also has a `.onion` address, **Manage Servers** shows *(Tor available: O)* beside it. Select it and press **O**. It connects over Tor from its next connection. Press **O** again to switch back.

## Bridges

Some countries and networks block Tor. A **bridge** is an unlisted way in, disguised so it's harder to spot:

- **Snowflake** looks like a video call, through volunteers' browsers. It works in most places that block Tor. It needs the `snowflake-client` program (`apt install snowflake-client`; the Tor Expert Bundle includes it).
- **obfs4** looks like random bytes. It needs `lyrebird` or `obfs4proxy` (`apt install obfs4proxy`). **The built-in obfs4 bridges are shared by many people and are often too busy to use.** Get your own instead.
- **My own bridges:** lines you get from [bridges.torproject.org](https://bridges.torproject.org), [@GetBridgesBot](https://t.me/GetBridgesBot) on Telegram, or by emailing `bridges@torproject.org`. Paste them in (one per line), and press **Ctrl+S**.

Concord ships Tor Browser's built-in Snowflake and obfs4 bridges and refreshes them through Tor once it's connected.

## What changes over Tor

- **Voice is off.** Calls connect your computer straight to the other people's, which would show them your address. Joining a voice channel says so.
- **Files go through the server** instead of computer to computer, for the same reason. The server passes them along without keeping them. This happens by itself whenever you, or the person who shared the file, are on Tor. See [[Sharing Files]].
- **Everything is slower:** messages take about half a second to a second longer.

## When it doesn't connect

- **"tor isn't installed":** install it (above), or set its path in `~/.concord/config.json` (`"network": {"tor_path": "…"}`).
- **"it may need the access key from an invite":** you have the address but not the key. Ask for a fresh invite and paste the whole line.
- **"the access key out of date":** the server's admin made a new key. Sign in to the server once over its normal address if it has one, or ask for a new invite.
- **Stuck below 100% on Settings → Network:** Tor may be blocked where you are. Try Snowflake, or your own obfs4 bridges.
