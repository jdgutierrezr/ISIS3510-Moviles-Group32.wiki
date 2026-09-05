# Sprint 1 - Solution Context and Design
 
## 1. Problem and Solution Description
 
### Problem
 
People often fall into a routine and struggle to find interesting activities to do near them. When they want to do something different, they usually have to search across multiple platforms (social media, review sites, word of mouth) and manually compare options, which takes time and effort. Because of this friction, many people end up doing nothing or repeating the same activities instead of discovering new plans nearby.
 
### Proposed Solution
 
The solution is an application that helps people discover popular activities to do in nearby places. It uses the user's location to identify available activities and shows them in a simple, accessible way, so users can choose an option based on their interests and location without having to search through multiple platforms or decide on an activity from scratch.
 
### Revenue Model
 
[Add your revenue model here]
 
### Value Proposition
 
[Add your compelling value propositions here]
 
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
 
### Empathy Map 1: [Persona Name]
[Include Thinks, Sees, Feels, Does sections with user-centered insights]
 
### Empathy Map 2: [Persona Name]
[Include Thinks, Sees, Feels, Does sections with user-centered insights]
 
### Empathy Map 3: [Persona Name]
[Include Thinks, Sees, Feels, Does sections with user-centered insights]
 
### Empathy Map 4: [Persona Name]
[Include Thinks, Sees, Feels, Does sections with user-centered insights]
 
---
 
## 6. Business Questions
 
### Type 1 - App's Telemetry
 
1. **During the last 30 days, what has been our average response time for quest recommendations?**
   - *Justification:* Monitors app performance and stability over time for developers to check.
2. [Add additional Type 1 question if needed]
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
10. [Add additional Type 3 question if needed]
---
 
### Type 4 - Benefits from Data
 
11. Which neighborhoods (defined by geographical zones in Bogotá) have the most quest activity, so we can offer partnerships to local businesses there?
    - *Justification:* Identifies high-activity areas for possible business partnerships and monetization strategies. Data source: aggregated quest completion data by location.
12. [Add additional Type 4 question if needed]
---
 
### Type 5 - Mixed
 
13. What characteristics do users classified as "highly active" (defined as: ≥5 completed quests per month) have if they haven't tried a sponsored quest yet, and how should we notify them (email, in-app, push notification)?
    - *Justification:* Combines UX improvement (strategic notification delivery) with data monetization (sponsored quests targeting). Privacy/Ethics: Sponsored content targeting uses only aggregated behavioral data; users can opt out of sponsored content notifications. No third-party data sharing occurs—all data remains within the app.
14. [Add additional Type 5 question here]
---
 
## 7. VD Map
 
> Must display all 14 business questions and their data sources. Sources must be obtainable through the designed solution or must be publicly available.
 
![VD Map](image_link_here)
 
---
 
## 8. Functional Scenarios
 
### Scenario 1: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 2: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 3: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 4: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 5: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 6: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 7: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 8: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 9: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 10: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 11: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
### Scenario 12: [Descriptive Title]
**User Action:** [What the user does]
**System Response:** [How the app responds]
**Execution Context:** [Where and when this happens]
 
---
 
## 9. Quality Scenarios
 
### Quality Scenario 1: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 2: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 3: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 4: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 5: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 6: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 7: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 8: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 9: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 10: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 11: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
### Quality Scenario 12: [Scenario Name]
**Quality Attributes:** [e.g., Accessibility, Performance, Resilience]
**App Status and Context:** [Initial state]
**Changes in Context:** [What changes (user actions, environmental factors)]
**System Reaction:** [How the system responds to maintain quality]
 
---
 
## Business Model and Value Proposition
 
[Add detailed business model and value proposition analysis here]
 
---