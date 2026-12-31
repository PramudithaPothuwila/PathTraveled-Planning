# Apple CarPlay & Android Auto Integration

Neither platform allows arbitrary custom UIs on the car display—both enforce driver-safe, host-managed templates. Android Auto provides a clean fit via its **POI** category, while Apple CarPlay requires strict adherence to its **Driving Task** entitlement.

---

## 1. Platform Comparison

| Dimension | Android Auto | Apple CarPlay |
| :--- | :--- | :--- |
| **Best-Fit Category** | **Point of Interest (POI)** | **Driving Task** (`com.apple.developer.carplay-driving-task`) |
| **Approval / Entitlement** | Standard Play Store review (Android Auto guidelines) | Requires manual **Apple Entitlement approval** before signing/building |
| **Map & UI Templates** | `PlaceListMapTemplate` (host-rendered Google map + list) | `CPListTemplate` / `CPPointOfInterestTemplate` (no custom maps) |
| **Dashboard Map API Cost** | **$0** (host renders map from coordinates) | **$0** |
| **Turn-by-Turn Handoff** | `CarContext.startCarApp` with `geo:lat,lng` → Google Maps/Waze | `carPlayScene.open(comgooglemaps://...)` workaround (fallback: Apple Maps) |
| **Works with PWA / Web?** | No (requires native Android `CarAppService`) | No (requires native iOS CarPlay framework) |

### Why Driving Task Over Navigation on CarPlay
Apple's **Navigation** entitlement (`com.apple.developer.carplay-maps`) unlocks `CPMapTemplate`, but Apple rejects requests unless the app provides actual in-app turn-by-turn guidance (`CPNavigationSession`). Because PathTraveled hands navigation off to Google Maps, **Driving Task** is the compliant path—framed around trip logging, 1-tap roadside pin dropping, and upcoming saved spot alerts (respecting Apple's 10s UI / 60s POI refresh limits).

---

## 2. Phased In-Car Rollout

### Stage 1: Zero-Entitlement "Co-Pilot" Mode (Works in 100% of Cars)
* **Background Spoken Proximity Alerts:** Run the PostGIS Live "Ahead-of-Me" Radar in the background and announce upcoming spots over Bluetooth/CarPlay/Android Auto audio while Google Maps stays on screen.
* **Hands-Free Pin Dropping via Voice:** Wire up **iOS App Intents (Siri)** and **Android App Actions** (*"Drop a PathTraveled pin"*) to save exact GPS coordinates and timestamp as a draft spot. Photos and details are added once safely parked.

### Stage 2: Android Auto (POI Category)
* Build a native `CarAppService` using `PlaceListMapTemplate` fed by the PostGIS forward-cone query.
* Include a single header action button (**"Drop Pin"**) to bookmark the current roadside spot.
* Tapping any stop displays safety/parking notes and a **"Navigate"** button firing `CarContext.startCarApp` with a `geo:` intent straight to Google Maps on the dashboard.

### Stage 3: Apple CarPlay (Driving Task Category)
* Apply for the Driving Task entitlement only after the iOS app is live and functional.
* Minimal, compliant 2-tab layout:
  * **Tab 1 — Drive Log:** Start/stop trip recording + large **"Drop Pin Here"** button.
  * **Tab 2 — Ahead of Me:** `CPListTemplate` of upcoming scenic stops with tap-to-hear details or navigation handoff.

> **Cross-Platform Note:** Even if the mobile app uses Flutter or React Native, the CarPlay and Android Auto surfaces must be implemented as thin native **Swift** and **Kotlin** modules (Expo Go does not support CarPlay/Android Auto).

---

## 3. CarPlay → Google Maps Handoff Workaround

`MKMapItem.openInMaps()` is locked to Apple Maps, and calling `UIApplication.shared.open()` opens Google Maps on the *iPhone* (which triggers App Store rejection). Instead, open the `comgooglemaps://` scheme directly on the **CarPlay scene** (`CPTemplateApplicationScene`).

### Step 1: Whitelist Scheme in `Info.plist`
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>comgooglemaps</string>
</array>
```

### Step 2: Open via `CPTemplateApplicationScene` (with Apple Maps Fallback)
Retain the `templateApplicationScene` reference in `templateApplicationScene(_:didConnect:)` and call `open(_:options:completionHandler:)` on it:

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

### Real-World Gotchas
* **Hardware Testing Required:** Xcode's CarPlay Simulator lacks Google Maps, so `canOpenURL` always returns `false`; test on a physical iPhone connected to a CarPlay head unit.
* **1-Tap Start Confirmation:** Google Maps on CarPlay loads the route, though the driver may still need to tap **Start** to begin voice guidance.
* **Location Permission Quirk:** If Google Maps is set to "While Using" and hasn't been opened recently on the phone, it can occasionally load blank until interacted with; offer a user setting to choose Google Maps vs. Apple Maps.
* **Web/Phone Mirroring:** Multi-stop trips started from the web planner or iPhone via standard Google Maps URLs automatically mirror onto CarPlay once connected.

---

## 4. Driving Notifications in CarPlay & Android Auto

Standard iOS notifications (`UNUserNotificationCenter`) are suppressed in CarPlay and silenced by Driving Focus, and Critical Alerts are rejected unless handling genuine medical/safety emergencies.

| Method | Works Over Google Maps? | Works in Driving Focus? | Role in PathTraveled |
| :--- | :--- | :--- | :--- |
| **Spoken Audio Prompts** (`AVAudioSession` + TTS) | **Yes** | **Yes** | **Primary alert layer.** Ducks music/radio briefly, announces upcoming spot, restores audio. |
| **CarPlay Live Activities** (`ActivityKit`, iOS 26+) | **Yes** (CarPlay Dashboard) | **Yes** | **Visual glance layer.** Displays next unmarked spot, distance, and parking note without banners. |
| **Standard Local/Push Notifications** | No / Unreliable | No | **Skip on iOS/CarPlay.** |

### iOS / CarPlay Implementation Requirements
1. **Background Modes (`Info.plist`):** Enable both `location` and `audio` in `UIBackgroundModes`.
2. **Audio Session Configuration:**
   * Category: `.playback`
   * Mode: `.voicePrompt`
   * Options: `[.duckOthers, .interruptSpokenAudioAndMixWithOthers]`
3. **Immediate Deactivation (Critical):** Activate `AVAudioSession` right before speaking and immediately call `setActive(false, options: .notifyOthersOnDeactivation)` once finished. Leaving it active keeps car music ducked and locks the steering-wheel volume knob to navigation volume.
4. **CarPlay Live Activities (iOS 26+):** Start an `ActivityKit` Live Activity when the user taps **"Start Drive"** and update it locally as the forward-cone radar detects upcoming pins (e.g., *Waterfall Pull-off · 1.2 km · Dirt turnout*).

### Android Auto Parity
Android Auto permits POI apps to post heads-up notifications to the car screen via `NotificationCompat` with `CarAppExtender`, paired with spoken TTS prompts using `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`.
