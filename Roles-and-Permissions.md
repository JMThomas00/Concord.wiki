Roles decide who can do what on your server. Everyone has the **@everyone** role. Other roles add permissions on top, and a member can do anything any of their roles allows.

Two kinds of member skip every check:
- the server's **owner** (the first account created);
- anyone with a role that has **Administrator**.

## Managing roles

**Ctrl+B → Roles**, on your server:

| Key | What it does |
| --- | --- |
| **C** | Create a role |
| **E** | Edit its name and colour |
| **P** | Edit its permissions |
| **D** | Delete it |

The list's order sets the order roles appear in the member list.

From the chat box (with the **Manage Roles** permission; giving, taking or changing an administrator role needs **Administrator**, see below):
- `/create-role <name> [text|moderator|admin]` makes a role, optionally from a preset;
- `/role assign @someone <role>` and `/role remove @someone <role>` give and take roles;
- `/roles` lists them.

You can also press **Enter** on someone in the member list, then **R** to give a role or **E** to remove one.

### The presets

| Preset | Permissions |
| --- | --- |
| **text** | View channels, send messages, read history, add reactions, embed links, attach files |
| **moderator** | Everything in *text*, plus manage channels, manage messages, kick members, mute, deafen and move members, manage titles, pin messages |
| **admin** | Administrator: everything |

A new role without a preset gets the *text* permissions.

## @everyone

**@everyone** is every member's base. Its permissions are editable like any other role's: **Ctrl+B → Roles**, select it, **P**. That's the way to give everybody something, such as **Attach Files**, without a new role.

A new server's @everyone can:
- view channels, send messages and read history;
- change their own nickname;
- join voice, speak and use voice activity.

Creating, deleting and locking channels is for moderators and up. (Before v0.1.3, @everyone had **Manage Channels**; updating takes it away once, and moderator roles made from the preset gain it. Give it back to @everyone if you want everyone to have it.)

## Who can moderate whom

Roles have a rank, from their position in the list. You can only kick, ban, mute, time out or move members whose highest role ranks below yours. Administrators can moderate anyone who isn't an administrator, and nobody can moderate the owner. The server checks this too (since v0.1.3), not just the menus.

**Only administrators make administrators.** Giving or taking a role that has **Administrator**, creating one, or changing or deleting one needs Administrator yourself (or being the owner). Manage Roles covers every other role.

## What each permission does

Concord's permission list includes a few that are planned but not built yet. The table says which ones the server actually checks today (v0.1.3); the Roles editor marks the others "(not yet)".

### General

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **View Channels** | Open plugin panes and threads | Partly: channels aren't hidden without it yet |
| **Manage Channels** | Create, rename, move, reorder and delete channels and groups, lock and unlock them, and change channel overrides | Yes |
| **Manage Roles** | Create, edit and delete roles, and give or take them (administrator roles need Administrator) | Yes |
| **Manage Server** | (planned) | Not yet |
| **Create Invite** | (planned: invites aren't built yet) | Not yet |
| **Kick Members** | `/kick` and `/timeout` | Yes |
| **Ban Members** | `/ban` and `/unban` | Yes |
| **Change Nickname** | Set their own nickname with `/nick` | Yes |
| **Manage Titles** | Give others titles (`/title`) | Yes |
| **Manage Plugins** | Install, update, remove and configure plugins | Yes |

### Text channels

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Send Messages** | Post messages | Yes |
| **Attach Files** | Share files with `/attach` | Yes |
| **Mention Everyone** | Notify everyone with `@everyone` | Yes |
| **Manage Messages** | Delete anyone's messages, post in locked channels, and set message retention | Yes |
| **Pin Messages** | Pin and unpin (Manage Messages also can) | Yes, since v0.1.3 |
| **Send Messages in Threads**, **Create Threads** | (planned) | Not yet: anyone who can post can use threads |
| **Embed Links**, **Add Reactions**, **Use External Emoji**, **Read Message History** | (planned) | Not yet |

### Voice channels

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Connect** | Join voice channels | Yes |
| **Speak** | Talk in voice. Without it, members join server-muted. | Yes |
| **Mute Members** | Server-mute people in chat or voice | Yes |
| **Deafen Members** | Server-deafen people in voice | Yes, since v0.1.3 (before, Mute Members) |
| **Move Members** | Move people to another voice channel | Yes, since v0.1.3 (before, Mute Members) |
| **Use Voice Activity** | (planned) | Not yet |

### Special

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Administrator** | Everything, skipping every other check, including running a manual prune and making other administrators | Yes |

## Per-channel overrides

A channel can change the rules for one role or one member: **Ctrl+B → Channels**, select the channel, **P**. Each permission there can be **Allow**, **Deny** or **Inherit** (use the role's normal setting).

When rules disagree, the most specific wins:
1. a rule for that member;
2. a rule for one of their roles;
3. the rule for @everyone;
4. their roles' normal permissions.

Owners and administrators ignore overrides.

The override editor offers **Send Messages**, **Attach Files**, **Pin Messages**, **Connect** and **Speak** (before v0.1.3, only Send Messages).

**Locking** is simpler than an override: `/lock` (with Manage Channels) makes a channel read-only for everyone except people with **Manage Messages**, and `/unlock` opens it again. A locked channel shows 🔒.
