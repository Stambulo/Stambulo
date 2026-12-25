# Tracker & CareTrack — Engineering Case Study

**Personal product development · Android · Backend · Reliability engineering**

Tracker & CareTrack is a personal location-tracking system developed to explore dependable communication between mobile devices and a backend. The project combines Android background execution, local persistence, geolocation visualization, API design, automated testing and deployment automation.

**Status:** development prototype. The individual components are under active development and controlled testing; complete integration and production-readiness work remain in progress.

## Problem and engineering goals

A location-tracking application must account for conditions that are routine outside a laboratory: intermittent connectivity, delayed responses, process restarts, unavailable location services and restricted Android background execution. An observer also needs to distinguish a recent position from an old or unavailable position.

The project addresses these challenges through three complementary components:

| Component | Responsibility |
| --- | --- |
| **Tracker Android** | Collects device location and state, persists measurements locally and synchronizes pending data. |
| **Tracker Server** | Receives measurements, validates and stores them, and provides device and location-history APIs. |
| **CareTrack Android** | Displays device status and the last known position on a map, with explicit loading, error and stale-data states. |

My focus in this project is engineering the complete software system, including client behavior, data consistency, UI state, tests and automated delivery processes.

## System architecture

```mermaid
flowchart LR
    subgraph A[Tracker Android]
        L[Location acquisition]
        Q[(Local queue)]
        SC[Synchronization]
        L --> Q --> SC
    end
    subgraph B[Tracker Server]
        API[HTTP API]
        DB[(PostgreSQL)]
        API <--> DB
    end
    subgraph C[CareTrack Android]
        R[Observer data layer]
        V[Reactive UI state]
        M[Map and device details]
        R --> V --> M
    end
    SC -->|Measurements and state| API
    API -->|Synchronization results| SC
    R -.->|Target v2 integration| API
    API -.->|Device and location data| R
```

The tracker and server implement the v2 synchronization contract. CareTrack currently uses an earlier API contract; the dotted connections represent the intended integration after migration and verification.

## Selected engineering decisions

### 1. Persist first, synchronize later

A location measurement should not be lost merely because a network request fails. The tracker therefore persists measurements in a local Room queue before attempting delivery.

```mermaid
sequenceDiagram
    participant Q as Local queue
    participant T as Tracker sync
    participant S as Backend
    T->>Q: Read pending measurements
    T->>S: Send batch with stable IDs
    alt Confirmed server result
        S-->>T: Confirmed and rejected records
        T->>Q: Apply validated results
    else Connection or protocol failure
        S-->>T: No valid confirmation
        Note over Q,T: Pending data remains for retry
    end
```

Stable measurement identifiers and server-side duplicate handling make repeated delivery attempts manageable. The client applies validated acknowledgements, while the server distinguishes individual record rejections from transaction failure.

**Trade-off:** local persistence and explicit acknowledgement handling add complexity, storage and cleanup requirements, but make failure handling more predictable than removing records immediately after a network attempt.

### 2. Recovery and Android background execution

The location client uses an Android location foreground service, coroutine-based work, network recovery callbacks and deferred synchronization through JobScheduler. Location collection and retrying pending uploads are separate responsibilities.

**Trade-off:** Android controls background scheduling and device resources. The project therefore treats periodic work as best-effort, rather than claiming exact collection or delivery intervals. Permission changes, process restarts and device-specific restrictions require explicit testing.

### 3. Consistent backend processing

The backend uses Kotlin and Ktor with PostgreSQL. Transactional synchronization, validation, stable identifiers and database constraints help keep data consistent when a request is retried or partially invalid.

History uses cursor-based pagination with deterministic ordering. A retention policy bounds stored history, while schema and connectivity checks provide backend readiness feedback.

**Trade-off:** transactional semantics, index design and retention behavior matter as much as the HTTP API itself. The client and server must agree on what a successful acknowledgement means.

### 4. Reactive observer UI and map state

CareTrack uses Jetpack Compose, StateFlow, a repository abstraction and a native MapLibre map. Its UI separates backend availability, device connection state and coordinate freshness instead of treating them as a single online/offline flag.

Reusable UI components and a design-token module separate presentation concerns from product-specific screens. The map layer manages the lifecycle of the native renderer and retains selected-device context during updates.

**Trade-off:** a last-known location can remain useful when a device disconnects, but the observer must clearly communicate that it may no longer reflect the device's current position.

## CareTrack UI — Compose previews

The original Android Studio Compose preview capture below shows the observer's device-list interface rendered with synthetic fixture data. It demonstrates six UI states:

- Top row: light theme, dark theme and loading.
- Bottom row: empty list, loading error and backend unavailable while displaying previously loaded fixture data.

![CareTrack Compose previews: six synthetic device-list UI states](assets/caretrack-devices-ui-previews.webp)

*Source: Android Studio Compose Preview, captured from the project UI with fictional device entries. The interface currently uses Russian labels. These are UI previews, not a live-server demonstration or end-to-end test result. Tracking-mode labels and intervals shown here belong to the earlier CareTrack API contract and do not establish behavior of the current Tracker v2 client.*

## Illustrative test scenario

The following is a conceptual example, not a screenshot, production record or measured performance result. All device labels and states are fictional.

| Event | Expected behavior |
| --- | --- |
| Test device records a position while disconnected | The measurement is retained locally. |
| Connectivity returns | Pending synchronization is attempted. |
| The server confirms a measurement | The corresponding queued record can be removed. |
| A request fails or returns an invalid response | Unconfirmed data remains eligible for retry. |
| An observer views an older position | The UI distinguishes stale data from a fresh position. |

These behaviors describe component-level design and test scenarios; a fully verified end-to-end v2 demonstration is still planned.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Android | Kotlin, Jetpack Compose, Android SDK, AndroidX ViewModel, Coroutines, Flow and StateFlow |
| Location and local data | Fused Location Provider, Android location foreground service, Room, SQLite |
| Observer visualization | MapLibre Android, GeoJSON, modular Compose UI and design tokens |
| Networking and backend | Ktor Client, Ktor Server, Kotlinx Serialization, PostgreSQL, JDBC, HikariCP |
| Testing and quality | JUnit, coroutine testing, Ktor MockEngine and test host, Compose UI tests, Testcontainers, Android Lint, Detekt |
| Build and delivery | Gradle Kotlin DSL, GitHub Actions, Docker and Docker Compose |

## Testing and delivery

The project includes Android unit and instrumentation tests and server-side unit and PostgreSQL integration tests. Representative scenarios cover location queues, synchronization results, cancellation, network recovery, observer loading and map state, duplicate handling, transaction rollback and stable pagination.

GitHub Actions workflows are configured for Android unit testing, lint/build verification and backend PR testing. Some integration and device-based tests require separate execution; the current backend PR workflow does not run the opt-in PostgreSQL integration suite.

The project also includes a containerized backend deployment workflow. Production availability, end-to-end test completeness and quantitative reliability metrics have not been established.

## Current implementation status

| Area | Status |
| --- | --- |
| Android location acquisition and local queue | Implemented in the tracker component |
| v2 batch synchronization and backend persistence | Implemented in tracker and server components |
| Last-known location map and device-state UI | Implemented in CareTrack with its earlier API contract |
| Automated tests and CI workflows | Implemented; coverage and integration execution remain improvement areas |
| Full CareTrack integration with v2 and location-history UI | In progress / planned |
| Production security, access control and public demo environment | Planned |

## Next engineering milestones

1. Complete and verify observer integration with the v2 backend.
2. Create an isolated demonstration environment using synthetic device data and test locations.
3. Establish access control and safe configuration practices before broader deployment or source release.
4. Expand end-to-end and integration-test execution in CI.
5. Add verified application screenshots and a short demonstration walkthrough.

## Project availability

This public case study documents the engineering approach without publishing private source code, infrastructure configuration, real location records or device identifiers. The source repositories remain private during controlled development. The Compose previews above use synthetic fixtures. Runtime screenshots and demonstration recordings will be added after an isolated, synthetic-data setup is available.

**Author:** Anatolie Stambulo · [GitHub profile](https://github.com/Stambulo)
