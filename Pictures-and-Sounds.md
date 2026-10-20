A plugin can ship pictures and sounds in a `client/` folder next to its `plugin.toml`. Concord serves the files to members' clients, which download, check and cache each one the first time it's needed. The plugin then places pictures in its pane frames and asks clients to play sounds.

[Tic-tac-toe](https://github.com/JMThomas00/concord-tictactoe) is the example: its pieces are pictures in each viewer's theme colours, and it has sounds for moves, wins and draws.

## The `client/` folder

```text
my-plugin/
  plugin.toml
  client/
    assets/x-ff5555.png
    sounds/move.wav
```

- **Allowed types:** `.png`, `.jpg` / `.jpeg`, `.gif` (its first frame), `.wav`, `.ogg` / `.opus` (Ogg Opus) and `.json`. Anything else is skipped.
- **Size:** the whole folder must stay under **50 MB**, and a picture over 16 megapixels is refused. Keep pictures small: about 160 pixels is plenty for a board square.
- **Paths** you use in code are relative to `client/`, with `/`: `"assets/x-ff5555.png"`.
- **The release zip must include `client/`.** The scaffolder's `release.go` packs it for you.
- Each file is checked against a SHA-256 checksum on every client, so a tampered file is never used.

## Pictures

A frame can carry pictures, each placed in a box of cells:

```go
wire.PaneImage{Asset: "assets/x-ff5555.png", Col: 2, Row: 1, Cols: 11, Rows: 6}
```

`Col` and `Row` are the box's top-left cell (counting from 0, inside the pane), and `Cols` and `Rows` its size. The picture is scaled to fit, keeping its shape (a cell is about twice as tall as it is wide).

How to send them:
- **Panes and table-kit boards:** implement `pane.Imager` on the model, `Images() []wire.PaneImage`. It's called after `View`, in the same cell coordinates. On a board, the kit moves the boxes down past its own header for you.
- **Directly:** `conn.FrameWithImages(channel, viewer, frame, images)`.

Each viewer's Concord draws them as well as its terminal can: Kitty graphics, Sixel (Windows Terminal 1.22+, WezTerm, foot…), iTerm2, or coloured half-blocks everywhere else. Members can also choose a method, or turn pictures off.

**Always draw sensible text under every picture.** People with pictures off see that text instead, and so does standalone play. Tic-tac-toe draws each piece as a block shape in the same colour, so the board reads the same either way.

### Matching the viewer's theme

Clients can't recolour a picture, so ship one file per colour you need, and pick by the viewer's theme: `seat.Color("red", fallback)` or `v.Color(...)`.
- **A colour you didn't draw** (a custom theme): use the nearest one you have.
- **Themes like Terminal Default** give terminal colour numbers (`"1"`, `"9"`) instead of `#rrggbb`: map those to a stand-in colour.

Tic-tac-toe's `tools/gen.go` generates a picture for every built-in theme's colours.

## Sounds

```go
conn.PlaySound(channel, uuid.Nil, "sounds/move.wav", 0)      // everyone watching; 0 = full volume
conn.PlaySound(channel, viewerID, "sounds/your-turn.wav", 0.6) // one viewer
```

- **WAV** (8- or 16-bit PCM, mono or stereo, any common rate; not float or 24-bit) or **Ogg Opus**.
- Keep them short (a second or two) and quiet: they play over voice calls.
- **Table kit:** set `Rules.Sound`, `func(g table.Game, move string) string`. It's called after each move with the game as it now stands, so it can choose a win, capture or check sound. Return `""` for silence.
- Members set the volume, or mute plugin sounds, in **Settings → Audio**. The volume you pass is scaled by theirs.

**The arcade sound kit:** `arcade.WriteSoundKit("client")` writes a set of generated chiptune sounds into your `client/` folder: menu blips, select, back, a coin for PRESS ENTER, countdown lights, a foul, a mistake, a finish fanfare and a record. Commit the files it writes, and play them by their names (`arcade.SoundCoin` and so on).

## Testing

- `srv.Images(viewer)` returns the pictures on that viewer's last frame: check the file names, and that every box stays inside the pane.
- `srv.NextSound()` waits for the next sound.
- Test that every file your code can name exists in `client/`, for every theme colour. Tic-tac-toe's `TestPieceAssetsExistForEveryThemeColor` does this.

For code that runs in each viewer's Concord, see [[Client Code]].
