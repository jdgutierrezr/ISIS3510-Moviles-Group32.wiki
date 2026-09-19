# MS7 - Value Prop & Native UI
 
## 1. Value Proposition

### Base Value Proposition
For people who feel stuck in a routine or don't want to try new activities alone, Wandr is a gamified discovery app that turns nearby places into quick, social "quests," unlike Google Maps or Instagram, which only show places but don't help you decide, plan, or find people to go with.

### How Smart Features Generate Value

Wandr uses smart features to reduce the effort required to discover activities and make recommendations more relevant to each user's context.

| Smart Feature | How It Generates Value |
|---|---|
| **Smart filtering by proximity, time, interests, and energy level** | It combines the user's context and preferences to reduce the number of irrelevant options and surface activities that realistically fit their location, schedule, and current energy. This makes discovering a new activity faster and reduces decision fatigue. |
| **Personalized quest recommendations** | It uses the user's previous activity history, saved quests, ratings, and categories to recommend activities aligned with their demonstrated interests. This creates a more relevant discovery experience without requiring users to search across multiple platforms. |
| **Mystery Quest discovery engine** | It selects a suitable activity from the available quests based on the user's current context and preferences. By removing the need to decide between many options while allowing the user to accept or skip the suggestion, it makes trying something new feel easier and more spontaneous. |

### How CAS Features Generate Value

Wandr also incorporates Complex Adaptive System (CAS) features, where interactions between users, activities, and the system can continuously influence the experience.

| CAS Feature | How It Generates Value |
|---|---|
| **Buddy system / friend map** | Users can interact by showing interest in activities and inviting others to join. These interactions help users find potential companions for quests, reducing the barrier of trying new activities alone and making discovery more social. |
| **Gamification and reward loop** | Completing quests generates points, streaks, and achievements, which provide feedback to users about their progress. This feedback encourages continued participation and motivates users to keep exploring new activities instead of returning to the same routine. |
| **Community-driven quest ratings and reviews** | Users contribute ratings and reviews after completing activities. This creates a feedback loop in which user experiences provide information for other users when choosing quests and generate data that can help improve future recommendations. |
---
 
## 2. UI/UX Design
 
This section applies all UI/UX aspects to the **native prototype**, shown across **12 views**
 
### Colour Palette

<img width="1000" alt="Screenshot 2026-09-11 at 9 32 08 PM" src="https://github.com/user-attachments/assets/3902dbaf-4869-4a68-a12f-63fbf29b6bc2" />

|Primary|#163820|
|:---:|:---:|     
|Secondary|#5A7B62|
|Tertiary|#BFA78A|
|Neutral|#FCFAF6|
 
**Rationale:** 

**Emotional and Brand Reasoning:** The app aims to solve routine fatigue and the stress of planning activities. Serene greens and earthy tones convey calmness and a low-effort experience, helping to reduce users' decision paralysis.

**Target Audience Alignment:** The deep green projects reliability and safety, directly addressing user anxieties about trying new activities alone or concerns about street security.

**Contrast and Accessibility:** The neutral off-white creates a clean background that prevents visual clutter on information dense screens like interactive maps and quest detail cards. Using the deep green for text and core interface elements ensures high contrast and strong legibility for users navigating on the go.  
 
### Typography

<img width="1092" height="403" alt="Screenshot 2026-09-11 at 10 22 04 PM" src="https://github.com/user-attachments/assets/588604d3-3307-41a2-9d9c-e88b43e2253c" />

### Typography Catalog

| Style | Font | Weight | Size (pt/sp) | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Headline Large** | Inter | Bold  | 32 | Home screens, main profile greetings. |
| **Title Large** | Inter | SemiBold | 22 | Quest titles in the activity feed or detail view. |
| **Title Medium** | Inter | Medium  | 16 | Category names, secondary section headers. |
| **Body Large** | Inter | Regular | 16 | Full event and activity descriptions. |
| **Body Medium** | Inter | Regular | 14 | General text, user review summaries. |
| **Label Large** | Inter | Medium | 14 | Primary action buttons like "Accept Quest" or "Navigate Now". |
| **Label Small** | Inter | Medium | 11 | Secondary metadata (distance in km, reward points, energy level). |

### Rationale

**Legibility:** Inter was designed specifically for user interfaces and screen reading. Its tall x-height and optimized spacing ensure that small text remains highly legible. This is crucial when the user needs to quickly scan critical details like prices, schedules, and distances while navigating the city.

**Personality:** It is a neutral, clean, and modern typeface. This neutrality allows the color palette and the promotional event photography to capture the user's attention without creating visual clutter. It conveys efficiency and clarity, aligning with the goal of reducing decision fatigue and making planning a low-effort process.

**Platform Consistency:** The proposed weight and size structure integrates directly with Material Design guidelines. This makes it easier to create clear hierarchical interfaces on information-dense screens, such as interactive maps or the achievements dashboard, ensuring the app feels native, predictable, and easy to navigate.
 
### Icons and Images

Aside from the default icons for features given by IOS and Android, it was proposed to use this logo as a temporary icon for the app.

<img width="140" height="140" alt="image" src="https://github.com/user-attachments/assets/d51ade19-1d4e-4306-8b9a-e3ad07dc3359" />

<img width="125" height="125" alt="image" src="https://github.com/user-attachments/assets/443538ff-8289-4fb0-80d9-5382f1782537" />

 
### UI Prototype — Native Views

**View 1 - Home/Discovery**
 
<img width="231" height="560" alt="image" src="https://github.com/user-attachments/assets/70387112-83b0-44f7-9883-8871eb650b31" />

**View 2 - Random Mystery Quest**

<img width="231" height="560" alt="image" src="https://github.com/user-attachments/assets/4e110c89-6eda-457f-bea8-cab4c22d4e88" />

 - Scenario 1: Discovering Mystery Quest

<img width="231" height="560" alt="image" src="https://github.com/user-attachments/assets/fe825a30-09e7-464d-a3f9-f47cdeb7e677" />

 - Scenario 2: Events and quests

<img width="231" alt="events quests" src="https://github.com/user-attachments/assets/f4136825-961b-43d8-9018-ad17b91ee67a" />


**View 3 - Quest Details**
 
<img width="231" height="560" alt="Group 4" src="https://github.com/user-attachments/assets/67197e48-54f6-471f-a6cd-e48adb853ff1" />

**View 4 - Saved Quests**

<img width="231" height="560" alt="Wandi - M3 Saved Quests" src="https://github.com/user-attachments/assets/3a3dc190-c15b-4443-b5c6-ec45c8a6ff14" />

**View 5 - Interative Map**
 
<img width="231" height="560" alt="Group 3" src="https://github.com/user-attachments/assets/eda1b935-8169-417b-8d8a-2af91f70b011" />

**View 6 - Activities / Filters**

<img width="231" height="560" alt="image" src="https://github.com/user-attachments/assets/d62581dd-5806-47d9-b5b8-d2d167d7310d" />


**View 9 - Active Quest / Navigation**

<img width="231" height="560" alt="screen" src="https://github.com/user-attachments/assets/13c29f5c-e8d0-499c-b9e0-b2f53bb5d0d7" />
<img width="231" height="560" alt="screen" src="https://github.com/user-attachments/assets/265b79db-f016-440e-b17e-435df7974242" />


**View 10 - Profile / Streak & Achievements**

<img width="231" height="560" alt="screen" src="https://github.com/user-attachments/assets/c67e81c8-3bb5-42c5-984c-7c1d71525b29" />
<img width="231" height="560" alt="screen" src="https://github.com/user-attachments/assets/f6f4f8b0-7520-4e52-8c91-ea1f4d8ec15d" />
<img width="231" height="560" alt="screen" src="https://github.com/user-attachments/assets/3da636b0-d46d-445b-8909-edb0ce4ee688" />

**View 11 - Ratings & Reviews**

<img width="353" height="1600" alt="image" src="https://github.com/user-attachments/assets/4a96170c-9cb6-4f1b-96cd-da33777dccd9" />


**View 12 - Share & Invite Friends**

<img width="378" height="1600" alt="image" src="https://github.com/user-attachments/assets/04448564-0859-49b2-be8a-b1c9db57a15a" />

**View 13 - Personalized recommendations**

<img width="auto" height="840" alt="image" src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/mockups/personalized-recomendations.png" />

**View 12 - Near Quest Capacity**

<img width="auto" height="840" alt="image" src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/mockups/quest-near-capacity.png" />
 
### Navigational Patterns

<img width="816" height="532" alt="image" src="https://github.com/user-attachments/assets/a92f973a-c669-4896-9885-6d024ea86723" />

 
---

[⬅️ Go to Sprint 2](Sprint-2)