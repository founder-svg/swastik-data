# swastik-data — Swastik Enterprises database (GitHub JSON store)

This **private** repo is the database for all Swastik panels. Do not edit files by hand
unless you know what you are doing — every save from the panels creates a commit here,
and Git history lets you roll back any mistake.

## Structure

- `data/geo-calibrations/<slug>.json` — map alignment corners, drawn blocks,
  hidden plots, label overrides, dimension overrides (one file per project).
- `data/tenant-projects/<slug>.json` — builder-onboarded projects synced from
  `/create`. Builder PIN is stored only as `pinHash` (SHA-256), never plain text.
- `data/tenant-leads/all.json` — customer enquiries list (last 1000 kept).
- `worker/swastik-api.js` — copy of the Cloudflare Worker that reads/writes these
  files via the GitHub Contents API. Source of truth lives in the main
  `swastik-enterprises` repo at `cloudflare/swastik-api.js`.

## Access

Only the Cloudflare Worker (`swastik-api`) holds a fine-grained token scoped to
**this repo only** (Contents: read/write), stored as the `GH_TOKEN` Worker secret.
Website visitors never see the token. Keep this repo **private** — leads contain
personal phone numbers.
