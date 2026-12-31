# 02 — Google Maps & Routing Architecture

## Core Architectural Decision

With downloadable **offline maps dropped**, PathTraveled stays **100% on Google Maps Platform** with zero map-mixing or tile-caching Terms of Service conflicts.

- **Google Maps Platform** is used strictly as the **rendering, route-calculation, and navigation-handoff layer**.
- **First-Party Data Ownership:** All phone GPS coordinates, photo EXIF coordinates, `.gpx` tracks, spot metadata, and media are 100% PathTraveled's own data stored permanently in PostgreSQL + PostGIS and object storage.

---

## 1. Google Maps Platform APIs Mapped to Roadmap

Google Maps Platform provides per-SKU monthly free usage caps (10,000/mo Essentials, 5,000/mo Pro, 1,000/mo Enterprise), while standard native mobile map views remain unlimited.

| Phase | Feature | Google Maps Service | Free Cap & Paid Tier |
| :--- | :--- | :--- | :--- |
| **Phase 1 (MVP)** | Interactive mobile map & custom photo-thumbnail pins | **Maps SDK for Android / iOS** | **Unlimited free** (standard / local JSON styling) |
| **Phase 1 (MVP)** | "Navigate Here" handoff to turn-by-turn GPS | **Google Maps URLs** (deep link) | **Unlimited free** (no API key required) |
| **Phase 1 (MVP)** | Auto-tagging town/region from GPS (optional) | **Geocoding API** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 2** | Shareable read-only web trip stories | **Maps JavaScript API** (Dynamic Maps) | 10,000/mo free, then $7 / 1K |
| **Phase 2** | Link preview thumbnails for shared trips | **Static Maps API** (Essentials) | 10,000/mo free, then $2 / 1K |
| **Phase 2** | Optional cleanup snapping noisy GPS trails to roads | **Roads API — Route Traveled** (Pro) | 5,000/mo free, then $10 / 1K |
| **Phase 3** | Web "Along My Route" Planned Corridor | **Routes API — Compute Routes** (Essentials) | 10,000/mo free, then $5 / 1K |
| **Phase 4** | Auto-attaching pin altitude | **Elevation API** (Pro) | 5,000/mo free, then $5 / 1K |
| **Phase 4** | 3D map-flyover trip reels | **Photorealistic 3D Tiles** (Enterprise) | 1,000/mo free, then $6 / 1K |

---

## 2. ToS & $0 MVP Cost Guardrails

1. **No Cloud-Based Map Styling on Mobile:** Standard Maps SDK loads on Android/iOS are unlimited and free. Enabling Cloud-based map styling switches billing to Dynamic Maps (10,000/mo free cap). Stick to default maps or local JSON styling.
2. **Use Free Deep Links Instead of Navigation SDK:** Never pay for the Navigation SDK ($25/1K). Hand off turn-by-turn directions via standard Google Maps URLs:
   ```text
   https://www.google.com/maps/dir/?api=1&destination=7.9570,80.7603&travelmode=driving
   ```
3. **30-Day Cache Rule:** Google limits caching of Google-enriched outputs (Geocoding, Routes, Roads) to 30 consecutive days. Keep a clean separation: store raw GPS, EXIF, and `.gpx` permanently; treat Google API outputs as ephemeral/refreshable.
4. **Render Raw Polylines First (Phase 2):** Draw recorded GPS trails natively on the map SDK for free; make Roads API snapping an explicit opt-in action.
5. **Lock Down API Keys Immediately:** Restrict keys by Android package + SHA-1, iOS Bundle ID, or web HTTP referrer, and set hard daily quota caps in Google Cloud Console.

---

## 3. Two-Mode Spatial Discovery Architecture

Because the consumer Google Maps app is a black box (once handed off, PathTraveled cannot see if Google Maps reroutes the driver) and the Routes API is stateless, spatial discovery is split into two distinct modes:

| Mode | Platform | Layer 1 (Routes API) | Layer 2 (PostGIS Query) | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **1. Planned Corridor** | **Web App Only** | 1 Essentials call per trip (+1 when recalculating with selected stops) | `ST_DWithin` along simplified route polyline, ordered by `ST_LineLocatePoint` | Pre-trip discovery, building a multi-stop itinerary, and handing off to Google Maps |
| **2. Live "Ahead-of-Me" Radar** | **Mobile App** | **0 calls** | Query pins inside a **~5 km forward cone** using live GPS + compass bearing/heading | Real-time driving alerts; works seamlessly even if Google Maps reroutes onto a different road |

---

## 4. Deep Dive: Mode 1 — Web Planned Corridor ("Along My Route")

### Layer 1: Google Routes API (`computeRoutes`)
- Call `computeRoutes` with `origin` and `destination` to get the baseline route polyline.
- Keep `routingPreference: "TRAFFIC_UNAWARE"` and leave `optimizeWaypointOrder` **off** — this keeps requests in the **Essentials** tier (10,000 free/mo) instead of doubling cost to Pro.
- Debounce route recalculations when users click multiple stops (or provide an explicit "Update Route" action).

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
Simplify the polyline first (~50–100m tolerance) so spatial indexing stays fast, filter within the corridor buffer, and order pins sequentially along the route using `ST_LineLocatePoint` (giving free sequential stop ordering without paid waypoint optimization):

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

### UX & Corridor Rules
- **Buffer Presets:**
  - **On the Roadside (150–300 m):** Direct pull-offs and viewpoints.
  - **Quick Detour (2 km):** Short turn-offs worth ~5 minutes.
  - **Explore Area (5–10 km):** Hidden gems near the corridor.
- **Straight-Line vs. Detour Time:** Show cheap `ST_DWithin` distance immediately; compute actual driving detour time only when a user inspects or adds a stop.
- **Ranking & Clustering:** Cluster pins on long trips and rank list results by recency of condition updates, media count, and matching user tags.

### Multi-Stop Limits & Google Maps URL Handoff

| Stage | Max Intermediate Stops | Pricing / Cap | Key Constraint |
| :--- | :--- | :--- | :--- |
| **Routes API (Essentials)** | **Up to 10 stops** | 10,000 free/mo, then $5 / 1K | `TRAFFIC_UNAWARE` + no waypoint optimization |
| **Routes API (Pro)** | **11 to 25 stops** | 5,000 free/mo, then $10 / 1K | Triggered at 11+ stops or with `optimizeWaypointOrder: true` |
| **Google Maps URL Handoff** | **9 stops** (App / Desktop)<br>**3 stops** (Mobile browser) | **Unlimited free** | Extra stops beyond the cap are silently ignored |

- **Design Sweet Spot:** Cap each handoff leg at **9 intermediate stops** (11 total points including origin and destination). This matches the Google Maps mobile app limit and stays strictly within the cheaper Routes API Essentials tier.
- **Auto-Split Long Trips:** If a user selects more than 9 stops on a multi-day trip, automatically split the handoff into **Leg 1** and **Leg 2** buttons (Leg 1's final stop becomes Leg 2's origin).
- **Handoff URL Format** (coordinates ordered by `progress_pct`, separated by `%7C`):
  ```text
  https://www.google.com/maps/dir/?api=1&origin=7.2906,80.6337&destination=6.9497,80.7891&waypoints=7.1520,80.6910%7C7.0110,80.7420&travelmode=driving
  ```

---

## 5. Mode 2 — Mobile Live "Ahead-of-Me" Radar

- Runs in the background on mobile while the user drives (even with Google Maps open full-screen for turn-by-turn directions).
- Periodically queries PostGIS (every few kilometers) for scenic pins within a **~5 km forward-facing cone** based on current GPS coordinates and driving heading.
- **Benefits:**
  - **$0 Google Routes API cost** during driving.
  - **Immune to rerouting:** If Google Maps reroutes around traffic or the driver takes an unplanned scenic detour, the forward cone automatically picks up unmarked stops on the new road.
