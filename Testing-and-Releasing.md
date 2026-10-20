How to know a plugin works, how to publish it, and the mistakes that have cost plugin authors the most time.

## Testing, in three steps

### 1. On its own

`go run .` runs the same program standalone. For a game, that's two players on one keyboard, each computer level, and network play (host in one terminal, join from another with `127.0.0.1:7412` and the code).

### 2. Against a fake Concord: `plugintest`

`sdk/plugintest` is a fake Concord server for ordinary `go test`. Your plugin's real handler connects to it, and you drive it like members would:

```go
srv := plugintest.NewServer(t)
ctx, cancel := context.WithCancel(context.Background())
defer cancel()
go plugin.Run(ctx, srv.Config(), handler) // your plugin's real Handler
srv.WaitReady()

ch := uuid.New()
srv.Channel(wire.Channel{ID: ch, Name: "games", PluginConfig: map[string]string{"seating": "seats"}})
srv.Settings(map[string]string{"prefix": "!"}) // server settings, to OnConfig

alice := srv.Enter(ch, "alice", 80, 24)         // a member opens the pane
srv.Key(alice, "enter")                          // key names as Bubble Tea writes them
srv.Type(alice, "Nf3")                           // one key per character
frame := srv.FrameContaining(alice, "your move") // waits up to 5 s; fails with the last frame
srv.Resize(alice, 43, 17)
srv.Leave(alice)

srv.ChatMessage(ch, "bob", "!roll 2d6")          // a chat message, to OnMessage
reply := srv.NextChat()                          // what the plugin posted
```

It can also:
- read edits and streamed replies (`NextEdit`, `Posted`, `WaitStreamDone`);
- read events such as notices and title changes (`NextEvent`, `DrainEvents`), and answer member lists (`AnswerMembers`);
- read pictures and sounds (`Images`, `NextSound`), and which keys a frame claims (`Claimed`);
- drop the connection, to test reconnecting (`DropConnection`).

**It fails the test on protocol mistakes:**
- a frame sent to someone who isn't viewing;
- a frame taller than the pane;
- a sequence number that doesn't increase.

Tips:
- `FrameContaining` matches the **raw** frame, colour codes included, so a phrase that changes colour half-way never matches. Look for text drawn in one style. Strip `\x1b\[[0-9;]*m` before counting characters.
- Test at odd sizes (43 × 17, say) as well as roomy ones: layout bugs show when the arithmetic doesn't divide evenly.
- To look at a frame, `t.Log(frame)` and run with `-v`.
- Keep tests fast: well under a second each, apart from deliberate timing tests of a computer player.

### 3. On a real server

The fake server can't show real terminals, real themes, or installing and updating. Before a release:
1. Tag a release (below), or put the zip anywhere on `https`.
2. Install it on a test server (**Ctrl+B → Plugins → I**), create a channel of its type, and open it from **two clients signed in as different accounts**. To a plugin, two clients signed in as the same account are one viewer.
3. Check the settings forms and their errors, that **R** (restart) repaints open panes, that **U** (update) keeps saved data, and that **Ctrl+]** always gives the keyboard back.
4. The plugin's output (stdout and stderr) goes to the server's log, marked with its ID.

## Releasing

### What a release is

One zip per server platform, each holding a folder named after the plugin's ID, with `plugin.toml`, the program and any `client/` folder:

```text
dist/concord-dice_linux_amd64.zip     dist/concord-dice_linux_arm64.zip
dist/concord-dice_darwin_amd64.zip    dist/concord-dice_darwin_arm64.zip
dist/concord-dice_windows_amd64.zip
```

`go run release.go` (from the scaffolder, plain Go) builds them all, with `CGO_ENABLED=0`, and writes the version into `plugin.toml` from the git tag (or `VERSION=1.2.0`). Concord picks the right zip by the OS and CPU words in its name (`linux`, `darwin`, `windows`; `amd64`/`x86_64`, `arm64`/`aarch64`), so keep that naming. Only `.zip` works, not `.tar.gz`.

Anything else the plugin needs (a wrapped program, data files) goes in the zip too: add it in `release.go`.

### Publishing on GitHub

The scaffolder's `.github/workflows/release.yml` runs when you push a tag starting with `v`. It runs the tests, builds the zips and attaches them to a GitHub release:

```sh
git tag v0.1.0
git push origin v0.1.0
```

- The workflow runs the tests **on Linux** first, and a failing test means no release. Tests written on Windows can assume Windows (paths, `.exe`), so run them on Linux before tagging (WSL, or `docker run --rm -v "$PWD:/src" -w /src golang:1.25 go test ./...`).
- Check that the run succeeded and the release has all five zips before telling anyone to install.
- A tag whose release failed stays failed: fix the problem and tag the next version. Never move a tag.

### Versions

- **Tag every release with a new version.** **U** doesn't compare versions; it installs the latest release.
- **Keep `[plugin].id` the same forever:** it names the plugin's data folder and account.
- **Keep saved data readable by newer versions,** or convert it when loading.

### The README

People who find your plugin are often not programmers. The scaffolded README explains both ways to use it; keep that shape when you rewrite it:
1. **On your own computer:** download the zip for your system from Releases, unzip it and run it (or `go install`). Say what the standalone program offers.
2. **On a Concord server:** **Ctrl+B → Plugins → I**, type `owner/repo`, then create a channel of its type, what each channel setting does, and how to use it. Updating is **U**, **Enter**.

Then the rules or commands, the keys, and a short section for developers.

## Mistakes worth avoiding

Each of these has cost real debugging time.

- **Frames must fit the pane.** A line wider than the pane, or more lines than its height, garbles the whole frame. Lip Gloss pads but never cuts. `sdk/pane` trims frames for you; frames sent by hand must fit themselves. Pad every line to the same width, too: older Concord clients centre each line on its own.
- **Don't block a callback.** One slow call freezes every viewer. Use a goroutine and `c.Post`.
- **Ignore your own messages,** or a bot answers itself forever.
- **"Typing…" lasts about five seconds.** For slow replies, send it again every three.
- **Set timeouts from measurements.** An AI reply that takes 70 seconds fails against a 60-second limit.
- **Don't replace a host's callbacks.** `pane.Host.Handler()` and the table kit's `Handler()` come with callbacks already set; add only the ones they leave empty.
- **Perspective changes.** A board is created before its viewer sits down, so re-check anything based on `seat.Perspective()` in `Update`.
- **Colours vanish on some themes.** Hard-coded black pieces disappear on dark themes. Use theme colours, and test a light theme too.
- **Keys Concord keeps:** **Ctrl+]** always, and Esc, Tab and Shift+Tab unless you claim them. Claiming Esc all the time traps people in your pane.
- **Settings change while you run.** Keep the latest values, rather than reading them once at startup.
- **`channel_select` values are channel IDs**, not names.
- **The plugin's folder is replaced on every update.** Save to `c.DataDir()` only.
- **An old version looks like a missing feature.** Check the version on the Plugins page before debugging.
- **Don't upgrade the UI libraries yourself.** `go get -u` on bubbletea, bubbles or lipgloss can pull versions the SDK isn't tested with. Update the SDK and let it choose.
