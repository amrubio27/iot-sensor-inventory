# IoT Sensor Inventory · Kotlin Multiplatform case study

An Offline-First app for Android and iOS to register and maintain IoT sensor nodes in the field: nodes, their sensors, photos and GPS position. I built it at the **TIDOP research group (University of Salamanca)**, where I am the mobile developer on the project. I worked with the backend developer on the API contract.

**Full case study (diagrams, project structure, full-size screenshots): https://amrubio27.github.io/iot-sensor-inventory/**

> The source code belongs to the research group, so this repository holds no code. It documents what I built, how it is structured and why. The screenshots use sample data.

<p>
  <img src="assets/demo.gif" width="155" alt="App demo"/>
  <img src="assets/list.png" width="155" alt="Node list filtered by search"/>
  <img src="assets/detail.png" width="155" alt="Node form with sensors"/>
  <img src="assets/detail2.png" width="155" alt="Node photos and geolocation"/>
  <img src="assets/map.png" width="155" alt="Map picker"/>
</p>

**Status:** Android complete; iOS in progress (shared UI and logic; platform layers written).

## What it does

- **Login**, with the session stored in secure storage (Android Keystore / iOS Keychain).
- **Node list** with project chips, filters and a per-node sync status.
- **Node form**: sensors, photo gallery (camera or gallery, compressed on the device) and location.
- **Map picker** (MapLibre) to set or correct a node's GPS position, with current-location lookup and coordinate validation.
- **Works without coverage:** every change is saved locally first and synced when the device is back online.

## Architecture

```mermaid
flowchart LR
  subgraph shared["shared (commonMain)"]
    UI["Compose Multiplatform UI<br/>Screens + ViewModels<br/>(UiState / Event)"]
    DOM["Domain<br/>use cases, models,<br/>repository interfaces"]
    DATA["Data<br/>repositories"]
    DB[("Room<br/>source of truth")]
    API["Ktor client"]
    UI --> DOM --> DATA
    DATA --> DB
    DATA --> API
  end
  SYNC["Background sync<br/>WorkManager / iOS tasks"] --> DOM
  NET["NetworkMonitor<br/>(Android / iOS)"] --> SYNC
  API <--> BE["Backend REST API"]
```

- **Kotlin Multiplatform with a shared Compose Multiplatform UI.** Two modules (`androidApp`, `shared`), with features as packages (`auth`, `node`, `projects`, `settings`). Each feature has `data` / `domain` / `ui` layers (Clean Architecture).
- **Presentation:** ViewModels that expose an immutable `UiState` and receive `Event`s (MVVM with MVI-style state). Navigation 3 uses type-safe `@Serializable` routes.
- **DI:** Koin, with a test that checks the module graph resolves.
- **Platform code** sits behind `expect`/`actual` or interfaces: camera and gallery, photo storage, location, secure storage, network monitor, map launcher and background workers.

### Offline-First sync

- **Local database:** Room (KMP) is the single source of truth, and the UI only reads from it.
- **Sync status:** every node carries one of `SYNCHRONIZED`, `PENDING_SYNC` or `PENDING_DELETE`. Deletions stay hidden in the UI until the backend confirms them.
- **Sync engine:** use cases push pending nodes, reconcile photos and pull fresh data. A periodic job runs every 15 minutes, only when there is network. One-off syncs collapse bursts of edits into a single run.
- **Login and reconnection:** a sync starts as soon as there is both a session and connectivity. The app detects pending changes left by another user before switching accounts.

## Testing

- **345 tests** across 81 test files.
- Shared tests (`commonTest`) cover use cases, ViewModels (Turbine), mappers, errors and navigation, using fakes, object mothers and builders.
- Android host tests cover the Room DAOs, a database migration, repository integration, an Offline-First sync integration test, an architecture test and the DI graph.

## CI/CD (GitHub Actions)

- **On every push and PR:** run the tests and build the debug APK, then publish the test reports and the APK as artifacts.
- **On a version tag:** build a signed release APK and verify its signature, build the iOS IPA through a reusable workflow, and attach both to the GitHub release.
- **Security:** the signing keystore comes from secrets and is deleted after the build, and the actions are pinned by commit SHA.

## Stack

Kotlin 2.4 · Compose Multiplatform 1.12 · Material 3 · Koin · Ktor 3 · kotlinx.serialization · Room 3 (KMP) · DataStore · Coroutines/Flow · Navigation 3 · WorkManager · MapLibre Compose · Coil 3 · Kermit · Turbine · ktor-client-mock · GitHub Actions

**Size:** about 9,500 lines of shared Kotlin, plus about 700 lines each for the Android-specific and iOS-specific code.

## My role

- Built the app end to end: architecture, UI, Offline-First sync, platform integrations, tests and CI.
- Gathered requirements in meetings with the group and agreed the API with the backend developer.
- Used AI coding agents (Claude Code) with project rules, hooks and skills, and reviewed all generated code myself.

---

[Back to my profile](https://github.com/amrubio27)
