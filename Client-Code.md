A plugin can ship code that runs **inside each viewer's Concord**, next to its pane. Most plugins don't need it: the part that runs on the server does everything. Client code is for what the server can't do well:
- **instant response:** keys handled with no round trip to the server (menus, cursors, typing);
- **animation:** smooth frames drawn locally on a timer;
- **exact timing:** reaction games, rhythm, stopwatches;
- **remembering things on the viewer's computer:** preferences, personal bests.

[Reflex](https://github.com/JMThomas00/concord-reflex), a high-noon quick-draw game, is the example: all its play happens in client code, and its server half keeps the records.

## The sandbox

Client code is WebAssembly, run by [wazero](https://wazero.io) in the viewer's Concord:
- **No files, no network, no other programs**, only what its capabilities allow.
- 256 MB of memory at most.
- **Two seconds per event.** Code that doesn't come back for its next event in time is stopped. Never loop waiting: use `client.After` for anything periodic.
- **Members are asked first.** The pane shows the plugin's name, its publisher's key fingerprint and what each capability allows, and the answer is remembered for that plugin and key. A new key, or new capabilities, asks again.
- If the code isn't allowed, or stops, the viewer sees the server half's frames. **Always have the server half draw something sensible**, even if it's only "allow this plugin's code to play".

## The manifest

```toml
[client]
wasm = "client/plugin.wasm"
capabilities = ["pane", "storage", "server"]   # only what you use
publisher_key = "ed25519:..."                  # from concord-plugin keygen
```

| Capability | Allows |
| --- | --- |
| `pane` | Drawing frames, timers, and choosing whether keys also go to the server half; receiving keys, resizes and the server's frames |
| `images` | Pictures in its frames (see [[Pictures and Sounds]]) |
| `sound` | Playing sounds |
| `storage` | Saving small values on the viewer's computer: 1 MB per plugin and publisher |
| `server` | Messages to and from the plugin's server half |

## Signing

Concord only runs code signed with the manifest's `publisher_key`. The server won't offer unsigned or wrongly signed code, and every client checks again.

```sh
concord-plugin keygen                    # once: writes publisher.key, prints the plugin.toml line
GOOS=wasip1 GOARCH=wasm go build -o client/plugin.wasm ./clientcode
concord-plugin sign client/plugin.wasm   # writes client/plugin.wasm.sig
```

- **Never commit `publisher.key`** (the scaffolder's `.gitignore` leaves it out). Back it up: a new key means every member is asked again.
- **For releases built by GitHub Actions,** store the key file's contents as a secret called `CONCORD_PUBLISHER_KEY`, which `sign` reads. Build and sign the module before `release.go` packs `client/`.
- `sign` refuses a key that doesn't match `plugin.toml`.

## Writing it in Go (`sdk/client`)

Put it in its own folder (such as `clientcode/`):

```go
package main

import "github.com/JMThomas00/Concord/sdk/client"

func main() {
    client.Run(client.Handler{
        OnStart:       func(e client.Event) { /* e.Width, e.Height, e.Theme */ },
        OnKey:         func(e client.Event) { /* e.Key: "enter", "a", "ctrl+c" */ },
        OnResize:      func(e client.Event) {},
        OnServerFrame: func(e client.Event) { /* e.Text: what the server half drew */ },
        OnServer:      func(data json.RawMessage) { /* from Conn.SendToClient */ },
        OnTimer:       func(id string) {},
    })
}
```

| Call | What it does |
| --- | --- |
| `client.Frame(text, images...)` | Draws the pane. It replaces the server's frames until `client.ClearFrame()`. Same rules as server frames: colours only, no bigger than the pane. |
| `client.ForwardKeys(false)` | Stops keys also going to the server half (by default both get every key) |
| `client.ClaimKeys("esc")` | Takes Esc (or Tab, Shift+Tab) while its frame is on screen; `client.ClaimKeys()` gives them back |
| `client.After(id, d)` | A timer event after `d`: at least 16 ms, 16 waiting at most |
| `client.Send(v)` | A message to the server half (64 KB at most) |
| `client.Get`, `Set`, `Delete` | Storage on the viewer's computer |
| `client.PlaySound(asset, volume)` | A sound from `client/` |
| `client.Log(...)` | A line in the viewer's Concord log |

**Colours:** lipgloss can't detect a terminal inside WebAssembly, so it draws plain text. Write the colour codes yourself (`"\x1b[1;38;2;r;g;bm"`), using `e.Theme.Palette` from the start event to match the viewer's theme.

**Talking to the server half:** `client.Send(v)` arrives in the server half's `plugin.Handler.OnClientMessage(c, viewer, m)`, which answers with `c.SendToClient(channel, viewer, v)`. **Treat everything client code sends as untrusted:** a member can run anything in its place. The server half checks it (Reflex rejects impossible reaction times).

## Testing

`sdk/client/clienttest` runs client code in an ordinary `go test`:

```go
h := clienttest.New(t, handler(), "pane", "storage", "server")
h.Start(40, 12)
h.Key("enter")
h.Server(map[string]any{"top": scores})
h.Timer("spin")           // fire a timer the code set
h.LastFrame(); h.Sent(); h.Storage(); h.Sounds(); h.Timers()
```

Each call returns once the code has handled the event, and capabilities are enforced as Concord does. Don't use `t.Parallel` with it.

On the server half, `plugintest` has `srv.ClientMessage(viewer, data)` and `srv.NextClientMessage()`.

## Other languages

Anything that compiles to WebAssembly for `wasip1` can be client code. The host interface (module `concord`, with JSON messages) is in [`sdk/PROTOCOL.md`](https://github.com/JMThomas00/Concord/blob/main/sdk/PROTOCOL.md#client-code-webassembly).
