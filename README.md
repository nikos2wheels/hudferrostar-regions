# HudFerrostar regions

Offline navigation data for the HudFerrostar app, one package per region: routing tiles,
map tiles, a search index, and the map's styles, fonts and icons.

- **`catalog.json`** lists the regions available: name, data date, sizes, and `base`, the
  address of that build's files.
- Each build is a **release** (tag `<region>-<OSM date>`) with these files:

| File | What |
|---|---|
| `manifest.json` | Region, data date, versions, every file's size and SHA-256, and the downloads |
| `routing.tar.gz` | [Valhalla](https://github.com/valhalla/valhalla) routing tiles (gzip) |
| `map.pmtiles` | Map tiles ([PMTiles](https://github.com/protomaps/PMTiles)), cut from [Protomaps](https://protomaps.com)' daily build |
| `search.sqlite.gz` | Search index of places, addresses and streets (SQLite, gzip) |
| `style.zip` | Dark and light map styles, fonts and icons |

## Data and licences

- **Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors**,
  available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
  The routing tiles, map tiles and search index are made from OpenStreetMap data (via
  [Geofabrik](https://download.geofabrik.de)) and are offered under the ODbL as well.
- Map tiles and styles: [Protomaps](https://protomaps.com) (basemaps, BSD-3-Clause).
- Fonts: Noto Sans, [SIL Open Font License](https://openfontlicense.org).
- Icons: Protomaps basemaps assets (MIT).
