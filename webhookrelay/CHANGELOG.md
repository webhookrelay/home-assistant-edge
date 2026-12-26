<!-- https://contributors.home-assistant.io/apps/guides/presentation/#changelog -->
## 3.0.0-edge.1

- Added built-in Home Assistant **Ingress Web UI** (`Open Web UI` / sidebar panel) to enter and verify Access Token Key & Secret, configure tunnels & webhook forwarding, copy live URLs, and view activity logs with live hot-reload.
- Migrated edge channel to the modern Home Assistant Apps specification (`repository.yaml`, `config.yaml`, `DOCS.md`, `CHANGELOG.md`, `translations/en.yaml`).
- Tracks `webhookrelay/webhookrelayd:latest` on Alpine 3.21 (`amd64`, `aarch64`) via `ghcr.io/webhookrelay/home-assistant-edge`.
- Dropped deprecated 32-bit `armhf` architecture per Home Assistant 2025.12+.
- Added masked password fields, region/protocol/log_level dropdowns, `websocket_transport`, and `insecure` options.

## 2.4.0

- Added multi-region tunnel support (`us-west`, `au`).
