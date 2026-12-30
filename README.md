# Raid Ledger v0.2

A mobile-first Tarkov PvE companion. Put all files in the repository root.

## Included
- Hideout station upgrade material requirements from json.tarkov.dev PvE feed; manual custom materials; FIR labels; collected counts.
- Quest register search and add-to-journal; custom objectives; progress counters.
- Item database search, available price fields, starred items on hub.
- LocalStorage persistence on the current browser/device.

## Publish
GitHub repository → Settings → Pages → Deploy from a branch → main → /(root).

## Data / limitations
Uses the community JSON feed at json.tarkov.dev (`/pve/tasks_en`, `/pve/hideout_en`, `/pve/items_en`). If that feed is unavailable or its schema changes, manual tracking remains available but automatic data may not load. Item dataset pricing is not guaranteed to be a true live PVE 24-hour average. For reliable flea averages, a dedicated market-price provider/API key and a secure backend may be needed. Progress is local to this device and does not sync.
