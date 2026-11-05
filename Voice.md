Voice channels are for talking. Audio goes **directly between the people in the call**: the server introduces you and never carries the sound.

## Joining and leaving

In the channel list, select a voice channel (`♪`) and press **Enter**. Press **Enter** on it again to leave. `/join-voice [#channel]` and `/leave-voice` do the same.

- People in a call are listed at the top of the member list, under their channel. The channel shows how many are in it.
- **Your call stays connected while you look at other servers.** The status bar shows where you're talking, such as `🔊 The Vineyard › Lounge`. Joining voice on another server leaves the first call.
- On some servers you need a role to join voice, or to speak. Without permission to speak, you join muted.

## While you're in a call

| Key | What it does |
| --- | --- |
| **Ctrl+M** | Mute or unmute your microphone |
| **Ctrl+D** | Deafen: you hear nobody, and nobody hears you. Press it again to undeafen. |
| **← / →** on someone in the member list | Their volume, in 5% steps from 0% to 200% (it only changes what *you* hear) |
| **Enter** on someone in the member list | Their menu, including **V** for a volume slider |

There's no push-to-talk. Your microphone opens when you speak (voice activity detection).

The member list shows each person's level as they talk, and the connection quality for each person you hear (`◆◆◆◇` and the round-trip time). **Settings → Display → Voice Level** picks how levels are drawn (a bar, a slider you can click and drag, a wave, a ring, or nothing), and **Connection Quality** turns the quality marks on or off.

## Sounding good

**Settings → Audio** has everything about your sound:

![Settings → Audio](images/settings-audio.png)

| Setting | What it does |
| --- | --- |
| **Input / Output Device** | Your microphone and speakers or headphones (System Default follows your computer) |
| **Input Gain** | How loud your microphone is |
| **Output Volume** | How loud everyone else is |
| **Voice Activity Detection** | Opens your microphone only while you speak |
| **VAD Sensitivity** | How easily quieter speech opens it |
| **Noise Suppression** and its **Strength** | Fades out keyboards, fans and coughs while you talk (RNNoise). With it on, voice detection listens for speech rather than loudness, so typing doesn't open your mic. |
| **Echo Cancellation** and its **Strength** | Stops your speakers echoing back into the call. Turn it on if you're not using headphones. |
| **Codec Quality** | How much detail your voice carries: Low (24 kbps), Medium (48 kbps, the default), High (64 kbps) or Ultra (96 kbps). Higher sounds better and uses more data. |
| **Automatic Levelling** | Evens out quiet and loud talkers |

Changing your devices while you're in a call takes effect when you leave and join again.

## Under the hood

- Voice is WebRTC: each person in a call connects to each other person.
- Audio is Opus at 48 kHz in 20 ms frames, with error correction built in, so a dropped packet is barely heard.
- Your sound is cleaned up before it leaves: echo cancellation, gain, a low-cut filter (below 80 Hz), noise suppression, then levelling.
- **Everyone in a call needs a current version of Concord:** older versions can't play the newer audio packets.
- **Not over Tor:** calls connect people's computers directly, which shows each person's IP address to the others, so voice is off for a server you reach over Tor (see [[Using Tor]]).

## When voice won't connect

Most home networks connect directly, with no setup. Some routers and mobile networks (strict or "symmetric" NAT, carrier-grade NAT) can't, and then the call needs a **relay** (a TURN server) to pass the audio along. Relays are set up by the server's owner in the server's settings (`[voice]`); the official server has one.

If you join a call and hear nothing:
1. Check **Settings → Audio**: the right devices, and Output Volume above zero.
2. Check you're not deafened (**Ctrl+D**), and that the other person isn't muted.
3. On macOS, check your terminal has microphone permission (System Settings → Privacy & Security → Microphone).
4. If one person can never be heard, their network may need a relay. Ask the server's owner whether one is set up.

More in [[Troubleshooting]].

## Moderating voice

With the right role, in the member list or with commands:
- `/mute-voice @someone` and `/deafen-voice @someone` server-mute or server-deafen them; `/unmute-voice @someone` lifts both.
- `/move-voice @someone <channel>` moves them to another voice channel (admins).
