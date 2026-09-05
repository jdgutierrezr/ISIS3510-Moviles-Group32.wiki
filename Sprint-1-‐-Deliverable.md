# Sprint 1 - Solution Context and Design

## 0. MS4 Corrections

Based on the feedback received for MS4, the following improvements were made:

- **Business Questions:** Enhanced existing questions (Q2, Q5, Q8, Q10) with measurable thresholds (e.g., 1-5 Likert scale, ≥5 quests/month, ~30% activity drop) and explicit privacy/ethics considerations for data handling and third-party sharing.

- **VD Map:** Rebuilt with the template with proper labeling of all transformation and aggregated nodes. Implemented distinction between SOLID cylinders (app-internal databases: User Profiles, Quest History, Interaction Logs, etc.) and DOTTED cylinders (external data sources: GPS Location). Ensured consistent connection directions, clear traceability (question → visualization → transformation → data sources), and maximum 1 visualization node per question as per requirements. 

## 1. Problem and Solution Description
 
### Problem
 
People often fall into a routine and struggle to find interesting activities to do near them. When they want to do something different, they usually have to search across multiple platforms (social media, review sites, word of mouth) and manually compare options, which takes time and effort. Because of this friction, many people end up doing nothing or repeating the same activities instead of discovering new plans nearby.
 
### Proposed Solution
 
The solution is an application that helps people discover popular activities to do in nearby places. It uses the user's location to identify available activities and shows them in a simple, accessible way, so users can choose an option based on their interests and location without having to search through multiple platforms or decide on an activity from scratch.
 
### Revenue Model
 
The application implements a B2B, Freemium B2C revenue model to ensure zero barrier to entry for end users while monetizing of local commerce and business analytics. It was proposed four revenue streams.

**Stream 1: Sponsored Quests and Featured Placements**
Local businesses pay to feature their activities as Sponsored Quests or pinned recommendations within specific categories and geographic radiuses. This will be the primary revenue stream and it was raised as a B2B strategy.  For the pricing mechanics will be cost-per-engagement where the business pay based on verified interactions and promoted tier packages which are monthly subscriptions that offer to local business priority placement in the nearbt feed and calendar highlights.

**Stream 2: B2B Analytics and Event Insights Dashboard**
Event organizers and local venues pay for access to an analytics dashboard that provides anonymized, aggregate telemetry data about user demand and behavior. This stream operates as a B2B SaaS model designed to help organizers optimize their scheduling, pricing, and promotional reach. The pricing mechanic consists of a monthly or tiered subscription, giving organizers access to funnel drop-off metrics, neighborhood demand heatmaps, and category interest trends across Bogotá.

**Stream 3: Merchant Partnership Commissions & Perks**
Local merchants partner with the platform to offer exclusive perks, discounts, or direct ticket bookings for specific activities within a quest. This stream operates as an affiliate and marketplace model that monetizes direct customer acquisition for partner venues. The pricing mechanic is based on a commission fee per transaction, where the business pays a percentage on each ticket booked or on each verified coupon redeemed in-store through the app

**Stream 4: B2C Premium Tier**
Individual users can opt into a low-cost subscription that unlocks additional customization and convenience features while keeping the core experience entirely free. This stream functions as a B2C freemium model targeting power users who want more flexibility in how they explore plans. The pricing mechanic follows a recurring monthly subscription, granting users perks such as unlimited mystery quest re-rolls, advanced filtering options, profile badges, and weekly streak-freeze protections

 
### Value Proposition
 
**B2C For End Users:**
The app eliminates the fatigue and stress planning activities by curating contextual, low-effort, and nearby activities tailored to personal interests, schedule, and social context. Among the key differentiators provided there are context and proximity aware suggestions, gamified discovery in order to motivate the user to try new things with points, streaks and alike features, frictionless decision making using features like random quest button, energy levels based activities, etc.

**B2B For Local Businesses and Event Organizers:**
The app provides a local, intent driven discovery channel to connect experiences, small businesses, and events with targeted local audiences at the same time they are seeking nearby plans. Among the key differentiators provided there are performance analytics and telemetry on user interest, discovery patterns, and completion rates and direct conversion from discovery to predestrian traffic without competing against noise on mass social media advertising.

 
---
 
## 2. PAS (Problems, Alternatives, Solutions)
 
| # | Problem | Alternative | Solution |
|---|---|---|---|
| 1 | People fall into a routine and struggle to find new things to do. | Searching Instagram or Facebook for plans and ideas. | A personalized feed that recommends plans based on the user's interests. |
| 2 | Small businesses that offer plans and experiences have no easy way to reach new customers. | Paying for ads on social media. | Sponsored plans and quests featured inside the app. |
| 3 | People often miss interesting activities because they do not know what is happening near them at the right time. | Checking different social media accounts or asking friends about plans. | A location-based activity feed that shows available and popular activities happening nearby. |
| 4 | People new to Bogotá have difficulty discovering activities that fit their interests, location, and schedule. | Searching across Instagram, TikTok, and Google for different plans. | An activity calendar that recommends nearby events based on the user's interests and availability. |
| 5 | Users struggle to maintain consistency in trying new activities and lose motivation over time. | Relying on willpower or friend reminders. | A gamified system with activity streaks, achievements, and progress tracking to encourage habit formation. |
| 6 | Users feel uncertain about trying unfamiliar activities without social proof or reviews. | Asking friends for recommendations or reading reviews on multiple platforms. | Built-in ratings, reviews, and user feedback directly on each activity to build trust and confidence. |
| 7 | People struggle to find activities that fit into their limited free time. | Searching manually for activities during weekends or after work. | A schedule-based recommendation system that suggests activities that fit the user's available time. |
| 8 | Users feel overwhelmed when there are too many possible activities to choose from. | Looking through different platforms to compare all available activities. | A short list of a few suitable options with a simple comparison to make the decision easier. |
| 9 | People avoid activities they would enjoy when they cannot find someone to join them. | Waiting for friends schedules to align or posting invitations in group chats. | Buddy and group quest features that show interested friends or participants and let users invite others to join. |
| 10 | Users have difficulty finding activities that fit their budget because prices are often unclear or scattered across different sources. | Opening several venue pages or contacting organizers to compare prices. | Price filters and clear cost information on each quest, including a category for free activities. |
| 11 | Users become discouraged when a suggested activity is too far away or requires too much travel time. | Checking each location manually in a separate maps application before deciding. | A map-based discovery view with distance filters that prioritizes quests within the user's preferred radius. |
| 12 | Users have no simple way to record and share the new experiences they complete. | Saving photos in their gallery or posting each activity separately on social media. | A quest history with optional photo verification that records completed activities and displays them on the user's evolving profile. |
 
---
 
## 3. Context Canvas
 
![Context Canvas](https://github.com/user-attachments/assets/ca8ed291-f8a9-4175-8a62-a2d293a6f97a)
 
---
 
## 4. Personas
 
### Prospective Personas
 
### Persona 1 - Paola Gonzalez

![Persona 1 - Paola Gonzalez](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/persona/PersonaPaola2.png)

### Persona 2 - Camila Rodriguez

![Persona 2 - Camila Rodriguez](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/persona/persona_camila.png)

### Persona 3 - Andres Morales

![Persona 3 - Andres Morales](https://github.com/user-attachments/assets/64ee7729-3980-43d8-be16-d8c2cd63a103)
 
---
 
### Analytics Persona
 
![Analytics Persona](https://github.com/user-attachments/assets/84f9566d-ee0d-41bf-ba3d-932e21571b31)
 
---
 
## 5. Empathy Maps
 
### Empathy Map 1
 
![Empathy Map 1](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/empathy-maps/Empathy1.png)
 
### Empathy Map 2

![Empathy Map 2](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/empathy-maps/Empathy2.png)
 
### Empathy Map 3

![Empathy Map 3](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/empathy-maps/Empathy3.png)

### Empathy Map 4

![Empathy Map 4](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/empathy-maps/Empathy4.png)

### Empathy Map 5

![Empathy Map 5](https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/empathy-maps/Empathy5.png)

### Empathy Map 6
![Empathy Map 6](https://github.com/user-attachments/assets/98bb93f2-2bab-4468-a8cc-18fb1a330d7a)
 
---
 
## 6. Business Questions
 
### Type 1 - App's Telemetry
 
1. **During the last 30 days, what has been our average response time for quest recommendations?**
   - *Justification:* Monitors app performance and stability over time for developers to check.
2. **Which quest step has the highest average response time?**
   - *Justification:* Identifies which app functionalities have the longest response times allowing developers to detect performance issues.
---
 
### Type 2 - Direct User Experience Improvement
 
3. What activities near me match my interests based on my selected energy level (1-5 scale: low to high) right now?
   - *Justification:* Delivers personalized recommendations directly in the app by using explicit user input (Likert scale 1-5) combined with location data. Data sources: user input + GPS location + activity database. Privacy/Ethics: Energy level is strictly first-party user data with no third-party sharing required.
4. How is my activity streak trending compared to previous weeks (displayed as: completed activities per week)?
   - *Justification:* Shows user engagement trends to encourage habit formation by displaying quantifiable weekly completion metrics.
5. What quest should be recommended to me next, based on my past activity history (quests completed and categories engaged)?
   - *Justification:* Provides personalized quest suggestions based on user behavior patterns from completed activities.
6. Which of my favorite places or activities (bookmarked or visited >2 times) are near me right now (within 5km radius)?
   - *Justification:* Displays relevant locations in real-time using explicit distance threshold and user-saved preferences to improve discovery and engagement.
---
 
### Type 3 - Features Analysis
 
7. Which activity categories are being selected less than 3 times per week on average across all users?
   - *Justification:* Identifies underused features to inform decisions on improvement, removal, or repositioning.
8. At which step do users most often abandon a quest without finishing it (tracked steps: view details → accept quest → navigate to location → complete activity)?
   - *Justification:* A step is a phase in the quest flow. Identifying drop-off points helps optimize UX and reduce friction.
9. What characteristics do users who haven't opened the app in the last 2 weeks have in common (demographics, activity history, notification preferences)?
   - *Justification:* Identifies common traits of inactive users to target re-engagement campaigns through personalized outreach.
10. Which quest recommendation criteria should be updated based on the quests users choose after receiving a suggestion?
    - *Justification:* Helps identify which recommendation criteria should be adjusted to improve the relevance of suggested quests.
---
 
### Type 4 - Benefits from Data
 
11. Which neighborhoods (defined by geographical zones in Bogotá) have the most quest activity, so we can offer partnerships to local businesses there?
    - *Justification:* Identifies high-activity areas for possible business partnerships and monetization strategies. Data source: aggregated quest completion data by location.
12. Which quest categories are most promising for sponsored quests based on user engagement?
    - *Justification:* Identifies quest categories with high user engagement to determine where sponsored quests could generate value.
---
 
### Type 5 - Mixed
 
13. What characteristics do users classified as "highly active" (defined as: ≥5 completed quests per month) have if they haven't tried a sponsored quest yet, and how should we notify them (email, in-app, push notification)?
    - *Justification:* Combines UX improvement (strategic notification delivery) with data monetization (sponsored quests targeting). Privacy/Ethics: Sponsored content targeting uses only aggregated behavioral data; users can opt out of sponsored content notifications. No third-party data sharing occurs—all data remains within the app.
14. Which users whose quest activity dropped by around 30% are most likely to re-engage via personalized sponsored quests?
    - *Justification:* Combines user retention with sponsored content targeting to maximize engagement and revenue.
---
 
## 7. VD Map
 
> Must display all 14 business questions and their data sources. Sources must be obtainable through the designed solution or must be publicly available.
 
<img width="1000" alt="vdmap drawio" src="https://github.com/user-attachments/assets/9a07f9a8-d777-454d-b52f-b7266aa3932f" /> 

---
 
## 8. Functional Scenarios
 
### Scenario 1: Triggering a Random Mystery Quest
 
| Field | Description |
|---|---|
| **User Action** | The user taps the Random Mystery Quest button on the home screen while applying the energy and proximity filters |
| **System Response** | The system retrieves the user's current location, filters uncompleted activities in the catalog that match the chosen distance and energy constraints, and opens the Quest Detail view displaying the recommended plan, expected duration, distance, reward points, and the option to accept or skip the quest |
| **Execution Context** | The application is running in the foreground with an active user session, GPS location enabled, and standard internet connectivity |
 
### Scenario 2: Filtering Activities by Schedule and Availability
 
| Field | Description |
|---|---|
| **User Action** | The user selects a time filter, for example this weekend, and toggles a duration tag on the activity catalog view |
| **System Response** | The system queries the activities database for events scheduled according to the time filters within the specified duration window, removes outdated or fully booked events, and renders the updated list ordered by proximity |
| **Execution Context** | The device is connected to mobile data, user profile preferences are loaded, and the app is in the foreground |
 
### Scenario 3: Completing a Quest
 
| Field | Description |
|---|---|
| **User Action** | The user marks a quest as completed after finishing the activity |
| **System Response** | The system verifies the quest completion, records it in the user's activity history, updates the user's completed quest count and streak, and displays the points or reward earned |
| **Execution Context** | The user has an active quest, is logged in, and the application has access to the quest data and internet connection |
 
### Scenario 4: Viewing Quests on the Map
 
| Field | Description |
|---|---|
| **User Action** | The user taps the map option to look for quests depending on location |
| **System Response** | The system displays different quest locations on a map |
| **Execution Context** | GPS and internet connectivity are enabled |
 
### Scenario 5: Viewing Quest Details
 
| Field | Description |
|---|---|
| **User Action** | The user taps on a quest from the activity feed |
| **System Response** | The system opens the Quest Detail view showing the activity description, location, schedule, duration, price, and reward points |
| **Execution Context** | The user is logged in, the quest is available, and the application has internet connectivity |
 
### Scenario 6: Saving a Quest
 
| Field | Description |
|---|---|
| **User Action** | The user taps the save button on a quest they are interested in |
| **System Response** | The system saves the quest to the user's saved activities and confirms that it has been added |
| **Execution Context** | The user has an active session and the application has internet connectivity |
 
### Scenario 7: Rating a Completed Quest
 
| Field | Description |
|---|---|
| **User Action** | The user opens a quest from their completed history and gives it a star rating and an optional short comment |
| **System Response** | The system saves the rating to the quest's record, updates the average rating shown to other users, and thanks the user for the feedback |
| **Execution Context** | The user has already completed the quest, is logged in, and the application has internet connectivity |
 
### Scenario 8: Sharing a Quest with a Friend
 
| Field | Description |
|---|---|
| **User Action** | The user taps the share button on a quest and picks a friend or app (like WhatsApp) to send it to |
| **System Response** | The system generates a shareable link with the quest details and opens the device's share menu so the user can send it |
| **Execution Context** | The user has an active session, the quest is available, and the device has internet connectivity |
 
### Scenario 9: [Descriptive Title]
 
| Field | Description |
|---|---|
| **User Action** | [What the user does] |
| **System Response** | [How the app responds] |
| **Execution Context** | [Where and when this happens] |
 
### Scenario 10: [Descriptive Title]
 
| Field | Description |
|---|---|
| **User Action** | [What the user does] |
| **System Response** | [How the app responds] |
| **Execution Context** | [Where and when this happens] |
 
### Scenario 11: [Descriptive Title]
 
| Field | Description |
|---|---|
| **User Action** | [What the user does] |
| **System Response** | [How the app responds] |
| **Execution Context** | [Where and when this happens] |
 
### Scenario 12: [Descriptive Title]
 
| Field | Description |
|---|---|
| **User Action** | [What the user does] |
| **System Response** | [How the app responds] |
| **Execution Context** | [Where and when this happens] |
 
---
 
## 9. Quality Scenarios
 
### Quality Scenario 1: Offline Warning on Screen
 
| Field | Description |
|---|---|
| **Quality Attributes** | Usability |
| **App Status and Context** | The user opens the app to see nearby activities |
| **Changes in Context** | The phone loses internet connection completely |
| **System Reaction** | The app does not crash and shows a simple message like *No internet connection. Showing saved activities* |
 
### Quality Scenario 2: Search Results Loading Time
 
| Field | Description |
|---|---|
| **Quality Attributes** | Performance |
| **App Status and Context** | The user is on the main screen with normal internet |
| **Changes in Context** | The user taps the search button to see nearby activities |
| **System Reaction** | The list of activities loads and appears on the screen in less than 2 seconds |
 
### Quality Scenario 3: Location Update
 
| Field | Description |
|---|---|
| **Quality Attributes** | Performance / Usability |
| **App Status and Context** | The user is viewing nearby quests with GPS enabled |
| **Changes in Context** | The user's location changes while browsing the map |
| **System Reaction** | The app updates the displayed quests according to the user's new location within 2 seconds |
 
### Quality Scenario 4: Quest Detail Accessibility
 
| Field | Description |
|---|---|
| **Quality Attributes** | Usability |
| **App Status and Context** | The user opens a quest detail page |
| **Changes in Context** | The user needs to review the activity information before deciding whether to accept the quest |
| **System Reaction** | The app displays the key information clearly, including location, time, duration, price, and reward, without requiring unnecessary navigation |
 
### Quality Scenario 5: Battery Usage While Tracking Location
 
| Field | Description |
|---|---|
| **Quality Attributes** | Performance / Energy Efficiency |
| **App Status and Context** | The user has the map open and GPS is actively tracking their location |
| **Changes in Context** | The user keeps the app open and moving for over 30 minutes |
| **System Reaction** | The app keeps battery drain low by only updating location when the user moves a meaningful distance, instead of tracking constantly |
 
### Quality Scenario 6: Protecting Location Data
 
| Field | Description |
|---|---|
| **Quality Attributes** | Security / Privacy |
| **App Status and Context** | The app is using the user's GPS location to recommend nearby quests |
| **Changes in Context** | The user's location data is sent to the server to get quest recommendations |
| **System Reaction** | The app sends the location data over a secure connection and does not store more precise location history than what is needed for the recommendation |
 
### Quality Scenario 7: Filter response time

| Field | Description |
|---|---|
|**Quality Attributes** | Performance |
|**App Status and Context** | The user is viewing the activity catalog |
|**Changes in Context** | The user applies a filter, such as duration or category |
|**System Reaction** | The app updates the displayed activities according to the selected filter within 2 seconds |
 
### Quality Scenario 8: Quest progress persistence

| Field | Description |
|---|---|
|**Quality Attributes** | Reliability |
|**App Status and Context** | The user is completing an active quest and has completed some of its steps, but not the whole quest itself
|**Changes in Context** | The user closes and reopens the app before finishing the quest
|**System Reaction** | The app preserves the user quest progress and shows the completed steps correctly marked when the user returns |
 
### Quality Scenario 9: [Scenario Name]
 
| Field | Description |
|---|---|
| **Quality Attributes** | [e.g., Accessibility, Performance, Resilience] |
| **App Status and Context** | [Initial state] |
| **Changes in Context** | [What changes (user actions, environmental factors)] |
| **System Reaction** | [How the system responds to maintain quality] |
 
### Quality Scenario 10: [Scenario Name]
 
| Field | Description |
|---|---|
| **Quality Attributes** | [e.g., Accessibility, Performance, Resilience] |
| **App Status and Context** | [Initial state] |
| **Changes in Context** | [What changes (user actions, environmental factors)] |
| **System Reaction** | [How the system responds to maintain quality] |
 
### Quality Scenario 11: [Scenario Name]
 
| Field | Description |
|---|---|
| **Quality Attributes** | [e.g., Accessibility, Performance, Resilience] |
| **App Status and Context** | [Initial state] |
| **Changes in Context** | [What changes (user actions, environmental factors)] |
| **System Reaction** | [How the system responds to maintain quality] |
 
### Quality Scenario 12: [Scenario Name]
 
| Field | Description |
|---|---|
| **Quality Attributes** | [e.g., Accessibility, Performance, Resilience] |
| **App Status and Context** | [Initial state] |
| **Changes in Context** | [What changes (user actions, environmental factors)] |
| **System Reaction** | [How the system responds to maintain quality] |
 
---