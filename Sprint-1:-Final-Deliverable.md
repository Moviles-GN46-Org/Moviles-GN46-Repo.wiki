# 1. Problem and Solution Description

### The Problem
Finding suitable housing is one of the most stressful challenges for university students. The primary pain point is the high risk of scams and fraudulent listings that target vulnerable students relocating for their studies. Beyond security concerns, students struggle with fragmented information scattered across informal social media groups, a lack of reliable reviews from previous tenants, the difficulty of finding compatible roommates, and the absence of search filters tailored specifically to student needs (such as proximity to campus, flexible leases, and strict budgets).

### Proposed Solution
The Housing App is a centralized mobile application designed specifically for the university community that connects students with verified housing options and compatible roommates. The platform directly tackles the fear of scams by validating landlords and properties, supported by a robust review system based on real peer experiences. It offers advanced filtering for student-specific needs and includes a roommate matching system based on lifestyle and habits. By leveraging context-aware features and a direct chat with safety alerts, the app provides a transparent, secure, and highly tailored housing search experience.

### Revenue Model
Our business model is a multi-layered B2B2C approach, keeping the core application completely free for students to ensure mass adoption, while monetizing the supply side and third parties:
* Verification Fee (Trust Factor): Landlords pay a one-time fee to have their property officially inspected by our team. In return, they receive a "Verified Housing" badge, allowing them to build trust and rent their properties faster.
* Freemium & Visibility Boost: Landlords can post listings for free but can pay micro-transactions or a subscription to boost their properties to the top of the search results during peak enrollment seasons.
* Targeted Advertisements: Monetization through relevant third-party ecosystem ads (e.g., moving companies, used furniture sales, internet providers).
* B2B Data & Analytics: Selling aggregated, anonymized data reports regarding student housing trends, high-demand campus areas, and average budgets to real estate agencies and university administrations.

### Value Proposition
"The only centralized platform tailored for university students where you can find verified housing and compatible roommates, ensuring a safe, scam-free, and transparent rental experience."

# 2. Problem-Alternative-Solution (PAS)

We identified multiple problems, possible alternatives, and chosen solutions that provide more value to our prospective users.

| #  | Who is it for | Problem (P) | Current Alternative (A) | Solution (S) |
|----|--------------|------------|--------------------------|--------------|
| 1 | University students in Bogotá looking for safe and reliable housing near campus | Students rely on informal platforms like Facebook and WhatsApp groups where scams are common and listings are not verified. | They continue using informal listings, personal referrals, and manual searches across multiple platforms. | Create a verified student-only housing platform with identity confirmation for both students and landlords. |
| 2 | Students who want to evaluate landlord reliability before renting | There is no clear way to verify whether a landlord is trustworthy. | Students ask friends for opinions or trust random online reviews that may not be reliable. | Implement a two-way verified review system between students and landlords. |
| 3 | Students who fear being scammed or losing their deposit | Students feel anxious and insecure during the housing search process due to lack of trust and verification. | They either accept the risk or stay longer in expensive student residences for safety. | Offer a structured, student-focused housing ecosystem with verified profiles, listings, and transparent reviews. |
| 4 | Students unfamiliar with rental contracts and legal processes | Many students lack knowledge about rental agreements and do not fully understand contract terms. | They sign contracts without fully understanding them or rely on advice from parents or friends. | Provide educational resources and simplified contract guidance within the app. |
| 5 | Students searching within a limited budget | Students struggle to identify fair market prices and risk overpaying due to urgency. | They manually compare listings across different platforms and often accept overpriced rent. | Provide average price indicators by neighborhood and property type to improve transparency. |
| 6 | Students trying to compare multiple housing options efficiently | Students cannot easily compare different listings in terms of price, distance, and amenities. | They take screenshots, write notes, and manually track information. | Include built-in comparison tools within the platform. |
| 7 | Students communicating with landlords during the rental process | Communication between landlords and students lacks documentation and formal record-keeping. | They use WhatsApp or phone calls without structured records. | Integrate an in-app messaging system with stored conversations and timestamps. |
| 8 | Landlords seeking responsible and reliable student tenants | Landlords struggle to find trustworthy tenants who will respect the property and fulfill payment obligations. | They accept tenants without verification or request excessive deposits as protection. | Implement tenant verification through university email authentication and reliability ratings. |
| 9 | Students looking for compatible roommates | Students struggle to find roommates they can trust and who share similar lifestyles and expectations. | They live with strangers found through informal Facebook posts or mutual contacts. | Implement a roommate-matching system based on verified profiles and lifestyle preferences. |
| 10 | Students sharing apartments with others | Students cannot evaluate previous roommate behavior (cleanliness, payment reliability, respect for shared spaces). | They rely on first impressions or word-of-mouth recommendations. | Enable a peer review system where roommates can rate each other after living together. |

# 3. Context Canvas
# 4. Personas
# 5. Empathy Maps
# 6. Business Questions

The following...

### Type *: 
1. How does implementing verified landlord profile impact user retention rate, succesful rentals, and overall platform growth?

This question analyzes the app perfomance and also evaluate a feature, so it contain type 1 and 3 questions.

# 7. Value-Data (VD) Map
# 8. Functional Scenarios

The following scenarios are described using the framework of user action, system response, and execution context.

### 1. Filtering Properties

##### User Action
A student applies search filters setting a maximum budget and selecting the pet-friendly option.

##### System Response
The application queries the database and dynamically updates the map and list views to display only the verified properties that match these exact criteria.

##### Execution Context
A student is on the main search screen trying to find affordable housing options that accommodate their dog before the semester starts.

### 2. Landlord Identity Verification

##### User Action
A landlord uploads a picture of their national ID and a recent utility bill through the registration form.

##### System Response
The system securely stores the documents, changes the profile status to pending verification, and alerts the administration team to manually review the submitted files.

##### Execution Context
A new landlord is creating an account and wants to list an apartment, but must pass the security check first to obtain the verified badge.

### 3. Roommate Matching

##### User Action
A student swipes right on another user's profile in the roommate finder section to indicate interest in sharing an apartment.

##### System Response
The system records the action, and if the other user has also swiped right, the system triggers a match notification for both users and automatically opens a new direct chat channel between them.

##### Execution Context
A student already has an apartment in mind but needs to find a compatible peer to split the monthly rent.

### 4. Submitting a Property Review

##### User Action
A former tenant fills out a feedback form, selecting a 4-star rating and writing a short review about their experience living in a specific apartment.

##### System Response
The system validates the tenant's previous lease history, publishes the review on the property's public listing, and recalculates the landlord's overall rating average.

##### Execution Context
A student is moving out at the end of the academic year and wants to help future students by sharing their positive experience with the landlord.

### 5. Reporting a Suspicious Listing

##### User Action
A student taps the report flag icon on a listing and selects asks for money outside the app as the reason.

##### System Response
The system immediately hides the property from public search results, flags the landlord's account, and sends a high-priority ticket to the moderation team for investigation.

##### Execution Context
A student is interacting with a landlord who is pressuring them to transfer a deposit via an unverified third-party link.

### 6. Sending a Direct Message

##### User Action
A student types a message asking about the internet speed and taps the send button in the property detail view.

##### System Response
The system delivers the message to the landlord's inbox, runs a quick background sentiment analysis to ensure no threatening language is used, and sends a push notification to the landlord.

##### Execution Context
A student is highly interested in a listing but needs to confirm a specific detail for their remote classes before requesting a visit.

### 7. Boosting a Listing

##### User Action
A landlord selects the promote listing option and completes the payment process via the integrated payment gateway.

##### System Response
The system processes the transaction, applies a promoted tag to the listing, and alters the search algorithm to pin this property at the top of relevant student searches for seven days.

##### Execution Context
A verified landlord has a vacant room and wants to maximize visibility to secure a tenant quickly during the peak enrollment month.

### 8. Scheduling a Property Visit

##### User Action
A student selects an available date and time from the landlord's integrated calendar to see the apartment in person.

##### System Response
The system temporarily blocks that time slot, generates a calendar invite for both the student and the landlord, and sends a confirmation email with the meeting details.

##### Execution Context
A student has narrowed down their options and wants to inspect the physical condition of the apartment before signing any lease agreement.

### 9. User Login

##### User Action
A user opens the application, selects the login option, and authenticates using their preferred method, such as a third-party provider like Google or Facebook, or a standard email and password.

##### System Response
The system verifies the credentials in the database, generates a secure session token, and automatically redirects the user to the appropriate main dashboard depending on whether their profile is set as a Student or a Landlord.

##### Execution Context
An existing user opens the app to check for new messages or property updates after their previous session expired for security reasons.

### 10. User Registration and Verification

##### User Action
A user selects the sign-up option by linking a third-party account like Google or Facebook. They select the Student role and input their institutional email containing the university domain (@uniandes.edu.co).

##### System Response
The system creates the base profile and sends an email with a security verification code directly to the provided university inbox. Once the user inputs the code from their email, the student account is fully activated. If the user selects the Landlord role instead, the system skips the university email requirement and the verification code entirely, taking them directly to the standard property listing flow.

##### Execution Context
A new student is creating their profile for the first time and needs to prove their active university affiliation to access the trusted housing community, whereas a new landlord enters the platform solely to offer their property without needing academic filters.

# 9. Quality Scenarios

### 1. Offline Apartment Access
Scenario name: Offline Apartment Access

Quality Attributes: Reliability, Usability

App status and context: A student is arriving at a scheduled apartment visit and checking the app for the exact unit number.

Changes in the context: The student enters the basement of the building and completely loses cellular and internet connectivity.

System reaction: The app does not crash. It automatically loads the locally cached version of the scheduled visit, displaying the landlord's name, apartment number, and phone number so the student can complete the visit.

### 2. University Server Outage During Registration
Scenario name: University Server Outage During Registration

Quality Attributes: Fault Tolerance, Availability

App status and context: A new student attempts to register for the first time using their institutional email.

Changes in the context: The university's email servers are temporarily down, making it impossible to receive the verification code.

System reaction: The system allows the user to create the account in a pending state. The student can browse the map and view properties, but the app restricts direct communication with landlords and roommate matching until the server is back online and the email is officially verified.

### 3. Scam attempt during peak rental season
Scenario name: Scam attempt during peak rental season

Quality Attributes: security 

App status and context: Beginning of a new academic semester, high traffic due to many new students searching for housing.

Changes in the context: Malicious user creates multiple fake accounts with fake information, the attacker upload properties near campus at low prices, attempting to coller deposits quickly.

System reaction: The system would detect unusal behavior, automatically temporarily block the suspicious accounts, until a manual review is completed

### 4. Visually disable student searching for housing
Scenario name: Visually disable student searching for housing

Quality Attributes: Accessibility

App status and context: The app is fully functional and available, a visually disable student want to use the app on their phone with a screen reader enable.

Changes in the context: The student is browsing listings, attempting to compare some apartmentes and contact landlords using voice navigation.

System reaction: The sistem detect the screen reader an activate an alternative text descriptions for images, also the sistem enable a voice navigation mode that need to be compatible with all the characteristics. 

### 5. Malicious Review Attack

Scenario name: Fake Review Flood Protection

Quality Attributes: Security, Integrity

App status and context: A landlord's property listing has legitimate reviews when a competitor attempts to damage their reputation.

Changes in the context: Multiple fake accounts simultaneously submit negative reviews for the same property within a 10-minute window.

System reaction: The system detects the suspicious review pattern, temporarily holds all new reviews for that property, flags the accounts for verification, and maintains the property's previous rating while the moderation team investigates within 24 hours.

### 6. Rapid Location Changes During Search

Scenario name: Dynamic Location Adaptation

Quality Attributes: Performance, Usability

App status and context: A student is using the map view to search for properties while riding public transportation across the city.

Changes in the context: The user's GPS location changes rapidly as they move through different neighborhoods.

System reaction: The app intelligently batches location updates to avoid constant map refreshing, maintains search results stability by not auto-updating the map center more than once every 30 seconds, and provides a manual "search this area" option when significant location changes are detected.