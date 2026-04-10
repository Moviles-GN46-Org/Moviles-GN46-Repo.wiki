# 1. Business Questions

Within the scope of this sprint we mainly implemented features that answer the following 5 business questions:

## Type 1: How much time does a session take on average?

- Implemented by: María Alméciga
- This question helps measure overall user engagement with the application. A longer average session duration may indicate that users are actively exploring listings, using filters, and interacting with features such as roommate matching. Conversely, very short sessions may indicate usability issues, lack of relevant listings, or poor user experience.

## Type 1: At which specific screen or process does the application experience the highest crash rate?

- Implemented by: David Almanza
- This telemetry question helps the development team identify and isolate stability issues within the app. For instance, if crashes frequently occur during the image upload process for property verification, the team can prioritize debugging this module to prevent landlord drop-off and ensure a smooth registration flow.

## Type 2: What is the average housing price paid by users per zone?

- Implemented by: Juan David Camargo
- This question helps understand housing affordability patterns across different areas. This information can help users make informed decisions and help the platform provide realistic recommendations based on budget, which is why it is displayed in-app within the map view.

## Type 3: Which is the least used feature by users?

- Implemented by: Bryan Orjuela
- This question helps identify features that may not be providing value or may be difficult to use. This allows product teams to decide whether to improve, redesign, promote, or remove underused features. In a housing platform, ensuring that critical features such as property verification or roommate matching are actually used is essential to delivering the app’s core value proposition.

## Type 2: What is the housing supply density within a * km radius relative to the user's location?

- Implemented by: Bryan Orjuela
- This question allows the system to identify housing "hotspots" in real-time. By analyzing the number of available properties within a * km radius of the user's GPS coordinates, the app provides an insight into market saturation. This helps students understand which areas have more options and helps the business identify zones where more landlords need to be onboarded.

## Type 4: Which zones are users searching for housing in the most?

- Implemented by: Paul Paffen
- This question helps identify high-demand areas. This information can be used to prioritize onboarding landlords in those zones, improve listing recommendations, and optimize supply-demand balance. It also helps the business expand strategically and focus marketing efforts in areas with the highest student demand.

# 2. Analytics Pipeline

Below you can find a diagram detailing the design of our analytics stack/pipeline:

<img width="60%" height="auto" alt="pipeline" src="https://github.com/user-attachments/assets/e925c310-5fe8-4c6d-bd03-f1c19405e3ce" />

Our analytics pipeline is designed to be lightweight and self-contained. Below, you can find an explanation for each of its main components.

> Click each component below to expand or collapse its details.

<details>
  <summary>Data sources</summary>

***

All analytics data originates from the mobile clients. Events capture user interactions such as searches, feature usage, screen navigation, and session boundaries, as well as app lifecycle events like crashes.

</details>

<details>
  <summary>Collection</summary>

***

Data enters the pipeline through two complementary mechanisms. The first is **client-side**: the mobile app sends events explicitly via POST /api/analytics/events/batch, which batches multiple events in a single request to reduce network overhead. The second is **server-side**: the backend uses an Observer pattern so that business logic actions automatically trigger analytics writes without coupling the analytics concern to individual service methods. This separation keeps business logic clean and ensures that server-originated events are captured even if the client never fires an explicit event.

</details>

<details>
  <summary>Ingestion</summary>

***

Both collection paths converge at the Express API layer (analyticsController.js → analyticsService.js), which validates incoming events and delegates persistence. This single entry point simplifies authentication (all requests pass through the existing JWT middleware) and keeps the ingestion logic centralized.

</details>

<details>
  <summary>Processing</summary>

***

The analyticsService.js parses the event payload and uses analyticsRepository.js (wrapping Prisma) to write records to the database. Because the AnalyticsEvent table stores a flexible JSON payload column, no schema migrations are needed to support new event types, which is a deliberate design choice that keeps the pipeline extensible without infrastructure changes.

</details>

<details>
  <summary>Analytical storage</summary>

***

All events land in the AnalyticsEvent table in Supabase PostgreSQL. The flexible payload structure means each event type can carry its own context (e.g., payload.filters.sizeRange for search events, payload.screen for crash events) while sharing the same table. This covers all 12 business questions defined in the VD map, from session duration and crash rates to neighborhood search volume and seasonal patterns.

</details>

<details>
  <summary>Analysis and visualization</summary>

***

The final layer is exposed through GET /api/analytics/dashboard, an admin-only endpoint that runs SQL aggregations directly against the AnalyticsEvent table using Prisma. The SQL query strategy varies per question, some group by payload fields, others join with user interaction tables like Chat or RoommateProfile for cross-table metrics such as chat-user conversion rates.

</details>

# 3. Architectural Design

The following diagram shows the architecture design, architecture, and design patterns and tactics we have decided to use in order to implement the identified functional requirements and quality attributes for our app:

<img width="60%" height="auto" alt="architecture" src="https://github.com/user-attachments/assets/f46aad6e-1c1a-4015-82c6-409a5f217a03" />

## MVVM architecture

MVVM (Model–View–ViewModel) was chosen to enforce a clean separation of concerns where the UI never communicates with the data layer directly, and business logic never leaks into screen code. Each screen's state is owned and prepared by its ViewModel, which means UI, logic, and data access can evolve independently, which is especially valuable when multiple features are being developed in parallel.

> Click each layer below to expand or collapse its details.

<details>
  <summary>View layer</summary>

***

Contains only UI components. It renders what the ViewModel exposes and forwards user interactions back to it. The following patterns are applied here:
- **Decorator** is used for messaging and listing detail components. Rather than subclassing the same base component for every visual variant, Decorator wraps it and adds behavior on top, keeping components composable without duplication.
- **Factory** is used for in-app alerts. Since the app has two alert types (proximity and preference-match), the Factory decides which one to render based on the incoming event, so the View never contains that conditional logic itself.

</details>

<details>
  <summary>ViewModel layer</summary>

***

The core of the architecture. Each ViewModel serves one screen, retrieves data from the service layer, and exposes it as observable state. VO / DTO / TO sits at the entry point of this layer, converting domain objects into UI-ready shapes before any ViewModel consumes them.
- **LoginVM / SigninVM:** Authentication flows
- **HomeVM:** Entry screen, role-aware (student vs landlord)
- **FeedViewVM:** Infinite-scroll listing feed
- **MapViewVM:** Map browsing view with zone pricing overlay
- **ListingDetailVM:** Single listing view and contact actions
- **ListingCreationVM:** Step-by-step listing creation for landlords
- **ChatListVM / ChatDetailVM:** Conversation list and real-time conversation view
- **RoommateVM:** Roommate search and matching
- **SettingsVM:** Profile and account management

</details>

<details>
  <summary>Application service layer</summary>

***

Orchestrates business logic. ViewModels never call repositories directly, they go through this layer.
- **Observer** acts as an internal event bus. The alert service publishes events; ChatDetailVM subscribes for real-time messages; alert ViewModels subscribe to their event types. Publishers and subscribers are fully decoupled.
- **App service (Onboarding)** manages the full sign-up sequence: university email verification, profile creation, and preference capture as a single coordinated flow.
- **App service (Alerts)** coordinates the two alert triggers, reading from the LocationManager singleton for proximity events and monitoring new listings for preference matches, then publishing to the Observer bus.
- **Strategy (Listing filters)** encapsulates filter and sort logic behind a common interface, used by both FeedViewVM and MapViewVM. Filter rules can be changed or extended without touching the ViewModels.
- **Singleton (User location)** wraps the device GPS as a single shared instance consumed by the alert service, MapViewVM, and FeedViewVM. One active subscription avoids redundant GPS usage and battery drain.

</details>

<details>
  <summary>Data layer</summary>

***

One Repository per relevant domain entity, each responsible for calling the appropriate backend endpoints via the WebServiceBroker. No business logic lives here.

- **UserRepository:** profiles and authentication
- **ListingRepository:** listings, availability, pricing, and reviews
- **MessageRepository:** conversation threads and messages

</details>

<details>
  <summary>Infrastructure layer</summary>

***

The **WebServiceBroker** is the single point through which all outbound HTTP calls flow.

</details>

# 4. Implemented Features

During this sprint, we implemented (in each of the two platforms we're developing on) the following required features:

1. **Uses at least one sensor:** Map view that uses the device GPS location to display the user's current position
2. **Answers a type 2 question:** Map view displaying the average rental prices in the currently browsed area
3. **Context aware:** In-app alert of the nearest property
4. **Smart feature:** In-app alert for when a property that matches the user's preferences is created
5. **User authentication:** Log in and Sign up flows through the implemented backend
6. **Uses external services:** Integration with external mailing service for email verification during the sign up process

Moreover, we implemented some other supporting features such as basic listing browsing, alert system, map view, detail listing browsing, user settings and preferences, among others. While these were not specifically required, they were implemented in order to support the previously mentioned mandatory ones and overall the core usage of the application.

We worked in the repositories [within this organization](https://github.com/Moviles-GN46-Org), where you can review our activity contributing to each repository.

# 5. Ethics Video

[Here](https://youtu.be/BLyTxZGhDhQ) you can find a video in which, as a team, we discuss some ethical considerations related to our work during this second sprint.