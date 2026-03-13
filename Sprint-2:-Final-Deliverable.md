# Business Questions

Within the scope of this sprint we implemented the following business questions:

[List here the specific business or analytics questions your app solves for the users this sprint]

# Analytics Pipeline

Below you can find a diagram detailing the design of our analytics stack/pipeline:

[Insert diagram image here]

# Architectural Design

The following diagram shows the architecture design, architecture, and design patterns and tactics we have decided to use in order to implement the identified functional requirements and quality attributes for our app:

[Insert architecture diagram image here]

For the CasAndes application, we selected the Model-View-ViewModel (MVVM) architectural pattern combined with the Observer design pattern. This decision allows us to decouple the user interface from the business logic and the external backend services, ensuring a scalable and testable codebase.

Views: Built with Flutter widgets, they are exclusively responsible for rendering the UI and capturing user input. Examples include the LoginView and SignUpView.

ViewModels: These act as the bridge between the UI and the data layer. For instance, the AuthViewModel handles specific business rules, such as restricting registration exclusively to @uniandes.edu.co email domains. It also manages the state of the application using the ChangeNotifier class, applying the Observer pattern to notify the Views of any changes (like loading states or error messages) without tightly coupling the components.

Model and External Services: We rely on external services to handle complex infrastructure securely. We integrated Firebase Authentication as our Backend-as-a-Service to manage user identities.

# Implemented Features

During this sprint, we implemented (in each of the two platforms we're developing on) the features below:

1. Uses at least one sensor: Sign up flow, where the user can use the phone's camera to take a profile picture
2. Answers a type 2 question: [Brief description of the analytics implementation]
3. Context aware: [Brief description of the GPS/Location feature your team is building]
4. Smart feature: [Brief description of the ML/AI feature]
5. User authentication: Log in and Sign up flows implemented using Firebase Authentication, including domain-specific validation to ensure only university students can register.
6. Uses external services: Integration with Firebase Authentication for secure user credential management and session handling.