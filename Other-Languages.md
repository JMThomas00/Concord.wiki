A Concord plugin doesn't have to be written in Go. Concord starts the plugin's program, and the program talks to the server over a WebSocket in JSON, so any language with a WebSocket client works. The Go SDK is a convenience, not a requirement.

The full protocol is in [`sdk/PROTOCOL.md`](https://github.com/JMThomas00/Concord/blob/main/sdk/PROTOCOL.md). This page is the short version, with a working example.

## How it fits together

1. **Concord starts your program** with four environment variables:
   - `CONCORD_WS_URL`: the WebSocket to connect to (on the same machine);
   - `CONCORD_PLUGIN_TOKEN`: your program's password, new each time it starts;
   - `CONCORD_PLUGIN_ID`: the plugin's ID;
   - `CONCORD_PLUGIN_DATA_DIR`: a private folder for saved data.

   If they aren't set, your program was started by hand: behave like a normal standalone program.
2. **Connect** to `CONCORD_WS_URL`. Every message is an envelope: `{"op": 10, "t": "EVENT_NAME", "d": {...}}`.
3. The server says hello (`op 12`). **Identify** with `{"op": 0, "d": {"token": "...", "client_type": "plugin"}}`.
4. **Ready** (`op 13`) brings your own account in `d.user`. (`op 14` means the token was refused: exit, and Concord will start you again if it wants you.)
5. Events then arrive as `op 10`, named by `t`: settings, your channels, chat messages, pane viewers arriving and typing.
6. **You send** chat messages (`op 3`), pane frames (`op 53`) and events such as notices and sounds (`op 54`).
7. **If the connection drops,** reconnect with a growing delay (1 second up to 30) and identify again with the same token.

## A dice bot in JavaScript

This bot answers `!roll 2d6` in its channels, using only Node 22 or newer (which has a WebSocket client built in), with no packages. It's been tested against the SDK's fake server.

```js
#!/usr/bin/env node
// A Concord bot in plain JavaScript: Node 22 or newer, no packages.
// It answers "!roll 2d6" in its channels.

const url = process.env.CONCORD_WS_URL;
const token = process.env.CONCORD_PLUGIN_TOKEN;
if (!url) {
  console.log("This is a Concord plugin: install it on a Concord server.");
  process.exit(0);
}

let self = null; // the plugin's own account, from Ready
let delay = 1000; // reconnect backoff

function connect() {
  const ws = new WebSocket(url);
  ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    switch (msg.op) {
      case 12: // Hello: identify with our token
        ws.send(JSON.stringify({ op: 0, d: { token, client_type: "plugin" } }));
        break;
      case 13: // Ready
        self = msg.d.user;
        delay = 1000;
        break;
      case 14: // our token was refused: Concord will start us again if it wants us
        process.exit(1);
      case 10: // an event
        if (msg.t === "MESSAGE_CREATE") onMessage(ws, msg.d);
        break;
    }
  };
  ws.onclose = () => {
    setTimeout(connect, delay);
    delay = Math.min(delay * 2, 30000);
  };
}

function onMessage(ws, m) {
  if (self && m.author_id === self.id) return; // never answer ourselves
  const roll = /!roll\s+(\d{1,2})d(\d{1,4})/i.exec(m.content);
  if (!roll) return;
  const [count, sides] = [Number(roll[1]), Number(roll[2])];
  if (count < 1 || sides < 2) return;
  const dice = Array.from({ length: count }, () => 1 + Math.floor(Math.random() * sides));
  const total = dice.reduce((a, b) => a + b, 0);
  const who = m.author ? m.author.username : "someone";
  ws.send(JSON.stringify({
    op: 3,
    d: {
      channel_id: m.channel_id,
      content: `${who} rolled ${count}d${sides}: ${dice.join(" + ")} = **${total}**`,
      reply_to_id: m.id,
      thread_id: m.thread_id, // answer inside a thread if the message was in one
    },
  }));
}

connect();
```

Save it as `dice.mjs`, make it executable (`chmod +x dice.mjs`), and give it a `plugin.toml`:

```toml
[plugin]
id = "dice-js"
name = "Dice"
version = "0.1.0"
description = "Rolls dice, in JavaScript."

[process]
restart_on_crash = true
max_restarts = 5

[process.entrypoint.linux]
bin = "dice.mjs"
[process.entrypoint.darwin]
bin = "dice.mjs"

[[channel_kind]]
kind = "dice"
display_name = "Dice"
icon = "⚄"
remote_pane = false
```

Zip the folder (`dice-js/plugin.toml` and `dice-js/dice.mjs`) and install it like any plugin (see [[Managing Plugins]]).

**The server needs the language's runtime installed.** Here that's Node 22 or newer. The official Docker image doesn't include one, so script plugins suit servers installed directly on Linux or macOS. For a plugin that runs anywhere, build a single self-contained program (Go, Rust, a bundled Deno or Bun executable) for each system, as the Go SDK's `release.go` does.

## Panes in other languages

A pane plugin receives `PLUGIN_PANE_ENTER`, `PLUGIN_PANE_INPUT` (with the key's name in `key_string`), `PLUGIN_PANE_RESIZE` and `PLUGIN_PANE_LEAVE`, and answers each viewer with whole frames:

```json
{"op": 53, "d": {"channel_id": "...", "viewer_id": "...", "frame": "line 1\nline 2", "seq": 17}}
```

- Keep each frame within the viewer's width and height.
- Only colours and styles (`ESC[...m`) and links (OSC 8) are allowed.
- `seq` must go up with every frame you send a viewer.

`PROTOCOL.md` covers the rest: claiming keys, pictures, sounds, notices, members, records and client code.

## Testing

The Go SDK's fake server (`sdk/plugintest`) works for plugins in any language: start the fake server in a Go test, launch your program with its `CONCORD_*` variables, and check what it sends. That's how the bot above was tested.
