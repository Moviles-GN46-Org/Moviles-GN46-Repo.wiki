# 0. Issues and Milestones Disclaimer

All of our issues for the Sprint 4 milestone regarding tasks across both platforms, the backend, and the wiki, were managed [in this same repository](https://github.com/Moviles-GN46-Org/Moviles-GN46-Repo/milestones).

> [The Flutter code repository](https://github.com/Moviles-GN46-Org/housing-app-flutter)

> [The Kotlin code repository](https://github.com/Moviles-GN46-Org/G46-Kotlin)

# 1. Value Proposition

CasAndes addresses a well-defined and high-friction problem: university students near large campuses (in this case, Universidad de Los Andes) face a housing search process that is fragmented across informal channels, opaque in terms of landlord trustworthiness, and entirely disconnected from the specific constraints of student life (proximity to campus, flexible lease terms, compatible roommates, strict budgets).

The platform's value proposition is based on four main pillars:

1. **Trust infrastructure.** Landlord identity verification and a review system anchored to real prior contact. A student can only review a property they have actually messaged the landlord about, meaning that every rating on the platform reflects a genuine interaction. This directly attacks the core fear that drives students away from informal channels: the risk of scams. The analytics pipeline adds a further trust signal to the team, because crash rates, session health, and feature adoption are instrumented and visible in the dashboard, allowing the team to respond to reliability issues before they erode user confidence.

2. **Student-specific discovery.** The map view overlays average zone prices, supply density, and the user's GPS position simultaneously, none of which are available in general-purpose rental platforms. Combined with filters built around student criteria and in-app proximity alerts that fire when the user is near a saved property, the discovery experience is meaningfully differentiated from generic alternatives.

3. **Operational resilience.** The offline-first design (cache-then-network for the main feed, local JWT validation for auth, and an offline action queue for reviews and favorites) means the app remains usable in the connectivity conditions common to a student's daily routine (lecture halls, transit, areas with poor signal). Actions taken offline are not lost; they are replayed transparently when connectivity returns. This is not a minor quality-of-life improvement: for a student who has fifteen minutes between classes to browse listings, an app that degrades gracefully under poor connectivity is meaningfully more useful than one that simply shows an error screen.

4. **Data flywheel.** The analytics pipeline collects behavioral data (session duration, crash location, feature load times, search filter usage, zone demand, roommate search coordinates) that compounds in value over time. This data directly informs product decisions (which features to invest in, which zones to prioritize for landlord onboarding) and opens a future revenue path: landlords who can see data-backed evidence that their zone has high student demand have a clear incentive to pay for promoted listings or priority visibility. The business question instrumentation was designed with this in mind. Type 2 and type 4 questions in particular produce zone-level demand signals that are commercially valuable.

## Revenue model

The most natural monetization path, consistent with the implemented features, is a freemium model with a landlord-facing paid tier. Free access covers the full student experience. Landlords on the free tier can list properties and receive messages. A paid tier would unlock promoted placement in search results, access to zone-level demand analytics, and priority badge visibility. This model is coherent with the data already being collected (the platform already knows which zones have the most search volume and which landlords have the most verified reviews) and avoids monetizing the student side, which is important for adoption in a trust-sensitive market.

# 2. Implemented Features

The features in the app so far, including the ones implemented in sprints 2 and 3, and the ones defined to be implemented in the current sprint, are listed below.

## Sprint 2
- Registration / Log in flow
- Main feed of properties with searching, filtering and favorites
- Map view
- In-app alerts for new property matches
- Detection of movement and nearby properties for in-app recommendations

## Sprint 3
- Property QR code scanning
- Geospatial demand analysis for roommate searching

## Sprint 4
- **Property reviews:** Students can view all reviews for a property directly from the detail screen, and submit their own review (rating 1-5 and a comment). The average rating is displayed on every property card in the main feed. A student may only submit one review per property.
- **Roomie Discovery & Offline Recovery**: Implemented a roomie recommendation flow with like/pass/undo actions, optimistic UI updates, and automatic recovery of pending actions when connectivity is restored.
- **Offline-Ready Real-Time Chat**: Developed a chat module with local caching, offline support, real-time polling, and automatic synchronization once the device reconnects.

# 3. Business Questions

The following table lists all business questions across all sprints. BQs for Sprint 4 are left blank pending definition for this sprint.

| Sprint | Type | Business Question | Assignee |
|--------|------|-------------------|----------|
| Sprint 2 | Type 1 | How much time does a session take on average? | María Alméciga |
| Sprint 2 | Type 1 | At which specific screen or process does the application experience the highest crash rate? | David Almanza |
| Sprint 2 | Type 2 | What is the average housing price paid by users per zone? | Juan David Camargo |
| Sprint 2 | Type 3 | Which is the least used feature by users? | Bryan Orjuela |
| Sprint 2 | Type 2 | What is the housing supply density within a \* km radius relative to the user's location? | Bryan Orjuela |
| Sprint 2 | Type 4 | Which zones are users searching for housing in the most? | Paul Paffen |
| Sprint 3 | Type 2 | Which is the most popular apartment area size near the university? | Juan David Camargo |
| Sprint 3 | Type 2 | What is the maximum distance to the university preferred by users? | Paul Paffen |
| Sprint 3 | Type 2 | How many users are looking for roommates in a specific zone? | Bryan Orjuela |
| Sprint 3 | Type 3 | How much time does it take to load the 3 most used features? | David Almanza |
| Sprint 3 | Type 3 | Which filters are most used when searching for housing? | María Alméciga |
| Sprint 4 | Type 4 | In which months does the highest concentration of housing search occur? | María Alméciga |
| Sprint 4 | Type 2 | What are the top-rated properties near an user? | David Almanza |
| Sprint 4 | Type 4 | Which user preferences and profile features are most repeated or popular? | Juan David Camargo |
| Sprint 4 | Type 1 | Which devices or OS versions experience the most crashes? | Bryan Orjuela |
| Sprint 4 | Type 2 | What is the average response time of landlords to students inquiries? | Paul Paffen |

# 4. Micro-optimization Strategies

## Kotlin

To evaluate the runtime performance and stability of the application, several profiling scenarios were executed covering the main user flows of the platform. The analysis focused on memory consumption, CPU/GPU usage, thread activity, rendering smoothness, overdraw, and garbage collection behavior using Android Studio profiling tools.

Overall, the application showed stable and efficient performance across most screens. Features such as pagination, caching, background processing, incremental synchronization, and offline support contributed to low resource consumption and responsive UI interactions. The only feature presenting significant performance issues during the initial evaluation was the Map screen, which showed high rendering and processing overhead under continuous interaction.

All the evidence of the scenarios execution is [here](https://uniandes-my.sharepoint.com/:f:/g/personal/jd_camargop1_uniandes_edu_co/IgCj4SZ8sZXDTK4IWFZ1MTuWASA4_FiHxB4yaMcGIQHDPxE?e=wUBuNh)

### Scenario 1 - Login

<img width="784" height="596" alt="click en mostrar contrasena" src="https://github.com/user-attachments/assets/a1c32376-d1e0-4cc1-8d64-e882140c9f0b" />

*Figure 1: Click on "Show password"*

#### Steps
1. Open the app.  
2. Enter email and password credentials.  
3. Toggle password visibility and enable “Remember Me”.  
4. Log in and then log out.  
5. Close the app.  

#### Results
The Login screen behaved very efficiently during profiling. CPU and memory usage remained low and stable while typing credentials and interacting with UI elements. Session persistence and token validation introduced minimal overhead, and no rendering or threading issues were observed. Minor memory retention after logout was detected due to cached session data, but it did not impact performance or stability.

### Scenario 2 - Property Search

<img width="759" height="907" alt="varias veces paginado" src="https://github.com/user-attachments/assets/aea5ff64-def0-4420-bed1-22a5902e4538" />

*Figure 2: Repeated pagination multiple times*

#### Steps
1. Open the home screen with the property list.  
2. Apply different search filters.  
3. Perform multiple searches and navigate between pages.  
4. Close the app.  

#### Results
The property search flow performed smoothly, with only small temporary CPU spikes during result loading and image fetching. Pagination significantly reduced memory pressure by limiting the number of loaded properties simultaneously. Cached pages improved navigation responsiveness and reduced unnecessary network requests. Memory usage increased slightly when browsing many pages consecutively due to image loading, but it remained controlled and expected.

### Scenario 3 - Property Details and Favorites

<img width="726" height="924" alt="detail 2" src="https://github.com/user-attachments/assets/3bb2d8d5-b533-4b24-a338-7c88fdba951e" />

*Figure 3: Different detail screen*

#### Steps
1. Open multiple property details consecutively.  
2. Add and remove favorites repeatedly.  
3. Close the app.  

#### Results
This scenario showed very stable performance. Opening multiple property details did not produce significant memory growth, and favorite actions generated almost no CPU overhead. Image reuse and background persistence mechanisms worked efficiently, maintaining smooth navigation and responsive interactions throughout the test.

### Scenario 4 - Map

<img width="891" height="946" alt="mover el mapa" src="https://github.com/user-attachments/assets/037dad82-12c8-418c-8405-c1dfb70964eb" />

*Figure 4: Moving the map interaction*

#### Steps
1. Open the Map screen.  
2. Move the map continuously and perform multiple zoom actions.  
3. Open property details from map markers.  
4. Close the app.  

#### Results
The Map screen was identified as the primary performance bottleneck of the application. Continuous movement and zoom interactions generated high CPU usage, increased thread activity, and noticeable frame drops. GPU rendering bars frequently exceeded recommended thresholds, producing visible stuttering during navigation. Additional overdraw was caused by floating information cards rendered above the map. Despite these issues, some optimizations were already present, including parallel data requests and distance-based refresh thresholds to reduce unnecessary network calls.

### Scenario 5 - Favorites

<img width="840" height="924" alt="poner y qutar varias veces fav" src="https://github.com/user-attachments/assets/932090e2-bd22-4812-93f5-897321c8e14d" />

*Figure 5: Adding and removing favorites multiple times*

#### Steps
1. Add and remove favorites multiple times.  
2. Navigate between pages and access the Favorites screen repeatedly.  
3. Remove favorites directly from the Favorites screen.  
4. Close the app.  

#### Results
The Favorites feature maintained stable performance during repeated interactions. CPU consumption remained low, and navigation between screens was fluid. Background persistence allowed favorite updates to continue safely without blocking the UI. Minor activity spikes appeared when rapidly toggling favorites, but the impact was small and did not affect usability.

### Scenario 6 - Notifications

<img width="786" height="956" alt="apertura notificacion" src="https://github.com/user-attachments/assets/2b6e22a8-a592-4e99-8d49-dfe6d4c11422" />

*Figure 6: Opening notifications screen*

#### Steps
1. Open the Notifications screen.  
2. Mark notifications as read.  
3. Open notifications linked to property details.  
4. Scroll through the notification list.  
5. Close the app.  

#### Results
The Notifications screen behaved consistently well during profiling. CPU usage stayed low and stable, memory usage remained controlled, and almost no garbage collection events were triggered. Notification processing occurred efficiently, and marking notifications as read introduced negligible performance overhead.

### Scenario 7 - Chat

<img width="878" height="987" alt="abrir un chat" src="https://github.com/user-attachments/assets/a5c41d45-e200-469e-9396-8138d6c5a53b" />

*Figure 7: Opening a chat window*

#### Steps
1. Open the chat list.  
2. Open multiple conversations.  
3. Send several messages.  
4. Close the app.  

#### Results
The Chat feature demonstrated stable and lightweight performance. Memory usage remained controlled while navigating between conversations and sending messages. Incremental polling, which requests only new messages instead of entire conversations, significantly reduced processing overhead and network usage. Offline caching mechanisms also contributed to fast screen loading and smooth user interactions.

### Scenario 8 - Roomie Discovery

<img width="740" height="916" alt="multiples swipes seguidos" src="https://github.com/user-attachments/assets/339cc1f7-a0a0-4ee3-890f-ae04a8354098" />

*Figure 8: Multiple consecutive swipes*

#### Steps
1. Open the Roomie screen.  
2. Perform multiple Like and Pass actions.  
3. Use the Undo action repeatedly while navigating through roomies.  
4. Continue interacting until the queue refreshes or becomes empty.  
5. Close the app.  

#### Results
The Roomie feature showed excellent runtime performance during profiling. GPU and memory usage remained stable throughout the entire scenario, with no abnormal spikes, frame drops, or excessive thread creation detected. Swipe actions, Undo operations, and queue refreshes were handled smoothly and consistently, demonstrating efficient state management and lightweight UI updates.

---
### Micro-optimizations implemented
After identifying the Map screen as the main performance bottleneck during profiling, several targeted micro-optimizations were implemented to reduce rendering overhead, improve UI smoothness, and stabilize resource consumption during map interactions.

### Changes implemented
1. LruCache-Based Bitmap Caching
<img width="1517" height="684" alt="image" src="https://github.com/user-attachments/assets/214acbbd-1cfb-4788-ae18-4ad5ea673baf" />

*Figure 9: MapMarkerFactory.kt changes*

- Implemented `LruCache<String, Bitmap>(maxSize = 40)` inside `MapMarkerFactory.kt`.
- Marker bitmaps are now cached and reused instead of being recreated every time the map updates.
- Eliminated repeated layout inflation, canvas rendering, and shadow generation for identical markers.

2. Incremental Marker Synchronization

<img width="772" height="393" alt="image" src="https://github.com/user-attachments/assets/1ffd8028-f5ed-4c9d-9e33-24dbfbf71d3e" />

<img width="689" height="179" alt="image" src="https://github.com/user-attachments/assets/82b66b35-d1ca-4d43-97b4-6c5facbeea24" />

*Figures 10 & 11: MapRender.kt changes for apartment markers synchronization*


- Replaced the previous full `overlays.clear()` refresh strategy with incremental synchronization using `Map<String, Marker>`.
- Markers are now added only for newly visible apartments and removed only for apartments no longer present in the dataset.
- Reduced unnecessary redraws and minimized GPU invalidations during panning and zooming.

3. Optimized User Location Marker

<img width="781" height="806" alt="image" src="https://github.com/user-attachments/assets/7382a94f-3dd3-494f-adce-d3f1084acdcc" />

*Figure 12: MapRender.kt changes for user location marker recycling*


- The user location marker is now reused instead of recreated.
- Only the marker position and icon state are updated when location changes occur.

### Performance Impact

<img width="279" height="592" alt="mover mapa varias veces" src="https://github.com/user-attachments/assets/8884e834-980d-4196-8ec7-faa33777198e" />

*Figure 13: Moving the map multiple times*

<img width="276" height="595" alt="aumentar y dismnuir zoom varias veces" src="https://github.com/user-attachments/assets/85d4af41-0a99-432d-8002-f343eacfcc34" />

*Figure 14: Increasing and decreasing zoom multiple times*

The optimizations produced a significant improvement in runtime behavior during profiling:

- GPU usage decreased substantially after markers entered the cache.
- GPU consumption became consistently low and stable during continuous map interactions.
- RAM usage remained controlled without abnormal growth or memory spikes.
- Marker rendering became smoother, especially when navigating through large datasets with many visible apartments.
- Panning and zooming responsiveness improved noticeably due to reduced redraw operations and lower marker recreation frequency.

## Flutter

### Nested Scaffold removal and flattened widget tree

To assess the rendering efficiency of the Home screen, targeted optimizations were implemented and evaluated using Flutter's Repaint Rainbow overlay. This tool highlights which widget subtrees are being repainted each frame by cycling through colors; fewer distinct color regions and slower color cycling indicate fewer and more localized repaints. The profiling specifically focused on the widget tree structure (removal of nested Scaffolds).

#### Changes

The HomeScreen previously used a nested Scaffold inside an outer Scaffold. This anti-pattern in Flutter causes the inner Scaffold to manage its own rendering surface and layout pass independently, leading to redundant repaints across unrelated widget subtrees whenever any state change occurred.
The refactor replaced the nested structure with a single Scaffold driven by three boolean state flags evaluated at build time:

- `showLoading`
- `showError`
- `showContent`

The appBar is conditionally rendered (`showContent ? AppBar(...) : null`), and the body switches between loading, error, empty, and listing states. All existing behavior was preserved: notification badge, scanner navigation, search/filter controls, offline banner, filtered listing, infinite scroll spinner, and favorites snackbar.

<img width="90%" height="auto" alt="Home screen changes 1" src="https://github.com/user-attachments/assets/819193d5-74a7-4b33-a9d8-c0c46d3e6399" />
<img width="90%" height="auto" alt="Home screen changes 2" src="https://github.com/user-attachments/assets/268d0add-a599-4c2f-94d3-7751eac32aa9" />

*Figure 15: Main changes in `home_screen.dart`*

#### Results

The app was tested before and after applying the proposed improvements. The steps were:

1. Open the app and navigate to the Home screen.
2. Observe the Repaint Rainbow overlay in a baseline state (no interaction).
3. Apply the nested Scaffold removal and hot-restart.
4. Observe the Repaint Rainbow overlay in the same baseline state.

| Criteria | Before | After |
| -- | -- | -- |
| Repaint Rainbow colors visible | Multiple (yellow, orange, green, red) | Two (yellow and purple/blue) |
| Repaint scope | Broad (cascading across unrelated subtrees) | Narrow (limited to sections with actual state changes) |
| Root cause | Nested Scaffold creating an independent render surface | Eliminated. Single Scaffold with conditional sections |

<img width="30%" height="auto" alt="overdrawing-before" src="https://github.com/user-attachments/assets/fba2a2c9-8ba8-4651-a003-9fb38b54d456" /> <img width="30%" height="auto" alt="overdrawing-after" src="https://github.com/user-attachments/assets/ae911ff6-1645-4665-9535-9cda90ced1f4" />

*Figure 16: Screenshots of the app before and after the nested scaffold removal and flattened widget tree, with Flutter's repaint rainbow overlay*

Before, the overlay showed a wide spectrum of colors across the screen simultaneously, meaning different widget subtrees were repainting at different rates and independently of each other. The inner Scaffold's rendering surface caused the app bar, filter chips, property cards, and the body content to all participate in separate repaint cycles even when only one section changed.

After, the overlay collapsed to just two colors, confirming that repaints are now tightly scoped. The flattened single-Scaffold structure ensures that only the subtrees with actual state mutations get invalidated per frame. Stable widgets (cards that didn't change, the app bar when content is already loaded, filter chips with unchanged values) no longer participate in unnecessary repaint cycles.

This is a meaningful rendering improvement for a screen with a scrollable list and multiple interactive filter controls, as it directly reduces per-frame GPU layer composition work during scroll and filter interactions.

### Micro-optimizations in the search/filter pipeline

The frames graph in Flutter DevTools was used to measure the impact of the search/filter micro-optimizations during active typing in the search bar, which is the highest-frequency interaction on the Home screen and the most sensitive to per-keystroke overhead.

#### Changes

Five targeted optimizations were applied to reduce redundant computation and unnecessary rebuild work in the home screen's search and filter flow:

1. **Cached derived lists in the ViewModel:** Added cache and dirty-flag logic for sorted properties, filtered properties, and neighborhood suggestions. This prevents re-sorting and re-filtering on every getter call and every rebuild cycle. (File: `home_viewmodel.dart`)
2. **No-op notification prevention:** Search and filter setters now early-return if the incoming value is identical to the current value, preventing redundant notifyListeners() calls that would otherwise trigger unnecessary frame work. (File: `home_viewmodel.dart`)
3. **Single filtered list read per frame:** In the build method, filteredProperties is read once and reused for the empty-state check, itemCount, and itemBuilder indexing. This eliminates multiple expensive getter evaluations within a single frame. (File: `home_screen.dart`)
4. **Narrowed rebuild scope for filter chips:** Filter dropdown widgets were switched from broad watch calls to select on their specific field value. Each chip now rebuilds only when its own filter value changes, not on any unrelated HomeViewModel update. (File: `home_screen.dart`)
5. **Cached search suggestions:** The neighborhood extraction and sort in suggestionsBuilder was replaced with a ViewModel method serving a pre-cached suggestions list. This directly targets typing-time jank while the search suggestion overlay is open. (Files: `home_screen.dart`, `home_viewmodel.dart`)

<img width="90%" height="auto" alt="Home VM changes 1" src="https://github.com/user-attachments/assets/baeed8bc-2802-43ed-a091-37737f8b94d6" />
<img width="90%" height="auto" alt="Home VM changes 2" src="https://github.com/user-attachments/assets/aae88ad0-5a72-4835-93de-7cba0a3c2ba5" />
<img width="90%" height="auto" alt="Home VM changes 3" src="https://github.com/user-attachments/assets/426f9bf2-11f0-410f-a3ea-aad06b5e1b5d" />
<img width="90%" height="auto" alt="Home VM changes 4" src="https://github.com/user-attachments/assets/78f193e1-d31d-4dbc-be1c-df51d0a88ac1" />
<img width="90%" height="auto" alt="Home VM changes 5" src="https://github.com/user-attachments/assets/d5d7858a-ceb9-4f8a-a6ab-72ef3e516157" />
<img width="90%" height="auto" alt="Home VM changes 6" src="https://github.com/user-attachments/assets/dbbde892-fea0-43a5-95b4-17916213f1aa" />

*Figure 17: Main changes in `home_viewmodel.dart`*

<img width="90%" height="auto" alt="Home screen changes 1" src="https://github.com/user-attachments/assets/285a8896-14eb-474d-906f-39db0c34cc26" />
<img width="90%" height="auto" alt="Home screen changes 2" src="https://github.com/user-attachments/assets/484e6af1-9446-49eb-a8e1-b9e1e6c632e5" />
<img width="90%" height="auto" alt="Home screen changes 3" src="https://github.com/user-attachments/assets/ccfc0484-5176-44fa-a2af-131607525ae8" />
<img width="90%" height="auto" alt="Home screen changes 4" src="https://github.com/user-attachments/assets/42304abe-ed3e-491f-8f7b-2760eb7214f6" />

*Figure 18: Main changes in `home_screen.dart`*

#### Results

The app was tested before and after applying the proposed improvements. The steps were:

1. Open the app and navigate to the Home screen.
2. Open Flutter DevTools and navigate to the Performance tab with the frames graph visible.
3. Begin typing a search query into the search bar at a steady pace.
4. Observe the frame time bars and jank indicators in the graph during the typing interaction.
5. Apply the changes and repeat steps 2-4 under identical conditions.

| Criteria | Before | After |
| -- | -- | -- |
| Jank frames during typing | Frequent (multiple orange/red bars per second) | Rare, near absent |
| Peak frame time | ~13-14ms (well above 8ms budget) | ~8ms or below |
| Frame time consistency | Highly variable (large spikes between low frames) | Stable and uniform |
| Average FPS | 116 FPS (with jank) | 115 FPS (smooth) |

<img width="70%" height="auto" alt="Graph before" src="https://github.com/user-attachments/assets/dc2c088f-f6e5-4b08-b851-0df8031174f5" />
<img width="70%" height="auto" alt="Graph after" src="https://github.com/user-attachments/assets/8906b5f8-d8a2-4295-95fd-61c47a92a6f4" />

*Figure 19: Frame graph before and after the micro-optimizations in the search/filter pipeline*

Performance was evaluated using the Flutter DevTools frames graph, focusing on the typing interaction in the search bar. The graph records UI thread frame time, Raster thread frame time, and flags slow frames (jank) as orange/red bars exceeding the 8ms budget.

Before, the frames graph showed a pattern of repeated jank spikes throughout the typing session. Multiple frames reached 13ms or above (nearly double the 8ms budget for a 120hz display) appearing as tall orange bars throughout the graph. The jank was directly tied to the cost of re-running the unsorted/unfiltered getter pipeline and re-extracting neighborhood suggestions on every keystroke, which triggered broad `notifyListeners()` propagation and rebuilt widgets that had no dependency on the changing search value.

After, the frames graph shows a consistently flat profile of short blue bars, all comfortably within the frame budget. The elimination of per-keystroke re-sorting and re-filtering, combined with the cached suggestions path and narrowed select rebuild scopes, reduced the per-frame workload during typing to a fraction of its previous cost. The average FPS figure (115 vs 116) is nearly identical, but the variance collapsed. The screen now delivers smooth, jank-free typing rather than a nominally high average masked by frequent stutters.

This improvement is particularly significant on the Home screen because typing is a high-frequency interaction, since every character triggers a state change, and any per-keystroke overhead compounds directly into perceived input latency. The before/after frames graph provides direct evidence that the optimizations eliminated the jank at its source.

# 5. Eventual Connectivity Strategies

Below are the eventual connectivity strategies implemented in each platform, broken down by sprint.

## Kotlin

### Sprint 3
- **Map:** Network-first with offline fallback screen and automatic retry. When no internet connection is detected, the map is replaced with an offline screen. A reactive `NetworkMonitor` based on `ConnectivityManager` exposes connectivity as a `StateFlow`, and data is only re-fetched if the user moves more than 120 meters.
- **Home (property listing):** Network-first with visited-page cache fallback. When connectivity is lost, a banner indicates offline mode while already-loaded content remains visible. Pagination is restricted to previously visited pages stored locally and resumes normally on reconnect.
- **House Detail:** Network-first with offline fallback and automatic retry using side-effects. If the user accesses a property without connectivity, an offline screen is shown. A `LaunchedEffect` listens for connectivity changes and triggers the data fetch automatically when the connection is restored.

### Sprint 4
- **Roomie**: Implemented a network-first approach with automatic recovery mechanisms to handle unstable connectivity. Swipe actions (like/pass) are applied optimistically in the UI and, if the request fails due to connectivity issues, they are stored in a temporary pending queue. Once the device reconnects, queued actions are replayed automatically in FIFO order, ensuring eventual consistency between the client state and backend data. The feature also includes automatic retry for failed roomie recommendations loading and dedicated offline/error states to improve user experience.
- **Chat**: Implemented an offline-aware communication flow with connectivity monitoring and cached fallbacks. When the device loses connection, polling jobs are paused and previously cached chats/messages are displayed so users can still access conversation history. Upon reconnection, the application automatically resumes polling and synchronizes only the missing messages instead of reloading the entire conversation. Offline states are clearly reflected in the UI through banners and disabled message inputs, preventing invalid operations while maintaining a seamless user experience.

## Flutter

As an underlying piece supporting all strategies, every request that leaves the application goes through a single connectivity check before being sent. If there is no network, the request is rejected immediately with the same error shape a real network failure would produce, so offline behavior is consistent across the entire application.

### Sprint 3
- **Main feed:** Cache-then-network. On first launch with connectivity, the first 10 properties are fetched and cached (listing JSON via `flutter_cache_manager`, images via `cached_network_image`). On subsequent launches, cached listings are rendered immediately while the network fetch runs in the background. On offline launch, cached listings are shown with a warning banner. Additional pages loaded by infinite scroll are network-only.
- **In-app alerts for new property matches:** `HomeViewModel.startNotificationsPolling()` polls `GET /notifications` every 30 seconds. When offline, errors are silently caught and the last in-memory notification list remains visible.
- **Movement and nearby property detection:** `MainPageViewModel` evaluates movement and proximity entirely in device memory using a GPS position stream. No network call is made during monitoring. If the property list was never loaded due to connectivity loss, proximity suggestions do not fire.
- **Property QR code scanning:** After a QR code is detected, `homeVM.fetchPropertyById(id)` is called. If offline, the request fails before sending and the scan result dialog presents an error state.
- **Roommate searching:** Location events are immediately persisted in a local Hive box. A background worker monitors connectivity and dispatches all queued events to `/analytics/batch` once a stable connection is available.
- **Auth flow:** JWT access token lifetime is decoded locally from the stored token without a network call. If the token is still valid and the device is offline, the user is allowed into the app. The user's profile is served from a `flutter_cache_manager`-backed user cache so the session can be hydrated without reaching the backend.

### Sprint 4

- **Property reviews - submission:** When a review POST fails due to a connectivity error (identified by `DioExceptionType.connectionError`, `connectionTimeout`, or `SocketException`), the action is serialized as an `OfflineAction` and persisted to a dedicated `flutter_cache_manager` store keyed `offlineActionQueue`. A manifest file tracks all pending action UUIDs. `OfflineQueueService` subscribes to `connectivity_plus` and flushes the queue on every online transition and on app startup. During replay: a 201 dequeues the action; a 409 ("You have already reviewed this property") also dequeues it, treating it as an "already done" signal; a persistent offline error aborts the current flush round; any other HTTP error increments an attempt counter and drops the action after 5 failures. The property detail screen immediately shows a "Review pending sync" pill, preventing duplicate submissions while the action is queued.
- **Favorites - toggling:** Same `OfflineQueueService` queue. When a toggle fails due to connectivity, the optimistic UI state is preserved (not reverted) and the action is enqueued. A double-toggle while offline cancels itself out, and the second enqueue call detects an existing pending toggle for the same property and removes it instead of adding a second entry, correctly modeling the net no-op.

# 6. Local Storage Strategies

## Kotlin

### Sprint 3
- **Auth:** Uses SharedPreferences to store JWT access and refresh tokens via a custom `SharedPrefsTokenStorage`. Supports both persistent sessions (stored on disk) and volatile sessions (in-memory only). Token state is exposed through a `StateFlow` for reactive updates across the app.
- **Favorites:** Implemented using SharedPreferences as a JSON store, where all favorites are serialized and keyed per user. An in-memory `StateFlow` mirrors this data, enabling instant UI updates. Works fully offline and automatically reloads when the authenticated user changes.
- **Home (page cache):** SharedPreferences-based page caching, storing visited pages as serialized objects. Bounded to 5 pages using a FIFO eviction strategy.

### Sprint 4

- **Roomie**: Implemented lightweight in-memory local storage to support undo operations and offline recovery flows. Swipe decisions and pending actions are temporarily stored using local queues, enabling users to restore previous actions and retry failed requests without affecting UI responsiveness. The implementation was intentionally kept memory-based to reduce overhead and simplify concurrency handling during the sprint.
- **Chat**: Implemented persistent local caching using SharedPreferences to store chat lists and message histories. Cached data is automatically loaded when the device is offline, allowing users to continue accessing conversations without network connectivity. Message caches are incrementally merged during polling to preserve conversation history while keeping synchronization efficient.

## Flutter

### Sprint 3
- **Analytics Event Outbox:** Used as a high-performance NoSQL database to persist analytics events as custom objects (`LocalEvent`). This ensures that data survives app restarts or crashes before being synchronized.
- **User Session & Preferences:** Used to store the JWT Authentication Token and user-specific UI settings, allowing for a persistent login state across sessions without redundant API calls.
- **Synchronization Receipts:** The app generates and maintains a `.txt` log file in the local documents directory to store synchronization timestamps and "receipts" from the server, providing a physical audit trail of data transmissions.

### Sprint 4

- **Property Detail Snapshot Cache (Isar + TTL):** Used in Property Detail screen to store full property payloads (photos, amenities, owner info) with per-record expiry for instant reopen and offline viewing.
- **Recent Views + Resume Position (Hive):** Used in Home and Property Detail screens to persist recently viewed property IDs and scroll offsets so users can return exactly where they left off.
- **Search/Filter Preset Store (Hive):** Used in Feed screen to save named filter sets and recent searches for consistent UX across sessions.

# 7. Multi-Threading / Concurrency Strategies

## Kotlin

### Sprint 3
- **General:** Kotlin Coroutines with `viewModelScope` for lifecycle-aware execution. Background operations on `Dispatchers.IO`.
- **Map:** Parallel network calls with `async` inside `coroutineScope` for nearby properties and analytics simultaneously. Analytics tracking fire-and-forget; location tracking via cancellable `Job`.
- **Home:** Coroutine-per-concern pattern (property fetching, analytics, and favorites load concurrently).
- **Favorites:** Dedicated background `CoroutineScope` (IO + `SupervisorJob`) independent from the ViewModel lifecycle. Disk writes with `withContext(Dispatchers.IO)`.
- **Auth:** SharedPreferences operations on `Dispatchers.IO`. Auth state exposed via `StateFlow`.
- **NetworkMonitor:** `ConnectivityManager` callback API adapted to coroutines with `callbackFlow`, `distinctUntilChanged`.

### Sprint 4

- **Roomie**: Implemented coroutine-based concurrency using viewModelScope to keep all network operations off the UI thread. Separate coroutine flows handle roomie loading, swipe submissions, connectivity monitoring, and pending action recovery independently, ensuring a responsive interface. Additional synchronization guards prevent duplicate requests, concurrent swipe submissions, and overlapping retry processes.
- **Chat**: Implemented concurrent polling and messaging workflows using Kotlin coroutines and dedicated background jobs. Chat synchronization, connectivity monitoring, and message sending run independently to avoid blocking the UI or delaying real-time updates. Single-job polling protection and concurrency flags were added to prevent duplicated polling loops and simultaneous message submissions.

## Flutter

### Sprint 3
- **Parallel API calls with `Future.wait`:** `fetchProperties()` and `retryProperties()` in `HomeViewModel` await two independent API calls sequentially. Same in `MapViewModel.initializeMap()` (position + properties). Both can run in parallel using futures.
- **Isolates for proximity scan and distance filtering:** `RadiusFavoriteProximityStrategy.findClosestFavorite()` and `_filterPropertiesByDistance()` in `MapViewModel` iterate potentially large property lists on the main isolate, triggered by GPS events and map initialization respectively. Both are pure functions making them ideal for isolates.

### Sprint 4

- **Background isolate for property distance filtering on Map screen:** Moving the CPU loop to an isolate, ideal to avoid UI jank on larger datasets.
- **Background isolate for proximity matching on Main page monitoring:** Offloading findClosestFavorite, triggered from GPS updates in the Main Page View Model, to keep movement-triggered checks responsive under frequent position events.
- **Isolate-based JSON parsing for list endpoints:** Parsing large property/review/notification payloads off the UI isolate, which is especially useful on low-end Android devices.

# 8. Caching Strategies

## Kotlin

### Sprint 3
- **Auth:** JWT tokens cached locally and validated without network calls. Cache updated on login and token refresh, cleared on logout.
- **Favorites:** Full offline cache. Every change written synchronously to `SharedPreferences` and reflected in memory. No expiration; persists until logout.
- **Home (property listing):** Bounded visited-page cache, up to 5 pages, FIFO eviction.

### Sprint 4

- **Roomie**: Implemented lightweight in-memory caching for the current roomie queue, swipe history, and failed actions. The cache supports optimistic UI updates, undo functionality, and automatic recovery after connectivity loss, while avoiding persistent disk storage to keep the feature simple and performant.
- **Chat**: Implemented persistent caching for chat lists and message histories using SharedPreferences. Cached conversations are updated after every successful network fetch and reused as fallback data during offline scenarios. Incremental message merging was also implemented to efficiently maintain synchronized conversation history without reloading entire chats.

## Flutter

### Sprint 3
- **Auth flow:** The JWT access token's expiry (`exp` claim) is decoded locally from its base64url payload; no signature verification needed, as we only need the timestamp. This lets the app check session validity without a network call. The user's profile (name, email, role, verification status) is cached separately via `flutter_cache_manager` (key `me`, 7-day TTL) so the session can be fully hydrated offline. Cache is written on login, register, email verification, and successful `getMe()`, and cleared on logout.
- **Main feed:** The first page of 10 properties is cached as a JSON blob via `flutter_cache_manager` (key `home_first_page_v1`). Property images are cached by `cached_network_image`, which sits on top of `flutter_cache_manager`. On launch, the cached page is rendered immediately while a background fetch replaces it. On offline launch, the cached page is the only content available. Subsequent pages are network-only and are not cached.

### Sprint 4

- **Offline action queue:** `OfflineQueueService` uses a dedicated `flutter_cache_manager` instance (key `offlineActionQueue`, 30-day TTL, 200-object cap). Each pending action is stored as an individual JSON file keyed by a UUID, and a separate manifest file holds the ordered list of UUIDs. This split avoids read-modify-write races and keeps individual dequeue operations atomic. The cache is written on enqueue, updated on retry-count increment, and the relevant entries are removed on successful replay or after exceeding the maximum attempt threshold. This implements a kind of a cache on network failure strategy for specific solicitudes / actions sent to the backend, that may fail when off network. The specific features where enuntiated before, but I will enuntiate them again:

- **Property reviews - submission:** When a review POST fails due to a connectivity error (identified by `DioExceptionType.connectionError`, `connectionTimeout`, or `SocketException`), the action is serialized as an `OfflineAction` and persisted to a dedicated `flutter_cache_manager` store keyed `offlineActionQueue`. A manifest file tracks all pending action UUIDs. `OfflineQueueService` subscribes to `connectivity_plus` and flushes the queue on every online transition and on app startup. During replay: a 201 dequeues the action; a 409 ("You have already reviewed this property") also dequeues it, treating it as an "already done" signal; a persistent offline error aborts the current flush round; any other HTTP error increments an attempt counter and drops the action after 5 failures. The property detail screen immediately shows a "Review pending sync" pill, preventing duplicate submissions while the action is queued.
- **Favorites - toggling:** Same `OfflineQueueService` queue. When a toggle fails due to connectivity, the optimistic UI state is preserved (not reverted) and the action is enqueued. A double-toggle while offline cancels itself out. The second enqueue call detects an existing pending toggle for the same property and removes it instead of adding a second entry, correctly modeling the net no-op.

# 9. Ethics Video

[Here](https://youtu.be/p3gmFF9-a28) you can find a video in which, as a team, we discuss some ethical considerations related to our work during this fourth sprint.

