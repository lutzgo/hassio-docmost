# Docmost — Home Assistant Add-on

Self-hosted collaborative wiki. Open source alternative to Confluence and Notion.
Real-time co-editing, spaces, version history, diagrams, and full-text search.

## First-time setup

1. Set `app_url` to the URL where Docmost will be accessed:
   - Local: `http://homeassistant.local:3000`
   - Public (via NGINX): `https://docmost.yourdomain.com`
2. Optionally set `app_secret` to a long random string (auto-generated if left empty,
   but sessions will reset on each restart if not set)
3. Start the add-on — first start takes ~60 seconds while PostgreSQL initializes
4. Open the URL and create your admin account

## Configuration options

| Option | Description | Default |
|---|---|---|
| `app_url` | Full URL Docmost is served at | `http://homeassistant.local:3000` |
| `app_secret` | Secret key for session encryption | Auto-generated |

## NGINX reverse proxy

If your HA is behind NGINX and you want Docmost on a subdomain or subpath,
add this server block to your NGINX config:

```nginx
server {
    listen 443 ssl;
    server_name docmost.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Then set `app_url` to `https://docmost.yourdomain.com`.

## Data storage

All data is stored in `/data/docmost/` on your HA instance:
- `/data/postgres/` — PostgreSQL database files
- `/data/redis/` — Redis persistence
- File attachments are stored in the Docmost data directory

## Ports

- **3000 TCP** — Docmost web interface

## Notes

- First startup takes ~60 seconds while the database initializes
- Tested on amd64 and aarch64 (Raspberry Pi 4/5)
- This add-on bundles PostgreSQL 16 and Redis — no external dependencies needed
