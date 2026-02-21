# 1. Problem and Solution Description

## The Problem
Finding suitable housing is one of the most stressful challenges for university students. The primary pain point is the high risk of scams and fraudulent listings that target vulnerable students relocating for their studies. Beyond security concerns, students struggle with fragmented information scattered across informal social media groups, a lack of reliable reviews from previous tenants, the difficulty of finding compatible roommates, and the absence of search filters tailored specifically to student needs (such as proximity to campus, flexible leases, and strict budgets).

## Proposed Solution
The Housing App is a centralized mobile application designed specifically for the university community that connects students with verified housing options and compatible roommates. The platform directly tackles the fear of scams by validating landlords and properties, supported by a robust review system based on real peer experiences. It offers advanced filtering for student-specific needs and includes a roommate matching system based on lifestyle and habits. By leveraging context-aware features and a direct chat with safety alerts, the app provides a transparent, secure, and highly tailored housing search experience.

## Revenue Model
Our business model is a multi-layered B2B2C approach, keeping the core application completely free for students to ensure mass adoption, while monetizing the supply side and third parties:
* Verification Fee (Trust Factor): Landlords pay a one-time fee to have their property officially inspected by our team. In return, they receive a "Verified Housing" badge, allowing them to build trust and rent their properties faster.
* Freemium & Visibility Boost: Landlords can post listings for free but can pay micro-transactions or a subscription to boost their properties to the top of the search results during peak enrollment seasons.
* Targeted Advertisements: Monetization through relevant third-party ecosystem ads (e.g., moving companies, used furniture sales, internet providers).
* B2B Data & Analytics: Selling aggregated, anonymized data reports regarding student housing trends, high-demand campus areas, and average budgets to real estate agencies and university administrations.

## Value Proposition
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

We established 12 business questions across the 5 existing types, that we consider could provide high value when answered. These help us define the analytical objectives of the solution.

| # | Type | Business Question | Description / Purpose |
|---|---|---|---|
| 1 | Type 1 (App's telemetry) | How much time does a session take on average? | This question helps measure overall user engagement with the application. A longer average session duration may indicate that users are actively exploring listings, using filters, and interacting with features such as roommate matching. Conversely, very short sessions may indicate usability issues, lack of relevant listings, or poor user experience. |
| 2 | Type 1 (App's telemetry) | At which specific screen or process does the application experience the highest crash rate? | This telemetry question helps the development team identify and isolate stability issues within the app. For instance, if crashes frequently occur during the image upload process for property verification, the team can prioritize debugging this module to prevent landlord drop-off and ensure a smooth registration flow. |
| 3 | Type 2 (Direct UX improvement) | Which is the most popular apartment area size near the university? | This question helps identify user preferences regarding apartment size. Understanding the most popular area size allows the platform to prioritize and recommend listings that match user demand. It can also help inform landlords about the most desirable property configurations. This is particularly valuable in a student-focused platform, where housing needs differ significantly from the general population. Students may prefer smaller, more affordable spaces or shared accommodations. |
| 4 | Type 2 (Direct UX improvement) | What is the maximum distance to the university preferred by users? | This question helps identify how important proximity to campus is for students. Since distance affects transportation costs, safety, and daily convenience, understanding preferred distance ranges allows the app to improve recommendation algorithms and prioritize relevant listings. This insight can also help define optimal geographic coverage for expanding the platform. |
| 5 | Type 2 (Direct UX improvement) | What is the average housing price paid by users per zone? | This question helps understand housing affordability patterns across different areas. This information can help users make informed decisions and help the platform provide realistic recommendations based on budget. |
| 6 | Type 2 (Direct UX improvement) | How many users are looking for roommates in a specific zone? | This question helps measure demand for roommate matching in different areas. This allows the platform to improve matching algorithms and ensure enough roommate options in high-demand zones. This is especially important for students seeking affordable housing through shared living arrangements. |
| 7 | Type 3 (Features analysis) | Which is the least used feature by users? | This question helps identify features that may not be providing value or may be difficult to use. This allows product teams to decide whether to improve, redesign, promote, or remove underused features. In a housing platform, ensuring that critical features such as property verification or roommate matching are actually used is essential to delivering the app’s core value proposition. |
| 8 | Type 3 (Features analysis) | How much time does it take to load the 3 most used features? | This question helps evaluate application performance. Slow loading times negatively impact user experience, reduce trust, and increase abandonment rates. For a platform designed to provide a safe and efficient housing search, performance is critical to ensuring students can quickly evaluate listings and make decisions. |
| 9 | Type 3 (Features analysis) | Which filters are most used when searching for housing? | This question helps identify which criteria are most important to users, such as price, distance, accessibility features, or roommate preferences. This insight allows optimization of the user interface, search algorithms, and listing prioritization to better align with user needs. |
| 10 | Type 3 (Features analysis) | What is the conversion rate of users who use the direct chat feature compared to those who do not? | This question helps evaluate the effectiveness of one of the platform’s core features. If users who engage with this functionality are significantly more likely to complete a booking or secure housing, it validates the feature’s value and may justify improving its visibility or usability. Conversely, if usage is high but conversion is low, the feature may need redesign or additional trust signals (e.g., verification badges). This insight supports decisions about optimizing, redesigning, or reinforcing a core feature that directly impacts platform success. |
| 11 | Type 4 (Benefits from data) | Which zones are users searching for housing in the most? | This question helps identify high-demand areas. This information can be used to prioritize onboarding landlords in those zones, improve listing recommendations, and optimize supply-demand balance. It also helps the business expand strategically and focus marketing efforts in areas with the highest student demand. |
| 12 | Type 4 (Benefits from data) | In which months does the highest concentration of housing search intent and lease contract closures occur? | Identifying seasonal peaks in search activity and lease closures allows the platform to detect demand cycles aligned with the academic calendar. These aggregated and anonymized insights can be monetized through market reports sold to real estate agencies and landlords, helping them strategically time marketing campaigns, prepare inventory, and implement dynamic pricing strategies during high-demand periods. |
| 13 | Type 5 (Telemetry + UX Improvement + Feature Analysis) | Which app functionality has the biggest delay in the last release? | This question helps identify performance regressions introduced in recent updates. This allows developers to prioritize fixes and optimize system performance. Ensuring reliable performance reinforces trust, which is essential in a platform designed to reduce scams and improve housing transparency. Eventually, it could even lead to partnerships with restaurants and other establishments in those areas. |
| 14 | Type 5 (Telemetry + Feature Analysis) | How does implementing verified landlord profile impact user retention rate, successful rentals, and overall platform growth? | This question measures whether verified landlord profiles increase trust, improve retention, boost successful rentals, and support overall platform growth, helping determine the feature’s overall business value. |

# 7. Value-Data (VD) Map

We built a Visualization-Data Map to map out how each business question can be realistically answered using accessible or designed data, specific aggregation mechanisms, and visualizations to present the obtained insights to its corresponding stakeholder.

![VDFinal](https://github.com/user-attachments/assets/2f5a40e4-e9c7-4736-ae8f-d14689ec2778)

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

### 7. Outdated Listing Detection

Scenario name: Inactive Property Auto-Expiration

Quality Attributes: Data Integrity, Usability

App status and context: Several properties have been listed for over 60 days.

Changes in the context: The landlord does not update the listing status after the property has already been rented.

System reaction: The system automatically sends reminder notifications to the landlord. If no confirmation is received within a defined period, the listing is temporarily hidden to maintain marketplace accuracy and protect user trust.

### 8. Incomplete Profile Abuse

Scenario name: Restricted Access for Incomplete Profiles

Quality Attributes: Security, Integrity

App status and context: A new user registers but does not complete identity verification.

Changes in the context: The user attempts to contact multiple landlords or publish listings without verified credentials.

System reaction: The system restricts sensitive actions (messaging, listing publication) until verification requirements are met, reducing the risk of scams or misuse.

# 10. Ethics video

[Here](https://1drv.ms/v/c/a2178b40f0028b15/IQCCiXRmfp-uT6etpzjnkzXbAZwUH5BB9gvFvFFczCZNY7c?e=qKypzt) you can find a video in which, as a team, we evaluate some ethical considerations related to our work during this sprint.