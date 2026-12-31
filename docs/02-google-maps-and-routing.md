# Google Maps & Routing Architecture

## Core Strategy

Treat **Google Maps Platform** strictly as the **rendering, web-planning, and navigation handoff layer**, while keeping all user-generated coordinates, EXIF metadata, routes, and media as **first-party data** in PostgreSQL + PostGIS.

Because downloadable offline map tiles are scrapped, PathTraveled stays **100% on Google Maps Platform** with no map-mixing or tile-caching Terms of Service conflicts.

---

## 1. Google Maps APIs Mapped to Roadmap

Google Maps Platform uses per-SKU monthly free usage caps (10,000/mo Essentials, 5,000/mo Pro, 1,000/mo Enterprise), while native mobile map views remain unlimited.

| Phase | Feature | Google Maps Service | Free Cap & Paid Tier |
| :--- | :--- | :--- | :--- |
| **Phase 1 (MVP)** | Interactive mobile map & photo-thumbnail pins | **Maps SDK for Android / iOS** | **Unlimited free** (standard styling) |
| **Phase 1 (MVP)** | "Navigate Here" turn-by-turn handoff | **Google Maps URLs** (deep link) | **Unlimited free** (no API key) |
| **Phase 1 (MVP)** | Auto-tagging town/region from GPS (optional) | **Geocoding API** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 2** | Shareable read-only web trip stories | **Maps JavaScript API** (Dynamic Maps) | 10,000/mo free, then $7 / 1K |
| **Phase 2** | Link preview thumbnails for shared trips | **Static Maps API** (Essentials) | 10,000/mo free, then $2 / 1K |
| **Phase 2** | Optional GPS trail road snapping | **Roads API – Route Traveled** (Pro) | 5,000/mo free, then $10 / 1K |
| **Phase 3** | Web "Planned Corridor" route geometry | **Routes API – Compute Routes** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 4** | Auto-attaching pin altitude | **Elevation API** (Pro) | 5,000/mo free, then $5 / 1K |
| **Phase 4** | 3D map-flyover trip reels | **Photorealistic 3D Tiles** (Enterprise) | 1,000/mo free, then $6 / 1K |

### Terms of Service & Cost Guardrails
* **No Cloud-Based Map Styling in MVP:** Turning on Cloud styling switches native mobile map loads to Dynamic Maps billing (10K/mo cap). Stick to default maps or local JSON styling.
* **First-Party Data vs. 30-Day Cache Rule:** Raw phone GPS, photo EXIF coordinates, and recorded `.gpx` tracks are 100% PathTraveled's data and can be stored indefinitely. Only Google-returned enrichments (reverse-geocoded labels, Routes polylines, snapped roads) fall under Google's 30-day cache limit.
* **Offline Capture Queue is Compliant:** Saving your own GPS coordinates, photos, and notes locally while offline and syncing later does not violate Google's no-tile-caching rule.
* **Raw Polylines First (Phase 2):** Draw recorded GPS breadcrumbs directly on the native SDK for free; offer "Snap to Roads" only as an optional manual cleanup action.
* **API Key Lockdown:** Restrict keys by Android package + SHA-1, iOS Bundle ID, and web HTTP referrer, and configure hard daily quota caps in Google Cloud Console.

---

## 2. Two-Mode Discovery Architecture ("Along My Route")

Because the consumer Google Maps app is a black box (PathTraveled cannot observe when Google Maps auto-reroutes a driver mid-trip), discovery is split cleanly into two modes:

| Mode | Platform | Layer 1 (Routes API) | Layer 2 (PostGIS Query) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Planned Corridor** | **Web App Only** | Google Routes API (`computeRoutes`) | `ST_DWithin` along route polyline, ordered by `ST_LineLocatePoint` | Pre-trip planning, picking stops, and handing off to Google Maps |
| **2. Live "Ahead-of-Me" Radar** | **Mobile App** | **0 calls** | Forward-cone query (~5 km) using live GPS + compass bearing (`heading`) | Background driving alerts; works even if Google Maps reroutes the driver |

---

## 3. Mode 1: Planned Corridor (Web App)

### Layer 1: Google Routes API (`computeRoutes`)
* **Stop Limit & Tier Sweet Spot:** Cap each trip leg at **9 intermediate stops** (11 total points including origin and destination).
  * **Routes API Essentials:** Up to 10 intermediate stops (10K free/mo, $5/1K after).
  * **Routes API Pro:** Triggered at 11–25 stops or if `optimizeWaypointOrder: true` (5K free/mo, $10/1K after).
  * **Google Maps URL Handoff:** Accepts up to **9 waypoints** on mobile app/desktop (3 in mobile browser).
* **Auto-Split Long Trips:** If a user selects >9 stops on a multi-day trip, let them plan the full trip on web and automatically split the handoff into **Leg 1**, **Leg 2**, etc. (where Leg 1's last stop becomes Leg 2's `origin`).
* **Keep Calls in Essentials Tier:**
  * Set `"routingPreference": "TRAFFIC_UNAWARE"` (live traffic isn't needed for pre-trip planning).
  * Leave `optimizeWaypointOrder` turned **off** (PostGIS `ST_LineLocatePoint` already orders stops sequentially along the route for free).
  * Debounce recalculations or use an explicit "Update Route" action when selecting stops.

Example `computeRoutes` request:
```json
{
  "origin": { "location": { "latLng": { "latitude": 7.2906, "longitude": 80.6337 } } },
  "destination": { "location": { "latLng": { "latitude": 6.9497, "longitude": 80.7891 } } },
  "intermediates": [
    { "location": { "latLng": { "latitude": 7.1520, "longitude": 80.6910 } } },
    { "location": { "latLng": { "latitude": 7.0110, "longitude": 80.7420 } } }
  ],
  "travelMode": "DRIVE",
  "routingPreference": "TRAFFIC_UNAWARE"
}
```

### Layer 2: PostGIS Spatial Corridor Query
Simplify the polyline first (`ST_Simplify`) for fast spatial indexing, filter by buffer distance, and order by `ST_LineLocatePoint` so stops appear in exact driving sequence:

```sql
WITH route AS (
  -- Simplified LineString of the route (SRID 4326)
  SELECT ST_Simplify(ST_GeomFromText(:route_wkt, 4326), 0.0005) AS geom
)
SELECT
  p.id,
  p.title,
  p.tags,
  ST_Distance(p.location::geography, r.geom::geography) AS distance_m,
  ST_LineLocatePoint(r.geom, p.location) AS progress_pct
FROM pins p
CROSS JOIN route r
WHERE (p.visibility = 'public' OR p.user_id = :current_user_id)
  AND ST_DWithin(p.location::geography, r.geom::geography, :buffer_meters)
ORDER BY progress_pct ASC;
```

* **Buffer Presets:**
  * **On the Roadside:** 150–300m (direct pull-offs & viewpoints)
  * **Quick Detour:** 2 km (short turn-offs)
  * **Explore Area:** 5–10 km (hidden gems near the corridor)
* **Crow-Flies vs. Detour:** Show straight-line distance immediately from PostGIS; only calculate actual road detour when a user adds/inspects a specific stop.

### Multi-Stop Handoff to Google Maps ($0)
Build a standard deep link (or QR code / "Send to Phone" link) with ordered coordinates separated by `|` (`%7C`):

```text
https://www.google.com/maps/dir/?api=1&origin=7.2906,80.6337&destination=6.9497,80.7891&waypoints=7.1520,80.6910%7C7.0110,80.7420&travelmode=driving
```

---

## 4. Mode 2: Live "Ahead-of-Me" Radar (Mobile)

* Runs while driving (in foreground or background alongside Google Maps).
* Uses **zero** Google Routes API calls.
* Queries PostGIS every few kilometers for pins inside a **~5 km forward-facing cone** computed from the device's live GPS coordinates and compass bearing (`heading`).
* Automatically adapts if Google Maps reroutes the driver around traffic onto a different road.
