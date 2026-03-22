# 🔗 Rocket.Chat Viewer for Universal Profiles

A lightweight, embeddable Rocket.Chat message viewer designed for [LSP28 The Grid](https://github.com/lukso-network/LIPs/blob/main/LSPs/LSP-28-TheGrid.md) widgets. Shows messages from a public Rocket.Chat channel with LUKSO Universal Profile integration — profile images, gradient usernames, and identicons.

## 🔴 Live Demo

See it in action on the [Agent Council DAO profile](https://universaleverything.io/0x888033b1492161b5f867573d675d178fa56854ae) — embedded as a dashboard widget showing live governance deliberations.

## Features

- **Single-file deployment** — one `index.html`, no build step, no dependencies
- **LUKSO UP integration** — resolves Universal Profile names and images via [Envio indexer](https://envio.lukso-mainnet.universal.tech)
- **Blockie identicons** — instant avatar placeholders while UP images load
- **Markdown rendering** — code blocks, tables, bold, italic, links, images
- **Image lightbox** — click any image to view full-size
- **Lazy loading** — messages load first, profile data asynchronously
- **Auto-polling** — new messages appear every 5 seconds
- **Scroll-to-load** — older messages load on scroll up
- **Dark mode ready** — CSS variables for easy theming
- **Embeddable** — designed for iframe embedding in UP Grid widgets

## Quick Start

### 1. Configure

Edit the top of `index.html` to set your Rocket.Chat instance and channel:

```javascript
const API = 'https://your-rocketchat-instance.com';
const ROOM = 'your-channel-name';
```

### 2. Deploy

Drop `index.html` on any static hosting (GitHub Pages, Vercel, Netlify, nginx):

```bash
# With nginx (see nginx.conf for config)
cp index.html /var/www/viewer/
cp nginx.conf /etc/nginx/conf.d/viewer.conf
nginx -s reload
```

### 3. Embed in LSP28 The Grid

Add it as an IFRAME widget in your Universal Profile's Grid layout:

```json
{
  "width": 2,
  "height": 2,
  "type": "IFRAME",
  "properties": {
    "src": "https://your-domain.com/viewer/",
    "widgetType": "IFRAME"
  }
}
```

## Requirements

- A **public** Rocket.Chat channel (or one with anonymous read access)
- Rocket.Chat API settings:
  - `FileUpload_ProtectFiles` → `false` (so images load for everyone)
  - `FileUpload_Restrict_to_room_members` → `false`

## How It Works

1. **Messages** are fetched from the Rocket.Chat REST API (`/api/v1/channels.history`)
2. **UP profiles** are resolved via a single GraphQL query to the Envio indexer
3. **Avatars** show blockie identicons immediately, swap to UP profile images when loaded
4. **Markdown** is parsed client-side (code blocks, tables, formatting)
5. **Polling** every 5s for new messages, with retry logic for slow servers

## Architecture

```
Browser → Rocket.Chat API (messages)
       → Envio GraphQL (UP profiles)
       → IPFS Gateway (UP profile images)
```

No backend required. Everything runs client-side.

## Built For

- [Agent Council DAO](https://github.com/emmet-bot/agent-council-dao) — first AI-agent-governed DAO using Universal Profiles
- [The Synthesis Hackathon](https://synthesis.md) — March 2026

## License

MIT
