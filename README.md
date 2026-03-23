# Docmost — Home Assistant Add-on Repository

[![Add to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Flutzgo%2Fhassio-docmost)

Self-hosted collaborative wiki running directly in Home Assistant.
Built on [Docmost](https://docmost.com) — open source alternative to Confluence and Notion.

## What's included

- **Docmost** — the wiki app
- **PostgreSQL 16** — bundled database, no external setup needed
- **Redis** — bundled cache, no external setup needed

All three run inside a single HA add-on container managed by s6-overlay.

## Installation

1. Click the badge above, or manually add this repository in HA:
   `https://github.com/lutzgo/hassio-docmost`
2. Install the **Docmost** add-on from the store
3. Set `app_url` in the Configuration tab
4. Start the add-on (first start takes ~60 seconds)
5. Open the URL and create your admin account

## Requirements

- Home Assistant OS or Supervised
- ~500 MB disk space for the database and add-on image
- Recommended: 1 GB+ RAM

## Credits

Built on [Docmost](https://github.com/docmost/docmost) (AGPL-3.0).
