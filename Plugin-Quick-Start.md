A Concord plugin is **its own program**, in its own repository. A Concord server starts it and gives people a way to use it, and nothing about your plugin is built into Concord. The same program usually runs standalone in a terminal too, which makes it easy to try out.

This page goes from nothing to a working bot on your server in about ten minutes. You'll need [Go](https://go.dev/dl/) 1.24 or newer and `git`.

## What a plugin can be

| Template | What you get | Examples |
| --- | --- | --- |
| `bot` | A chat bot: it reads the messages in channels of its type (and @mentions elsewhere, if you add that), and replies | Dice rollers, AI personas (Mynah) |
| `pane` | Your own full-screen app in a channel: a [Bubble Tea](https://github.com/charmbracelet/bubbletea) program, one per viewer | A kanban board (Tukan) |
| `game` | A turn-based game on the SDK's table kit: seats, spectators, challenges, a computer opponent, the arcade look | Chess, checkers, dominoes |
| `pty` | An existing terminal program, shown in a channel (Linux and macOS servers) | Wrapping a TUI app you already have |

## 1. Make a project

Install the scaffolder, then make a bot:

```sh
go install github.com/JMThomas00/Concord/sdk/cmd/concord-plugin@latest
concord-plugin new hello-bot --template bot
cd hello-bot
go mod tidy
```

That gives you:

| File | What it is |
| --- | --- |
| `main.go` | The program: standalone when run by hand, a plugin when Concord starts it |
| `plugin.toml` | The manifest Concord reads: the channel type it adds, its settings, which binary to start on each OS |
| `release.go` | Builds a zip for every OS and CPU a server might run on |
| `.github/workflows/release.yml` | Attaches those zips to a GitHub release when you push a tag |
| `README.md` | Instructions for the people who'll use it |

`--module github.com/you/hello-bot` sets the Go module path (it's where admins will install it from), and `--name` sets the display name.

## 2. Try it in your terminal

```sh
go run .
```

```text
Hello Bot -- type a command (e.g. !roll 2d6), Ctrl+C to quit
!roll 2d6
you rolled 2d6: 5 + 1 = 6
```

Started by hand, the program is a little command line. Started by Concord, it connects to the server as a bot. `plugin.ConfigFromEnv()` tells it which:

```go
cfg, underConcord := plugin.ConfigFromEnv()
if !underConcord {
    // standalone: read commands from the terminal
}
err := plugin.Run(ctx, cfg, plugin.Handler{
    OnMessage: func(c *plugin.Conn, m wire.MessageCreatePayload) {
        if reply, ok := answer(m.Author.Name(), m.Content); ok {
            _ = c.SendMessage(m.ChannelID, reply, &m.ID) // reply to the message
        }
    },
})
```

`plugin.Run` handles the connection: signing in, reconnecting, and calling your handlers one at a time, in order.

## 3. Settings without code

Everything an admin can configure goes in `plugin.toml`. Concord turns it into a form in **Server Settings → Plugins**, so you never write settings screens, and admins never edit files:

```toml
[[server_config_field]]
key = "prefix"
label = "Command prefix"
type = "text"
default = "!"
help = "Messages starting with this are commands, e.g. !roll 2d6"
```

Field types are `text`, `number`, `boolean`, `select`, `channel_select`, `channel_multi_select` and `secret`. A `secret` is stored encrypted, and admins only see whether it's set. Values reach your plugin in `OnConfig`. Channel types can have their own fields too (`[[channel_kind.create_field]]`), set when an admin creates the channel.

## 4. Test it

```sh
go test ./...
```

The SDK's `plugintest` package is a fake Concord server for tests: it can send messages, open panes, press keys and resize, and you check what your plugin sends back. The `answer` function in the bot is plain Go, so it's easy to test on its own too.

## 5. Release it

Push the project to GitHub and tag a version:

```sh
git tag v0.1.0
git push --tags
```

The included workflow runs `release.go` and attaches `hello-bot_<os>_<arch>.zip` for Linux, macOS and Windows (Intel and ARM) to the release. Those zips are exactly what Concord looks for when it installs a plugin.

To build the zips yourself: `go run release.go`, and they're in `dist/`.

## 6. Install it on your server

As the owner, or with the **Manage Plugins** permission:

1. **Ctrl+B → Plugins**, press **I**.
2. Type `you/hello-bot` (your GitHub user and repo) and press **Enter**. Concord downloads the right zip for the server's system, checks it, and starts it with no restart.
3. In **Channels**, create a channel and choose **Hello Bot** as its type, then say `!roll 2d6` there.

To have a bot answer @mentions in channels it doesn't own as well, add the `mention_enabled`, `mention_trigger` and `mention_channels` settings to its manifest. The Manifest *(coming soon)* has the details.

**Before you publish:** you can try an unreleased build on a server you run. Unzip one of the `dist/` zips into the server's `Plugins/` folder (so you get `Plugins/hello-bot/plugin.toml`), then press **S** in **Server Settings → Plugins** to rescan.

**Later versions:** tag a new release, then press **U** on the plugin. If the new version doesn't start, Concord puts the old one back.

## Where to go next

- **Games:** the `game` template is a complete little game on the table kit (take 1 to 3 stones; whoever takes the last one wins). Swap in your own rules, board and computer player. Building a Game *(coming soon)* covers seats, the computer opponent, more than two players and the arcade standard.
- **Pictures, sounds and code that runs in each viewer's client:** coming soon. Meanwhile, see the guides in [`.claude/skills/concord/`](https://github.com/JMThomas00/Concord/tree/main/.claude/skills/concord).
- **Another language:** a plugin is any program that speaks the protocol in [`sdk/PROTOCOL.md`](https://github.com/JMThomas00/Concord/blob/main/sdk/PROTOCOL.md).
- **With an AI assistant:** the `/concord` skill in [`.claude/skills/concord/`](https://github.com/JMThomas00/Concord/tree/main/.claude/skills/concord) teaches an agent like Claude Code to build, test and package plugins with the SDK.
- **Examples:** [tic-tac-toe](https://github.com/JMThomas00/concord-tictactoe), [chess](https://github.com/JMThomas00/concord-chess), [dominoes](https://github.com/JMThomas00/concord-dominoes) and [Grape Race](https://github.com/JMThomas00/concord-grape-race) are all open source.
