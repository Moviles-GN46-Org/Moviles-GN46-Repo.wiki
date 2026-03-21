# 1. Business Questions

Within the scope of this sprint we implemented the following business questions:

* What is the completion rate of the student registration flow?
* Which areas or neighborhoods are the most frequently searched by students looking for housing?

# 2. Analytics Pipeline

Below you can find a diagram detailing the design of our analytics stack/pipeline:

Our pipeline starts with the client applications (Flutter and Kotlin) emitting custom events using Firebase Analytics. These events are batched and sent to the Firebase console. From there, the raw data is exported daily to Google BigQuery for data warehousing and complex SQL querying. Finally, we connect BigQuery to Looker Studio to create dynamic dashboards that answer our type 2 business questions.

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

During this sprint, we implemented (in each of the two platforms we're developing on) the features below:

1. Uses at least one sensor: Sign up flow, where the user can use the phone's camera to take a profile picture
2. Answers a type 2 question: Dashboard view displaying the average rental prices in the university's surrounding areas
3. Context aware: Map view that uses the device GPS location to query and display nearby available housing
4. Smart feature: Personalized housing recommendations based on the user's saved preferences
5. User authentication: Log in flow and Sign up flow restricting access to university domains
6. Uses external services: Integration with Firebase Authentication for identity management and remote database services