# LOTL — obsidian market (GitHub Pages mirror)

This repository publishes the LOTL storefront at https://vishakhapunwatkar8-bit.github.io/ —
the same site that runs on the Freebuff Worker, without a `freebuff` hostname.

## How it works

`.github/workflows/publish.yml` fetches the built assets from the live site and publishes
them as a GitHub Pages artifact. It runs on every push, on demand, and once a day at 04:17 UTC.

## What works here

- The full storefront, hero console, themes, saved drawer, all client-side behaviour.
- `/api/store` is served from a mirror of the Worker JSON, so the floor and copy load.

## What does not

The admin panel writes through `/api/admin` and `/api/products`, which only exist on the
Worker host. Editing listings still has to happen on the Freebuff deployment (or a future
host with a real API).

## Custom domain

Add a `CNAME` file containing your domain and point its DNS at GitHub Pages to drop
`github.io` as well.
