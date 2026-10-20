Concord servers and hubs speak plain HTTP and WebSockets; neither does TLS itself. To give people an encrypted `https` address (and a tidy domain name, on port 443), put a **reverse proxy** in front of them. The official server does this with a Cloudflare Tunnel.

Whatever proxy you use, it has to:
1. **Pass WebSockets through.** Clients connect to `/ws` for everything live (messages, voice signalling, plugins), and use `/api/...` for signing in. Hubs and the Grapevine use `/v1/...`.
2. **Keep connections open.** A Concord connection stays open as long as someone's signed in. Set the proxy's read timeout to an hour or more, or turn it off for `/ws`.
3. **Tell Concord who's visiting**, in a header, and set `real_ip_header` to match (below).

Then people add the server with your domain, **port 443** and **TLS on**.

## Caddy

Caddy gets a certificate by itself and passes WebSockets through without extra settings:

```caddy
chat.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

In `concord-server.toml`:

```toml
host = "127.0.0.1"                 # only the proxy can reach it
real_ip_header = "X-Forwarded-For"
```

## nginx

```nginx
server {
    listen 443 ssl;
    server_name chat.example.com;
    ssl_certificate     /etc/letsencrypt/live/chat.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/chat.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_read_timeout 1d;
        proxy_send_timeout 1d;
    }
}
```

In `concord-server.toml`: `host = "127.0.0.1"` and `real_ip_header = "X-Forwarded-For"`.

## Cloudflare Tunnel

A tunnel needs **no open ports at all**: a small program (`cloudflared`) on your machine connects out to Cloudflare, and Cloudflare sends your domain's visitors down it. It's how the official server runs, with the server, hub and `cloudflared` as three Docker containers.

1. Put your domain on Cloudflare.
2. In the Cloudflare dashboard, open **Zero Trust → Networks → Tunnels**, create a tunnel, and run the `cloudflared` command it gives you (or add it as a container next to Concord's).
3. Add a public hostname: `chat.example.com` → `http://localhost:8080` (or `http://server:8080` when `cloudflared` runs in the same Docker Compose project as the server).
4. In `concord-server.toml`:

   ```toml
   real_ip_header = "CF-Connecting-IP"
   ```

Cloudflare passes WebSockets through and keeps long connections open by default.

## Why `real_ip_header` matters

Behind a proxy, every visitor seems to come from the proxy's own address. Concord limits sign-in attempts per address, and logs each sign-in's address, so without the header one busy proxy address could lock everyone out at once.

`real_ip_header` tells Concord which header holds the visitor's real address. **Only set it when the server can be reached only through the proxy:** if the server's own port is also open to the internet, anyone could send that header with a made-up address. Binding the server to `127.0.0.1`, or using a tunnel with no open ports, makes sure of that.

## Listing a proxied server on the Grapevine

Set `public_host` to your domain and `public_port = 443` in `[grapevine]`. Port 443 tells hubs and clients to use `https` (see [[The Grapevine]]).

## A hub behind a proxy

The same applies to a hub, on port 7777: proxy it, and set `real_ip_header` in `grapevine-hub.toml`. Set `public_url = "https://hub.example.com"` too, so other hubs can reach it.
