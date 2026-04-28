# flana-tiles

Pre-built [Protomaps Basemaps v4](https://github.com/protomaps/basemaps) regional pmtiles extracts, hosted as GitHub release assets.

The [Flana app](https://flana.app) downloads these on demand when a user imports pins outside their currently-cached regions.

## Catalog

| Region | Bbox (W,S,E,N) | Max Zoom | Size |
|---|---|---|---|
| California | -124.48, 32.53, -114.13, 42.01 | 14 | 615 MB |

## Building

Extracts use [`pmtiles`](https://github.com/protomaps/go-pmtiles) CLI against [build.protomaps.com](https://build.protomaps.com) daily planet builds:

```
pmtiles extract https://build.protomaps.com/<DATE>.pmtiles <region>.pmtiles \
  --bbox=<W>,<S>,<E>,<N> --maxzoom=14
```

Tiles are © OpenStreetMap contributors, licensed under ODbL.
