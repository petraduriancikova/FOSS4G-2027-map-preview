# FOSS4G 2027 Bristol – basemap prototype

Preview for review in [osgeouk/foss4g-2027#21](https://github.com/osgeouk/foss4g-2027/issues/21) — live at `https://petraduriancikova.github.io/foss4g-2027-map-preview/`.

Basemap for the FOSS4G 2027 conference, colours based on the conference logo palette.

| File | What |
|---|---|
| `icons/` | Sticker icons (SVG, 25.5 × 25.5 px: 24 px icon + offset shadow; venue pins 30 × 38 px) + `icons.json` list; the viewer loads them, so no sprite is needed locally |
| `overlay.json` | Category list for the on/off toggles + conference layers/sources merged on top by the viewer (footprints below the 3D buildings, labels on top) |
| `venues.geojson` | **FOSS4G venues** (currently 7 samples) – edit this when the real venues are known |
| `landmarks.geojson` | Landmark footprints + label points |
| `index.html` | Viewer: MapTiler SDK, merges basemap + overlay |
| `config.js` | API key and basemap ID |

## Map limits & embedding

Set in `overlay.json` → `viewer` (see *Viewer settings*): zoom 10–19, tilt max 60°, panning limited to Bristol (the area covered by the LIDAR terrain).
Opening view `15.5/51.452626/-2.602219/0/55` (zoom/lat/lng/bearing/pitch) with 3D on; a `#…`
view in the URL overrides it. Inside an iframe the map uses cooperative gestures
(Ctrl/⌘ + scroll, two-finger pan) so the host page scrolls normally; in fullscreen normal
gestures come back. Embed with:

```html
<iframe src="https://…/foss4g-2027/" allow="geolocation; fullscreen" allowfullscreen
        style="width:100%;height:600px;border:0"></iframe>
```

## FOSS4G venues

`venues.geojson` – one Point per venue:

```json
{"type": "Feature", "geometry": {"type": "Point", "coordinates": [-2.5978, 51.4503]},
 "properties": {"id": "talks-main", "category": "talks", "name": "Main venue",
                "when": "Wed–Fri", "description": "Keynotes and tracks", "address": "…", "url": "https://…"}}
```

`category` is one of `talks`, `workshop`, `sprint`, `social`, `stay` (official accommodation).
Venues are pins (`icons/venue-*.svg`), always drawn on top, labelled from z13; clicking one opens a
popup with name, category · when, description, address and link. `id` is used by the
`?id=` link (below) – keep it stable once links are published. All current entries are
placeholders (`"sample": true`).

| Category | Pin |
|---|---|
| Talks | magenta, projection screen |
| Workshops | mint, laptop |
| Code sprint | yellow, `</>` |
| Social events | purple, cocktail |
| Accommodation | brick, bed |

## Link to a place (`?id=`)

Add `?id=<id>` to the map URL to open it on one venue or landmark, e.g.
`https://…/foss4g-2027/?id=dinner`. The map centres there (zoom 17, `viewer.highlight.zoom`), opens its popup and pulses a
magenta ring until the popup is closed; a hidden category is switched on. Ids are looked up in
`venues.geojson` first, then `landmarks.geojson` (case-insensitive). An unknown id shows
"Location … not found" in the panel and the map opens normally.

| Id | Place |
|---|---|
| `talks-main` | Main venue (sample) |
| `workshops` | Workshop venue (sample) |
| `code-sprint` | Code sprint venue (sample) |
| `icebreaker` | Icebreaker (sample) |
| `dinner` | Conference dinner (sample) |
| `hotel-a`, `hotel-b` | Conference hotels (sample) |
| `clifton-suspension-bridge`, `ss-great-britain`, `cabot-tower`, `wills-memorial-building` | Landmarks |

In an iframe: `<iframe src="https://…/foss4g-2027/?id=dinner" …>`.

## Your location

The **📍 My location** button at the top of the panel uses the browser Geolocation API
(`navigator.geolocation.watchPosition`): a yellow/plum dot with a mint accuracy circle follows the
visitor until the button is pressed again. On the first fix the map moves there (zoom ≥ 16) – only
if the visitor is within 20 km of Bristol (`viewer.locate.radiusKm`); otherwise the map
stays and the panel says how far away they are. Permission denied / timeout / unsupported browser
show a short message under the button. Needs HTTPS, the visitor's permission, and
`allow="geolocation"` on the iframe when embedded.

## Viewer settings (`overlay.json` → `viewer`)

Everything that we may want to change lives in `overlay.json`; `index.html` keeps the same
values as defaults, so any key left out still works.

| Key | Default | Meaning |
|---|---|---|
| `title` | `"FOSS4G 2027 Bristol"` | Panel title and browser tab title |
| `start.center` / `zoom` / `bearing` / `pitch` | `[-2.602219, 51.452626]` / `15.5` / `0` / `55` | Opening view (a `#zoom/lat/lng/bearing/pitch` URL hash wins) |
| `start.buildings3d` / `start.terrain` | `true` / `true` | 3D buildings + landmarks, and Terrain (3D terrain + hillshade), on at start |
| `limits.minZoom` / `maxZoom` / `maxPitch` | `10` / `19` / `60` | Zoom and tilt limits |
| `limits.maxBounds` | none | Pan limit `[[west, south], [east, north]]`; `overlay.json` keeps it 1.5 km inside the LIDAR terrain |
| `terrain.exaggeration` | `1` | Height exaggeration of the 3D terrain |
| `panel.collapsedBelowWidth` | `600` | Menu starts folded on screens narrower than this (px) |
| `locate.radiusKm` | `20` | "My location" only moves the map if the visitor is this close to Bristol |
| `highlight.zoom` | `17` | Zoom for `?id=` links |

Categories (`categories`), their groups (`groups`), venues and landmarks are configured in the
same file and the GeoJSON files – see the sections below.

## Categories (on/off toggles)

Defined in `overlay.json` → `categories` (id, label, icon, group, optional `"visible": false` = off at
start), in display order. The panel shows each group (*Venues*, *Around Bristol*) as a foldable
section whose header counts the categories that are on (e.g. `2/6`). `overlay.json` → `groups` sets
whether a section starts open: `{"Venues": {"open": true}, "Around Bristol": {"open": false}}`
(groups not listed start open). By default only Landmarks and Art are on in *Around Bristol*.

A toggle switches every layer – in the basemap or the overlay – whose
`metadata["foss4g2027:category"]` equals the category id:

| Category | Layers |
|---|---|
| Talks / Workshops / Code sprint / Social events / Accommodation | `venue-talks`, `venue-workshop`, `venue-sprint`, `venue-social`, `venue-stay` |
| Landmarks | `landmark`, `landmark-outline`, `landmark-label` |
| Art | `poi-street-art`, `poi-art` |
| Sights | `poi-sights`, `poi-museums` |
| Food & drink | `poi-food` |
| Hotels | `poi-stay` |
| Transport | `poi-transport` |

To regroup (e.g. one category per icon), split/retag the layers and edit the list – no viewer change needed.
Conference venues (talks, workshops, socials…) will plug into the same mechanism.

## Landmarks

Footprints from OpenStreetMap: Clifton Suspension Bridge (way 511802239, plus its two towers, ways 379999559
and 379999560, as extra polygons with the same `id`), SS Great Britain (48859354),
Cabot Tower (22751075, 32 m), Wills Memorial Building (175488942, 15 m) + tower part
(175488941, 65.5 m). Each feature has an `id` (e.g. `cabot-tower`) for `?id=` links.

## Palette

| Role | Colour |
|---|---|
| Outline / labels | `#38132e` plum, halo `#fffefa` |
| Paper (background) | `#fbf9f3` |
| Parks / woods / pitches | mint `#d4f1e3` / `#b2e6cf` / `#9edcc2` (edge `#4a827c`) |
| Water | aqua `#92d6e0`, rivers `#7ccbd6`, edge `#3f8f97`, labels `#22656e` |
| Motorway / trunk | `#f24d85` / `#f77ea6`, casing `#8a196b` |
| Primary / secondary / tertiary | `#fae339` / `#fdf08f` / `#fffbe0` |
| Buildings | `#f3e2e8`, outline plum from z15 |
| Civic / commercial / industrial | `#fde3ef` / `#fbecf0` / `#efecf2` |
| Paths | footways, steps, cycleways `hsl(161, 56%, 42%)`, pedestrian streets `#fff4b8` |
| Landmarks | purple-pink `#c133a0` fill (3D tower `#8a196b`), plum outline, label with yellow `#fae339` sticker halo |

## Icons

| Badge | Icons | Colour |
|---|---|---|
| Circle | `cafe`, `restaurant`, `pub` | yellow `#fae339` |
| Circle | `hotel` | brick `#b43a46` |
| Circle | `attraction`, `viewpoint`, `museum` | purple `#8a196b` |
| Circle | `arts`, `library`, `monument` | magenta `#dd1b97` |
| Paint splat | `street-art` | pink `#f24d85` + yellow graffiti "ART" |
| Rounded square | `rail`, `bus`, `airport` / `ferry` | mint `#66caaa` / teal `#4a827c` |
| Starburst | `landmark` | purple-pink `#c133a0` |

All have a plum outline and an offset "sticker" shadow. 

## LIDAR terrain

The hillshade and the 3D terrain use the Environment Agency's 1 m
[LIDAR Composite DTM](https://environment.data.gov.uk/dataset/13787b9a-26a4-4775-8523-806d13af58fc)
(2022, Open Government Licence v3.0).

- **Area:** 25 × 25 km around Bristol, including Bristol Airport: E 345000–370000,
  N 160000–185000 (British National Grid, EPSG:27700), the 25 EA 5 km tiles ST46se–ST68se.
  The map's pan limit stays 1.5 km inside it.
- **Processing:** converted with GDAL, NumPy, Python into terrain-RGB tiles:
  Web Mercator, zoom 9–16, 512 px lossless PNG, Mapbox encoding (0.1 m steps). Heights are
  averaged for each zoom before encoding, and small gaps (mostly water) are filled from their
  edges. Checked against the original DTM: within 0.1 m.
- **Hosting:** packed into one MBTiles (~340 MB) and uploaded to MapTiler Cloud as a tileset.
 The viewer uses it for the hillshade and for the 3D terrain; the **Terrain** button switches both.

**Attribution**:

> [© Environment Agency copyright and/or database right 2022.](https://environment.data.gov.uk/dataset/13787b9a-26a4-4775-8523-806d13af58fc)
> All rights reserved. ([Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/))

## Notes
- `maptilersdk.config.telemetry` is set to `false` in the viewer.
- The viewer uses MapTiler SDK JS, which is open source (BSD-3-Clause).

## Credits

Map design and style: MapTiler cartography team. The viewer code, icons and
documentation were written with the help of an AI coding assistant (Claude Code by Anthropic),
then reviewed and edited by the team. Map data © OpenStreetMap contributors, © MapTiler.
