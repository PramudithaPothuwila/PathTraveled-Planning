# 03 — Apple CarPlay & Android Auto Integration

Neither Apple CarPlay nor Android Auto permits arbitrary custom UIs—both enforce driver-safe, host-managed templates. Android Auto has a native category that fits PathTraveled cleanly, while Apple CarPlay requires careful category selection and specific workarounds for Google Maps handoff and driving alerts.

---

## 1. Platform Comparison

| Dimension | Android Auto | Apple CarPlay |
| :--- | :--- | :--- |
| **Best-Fit Category** | **Point of Interest (`POI`)** | **Driving Task** (recommended) or **Navigation** (strictest) |
| **Approval / Entitlement** | Standard Play Store review (Android Auto quality guidelines) | Requires manual **Apple Entitlement approval** before building/signing |
| **Map & UI Templates** | `PlaceListMapTemplate` (host-rendered Google map + scrollable pin list) | `CPListTemplate` / `CPPointOfInterestTemplate` (Driving Task); `CPMapTemplate` (Navigation) |
| **Dashboard Map API Cost** | **$0** (host renders the map from coordinates) | **$0** for Apple Maps templates; custom maps require Navigation entitlement |
| **Turn-by-Turn Handoff** | Opens **Google Maps** or Waze directly on the car screen via `geo:` intent | `MKMapItem.openInMaps()` opens Apple Maps; **use `CPTemplateApplicationScene.open` workaround for Google Maps** |
| **PWA / Web Support?** | No (requires native Android `CarAppService`) | No (requires native iOS CarPlay framework) |

---

## 2. Apple CarPlay Category Strategy

Apple allows only **one** CarPlay category per app and does not offer a general scenic-POI category (POI is restricted to Parking, EV Charging, Fueling, and Quick Food Ordering).

- **Chosen Path — Driving Task (`com.apple.developer.carplay-driving-task`):**
  - Fits utilities that assist during a drive (trip logging, 1-tap roadside bookmarking, voice alerts).
  - **Guidelines to respect:** Do not frame the CarPlay experience as "finding locations on a map"; no custom map rendering; respect refresh caps (10s for UI items, 60s for POI templates).
  - Wait until the iOS phone app is live and functional before applying for the entitlement.
- **Rejected Path — Navigation (`com.apple.developer.carplay-maps`):**
  - Unlocks `CPMapTemplate`, but Apple rejects apps that do not provide full turn-by-turn route guidance (`CPNavigationSession`). Since PathTraveled hands navigation off to Google Maps, Navigation entitlement is not viable unless in-app turn-by-turn is added in the future.

---

## 3. Recommended 3-Stage In-Car Rollout

### Stage 1: Zero-Entitlement "Co-Pilot" Mode (Works in 100% of Cars)
- **Background Audio Proximity Alerts:** Run the Mobile Live "Ahead-of-Me" Radar in the background and play brief spoken alerts (*"Scenic pull-off 1.5 km ahead on the left, room for 2 cars"*) over Bluetooth / CarPlay / Android Auto audio while Google Maps stays on screen.
- **Hands-Free Voice Pin Dropping:** Wire **iOS App Intents (Siri)** and **Android App Actions** so saying *"Drop a PathTraveled pin"* saves exact GPS coordinates + timestamp as a draft spot to enrich later when parked.
- *Why first:* Zero automotive store/entitlement delays, works in older Bluetooth-only vehicles, and does not compete with Google Maps for dashboard space.

### Stage 2: Android Auto (`POI` Category)
- Implement a `CarAppService` using `PlaceListMapTemplate` fed by the PostGIS forward-cone radar.
- **UI:** Live list of upcoming unmarked stops ahead alongside the host-rendered map, plus a header **"Drop Pin"** button.
- **Navigation Handoff:** Tapping a stop shows roadside parking/safety notes and a **"Navigate"** button firing `CarContext.startCarApp` with a `geo:lat,lng` intent straight to Google Maps on the dashboard.

### Stage 3: Apple CarPlay (`Driving Task` Category)
- Keep the CarPlay UI minimal and compliant:
  - **Tab 1 — Drive Log:** Start/stop trip recording + large **"Drop Pin Here"** button.
  - **Tab 2 — Ahead of Me:** `CPListTemplate` of upcoming scenic stops (within Apple's refresh limits) with tap-to-hear details or navigation handoff.

---

## 4. CarPlay Google Maps Handoff Workaround

Calling `UIApplication.shared.open(url)` opens Google Maps on the **iPhone screen** instead of the car display (triggering App Store rejection). Instead, call `open(_:options:completionHandler:)` directly on the active **`CPTemplateApplicationScene`**.

### Step 1: Whitelist Scheme in `Info.plist`
```xml
<key>LSApplicationQueriesSchemes</key>
<array>
    <string>comgooglemaps</string>
</array>
```

### Step 2: Retain `CPTemplateApplicationScene` & Handoff with Apple Maps Fallback
Save the `templateApplicationScene` reference in `templateApplicationScene(_:didConnect:)`, then trigger navigation via the CarPlay scene:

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
- **Physical Testing Required:** The Xcode CarPlay Simulator has no Google Maps or App Store, so `canOpenURL` always returns `false`; verify on a physical iPhone + CarPlay head unit.
- **1-Tap Start:** Depending on Google Maps version, the driver may still tap **Start** on the car screen to begin voice guidance.
- **Location Permission Quirk:** If Google Maps is set to "While Using" and hasn't been opened recently on iPhone, it can briefly open blank on CarPlay. Allow users to pick Google Maps or Apple Maps in PathTraveled settings.
- **Web/Phone Mirroring:** Multi-stop trips launched from the PathTraveled web planner or phone app into Google Maps automatically mirror onto CarPlay once connected.
- *(Note: On iOS 18.4+, `geo-navigation:///directions?destination=...` respects the system Default Navigation App in supported regions such as the EU, though `comgooglemaps://` via `carPlayScene.open` remains the most reliable global method.)*

---

## 5. Driving Alerts & Notifications

Standard iOS local/push notifications (`UNUserNotificationCenter`) are suppressed and muted on CarPlay and silenced further by Driving Focus.

| Method | Works Over Google Maps? | Works with Driving Focus? | Decision |
| :--- | :--- | :--- | :--- |
| **Spoken Audio Prompts** (`AVAudioSession` + TTS) | **Yes** (car speakers) | **Yes** | **Primary alert layer.** Ducks music/radio briefly, speaks the alert, restores audio. |
| **CarPlay Live Activities** (`ActivityKit`, iOS 26+) | **Yes** (CarPlay Dashboard) | **Yes** | **Primary visual layer.** Glanceable card showing next spot, distance, and parking note. |
| **Standard Local / Push Notifications** | **No / Unreliable** | **No** | **Skip** on CarPlay. |
| **Critical Alerts** | Yes | Yes | **Not allowed** (restricted to safety/medical emergencies). |

### iOS / CarPlay Implementation Details
- **Background Modes (`Info.plist`):** Enable `location` and `audio` in `UIBackgroundModes`.
- **`AVAudioSession` Configuration:**
  - Category: `.playback`
  - Mode: `.voicePrompt`
  - Options: `[.duckOthers, .interruptSpokenAudioAndMixWithOthers]`
- **Critical Gotcha — Deactivate Immediately:** Activate `AVAudioSession` right before speaking and call `setActive(false, options: .notifyOthersOnDeactivation)` as soon as speech ends; otherwise car music stays ducked and the volume knob stays locked to navigation volume.
- **iOS 26+ CarPlay Live Activities:** Start an `ActivityKit` Live Activity when the user taps **"Start Drive"** and update it locally as the forward-cone radar detects upcoming stops (e.g., *Waterfall Pull-off · 1.2 km · Dirt turnout*).

### Android Auto Parity
- Use `NotificationCompat` with `CarAppExtender` for dashboard heads-up notifications alongside spoken TTS audio using `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`.

---

## 6. Cross-Platform Mobile Stack Note

Even if the phone app is built in **Flutter** or **React Native**, CarPlay and Android Auto screens and audio/scene bridges must be implemented as thin **native Swift and Kotlin modules** (Expo Go will not run CarPlay or Android Auto).
