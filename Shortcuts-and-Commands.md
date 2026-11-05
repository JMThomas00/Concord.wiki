Every key and slash command in one place. In Concord, `/help` searches the commands, and **Settings → Help & Guide** has the guide.

## Everywhere

| Key | What it does |
| --- | --- |
| `Tab` / `Shift+Tab` | Next / previous panel |
| `Esc` | Close, cancel, go back |
| `Ctrl+S` | Settings |
| `Ctrl+X` | Dismiss the bottom notification card |
| `Ctrl+Q` | Quit |

## Login screen

| Key | What it does |
| --- | --- |
| `Enter` | Unlock and sign in |
| `Ctrl+P` | Profiles: switch, add, edit, forget |
| `Ctrl+F` | Forgot password |
| `Ctrl+U` | Updates: update, reconfigure or uninstall |
| `Ctrl+G` | Browse the Grapevine |
| `Ctrl+R` | A new banner |

## Main window

| Key | What it does |
| --- | --- |
| `Ctrl+T` | Theme browser |
| `Ctrl+B` | Server Settings (admins) |
| `Ctrl+N` | Add a server |
| `[` / `]` | Hide or show the server list / member list |
| `Ctrl+M` / `Ctrl+D` | Mute / deafen yourself in voice |
| `Alt+M` | Message navigation |
| `Alt+T` | This channel's threads |
| `Ctrl+]` | Hand your keys back from a plugin pane |

### Channel list

| Key | What it does |
| --- | --- |
| `↑` / `↓` | Move (and open the channel) |
| `Enter` | Join or leave a voice channel |
| `←` / `→` (or `h` / `l`) | Collapse / expand the group |
| `Shift+↑` / `Shift+↓` | Move the channel up or down in its group (moderators) |

### Messages and the message box

| Key | What it does |
| --- | --- |
| `Enter` | Send |
| `Ctrl+J` | New line |
| `PgUp` / `PgDn` | Scroll |
| `@` | Mention someone (`↑`/`↓` pick, `Enter` or `Tab` accepts) |
| `/` | Start a command |

### Message navigation (Alt+M)

| Key | What it does |
| --- | --- |
| `↑` / `↓` | Select a message |
| `R` | Reply |
| `T` | Reply in its thread |
| `E` | Edit (your own) |
| `D` | Delete |
| `C` / `Ctrl+C` | Copy the message |
| `L` | Open its links |
| `A` | Copy a shared file's ID |
| `Enter` | Expand or minimise a thread; on other messages, go inside it to select text (`Shift+←/→`, then `Ctrl+C`) |
| `Esc` | Leave |

### Member list

| Key | What it does |
| --- | --- |
| `↑` / `↓` | Select someone |
| `←` / `→` | Their volume, if they're in your call |
| `Enter` | Their menu: **W** whisper, and with permission **M** mute, **K** kick, **B** ban, **R** / **E** give or remove a role, **X** / **D** voice mute or deafen, **V** volume |

## Grapevine browser

| Key | What it does |
| --- | --- |
| `↑` / `↓` | Move through servers |
| `Enter` | A server's details |
| `A` | Join |
| `/` | Search |
| `S` | Sort |
| `Tab` / `Shift+Tab` | Category |
| `H` / `L` | Switch hub |
| `+` / `X` | Add / remove a hub |
| `R` | Refresh |

## Server Settings (Ctrl+B)

| Section | Keys |
| --- | --- |
| Channels | `C` create, `E` edit, `M` move, `P` permissions, `D` delete, `Shift+↑/↓` reorder |
| Roles | `C` create, `E` edit, `P` permissions, `D` delete |
| Members | `F` filter, `S` search, plus the actions listed at the bottom |
| Plugins | `I` install, `U` update, `R` restart, `T` on/off, `X` uninstall (twice), `S` rescan, `Enter` the plugin's page |
| About | `B` back up now, `K` show the backup key (`C` copies it), `T` new Tor access key (twice), `R` restart (twice), `U` update (twice), `S` check again |

## Slash commands

### Everyone

| Command | What it does |
| --- | --- |
| `/help [search]` | Find a command |
| `/whisper @user <message>` (`/w`) | A private message that isn't stored |
| `/links [N]` | Links from the last N messages |
| `/threads` | This channel's threads |
| `/theme [name]` | The theme browser, or a theme by name |
| `/status <message>` | Your status (`/status clear` removes it) |
| `/nick <nickname>` | Your nickname here (`/nick clear` removes it) |
| `/attach <path> [caption]` | Share a file (see [[Sharing Files]]) |
| `/download <id>` | Download a shared file |
| `/mute` / `/unmute` | Hide or show this channel's unread badges |
| `/join-voice [#channel]` / `/leave-voice` | Join or leave voice |
| `/mood [#CODE]` | Share today's mood, or take someone's for your next launch |
| `/vintage` | Your time on Concord, as a wine-tasting note |
| `/collection` | Share what you've collected |

### Moderators

| Command | What it does |
| --- | --- |
| `/create-channel <name>` | Make a text channel |
| `/create-group <name>` | Make a channel group |
| `/rename-channel <name>` | Rename this channel |
| `/move-channel <group>` | Move this channel into a group |
| `/delete-channel` | Delete this channel |
| `/delete-group <name>` | Delete an empty group |
| `/lock` / `/unlock` | Only moderators can post here / everyone can |
| `/pin [N]` / `/unpin [N]` | Pin or unpin the Nth most recent message |
| `/kick @user [reason]` | Remove someone (they can come back) |
| `/timeout @user <minutes>` | Keep someone out for a while |
| `/mute @user [minutes]` / `/unmute @user` | Server-mute a member |
| `/mute-voice @user`, `/deafen-voice @user`, `/unmute-voice @user` | Voice moderation |

### Admins

| Command | What it does |
| --- | --- |
| `/roles` | List the roles |
| `/role assign @user <role>`, `/role remove @user <role>` | Give or take a role |
| `/create-role <name> [text\|moderator\|admin]` | A new role, optionally from a preset |
| `/title @user <title>` | A custom title (`/title @user clear` removes it) |
| `/ban @user [reason]` / `/unban @user` | Ban or unban |
| `/move-voice @user <channel>` | Move someone to another voice channel |

There are a few hidden commands too. We'll let you find those. 🍇
