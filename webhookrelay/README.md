# Home Assistant App: Webhook Relay (Edge)

Edge/testing channel for Webhook Relay remote access and one-way webhook forwarding for Home Assistant without a public IP or router port forwarding.

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fwebhookrelay%2Fhome-assistant-edge)

## Features

- **Remote Access Tunnels** — Access Home Assistant remotely over HTTPS or end-to-end TLS pass-through (managed `*.webrelay.io`, DuckDNS, or Cloudflare custom domains).
- **One-Way Webhook Forwarding** — Receive webhooks from IFTTT, Zapier, GitHub, Stripe, or OwnTracks without exposing your Home Assistant UI.
- **No Port Forwarding Needed** — Works behind CGNAT, ISP blocks, dynamic IPs, and restrictive firewalls (with optional WebSocket transport).

For stable production use, use [github.com/webhookrelay/home-assistant](https://github.com/webhookrelay/home-assistant). See [DOCS.md](DOCS.md) for full configuration instructions.
