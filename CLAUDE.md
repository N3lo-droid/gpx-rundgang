# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

**"Rundgang aus Laserscan und OSM"** is a single-file browser app (`index.html`, inline CSS and JS) that builds a walkable 3D world along a GPX track recorded in Austria, from airborne laser scan (ALS) elevation data plus OSM features, rendered with Three.js. The UI is in German. There is no build step, no package.json, no tests and no linter. Libraries load from CDNs via `<script>` tags. The code is written in a dense, minified-looking style: short names, many statements per line, a `$` helper for `getElementById`. Keep edits in that style rather than reformatting the file.

The app was split off from the `gpx-flug` repo (there `Rundgang.html`) in December 2026; the history of the file was kept.

To run it, open the file in Chrome or Edge, or serve the folder with any static server (e.g. `python3 -m http.server`). You need internet access for the CDNs and data sources.

## Architecture

- **Coordinates**: EPSG:3035 (LAEA Europe). Conversion uses the hand-written `laea` and `laeaInv`.
- **Elevation**: DTM and DSM GeoTIFFs are read straight from `data.bev.gv.at` with geotiff.js. Tiles are 50 km and chosen by date (`tiffFor`, `readBlockNet`). Vegetation height is DSM minus DTM, and it drives tree and building detection (`detectTrees`, `detectLidarBuildings`).
- **OSM**: Overpass queries rotate through several mirrors (`overpassNet`). Results are cached in `localStorage` under keys `osm:*` for 7 days. `classify(tags)` maps tags to world features.
- **World build**: `buildWorld()` creates a grid strip along the track. The slider settings are strip width and cell size. Ground color can come from orthophoto tiles. Geometry for trees, cars, rocks and so on is procedural, merged via `mergeNI`, and textured with canvas textures (`mkTex`).
- **Data pack**: all data access goes through cached wrappers (`readBlock`, `overpass`, `getTile`) that check `PK` (the loaded pack) before the network and record every fetch in `PK.rec`. `packSave` and `packLoad` write and read one gzip-compressed (CompressionStream) file containing the DEM blocks, OSM JSON, tiles and the GPX. That makes it possible to rebuild a scene offline. New data sources should use the same wrapper pattern so they end up in the pack.

## Notes

- Some helpers (`msg`, `parseGPX`, `collapsePauses`, `loadFile`, `ORTHO`) also exist in `index.html` of the `gpx-flug` repo. There is no shared module, so a fix here may be needed there too.
- In this dev environment the Playwright MCP browser's WebGL runs on a virtual VMware GPU (ANGLE on SVGA3D), so rendering in automated tests is slow. That is not a real-device performance signal.

## Working rules

- Only publicly available data sources. Coverage is Austria only.
- Targets are desktop Chrome and Chrome on a Pixel 9 Pro. Hosting is via GitHub Pages, and HTTPS is required on mobile.
- Testing: serve the repo with `python3 -m http.server 8000`. Open the app through the Playwright MCP server, once at desktop size and once in Pixel 9 Pro emulation. Take screenshots, check the console for errors, and report findings before changing code.
- Git: never push without the user's explicit OK. Work on a separate branch for each change, with small commits.
- Scratch and test scripts never go into the repo. Use `/tmp`.
- No API keys, tokens or other secrets in code or commits.
- Never commit personal GPX files, photos or data packs: a `.rgpack` file contains the GPX track.
- The app has a Content-Security-Policy meta tag and `integrity` hashes on CDN files. A new server, library or library version must be entered there, otherwise the browser blocks it.
