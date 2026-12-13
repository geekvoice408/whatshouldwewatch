# What Should We Watch? (Episode Roulette)

A mobile-friendly web app that picks a random episode of Family Guy,
The Simpsons, Seinfeld, South Park, King of the Hill, or Law & Order.

Hosted on GitHub Pages — no server, no API key.

## The look

A Dashing-style dashboard: flat colour tiles on a white studio background,
with broadcast trimmings — SMPTE colour bars, an ON AIR light, a running
timecode, CRT scanlines, and a "Please Stand By" test card while episodes
load. Each show is a channel (CH 01–06, plus a seasonal CH 07: a Christmas Special of Family Guy, The Simpsons and King of the Hill holiday episodes from Nov 1 – Jan 2, and the Simpsons Treehouse of Horror episodes from Sep 15 – Oct 31; force one on with `?special=christmas` or `?special=halloween`) with its own colour, carried through
to the season filters ("Channel Guide") and the now-playing card.

## How it works

- 100% static: one HTML file plus PWA icons/manifest.
- Episode data comes from the free, keyless [TVMaze API](https://www.tvmaze.com/api).
  One request per show fetches the full episode catalogue (title, plot,
  rating, runtime, airdate), cached in `localStorage` for 24 hours.
- Watch history and season filters live in `localStorage` per browser.
  History is keyed by season/episode number (older installs keyed by OMDb
  imdbID are migrated automatically on first load).

## Development

Open `index.html` in a browser, or serve the directory with any static file
server:

```bash
python3 -m http.server 8080
```

## Deployment

Pushed to `main` → the `pages.yml` workflow publishes the repo to GitHub
Pages at <https://geekvoice408.github.io/whatshouldwewatch/>.

To put it on a custom domain: add the hostname under Settings → Pages →
Custom domain (or `gh api -X PUT repos/geekvoice408/whatshouldwewatch/pages
-f cname=<host>`), and create a DNS CNAME for that host pointing to
`geekvoice408.github.io`.

## History

Previously ran as a Go container (`ghcr.io/geekvoice408/episode-picker`) on
the k8s cluster behind a NodePort, using the OMDb API with an embedded key.
Moved to GitHub Pages + TVMaze in July 2026 (briefly as a subdirectory of
the `vibes` repo); the ArgoCD app was retired.
