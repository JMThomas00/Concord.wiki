Everything about messages: writing them, replying, threads, editing, links, whispers and notifications. For finding your way around the window first, see [[Getting Around]].

## Writing a message

Type in the box under the conversation and press **Enter** to send.

- **New line:** **Ctrl+J**. It works the same in every terminal. Ctrl+Enter or Shift+Enter work in some, but many (Windows Terminal included) can't tell them from a plain Enter.
- **Scrolling back:** **PgUp / PgDn**, or the mouse wheel.
- **Pasting** is safe: tabs and new lines in pasted text stay in the message rather than moving focus or sending it.

### Markdown

Messages understand markdown:

| You type | You get |
| --- | --- |
| `**bold**`, `*italic*` | **bold**, *italic* |
| `` `code` `` | inline code |
| ```` ``` ```` on its own line, then code, then ```` ``` ```` | a code block |
| `- item` or `1. item` | lists |
| a web address | a link you can Ctrl+click in most terminals |

### Mentions

Type **@** and a list of members pops up. **↑ / ↓** pick one, **Enter** or **Tab** puts it in, and **Esc** closes the list. A message that mentions you is highlighted, and you're notified (see [Notifications](#notifications)).

## Acting on a message

**Alt+M** starts message navigation: the newest message is selected, and **↑ / ↓** move through them.

![Message navigation: a message selected](images/msgnav.png)

| Key | What it does |
| --- | --- |
| **R** | Reply: the message is quoted above the box, and your reply goes under it |
| **T** | Reply in its thread (below) |
| **E** | Edit it (your own messages). Edited messages are marked as edited. |
| **D** | Delete it: your own, within 24 hours, or anyone's with the Manage Messages permission. Concord asks first. |
| **C** or **Ctrl+C** | Copy the whole message |
| **L** | Open its links (a list if there's more than one) |
| **A** | Copy a shared file's ID, for `/download` (see [[Sharing Files]]) |
| **Enter** | Go inside the message: **← / →** move, **Shift+← / →** select text, **Ctrl+C** copies the selection |
| **Esc** | Leave message navigation |

**Pins:** moderators pin with `/pin [N]` (the Nth most recent message) and unpin with `/unpin [N]`. Pinned messages show in a strip above the conversation.

## Threads

A thread is a side conversation that stays in one place, under the message that started it.

- **Start or join one:** **Alt+M**, select the message, press **T**, and type. The box says **Replying in thread** until you press **Esc**.
- **In the conversation,** a thread is a box. Minimised, it shows the first message and the latest reply, with the reply count in its top edge (marked **new** when there's something you haven't read). **Enter** on its first message, or a click on its edge, expands or minimises it.
- **Finding threads:** new messages push threads up out of sight, so the chat box's bottom edge counts the channel's active and unread threads. **Alt+T** (or `/threads`) lists them all; **Enter** opens one, ready to reply.
- **Following:** you follow threads you start, reply in, or are mentioned in. Only those count as unread and notify you. **Settings → Notifications → Thread Replies in the Channel** can also post a line in the channel when someone replies (off by default).

## Links

Web addresses in messages are real links: Ctrl+click opens them in terminals that support it (Windows Terminal, iTerm2, Kitty, WezTerm and others).

To open a link from the keyboard, use **Alt+M → L** for one message, or `/links [N]` for the last N messages in the channel (20 if you don't say). In the link list:
- **↑ / ↓** and **Enter** open the highlighted link, and **1–9** open the link on that row;
- **C** copies a link;
- **/** filters as you type, and **A / D** sort.

## Whispers

`/whisper @someone message` (or `/w`) sends a private message that only you and they see, marked `[DM]`. Whispers aren't stored anywhere: if they're offline, it's lost.

## Your name and status

- `/nick <name>` sets your nickname on this server; `/nick clear` removes it.
- `/status <message>` sets a status that others see; `/status clear` removes it.
- Admins can give someone a title with `/title @someone <title>`.

## Notifications

- **In Concord:** cards in the bottom-left corner for new messages elsewhere, mentions (with a yellow border) and achievements. Click one to go there, or press **Ctrl+X** to dismiss the bottom one.
- **On your desktop:** **Settings → Notifications** can show your system's own notifications for mentions or for every message, from every server or only the one you're looking at. You're never notified about the channel you're already reading.
- **Sounds:** a sound or a terminal bell for messages and mentions, also in **Settings → Notifications**.
- **Quieter channels:** `/mute` in a channel hides its unread badges; `/unmute` brings them back. **Settings → Notifications → Mute Manager** silences the sounds and desktop notifications of whole servers or single channels.

More on these in [[Settings and Themes]].

## Commands

Type **/** to start a command, and `/help` to search them all. The full list is in [[Shortcuts and Commands]].

## Moderating

If your role allows it:
- **Delete** anyone's message (**Alt+M**, then **D**).
- **Lock a channel** so only moderators can post: `/lock`; `/unlock` reverses it. A locked channel shows 🔒.
- **Mute, kick or time out** a member: `/mute @someone [minutes]`, `/kick @someone [reason]`, `/timeout @someone <minutes>`. Or press **Enter** on them in the member list for their menu.

Admins also have `/ban`, `/unban` and role commands. See [[Shortcuts and Commands]].
