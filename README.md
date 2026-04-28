# flana-tiles

Pre-built [Protomaps Basemaps v4](https://github.com/protomaps/basemaps) regional pmtiles extracts, hosted as GitHub release assets.

The [Flana app](https://flana.app) downloads these on demand when a user pans the map into a region whose tiles aren't yet cached locally, or when they import pins from a region without coverage.

## v1.0 catalog

| Region | Bbox (W, S, E, N) | Max zoom | Size |
|---|---|---|---|
| World (low detail) | -180, -85, 180, 85 | 6 | 44 MB |
| Paris (Île-de-France) | 1.95, 48.65, 2.90, 49.10 | 15 | 155 MB |
| California | -124.48, 32.53, -114.13, 42.01 | 14 | 615 MB |
| San Francisco Bay Area | -122.55, 37.40, -121.80, 38.00 | 15 | 98 MB |
| New York City | -74.30, 40.49, -73.68, 40.92 | 15 | 100 MB |
| London | -0.55, 51.28, 0.31, 51.69 | 15 | 132 MB |
| Tokyo | 139.50, 35.50, 139.92, 35.85 | 15 | 96 MB |

The Flana app ships with `world-low.pmtiles` bundled (~44 MB) so the world map renders out of the box. All other regions are downloaded on demand.

## Building extracts

Each extract uses [`pmtiles`](https://github.com/protomaps/go-pmtiles) CLI against the [build.protomaps.com](https://build.protomaps.com) daily planet builds (HTTP-Range requests fetch only the bytes inside the requested bbox):

```
# Per-region (high-zoom city / region)
pmtiles extract https://build.protomaps.com/<DATE>.pmtiles <region>.pmtiles \
  --bbox=<W>,<S>,<E>,<N> --maxzoom=15

# World low-detail (drop max zoom for global coverage at modest size)
pmtiles extract https://build.protomaps.com/<DATE>.pmtiles world-low.pmtiles \
  --maxzoom=6
```

Tiles are © OpenStreetMap contributors, licensed under [ODbL](https://www.openstreetmap.org/copyright).

## Adding a new region

1. Pick a bbox (use [bboxfinder.com](https://bboxfinder.com) to draw one in browser).
2. `pmtiles extract <date> <region>.pmtiles --bbox=... --maxzoom=15`
3. `gh release upload v1.0 <region>.pmtiles --repo mklod/flana-tiles`
4. Add an entry to `app/assets/regions.json` in the Flana app repo.
5. Bump the app version + ship.
