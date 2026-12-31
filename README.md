# PathTraveled — Planning & Architecture

**PathTraveled** is a road-trip and scenic-discovery app built for the *journey*, not just destinations. It lets travelers pin unmarked scenic roadsides, hidden viewpoints, pull-offs, and quiet stretches that do not exist on Google Maps, attach photos and videos, and discover unmarked stops along their path.

## Build Philosophy

- **Product-First ("Field of Dreams"):** Focus on building a fast, genuinely useful personal road-trip tool first; defer business model, pricing, and audience segmentation until the product proves itself in real-world use.
- **Single-Player First, Community Second:** The app must be immediately useful to a solo traveler before any network effects exist.

---

## Planning Documents

| Document | Scope |
| :--- | :--- |
| [01 — Product Roadmap](docs/01-roadmap.md) | Vision, Phase 1 (MVP) through Phase 4 features, MVP exclusions, and dropped features |
| [02 — Google Maps & Routing Architecture](docs/02-google-maps-and-routing.md) | Google Maps Platform API mapping, $0 MVP guardrails, Web Planned Corridor (PostGIS), and Mobile Live "Ahead-of-Me" Radar |
| [03 — CarPlay & Android Auto](docs/03-carplay-and-android-auto.md) | Platform strategy, 3-stage in-car rollout, CarPlay Google Maps handoff workaround, and driving alerts |

---

## Locked-In Decisions Summary

| Area | Decision |
| :--- | :--- |
| **Offline Maps** | **Dropped.** Downloadable offline map regions/tiles (OSM/Protomaps/MapLibre) are removed from the roadmap. We stay **100% on Google Maps Platform**. *(Phase 1 still keeps a lightweight offline-first local capture queue for saving your own GPS, EXIF, photos, and notes until back online.)* |
| **Map & Routing Stack** | **100% Google Maps Platform** (Maps SDK for Android/iOS, Maps JS API, Routes API, Google Maps URLs) + **PostgreSQL/PostGIS** for all first-party pins and spatial queries. |
| **Planned Corridor ("Along My Route")** | **Web app only** (pre-trip planning). Uses Google Routes API (`computeRoutes`, Essentials tier) + PostGIS `ST_DWithin` / `ST_LineLocatePoint`, capped at **9 intermediate stops per leg** for free Google Maps URL handoff. |
| **Live Driving Discovery** | **Mobile Live "Ahead-of-Me" Radar.** Queries PostGIS with a ~5 km forward cone using live GPS + heading ($0 Routes API cost; works seamlessly even when Google Maps reroutes). |
| **Turn-by-Turn Navigation** | Hand off to Google Maps via free deep links (`https://www.google.com/maps/dir/...` on web/mobile, `geo:` on Android Auto, `comgooglemaps://` via `CPTemplateApplicationScene` on CarPlay). No paid Navigation SDK. |
| **In-Car Platforms** | **Stage 1:** Background audio Co-Pilot + voice pin dropping. **Stage 2:** Android Auto (POI category). **Stage 3:** Apple CarPlay (Driving Task entitlement). |
| **Driving Alerts (CarPlay)** | Spoken background TTS via `AVAudioSession` (`.playback` + `.voicePrompt` + `.duckOthers`) + **iOS 26+ CarPlay Live Activities** (skip standard local/push notifications). |
