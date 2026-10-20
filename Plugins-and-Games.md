Plugins add channels with games, boards and bots. A server's admins choose which plugins it runs, so what you see depends on the server. This page covers using them; to install them on a server, see [[Running a Server]], and to build one, see [[Plugin Quick Start]].

## Plugin channels

Plugin channels sit in the channel list with their own icons. There are two kinds:
- **Bot channels** look like ordinary chat. You talk, and the bot answers (an AI persona, a dice roller, and so on). Some bots also answer when you @mention them in other channels.
- **Pane channels** show the plugin's own screen in place of messages: a game, a board, a terminal app.

In a pane channel:
- **Tab into the pane** to give it your keys. The box under it says where your keys are going.
- **Esc** or **Shift+Tab** takes you back to the channel list, and **Tab** on to the members. A plugin can borrow these keys while it needs them (to cancel something, or while you fill in a form). The pane's title always says how to leave.
- **Ctrl+]** always hands your keys back to Concord.

Moving your focus out of the pane doesn't close it: it keeps updating while you read the member list or type elsewhere. Switching to another channel or server closes it.

## The games

Every game made alongside Concord follows the **Concord Arcade** style: a title screen, a menu, pixel art, chiptune sounds, and rewards to collect.

![The chess menu](images/chess-menu.png)

| Game | What it is |
| --- | --- |
| **Tic-tac-toe** | Pencil and paper in the schoolyard |
| **Checkers** | American checkers in a corner diner, with combo calls |
| **Tak** | The stone-stacking game, on boards from 3×3 to 8×8, in a stone garden |
| **Chess** | Speed chess in THE PARK, with a chess clock, and pieces drawn in pixels, fine pixels, symbols or letters |
| **Four in a Row** | On the boardwalk, with boards of 7×6, 8×7 or 9×7 |
| **Dominoes** | All Fives for two to four players (partners at four), on the front porch |
| **Grape Race** | A typing race on a drag strip: everyone types the same passage, with a garage of cars to unlock |
| **Reflex** | A high-noon quick draw: who reacts first? It runs in your own Concord (see [Plugin code](#plugin-code)) |

Other plugins: **Tukan** is a shared kanban board, and **Mynah** runs AI personas you can chat with.

### Playing

Tab into the game's pane and press **Enter** on its title screen. The menu depends on how the channel is set up:

| The channel's seating | The menu offers |
| --- | --- |
| **Seats:** one shared table | **1 PLAYER VS CPU**, and **TAKE A SEAT** at the channel's table (anyone else can sit in the other seat, or watch) |
| **Challenge:** a lobby | **2 PLAYERS** (challenge someone who's here; they accept or decline) and **WATCH** |
| **Private:** games only the players see | **NEW GAME** and **YOUR GAMES** |

Every menu also has the game's shop (its collection), **HALL OF FAME**, **HOW TO PLAY** (the rules and keys) and **OPTIONS** (your sound and effects).

![Before a game: the clock](images/chess-new-game.png)

Before a new game, a **NEW GAME** screen may ask for options: a chess clock, a board size, how many players (and whether each other seat is the computer or a person), and so on. Your choices are remembered for next time.

![A game against the computer](images/chess-game.png)

At the table:
- the status line under the board says what to do next;
- **M** opens the table menu: sit, stand, resign, rematch, add the computer, back to the lobby;
- the computer plays at **easy**, **normal** or **hard** (pick it with **← / →** on the menu).

When it's your turn and you're not watching, Concord notifies you. Games are saved, so a game survives anyone restarting.

**Walking away:** at a seats channel's shared table, if you leave the channel for **10 minutes**, you give up your seat, so others can play:
- with no game going, you're stood up;
- in the middle of a two-player game, you forfeit;
- with more players, the computer takes your seat so the others can finish.

Games against the computer, challenges and private games wait for you.

### Rewards

Each game has its own currency (Gold Stars, Tickets, Pebbles, Quarters, Sand Dollars, Bottle Caps, Pit Passes, Bounties) and its own shop of things to unlock: piece sets, boards, tile sets, cars.

You earn one for a new achievement, for three wins in a row, and every ten games. Spend it to draw one of three unlockables, picked by luck: common, rare or legendary. What you unlock is yours in that game on that server, and everyone else sees the game in their own choices.

## Achievements and leaderboards

**Settings → About**, then **A**, opens your achievements: Concord's own, plus every game's on every server you're on.

![Achievements](images/achievements.png)

- **SEARCH:** type to find an achievement (**/** jumps here).
- **SERVER:** All, Concord's own (kept on this computer), or one server.
- **PLUGIN:** All, or one game on that server.

**Tab / Shift+Tab** move between these rows, and **← / →** change them.

Pick one game on one server to see your stats and its leaderboard:
- **R** refreshes the leaderboard;
- **V** hides you from that server's leaderboards (or shows you again).

## Pictures and sounds

Plugins can show real pictures and play sounds.

- **Pictures** work in terminals that can display them: Kitty, WezTerm, iTerm2, and others with Sixel. Elsewhere you get a version made of coloured blocks. **Settings → Display → Plugin Pictures** chooses the method, or turns pictures off.
- **Sounds:** **Settings → Audio → Play Plugin Sounds** turns them off, and **Plugin Sound Volume** sets how loud they are. Each arcade game also has its own sound and effects settings under **OPTIONS**.

## Plugin code

A few plugins, like Reflex, run part of themselves **inside your Concord** for instant response: code, rather than a stream of screens from the server. That code is sandboxed:
- it can't touch your files, your network or other programs;
- it can only use what it declares (drawing in its pane, sounds, a little storage, talking to its own server half);
- it must be signed by the plugin's publisher, and Concord checks that signature.

The first time, the pane asks you:
- **A** to allow it;
- **N** for not now;
- **D** to never allow it.

Concord remembers your answer for that plugin, and asks again if its publisher or what it wants to use changes. **Settings → Display → Plugin Code** can turn it off everywhere, and **Plugin Code Answers** forgets your answers.

## Games outside Concord

The games are ordinary terminal programs too. With [Go](https://go.dev/dl/) installed:

```sh
go install github.com/JMThomas00/concord-chess@latest
concord-chess
```

Or download your system's zip from the game's Releases page. On their own, they play two people on one keyboard, against the computer, or **over the network**:
- one player hosts and is shown their address and a 6-character code;
- the other joins with that address and code.
