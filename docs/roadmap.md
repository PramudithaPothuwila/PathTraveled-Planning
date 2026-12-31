# PathTraveled — Product Roadmap

## Core Concept
Google Maps is built for destinations and businesses, leaving unmarked roadside pull-offs, hidden viewpoints, and quiet scenic stretches unmapped. **PathTraveled** starts as a single-player personal capture tool and grows organically into a community-verified map of scenic roadside stops.

---

## Roadmap Overview

| Phase | Core Theme | Primary Goal |
| :--- | :--- | :--- |
| **Phase 1 (MVP)** | **Personal Capture** | Drop pins with photos/videos anywhere—even offline—and view them on your own map. |
| **Phase 2** | **Paths & Sharing** | Connect pins into full road trips, record routes, and share interactive trip links. |
| **Phase 3** | **Community Discovery** | Discover unmarked spots along planned routes (Web) and verify road/parking conditions. |
| **Phase 4** | **Power Features** | Live "Ahead-of-Me" radar & proximity alerts while driving, trip reels, and environmental metadata. |

> **Scope Decision:** Downloadable **Offline Map Regions** (cached base map tiles) have been **scrapped** so the app can remain 100% on Google Maps Platform without tile-caching ToS conflicts. Offline *capture* (saving local GPS, EXIF, photos, and notes to sync later) remains in Phase 1.

---

## Phase 1: The MVP (Personal Utility)
*Goal: Ship a fast, reliable tool usable on a road trip immediately.*

* **Frictionless Pin Dropping**
  * **One-Tap Live Pin:** Capture exact GPS coordinates instantly while stopped on the roadside.
  * **EXIF Auto-Import:** Shoot with the phone's native camera and import photos/videos later—auto-extracting embedded GPS coordinates and timestamps to place pins.
  * **Manual Pin Adjustment:** Drag pins on the map to correct GPS drift or mark a spot passed earlier.
* **Offline-First Capture Queue**
  * Save pins, notes, and media locally on-device (SQLite/Realm) when cell service is unavailable; auto-sync to the cloud once back on Wi-Fi or 4G/5G.
* **Lightweight Spot Details**
  * Title, short description, and quick tags (*Viewpoint, Roadside Pull-off, Waterfall, Sunset, Wildlife*).
  * Practical roadside metadata: **Parking/Pull-off safety** (*Safe shoulder, Lay-by, Dirt turnout*) and **Visibility** (*Private* or *Public* from day one to avoid schema migrations later).
* **Personal Map & Gallery View**
  * Interactive map with clustered photo-thumbnail pins.
  * Tap-to-open card with photo/video carousel, date visited, and a **"Navigate Here"** button handing exact coordinates to Google Maps, Apple Maps, or Waze.

**Intentionally Out of MVP Scope:** Turn-by-turn navigation, social feeds/followers, commenting, in-app video editing, and complex search.

---

## Phase 2: Paths, Trips & Sharing
*Goal: Turn isolated pins into connected journeys.*

* **Trip & Route Grouping:** Bundle pins into named journeys with start/end dates and summary stats.
* **Background Route Tracking & GPX:** Optionally record GPS breadcrumb trails while driving, or import/export `.gpx` files so roadside pins sit directly on the driven road line.
* **Shareable Web Stories:** Clean, read-only web links for any trip showing the route, clickable pins, and media without requiring an app download.
* **Bucket List ("Want to Visit"):** Drop placeholder pins for unvisited spots and mark them *Visited* once personal media is added.

---

## Phase 3: Community & Discovery
*Goal: Open the map so travelers can discover each other's hidden roadside stops.*

* **Explore Map & Filtering:** Browse public pins by tags, media type, or recency.
* **"Along My Route" Planned Corridor (Web App):** Pick a start and destination in the web planner to surface unmarked scenic stops within a buffer of the road, add up to 9 stops per leg, and hand off to Google Maps.
* **Crowd-Sourced Spot Conditions:** Allow travelers to add seasonal photos to existing spots and post quick condition updates (*"Overgrown," "Room for 2 cars," "Clear view"*).
* **Granular Privacy Controls:** Expand visibility to *Private*, *Link-Only / Friends*, and *Public*, plus optional approximate-location fuzzing for sensitive spots.
* **User Profiles & Curated Collections:** Follow other travelers and browse themed collections (*Best Sunrise Pull-offs*, *Quiet Lakesides*).

---

## Phase 4: Power Features & In-Car Magic
*Goal: Make the app indispensable while on the road.*

* **Live "Ahead-of-Me" Radar & Proximity "Heads-Up" Alerts:** Background PostGIS forward-cone radar that delivers spoken audio alerts (and CarPlay Live Activities) when approaching unmarked scenic spots ahead.
* **In-Car Integrations:** Voice co-pilot mode, Android Auto (POI category), and Apple CarPlay (Driving Task category).
* **Auto-Generated Trip Reels:** Export a short 3D map-flyover video tracing the route and surfacing photos/videos at each stop.
* **Environmental Metadata:** Automatically attach elevation, view compass bearing, and golden-hour/sunset timing to pins.
