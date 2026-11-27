# Sprint 4 - App Implementation and Definition

---

## 1. Sprint 3 feedback

[TO BE COMPLETED]

Describe any changes, fixes or improvements made to Sprint 2 or Sprint 3 functionalities based on feedback received during the previous oral exam.

### iOS

| Feedback from Sprint 3 | Change implemented in Sprint 4 | Status |
|---|---|---|
| The `Join Quest` button from Home, Explore and Map was not working correctly. | Fixed the navigation/action of the `Join Quest` button so users can access the selected quest from Home, Explore and Map. | Completed |
| The Mystery Quest view was missing. | Implemented the new Mystery Quest view, allowing users to select an energy level and receive a quest recommendation. The view includes loading, error and quest result states. | Completed |
| Featured Quest cards in Explore had inconsistent heights depending on the title length, and longer titles could be cut off. | Standardized the Featured Quest card dimensions and limited quest titles to two lines with a fixed text area to maintain consistent card heights. | Completed |
| Horizontal scrollable elements in Explore could clip their content and visual elements such as shadows or outlines. | Updated the horizontal scroll containers to allow content to extend beyond the scroll area without being clipped. | Completed |
| The notification badge could appear on Home while the notification tray showed no notifications. | Updated notification loading to fetch the latest notifications from Supabase before falling back to local storage, keeping the Home badge and notification tray consistent. | Completed|






### Android

---

## 2. Value Proposition

[TO BE COMPLETED]

Justify that the value proposition of the app is being delivered.

The justification should be based on:

- Implemented features.
- Implemented Business Questions.
- Proposed revenue model.
- Collected data.

### Original Value Proposition vs. Final Implementation

| Aspect | Original proposal | Final implementation |
|---|---|---|
| Value proposition | [TO BE COMPLETED] | [TO BE COMPLETED] |
| User needs | [TO BE COMPLETED] | [TO BE COMPLETED] |
| Main features | [TO BE COMPLETED] | [TO BE COMPLETED] |
| Business Questions | [TO BE COMPLETED] | [TO BE COMPLETED] |
| Revenue model | [TO BE COMPLETED] | [TO BE COMPLETED] |
| Collected data | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 3. Micro-Optimization Strategies

### 3.1 Optimization Selected

[TO BE COMPLETED]

Describe the performance problem identified in the application and explain why it was selected for optimization.

### 3.2 Profiling Scenario

[TO BE COMPLETED]

- Scenario: [TO BE COMPLETED]
- Platform: [TO BE COMPLETED]
- Device: [TO BE COMPLETED]
- Profiling tool: [TO BE COMPLETED]

### 3.3 Before Optimization

[TO BE COMPLETED]

Describe the performance before implementing the optimization.

[PROFILING SCREENSHOT / LOG - TO BE COMPLETED]

### 3.4 Optimization Implemented

[TO BE COMPLETED]

Describe:

- What was changed.
- Why the change should improve performance.
- Which feature or component was affected.

### 3.5 Supporting Code

[TO BE COMPLETED]

Add the relevant code supporting the optimization.

### 3.6 After Optimization

[TO BE COMPLETED]

Describe the performance after implementing the optimization.

[PROFILING SCREENSHOT / LOG - TO BE COMPLETED]

### 3.7 Before vs. After

| Metric | Before | After | Improvement |
|---|---|---|---|
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 4. New Views

Sprint 4 requires one new view per teammate. These views must be different from the views implemented in Sprints 2 and 3.

| Platform | New View | Owner | Description | Design Decisions |
|---|---|---|---|---|
| iOS | Mystery Quest | Manuela Ragua | Allows users to select their current energy level and receive a quest recommendation from Supabase. The view includes loading, error, quest result and retry states. | The view was designed as a separate discovery experience from the regular personalized recommendations. The energy-level selector gives users control over the type of quest, while the random recommendation preserves the mystery aspect. Loading and error states provide clear feedback during the request. |
| iOS | Reengagement Insights (BQ14) | Manuela Ragua | Internal business view that identifies users whose quest activity dropped by around 20–40% and displays personalized sponsored quest recommendations to support re-engagement. | The view separates internal business analysis from the user-facing recommendation flow. The report presents the activity drop, preferred category, recommended sponsored quest and reengagement likelihood in a compact format. It also supports offline access through locally stored data and refreshes automatically when connectivity is restored. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |


[ADD MORE SECTIONS PER NEW VIEW]

---

# 5. Functionalities and Design Details

This section lists, implements and justifies all functionalities and design details implemented for Sprint 4.

The features must explicitly differentiate between functionality implemented in Sprint 2, Sprint 3 and Sprint 4.

---

## 5.a Features Delivered

List all the features that will be delivered in this sprint, including functionality already implemented in Sprint 2 and Sprint 3.

| Feature | Sprint | Platform | Owner | Description |
|---|---|---|---|---|
| Home / Discovery navigation, filters & quest and events details | Sprint 2 | iOS | Manuela Ragua | Main iOS navigation and discovery experience, including filters and access to quest and event details. |
| Personalized Quest Recommendations (BQ5) | Sprint 2 | iOS | Manuela Ragua | Recommends quests based on the user's activity history, excluding completed quests and considering quest categories and ratings. |
| Recommended Quests view | Sprint 2 | iOS | Manuela Ragua | Displays personalized quest recommendations based on the user's previous activity. |
| Shared tab navigation | Sprint 2 | iOS | Manuela Ragua | Shared bottom tab navigation connecting the main iOS sections. |
| Sponsored Quest Opportunity (BQ13) | Sprint 3 | iOS | Manuela Ragua | Identifies highly active users who have not tried sponsored quests and provides a targeted sponsored quest opportunity. |
| Sponsored Quest Opportunity Notifications | Sprint 3 | iOS | Manuela Ragua | Provides targeted notifications for users identified by BQ13, using locally stored and cached information. |
| Reengagement Insights (BQ14) | Sprint 4 | iOS | Manuela Ragua | Internal business view that identifies users whose quest activity dropped by around 20–40% and recommends personalized sponsored quests to re-engage them. |
| Mystery Quest | Sprint 4 | iOS | Manuela Ragua | Allows users to select an energy level and receive a randomly selected quest recommendation from Supabase. |
| [TO BE COMPLETED] | Sprint 2 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | Sprint 2 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | Sprint 3 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | Sprint 3 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | Sprint 4 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | Sprint 4 | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.b Business Questions

The BQs implemented in this sprint must come from the list submitted in the Sprint 1 deliverable.

| BQ | Made by | Type | Brief rationale |
|---|---|---|---|
| BQ14: Which users whose quest activity dropped by around 30% are most likely to re-engage via personalized sponsored quests? | Manuela Ragua | Type 5 | Identifies users whose quest activity has decreased and determines which personalized sponsored quests are the most promising opportunities to re-engage them. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |


---

## 5.c Eventual Connectivity Strategies

Specify the eventual connectivity strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | Where it was used | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | Offline fallback with SwiftData and automatic refresh when connectivity is restored | BQ14 / Reengagement Insights | The report remains available without connectivity while still allowing the data to be updated when the network becomes available. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.d Local Storage Strategies

Specify the local storage strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What is stored | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | SwiftData | Latest ReengagementInsightsReport | The report can be displayed when the device is offline and can be replaced when fresh data is retrieved from Supabase. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.e Multi-threading Strategies

Specify the multi-threading strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What runs asynchronously / off the main thread | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | async/await + Task.detached | The Supabase request is asynchronous and JSON decoding is executed with Task.detached(priority: .utility). | Prevents network and decoding work from blocking the UI and keeps the interface responsive while the report is processed. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.f Caching Strategies

Specify the caching strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What is cached | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | NSCache with 5-minute validity | ReengagementInsightsReport and individual ReengagementRecommendation objects | Avoids unnecessary backend requests when the report is still fresh and allows the report to be displayed quickly. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |