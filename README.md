# MopoAppi routing data

Pre-built [Valhalla](https://github.com/valhalla/valhalla) routing tiles for Finland,
used by the **MopoAppi** moped navigation app. The app downloads
`valhalla_tiles.tar` from the latest release of this repository on first launch.

## Contents

- `valhalla_tiles.tar` — flat Valhalla tile archive covering Finland (~770 MB),
  built with `valhalla_build_tiles` including admin areas, so Finnish moped
  access rules (no motorways/motor roads, cycleways only where signed
  "Sallittu mopoille" / `moped=yes`) apply during routing.

## Source & license

The data is a derivative database of [OpenStreetMap](https://www.openstreetmap.org),
© OpenStreetMap contributors, extracted via
[Geofabrik](https://download.geofabrik.de/europe/finland.html) and processed with
Valhalla's tile builder.

It is distributed under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/),
the same license as OpenStreetMap itself. If you reuse this data, you must
attribute OpenStreetMap contributors and share derivative databases under ODbL.

## Updates

Releases are rebuilt from a fresh OSM extract periodically (see the
`data-pipeline/` scripts in the app repository). Found a missing
"Sallittu mopoille" cycleway? The best fix is
[adding `moped=yes` in OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:moped) —
it lands here with the next rebuild and helps every OSM-based app.
