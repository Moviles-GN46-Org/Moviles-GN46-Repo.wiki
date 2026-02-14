# 1. Problem and Solution Descriptions

**Problem description**:
Currently, finding safe and affordable housing near the university is a fragmented, inefficient, and high-risk process. Students rely heavily on informal channels like Facebook groups or WhatsApp chats, where unverified listings are common. This lack of a centralized, trusted platform exposes students to financial scams (paying deposits for non-existent apartments), "catfishing" (photos that do not match reality), and compatibility issues with roommates, leading to high levels of stress and financial loss before the semester even begins.

**Solution description**:
A centralized mobile application designed specifically for the university community that connects students with verified housing options and compatible roommates. The platform validates landlords and properties to eliminate scam risks, offers advanced filtering for student-specific needs (such as proximity to campus and budget), and includes a roommate matching system based on lifestyle and habits. Additionally, it provides inclusive features for international students and those with disabilities, ensuring a safe, transparent, and efficient housing search experience for everyone.

# 2. Extra Persona (Analytics Persona)

In our previous MS we decided to have personas focused on the demand side (students). Considering what we learned during class, and considering the recommendations of our teacher, we consider the University Housing Coordinator as the Analytics persona, since all the value this persona can get from our solution involves data process and exposition (such as market trends, safety heatmaps, and price averages), rather than direct features. For this reason, we decided to update the description of this persona based on the previous specification made on MS3.

<img width="1522" height="1636" alt="Carlos" src="https://github.com/user-attachments/assets/1488e257-f40b-4208-837e-95404c98df5c" />

# 3. PAS Diagram

---

## 1. Who is it for:
University students in Bogotá looking for safe and reliable housing near campus.

**P:** Students rely on informal platforms like Facebook and WhatsApp groups where scams are common and listings are not verified.  
**A:** They continue using informal listings, personal referrals, and manual searches across multiple platforms.  
**S:** Create a verified student-only housing platform with identity confirmation for both students and landlords.

---

## 2. Who is it for:
Students who want to evaluate landlord reliability before renting.

**P:** There is no clear way to verify whether a landlord is trustworthy.  
**A:** Students ask friends for opinions or trust random online reviews that may not be reliable.  
**S:** Implement a two-way verified review system between students and landlords.

---

## 3. Who is it for:
Students who fear being scammed or losing their deposit.

**P:** Students feel anxious and insecure during the housing search process due to lack of trust and verification.  
**A:** They either accept the risk or stay longer in expensive student residences for safety.  
**S:** Offer a structured, student-focused housing ecosystem with verified profiles, listings, and transparent reviews.

---

## 4. Who is it for:
Students unfamiliar with rental contracts and legal processes.

**P:** Many students lack knowledge about rental agreements and do not fully understand contract terms.  
**A:** They sign contracts without fully understanding them or rely on advice from parents or friends.  
**S:** Provide educational resources and simplified contract guidance within the app.

---

## 5. Who is it for:
Students searching within a limited budget.

**P:** Students struggle to identify fair market prices and risk overpaying due to urgency.  
**A:** They manually compare listings across different platforms and often accept overpriced rent.  
**S:** Provide average price indicators by neighborhood and property type to improve transparency.

---

## 6. Who is it for:
Students trying to compare multiple housing options efficiently.

**P:** Students cannot easily compare different listings in terms of price, distance, and amenities.  
**A:** They take screenshots, write notes, and manually track information.  
**S:** Include built-in comparison tools within the platform.

---

## 7. Who is it for:
Students communicating with landlords during the rental process.

**P:** Communication between landlords and students lacks documentation and formal record-keeping.  
**A:** They use WhatsApp or phone calls without structured records.  
**S:** Integrate an in-app messaging system with stored conversations and timestamps.

---

## 8. Who is it for:
Landlords seeking responsible and reliable student tenants.

**P:** Landlords struggle to find trustworthy tenants who will respect the property and fulfill payment obligations.  
**A:** They accept tenants without verification or request excessive deposits as protection.  
**S:** Implement tenant verification through university email authentication and reliability ratings.

---

## 9. Who is it for:
Students looking for compatible roommates.

**P:** Students struggle to find roommates they can trust and who share similar lifestyles and expectations.  
**A:** They live with strangers found through informal Facebook posts or mutual contacts.  
**S:** Implement a roommate-matching system based on verified profiles and lifestyle preferences.

---

## 10. Who is it for:
Students sharing apartments with others.

**P:** Students cannot evaluate previous roommate behavior (cleanliness, payment reliability, respect for shared spaces).  
**A:** They rely on first impressions or word-of-mouth recommendations.  
**S:** Enable a peer review system where roommates can rate each other after living together.


# 4. Context Canvas

# 5. Business Questions

## 1. Type 1: How much time does a session take on average? ##
This descriptive question helps measure overall user engagement with the application. A longer average session duration may indicate that users are actively exploring listings, using filters, and interacting with features such as roommate matching. Conversely, very short sessions may indicate usability issues, lack of relevant listings, or poor user experience.

## 2. Type 2: Which is the most popular apartment area size near the university? ##
This diagnostic question helps identify user preferences regarding apartment size. Understanding the most popular area size allows the platform to prioritize and recommend listings that match user demand. It can also help inform landlords about the most desirable property configurations. This is particularly valuable in a student-focused platform, where housing needs differ significantly from the general population. Students may prefer smaller, more affordable spaces or shared accommodations

## 3. Type 2: What is the maximum distance to the university preferred by users? ##
This question helps identify how important proximity to campus is for students. Since distance affects transportation costs, safety, and daily convenience, understanding preferred distance ranges allows the app to improve recommendation algorithms and prioritize relevant listings. This insight can also help define optimal geographic coverage for expanding the platform.

## 4. Type 2: What is the average housing price paid by users per zone? ##
This diagnostic question helps understand housing affordability patterns across different areas. This information can help users make informed decisions and help the platform provide realistic recommendations based on budget.

## 5. Type 2: How many users are looking for roommates in a specific zone?##
This diagnostic question helps measure demand for roommate matching in different areas. This allows the platform to improve matching algorithms and ensure enough roommate options in high-demand zones. This is especially important for students seeking affordable housing through shared living arrangements.

## 6. Type 3: Which is the least used feature by users? ##
This diagnostic question helps identify features that may not be providing value or may be difficult to use. This allows product teams to decide whether to improve, redesign, promote, or remove underused features. In a housing platform, ensuring that critical features such as property verification or roommate matching are actually used is essential to delivering the app’s core value proposition.

## 7. Type 3: How much time does it take to load the 3 most used features? ##
This diagnostic question helps evaluate application performance. Slow loading times negatively impact user experience, reduce trust, and increase abandonment rates. For a platform designed to provide a safe and efficient housing search, performance is critical to ensuring students can quickly evaluate listings and make decisions.

## 8. Type 3: Which filters are most used when searching for housing? ##
This diagnostic question helps identify which criteria are most important to users, such as price, distance, accessibility features, or roommate preferences. This insight allows optimization of the user interface, search algorithms, and listing prioritization to better align with user needs.

## 9. Type 4: Which zones are users searching for housing in the most?##
This predictive question helps identify high-demand areas. This information can be used to prioritize onboarding landlords in those zones, improve listing recommendations, and optimize supply-demand balance. It also helps the business expand strategically and focus marketing efforts in areas with the highest student demand.

## 10. Type 5: Which app functionality has the biggest delay in the last release? ##
This prescriptive question helps identify performance regressions introduced in recent updates. This allows developers to prioritize fixes and optimize system performance. Ensuring reliable performance reinforces trust, which is essential in a platform designed to reduce scams and improve housing transparency.

# 6. VD Map
 
![VD](https://github.com/user-attachments/assets/062829ae-825a-4db1-98cb-bbe8a54474cd)
