# AGENTS.md

## Cursor Cloud specific instructions

This repo is a fully self-contained static PWA (the "I-L-U Intestinal Massager Simulator"). There is **no package manager, no build step, and no dependencies** — everything lives in `index.html` (embedded CSS + JS), with `manifest.json`, `sw.js`, and the icon PNGs as supporting static assets.

### Running it (development)
Serve the repo root over HTTP from `/workspace` (a `file://` open will break the service worker / manifest):

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Any static file server (e.g. `npx serve`) works equally well.

### Lint / test / build
There is no lint config, no test suite, and no build system. "Build" = the static files as-is. Validation is manual: load the page and exercise the controls (select I/L/U pattern, adjust sliders, press 開始按摩 / start).

### Notes
- The service worker (`sw.js`) caches `/`, `/index.html`, `/manifest.json`. After editing those, do a hard reload or unregister the SW to see changes.
- `ilu-simulator.tar.gz` is just a packaged copy of the same static files; it is not part of the running app.
