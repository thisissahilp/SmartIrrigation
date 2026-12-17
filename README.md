# Smart Farm — Wireless Irrigation Controller

**Smart Farm** (`smart_farm`) is a Flutter Android application and Arduino UNO embedded controller system designed for wireless water pump control, scheduled irrigation, hardware-enforced safety, weather-aware decision support, and local usage analytics.

---

## Table of Contents

1. [Screenshots](#screenshots)
2. [Features](#features)
3. [Technology Stack](#technology-stack)
4. [Communication & Hardware Protocol](#communication--hardware-protocol)
5. [System & Software Architecture](#system--software-architecture)
6. [Project Structure](#project-structure)
7. [Permissions & Configuration](#permissions--configuration)
8. [Getting Started](#getting-started)

---

## Screenshots

<table align="center">
  <tr>
    <th align="center" width="260">Pump Control & Watchdog Alert</th>
    <th align="center" width="260">Schedules & Quick Timer</th>
    <th align="center" width="260">Irrigation History</th>
  </tr>
  <tr>
    <td align="center" width="260">
      <img src="docs/screenshots/dashboard_pump_control.jpg" width="220" alt="Pump Control & Watchdog Status" />
    </td>
    <td align="center" width="260">
      <img src="docs/screenshots/schedules_and_timer.jpg" width="220" alt="Scheduled Irrigation & Timer Presets" />
    </td>
    <td align="center" width="260">
      <img src="docs/screenshots/irrigation_history.jpg" width="220" alt="Irrigation History" />
    </td>
  </tr>
  <tr>
    <td align="center" width="260"><sub>Pump status, ON/OFF controls, Emergency Stop, and today's summary</sub></td>
    <td align="center" width="260"><sub>Recurring schedules and quick preset / custom timer controls</sub></td>
    <td align="center" width="260"><sub>Filterable session log (Completed, Interrupted, Scheduled, Manual)</sub></td>
  </tr>
</table>

<table align="center">
  <tr>
    <th align="center" width="260">System Safety & Notifications</th>
    <th align="center" width="260">Multilingual UI (Marathi) & Weather</th>
  </tr>
  <tr>
    <td align="center" width="260">
      <img src="docs/screenshots/android_notifications.jpg" width="220" alt="Android System Notifications" />
    </td>
    <td align="center" width="260">
      <img src="docs/screenshots/marathi_weather_dashboard.jpg" width="220" alt="Marathi UI & Weather Forecast" />
    </td>
  </tr>
  <tr>
    <td align="center" width="260"><sub>Safety interruption, missed, completed, and reconnection alerts</sub></td>
    <td align="center" width="260"><sub>Marathi (<code>mr</code>) localization with live Open-Meteo weather card</sub></td>
  </tr>
</table>

---

## Features

### 1. Wireless Pump Control & Safety
- **Manual Pump Control**: Turn the water pump ON or OFF (`TURN PUMP ON` / `TURN PUMP OFF`) over Bluetooth with live elapsed runtime tracking and animated status feedback.
- **Dedicated Emergency Stop**: One-tap `EMERGENCY STOP` button immediately sends ASCII `'0'` and overrides any pending heartbeat write lock so shutdown commands are never blocked.
- **Single Active Session Lock**: Prevents conflicting manual, timer, and scheduled runs from triggering simultaneously.
- **Connection-Loss Interruption Handling**: Automatically detects unexpected Bluetooth drops while the pump is active, transitions the UI to an **Unknown / Interrupted** safety state, persists an `interrupted` session record, displays an interruption modal (`InterruptionAlertDialog`), and triggers high-priority safety alerts.

### 2. Irrigation Timer
- **Quick Presets**: One-tap duration chips for `5 SEC`, `10 SEC`, `15 SEC`, `30 SEC`, `60 SEC`, `5 MIN`, `10 MIN`, `15 MIN`, and `30 MIN`.
- **Custom Timer**: `HH:MM:SS` picker dialog supporting `0–23` hours, `0–59` minutes, and `0–59` seconds with `> 0s` validation.
- **Live Countdown & Stop**: Prominent `HH:MM:SS` countdown display, pump status indicator, and a `STOP TIMER` button to cancel early and power off the pump.

### 3. Automated Local Irrigation Schedules
- **Schedule Management**: Create, edit, toggle, and delete daily time-of-day schedules (`Morning Irrigation`, `Evening Irrigation`, or custom names and durations) persisted locally via `SharedPreferences`.
- **Background Schedule Checker**: Evaluates active schedules every 5 seconds while the app is running within Bluetooth range.
- **15-Minute Reminders & Missed Logging**: Sends an upcoming reminder 15 minutes before a schedule starts; automatically logs `missed` sessions and notifies the user if Bluetooth is disconnected or another session is already running at start time.

### 4. Local Weather & Smart Recommendation Engine
- **Open-Meteo Weather Integration**: Uses `geolocator` coordinates to query the Open-Meteo Forecast API (no API key required) for current temperature, weather code, daily min/max temperatures, hourly rain probabilities, and precipitation totals, with offline JSON caching.
- **Weather Details View**: Provides a natural-language farmer overview, 4 day-segment summaries (`Morning`, `Afternoon`, `Evening`, `Night`), a 24-hour horizontal forecast strip, and an irrigation outlook advisory.
- **7-Priority Recommendation Engine (`RecommendationService`)**:
  1. **Safety Interruption Alert** (recent link loss while pump was running)
  2. **Missed Irrigation Today** (quick action to `RUN NOW` or view history)
  3. **Rain Expected / Rain Possible** around an active schedule window (`>= 70%` probability with `> 0.1 mm` rain, or `>= 40%` probability) with `SKIP ONCE` or `IRRIGATE ANYWAY` controls
  4. **Recent Rainfall Detected** (`> 2.0 mm` in the past 12 hours or currently raining)
  5. **Upcoming Schedule Later Today**
  6. **Today's Irrigation Completed**
  7. **Default / No Additional Irrigation Scheduled**

### 5. History, Activity Log & Farm Analytics
- **Activity Log Card**: Real-time in-memory feed (last 30 events, latest 5 shown on the dashboard) with timestamps for connections, commands, skips, and interruptions.
- **Irrigation History (`HistoryScreen`)**: Persistent session log grouped by `TODAY`, `YESTERDAY`, or `DD/MM/YYYY`, filterable by status (`All`, `Completed`, `Interrupted`, `Missed`, `Cancelled`), with detailed session modals (`requestedDuration`, `confirmedRuntime`, `interruptionReason`).
- **Farm Analytics (`AnalyticsScreen`)**: Today vs. past 7 days session counts, status breakdown, cumulative confirmed pump runtime, and a 7-day daily pump runtime bar chart.

### 6. Farmer Mode, Localization & Diagnostics
- **Farmer Mode (Simple UI)**: Streamlined dashboard option in Settings with larger text/buttons and essential farm controls only.
- **Multilingual UI**: Supports **English (`en`)**, **Marathi (`mr`)**, and **Hindi (`hi`)** via Flutter ARB localization (`AppLocalizations`) and runtime translation fallback (`AppTranslations`).
- **Notifications**: 4 dedicated Android notification channels (`smart_farm_safety`, `smart_farm_irrigation`, `smart_farm_reminders`, `smart_farm_system`), customizable category toggles, and dismissible in-app `InAppAlertBanner` with deep-linking.
- **Watchdog & Diagnostics (`DiagnosticsScreen`)**: Displays live MAC, connection state, GATT readiness (`FFE0`/`FFE1`), watchdog status, last command, and heartbeat age, plus `TEST CONNECTION` and an automated `TEST PUMP FOR 5 SECONDS` hardware verification routine.

---

## Technology Stack

| Layer | Technology / Package | Purpose |
| :--- | :--- | :--- |
| **Mobile UI Framework** | Flutter (Dart SDK `^3.11.5`, Material 3) | Cross-widget reactive UI and navigation |
| **Native Android Bridge** | Kotlin (`MainActivity.kt`) + `MethodChannel` | Native `BluetoothGatt` UART connection, bonded device metadata, and diagnostics |
| **Bluetooth Plugin & Permissions** | `flutter_classic_bluetooth: ^0.1.8`, `permission_handler: ^11.3.0` | Adapter state stream, paired device querying, optional scan, runtime permission prompts |
| **Embedded Controller** | Arduino UNO + `SoftwareSerial` (C++) | Serial command parsing, active-LOW relay switching, 2-second hardware watchdog |
| **Weather & Geolocation** | `geolocator: ^13.0.2`, `http: ^1.3.0`, Open-Meteo REST API | Device GPS/network coordinates and local forecast retrieval |
| **Local Persistence** | `shared_preferences: ^2.5.5` | Storing schedules, session history, cached weather, language, Farmer Mode, and alert prefs |
| **Notifications** | `flutter_local_notifications: ^22.3.1` | Local Android notification channels and deep-link response handling |
| **Internationalization** | `flutter_localizations`, `intl: ^0.20.2`, `l10n.yaml` | English, Marathi, and Hindi localization (`app_en.arb`, `app_mr.arb`, `app_hi.arb`) |
| **Android Build Tooling** | Gradle Kotlin DSL, Java 17, `desugar_jdk_libs:2.1.4` | Core library desugaring required by modern Android notification plugins |

---

## Communication & Hardware Protocol

### Physical Hardware Chain

```text
Flutter Android App
   │  (Native Android BluetoothGatt / BLE UART)
   ▼
Bluetooth Module (HC-05 / BLE UART: Service 0xFFE0, Char 0xFFE1)
   │  (UART Serial @ 9600 baud: D10 RX / D11 TX)
   ▼
Arduino UNO (smart_farm_sketch.ino + 2s Safety Watchdog)
   │  (Digital Pin D7, Active-LOW)
   ▼
Relay Module
   │
   ▼
5V DC Water Pump
```

### Bluetooth Transport Layer
- **Device Discovery & Selection**: `BluetoothService` queries paired/bonded devices via both `flutter_classic_bluetooth` (`getPairedDevices()`) and the native Android `MethodChannel` (`com.smartfarm.smart_farm/native_bluetooth` → `getNativeBondedDevices`), merging results by MAC address and highlighting HC-05 / HC-06 controller modules (`4D:50:04:EE:89:AA` fallback/default or name match).
- **GATT UART Transport**: `MainActivity.kt` establishes a persistent `BluetoothGatt` connection (`BluetoothDevice.TRANSPORT_LE`) and interacts with standard serial-over-BLE UART UUIDs:
  - **Service UUID**: `0000FFE0-0000-1000-8000-00805F9B34FB`
  - **Characteristic UUID**: `0000FFE1-0000-1000-8000-00805F9B34FB` (`WRITE_TYPE_DEFAULT` + notification registration)
  - **CCCD Descriptor UUID**: `00002902-0000-1000-8000-00805F9B34FB`
- **Disconnection Callback**: Native `BluetoothGattCallback.onConnectionStateChange` triggers `onNativeDisconnected` over the `MethodChannel` when the wireless link drops.

### Application-to-Arduino Command Protocol

All commands are transmitted as single UTF-8 ASCII bytes over characteristic `FFE1` and read by Arduino `SoftwareSerial(10, 11)` at `9600` baud:

| Command | Hex | Direction | Meaning & Behavior |
| :---: | :---: | :--- | :--- |
| `"1"` | `0x31` | App → Arduino | **Turn Pump ON**: Sets `pumpOn = true`, resets `lastHeartbeat = millis()`, activates relay (`LOW` on `D7`), replies `"PUMP ON"`, and starts the app's **500 ms** heartbeat timer. |
| `"0"` | `0x30` | App → Arduino | **Turn Pump OFF**: Stops the app's heartbeat timer, force-clears any stale write lock, sets `pumpOn = false`, deactivates relay (`HIGH` on `D7`), and replies `"PUMP OFF"`. |
| `"H"` / `"h"` | `0x48` | App → Arduino | **Heartbeat Pulse**: Sent automatically every **500 ms** while `isPumpOn == true` (skipped if a user command write is in progress). Resets `lastHeartbeat` on the Arduino. |

### Arduino Hardware Safety Watchdog
To prevent over-watering or dry-running if the phone goes out of Bluetooth range, crashes, or loses power while the pump is running:
- While `pumpOn == true`, the Arduino continuously checks `(millis() - lastHeartbeat > 2000)`.
- If **2000 ms (2 seconds)** pass without receiving an `"H"` heartbeat (roughly 4 missed 500 ms beats), the Arduino autonomously sets `pumpOn = false`, shuts off `RELAY_PIN` (`D7`), logs a safety timeout on hardware `Serial`, and emits `"WATCHDOG_SAFETY_TIMEOUT"`.

### Arduino Pinout (`smart_farm_sketch.ino`)

| Arduino UNO Pin | Connected Component | Notes |
| :--- | :--- | :--- |
| `D10` (SoftwareSerial RX) | Bluetooth Module `TX` | `9600` baud |
| `D11` (SoftwareSerial TX) | Bluetooth Module `RX` | `9600` baud (use voltage divider if module RX is 3.3V logic) |
| `D7` (`RELAY_PIN`) | Relay Signal `IN` | Configured as `RELAY_ACTIVE_LOW = true` (`LOW` = ON, `HIGH` = OFF) |
| `5V` / `GND` | Module & Relay Power | Common ground shared across Arduino, Bluetooth module, and relay |

---

## System & Software Architecture

The Flutter application follows a **layered, reactive singleton-service architecture** built on `ChangeNotifier` and `ListenableBuilder` without third-party state management frameworks.

```mermaid
flowchart TB
    subgraph UI["Presentation Layer (lib/screens & lib/widgets)"]
        Home["HomeScreen (Dashboard / Farmer Mode, Schedules, History)"]
        SubScreens["BluetoothDevicesScreen | WeatherDetailsScreen | AnalyticsScreen | DiagnosticsScreen | SettingsScreen"]
        Widgets["Status Cards, Pump Controls, Emergency Stop, Timer, Schedules, Weather, Recommendations, Activity Log"]
    end

    subgraph Services["Service & Business Logic Layer (lib/services & lib/bluetooth)"]
        BT["BluetoothService\n(Connection, Heartbeat 500ms, Command Write, Activity Log)"]
        Irr["IrrigationService\n(Manual/Timer/Schedule State Machine, 5s Scheduler, Interruption Handler)"]
        Rec["RecommendationService\n(7-Priority Decision Engine)"]
        Weather["WeatherService\n(Geolocator + Open-Meteo API + Cache)"]
        Notif["NotificationService\n(4 Android Channels + InAppAlertBanner + Deep Links)"]
        Set["SettingsService\n(Language, Farmer Mode)"]
        Store["StorageService\n(SharedPreferences JSON Persistence)"]
    end

    subgraph Platform["Native & External Layer"]
        Native["MainActivity.kt\n(MethodChannel: com.smartfarm.smart_farm/native_bluetooth)"]
        OpenMeteo["Open-Meteo Forecast API"]
        Arduino["Arduino UNO + Relay + Pump"]
    end

    UI -->|ListenableBuilder| Services
    Irr --> BT
    Irr --> Store
    Irr --> Notif
    Rec --> Irr
    Rec --> BT
    Rec --> Weather
    Rec --> Notif
    Weather --> OpenMeteo
    BT <-->|MethodChannel| Native
    Native <-->|BLE GATT FFE0/FFE1| Arduino
```

### Architectural Highlights
- **Reactive State Propagation**: `BluetoothService`, `IrrigationService`, `WeatherService`, `NotificationService`, and `SettingsService` are `ChangeNotifier` singletons. Widgets subscribe cleanly using `ListenableBuilder` and `Listenable.merge(...)`.
- **MethodChannel Isolation**: Platform-specific Android `BluetoothGatt` callbacks, Android 13+ vs. legacy descriptor/characteristic writes, and bonded device queries reside in `MainActivity.kt`, isolated behind `BluetoothService`.
- **Single Source of Irrigation Truth**: `IrrigationService` coordinates `ActiveIrrigationState` (`idle`, `manual`, `timer`, `scheduled`, `interruptedUnknown`), ensuring manual buttons, countdown timers, and daily schedules cannot overlap, and persisting every finished/missed/cancelled/interrupted run to `StorageService`.
- **Safety-First Write Priority**: In both `BluetoothService.sendCommand('0')` and `MainActivity.writeNativeDevice()`, `'0'` (OFF / Emergency Stop) forcefully clears any pending heartbeat write state so stopping the pump always takes precedence.

---

## Project Structure

```text
smart_farm/
├── android/
│   └── app/
│       ├── build.gradle.kts                         # Android build config (Java 17, core library desugaring)
│       └── src/main/
│           ├── AndroidManifest.xml                  # Bluetooth, Location, and Internet permissions
│           └── kotlin/com/smartfarm/smart_farm/
│               └── MainActivity.kt                  # Native BLE GATT & bonded device MethodChannel handler
├── arduino/
│   └── smart_farm_sketch/
│       └── smart_farm_sketch.ino                    # Arduino UNO firmware with 2s safety watchdog
├── docs/
│   └── screenshots/                                 # Application screenshots referenced in README
├── lib/
│   ├── main.dart                                    # App entry point, service init, l10n & Material 3 theme
│   ├── bluetooth/
│   │   └── bluetooth_service.dart                   # Bluetooth adapter, paired query, BLE write & 500ms heartbeat
│   ├── l10n/
│   │   ├── app_en.arb                               # English localization strings
│   │   ├── app_hi.arb                               # Hindi localization strings
│   │   ├── app_mr.arb                               # Marathi localization strings
│   │   ├── app_localizations*.dart                  # Generated Flutter localization classes
│   │   └── app_translations.dart                    # Runtime translation helper & fallback map
│   ├── models/
│   │   ├── activity_log_entry.dart                  # Timestamped dashboard activity event
│   │   ├── in_app_alert.dart                        # In-app severity alert banner model
│   │   ├── irrigation_schedule.dart                 # Recurring daily schedule JSON model
│   │   ├── irrigation_session.dart                  # Completed/interrupted/missed/cancelled session model
│   │   └── weather_data.dart                        # Current, day-segment & 24h forecast model
│   ├── screens/
│   │   ├── analytics_screen.dart                    # Today/weekly metrics & 7-day runtime bar chart
│   │   ├── bluetooth_devices_screen.dart            # Bonded device list & connect/disconnect UI
│   │   ├── diagnostics_screen.dart                  # Live BLE/watchdog metrics & 5s pump test
│   │   ├── history_screen.dart                    # Grouped, filterable irrigation history
│   │   ├── home_screen.dart                         # Bottom-nav host (Dashboard / Farmer Mode, Schedules, History)
│   │   ├── schedules_screen.dart                    # Daily schedule manager & range limitations info
│   │   ├── settings_screen.dart                     # Farmer Mode, language, notification settings
│   │   └── weather_details_screen.dart              # Full 24h forecast, day segments & irrigation outlook
│   ├── services/
│   │   ├── irrigation_service.dart                  # Central pump state machine, timer & scheduler
│   │   ├── notification_service.dart                # 4 Android channels, in-app banners & deep-linking
│   │   ├── recommendation_service.dart              # 7-priority weather/safety recommendation evaluator
│   │   ├── settings_service.dart                    # Persisted locale & Farmer Mode preferences
│   │   ├── storage_service.dart                     # SharedPreferences JSON persistence for schedules & history
│   │   └── weather_service.dart                     # Location permissions, GPS lookup & Open-Meteo client
│   └── widgets/                                     # Reusable Material 3 dashboard cards, buttons & dialogs
├── test/
│   └── widget_test.dart                             # Smoke test verifying SmartFarmApp renders
├── l10n.yaml                                        # Flutter gen-l10n configuration
└── pubspec.yaml                                     # Dependencies and Flutter configuration
```

---

## Permissions & Configuration

Declared in `android/app/src/main/AndroidManifest.xml`:
- `android.permission.BLUETOOTH` (`maxSdkVersion="30"`)
- `android.permission.BLUETOOTH_ADMIN` (`maxSdkVersion="30"`)
- `android.permission.BLUETOOTH_SCAN`
- `android.permission.BLUETOOTH_CONNECT`
- `android.permission.ACCESS_FINE_LOCATION`
- `android.permission.ACCESS_COARSE_LOCATION`
- `android.permission.INTERNET`

Runtime notification permissions (`Permission.notification`) are requested on demand from **Settings → Notifications** via `permission_handler`.

---

## Getting Started

### 1. Hardware Setup
1. Open `arduino/smart_farm_sketch/smart_farm_sketch.ino` in the Arduino IDE.
2. Connect the Bluetooth module (`TX` → Arduino `D10`, `RX` → Arduino `D11`) and the relay signal (`IN` → Arduino `D7`).
3. Verify `RELAY_ACTIVE_LOW` (`true` by default) matches your relay board, then upload the sketch to your **Arduino UNO**.
4. Pair the Bluetooth module in **Android Settings → Bluetooth** on your physical Android phone.

### 2. Run the Flutter App (Physical Android Device Recommended)

```powershell
# 1. Install Dart/Flutter dependencies
flutter pub get

# 2. Generate localization files (if modifying .arb files)
flutter gen-l10n

# 3. Verify static analysis
flutter analyze

# 4. Run on a connected physical Android phone
flutter run

# 5. Build a debug APK
flutter build apk --debug
```
