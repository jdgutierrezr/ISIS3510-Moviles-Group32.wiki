# Sprint 2 - App Implementation
 
## 1. Business Questions (BQs)
 
| # | Business Question | Type | Rationale | Implemented By |
|---|---|---|---|---|
| BQ3 | What activities near me match my interests based on my selected energy level right now? | 2 | Delivers personalized recommendations directly in the app by using explicit user input (Likert scale 1-5) combined with location data. | TO DO |
| BQ4 | How is my activity streak evolving compared to previous weeks? | Type 2 – Direct User Experience Improvement | Wandr's value proposition is to help users break out of their routine. Showing users how many quests they completed each week, compared to previous weeks, gives them direct feedback on their progress and reinforces the gamification and reward loop (CAS feature), motivating them to keep exploring. | Catalina Villacris |
| BQ5 | What quest should be recommended to me next, based on my past activity history? | 2 | Provides personalized quest suggestions based on user behavior patterns from completed activities. | TO DO |
| BQ6 | Which of my favorite places or activities are near me right now? | 2 | Displays relevant locations in real-time using explicit distance threshold and user-saved preferences to improve discovery and engagement. | Juan David |
| BQ8 | At which step do users most often abandon a quest without finishing it? | 3 | A step is a phase in the quest flow. Identifying drop-off points helps optimize UX and reduce friction. | TO DO |
| BQ11 | Which neighborhoods, so we can offer partnerships to local businesses there? | 4 | Identifies high-activity areas for possible business partnerships and monetization strategies. | TO DO |
 
---
 
## 2. Analytics Pipeline
 
Deliver a diagram describing the design of the analytics pipeline, showing how data flows from collection to the implemented BQs.
 
TO DO: Insert analytics pipeline diagram (draw.io or similar).
 
**Pipeline description:** TO DO — briefly explain each stage of the pipeline (collection, processing, storage, exposure to BQs).

**BQ4 data flow (Profile / Streak):**
- **Collection:** when a user finishes a quest, the `complete_objective` RPC marks the row in `quest_completions` as `completed` with its `completed_at` time, and updates `current_streak` and `current_xp` in `users`.
- **Storage:** Supabase (PostgreSQL), tables `users`, `quest_completions`, `badges` and `user_badges`.
- **Processing:** the `get_streak_summary()` RPC groups the logged-in user's completed quests by week (last 4 weeks, Bogota time), checks which days of the current week had activity, and marks which badges are unlocked.
- **Exposure:** the iOS Profile / Streak view calls the RPC, shows the weekly chart and compares the current week with the previous one to answer BQ4.
 
---
 
## 3. Architectural Design
 
Provide a complete architecture design of the app. Each team member must contribute to the implementation of one architectural pattern and be responsible for one design pattern. Every diagram must include a rationale — a diagram without one will not be considered valid.
 
### Architecture - Overall System Structure and Components
TO DO: Insert high-level architecture diagram (components, layers, modules).
 
**Rationale:** TO DO
 
### Architecture Design - Component Interaction and Communication
TO DO: Insert diagram(s) showing how main components interact and communicate (e.g., sequence diagrams, component diagrams).
 
**Rationale:** TO DO

#### BQ4 – Profile / Streak (iOS)

```mermaid
flowchart LR
    User((User))

    subgraph iOS["iOS app – MVVM"]
        View[ProfileView]
        VM[ProfileViewModel]
        Service[StreakService]
        DTO[(StreakDTO)]
    end

    subgraph Supabase["Supabase backend"]
        RPC[get_streak_summary RPC]
        subgraph DB["PostgreSQL"]
            Users[(users)]
            QC[(quest_completions)]
            Badges[(badges / user_badges)]
        end
    end

    User -- opens Profile --> View
    View -- observes --> VM
    VM -- asks for data --> Service
    Service -- calls via HTTPS --> RPC
    RPC -- reads --> Users
    RPC -- reads --> QC
    RPC -- reads --> Badges
    RPC -- JSON --> Service
    Service -- decodes into --> DTO
    VM -- holds --> DTO
```

**Rationale:** The iOS side follows MVVM. The view only observes the ViewModel, the ViewModel holds the screen state and the BQ4 comparison logic, and the Service is the only component that knows about Supabase. On the backend, a single RPC function reads the three tables and returns the summary already aggregated, so the phone makes one request instead of several and the Android app can reuse exactly the same calculation. 

### Design Patterns and Tactics

**Rationale:** TO DO

#### MVVM – Profile / Streak (iOS) · Catalina Villacris

```mermaid
classDiagram
    class ProfileView {
        viewModel: ProfileViewModel
        body: View
    }
    class ProfileViewModel {
        profile: StreakDTO?
        isLoading: Bool
        errorMessage: String?
        comparisonMessage: String
        loadStreak()
    }
    class StreakService {
        fetchStreak() StreakDTO
    }
    class StreakDTO {
        userId: String
        stats: UserStats
        streak: StreakInfo
        achievements: [Achievement]
    }
    ProfileView --> ProfileViewModel : observes
    ProfileViewModel --> StreakService : uses
    StreakService --> StreakDTO : returns
    ProfileViewModel --> StreakDTO : holds
```

- **Model:** `StreakDTO` (with `UserStats`, `StreakInfo`, `WeekData` and `Achievement`) defines the shape of the data returned by `get_streak_summary`. It contains no logic.
- **ViewModel:** `ProfileViewModel` loads the data, keeps the screen state (loading, error, data) and contains the BQ4 logic in `comparisonMessage`, which compares the current week with the previous one.
- **View:** `ProfileView` only draws. It reads everything from the ViewModel and updates automatically through `@Published`.
- **Service:** `StreakService` isolates the connection to Supabase.

**Rationale:** MVVM separates what is shown from how it is calculated. This made it possible to test the BQ4 logic without the UI  and to start with mock data and later connect to Supabase by changing only the Service.

---
 
## 4. List of Implemented Features
 
List all features implemented in this sprint and who is responsible for each, per app/platform.
 
| Feature | Description | Platform | Responsible |
|---|---|---|---|
| TO DO | TO DO | TO DO | TO DO |
| TO DO | TO DO | TO DO | TO DO |
| TO DO | TO DO | TO DO | TO DO |
| Profile / Streak view | Shows the current streak, quests completed, points, active days of the current week and badges (unlocked and locked). Includes loading, error and empty states. | iOS | Catalina Villacris |
| Streak trend (BQ4) | Chart of quests completed in each of the last 4 weeks, highlighting the current week, plus a message comparing it with the previous week. | iOS | Catalina Villacris |
| `get_streak_summary` RPC | Supabase function that aggregates the logged-in user's streak, weekly activity and badges for BQ4. Reusable by Android. | Backend (Supabase) | Catalina Villacris |

**Coverage check** at minimum, one functionality per item below must be present:
 
| Requirement | Feature That Covers It | Responsible |
|---|---|---|
| Uses at least one phone sensor | TO DO | TO DO |
| Answers a type 2 business question | Streak trend (BQ4) – iOS | Catalina Villacris |
| Is context-aware | TO DO | TO DO |
| Is a smart feature | TO DO | TO DO |
| Allows user authentication | TO DO | TO DO |
| Uses an external service (non-auth, connected to backend) | TO DO | TO DO |
 
---

[⬅️ Go to Sprint 2](Sprint-2)