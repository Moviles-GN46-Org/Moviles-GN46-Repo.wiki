# 0. Issues and Milestones Disclaimer

All of our issues for the Sprint 3 milestone regarding tasks across both platforms, the backend, and the wiki, were managed [in this same repository](https://github.com/Moviles-GN46-Org/Moviles-GN46-Repo/milestone/5).

# 1. Implemented features

The features in the app so far, including the ones implemented in sprint 2, and the ones defined to be implemented in the current sprint, are:

* Registration/Log in flow
* Main feed of properties with searching, filtering and favorites
* Map view
* Property QR code scanning
* In-app alerts for new property matches
* Detection of movement and nearby properties for in-app recommendations
* Geospatial demand analysis for roommate searching

# 2. Business Questions

The following are the selected business questions for this sprint, including their type and assignee.

| Type | Business Question | Assignee |
|---|---|---|
| Type 2 (Direct UX improvement) | Which is the most popular apartment area size near the university? | Juan David Camargo |
| Type 2 (Direct UX improvement) | What is the maximum distance to the university preferred by users? | Paul Paffen |
| Type 2 (Direct UX improvement) | How many users are looking for roommates in a specific zone? | Bryan Orjuela |
| Type 3 (Features analysis) | How much time does it take to load the 3 most used features? | David Almanza |
| Type 3 (Features analysis) | Which filters are most used when searching for housing? | María Alméciga |

# 3. Eventual Connectivity Strategies

Below are the eventual connectivity strategies that were chosen to be implemented in each platform, including the scenario, and how the app behaves in said scenario. As requested, an eventual connectivity strategy was implemented for each of the existing features.

## Kotlin

* **Map:** Implemented a **Network-first with offline fallback screen and automatic retry** strategy. When no internet connection is detected, the map is fully replaced with an offline screen that informs the user and waits for connectivity restoration. A reactive `NetworkMonitor` based on `ConnectivityManager` exposes connectivity as a `StateFlow`, allowing the ViewModel to automatically retry loading apartments when the connection is restored. Additionally, to avoid unnecessary requests, data is only re-fetched if the user moves more than 120 meters.
* **Home (property listing):** Implemented a **Network-first with visited-page cache fallback** strategy. When connectivity is lost, the UI displays a banner indicating offline mode while keeping already loaded content visible. Pagination is restricted to previously visited pages stored locally. Once connectivity is restored, normal fetching resumes automatically and the UI updates accordingly.
* **House Detail:** Implemented a **Network-first with offline fallback and automatic retry using side-effects** strategy. If the user accesses a property without connectivity, an offline screen is displayed. A `LaunchedEffect` listens for connectivity changes and automatically triggers the data fetch when the connection is restored, without requiring user interaction.


## Flutter

First, we'd like to mention that we implemented a network guard at the service adapter: As an underlying piece that supports all strategies below, every request that leaves the application goes through a single connectivity check before being sent. If there is no network, the request is rejected immediately with the same error shape that a real network failure would produce. This means every feature in the app fails gracefully when there is no connection, and the offline behavior is consistent across the entire application.

* **Main feed:** Implemented the Cache then network Strategy. In this specific case, when the user first opens the application with a connection (he must have connection at least the first time, to login) we fetch the information, based on paging, of the first 10 properties. These correspond to the most recently published 10 properties. We then use `flutter_cache_manager` + `cached_network_image` to cache both the 10 listings' information in a JSON, and their image. When the user opens the application again with connection, we show these stored properties while we update the listings feed by fetching from the backend. Once the new listings are received, we update the view, and once again, store the new properties in cache. This is done by replacement, we hold at maximum 10 properties in cache. When the user enters the application with no connectivity, he is shown a warning that he has no connection, and the cached applications are shown.
* **In-app alerts for new property matches:** `HomeViewModel.startNotificationsPolling()` creates a timer that calls `NotificationRepository.getNotifications()` every 30 seconds, hitting `GET /notifications`. When offline, the error is silently caught and the notification list is not updated, but the stale in-memory list is also not preserved across app restarts. The chosen strategy is to cache the last-fetched notification list to local storage so it survives restarts and is shown immediately on launch regardless of connectivity.
* **Detection of movement and nearby properties for in-app recommendations:** `MainPageViewModel` subscribes to `Geolocator.getPositionStream()` and runs `MovementDetectionStrategy.isMoving()` and `FavoriteProximityStrategy.findClosestFavorite()` entirely in device memory. No network call is made during monitoring. However, if `fetchProperties()` failed due to no connectivity, `_homeViewModel.properties` is empty, so `findClosestFavorite` never matches anything and no suggestion fires. The ideal strategy here would be deferred property sync with local proximity evaluation: properties cached from the last successful fetch are passed directly into `RadiusFavoriteProximityStrategy`, making proximity suggestions fully offline-capable. The movement and proximity computation itself already requires no network, so once the property cache is in place the entire feature operates independently of connectivity.
* **Property QR code scanning:** After a QR code is detected, `HomeScreen._handleDetection` immediately calls `homeVM.fetchPropertyById(id)`, which performs a `GET /properties/:id` with a 15-second timeout. If offline, a connection error is thrown before the timeout, `getPropertyById` returns null, and the scan result dialog presents a blank or "not found" state with no indication that connectivity was the cause. The appropriate strategy is optimistic offline queue with retry: when `fetchPropertyById` returns null due to an exception of type connectionError or sendTimeout, the dialog surfaces a clear offline message and saves the scanned ID to a local pending queue. Once connectivity is restored, the queue is drained automatically and the user is re-notified with the resolved property.
* **Roommate searching:** When the user clicks the "Roomies" button, the event (including geospatial coordinates) is immediately persisted in a local Hive box. A background synchronization worker monitors connectivity; upon detecting a stable internet connection, it dispatches all queued events in a single JSON Batch to the /analytics/batch endpoint, ensuring zero data loss during offline usage.
* **Auth flow:** Logging in, of course, is a network only functionality. Although there are instances where an user's JWT access token may still have life time left, and the user may lose connectivity. In order to not lock him out of the application in these no connection + already logged in cases, we can decode the lifetime left from the JWT token, and check whether it still works. If it does, we allow him to use the application with no network.

# 4. Local Storage Strategies

Below are the local storage strategies that were chosen to be implemented in each platform.

## Kotlin
* **Auth:** Uses **SharedPreferences** to store JWT access and refresh tokens via a custom `SharedPrefsTokenStorage`. Supports both persistent sessions (stored on disk) and volatile sessions (in-memory only). Token state is exposed through a `StateFlow` for reactive updates across the app.
* **Favorites:** Implemented using **SharedPreferences as a JSON store**, where all favorites are serialized and keyed per user. An in-memory `StateFlow` mirrors this data, enabling instant UI updates. This feature works fully offline and automatically reloads when the authenticated user changes.
* **Home (page cache):** Uses **SharedPreferences-based page caching**, storing visited pages as serialized objects. The cache is bounded to 5 pages using a FIFO eviction strategy, ensuring controlled storage usage while allowing offline navigation through previously visited content.

## Flutter

* **Analytics Event Outbox:** Used as a high-performance NoSQL database to persist analytics events as custom objects (LocalEvent). This ensures that data survives app restarts or crashes before being synchronized.
* **User Session & Preferences:** Used to store the JWT Authentication Token and user-specific UI settings, allowing for a persistent login state across sessions without redundant API calls.
* **Synchronization Receipts:** The app generates and maintains a .txt log file in the local documents directory to store synchronization timestamps and "receipts" from the server, providing a physical audit trail of data transmissions.

# 5. Caching Strategies

Below are the caching strategies that were chosen to be implemented in each platform.

## Kotlin

* **Auth:** JWT tokens are cached locally and validated without requiring network calls. This allows restoring user sessions offline as long as the token is still valid. The cache is updated on login and token refresh, and cleared on logout.
* **Favorites:** Full offline cache. Every change to the favorites collection is written synchronously to `SharedPreferences` and reflected in memory. On app restart, favorites are restored before the UI is rendered. There is no expiration; data persists until explicitly removed or the user logs out.
* **Home (property listing):** Uses a bounded visited-page cache. Each successfully fetched page is stored locally, up to a maximum of 5 pages. When the limit is exceeded, the oldest page is evicted (FIFO). When offline, only cached pages are available and the UI reflects this limitation.


## Flutter

* **Auth flow:** Logging in is, of course, a network-only functionality. Although there are instances where an user's JWT access token may still have life time left, and the user may lose connectivity. In order to not lock him out of the application in these no connection + already logged in cases, we can decode the lifetime left from the JWT token, and check whether it still works. If it does, we allow him to use the application with no network. To make this work properly, we also cache the user's profile (name, email, role, verification status, etc.) using `flutter_cache_manager`. This way, when the user opens the app offline with a still-valid token, we can hydrate the session from the cached profile instead of failing because we cannot reach the backend. The cache is written every time the user logs in, registers, verifies their email, or successfully refreshes their profile from the backend, and is cleared on logout.
* **Main feed:**  When the user first opens the application with a connection (he must have connection at least the first time, to login) we fetch the information, based on paging, of the first 10 properties. These correspond to the most recently published 10 properties. We then use `flutter_cache_manager` + `cached_network_image` to cache both the 10 listings' information in a JSON, and their images. When the user opens the application again with connection, we show these stored properties while we update the listings feed by fetching from the backend. Once the new listings are received, we update the view, and once again, store the new properties in cache. This is done by replacement, we hold at maximum 10 properties in cache. When the user enters the application with no connectivity, he is shown a warning that he has no connection, and the cached properties are shown. As the user scrolls down the feed, more properties are loaded from the backend in pages of 10 (this is the network-only part of the feature). Those additional pages are not cached, only the first 10 are, since those are the ones we want available on the next offline launch.

# 6. Multi Threading/Concurrency Strategies

Below are the concurrency strategies that were chosen to be implemented in each platform.

## Kotlin

* **General:** The app uses **Kotlin Coroutines** with `viewModelScope` to ensure lifecycle-aware execution. Background operations are dispatched on `Dispatchers.IO`, preventing UI blocking.
* **Map:** Uses **parallel network calls** with `async` inside `coroutineScope` to fetch nearby properties and analytics simultaneously. Results are awaited together before updating the UI. Analytics tracking runs in a fire-and-forget coroutine, and location tracking is handled via a dedicated cancellable `Job`.
* **Home:** Implements a **coroutine-per-concern pattern**, where property fetching, analytics insights, and favorites loading run concurrently in separate coroutines. Secondary analytics events are dispatched in child coroutines to avoid blocking the main data flow.
* **Favorites:** Uses a **dedicated background CoroutineScope (IO + SupervisorJob)** independent from the ViewModel lifecycle, ensuring operations like toggling favorites are not interrupted by navigation events. Disk writes are performed with `withContext(Dispatchers.IO)`.
* **Auth:** All SharedPreferences operations are executed on `Dispatchers.IO`. Authentication state is exposed via `StateFlow`, allowing reactive updates across the app without polling.
* **NetworkMonitor:** The `ConnectivityManager` callback API is adapted to coroutines using `callbackFlow`. It registers/unregisters automatically and uses `distinctUntilChanged` to avoid redundant updates, ensuring efficient and reactive connectivity handling.

## Flutter

* **Parallel API calls with Future.wait:** `fetchProperties()` and `retryProperties()` in `HomeViewModel` await two independent API calls sequentially. Same in `MapViewModel.initializeMap()` (position + properties). Both can run in parallel using futures.
* **Isolates for proximity scan and distance filtering:** `RadiusFavoriteProximityStrategy.findClosestFavorite()` and `_filterPropertiesByDistance()` in `MapViewModel` iterate potentially large property lists on the main isolate, triggered by GPS events and map initialization respectively. Both are pure functions making them ideal for isolates.

# 7. Ethics Video

[Here](https://youtu.be/JoEMBv349Jg) you can find a video in which, as a team, we discuss some ethical considerations related to our work during this third sprint.
