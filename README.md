# DataMirror

DataMirror is an iOS privacy education app that shows you exactly what sensor data your iPhone exposes and what each permission unlocks for apps and advertisers. Most sensor readings, permission information, history and inference calculations are processed on-device. To demonstrate network exposure, DataMirror calls ipapi.co to obtain your public IP address, approximate region, ISP and time zone; the service necessarily receives the IP address used for the request. Apple’s geocoding service may receive coordinates when you choose inference features that resolve an address or postal code. This release does not include advertising or analytics.

## External services and privacy

- **ipapi.co:** the dashboard requests public IP and approximate network location after the introductory screen, and refreshes the lookup when network connectivity changes. It does not upload contacts, photos or raw device sensor streams to this service.
- **Apple geocoding:** permitted location-based address and postal code inferences can request Apple geocoding. The inference calculations run locally, but geocoding may require a network request.
- **Local storage:** permission score history and widget state are stored locally. Inferences are possibilities, not verified facts.
- **Future analytics and advertising:** disclose the specific data, recipients, purposes, retention and available choices when these are implemented. Do not imply that a service is local when it makes a network request.

## Architecture

Built with [The Composable Architecture (TCA)](https://github.com/pointfreeco/swift-composable-architecture) by Point-Free.

```
DataMirrorApp
  └── AppFeature
        ├── DashboardFeature (live sensor readings + exposure score)
        ├── PermissionsFeature → PermissionDetailFeature (sheet)
        ├── HistoryFeature (score history with Swift Charts)
        ├── AboutFeature
        └── PrimerFeature (first-launch onboarding)

ExternalDisplayView (AirPlay / HDMI second screen)
  └── Read-only view of AppFeature state, re-flowed into columns for the
      display's aspect ratio. Shares the phone's store; sends no actions.

Clients (Dependency Layer):
  ├── SensorClient       — CoreMotion, CoreLocation, Network, UIDevice
  ├── PermissionClient    — CLLocationManager, AVCaptureDevice, CNContactStore, etc.
  ├── UserDefaultsClient  — Wraps UserDefaults.standard
  └── SharedDefaultsClient — Wraps App Group suite (group.com.datamirror)
```

## How to Build

1. **Clone and open** the project in Xcode 26+
2. **SPM dependencies** resolve automatically (ComposableArchitecture 1.x)
3. **App Group setup** (required for widget + history):
   - Select the `DataMirror` target → Signing & Capabilities → + App Groups → `group.com.datamirror`
4. **Widget Extension** (optional):
   - File → New → Target → Widget Extension → name it `DataMirrorWidget`
   - Replace the generated Swift file with `DataMirrorWidget/DataMirrorWidget.swift`
   - Add the same App Group (`group.com.datamirror`) to the widget target
5. **Build & Run** on simulator or device (iOS 17.0+)

## Known Simulator Limitations

- **CoreMotion** — Accelerometer and gyroscope readings show "Unavailable on Simulator"
- **CoreTelephony** — Carrier name shows "Unavailable on Simulator"
- **Motion & Fitness permission** — Returns `.notAvailable` on simulator
- **Location** — Works via simulated location in Xcode
- **Widget** — Renders placeholder data in the widget gallery; real scores require the main app to run

## Planned Future Phases

- Ads metadata layer — surface which SDKs/trackers are embedded in installed apps
- Data broker opt-out integration — link to opt-out flows for major data brokers
- Export report — generate a shareable privacy summary PDF
- watchOS companion — exposure score on your wrist
