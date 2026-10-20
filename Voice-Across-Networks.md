Concord's voice calls go **directly between the people in them**: your server only introduces them. On most home networks that just works. Some networks can't take a direct connection, and for those a **relay** passes the audio along. This page is for server owners setting one up.

## How a call connects

When someone joins a voice channel, their Concord and each other person's try a few ways to reach each other (this is WebRTC's ICE):

1. **Directly**, on the same network.
2. **Through the routers**, with a **STUN** server's help: STUN tells each side its public address, and most home routers then let the call through. Concord uses Google's public STUN server unless you choose another.
3. **Through a relay**, a **TURN** server, when the first two fail. The relay receives each person's audio and passes it on.

The third is needed when someone is behind a strict router ("symmetric NAT"), as many offices, schools, mobile networks and phone hotspots are. Without a relay, that person connects to nobody, or only to some people.

## Choosing a relay

Add one of these to the `[voice]` section of `concord-server.toml`, and restart the server. Clients get the relay's details when they join voice, with nothing to set up on their side.

### Cloudflare's TURN service (the easiest)

Works wherever your server runs, with nothing to host. At the time of writing, the first 1,000 GB a month are free, which is a lot of voice.

1. In the Cloudflare dashboard, open **Realtime → TURN** and create a key.
2. Copy its key ID and API token into:

   ```toml
   [voice]
   cloudflare_turn_key_id = "..."
   cloudflare_turn_token  = "..."
   ```

The server asks Cloudflare for logins that expire after a day, so the token itself never reaches clients. The official server uses this.

### Your own coturn

[coturn](https://github.com/coturn/coturn) is the usual self-hosted relay. Run it with `use-auth-secret` and a `static-auth-secret`, then:

```toml
[voice]
turn_urls   = ["turn:turn.example.com:3478"]
turn_secret = "the same value as coturn's static-auth-secret"
```

From that secret, the server makes logins that expire after a day. The relay needs its ports open to the internet (3478, plus coturn's relay port range): a Cloudflare Tunnel can't carry relay traffic.

### Any TURN service with a fixed login

```toml
[voice]
turn_urls     = ["turn:turn.example.com:3478", "turns:turn.example.com:5349"]
turn_username = "concord"
turn_password = "..."
```

Simple, but every client receives that login.

### STUN servers

To use other STUN servers than Google's:

```toml
[voice]
stun_urls = ["stun:stun.example.com:3478"]
```

Use **one** TURN option at most.

## Checking it works

The best test is a real call with someone on a phone hotspot (a common strict network), with their computer tethered to it. If they can hear and be heard, the relay is doing its job.

The member list shows each person's connection quality (`◆◆◆◇` and the round-trip time) once you're connected. A relayed call is often a little slower than a direct one, and still perfectly usable.

## Privacy and cost

- A relay passes the audio along but can't listen to it: WebRTC encrypts the audio end to end.
- Only calls that need the relay use it, so its bandwidth is usually small. A voice call uses a few kilobytes a second per person.
