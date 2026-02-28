# MS6: Optional Deliverable

## 1. Value Proposition

The platform positions itself as the first fully integrated housing ecosystem built exclusively for university students, combining verified rental listings, intelligent roommate matching, and secure communication tools in a single environment. By addressing common challenges such as fraud, incompatibility, and fragmented search processes, it provides a transparent, secure, and student-centered rental experience.

## 2. UI/UX Design

The application’s user interface and user experience are guided by principles of warmth, clarity, and functional minimalism. As a housing-focused platform, the design aims to create a sense of comfort and trust while maintaining a modern, streamlined interaction model. The following sections outline the core visual and structural components of the design system.

### Color palette

The application employs a cohesive warm-toned palette designed to evoke comfort, stability, and approachability: qualities closely associated with housing and “home.” The hierarchy supports readability, visual structure, and intuitive interaction.

<img width="100%" height="auto" alt="Color palette" src="https://github.com/user-attachments/assets/ab8da3cb-c80a-43a8-92cc-53b2e4651128" />

- **#DA9958 (Light Bronze):** Serves as the primary accent color. It is used for key interactive elements such as primary buttons, highlighted text, and important components. The warm bronze tone draws attention without appearing aggressive, reinforcing calls to action while maintaining visual harmony.
- **#3C2E26 (Deep Mocha):** A rich dark brown used for titles and subtitles. Its depth establishes strong visual hierarchy.
- **#58463A (Ash Brown):** Used for body text and longer descriptions. Slightly lighter than Deep Mocha, it maintains legibility while ensuring that headings retain prominence.
- **#8B7364 (Dusty Taupe):** Applied to secondary labels. Its lighter tone subtly distinguishes supportive information without competing with primary content.
- **#FBF3EB (Linen):** The primary background color. This soft, warm off-white reduces visual strain and enhances the cozy aesthetic.
- **#FDFBF9 (White):** This almost white color is used for text on darker backgrounds, card surfaces, and certain accent components. It provides contrast while preserving the warmth of the overall palette.

The warm spectrum of these colors was intentionally selected to differentiate the application from the cooler, tech-centric palettes common in digital products. The result is an environment that feels inviting and home-oriented rather than transactional.

### Fonts

The application utilizes a single font: Instrument Sans.

<img width="100%" height="auto" alt="instrument-sans" src="https://github.com/user-attachments/assets/713fe15b-71c1-4d10-b39a-f8be1b3b5088" />

A single-font system was chosen to reinforce minimalism and consistency, an approach that is aligned with contemporary interface design standards. Instrument Sans provides:

- Strong legibility across sizes
- Clear distinction between headings and body text through weight variation
- A modern, clean aesthetic
- Subtle uniqueness compared to more ubiquitous system fonts

Its balanced geometry allows it to function effectively for both titles and longer descriptive text, reducing visual noise while maintaining typographic hierarchy through size and weight rather than multiple font families.

### Icons and Images

#### Icons

The application integrates Google Material Icons as its primary iconography system for the following reasons:

- High recognition and familiarity among users
- Visual consistency across actions and navigation
- Scalable vector format ensuring clarity across devices
- Alignment with contemporary mobile UI conventions
- Their clean, geometric construction complements the minimal typographic approach and avoids stylistic clashes with the warm palette

<img width="100%" height="auto" alt="github-dev-image" src="https://github.com/user-attachments/assets/3da79dce-f638-4b23-a211-835a237c78d4" />

#### Images

The application prioritizes high-quality, authentic imagery. Rather than relying heavily on promotional or decorative graphics, the platform primarily displays:

- User profile pictures
- Housing listing photographs

This user-generated visual content supports transparency and trust, both of which are essential in housing and roommate-matching contexts. Emphasis is placed on clarity, appropriate cropping, and consistent aspect ratios to ensure listings remain visually appealing and easy to scan.

### UI Prototype

The interactive prototype is structured around six primary views, each supporting a distinct user task within the housing journey.
The interactive prototype can be accessed [here](https://www.figma.com/proto/XsWYijiXCIEfNVj1KzmGPJ/Housing-for-students?node-id=7-452&viewport=-359%2C77%2C0.48&t=yKXe6by2QiePn5Wh-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=7%3A452&page-id=0%3A1).
And for more flexible navigation, here's the [Figma file](https://www.figma.com/design/XsWYijiXCIEfNVj1KzmGPJ/Housing-for-students?node-id=0-1&t=zSVs7vJHExGtjkj0-1) with all views and connections.

1. **Property Details & Reviews:** This view presents comprehensive information about a specific housing listing. Its purpose is to support informed decision-making by centralizing all relevant property data in a structured, readable format.
2. **Map View & Commute Time:** This view integrates location-based browsing and commute estimation. By prioritizing geographic context, this view supports users who base decisions on accessibility and transportation efficiency.
3. **Listing Discovery Feed (Short-Form Format):** Inspired by vertically scrollable short-form content interfaces, this feed presents listings one at a time in an immersive, full-screen format. This interaction model supports intuitive, swipe-based exploration and reduces cognitive overload by focusing attention on a single listing at a time.
4. **Housing Home & Search (Traditional Feed):** This view presents listings in a more conventional scrollable feed with filtering and search capabilities. This structure supports deliberate browsing and detailed filtering, complementing the faster discovery feed.
5. **Roommate Matching Swipe:** This view introduces a swipe-based roommate discovery system like the used in dating apps. The goal is to simplify compatibility discovery and lower the friction typically associated with finding roommates. The interaction model emphasizes efficiency and clarity.
6. **Messenger & Landlord Chat:** A direct messaging interface enabling communication between students and landlords, and potential roommates. Providing integrated communication within the app increases user trust and reduces the need for external contact methods.

### Navigational Patterns

The navigation system is designed for clarity, familiarity, and efficiency.

#### Bottom Tab Bar

<img width="100%" height="auto" alt="navbar" src="https://github.com/user-attachments/assets/c861851b-7c0a-46f8-9705-5c79f693816c" />

A persistent bottom tab bar serves as the primary navigation mechanism across major views. This ensures immediate access to core sections, consistent orientation, and reduced cognitive load.

#### Search Bar

<img width="100%" height="auto" alt="search bar" src="https://github.com/user-attachments/assets/4eaf21be-0f26-4283-974e-9f7af449af15" />

A prominent search bar is integrated primarily within the traditional listing feed. It allows users to locate specific listings or apply targeted queries when browsing alone is insufficient.

#### Top Navigation Bars

<img width="100%" height="auto" alt="top bar" src="https://github.com/user-attachments/assets/0835111f-4c91-4857-b7dd-561a0ef5af84" />

Top navigation bars are used for back navigation, contextual actions (e.g., saving, sharing, filtering), and page-specific controls. This layered navigation structure balances discoverability with simplicity, ensuring users can move efficiently between browsing, reviewing, matching, and messaging functions.