# PathTraveled — Product Vision & Roadmap

## Core Problem

Google Maps is built for **destinations and businesses**, not the **journey**. Unmarked roadside pull-offs, hidden viewpoints, waterfalls, and quiet scenic stretches fall through the cracks. PathTraveled solves this by letting travelers drop pins on unmarked roadside spots with photos, videos, and practical pull-off notes.

## Approach

* **Build for Yourself First:** Focus on shipping a great, frictionless personal utility rather than premature monetization or growth hacks.
* **Single-Player to Network:** Every phase delivers a complete, usable product on its own. Public discovery grows naturally as users opt to share pins.

---

## Roadmap Overview

| Phase | Core Theme | Primary Goal |
| :--- | :--- | :--- |
| **Phase 1 (MVP)** | **Personal Capture** | Drop pins with photos/videos anywhere—even without cell service—and view them on your own map. |
| **Phase 2** | **Paths & Sharing** | Connect pins into full road trips, record routes, and share interactive trip links. |
| **Phase 3** | **Community Discovery** | Discover unmarked spots along planned routes (web) or ahead while driving (mobile), and verify spot conditions. |
| **Phase 4** | **Power Features** | Proximity "heads-up" driving alerts, automated 3D map-flyover recaps, and environmental metadata. |

---

## Phase 1: The MVP (Personal Utility)

*Goal: Ship a fast, reliable tool usable on a road trip right away.*

### Included in MVP
* **Frictionless Pin Dropping**
  * **One-Tap Live Pin:** Capture exact GPS coordinates instantly while stopped on the roadside.
  * **EXIF Auto-Import:** Shoot with the phone's native camera and import photos/videos later—automatically extracting embedded GPS coordinates and timestamps.
  * **Manual Pin Adjustment:** Drag a pin on the map if GPS drifted or to mark a spot driven past.
* **Offline-First Capture Queue**
  * Save pins, notes, GPS coordinates, and media locally on the device when out of cell range and auto-sync to the cloud once back online. *(Note: Local capture queue only; downloadable offline base map tiles are not part of the roadmap.)*
* **Lightweight Spot Details**
  * Title, short description, and quick tags (e.g., *Viewpoint, Roadside Pull-off, Waterfall, Sunset, Wildlife*).
  * Practical roadside fields: **Parking/Pull-off safety** (e.g., *Safe shoulder, Lay-by, Dirt turnout*) and **Visibility** (*Private* or *Public*—included from day one to avoid future migrations).
* **Personal Map & Gallery View**
  * Interactive map with clustered photo-thumbnail pins.
  * Tap-to-open card with photo/video carousel, date visited, and a **"Navigate Here"** button handing exact coordinates off to Google Maps, Apple Maps, or Waze.

### Intentionally Excluded from MVP
* Turn-by-turn navigation
* Social feeds, followers, and commenting
* In-app video editing
* Complex search

---

## Phase 2: Paths, Trips & Sharing

*Goal: Turn isolated pins into actual "paths traveled."*

* **Trip & Route Grouping:** Bundle pins into named journeys (e.g., *Hill Country Loop – Dec 2026*) with dates and summary stats.
* **Background Route Tracking & GPX:** Optionally record GPS breadcrumb trails while driving, or import/export `.gpx` files so roadside pins sit directly on the driven path.
* **Shareable Web Stories:** Generate clean, read-only web links for any trip showing the route, clickable pins, and media in any browser.
* **Bucket List ("Want to Visit"):** Drop placeholder pins for unvisited spots and convert them to *Visited* once media is added.

---

## Phase 3: Community & Discovery

*Goal: Open the map so travelers can find each other's hidden roadside stops.*

* **Explore Map & Filtering:** Browse public pins by tags, media type, or recency.
* **Planned Corridor Search (Web App Only):** Pick a start and destination in the web planner, surface unmarked scenic stops along the route buffer, select stops, and hand off the multi-stop route to Google Maps.
* **Live "Ahead-of-Me" Radar (Mobile):** Detect upcoming unmarked scenic spots in a forward cone based on live GPS and compass heading while driving.
* **Crowd-Sourced Spot Conditions:** Let travelers add seasonal photos to existing spots and post quick condition updates (*"Overgrown," "Room for 2 cars," "Clear view"*).
* **Granular Privacy Controls:** Expand to *Private*, *Link-Only / Friends*, and *Public*, plus optional approximate location fuzzing for sensitive spots.
* **User Profiles & Curated Collections:** Follow travelers and browse themed collections (e.g., *Best Sunrise Pull-offs*).

---

## Phase 4: Power Features & Magic

*Goal: Make the app indispensable on the road.*

* **Proximity "Heads-Up" Alerts:** Background spoken audio alerts and CarPlay Live Activities notifying the driver 1–2 km before an upcoming scenic pull-off so they can slow down safely.
* **Auto-Generated Trip Reels:** Export a short 3D map-flyover video tracing the route and surfacing photos/clips at each stop.
* **Environmental Metadata:** Automatically attach elevation, compass direction of the view, and golden-hour/sunset timing to each pin.
* **In-Car Integration:** Native Android Auto (POI) and Apple CarPlay (Driving Task) dashboards.

### Explicitly Scrapped
* **Downloadable Offline Map Regions:** Removed to keep the mapping stack 100% on Google Maps Platform without violating tile-caching Terms of Service or maintaining a dual-renderer architecture.
