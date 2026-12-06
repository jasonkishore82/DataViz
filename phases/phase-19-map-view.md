# Phase 19 — Map View (offline-capable)

**Ratings:** Complexity 3/5 · Risk Medium (offline basemap size vs detail; licensing/attribution of map data) · Effort 2 days · Priority Should-have

## Goal
When latitude/longitude columns exist, show a performant map (points, clustering, heatmap, colour/size by a field) that works offline with a bundled low-detail basemap and optionally uses detailed online tiles.

## Scope
**In:** auto-detect lat/lon pairs (Phase 07 types), map tab inside Visualize, point layer with colour/size encodings, clustering, hexbin/heatmap, tooltips, lasso/box select → filter grid, save map as chart kind `map`, offline world basemap (low zoom), optional online basemap setting (privacy note: tile requests reveal viewed area).
**Out:** geocoding addresses/city names (later), choropleths by region boundaries (later).

## Library research
| Area | Candidates | Decision |
|---|---|---|
| Map renderer | **MapLibre GL JS** (BSD-3) · Leaflet (BSD-2, raster, slower for 100k points) · OpenLayers (BSD) | **MapLibre GL JS** — WebGL vector maps, handles 100k+ points |
| Data layers | **deck.gl** (MIT) · MapLibre native layers | **MapLibre native** for points/clusters/heatmap first; add deck.gl only if hexbin/large-point perf requires (GeoLibre uses Tauri+MapLibre+deck.gl ✅ — proves combination) |
| React wrapper | **react-map-gl** (MIT, `react-map-gl/maplibre`) ⏳ | Thin, maintained by vis.gl |
| Offline basemap | **Protomaps PMTiles** (BSD code; OSM data ODbL with attribution) — offline requires bundling the .pmtiles + style + glyphs + sprites locally ✅ | Bundle a **world extract to ~z6 (~tens of MB)** ⏳ measure; serve via `pmtiles` protocol from a local file through the backend or Tauri asset protocol |

## Technical design
- `features/visualize/map/MapView.tsx` with layers config panel; basemap style JSON in `assets/map/` (glyphs + sprites bundled).
- Backend `GET /projects/{id}/geo/points?bbox=&limit=&fields=` → GeoJSON or Arrow; downsample when > 200k points in view.
- Settings → Data/Privacy: "Use detailed online map tiles" (off by default) + provider URL.
- Attribution control always shown (OSM / Protomaps).

## Tasks
1. Spike PMTiles offline in Tauri (asset protocol range requests ⏳) — fallback: backend serves byte ranges.
2. Map view + layers + encodings + selection → grid filter.
3. Save/load map charts; dark/light basemap styles.

## Acceptance criteria & tests
- Housing sample shows points on map offline (network disabled).
- 100k points pan/zoom smoothly; selection filters Data tab.
- Online tiles only requested when the setting is enabled (network log test).

## Dependencies
Phases 07, 17.
