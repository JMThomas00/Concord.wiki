The tools for keeping a server pleasant: dealing with members, cleaning up messages, and deciding how long messages are kept. Each tool needs a permission (see [[Roles and Permissions]]).

## Dealing with a member

Press **Enter** on someone in the member list for their menu, or use a command:

| Action | Command | Permission | What happens |
| --- | --- | --- | --- |
| **Mute** | `/mute @someone [minutes]` | Mute Members | They can't post. Without minutes, until `/unmute @someone`. |
| **Kick** | `/kick @someone [reason]` | Kick Members | A 5-second warning in the channel, then they're disconnected. They stay a member and can sign straight back in: a warning shot. |
| **Time out** | `/timeout @someone <minutes>` | Kick Members | Removed, and kept out for that long |
| **Ban** | `/ban @someone [reason]` | Ban Members | Removed, and kept out until `/unban @someone` |
| **Voice mute** | `/mute-voice @someone` | Mute Members | Silenced in voice. `/unmute-voice @someone` lifts it. |
| **Voice deafen** | `/deafen-voice @someone` | Deafen Members | Unable to hear (or speak) in voice. `/unmute-voice @someone` lifts it. |
| **Move in voice** | `/move-voice @someone <channel>` | Move Members | Moved to another voice channel |

Kicks, bans and timeouts sign the member out on every device at once.

**The usual escalation:** a kick is a warning shot. If the behaviour carries on, a timeout; if it still doesn't improve, a ban.

You can only act on members whose highest role ranks below yours (see [Who can moderate whom](Roles-and-Permissions#who-can-moderate-whom)), and never on the owner.

**Ctrl+B → Members** lists everyone who's joined: their roles, whether they're muted, and how many times they've been kicked. **F** filters the list and **S** searches it. The actions for the selected member are listed at the bottom.

## Messages

- **Delete a message:** **Alt+M**, select it, **D**. With **Manage Messages** you can delete anyone's; everyone can delete their own within 24 hours.
- **Lock a channel** so only people with Manage Messages can post: `/lock`, and `/unlock` to open it. Locking needs **Manage Channels** (moderators and up).
- **Pin** something everyone should see: `/pin [N]` pins the Nth most recent message (the newest if you leave it out), and `/unpin [N]` takes it down. Pinned messages show above the conversation.

Deleted messages disappear for everyone, but the server keeps a record of them.

## How long messages are kept

**Ctrl+B → Messages** sets the server's retention rules. People with **Manage Messages** can change them.

| Rule | What it does |
| --- | --- |
| **Time Retention (days)** | Messages older than this are deleted |
| **System Message Retention (days)** | The same, for Concord's own notices (joins, pins and so on) |
| **Max Messages Per Channel** | Only this many of each channel's newest messages are kept |

Leave a rule empty to never delete by it. A new server has no rules, so nothing is deleted until you set some.

- **Per channel:** a channel can have its own rules in place of the server's, or be **exempt** and keep everything.
- **Pinned messages are always kept.**
- **When it runs:** pruning runs on its own once a day (see `[message_pruning]` in the [[Configuration Reference]]). An administrator can also prune now, for the whole server or one channel, after confirming. The Messages page shows what past prunes removed.

Pruned messages are gone for good: back up first (see [[Backups and Upgrades]]) if you might want them.

## Titles and nicknames

- `/title @someone <title>` gives a member a title shown next to their name (**Manage Titles**). `/title @someone clear` removes it.
- Members set their own nickname with `/nick`, if their roles allow **Change Nickname** (everyone, by default). **Manage Titles** also lets you change other people's nicknames.

## Plugins

Plugins act with the server's permissions, so only give **Manage Plugins** to people you trust. See [[Managing Plugins]].
