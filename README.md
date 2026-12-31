# PathTraveled — Planning & Architecture

Planning documentation and architectural decisions for **PathTraveled**, a personal-first travel app for capturing, organizing, and discovering unmarked scenic roadside stops with photos and videos.

## Documents

1. **[Product Vision & Roadmap](docs/01-roadmap.md)** — Core problem, build philosophy, MVP scope, and Phases 1–4 feature roadmap.
2. **[Google Maps & Routing Architecture](docs/02-google-maps-and-routing.md)** — Google Maps Platform API mapping, cost/ToS guardrails, Planned Corridor (web planner + PostGIS), Live "Ahead-of-Me" Radar, and multi-stop handoff.
3. **[Apple CarPlay & Android Auto](docs/03-carplay-and-android-auto.md)** — Platform strategy, phased in-car rollout, CarPlay Google Maps handoff workaround, and driving audio/Live Activity alerts.

## Key Architectural Decisions (Summary)

* **Single-Player First:** Build a fast, reliable personal utility first; community discovery layers on top later.
* **100% Google Maps Platform:** Offline downloadable map tiles are scrapped. Use Google Maps SDK (mobile), Maps JS API (web), Routes API (web planning), and free Google Maps URLs (navigation handoff). All user coordinates, EXIF data, routes, and media remain 100% first-party data in PostgreSQL + PostGIS.
* **Split Discovery Modes:**
  * **Planned Corridor (Web App Only):** Pre-trip route planning using Google Routes API + PostGIS corridor search, capped at 9 intermediate stops per leg for clean Google Maps URL handoff.
  * **Live "Ahead-of-Me" Radar (Mobile):** Zero-API-call forward-cone PostGIS query using live GPS and compass heading—works seamlessly even when Google Maps auto-reroutes the driver.
* **In-Car Co-Pilot First:** Start with zero-entitlement background spoken proximity alerts and voice pin-dropping before adding native Android Auto (POI) and Apple CarPlay (Driving Task) interfaces.
