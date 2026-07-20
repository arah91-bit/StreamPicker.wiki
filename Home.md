# Usenet streaming in Nuvio with stream-picker, Torbox, and nzbdav

This guide takes you from "I have Nuvio" to a
self-hosted setup that adds **direct Usenet streaming** alongside your existing
torrent lanes. You'll deploy two Docker containers — **stream-picker** (the
picker/proxy addon, shows up in your player as "Auto Stream") and **nzbdav**
(which turns NZBs into streamable files without downloading them) — wire in
your Torbox key and your four indexers (DrunkenSlug, NZBGeek, NZBPlanet,
nzb.su), and install the result in Nuvio. Your Easynews and NewsHosting
credentials go into nzbdav only; stream-picker never sees them.

## How the pieces fit together

```
 Nuvio (phone/TV) ──► stream-picker ──┬─► Comet + StremThru Torz ──► Torbox (torrents)
   Stremio-compatible        │         │
   addon protocol            │         └─► direct usenet lane:
                             ▼              search your 4 indexers,
                        verifies every     PUT the NZB into nzbdav,
                        candidate plays    nzbdav mounts it and streams
                                           from Easynews / NewsHosting
```

For each title you open, stream-picker races all lanes at once:

- **Torrent lanes** — hosted [Comet](https://comet.feels.legal) and
  [StremThru Torz](https://stremthru.13377001.xyz), minted automatically from
  just your Torbox API key. Torbox **Essential has no Usenet** (that's a Pro
  feature — check torbox.app for current plan details), and that's fine:
  Essential fully covers the torrent lanes and Torbox's auto-cache.
- **Direct usenet lane** — stream-picker searches your Newznab indexers
  itself, PUTs the chosen NZB into nzbdav's WebDAV watch folder
  (`/nzbs/{movies|tv}/`), and nzbdav mounts it — it streams articles on demand
  from your NNTP providers instead of downloading the whole release.
  stream-picker then probes the mount for real playability and serves it to
  Nuvio through its own proxy.

stream-picker never speaks NNTP and never stores provider credentials.
Easynews/NewsHosting logins live only inside nzbdav.

AIOstreams coexists fine: leave it installed in Nuvio side-by-side, or
optionally plug its manifest URL into stream-picker as a custom addon so its
results get re-verified by the same pipeline.

## What you need

- A machine with Docker and the Compose plugin (`docker compose version`).
- Your **Torbox API key** (torbox.app → Settings).
- API keys and Newznab URLs for **DrunkenSlug, NZBGeek, NZBPlanet, nzb.su**
  (each indexer's profile/API page shows both).
- **Easynews** and/or **NewsHosting** account logins (NNTP access).
- Nuvio installed on your phone/TV. Your existing AIOstreams setup stays
  untouched.

## 1. Deploy nzbdav

[nzbdav](https://github.com/nzbdav-dev/nzbdav) is the mount engine. It serves
its web UI, WebDAV endpoint, and a SABnzbd-compatible API all on port 3000.
Deploy it first (or together with stream-picker — a combined compose file is
in step 2).

```yaml
services:
  nzbdav:
    image: nzbdav/nzbdav:latest
    container_name: nzbdav
    restart: unless-stopped
    environment:
      PUID: "1000"
      PGID: "1000"
    ports:
      - "3000:3000"
    volumes:
      - ./config:/config
```

> **Security:** pull a fresh image before you start
> (`docker pull nzbdav/nzbdav:latest`). Versions 0.2.46–0.6.1 had an
> auth-bypass CVE, patched 2026-03-18 — look for a `+260317` (or newer)
> version suffix in the UI.

All real configuration happens in the nzbdav web UI at `http://<host>:3000`:

1. **Settings → Usenet** — add your NNTP servers:
   - **Easynews** — host `news.easynews.com`, port `563`, SSL on, up to 60
     connections, your account username/password. NNTP may need enabling from
     the Add-Ons tab of the Easynews control panel first.
   - **NewsHosting** — host `news.newshosting.com`, port `563` (443 also does
     SSL; 119 is plaintext), SSL on, connections per your plan (30 Lite /
     100 Unlimited — check your account page).
   - Adding both improves article completion, so configure both if you have
     them.
2. **Settings → WebDAV** — set a WebDAV username and password. These become
   stream-picker's `NZBDAV_USER` / `NZBDAV_PASS`.
3. **Settings → SABnzbd** — the API key here is optional in stream-picker; it
   only enables queue visibility.

nzbdav also supports an `/mnt` volume + rclone sidecar for the *arr "infinite
library" flow. You don't need that for this streaming setup — skip it.

## 2. Deploy stream-picker

The upstream quick start (two files, no clone, prebuilt image):

```bash
mkdir stream-picker && cd stream-picker
curl -O  https://raw.githubusercontent.com/arah91-bit/StreamPicker/main/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/arah91-bit/StreamPicker/main/.env.example
install -d -m 700 secrets
openssl rand -out secrets/stream-picker-config.key 32
chmod 400 secrets/stream-picker-config.key
# edit .env: ADDON_SECRET (openssl rand -hex 24), ADDON_PUBLIC_URL
docker compose up -d
```

For this guide, though, stream-picker must reach nzbdav by container name, so
use this **combined `docker-compose.yml`** instead — it runs both services on
one bridge network (`media`) and keeps stream-picker's stock hardening:

```yaml
services:
  stream-picker:
    image: ghcr.io/arah91-bit/streampicker:latest
    container_name: stream-picker
    restart: unless-stopped
    init: true
    stop_grace_period: 45s
    read_only: true
    cap_drop:
      - ALL
    # Used only by the entrypoint to repair bind-mount ownership and drop to
    # UID/GID 1000. The serving process retains no capabilities.
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - SETGID
      - SETUID
    security_opt:
      - no-new-privileges:true
    pids_limit: 512
    tmpfs:
      - /tmp:rw,nosuid,noexec,size=256m
    ports:
      - "8011:8000"          # host:container — change 8011 if it's taken
    environment:
      ADDON_SECRET: "${ADDON_SECRET:?Set ADDON_SECRET in .env — generate one with openssl rand -hex 24}"
      CONFIG_ENCRYPTION_KEY_FILE: /run/secrets/stream_picker_config_key
    env_file:
      - .env
    volumes:
      - ./data:/data
      - ./secrets/stream-picker-config.key:/run/secrets/stream_picker_config_key:ro
    healthcheck:
      test: ["CMD", "python3", "-c",
             "import urllib.request;urllib.request.urlopen('http://localhost:8000/health/ready', timeout=5)"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 15s
    networks:
      - media

  nzbdav:
    image: nzbdav/nzbdav:latest
    container_name: nzbdav
    restart: unless-stopped
    environment:
      PUID: "1000"
      PGID: "1000"
    ports:
      - "3000:3000"
    volumes:
      - ./nzbdav-config:/config
    networks:
      - media

networks:
  media:
    driver: bridge
```

Matching minimal `.env` (same directory):

```bash
ADDON_SECRET=          # openssl rand -hex 24
ADDON_PUBLIC_URL=http://192.168.1.50:8011   # this host's LAN IP
```

Then:

```bash
install -d -m 700 secrets
openssl rand -out secrets/stream-picker-config.key 32
chmod 400 secrets/stream-picker-config.key
docker compose pull
docker compose up -d
```

Notes: the image is `ghcr.io/arah91-bit/streampicker:latest`; the container
listens on 8000, mapped to host port **8011**. `ADDON_SECRET` is required —
compose fails fast without it. The `secrets/stream-picker-config.key` file is
the master key that encrypts dashboard secrets at rest; back it up separately
from `./data`.

## 3. Run the setup wizard

1. Open `http://<host>:8011/` in a browser on your LAN. First visit shows a
   one-time admin account creation (any username, password ≥12 characters);
   later visits use the browser's normal Basic-auth prompt.
2. You land on the guided setup at `/setup` (auto-shown until at least one
   source is configured). Switch on these cards:
   - **TorBox** — paste your API key from <https://torbox.app/settings>. It's
     validated against Torbox's API and live-tested with a real stream
     search; one key mints both torrent lanes (Comet + StremThru)
     automatically.
   - **Usenet indexers** — one per line, format `name | api-url | apikey`.
     Paste these four lines with your own keys:

     ```
     DrunkenSlug | https://drunkenslug.com/api | <KEY>
     NZBGeek | https://api.nzbgeek.info/api | <KEY>
     NZBPlanet | https://api.nzbplanet.net/api | <KEY>
     NZB.life | https://api.nzb.life/api | <KEY>
     ```

     Notes: DrunkenSlug has no `api.` subdomain. nzb.su rebranded to NZB.life
     in early 2025 per reports; the legacy `https://api.nzb.su` may still
     work — copy the URL from your account/API page on each indexer to be
     sure.
   - **nzbdav** — URL `http://nzbdav:3000` (works because both containers
     share the `media` network), plus the WebDAV username/password you created
     in nzbdav's UI. The SABnzbd API key is optional.
   - **TMDB** (optional, recommended) — free API key for titles/languages.
   - **Watch away from home** — your public address, if you have one (step 4).
     Leave blank for LAN-only use.
3. The wizard live-tests everything before saving: each indexer with a
   Newznab `t=caps` query, nzbdav with an authenticated WebDAV PROPFIND to
   `/nzbs/`. Then **Set up my streams** → **Finish** restarts the addon.

Two rules that bite people:

- **The usenet lane needs both halves.** It activates only when the indexers
  *and* all three nzbdav fields (URL, user, password) are set. Indexers alone
  silently return nothing.
- **Stream path must not be "Direct links".** In stream-picker's Settings,
  keep the stream path on **Cache on disk** (best) or **Pass through** —
  usenet URLs carry WebDAV credentials and are always proxied, so Direct
  links mode drops usenet results entirely.

Every config change — wizard or Settings page — applies only after the
**Restart** button (or `docker compose restart`). Nothing applies live.

## 4. Make it reachable from your phone

- **Same Wi-Fi / LAN:** `ADDON_PUBLIC_URL=http://<LAN-IP>:8011` is all you
  need.
- **Away from home:** you need a public HTTPS address in front of port 8011.
  Either a reverse proxy — minimal Caddy example:

  ```
  streams.example.com {
      reverse_proxy localhost:8011
  }
  ```

  — or a tunnel (Cloudflare Tunnel, Tailscale). Then set
  `ADDON_PUBLIC_URL=https://streams.example.com` and restart.

The dashboard stays LAN-only by default (`DASHBOARD_LOCAL_ONLY=1`); only the
secret-gated addon endpoints are exposed publicly. Keep `ADDON_SECRET`
private — it's a path segment in every addon URL.

## 5. Install in Nuvio

After setup, the dashboard's **Overview** tab shows install links with Copy
buttons. The URL shapes (swap in your base and secret):

| Variant | URL |
|---------|-----|
| Fast picker | `<base>/<secret>/manifest.json` |
| Best quality (slower) | `<base>/<secret>/slow/manifest.json` |
| Fast, mobile (1080p cap) | `<base>/<secret>/mobile/manifest.json` |
| Best quality, mobile | `<base>/<secret>/slow/mobile/manifest.json` |

For a phone, start with the **mobile** variant. Fast and slow can be
installed side by side — they share one search, so it won't double your API
calls.

In [Nuvio](https://github.com/tapframe/NuvioStreaming): **Addons →
Add Addon**, paste the manifest URL, **Install** (the exact menu label varies a
bit by platform/version — it's under Settings or Account → Addons). There is
no `stremio://` deep link; install is paste-the-URL. Your existing
[AIOstreams](https://github.com/Viren070/AIOStreams) install keeps working
untouched — Nuvio shows results from all installed addons together.

## 6. Verify it works

1. Play a popular title in Nuvio. Usenet results show up as `NZB` entries in
   the stream list alongside the Torbox ones.
2. First play of a title can take a little while — nzbdav is article-checking
   the release over NNTP (up to `NZB_MOUNT_WAIT=600` seconds worst case).
   Mounts persist in nzbdav, so re-opening the same title later is instant.
3. In the dashboard: the **Overview** tab has a "Direct usenet report card",
   and **Source health** shows your learned indexer order, per-indexer clear
   buttons, and failure evidence.

## What to expect from Usenet

Only roughly **~40% of usenet releases actually play** — missing or
incomplete articles are a fact of life. stream-picker probes every candidate
and drops the duds, so what you see should actually start; the cost is that
the usenet lane answers slower than the debrid lanes. All four indexers are
always searched in parallel — the health scores only affect which indexer's
mount is tried first.

## Troubleshooting

- **No `NZB` results at all** — check that all three nzbdav fields *and* the
  indexers are saved, that the addon was restarted after saving, and that
  the stream path isn't "Direct links".
- **A source fails its wizard Test** — indexers: confirm the URL is the full
  Newznab `/api` endpoint and the key is current. nzbdav: confirm the WebDAV
  user/pass and that `http://nzbdav:3000` resolves (both containers on the
  same network).
- **An indexer suddenly stops contributing** — an indexer whose NZB-fetch
  endpoint fails repeatedly gets suppressed. Clear it from its button on the
  **Source health** tab.
- **First mount of a title is slow** — normal; nzbdav is checking articles
  over NNTP. Later plays of the same title reuse the mount and start fast.
- **Playback stalls or mounts crawl** — nzbdav and playback share your
  provider's NNTP connection cap. Keep connection counts sane in nzbdav's
  settings rather than maxing them out.
- **A settings change did nothing** — changes never apply live. Hit
  **Restart** in the dashboard or run `docker compose restart`.
- **General health** — `docker compose ps`, `docker compose logs -f`, and the
  Source health tab.

## FAQ

**Does Torbox Essential do Usenet?**
No. Usenet is a Torbox Pro feature (check torbox.app for current plan
details). This guide's design doesn't need it: Essential covers the torrent
lanes, and your Usenet path is indexers + nzbdav + Easynews/NewsHosting.

**Do I still need AIOstreams?**
Optional. Keep it installed in Nuvio as-is, uninstall it, or plug its
manifest URL into stream-picker's **Custom addons** panel so its results get
re-verified by the same probe pipeline. Whatever you choose, nothing in this
guide breaks it.

**Can I use Easynews' own Stremio addon instead?**
Yes — it's a zero-server alternative, but it's limited to Easynews' own
search. The setup in this guide searches all four of your indexers across
both providers, verifies playability, and races Usenet against your Torbox
lanes.

**Where do my provider credentials live?**
Only in nzbdav. stream-picker talks WebDAV/HTTP to nzbdav and never speaks
NNTP, so Easynews/NewsHosting logins never leave the nzbdav container.

**Do config changes need a restart?**
Yes — always. Settings are read at process start; use the dashboard Restart
button or `docker compose restart`.
