One line in a terminal installs Concord. The installer asks a few questions, installs what you picked, and gets you to your first server. This page covers the client: the app you chat in. To run a server too, the same installer does it; see [[Running a Server]].

![The installer's welcome screen](images/install-intro.png)

## The one-liner

**macOS and Linux**

```sh
curl -fsSL https://github.com/JMThomas00/Concord/releases/latest/download/install.sh | sh
```

**Windows** (in PowerShell)

```powershell
irm https://github.com/JMThomas00/Concord/releases/latest/download/install.ps1 | iex
```

Either one downloads the installer for your computer from the latest release, checks it against the release's published checksums (`SHA256SUMS`), and runs it.

## What it asks

![Choosing what to install](images/install-components.png)

1. **What to install on this machine:** the **client**, a **server**, a **hub**, or any mix. Space picks, Enter moves on. Most people only need the client.
2. **Where to put each one.** The suggested folders are:

   | | Windows | macOS and Linux |
   | --- | --- | --- |
   | Client | `%LOCALAPPDATA%\Programs\Concord` | `~/.local/share/concord` |
   | Server | `%USERPROFILE%\Concord\Server` | `~/concord/server` |
   | Hub | `%USERPROFILE%\Concord\Hub` | `~/concord/hub` |

3. **For the client:** how Concord should connect: normally, also through Tor for `.onion` servers, or everything through Tor. Any answer but *Normally* installs tor. See [[Using Tor]].
4. **For a server or hub:** its name, port and start-up mode, whether to reach the server over Tor too, and whether to list it on the Grapevine. [[Running a Server]] and [[Running a Server on Tor]] go through these.
5. **A review** of everything it's about to do. You can install, change your answers, or quit.

Then it works through a checklist, with a running commentary from the grapes.

## What it does

- Downloads the client (and anything else you picked) for your system, and checks each file's checksum.
- **On Linux,** installs any libraries the client is missing (GTK, for the Save As dialog), using your package manager (apt, dnf, pacman or zypper). It asks for your password once.
- **On macOS,** installs missing libraries with Homebrew.
- Puts `concord` on your `PATH`, so typing `concord` in a terminal starts it.
- **On Windows,** adds Concord to Windows Terminal's new-tab menu, and makes `concord` work in the window you installed from.
- Offers to add the official server, `server.concordchat.cc`, to your server list, and to open Concord when it's done.
- Prints a summary that stays in your terminal: where everything went and how to start it.

It also records what it installed in `~/.concord/install.json`, which updates and uninstalling use later.

## Your terminal

Concord runs in any modern terminal: Windows Terminal, iTerm2, Kitty, WezTerm, Alacritty, GNOME Terminal and the like.

- **Size:** the main window needs about **120 columns**. Game channels look best with a big window: their arcade screens need at least 64 × 24 cells inside the pane.
- **Font:** a monospace font with good Unicode coverage, such as JetBrains Mono, Cascadia Code or Fira Code.
- **Pictures:** plugins can show real pictures in terminals that support them (Kitty, WezTerm and iTerm2, plus any terminal with Sixel). Other terminals get a coloured block version.
- **Colours:** if Concord looks colourless, check whether `NO_COLOR` is set in your environment.

## Updating

- **From Concord:** on the login screen, press **Ctrl+U**. It shows what's installed and the latest release, and offers:
  - **U**: update to the latest release, keeping your settings;
  - **C**: configure (the installer's questions again, starting from your current settings);
  - **X**: uninstall.

  After updating the client, press **Enter** and Concord restarts in the new version.
- **From a terminal:** run the one-liner again. It updates whatever is installed and keeps your settings and data.

## Uninstalling

Press **Ctrl+U** on the login screen, then **X**, and type `uninstall` to confirm. That removes everything Concord installed on this machine:
- the programs;
- start-up entries;
- the `PATH` entry and the Windows Terminal profile;
- any server's data;
- your `~/.concord` folder: profiles, server list and settings.

## Just looking

Add `--dry-run` and the installer shows every step without changing anything:

```sh
curl -fsSL https://github.com/JMThomas00/Concord/releases/latest/download/install.sh | sh -s -- --dry-run
```

On Windows, set `$env:CONCORD_INSTALL_ARGS = "--dry-run"` before running the one-liner.

## Downloading by hand

Every [release](https://github.com/JMThomas00/Concord/releases) has these, plus `SHA256SUMS`:
- the client, server and hub for Windows, macOS and Linux;
- the server and hub for Linux on ARM and for Intel Macs.

Unzip the client and run `concord-client` from a terminal. [[First Steps]] picks up from there.

> **macOS:** macOS builds are newer and less tested than Windows and Linux. If something goes wrong, please [open an issue](https://github.com/JMThomas00/Concord/issues).

**Next:** [[First Steps]]
