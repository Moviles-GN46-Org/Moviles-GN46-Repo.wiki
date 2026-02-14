# 1. Problem and Solution Descriptions

## Problem
Currently, finding safe and affordable housing near the university is a fragmented, inefficient, and high-risk process. Students rely heavily on informal channels like Facebook groups or WhatsApp chats, where unverified listings are common. This lack of a centralized, trusted platform exposes students to financial scams (paying deposits for non-existent apartments), "catfishing" (photos that do not match reality), and compatibility issues with roommates, leading to high levels of stress and financial loss before the semester even begins.

## Solution
A centralized mobile application designed specifically for the university community that connects students with verified housing options and compatible roommates. The platform validates landlords and properties to eliminate scam risks, offers advanced filtering for student-specific needs (such as proximity to campus and budget), and includes a roommate matching system based on lifestyle and habits. Additionally, it provides inclusive features for international students and those with disabilities, ensuring a safe, transparent, and efficient housing search experience for everyone.

# 2. Extra Persona (Analytics Persona)

In our previous MS we decided to have personas focused on the demand side (students). Considering what we learned during class, and considering the recommendations of our teacher, we consider the University Housing Coordinator as the Analytics persona, since all the value this persona can get from our solution involves data process and exposition (such as market trends, safety heatmaps, and price averages), rather than direct features. This persona represents a data/analytics stakeholder who will use insights from the solution, and helps us ensure the project considers analytical needs and decision-making requirements.

Carlos Martinez, 45, the University Housing Coordinator (Director of Student Welfare) in Bogotá, is an analytics-driven stakeholder who relies on Excel, PowerBI, dashboards, and ERP tools on desktop/tablet. He seeks centralized, real-time data (market trends, safety heatmaps, price averages, automated risk reports, predictive alerts) to ensure off-campus student safety, improve retention, reduce dropout linked to housing stress, and justify aid budgets with evidence. He needs correlation metrics connecting housing conditions to academic outcomes but faces fragmented complaints, poor visibility into where most students live, delayed or anecdotal alerts about scams, and liability concerns when recommendations prove unsafe.

<img width="100%" height="auto" alt="Carlos" src="https://github.com/user-attachments/assets/1488e257-f40b-4208-837e-95404c98df5c" />

# 3. PAS Diagram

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

# 4. Context Canvas

We built a context canvas to further understand the context in which personas will use the app, and identify quality/contextual scenarios and constraints for it.

<img width="100%" height="auto" alt="Context canvas" src="https://github.com/user-attachments/assets/d920a936-7a08-4ea6-a3a5-cf17a93ec220" />

# 5. Business Questions

We established 10 business questions across the 5 existing types, that we consider could provide high value when answered. These help us define the analytical objectives of the solution.

| # | Type | Business Question | Description / Purpose
-- | -- | -- | --
1 | Type 1 (App's telemetry) | How much time does a session take on average? | This question helps measure overall user engagement with the application. A longer average session duration may indicate that users are actively exploring listings, using filters, and interacting with features such as roommate matching. Conversely, very short sessions may indicate usability issues, lack of relevant listings, or poor user experience.
2 | Type 2 (Direct UX improvement) | Which is the most popular apartment area size near the university? | This question helps identify user preferences regarding apartment size. Understanding the most popular area size allows the platform to prioritize and recommend listings that match user demand. It can also help inform landlords about the most desirable property configurations. This is particularly valuable in a student-focused platform, where housing needs differ significantly from the general population. Students may prefer smaller, more affordable spaces or shared accommodations.
3 | Type 2 (Direct UX improvement) | What is the maximum distance to the university preferred by users? | This question helps identify how important proximity to campus is for students. Since distance affects transportation costs, safety, and daily convenience, understanding preferred distance ranges allows the app to improve recommendation algorithms and prioritize relevant listings. This insight can also help define optimal geographic coverage for expanding the platform.
4 | Type 2 (Direct UX improvement) | What is the average housing price paid by users per zone? | This question helps understand housing affordability patterns across different areas. This information can help users make informed decisions and help the platform provide realistic recommendations based on budget.
5 | Type 2 (Direct UX improvement) | How many users are looking for roommates in a specific zone? | This question helps measure demand for roommate matching in different areas. This allows the platform to improve matching algorithms and ensure enough roommate options in high-demand zones. This is especially important for students seeking affordable housing through shared living arrangements.
6 | Type 3 (Features analysis) | Which is the least used feature by users? | This diagnostic question helps identify features that may not be providing value or may be difficult to use. This allows product teams to decide whether to improve, redesign, promote, or remove underused features. In a housing platform, ensuring that critical features such as property verification or roommate matching are actually used is essential to delivering the app’s core value proposition.
7 | Type 3 (Features analysis) | How much time does it take to load the 3 most used features? | This question helps evaluate application performance. Slow loading times negatively impact user experience, reduce trust, and increase abandonment rates. For a platform designed to provide a safe and efficient housing search, performance is critical to ensuring students can quickly evaluate listings and make decisions.
8 | Type 3 (Features analysis) | Which filters are most used when searching for housing? | This diagnostic question helps identify which criteria are most important to users, such as price, distance, accessibility features, or roommate preferences. This insight allows optimization of the user interface, search algorithms, and listing prioritization to better align with user needs.
9 | Type 4 (Benefits from data) | Which zones are users searching for housing in the most? | This question helps identify high-demand areas. This information can be used to prioritize onboarding landlords in those zones, improve listing recommendations, and optimize supply-demand balance. It also helps the business expand strategically and focus marketing efforts in areas with the highest student demand.
10 | Type 5 (Telemetry + UX Improvement + Feature Analysis) | Which app functionality has the biggest delay in the last release? | This question helps identify performance regressions introduced in recent updates. This allows developers to prioritize fixes and optimize system performance. Ensuring reliable performance reinforces trust, which is essential in a platform designed to reduce scams and improve housing transparency. Eventually, it could even lead to partnerships with restaurants and other establishments in those areas. |

# 6. VD Map

We built a Visualization-Data Map to map out how each business question can be realistically answered using accessible or designed data, specific aggregation mechanisms, and visualizations to present the obtained insights to its corresponding stakeholder.

> Due to the size of the image and its components, we recommend zooming in for a more comfortable visualization.

<img width="100%" height="auto" alt="Carlos" src="https://github.com/user-attachments/assets/062829ae-825a-4db1-98cb-bbe8a54474cd" />
