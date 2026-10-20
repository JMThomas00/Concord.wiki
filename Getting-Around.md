Concord's main window, and how to move around it from the keyboard. Every mouse action has a key, and the mouse works too: click to select, scroll to read back.

![The main window](images/main.png)

## The window

From left to right:

| Panel | What's in it |
| --- | --- |
| **Servers** | Every server in your list. The dot shows whether you're connected. |
| **Channels** | The current server's channels, in collapsible groups. `#` is a text channel, `♪` a voice channel, and other icons are plugin channels (games, boards, bots). |
| **Messages** | The conversation in the current channel, with the message box underneath. In a plugin channel, this is the plugin's pane. |
| **Members** | Who's online and offline, with roles. People in voice show their level and volume here. |

The **status bar** along the bottom shows your connection, your name on this server (like `merlot#3327`), and the keys you'll want most.

## Moving around

**Tab** moves focus from panel to panel, and **Shift+Tab** goes back:

```text
Servers → Channels → Messages → message box → Members → Servers …
```

The focused panel has a brighter border. Inside a panel:

- **↑ / ↓** move through the list. In Channels, moving onto a channel opens it.
- **Enter** on a server switches to it; on a voice channel, it joins (or leaves, if you're in it).
- **← / →** in Channels collapse or expand the current group. Clicking a group's name does the same.
- **Esc** closes or cancels whatever is open.

**[** and **]** hide or show the server list and the member list, for more room.

## Messages

Type in the message box and press **Enter**. **Ctrl+J** adds a new line.

**Alt+M** turns on message navigation: **↑/↓** select a message, and keys act on it (reply, edit, delete, open links, pin, copy). The keys for each action are listed at the bottom while it's on. Two worth knowing:
- **T** replies in a thread, a side conversation kept in one box under the message. **Enter** on a thread's first message expands or collapses it, and **Alt+T** lists every thread in the channel.
- **A** copies a shared file's ID, for `/download`.

Type **`/`** to start a command. **`/help`** opens a searchable list of every command.

More on messages, threads, links and notifications: [[Chatting]].

## Voice

Select a voice channel (`♪`) and press **Enter** to join it. **Enter** again leaves.
- **Ctrl+M** mutes you; **Ctrl+D** deafens you (you hear nobody, and nobody hears you).
- **Each person's volume:** Tab to the member list, select someone in the call, and press **← / →**.

Your call stays connected while you look at other servers. The status bar shows where you are, such as `🔊 The Vineyard › Lounge`. More: [[Voice]].

## Plugin channels

Plugin channels show the plugin's own screen (a game, a board, a terminal app) in place of messages.

![A game channel: the dominoes arcade menu](images/game-menu.png)

- **Tab into the pane** to give it your keys. The box under it says where your keys are going.
- **Esc and Shift+Tab** take you back to the channel list, and **Tab** on to the members. A plugin can borrow these keys while it needs them (to cancel something, or to fill in a form). The pane's title always says how to leave.
- **Ctrl+]** always hands your keys back to Concord, whatever the plugin is doing.

Leaving the pane doesn't close it: it keeps updating while your focus is elsewhere. Switching channel closes it. More: [[Plugins and Games]].

## Settings and server settings

- **Ctrl+S** opens your **Settings**: theme, notifications, display, audio, your server list (Manage Servers), About, and the full Help & Guide.
- **Ctrl+T** jumps straight to the theme browser. **↑ / ↓** preview each theme live; **Enter** applies it.
- **Ctrl+B** opens **Server Settings** for the current server, if you're an admin there: channels, roles, members, messages, plugins and the server's own About.

![Settings](images/settings.png)

## The essential keys

| Key | What it does |
| --- | --- |
| `Tab` / `Shift+Tab` | Next / previous panel |
| `↑` `↓` `Enter` `Esc` | Move, open, close |
| `←` / `→` (channels) | Collapse / expand a group |
| `Ctrl+S` | Settings |
| `Ctrl+T` | Theme browser |
| `Ctrl+B` | Server Settings (admins) |
| `Ctrl+N` | Add a server |
| `[` / `]` | Hide or show the server list / member list |
| `Alt+M` | Message navigation (reply, edit, delete, links, pin, copy) |
| `Alt+T` | This channel's threads |
| `Ctrl+J` | New line in a message |
| `Ctrl+M` / `Ctrl+D` | Mute / deafen yourself in voice |
| `Ctrl+]` | Hand your keys back from a plugin pane |
| `Ctrl+X` | Dismiss a pop-up notice |
| `Ctrl+Q` | Quit |

**On the login screen:** `Ctrl+P` profiles, `Ctrl+F` forgot password, `Ctrl+U` updates, `Ctrl+G` browse the Grapevine, `Ctrl+R` a new banner.

Every key and command: [[Shortcuts and Commands]].
