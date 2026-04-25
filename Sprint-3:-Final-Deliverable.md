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

* **Feature:** Strategy
* **Feature:** Strategy
* **Feature:** Strategy

## Flutter

First, we'd like to mention that we implemented a network guard at the service adapter: As an underlying piece that supports all strategies below, every request that leaves the application goes through a single connectivity check before being sent. If there is no network, the request is rejected immediately with the same error shape that a real network failure would produce. This means every feature in the app fails gracefully when there is no connection, and the offline behavior is consistent across the entire application.

* **Main feed:** Implemented the Cache then network Strategy. In this specific case, when the user first opens the application with a connection (he must have connection at least the first time, to login) we fetch the information, based on paging, of the first 10 properties. These correspond to the most recently published 10 properties. We then use flutter_cache_manager + cached_network_image to cache both the 10 listings' information in a JSON, and their image. When the user opens the application again with connection, we show these stored properties while we update the listings feed by fetching from the backend. Once the new listings are received, we update the view, and once again, store the new properties in cache. This is done by replacement, we hold at maximum 10 properties in cache. When the user enters the application with no connectivity, he is shown a warning that he has no connection, and the cached applications are shown.

* **Property searching:** Strategy
* **Property filtering:** Strategy
* **In-app alerts for new property matches:** Strategy
* **Detection of movement and nearby properties for in-app recommendations:** Strategy
* **Property QR code scanning:** Strategy
* **Roommate searching:** When the user clicks the "Roomies" button, the event (including geospatial coordinates) is immediately persisted in a local Hive box. A background synchronization worker monitors connectivity; upon detecting a stable internet connection, it dispatches all queued events in a single JSON Batch to the /analytics/batch endpoint, ensuring zero data loss during offline usage.
* **Auth flow:** Logging in, of course, is a network only functionality. Although there are instances where an user's JWT access token may still have life time left, and the user may lose connectivity. In order to not lock him out of the application in these no connection + already logged in cases, we can decode the lifetime left from the JWT token, and check whether it still works. If it does, we allow him to use the application with no network.
* **Feature:** Strategy

# 4. Local Storage Strategies

Below are the local storage strategies that were chosen to be implemented in each platform.

## Kotlin

* **Feature:** Strategy
* **Feature:** Strategy
* **Feature:** Strategy

## Flutter

* **Analytics Event Outbox:** Used as a high-performance NoSQL database to persist analytics events as custom objects (LocalEvent). This ensures that data survives app restarts or crashes before being synchronized.
* **User Session & Preferences:** Used to store the JWT Authentication Token and user-specific UI settings, allowing for a persistent login state across sessions without redundant API calls.
* **Synchronization Receipts:** The app generates and maintains a .txt log file in the local documents directory to store synchronization timestamps and "receipts" from the server, providing a physical audit trail of data transmissions.

# 5. Caching Strategies

Below are the caching strategies that were chosen to be implemented in each platform.

## Kotlin

* **Feature:** Strategy
* **Feature:** Strategy
* **Feature:** Strategy

## Flutter

* **Auth flow:** Logging in is, of course, a network-only functionality. Although there are instances where an user's JWT access token may still have life time left, and the user may lose connectivity. In order to not lock him out of the application in these no connection + already logged in cases, we can decode the lifetime left from the JWT token, and check whether it still works. If it does, we allow him to use the application with no network. **To make this work properly**, we also cache the user's profile (name, email, role, verification status, etc.) using flutter_cache_manager. This way, when the user opens the app offline with a still-valid token, we can hydrate the session from the cached profile instead of failing because we cannot reach the backend. The cache is written every time the user logs in, registers, verifies their email, or successfully refreshes their profile from the backend, and is cleared on logout.
* **Main feed:**  When the user first opens the application with a connection (he must have connection at least the first time, to login) we fetch the information, based on paging, of the first 10 properties. These correspond to the most recently published 10 properties. We then use flutter_cache_manager + cached_network_image to cache both the 10 listings' information in a JSON, and their images. When the user opens the application again with connection, we show these stored properties while we update the listings feed by fetching from the backend. Once the new listings are received, we update the view, and once again, store the new properties in cache. This is done by replacement, we hold at maximum 10 properties in cache. When the user enters the application with no connectivity, he is shown a warning that he has no connection, and the cached properties are shown. As the user scrolls down the feed, more properties are loaded from the backend in pages of 10 (this is the network-only part of the feature) — those additional pages are not cached, only the first 10 are, since those are the ones we want available on the next offline launch.
* **Feature:** Strategy

# 6. Multi Threading/Concurrency Strategies

Below are the concurrency strategies that were chosen to be implemented in each platform.

## Kotlin

* **Feature:** Strategy
* **Feature:** Strategy
* **Feature:** Strategy

## Flutter

* **Feature:** Strategy
* **Feature:** Strategy
* **Feature:** Strategy

