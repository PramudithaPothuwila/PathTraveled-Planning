# 01 — Product Roadmap

## Vision & Philosophy

Google Maps is built for destinations and businesses, not for the journey. Unmarked roadside pull-offs, hidden viewpoints, and quiet scenic stretches fall through the cracks.

- **Build Philosophy:** Product-first ("Field of Dreams") — prioritize building a great personal utility first rather than optimizing for a business model or target-audience pitch up front.
- **Core Loop:** Capture unmarked roadside spots effortlessly while traveling → organize them into trips → discover and share scenic stops along the way.

---

## Roadmap Overview

| Phase | Core Theme | Primary Goal |
| :--- | :--- | :--- |
| **Phase 1 (MVP)** | **Personal Capture** | Drop pins with photos/videos anywhere—even without cell service—and view them on your own map. |
| **Phase 2** | **Paths & Sharing** | Connect pins into full road trips, record routes, and share interactive read-only web trip stories. |
| **Phase 3** | **Community Discovery** | Discover unmarked spots along planned routes (Web) and share crowd-sourced roadside conditions. |
| **Phase 4** | **Power Features** | Live "Ahead-of-Me" proximity alerts while driving, 3D map-flyover recaps, and environmental metadata. |

---

## Phase 1: The MVP (Personal Utility)

*Goal: Ship a fast, reliable tool usable on a real road trip immediately.*

- **Frictionless Pin Dropping**
  - **One-Tap Live Pin:** Capture exact GPS coordinates immediately while stopped on the roadside.
  - **EXIF Auto-Import:** Shoot with the phone's native camera for speed/quality and import photos/videos later; automatically extract embedded GPS coordinates and timestamps to place pins.
  - **Manual Pin Adjustment:** Drag pins on the map to correct GPS drift or mark a spot passed earlier.
- **Offline-First Capture Queue (No Offline Map Tiles)**
  - Scenic roadsides frequently lack cell coverage. Save pins, GPS coordinates, notes, and media locally on-device (e.g., SQLite) and auto-sync to the cloud once connectivity returns.
  - *Note:* This only stores first-party user data locally—no map tiles are cached or downloaded.
- **Lightweight Spot Details**
  - Title, short description, and quick tags (e.g., *Viewpoint, Roadside Pull-off, Waterfall, Sunset, Wildlife*).
  - Practical roadside fields: **Parking / Pull-off Safety** (*Safe shoulder, Lay-by, Dirt turnout*) and **Visibility** (*Private* or *Public*—included in the schema from day one to avoid future migrations).
- **Personal Map & Gallery View**
  - Interactive Google Map with clustered photo-thumbnail pins.
  - Tap-to-open card with photo/video carousel, date visited, and a **"Navigate Here"** button handing exact coordinates off to Google Maps / Apple Maps / Waze.

### Intentionally Excluded from MVP
- Turn-by-turn navigation
- Social feeds, followers, and commenting
- In-app video editing
- Complex search and filtering

---

## Phase 2: Paths, Trips & Sharing

*Goal: Turn isolated pins into actual "paths traveled."*

- **Trip & Route Grouping:** Bundle pins into named journeys (e.g., *Hill Country Loop*) with start/end dates and summary stats.
- **Background Route Tracking & GPX:** Optionally record GPS breadcrumb trails while driving, or import/export `.gpx` files so roadside pins sit directly on the driven path. Render raw polylines first; offer Google Roads API "Snap to Roads" only as an optional cleanup action.
- **Shareable Web Stories:** Generate clean, read-only web links for any trip showing the route, clickable pins, and media—viewable in any browser without installing an app.
- **Bucket List ("Want to Visit"):** Drop placeholder pins for future stops and flip them to *Visited* once media is added.

---

## Phase 3: Community & Discovery

*Goal: Open the map so travelers can discover each other's unmarked roadside stops.*

- **Explore Map & Filtering:** Browse public pins by tags, media type, or recency.
- **Planned Corridor ("Along My Route") — Web App Only:** Enter start and destination in the web planner to surface unmarked scenic stops within a buffer along the route, pick stops, and hand the itinerary off to Google Maps.
- **Crowd-Sourced Spot Conditions:** Allow other travelers to add seasonal photos to existing spots and leave quick condition updates (*"Overgrown," "Room for 2 cars," "Clear view"*).
- **Granular Privacy Controls:** Expand visibility to *Private*, *Link-Only / Friends*, and *Public*, plus optional approximate-location fuzzing for sensitive spots.
- **User Profiles & Curated Collections:** Follow other travelers and browse themed collections (*Best Sunrise Pull-offs*, *Quiet Lakesides*).

---

## Phase 4: Power Features & Magic

*Goal: Make PathTraveled feel indispensable on the road.*

- **Live "Ahead-of-Me" Radar & Proximity Alerts:** Background mobile radar that alerts drivers (via spoken audio + CarPlay/Android Auto) when approaching a saved or top-rated unmarked stop 1–2 km ahead.
- **Auto-Generated Trip Reels:** Export short 3D map-flyover videos tracing the driven route and surfacing photos/videos at each stop.
- **Environmental Metadata:** Auto-attach elevation, compass direction of the view, and golden-hour/sunset timing to pins.

---

## Dropped / Out-of-Scope Features

- **Offline Map Regions / Downloadable Offline Map Tiles (DROPPED):** Explicitly removed from the roadmap. Dropping downloadable offline maps eliminates Google Maps Platform ToS conflicts (no tile pre-fetching/caching) and avoids maintaining a second map renderer (MapLibre + OpenStreetMap / Protomaps). PathTraveled remains **100% on Google Maps Platform**.
