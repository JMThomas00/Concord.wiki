![Concord's main window: servers, channels, a conversation and the member list](images/main.png)

**Concord is a chat app for your terminal.** It has servers, channels, voice, games and plugins. You drive it from the keyboard, and the mouse works too. Anyone can run a server: on a home PC, a Raspberry Pi or a VPS. Every server is independent, and one client and one profile sign you in to all of them.

The latest release is **v0.1.2**. Every version is on the [Releases](https://github.com/JMThomas00/Concord/releases) page, and the [website](https://concordchat.cc) has the tour.

## Start here

| You want to… | Read |
| --- | --- |
| **Chat** on Concord | [[Installing]], then [[First Steps]] and [[Getting Around]]. Then [[Chatting]], [[Voice]], [[Plugins and Games]] and the rest under *Using Concord* in the sidebar. |
| **Run a server** for your friends or community | [[Running a Server]] (the installer) or [[Running a Server with Docker]], then the rest of *Running a Server* in the sidebar |
| **Build a plugin**: a bot, a game or your own app in a channel | [[Plugin Quick Start]], then [[The Manifest]], [[The SDK]] and [[Building a Game]] |
| **Work on Concord** itself | [[Building from Source]] and [[Architecture]] |

## What's in Concord

- **Servers you own.** Every server is run by someone like you. There's no central account and no company in the middle.
- **Many servers at once.** Switch between them without dropping out of a voice call.
- **Chat that feels modern:** markdown, clickable links, replies, threads, edits, pins, `@mentions`, typing indicators and whispers.
- **Voice channels**, directly between the people in the call, with noise suppression and per-person volume.
- **Files shared peer to peer:** nothing is stored on the server.
- **Plugins and games:** chess, checkers, Tak, tic-tac-toe, Four in a Row, dominoes and a typing race, plus a kanban board and AI personas. Server admins install them from inside Concord, and anyone can build one with the SDK.
- **Tor:** give a server a private `.onion` address only invited people can find, and connect through Tor yourself, with bridges where Tor is blocked. See [[Using Tor]], [[Running a Server on Tor]] and [[What Concord Protects]].
- **Encrypted at rest:** new servers encrypt their database and back themselves up, encrypted.
- **The Grapevine:** an optional directory of public servers you can browse and join from the client.
- **40+ themes**, switched live, plus your own.

## The official server

`server.concordchat.cc` is the official Concord server. The installer offers to add it, and [[First Steps]] shows how to add it by hand.

## About this wiki

The wiki goes deeper than the [README](https://github.com/JMThomas00/Concord). It's written for four kinds of reader: people chatting, people running a server, plugin authors, and contributors, and the sidebar lists every page. Spotted something wrong or missing? [Open an issue](https://github.com/JMThomas00/Concord/issues).
