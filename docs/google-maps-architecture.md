# Google Maps & Routing Architecture

PathTraveled stays **100% on Google Maps Platform** (Maps SDK + Routes API + Google Maps URLs). Google Maps serves strictly as the **rendering and navigation handoff layer**, while all user-generated coordinates, EXIF data, `.gpx` tracks, and media remain first-party PathTraveled data.

---

## 1. Google Maps APIs Mapped to Roadmap

Google Maps Platform uses per-SKU monthly free usage caps (10,000/mo Essentials, 5,000/mo Pro, 1,000/mo Enterprise), while standard native mobile map views remain unlimited.

| Phase | Feature | Google Maps Service | Free Cap & Paid Tier |
| :--- | :--- | :--- | :--- |
| **Phase 1 (MVP)** | Interactive mobile map & custom photo-thumbnail pins | **Maps SDK for Android / iOS** | **Unlimited free** (standard styling) |
| **Phase 1 (MVP)** | "Navigate Here" handoff to turn-by-turn GPS | **Google Maps URLs** (deep link) | **Unlimited free** (no API key) |
| **Phase 1 (MVP)** | Auto-tagging town/region from GPS (optional) | **Geocoding API** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 2** | Shareable read-only web trip stories | **Maps JavaScript API** (Dynamic Maps) | 10,000/mo free, then $7 / 1K |
| **Phase 2** | Link preview thumbnails for shared trips | **Static Maps API** (Essentials) | 10,000/mo free, then $2 / 1K |
| **Phase 2** | Optional road-snapping for noisy GPS trails | **Roads API – Route Traveled** (Pro) | 5,000/mo free, then $10 / 1K |
| **Phase 3 (Web)** | "Along My Route" planned corridor & multi-stop preview | **Routes API – Compute Routes** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 4** | Auto-attaching pin altitude | **Elevation API** (Pro) | 5,000/mo free, then $5 / 1K |
| **Phase 4** | 3D map-flyover trip reels | **Photorealistic 3D Tiles** (Enterprise) | 1,000/mo free, then $6 / 1K |

---

## 2. Compliance & Cost Guardrails

* **First-Party Data Boundary (30-Day Cache Rule):** Google limits caching of Google API outputs (Geocoding, Routes, Roads) to 30 consecutive days. Raw phone GPS coordinates, EXIF coordinates, and recorded `.gpx` tracks are 100% first-party data and can be stored permanently with no restrictions.
* **Keep MVP Costs at $0:**
  * Stick to default or local JSON map styling on Android/iOS (enabling Cloud-based map styling switches billing to Dynamic Maps, capped at 10K/mo).
  * Use free Google Maps URLs for navigation handoff instead of the paid Navigation SDK.
  * Render raw GPS breadcrumbs as native polylines first; treat Roads API snapping as an optional cleanup action.
  * Restrict API keys by Android package + SHA-1, iOS Bundle ID, or Web HTTP referrer, and set hard daily quota caps in Google Cloud Console.

---

## 3. Two-Mode Spatial Discovery (PostGIS)

| Mode | Platform | Layer 1 (Google Routes API) | Layer 2 (PostGIS Query) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Planned Corridor ("Along My Route")** | **Web App Only** | 1 Essentials call for baseline route + 1 call after stops are selected | `ST_Simplify` + `ST_DWithin` along polyline, ordered by `ST_LineLocatePoint` | Pre-trip discovery, building multi-stop itineraries, and handing off to Google Maps. |
| **2. Live "Ahead-of-Me" Radar** | **Mobile App (Driving)** | **0 calls** | Forward-facing cone (~5 km) using live GPS + compass bearing (`heading`) | Background proximity alerts while driving; automatically adapts if Google Maps reroutes. |

### Why Mode 2 Beats Live Rerouting APIs
Once handed off to the Google Maps consumer app, PathTraveled cannot see internal reroutes made by Google Maps. Because Mode 2 queries a forward-facing spatial cone directly against PostGIS using live device GPS and heading, PathTraveled automatically alerts drivers to scenic spots on any new road with **$0 Routes API cost**.

---

## 4. Web Planner: "Along My Route" & Multi-Stop Handoff

### Layer 2: PostGIS Corridor Query
Simplify the polyline first (`ST_Simplify`) for fast index lookups, and order pins sequentially along the journey using `ST_LineLocatePoint` (preventing hairpin turns from scrambling stop order):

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

**UX Presets for Corridor Buffer:**
* **On the Roadside (150–300m):** Pull-offs and viewpoints directly along the road.
* **Quick Detour (2 km):** Short turnoffs worth a 5-minute stop.
* **Explore Area (5–10 km):** Hidden gems near the corridor.

### Multi-Stop Limits & Pricing Alignment

| Stage | Max Intermediate Stops | Pricing / Cap | Notes |
| :--- | :--- | :--- | :--- |
| **Routes API (Essentials)** | **Up to 10 stops** | 10,000 free/mo, then $5 / 1K | Keep `TRAFFIC_UNAWARE` and `optimizeWaypointOrder: false` |
| **Routes API (Pro)** | **11 to 25 stops** | 5,000 free/mo, then $10 / 1K | Triggered automatically at 11+ stops or with waypoint optimization |
| **Google Maps URL Handoff** | **9 stops** (App/Desktop)<br>**3 stops** (Mobile web) | **Unlimited free** | Extra stops beyond the limit are silently ignored |

**Design Rule:** Cap each handoff leg at **9 intermediate stops** (11 total points including origin & destination). This keeps every Routes API call in the cheaper Essentials tier and matches the Google Maps mobile app URL limit. For longer multi-day trips, auto-split the handoff into **Leg 1** and **Leg 2** buttons.

### Routes API Multi-Stop Request Example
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

### Free Google Maps Handoff URL
Pass the ordered stop coordinates separated by `%7C` (`|`):
```text
https://www.google.com/maps/dir/?api=1&origin=7.2906,80.6337&destination=6.9497,80.7891&waypoints=7.1520,80.6910%7C7.0110,80.7420&travelmode=driving
```
