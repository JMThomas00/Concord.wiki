Concord shares files **peer to peer**: the file goes straight from your computer to the person downloading it. Nothing is uploaded to or stored on the server.

That has one consequence worth knowing up front: **you need to be online for people to download what you've shared.** If you're signed out, they'll have to wait until you're back.

## Sharing a file

In the channel you want to share it in:

```text
/attach <path> [caption]
```

For example, `/attach /home/you/Pictures/board.png our setup`. Concord posts a line in the channel with the file's name, size and ID, and a ready-made `/download` command for others.

- **The path** can be a full path, or relative to the folder you started Concord from. `~` isn't expanded, so write out your home folder.
- **On Windows,** paths like `C:\Users\you\Documents\notes.txt` work.
- **Spaces:** put the path in double quotes, as Explorer's "Copy as path" does: `/attach "C:\Users\you\My Files\notes.txt"`.
- Concord remembers what you've shared (in `~/.concord/shared_files.json`), so your files stay downloadable after you restart Concord, as long as they're still where they were.
- Some servers only let certain roles share files (the **Attach Files** permission).

## Downloading a file

```text
/download <attachment-id>
```

Concord opens your system's **Save As** window, so you choose where it goes. If that window can't open (on a computer with no desktop, for example), the file goes to your Downloads folder, renamed if a file with the same name is already there.

The status bar shows the download's progress, and says when it's finished.

**Getting the ID:** IDs are long, so don't type them. Use **Alt+M**, select the file's message, and press **A** to copy its ID, then paste it after `/download`.

## How it works

The sender's and downloader's Concord connect to each other directly (WebRTC, the same way voice does), with the server only introducing them. The file then streams across that connection, so it's as private as a voice call: the server never sees what's in it. A direct connection does show each of you the other's IP address.

## Over Tor (v0.2.0)

When either of you is connected over Tor, a direct connection would show your address, so **the file goes through the server instead**. The server passes it along in pieces without keeping it, and Concord checks the file is exactly what was shared, as it always does. This happens by itself: `/download` says *through the server (Tor)*. It's slower than a direct transfer, and the server's admin could see the file as it passes. Both of you need v0.2.0 or later. See [[Using Tor]].
