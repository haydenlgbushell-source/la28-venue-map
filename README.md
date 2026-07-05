# la28-venue-map

LA28 Olympic Games Interactive Venue Map — AOC Operations

A single-file app (`index.html`) — open it in a browser or host it as a static
page. Leaflet and Leaflet.markercluster are inlined, so there are no build
steps and no runtime script dependencies.

## Features

- 34 competition venues with zone filters, venue-type legend, search (`/` to focus)
- Toggleable layers: zone boundaries (computed from venue data), athlete
  villages, transport, AOC accommodation, accreditation zones, parking,
  travel rings, shuttle routes, AUS delegation by day
- Marker clustering below zoom 13
- Route planner (multi-stop, drive/walk/cycle) via OSRM
- Game Day dashboard: countdown, weather, AUS sessions, and **transfer
  alerts** — same-day AUS venues ranked by estimated drive time
- Schedule mode with day slider and ▶ playback across all 17 days
- Favourites (saved locally) with one-click routing between them
- GeoJSON export of venues, villages, accommodation and the planned route
- Shareable URLs: map view, basemap, layers, zone filter and schedule day
  round-trip through the URL hash
- Light / street / dark basemaps with full dark-mode UI, print view,
  responsive mobile layout, keyboard access (Esc, `/`, tab navigation),
  `prefers-reduced-motion` support

## Configuration

The route planner defaults to the public OSRM demo server, which is
rate-limited and not for production use. Point it at a keyed provider or a
self-hosted OSRM instance before relying on it operationally:

```html
<script>window.LA28_CONFIG = { routingBase: 'https://your-osrm-host' };</script>
```

(define it before the main script runs, e.g. injected by your host page).

## Data

Venue, schedule, delegation and accommodation data live in the `var VENUES`,
`SCHEDULE`, `AUS_SCHEDULE`, `AOC_SITES` (etc.) blocks at the top of the main
script in `index.html`. Zone boundaries, counts and legends are derived from
this data automatically.
