# PathTraveled — Planning & Architecture

**PathTraveled** is a road-trip and scenic-discovery app built for the *journey*, not just destinations. It lets travelers pin unmarked roadside pull-offs, hidden viewpoints, and scenic stretches with photos and videos, plan routes around them, and receive hands-free heads-up alerts while driving.

## Planning Documents

* **[Product Roadmap](./docs/roadmap.md)** — Phased feature plan from Phase 1 (Personal MVP) through Phase 4 (Power Features).
* **[Google Maps & Routing Architecture](./docs/google-maps-architecture.md)** — API mapping, cost guardrails, PostGIS spatial queries, Web "Along My Route" planner, multi-stop handoff, and Mobile Live "Ahead-of-Me" Radar.
* **[Apple CarPlay & Android Auto Integration](./docs/carplay-android-auto.md)** — In-car rollout strategy, CarPlay entitlement approach, Google Maps handoff workaround, and driving-safe audio/Live Activity alerts.

## Key Architectural Decisions (Locked In)

| Area | Decision | Rationale |
| :--- | :--- | :--- |
| **Product Strategy** | Build for personal utility first (single-player → community) | Avoids bloat and cold-start dependency; validates real road-trip workflows immediately. |
| **Map Provider** | **100% Google Maps Platform** (Offline Map Regions scrapped) | Eliminates map-mixing ToS issues and dual-renderer maintenance; keeps mobile map views free and unlimited. |
| **Data Ownership** | All raw GPS, EXIF, GPX, and media stored as first-party data | Avoids Google's 30-day caching restriction on Google-enriched outputs. |
| **Along My Route (Planned Corridor)** | **Web app only** (for pre-trip planning) | Uses Google Routes API (Essentials tier) + PostGIS corridor query; caps legs at 9 intermediate stops for clean Google Maps URL handoff. |
| **In-Car Discovery** | **Live "Ahead-of-Me" Radar** on mobile | Queries PostGIS forward-cone directly using live GPS + heading with $0 Routes API cost; works seamlessly even if Google Maps reroutes. |
| **CarPlay Category** | **Driving Task** (`com.apple.developer.carplay-driving-task`) | Avoids Navigation entitlement's mandatory turn-by-turn requirement while enabling drive logging, pin dropping, and Google Maps handoff. |
| **Driving Alerts** | **Spoken Audio (TTS) + CarPlay Live Activities (iOS 26+)** | Standard notifications are suppressed in CarPlay and Driving Focus; audio prompts duck media cleanly over Google Maps. |
