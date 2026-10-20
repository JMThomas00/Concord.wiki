How Concord's parts fit together, for anyone working on Concord itself. `CLAUDE.md` in the repository has the detail on every subsystem; this page is the map.

## The pieces

```mermaid
flowchart LR
    C1[Client] -- "WebSocket /ws<br/>HTTP /api" --> S[Server]
    C2[Client] -- "WebSocket /ws<br/>HTTP /api" --> S
    C1 <-. "voice and files,<br/>peer to peer (WebRTC)" .-> C2
    S --- DB[(SQLite)]
    S -- "starts and supervises" --> P[Plugin processes]
    P -- "WebSocket /ws<br/>(as service accounts)" --> S
    S -- "registers, heartbeats" --> H[Grapevine hub]
    C1 -- "browses, joins" --> H
    H <-- "share listings" --> H2[Other hubs]
```

| Piece | What it is | Where |
| --- | --- | --- |
| **Client** | The terminal app, built on Bubble Tea | `cmd/client`, `internal/client` |
| **Server** | One community: accounts, channels, messages, roles, and the host for its plugins | `cmd/server`, `internal/server` |
| **Hub** | A Grapevine directory of servers | `cmd/hub`, `internal/hub` |
| **Plugins** | Separate programs a server runs, which connect back to it | `internal/plugins` (the host), `sdk/` (for authors) |
| **Installer** | `concord-install`: downloads, sets up and updates the others | `cmd/install`, `internal/installer` |

Each server is independent: there's no central service, and accounts belong to the server they were made on. One client connects to many servers at once.

## The protocol

Clients and plugins talk to a server over **one WebSocket** (`/ws`), with a few **HTTP** routes (`/api/...`) for signing in and account tasks. Every WebSocket message is a JSON envelope:

```json
{ "op": 3, "d": { "...": "..." }, "s": 42, "t": "EVENT_NAME" }
```

`op` says what kind of message it is, `d` carries the data, and for events (`op 10`, "dispatch"), `t` names the event. Every opcode and payload is in `internal/protocol/messages.go`, the authoritative list.

**Connecting:**

```text
Client                              Server
  ├── WebSocket connect ───────────>│
  │<── Hello (op 12) ───────────────┤  heartbeat interval
  ├── POST /api/login ─────────────>│
  │<── token ───────────────────────┤
  ├── Identify (op 0) ─────────────>│  token
  │<── Ready (op 13) ───────────────┤  you, your servers
  │<── SERVER_CREATE ───────────────┤  channels, members, roles, voice states
```

Plugins connect the same way, with a token the server gives each plugin process. The plugin-facing part of the protocol is defined in `sdk/wire` (`internal/protocol` re-uses those types) and documented in `sdk/PROTOCOL.md`.

## The server

- **One port** serves the WebSocket, the HTTP API, plugins' client files (`/api/plugins/client/...`) and the Grapevine's calls (`/v1/grapevine/...`). All routes are registered in one place, `registerAPIRoutes`.
- **The hub** (`hub.go`, not to be confused with the Grapevine hub) tracks every live connection: by user (one account can be connected from several devices), by server, and by channel, for broadcasts. Connections register and unregister through channels into its loop.
- **Each connection** has its own goroutines for reading and writing, so a slow client can't hold up others.
- **Handlers** (`handlers.go` and friends) act on each request: checking permissions, changing the database, and broadcasting the result.
- **The database** is SQLite through `modernc.org/sqlite` (pure Go, no CGO), in WAL mode. The schema and its migrations are in `internal/database/sqlite.go`; one-off data changes go through `runOnce`.
- **Permissions** are a bitfield on each role. A member's permissions are their roles' combined, then adjusted by per-channel overrides (`hasChannelPermission`). The owner and administrators skip the checks.
- **Accounts:** passwords are hashed with bcrypt, and session tokens are stored as SHA-256 hashes. Optional email (`mail.go`) sends sign-up and reset codes. Sign-ins are rate-limited per address.
- **Voice:** the server only relays the WebRTC negotiation between clients (`OpVoiceSignal`), and hands out relay (TURN) logins when configured. It never carries audio.

## The client

- **One `App`** (`app.go`) owns all the client's state, and Bubble Tea drives it: `Init`, then `Update(msg)` and `View()` for every event. Background work (network reads, audio, timers) reports back as messages.
- **The connection manager** keeps one connection per server. Each has its own channels, members, messages and threads; the screen shows whichever server you've selected, and a voice call stays with the server it's on.
- **Views** are drawn from that state each frame: the server list, the channel tree, messages (with markdown, through glamour), members and the input, plus the settings screens.
- **Voice** (`voice_engine.go`) is WebRTC peer to peer, with `pion/webrtc` data channels set to behave like UDP. Audio is captured and played with miniaudio (`malgo`), cleaned up (echo cancellation, a low-cut filter, RNNoise noise suppression, levelling) and encoded with Opus at 48 kHz in 20 ms packets. Everyone in a call connects to everyone else; the peer with the lower ID makes the offer.
- **Files** (`file_transfer_engine.go`) travel over WebRTC data channels too, straight from the sharer's client.
- **Plugin panes:** the client shows the frames a plugin sends, strips any escape codes other than colours and links, places pictures, plays sounds, and runs a plugin's WebAssembly client code in a sandbox (wazero) with the member's agreement.
- **The login stage** (everything before the main window) draws its effects over finished frames, so pages don't need to know about them.
- **Settings** live in `~/.concord/`: `config.json` (preferences and profiles) and `servers.json` (your servers and saved sign-ins).

The client is the only part that needs CGO, for audio. `-tags novoice` builds it without voice.

## Plugins

- A plugin is a **folder** in the server's `Plugins/` folder: a program and its `plugin.toml`. Nothing about a plugin is compiled into Concord.
- **The manager** (`internal/plugins/manager.go`) finds plugins, installs, updates (with rollback), uninstalls and restarts them while the server runs. **The supervisor** (`process.go`) starts each one with a fresh token and a trimmed environment, and restarts it with backoff if it crashes.
- Each plugin signs in as its own **service account**, and only ever acts on the channels it owns.
- **Panes:** the server keeps track of who's viewing each plugin channel (`pane_viewers.go`), passes their keys and window sizes to the plugin, and delivers its frames only to them.
- **Client files** (pictures, sounds, WebAssembly) are indexed with checksums when a plugin loads, and served to signed-in members.

## The Grapevine

- **A hub** is a small REST service with its own SQLite database.
- **Servers register** with a hub and check in regularly. Requests between them are signed with HMAC-SHA256, using a secret the hub gave the server when it registered.
- **Joining** goes through the hub, which confirms the server with a one-time pass before revealing its address, so addresses are never published.
- **Hubs link up** and periodically fetch each other's listings.

See [[The Grapevine]].

## The installer

`concord-install` is one Bubble Tea program in front of `internal/installer`, which does the work without needing a terminal. It:
- fetches a release and checks its checksums;
- writes the server's and hub's settings, so their setup wizards are skipped;
- installs the client's missing libraries;
- sets up starting automatically: systemd, launchd, or on Windows a scheduled task or the Run key;
- records what it installed in `~/.concord/install.json`.

The client's **Ctrl+U** screen runs it again to update, reconfigure or uninstall.

## Where to look

| To change | Start in |
| --- | --- |
| A message type or event | `internal/protocol/messages.go`, then the server handler and the client's handling |
| What a permission allows | `internal/models/role.go` and the handler that checks it |
| The database | `internal/database/sqlite.go` |
| Something on screen | `internal/client`: the view's file, then `app.go` for its keys |
| A setting | `internal/client/config.go` (client) or `internal/server/server.go` (server) |
| Plugin installs and processes | `internal/plugins` |
| What plugins can do | `sdk/wire` and `sdk/plugin`, then the server's plugin handlers |
| A theme | `internal/themes/themes/*.toml` |
