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

From the chat box (with the **Manage Roles** permission):
- `/create-role <name> [text|moderator|admin]` makes a role, optionally from a preset;
- `/role assign @someone <role>` and `/role remove @someone <role>` give and take roles;
- `/roles` lists them.

You can also press **Enter** on someone in the member list, then **R** to give a role or **E** to remove one.

### The presets

| Preset | Permissions |
| --- | --- |
| **text** | View channels, send messages, read history, add reactions, embed links, attach files |
| **moderator** | Everything in *text*, plus manage messages, kick members, mute members, move members, manage titles, pin messages |
| **admin** | Administrator: everything |

A new role without a preset gets the *text* permissions.

## @everyone

**@everyone** is every member's base. Its permissions are editable like any other role's: **Ctrl+B → Roles**, select it, **P**. That's the way to give everybody something, such as **Attach Files**, without a new role.

A new server's @everyone can:
- view channels, send messages and read history;
- **manage channels**: create, rename, move and delete them;
- change their own nickname;
- join voice, speak and use voice activity.

> **Running a public server?** Take **Manage Channels** away from @everyone, so only your moderators can create and delete channels.

## Who can moderate whom

Roles have a rank, from their position in the list. Concord only offers to kick, ban or mute members whose highest role ranks below yours. Administrators can moderate anyone who isn't an administrator, and nobody can moderate the owner.

## What each permission does

Concord's permission list includes a few that are planned but not built yet. The table says which ones the server actually checks today.

### General

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **View Channels** | See channels (and open plugin panes and threads) | Yes |
| **Manage Channels** | Create, rename, move, reorder and delete channels and groups, lock and unlock them, and change channel overrides | Yes |
| **Manage Roles** | Create, edit and delete roles, and give or take them | Yes |
| **Manage Server** | (planned) | Not yet |
| **Create Invite** | (planned: invites aren't built yet) | Not yet |
| **Kick Members** | `/kick` and `/timeout` | Yes |
| **Ban Members** | `/ban` and `/unban` | Yes |
| **Change Nickname** | Set their own nickname with `/nick` | Yes |
| **Manage Titles** | Give others titles (`/title`) and change others' nicknames | Yes |
| **Manage Plugins** | Install, update, remove and configure plugins | Yes |

### Text channels

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Send Messages** | Post messages | Yes |
| **Attach Files** | Share files with `/attach` | Yes |
| **Mention Everyone** | Notify everyone with `@everyone` | Yes |
| **Manage Messages** | Delete anyone's messages, post in locked channels, and set message retention | Yes |
| **Pin Messages** | Pin and unpin | Not yet: at the moment anyone can pin |
| **Send Messages in Threads**, **Create Threads** | (planned) | Not yet: anyone who can post can use threads |
| **Embed Links**, **Add Reactions**, **Use External Emoji**, **Read Message History** | (planned) | Not yet |

### Voice channels

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Connect** | Join voice channels | Yes |
| **Speak** | Talk in voice. Without it, members join server-muted. | Yes |
| **Mute Members** | Server-mute people in chat or voice, server-deafen them, and move them between voice channels | Yes |
| **Deafen Members**, **Move Members** | (covered by Mute Members for now) | Not yet |
| **Use Voice Activity** | (planned) | Not yet |

### Special

| Permission | Lets a member | Checked |
| --- | --- | --- |
| **Administrator** | Everything, skipping every other check, including running a manual prune | Yes |

## Per-channel overrides

A channel can change the rules for one role or one member: **Ctrl+B → Channels**, select the channel, **P**. Each permission there can be **Allow**, **Deny** or **Inherit** (use the role's normal setting).

When rules disagree, the most specific wins:
1. a rule for that member;
2. a rule for one of their roles;
3. the rule for @everyone;
4. their roles' normal permissions.

Owners and administrators ignore overrides.

The override editor currently offers **Send Messages**. Concord's server also applies overrides to Attach Files, View Channels, Connect and Speak, and the editor will offer those as it catches up.

**Locking** is simpler than an override: `/lock` (with Manage Channels) makes a channel read-only for everyone except people with **Manage Messages**, and `/unlock` opens it again. A locked channel shows 🔒.
