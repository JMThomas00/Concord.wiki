**Ctrl+S** opens Settings, from the main window or the login screen. **↑ / ↓** pick a section on the left, **Tab** moves into it, and **Tab** or **Esc** comes back. Each section lists its keys at the bottom, and changes are saved as you make them.

Settings live in `~/.concord/config.json` on your computer. Nothing here is sent to your servers.

## Theme

![Settings → Theme](images/settings.png)

More than 40 themes are built in: Dracula (the default), Alucard, Nord, Gruvbox, Catppuccin, Tokyo Night, Kanagawa, One Dark, Everforest, Solarized, Flexoki and many more, in dark and light versions.

- **↑ / ↓** preview each theme live, with its colours and a sample conversation; **Enter** keeps it, and **Esc** goes back to the one you had.
- **Ctrl+T** in the main window opens the same list.
- `/theme <name>` switches straight to a theme by name.

### Terminal Default

**Terminal Default** uses your terminal's own colours, and follows them: change your terminal's theme (or your desktop's, if your terminal follows it), and Concord changes on the next redraw, with no restart.

### Your own theme

Put a `.toml` file in `~/.concord/themes/` (make the folder if it's not there), and it appears in the list, with no rebuild. A file with a built-in theme's name replaces that theme. Start from a copy of [`dracula.toml`](https://github.com/JMThomas00/Concord/blob/main/internal/themes/themes/dracula.toml), which has every field:

```toml
[meta]
name    = "My Theme"
author  = "you"
variant = "dark"          # or "light"

[colors]
background = "#282A36"
foreground = "#F8F8F2"
purple     = "#BD93F9"
# ...

[semantic]
chat_mention = "#FF79C6"
# ...
```

## Notifications

**Desktop notifications** are your system's own pop-ups:
- **Desktop Notifications:** Off, Mentions Only, or All Messages.
- **Notify From:** all connected servers, or only the one you have open.

You're never notified about the channel you're already reading.

**Message toasts** are Concord's own cards for messages elsewhere and for mentions:
- whether they show at all, and from where;
- which side of the window they appear on;
- how much they show (who, where and the message);
- their order.

Click a card to open its channel, or press **Ctrl+X** to dismiss the bottom one.

**Sounds:**
- an alert sound for messages in other channels, and one for @mentions, each picked from a list;
- a terminal bell when you're mentioned;
- turning sounds off altogether, or keeping them for mentions only.

**Thread Replies in the Channel** posts a line in a channel when someone replies in one of its threads (off by default).

**Muted Servers & Channels** silences the sounds and desktop notifications of whole servers or single channels, and gives a server its own sounds.

## Display

![Settings → Display](images/settings-display.png)

| Setting | What it does |
| --- | --- |
| **Timestamp Format / Style** | 12- or 24-hour, absolute (date and time) or relative ("Today at 15:04") |
| **Message Density** | Compact, Normal or Spacious |
| **Show Avatars** | A coloured circle before each name |
| **Date Separators** | A `──── Today ────` line between days |
| **Message Grouping Gap** | How long before the same person's next message gets its own header |
| **Show Members Panel**, **Server List Panel**, **Members Panel** | Which side panels show, and whether they're expanded (also **[** and **]**) |
| **Voice Level** | How people's voice levels are drawn: a bar, a slider, a wave, a ring, or nothing |
| **Connection Quality** | The `◆◆◆◇` quality marks for people in your call |
| **Panel Animations** | Whether Settings and Server Settings slide in |
| **Typing Animation** | The style of the "someone is typing" indicator |
| **Surprise Me** | How lively the login screen is: Full, Calm, or Off (no animation) |
| **Loading Screen**, **Screensavers** | The launch screen, and the screensavers that start after 90 seconds idle on the login screen |
| **Plugin Pictures** | How plugins' pictures are shown, or off |
| **Plugin Code**, **Plugin Code Answers** | Whether plugin code may run (Ask or Never), and forgetting the answers you've given (see [Plugin code](Plugins-and-Games#plugin-code)) |

## Audio

Devices, volume, voice detection, noise suppression, echo cancellation, quality and plugin sounds. Every setting is explained on the [[Voice]] page.

## Manage Servers

Your server list:

| Key | What it does |
| --- | --- |
| **Ctrl+N** | Add a server |
| **E** | Edit its name, address, port or TLS |
| **D** | Remove it from your list (your account on it stays) |
| **P** | Ping it |
| **S** | Its own notification sounds |
| **B** | Browse the Grapevine for public servers |
| **O** | Switch a server between its normal address and its `.onion` address (v0.2.0; see [[Using Tor]]) |
| **Shift+↑ / ↓** | Reorder |

## About

Your Concord's version and build, and the current server's. Also on this page:
- **Your mood:** the five-character code that decided how this launch looked. **L** locks a mood you like, and **N** picks a new one.
- **Your collection:** how many loading screens, banners, backgrounds, grape styles, screensavers and easter eggs you've seen.
- **Achievements:** press **A** to open them, with every game's achievements and leaderboards (see [Achievements and leaderboards](Plugins-and-Games#achievements-and-leaderboards)).

## Network (v0.2.0)

Tor: whether to use it **where needed** (`.onion` servers, and servers switched to it with **O** in Manage Servers) or for **everything**, and **bridges** (Snowflake, obfs4 or your own) for places that block Tor. It shows how tor is doing, and **T** starts it now. Everything is on [[Using Tor]].

## Help & Guide

A quick guide inside Concord: how to get around and the keys worth knowing, with the wiki's pages named for the rest. [[Shortcuts and Commands]] has every key and command.
