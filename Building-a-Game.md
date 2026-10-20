Turn-based games are built on the SDK's **table kit** (`sdk/table`). You write the rules and the board; the kit supplies everything else:
- seats, spectators and three ways to find opponents;
- the arcade front door: title screen, menu, results and rematches;
- a computer opponent, run off the main loop;
- saving and resuming, and "your turn" notices;
- every player's record (wins, losses, draws, streaks), standard achievements and a leaderboard;
- rewards to unlock;
- standalone play in a terminal, including over the network.

![A chess game against the computer](images/chess-game.png)

## Start here

```sh
concord-plugin new concord-mygame --template game
```

The template is a small but complete game (take one to three stones; whoever takes the last one wins) in one `main.go`. Replace its rules and board with yours. The finished games are good references, from smallest to largest:

- [tic-tac-toe](https://github.com/JMThomas00/concord-tictactoe): pictures as pieces, sounds, the arcade front door;
- [checkers](https://github.com/JMThomas00/concord-checkers);
- [Tak](https://github.com/JMThomas00/concord-tak): game options (board size, komi);
- [chess](https://github.com/JMThomas00/concord-chess): a chess clock, typed moves, a board that grows with the window;
- [Four in a Row](https://github.com/JMThomas00/concord-four-in-a-row);
- [dominoes](https://github.com/JMThomas00/concord-dominoes): up to four players, partners, shuffled deals.

Once the rules are more than a toy, split the code the way they all do:

```text
engine/   the rules: positions, legal moves, notation, the computer. Plain Go, no SDK.
game/     the adapter to the table kit, the board, the arcade parts
main.go   standalone (table.RunLocal) or plugin (plugin.Run(table.New(rules).Handler()))
```

Keeping `engine/` free of the SDK makes it easy to test hard.

## The three parts you write

```go
var Rules = table.Rules{
    Name:      "Chess",
    SeatNames: []string{"White", "Black"}, // how many players
    New:       func(opts map[string]string) table.Game { return newGame(opts) },
    NewBoard:  func(s *table.Seat) tea.Model { return newBoard(s) },
    AI:        computerMove,               // optional: levels 1 to 3
    Sound:     moveSound,                  // optional: a sound file per move
}
```

### 1. The game

```go
type Game interface {
    Turn() int              // the seat to move; -1 once the game is over
    Play(move string) error // check the move fully; the error is shown to the player
    Outcome() Outcome       // Over, Winner (-1 for a draw) and Reason
}
```

Moves are strings, in the game's usual notation. **The kit saves only the list of moves** and rebuilds a game by replaying them, so your game needs no saving code, but `Play` must give the same result every time.

### 2. The board

A Bubble Tea model that reads and moves through its `*table.Seat`:

| `Seat` | What it gives you |
| --- | --- |
| `Game()` | The game (turn it into your type). Read only. |
| `MyTurn()` | Whether this viewer can move now |
| `Play(move)` | Make a move; show the error if it fails |
| `Perspective()` | The seat to draw from (flip the board for it). It **changes** when a spectator sits down, so re-check anything based on it in `Update`. |
| `Index` | The viewer's seat, or -1 for a spectator |
| `Players()`, `SeatName(i)`, `Moves()` | Who's playing, and the game so far |
| `Color(name, fallback)` | The viewer's theme colour |

- On a `table.ChangedMsg` (a move, a new game, a resignation), clear any selection and error.
- The `tea.WindowSizeMsg` is the board's exact space, after the kit's own header and footer. Draw no more than that.
- Every key reaches the board except **M** (the kit's menu) and Concord's own. Esc, Tab and Shift+Tab reach it only while it claims them (`ClaimedKeys()`): claim Esc while there's something to cancel, such as a selected piece.
- A board that takes typed moves (like chess's `:`) implements `table.Typer`: while `Typing()` is true, every key goes to it, M included.

Boards that have worked well:
- move a cursor with the arrow keys and hjkl;
- Enter picks a piece and then confirms the move;
- highlight the last move and the legal targets;
- one status line that says what to do next;
- the board drawn from the player's side, with pieces in theme colours.

### 3. The computer (optional)

`AI(g, level)` returns a legal move for the side to move, at level 1 (easy) to 3 (hard). It gets its own copy of the game and runs in a goroutine, so take your time, within reason: keep the hardest level under about three seconds. Make level 1 beatable.

## The arcade front door

Set `Rules.Arcade` and implement `table.ArcadeBoard` on your board, and the game gets the full Concord Arcade treatment: a title screen with attract mode, a menu, your own currency and shop, the Hall of Fame, how to play, options, and a results screen with rematches.

![The dominoes menu](images/game-menu.png)

```go
Rules.Arcade = &table.Arcade{
    Title: "TIC-TAC-TOE", Tagline: "THREE IN A ROW",
    HowTo: []string{"Three in a row wins."},
    Keys:  []arcade.Key{{Key: "1-9", Does: "place"}},
    Sounds: true,
    Reward: "GOLD STAR", Collection: "SETS",  // your currency and shop
    Unlockables: items,                       // piece sets, boards…
    Kinds: []table.Kind{{ID: "pieces", Label: "PIECES"}, {ID: "board", Label: "BOARD"}},
    Preview: preview,  // draws an unlockable in the shop
    Attract: attract,  // the title screen's animation
    Result:  result,   // "X WINS!", "CAT'S GAME!"
}

// table.ArcadeBoard: the kit draws everything around these.
func (b *Board) Draw(c *arcade.Canvas, x, y, w, h int)
func (b *Board) DrawSeat(c *arcade.Canvas, seat, x, y, w, h int) // a player's piece on their panel
func (b *Board) Status() string                                  // errors, in red
```

What else a board can add:

| Feature | How |
| --- | --- |
| **Instructions** in the status line | `table.Hinter`: `Hint() string` |
| **Callouts** after a move ("KING ME!") | `table.Animator`: `Animating() bool` while it shows. Skip it when `seat.Effects() != ""` (that player turned effects off). |
| **Each player's unlockables** | `seat.Equipped("pieces")` |
| **Game options** (board size, a clock, how many players) | `Arcade.Options`, shown on a NEW GAME screen before each game, remembered per player, and passed to `Rules.New` |
| **A chess clock** | `Rules.Clock`, returning each seat's time and increment from the options. The kit runs it, ends the game on time, and shows it. |
| **A board that grows** with the window | `Arcade.Grow = true`; pick your square size from the space you're given |
| **Three or four players** | Up to four `SeatNames`, and `Rules.MinSeats` below that. NEW GAME then asks how many play and who fills each seat. Report partners' wins in `Outcome.Team`. |
| **Shuffled deals or dice** | `Rules.Seeded`, then shuffle from `table.Seed(options)`, so a saved game replays the same |
| **Your own score panel** | `table.Panel`: `DrawPanel(c, x, y, w, h)` |

Draw from `seat.Frame()` (the kit's tick count) for blinking and animation, rather than keeping animation state. Under 64 × 24 cells, the kit falls back to a plain layout around your board's `View`.

Passes (your game's currency) are granted by the kit: one for each new achievement, for three wins in a row, and every ten games. Players spend them in a 1-of-3 draw of your unlockables, weighted towards common ones.

## Seating, and channel settings

Declare these channel settings in `plugin.toml` (the template has them):

| `key` | Values | What it does |
| --- | --- | --- |
| `seating` | `seats`, `challenge`, `private` | One shared table anyone can sit at; a lobby where people challenge each other; or private games only the players see |
| `allow_spectators` | boolean | Whether others can watch |
| `computer_opponent` | boolean | Whether the menu offers a game against the computer |
| `computer_level` | `easy`, `normal`, `hard` | The computer's default strength |

At a seats channel's shared table, someone who leaves the channel for 10 minutes gives up their seat (see [Walking away](Plugins-and-Games#playing)). The kit does that for you.

## Achievements

Paste `table.StandardAchievementsTOML` into `plugin.toml` for the standard set (a first win, ten wins, fifty wins, beating the computer, five wins in a row); the kit unlocks those itself. For your own, declare them in the manifest and return their IDs from `Rules.Awards`, which the kit calls for each player at the end of a game. Add the leaderboard too:

```toml
[leaderboard]
stat = "wins"
label = "Wins"
```

## Playing outside Concord

```go
if !underConcord {
    table.RunLocal(Rules, options)
    return
}
```

`RunLocal` runs the same board as a terminal game: two players on one keyboard, against the computer, or **over the network**. One player hosts (on port 7412, or any free port) and is shown their address and a 6-character code; the other joins with both. Both sides check every move, so they can't drift apart.

## Testing

- **The engine:** every rule on hand-built positions, notation in and out, and, for games that have them, move-count ("perft") tests against published numbers. Check the computer takes a win in one and blocks a loss in one at every level, and that the hardest level stays within time.
- **With the fake server:** two viewers open the pane, each presses **M** then **Enter** to sit, they play a few moves, and you check the frames. This catches perspective and cursor bugs. See [[Testing and Releasing]].
- **At small sizes:** no frame taller than the pane, and the kit's footer still showing.
