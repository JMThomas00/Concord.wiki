Common problems and what to do about them. If yours isn't here, see [Still stuck?](#still-stuck) at the bottom.

## Connecting

**"Can't connect" to a server**
- Check the address, port and TLS setting (**Settings → Manage Servers**, then **E**). Servers reached over `https` (like the official one, on port 443) need TLS on; a server on your own network usually needs it off.
- Ask the server's owner whether it's running. On their side, the server must be reachable on that port: a router port forward, a firewall rule, or a proxy (see [[Running a Server]]).
- **Ctrl+R** in the main window retries a server straight away, rather than waiting for the next automatic retry.

**Signed in under a different name**
The status bar tells you when a server signs you in under a name that isn't your profile's alias. It means that server's account for your email was made by someone else, or under an old name. Use a different email (a different profile) there. See [[Accounts and Profiles]].

**"Wrong password" when unlocking**
The login screen's password is your profile's. If you've forgotten it, press **Ctrl+F**.

## Lag

**Plugin panes or games feel slow**
Every key you press in a plugin pane goes to the server and back, so a slow route between you and the server shows up as lag. Check whether others on the same server see it too, and try from another network (a phone hotspot or a VPN). If it's fast there, the slow part is between your internet provider and the server's host, not Concord or the server.

## Looks wrong

**Everything is colourless**
Check whether the `NO_COLOR` environment variable is set: Concord respects it. Also make sure your terminal supports 256 colours or more (every modern one does).

**The layout is squashed or broken**
- Make the window bigger: Concord's main window needs about **120 columns**. **[** and **]** hide the side panels for more room.
- Use a monospace font with good Unicode coverage (JetBrains Mono, Cascadia Code, Fira Code). Missing characters show as boxes or question marks.

**A game says "Enter to play" instead of its title screen**
Arcade screens need a pane of at least 64 × 24 cells. Make the window bigger, or hide the side panels with **[** and **]**.

**Pictures in plugins show as coloured blocks**
Your terminal can't show real pictures. Kitty, WezTerm, iTerm2 and terminals with Sixel support can. You can also choose the method in **Settings → Display → Plugin Pictures**.

## Voice

**Nobody can hear me, or I can't hear anyone**
- **Settings → Audio:** check the input and output devices, and that Output Volume isn't zero. Changing devices during a call takes effect after you leave and rejoin.
- Make sure you're not muted (**Ctrl+M**) or deafened (**Ctrl+D**).
- **macOS:** your terminal needs microphone permission (System Settings → Privacy & Security → Microphone).

**One person can never be heard**
Their network (or yours) may block direct connections. Calls then need a relay, which the server's owner sets up (see [[Voice]]). Also make sure everyone has a current version of Concord: older versions can't play the newer audio.

**My microphone picks up typing**
Turn on **Noise Suppression** in **Settings → Audio**. With it on, Concord opens your microphone for speech, not for noise. Lower **VAD Sensitivity** if it still triggers.

## Plugins

**"…'s code stopped"**
A plugin's code running in your Concord crashed, or took too long. Leave the channel and come back to start it again. If it keeps happening, tell the server's admins, mentioning the message.

**"Plugin is not currently running"**
The server's plugin has stopped or is restarting. Wait a moment; if it doesn't come back, tell the server's admins.

## Installing and updating

**`concord` isn't found after installing**
Open a new terminal window: the installer added it to your `PATH`, but windows that were already open don't see that (except the PowerShell window you installed from, on Windows).

**macOS says a downloaded program is from an unidentified developer**
Run `xattr -d com.apple.quarantine <program>` once.

**Something went wrong while installing**
Run the one-liner again: it picks up where things are, and keeps your settings. Add `--dry-run` to see each step without changing anything.

## Still stuck?

- Concord writes a log to `~/.concord/concord-client.log`. The end of it usually says what went wrong.
- **Settings → About** shows your version, and the server's.
- [Open an issue](https://github.com/JMThomas00/Concord/issues) with what you did, what happened, the version, and the relevant part of the log. Take out anything private first.
