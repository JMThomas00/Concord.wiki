The repository's `Dockerfile` and `docker-compose.yml` run a Concord server and a Grapevine hub as two containers from one image. The official server runs exactly this way. The client is a terminal app, so it isn't containerised; install it with the [[Installing]] one-liner wherever you chat.

You'll need Docker with the Compose plugin, and `git`.

## One-time setup

**1. Get the code and build the image.**

```sh
git clone https://github.com/JMThomas00/Concord.git
cd Concord
docker build -t concord .
```

**2. Make the data folders, owned by the container's user (uid 10001).**

```sh
mkdir -p server-data server-secrets hub-data
sudo chown 10001:10001 server-data server-secrets hub-data
```

`server-secrets/` holds the database key (v0.2.0: the database is encrypted). It's kept apart from `server-data/`, so a copy of the data folder alone can't be read.

Skip this and both containers crash-loop with SQLite's misleading `unable to open database file: out of memory (14)`.

**3. Write the server's settings** by running its setup wizard once:

```sh
docker run -it --rm -v "$(pwd)/server-data:/app/data" -v "$(pwd)/server-secrets:/app/secrets" \
  -e CONCORD_DATABASE_KEY_FILE=/app/secrets/concord-database.key concord concord-server
```

Answer the questions: the terms, the server's name, host and port, email, and the Grapevine. **Set the host to `0.0.0.0`** so it's reachable from outside the container. When it says it's listening, press **Ctrl+C**. `server-data/concord-server.toml` now exists, and the server skips the wizard from now on.

**4. Do the same for the hub** (skip this if you don't want one, and remove the `hub` service from the compose file):

```sh
docker run -it --rm -v "$(pwd)/hub-data:/app/data" concord concord-hub
```

**5. Start both:**

```sh
docker compose up -d
```

The server listens on port **8080** and the hub on **7777**. Then follow [Your first steps as owner](Running-a-Server#your-first-steps-as-owner): the first account created becomes the owner.

## Where things live

Everything is in the data folders, which survive rebuilding and replacing the containers:

| Folder | Holds |
| --- | --- |
| `server-data/` | `concord-server.toml`, `concord.db` (the database), `Plugins/`, `PluginData/`, `plugin-secrets.key`, `backups/` and `backup.key`, and `tor/` on Tor |
| `server-secrets/` | `concord-database.key`, the database's key. Back it up separately. |
| `hub-data/` | `grapevine-hub.toml`, `grapevine.db` |

To change a setting, edit the TOML file and run `docker compose restart server`. Plugins installed from inside Concord land in `server-data/Plugins/`, so they survive an image rebuild too.

## A different port

If something on the host already uses 8080, don't edit `docker-compose.yml`. Add a `docker-compose.override.yml` next to it (Compose reads it automatically):

```yaml
services:
  server:
    ports: !override
      - "8090:8080"
```

`!override` replaces the list. Without it, Compose adds your port and still tries to bind 8080.

## Tor

The image includes tor. Add `[tor] enabled = true` to `server-data/concord-server.toml` and restart the server; see [[Running a Server on Tor]].

## HTTPS

Neither container does TLS itself. For connections over the internet, put a reverse proxy in front:
- Caddy and nginx both work, and need to pass WebSockets through.
- A Cloudflare Tunnel needs no open ports at all. That's what the official server uses.

Then set `real_ip_header` in `concord-server.toml` (see [Letting people reach it](Running-a-Server#letting-people-reach-it)), so the server sees each visitor's real address rather than the proxy's.

## Updating

```sh
cd Concord
git pull
docker compose build
docker compose up -d
```

Settings, the database and plugins stay in the data folders. It's worth copying `server-data/` somewhere safe before a big update.

## Logs and status

```sh
docker compose ps                  # are they running?
docker compose logs -f server      # the server's log
docker stats --no-stream           # CPU and memory
```

Plugins run as child processes inside the server's container, and their output appears in the server's log.
