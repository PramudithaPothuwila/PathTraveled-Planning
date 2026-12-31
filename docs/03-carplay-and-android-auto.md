# Apple CarPlay & Android Auto Strategy

Both Apple CarPlay and Android Auto prohibit arbitrary custom UIs and require driver-safe, host-managed templates. Neither works with a PWA/web app—both require native **Swift** (iOS) and **Kotlin** (Android) modules (even if the main mobile app is built in Flutter or React Native).

---

## 1. Platform Comparison

| Dimension | Android Auto | Apple CarPlay |
| :--- | :--- | :--- |
| **Best-Fit Category** | **Point of Interest (POI)** | **Driving Task** (`com.apple.developer.carplay-driving-task`) |
| **Approval / Entitlement** | Standard Play Store review | Manual **Apple Entitlement approval** required before signing/building |
| **UI Templates** | `PlaceListMapTemplate` (host-rendered Google map + pin list) | `CPListTemplate` / `CPPointOfInterestTemplate` (no custom maps) |
| **Dashboard Map API Cost** | **$0** (host renders map from coordinates) | **$0** (Apple Maps templates) |
| **Turn-by-Turn Handoff** | `geo:` intent directly to Google Maps or Waze on car screen | `comgooglemaps://` via `CPTemplateApplicationScene` (fallback to Apple Maps) |

### Why "Driving Task" Over "Navigation" on CarPlay
* Apple allows only **one** CarPlay category per app and does not offer a general scenic POI category.
* **Navigation (`com.apple.developer.carplay-maps`)** unlocks custom live maps (`CPMapTemplate`) but is rejected unless the app provides actual turn-by-turn route guidance (`CPNavigationSession`).
* **Driving Task** fits PathTraveled's architecture (trip logging, 1-tap roadside pin dropping, upcoming saved stops) without needing to build turn-by-turn navigation. Note: Driving Task enforces strict refresh caps (10s for UI items, 60s for POI templates) and prohibits apps framed primarily as "finding locations on a map."

---

## 2. Phased In-Car Rollout

Most drivers keep Google Maps full-screen on their dashboard for turn-by-turn directions, so PathTraveled should deliver its highest-value co-pilot features before tackling CarPlay entitlements.

### Stage 1: Zero-Entitlement "Co-Pilot" Mode (Works in 100% of Cars)
* **Background Spoken Proximity Alerts:** Run the PostGIS Live "Ahead-of-Me" Radar in the background and play brief TTS announcements (*"Scenic pull-off 1.5 km ahead on the left — safe shoulder for 2 cars"*) over Bluetooth/CarPlay/Android Auto audio while Google Maps stays on screen.
* **Hands-Free Voice Pin Dropping:** Wire up **iOS App Intents (Siri)** and **Android App Actions** (*"Drop a PathTraveled pin"*) to save exact GPS coordinates and timestamp as a draft spot; attach photos once parked.
* **Benefits:** Zero automotive approval delays, works in older Bluetooth-only cars, doesn't compete with Google Maps for dashboard screen space.

### Stage 2: Android Auto (POI Category)
* Build a native `CarAppService` using `PlaceListMapTemplate` fed by the PostGIS forward-cone query.
* Show upcoming unmarked spots alongside the host-rendered map, plus a header **"Drop Pin"** button.
* Tapping a spot displays safety/parking notes and a **"Navigate"** button launching `CarContext.startCarApp` with a `geo:lat,lng` intent directly to Google Maps on the dashboard.

### Stage 3: Apple CarPlay (Driving Task Category)
* Apply for the Driving Task entitlement **only after** the iOS app is live and functional.
* Minimal, compliant 2-tab layout:
  * **Tab 1 — Drive Log:** Start/stop trip recording + large **"Drop Pin Here"** button.
  * **Tab 2 — Ahead of Me:** `CPListTemplate` of upcoming scenic stops (within Apple's refresh rate limits) with tap-to-hear details or navigation handoff.

---

## 3. CarPlay Google Maps Handoff Workaround

Calling `UIApplication.shared.open(url)` opens Google Maps on the **iPhone screen** (causing an App Store rejection for CarPlay). Instead, open the `comgooglemaps://` scheme through the **`CPTemplateApplicationScene`** reference captured in `templateApplicationScene(_:didConnect:)`.

### 1. Whitelist Scheme in `Info.plist`
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>comgooglemaps</string>
</array>
```

### 2. Launch via CarPlay Scene (with Apple Maps Fallback)
```swift
func navigateInCarPlay(
    carPlayScene: CPTemplateApplicationScene,
    latitude: Double,
    longitude: Double,
    pinName: String
) {
    let googleURLString = "comgooglemaps://?daddr=\(latitude),\(longitude)&directionsmode=driving"

    if let googleURL = URL(string: googleURLString),
       UIApplication.shared.canOpenURL(googleURL) {
        // Opens Google Maps directly on the CarPlay dashboard
        carPlayScene.open(googleURL, options: nil) { success in
            print("CarPlay Google Maps handoff: \(success)")
        }
    } else {
        // Fallback to Apple Maps on the CarPlay dashboard
        let placemark = MKPlacemark(coordinate: CLLocationCoordinate2D(latitude: latitude, longitude: longitude))
        let mapItem = MKMapItem(placemark: placemark)
        mapItem.name = pinName
        mapItem.openInMaps(
            launchOptions: [MKLaunchOptionsDirectionsModeKey: MKLaunchOptionsDirectionsModeDriving],
            from: carPlayScene,
            completionHandler: nil
        )
    }
}
```

### Implementation Gotchas
* **Real Hardware Required:** The Xcode CarPlay Simulator has no Google Maps or App Store (`canOpenURL` always returns `false`). Must test on a physical iPhone + CarPlay head unit.
* **1-Tap Start:** Depending on the Google Maps version, the driver may still need to tap **Start** on the car screen to begin voice guidance.
* **Location Permissions:** If Google Maps is set to "While Using" and hasn't been opened recently on iPhone, it can occasionally open to a blank map; allow users to choose their preferred nav app (Google Maps vs. Apple Maps) in PathTraveled settings.
* **Web/Phone Handoff Mirrors Automatically:** Starting a multi-stop route from the web planner or iPhone app via a standard Google Maps URL automatically mirrors onto CarPlay once connected.

---

## 4. Driving Notifications & Alerts in CarPlay

Standard push/local notifications (`UNUserNotificationCenter`) are suppressed or muted in CarPlay and silenced by Driving Focus. Use **Spoken Audio Prompts** as the primary alert channel and **CarPlay Live Activities** as the visual glanceable layer.

| Method | Works Over Google Maps? | Works with Driving Focus? | Role in PathTraveled |
| :--- | :--- | :--- | :--- |
| **Spoken Audio Prompts** (`AVAudioSession` + TTS) | **Yes** | **Yes** | **Primary alert.** Ducks music/FM radio briefly, announces spot, restores audio. |
| **Live Activities** (`ActivityKit`, iOS 26+) | **Yes** (CarPlay Dashboard) | **Yes** | **Visual layer.** Glanceable card showing next spot, distance, and parking note. |
| **Local / Push Notifications** | No / Unreliable | No | **Skip.** Muted/unsupported for Driving Task apps. |
| **Critical Alerts** | Yes | Yes | **Not allowed.** Reserved for genuine safety/medical emergencies. |

### Spoken Proximity Audio Setup (iOS)
* **Background Modes (`Info.plist`):** Enable both `location` and `audio` in `UIBackgroundModes`.
* **`AVAudioSession` Configuration:**
  * Category: `.playback`
  * Mode: `.voicePrompt`
  * Options: `[.duckOthers, .interruptSpokenAudioAndMixWithOthers]`
* **Critical Rule:** Activate the audio session right before speaking and immediately call `setActive(false, options: .notifyOthersOnDeactivation)` when the utterance completes. Leaving it active keeps car music ducked and traps the car's volume knob on "navigation volume."

### CarPlay Live Activities (iOS 26+)
* Start an `ActivityKit` Live Activity when the user taps **"Start Drive"**.
* Update it locally from the background radar loop with the next spot's name, distance, and pull-off note (e.g., *Waterfall Pull-off · 1.2 km · Dirt turnout*).

### Android Auto Parity
* Post heads-up notifications via `NotificationCompat` with `CarAppExtender`, paired with TTS audio prompts using `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`.
