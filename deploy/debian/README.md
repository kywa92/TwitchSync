# TwitchSync on the Debian home server

TwitchSync for every device in the house, in Docker, behind a username and password, at
`http://<server address>:8710/`. Set up on 2026-12-06.

| File | What it is |
|---|---|
| `docker-compose.yml` | two services: `twitchsync` and `caddy`. Every decision is commented where it is made. |
| `Dockerfile` | Python and ffmpeg only. The app is the checkout, bound at `/app`. |
| `Caddyfile` | private addresses only, the password, then a proxy to TwitchSync |

How it fits together:

- **TwitchSync still binds 127.0.0.1 only.** `server.py` is unchanged. Caddy runs in the
  TwitchSync container's network namespace, so it reaches that loopback address and nothing
  else can. Host port 8710 is Caddy.
- **The login is the house's one login:** the `basic_auth` file KyTube's installer wrote
  (`~/.config/kytube/caddy-auth.caddyfile`). After changing it there, run
  `docker compose -f deploy/debian/docker-compose.yml restart caddy` here. For a separate
  password, point the volume in `docker-compose.yml` at another file of the same shape.
- **The VODs** are `/mnt/SHARE1821/VODs` on the NAS, bound read-only at the same path and
  given to TwitchSync as `--dir`.
- **What TwitchSync writes** (`folders.json`, `thumb-cache/`, `emote-cache/`,
  `chat-check.json`, `mute-scan.json`, `burned-chat.json`) lands in the checkout, owned by
  dell, and is already in `.gitignore`.
- **Emotes refresh themselves:** 30 seconds after TwitchSync starts and every 30 days after that,
  it fetches the 7TV, BTTV and FFZ emote lists for the library's streamers and adds what is
  new to `emote-cache/`. That is the container's only outbound traffic. The `--sync-emotes`
  line below does the same at once, with a report.
- **Boot:** both containers are `restart: unless-stopped`, and Docker on this host starts
  after the NFS mounts. If the NAS was off at boot, recreate both containers once it is back
  (`up -d --force-recreate`). Caddy lives in `twitchsync`'s network, so restarting
  `twitchsync` alone, or both with `restart`, leaves Caddy down.

```bash
cd ~/Documents/GitHub/TwitchSync
docker compose -f deploy/debian/docker-compose.yml ps
docker compose -f deploy/debian/docker-compose.yml logs -f twitchsync
git pull --ff-only && docker compose -f deploy/debian/docker-compose.yml up -d --force-recreate   # update the app
docker compose -f deploy/debian/docker-compose.yml up -d --build                              # after a Dockerfile change
docker compose -f deploy/debian/docker-compose.yml exec twitchsync python3 server.py --sync-emotes --dir /mnt/SHARE1821/VODs
docker compose -f deploy/debian/docker-compose.yml down --rmi local                           # remove it; the checkout stays
```
