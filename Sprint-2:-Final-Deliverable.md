# Business Questions

Within the scope of this sprint we implemented the following business questions:

* What is the completion rate of the student registration flow?
* Which areas or neighborhoods are the most frequently searched by students looking for housing?

# Analytics Pipeline

Below you can find a diagram detailing the design of our analytics stack/pipeline:

Our pipeline starts with the client applications (Flutter and Kotlin) emitting custom events using Firebase Analytics. These events are batched and sent to the Firebase console. From there, the raw data is exported daily to Google BigQuery for data warehousing and complex SQL querying. Finally, we connect BigQuery to Looker Studio to create dynamic dashboards that answer our type 2 business questions.

# Architectural Design

The following diagram shows the architecture design, architecture, and design patterns and tactics we have decided to use in order to implement the identified functional requirements and quality attributes for our app:

For both the Flutter and Kotlin subteams, we selected the Model-View-ViewModel (MVVM) architectural pattern. This decision was made to ensure a strict separation of concerns, keeping the business rules and remote API calls completely isolated from the user interface code. 

In the Flutter application, we implemented MVVM using the Provider package for state management, allowing the Views to reactively rebuild when the ViewModel notifies changes in the state. In the Kotlin native application, we utilized Android Architecture Components, specifically Jetpack ViewModels and StateFlow, to achieve the exact same reactive and lifecycle-aware behavior.

We chose this pattern because it highly increases our code testability. It allows both subteams to unit test the business rules (such as the uniandes.edu.co email domain validation) without needing a UI emulator. Furthermore, it establishes a common technical language and project structure between both subteams, despite working with different mobile frameworks.

# Implemented Features

During this sprint, we implemented (in each of the two platforms we're developing on) the features below:

1. Uses at least one sensor: Sign up flow, where the user can use the phone's camera to take a profile picture
2. Answers a type 2 question: Dashboard view displaying the average rental prices in the university's surrounding areas
3. Context aware: Map view that uses the device GPS location to query and display nearby available housing
4. Smart feature: Personalized housing recommendations based on the user's saved preferences
5. User authentication: Log in flow and Sign up flow restricting access to university domains
6. Uses external services: Integration with Firebase Authentication for identity management and remote database services