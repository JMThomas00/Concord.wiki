The plugin SDK is a Go module, `github.com/JMThomas00/Concord/sdk`. It handles Concord's protocol so a plugin is just its own logic. Versions are tagged `sdk/vX.Y.Z` in the Concord repo, and `go get github.com/JMThomas00/Concord/sdk@latest` fetches the newest.

| Package | For |
| --- | --- |
| `sdk/plugin` | Connecting, receiving events and sending: every plugin uses it |
| `sdk/pane` | Running [Bubble Tea](https://github.com/charmbracelet/bubbletea) programs as panes, one per viewer |
| `sdk/table` | Turn-based games: see [[Building a Game]] |
| `sdk/arcade` | The Concord Arcade look: pixel art, logos, digits, sounds, rewards |
| `sdk/client` | Code that runs in each viewer's Concord: see [[Client Code]] |
| `sdk/plugintest` | A fake Concord server for tests: see [[Testing and Releasing]] |
| `sdk/wire` | The protocol's types, if you need them directly |
| `sdk/pty` | An existing terminal program in a channel (a separate module, below) |

## `plugin`: the runtime

```go
cfg, underConcord := plugin.ConfigFromEnv()
if !underConcord {
    // Started from a terminal: run as a standalone program.
}
err := plugin.Run(ctx, cfg, plugin.Handler{
    OnMessage: func(c *plugin.Conn, m wire.MessageCreatePayload) { /* ... */ },
})
```

`Run` connects, signs in with the plugin's token, reconnects with backoff when the connection drops, and returns when `ctx` ends or Concord refuses the token (`plugin.ErrRejected`: the plugin was turned off or reinstalled, so exit).

### One event at a time

**Your callbacks run one at a time, in order, on one goroutine.** State that's only touched from callbacks needs no locks.

The other side of that: **never block in a callback.** A slow HTTP request or AI reply inside one freezes every other event, for everyone. Do slow work in a goroutine, and hand the result back with `c.Post(func() { ... })`, which runs it on the callback goroutine.

### Events

All `Handler` fields are optional:

| Callback | When |
| --- | --- |
| `OnReady(c, self)` | After each connect. `self` is the plugin's own account. |
| `OnConfig(c, info)` | Server settings, on connect and every time an admin saves. `info.ConfigValues` includes secrets. |
| `OnChannel(c, ch)` | Each of the plugin's channels on connect, then whenever one is created or edited. `ch.PluginConfig` holds its settings. |
| `OnChannelDelete(c, e)` | One of its channels was deleted: forget its state |
| `OnMessage(c, m)` | A chat message in one of its channels, or an @mention elsewhere. **Ignore your own:** `m.AuthorID == c.Self().ID`. |
| `OnEnter`, `OnInput`, `OnResize`, `OnLeave` | Pane viewers arriving, typing, resizing and leaving. Use `pane.Host` rather than handling these yourself. |
| `OnClientMessage(c, viewer, m)` | A message from that viewer's client code |
| `OnEvent(c, e)` | Any other plugin event |
| `OnDisconnect(err)` | The connection dropped (`Run` reconnects by itself) |

### Sending

| `Conn` method | What it does |
| --- | --- |
| `SendMessage(channel, text, replyTo)` | Posts a message as the plugin. Markdown works; 2000 bytes at most. |
| `PostMessage(ctx, channel, text, replyTo)` | The same, but waits until it's saved and returns its ID. **Blocks**: call it from a goroutine. |
| `SendThreadMessage`, `PostThreadMessage` | The same, into a thread |
| `EditMessage(channel, id, text)` | Changes one of the plugin's own messages |
| `Stream(ctx, channel, replyTo)` | A reply written as it's produced (below) |
| `Typing(channel, true)` | "…is typing". It lasts about five seconds, so send it again every three during slow work. |
| `Frame(channel, viewer, text)`, `Broadcast(channel, text)` | A pane's whole screen, for one viewer or everyone watching |
| `FrameWithImages`, `PlaySound` | Pictures over a frame, and sounds (see [[Pictures and Sounds]]) |
| `Notify(text)` | A line in the channel an admin chose for the plugin's notices |
| `NotifyUser(user, channel, text)` | A notice and an unread badge for one member who can see the channel ("your turn") |
| `SetTitle(channel, viewer, title)` | A pane's border title |
| `LeavePane(channel, viewer)` | Hand that viewer's keys back to Concord |
| `RequestMembers(ctx, channel)` | Who can see a channel, who's online and who's watching. **Blocks.** |
| `SendRecord(record)` | One member's stats and achievements |
| `SendToClient(channel, viewer, v)` | A message to that viewer's client code |
| `Post(fn)` | Run `fn` on the callback goroutine |
| `DataDir()` | The plugin's private folder (below) |
| `Self()`, `PluginID()` | The plugin's account, and its install ID |

### Streaming a reply

For text that arrives over time (an AI model's answer), stream it: members watch the reply grow, with a cursor, and it isn't marked as edited.

```go
go func() { // Stream waits on the network: never in a callback
    s := c.Stream(ctx, m.ChannelID, &m.ID)
    s.ThreadID = m.ThreadID // asked inside a thread? answer there
    for piece := range pieces {
        if err := s.Write(piece); err != nil {
            return
        }
    }
    s.Close()
}()
```

- The first piece appears straight away, and later ones are batched into an edit every 400 ms (`s.Interval`).
- Markdown stays readable throughout: an unfinished code block or `**` is treated as closed until the rest arrives.
- A reply over 2000 bytes carries on in a new message, split between paragraphs.
- `Close` on an empty stream posts nothing.

### Saving data

Save everything in `c.DataDir()`, the plugin's own folder (`PluginData/<id>/` on the server). The plugin's install folder is replaced on every update; the data folder never is, and it survives reinstalls too. Standalone, pick a folder in the user's config directory instead.

## `pane`: Bubble Tea programs as panes

```go
host := pane.NewHost(func(v *pane.Viewer) tea.Model { return newModel(v) })
h := host.Handler()          // fills OnEnter, OnInput, OnResize and OnLeave
h.OnConfig = onConfig        // add your own; don't replace those four
plugin.Run(ctx, cfg, h)
```

- **Each viewer gets their own model**, with their own cursor and scroll. State everyone shares lives outside the models: after changing it, call `host.Broadcast(channelID, someMsg{})` so every viewer's model redraws.
- Models get a `tea.WindowSizeMsg` before the first frame and on every resize, then `tea.KeyMsg` for keys. There's no mouse.
- **Returning `tea.Quit`** hands that viewer's keys back to Concord; the pane stays on screen.
- **Esc, Tab and Shift+Tab belong to Concord** (they move between panels) unless the model claims them. Implement `pane.KeyClaimer`, `ClaimedKeys() []string`, returning `wire.PaneKeyEsc` and the like: claim Esc only while there's something to cancel, and Tab only while a form is open. **Ctrl+]** always goes to Concord.
- Frames are trimmed to the pane, and colours are converted to what each viewer's terminal supports.
- `v.Color("red", fallback)` gives the viewer's theme colour, so the pane matches their theme. `v.DisplayName` is their name on the server; `v.ID` doesn't change.
- Only colours and styles (SGR) and links (OSC 8) reach the screen. Concord removes every other escape sequence: no cursor movement, alternate screen or clipboard.

## `arcade`: the Concord Arcade look

Every game made alongside Concord follows one style: a title screen, a menu, pixel art, chiptune sounds and rewards. `sdk/arcade` is the toolkit:
- **a canvas** the size of the pane, with half-block pixels (and quadrant "fine pixels" for more detail), sprites, boxes and key hints;
- **colour roles** taken from each viewer's theme (`purple`, `green`, `ghost` and so on), so art works in every theme;
- **a pixel-font logo** and seven-segment digits;
- **a generated sound kit;**
- **rewards:** passes and a 1-of-3 draw of unlockables.

```go
c := arcade.New(w, h, arcade.NewPalette(viewer.Theme))
c.Logo("GRAPE RACE", x, py, 1, nil)
c.Box(x, y, bw, bh, "comment", "TITLE", "purple")
c.Keys(x, y, arcade.Key{Key: "Enter", Does: "start"})
return c.String()
```

Board games get all of this from the table kit (see [[Building a Game]]). For other games, [Grape Race](https://github.com/JMThomas00/concord-grape-race) is the example to follow.

## `pty`: an existing terminal program

`github.com/JMThomas00/Concord/sdk/pty` (its own module) shows an unchanged terminal program in a channel, such as a system monitor or a roguelike:

```go
plugin.Run(ctx, cfg, pty.Handler(pty.Options{
    Command: filepath.Join(exeDir, "htop"), // ship the program in the release zip
    Args:    []string{"-d", "10"},
    // Shared: true  lets everyone type, not just the first viewer
}))
```

- One session per channel, shown to everyone watching, at the first viewer's size.
- One person drives (the first viewer, then the next); the pane's title says who.
- **Linux and macOS servers only** (Windows needs ConPTY, which isn't supported yet).
- **Never wrap a shell**, or a program that can start one (an editor with `:!`, a pager with `!`). Whoever drives would get a shell on your server.

`concord-plugin new <name> --template pty` starts one.
