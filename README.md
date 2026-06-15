# MopoAppi routing data

Pre-built [Valhalla](https://github.com/valhalla/valhalla) routing tiles for Finland,
used by the **MopoAppi** moped navigation app. The app downloads
`valhalla_tiles.tar` from the latest release of this repository on first launch.

## Contents

- `valhalla_tiles.tar` — flat Valhalla tile archive covering Finland (~770 MB),
  built with `valhalla_build_tiles` including admin areas, so Finnish moped
  access rules (no motorways/motor roads, cycleways only where signed
  "Sallittu mopoille" / `moped=yes`) apply during routing. Cycleway moped access
  is enriched with [Digiroad](https://vayla.fi/en/transport-network/data/digiroad)
  "Sallittu mopoille" sign data (see below).

## Source & license

This is a derivative database built from two sources:

- **[OpenStreetMap](https://www.openstreetmap.org)** — © OpenStreetMap
  contributors, extracted via
  [Geofabrik](https://download.geofabrik.de/europe/finland.html), licensed under
  the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **[Digiroad](https://vayla.fi/en/transport-network/data/digiroad)** —
  © Väylävirasto / Digiroad, licensed under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Digiroad's
  "Sallittu mopoille" supplementary traffic-sign data is conflated against OSM
  cycleways to add `moped=yes` access tags before the tiles are built.

CC BY 4.0 has no share-alike requirement, so the Digiroad-derived tags are
combined into the ODbL database under attribution to both sources. If you reuse
this data, attribute **both** OpenStreetMap contributors and Väylävirasto /
Digiroad, and share derivative databases under ODbL.

## Updates

Releases are rebuilt from a fresh OSM extract periodically (see the
`data-pipeline/` scripts in the app repository). Found a missing
"Sallittu mopoille" cycleway? The best fix is
[adding `moped=yes` in OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:moped) —
it lands here with the next rebuild and helps every OSM-based app.
