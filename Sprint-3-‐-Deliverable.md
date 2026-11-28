# Sprint 3 - App Implementation and Definition
 
---
 
## 1. Sprint 2 feedback

No changes were made in the functionalities of Sprint 2.
 
---
 
## 2. Eventual connectivity design
 
### Scenarios we handle
 
| # | Scenario | What the user sees | Why we handle it |
|---|---|---|---|
| 1 | No internet when opening the app | Home and Map show the last saved quests with an "Offline · showing saved data" notice. Log in and Sign up show "No internet connection" right away. | The user can still use the app with saved data, and does not wait for a request that is going to fail. |
| 2 | Connection lost while using a feature | Measurements are saved on the phone and not lost. The screen keeps working with its saved data. | Measuring performance must never break the app or block the user. |
| 3 | The request fails even though the phone says it is online | Home and Map still show the last saved quests with the "Offline · showing saved data" notice. If nothing was saved yet, they show an error message. | An unstable connection should not leave the screen empty when we already have data. |
| 4 | Connection comes back | The Map reloads by itself and the saved data notice goes away. Pending measurements are uploaded in the background. | The user does not have to refresh by hand, and nothing is lost. |
| 5 | The user leaves the app with measurements waiting | If there is a connection and a session, the waiting measurements are sent in the background. If not, they stay saved on the phone. Nothing changes on screen. | Leaving the app is a good moment to send them because the user is not waiting for anything. |
| 6 | No internet when opening Activity Insights | The last saved report appears with the notice "You're offline. Showing the analysis saved on [date]". If nothing was saved yet, it says that the report will load when there is internet. | The user can still read the analysis, and the screen never stays loading forever. |
| 7 | Slow internet | After 5 seconds the screen shows "Slow connection. Showing the saved analysis while the new one loads..." and keeps the saved report on screen. | The user knows why it is taking long and is not left with a loading screen. |
| 8 | Connection comes back on Activity Insights | The offline notice disappears and the report updates by itself. | The user does not have to refresh by hand. |
| 9 | The app is opened without internet | Nothing changes on screen. The open is saved on the phone and sent to Supabase when the connection returns. | BQ9 needs to know when each user opened the app, and that data must not be lost. |
| 10 | Opening the BQ7 analytics screen with or without internet | Since Sprint 4, the screen requests the latest report from Supabase. If the request fails, it shows the last saved report, if available, with an offline notice. It refreshes when connectivity returns. | The team can consult updated category usage statistics and retain the last available report offline. |
| 11 | No internet when requesting Mystery Quest recommendations | The app displays the last available recommendations from the cache, if they exist, instead of leaving the user without results. | Recent recommendations remain available when the connection is unstable or unavailable. |
| 12 | The user opens Home without internet or restarts the app | Home filters are restored from DataStore, including the previously selected energy level and radius. | User preferences are stored locally, so they do not need to be downloaded again every time the app opens. |
| 13 | The user searches or changes categories in Explore | Search and category filtering are performed on the events and quests already available in the screen, without requiring a new request for each filter change. | Filtering locally avoids unnecessary network requests and keeps the interaction responsive. |
| 14 | No internet while doing a quest | Starting, checking a step or giving up still works. The step shows "Done · pending sync" and the screen shows "Pending sync · it will be sent when you're online". | Quests happen outside (parks, Monserrate) where signal is weak. Progress must not be lost. |
| 15 | Connection comes back with quest actions waiting | My Quests reloads by itself and the offline notice goes away. The pending actions are sent in the same order they were made, and the "pending sync" labels go away. A quest finished offline moves to "Completed quests" in Profile. | The server needs the actions in order (a quest must be started before its steps are checked), and the user does not have to refresh by hand. |
| 16 | No internet when opening the BQ8 drop-off report | The last saved report appears with "Offline · saved copy from HH:mm". If nothing was saved, it shows "We couldn't load the funnel" with "Try again". | The team can still read the analysis offline. |
| 17 | No internet when opening the BQ2 step response screen | It shows "We couldn't load the step times" with a "Try again" button. | The averages are calculated on the server, so the screen says it clearly instead of loading forever. |
| 18 | No internet when opening BQ13 | The last saved BQ13 result is displayed from the local cache. | The user can still see the latest available sponsored quest opportunity without an active connection. |
| 19 | Connection comes back on BQ13 | The result updates by itself with the new information from Supabase. | The user does not have to refresh by hand. |
| 20 | No internet when opening Business Insights (BQ12) | The saved report appears with its date. If none exists, the screen asks the user to connect. | Business users can consult previous results after restarting the app. |
| 21 | A BQ12 request fails while the device reports online | The saved report stays visible with an error and a retry option. | An unstable connection should not erase useful results. |
| 22 | Connection returns on Business Insights | The visible screen refreshes automatically from Supabase. | The user receives updated rankings without refreshing manually. |
 
### How the app behaves in each scenario
 
#### Scenario 1 - No internet when opening the app
- Description of the situation. The device is in airplane mode and the user opens Home, the Map, Log in or Sign up.
- App behavior. Home and Map read the last saved quests from Room and show the "Offline - showing saved data" notice. Log in and Sign up check the connection before sending and show "No internet connection" immediately, without calling the server.

#### Scenario 2 - Connection lost while using a feature
- Description of the situation. The user opens Home without internet, so the load time is measured while offline.
- App behavior. The measurement is saved in the Room table `telemetry_events`. It is not sent while there is no connection or no session, and it stays saved until it can be sent.

#### Scenario 3 - The request fails even though the phone says it is online
- Description of the situation. The phone has a network but the request to Supabase fails or times out (weak signal, unstable Wi-Fi).
- App behavior. If Room has saved quests, it shows them with the "Offline - showing saved data" notice. If Room is empty, it shows the error message.

#### Scenario 4 - Connection comes back
- Description of the situation. The user had the Map open in airplane mode and turns the connection back on.
- App behavior. When the connection status changes to online, it calls `refresh()` and asks again for location, quests and places. The saved data notice disappears when the new data arrives. At the same time, the telemetry queue uploads the pending measurements to Supabase.

#### Scenario 5 - The user leaves the app with measurements waiting
- Description of the situation. The user opened Home a few times and then sends the app to the background.
- App behavior. The pending measurements are sent in batches of 50 on a background thread, only if there is a connection and a session. Otherwise they stay in Room until the connection returns.

#### Scenario 6 - No internet when opening Activity Insights

* Description of the situation: The iPhone is in airplane mode and the user opens Profile → Activity insights.
* App behavior: `NetworkMonitor` (NWPathMonitor) reports that there is no connection, so the app does not call Supabase. The screen shows the report kept in the cache (NSCache) or, if the app was closed, the one saved in a file on the phone, together with the offline notice and the date of that report. If there is no saved report yet, it shows a message saying that the analysis will load when the internet returns.

#### Scenario 7 - Slow internet

* Description of the situation: The phone has a connection, but Supabase takes a long time to answer (weak signal). We tested it with Network Link Conditioner.
* App behavior: The saved report stays on screen while the new one loads. If the answer takes more than 5 seconds, the screen shows "Slow connection. Showing the saved analysis while the new one loads...". If the request fails, it shows "Could not update the analysis. Pull down to try again." and keeps the saved report.

#### Scenario 8 - Connection comes back on Activity Insights

* Description of the situation: The user had Activity Insights open in airplane mode and turns the connection back on.
* App behavior: `NetworkMonitor` publishes the change and the ViewModel calls `loadFromNetwork()` by itself. When the new report arrives, the notice disappears and the report is saved again in the cache and in the file.

#### Scenario 9 - The app is opened without internet

* Description of the situation: A logged-in user opens Wandr in airplane mode.
* App behavior: `AppOpenTracker` cannot call `touch_last_opened`, so it saves a pending flag in UserDefaults. When `NetworkMonitor` reports that the connection is back, `RootView` calls `sendPendingOpen()` and the open is saved in `users.last_opened_at`.
 
#### Scenario 10 - Opening the BQ7 analytics screen with or without internet

- Description of the situation. A team member opens the internal analytics screen for low-use quest categories while the device is online or offline.
- App behavior. Since Sprint 4, the app uses a network-first strategy to request the latest global category usage report from Supabase for the authorized demonstration account. The report covers the last 4 complete weeks. If the request fails, the screen displays the last saved report with an offline notice, if available. Otherwise, it shows an error with a retry option. The report refreshes when connectivity returns, and manual refresh requests fresh data without waiting for the cache to expire. The local cache is not yet isolated by account.

#### Scenario 11 - The user requests Mystery Quest recommendations without an available connection

- Description of the situation. The user requests Mystery Quest recommendations while offline or while the connection to Supabase is unavailable.
- App behavior. The app checks the recommendations cache using the selected energy level and radius. If a valid cached result exists, it displays those recommendations instead of making a network request. If the cache has expired, the app can reuse the last available recommendations as a fallback.

#### Scenario 12 - The user closes and reopens the app after changing Home filters

- Description of the situation. The user changes the energy level or search radius in Home, closes the app and opens it again later.
- App behavior. `HomePreferencesRepository` reads the saved values from Preferences DataStore through a `Flow`. `HomeViewModel` restores the previously selected energy level and radius before loading nearby quests. If the user has never changed the filters, the default values are used: `balanced` energy and a 3 km radius.

#### Scenario 13 - The user searches or changes categories in Explore

- Description of the situation. The user types a search query or selects a different category while browsing events and quests in Explore.
- App behavior. `ExploreViewModel` observes the search query and selected category using Kotlin Flow. Search input is debounced for 300 milliseconds, and filtering runs on `Dispatchers.Default` using the events and quests already available. The filtered results are exposed through `ExploreUiState` and displayed by the screen. No new network request is needed for each search or category change.

#### Scenario 14 - No internet while doing a quest
 
- Description of the situation. The user is doing a quest in airplane mode and checks a step (with or without photo), starts a quest or gives up.
- App behavior. `QuestRepository` sees there is no connection (or there are older actions waiting) and saves the action in the Room table `pending_quest_actions`. The change is applied right away in Room, so the screen updates at once. If the step has a photo, the JPEG is saved in the app's private folder (`filesDir/pending_photos`). Then it schedules `QuestSyncWorker` with WorkManager.
<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario14_before.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario14_pending_sync.jpg?raw=true" width="230">
 
#### Scenario 15 - Connection comes back with quest actions waiting
 
- Description of the situation. The user turns the connection back on after doing steps offline.
- App behavior. `ActiveQuestViewModel` listens to the connection status and reloads My Quests when it changes to online, so the offline notice goes away. WorkManager runs `QuestSyncWorker` only when there is a network (`NetworkType.CONNECTED`). `syncPending()` sends the actions one by one, oldest first, under a `Mutex`. If an action fails because of the network, the worker retries with exponential backoff, up to 8 attempts. If the server answers "Quest is not in progress", the action is treated as done. Sent actions and their photos are deleted from the phone. When the last step of a quest is sent, the server marks it as completed, so it leaves My Quests and appears in "Completed quests" in Profile.
<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario15_offline_all_steps.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario15_my_quests_offline.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario15_my_quests_reconnected.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario15_completed_after_sync.jpg?raw=true" width="230">
 
#### Scenario 16 - No internet when opening the BQ8 drop-off report
 
- Description of the situation. A team member opens Profile → Developer view → BQ8 in airplane mode.
- App behavior. `AnalyticsRepository` first reads the report saved in `filesDir/bq8_dropoff_report.json`. If it is less than 30 minutes old it is shown without calling Supabase. If it is older, it tries the network, and when that fails it shows the saved copy with the "Offline · saved copy from HH:mm" badge.
<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario17_bq8_offline.jpg?raw=true" width="230">
In the recording the saved copy was less than 30 minutes old, so it was shown directly with "Updated at 23:15", without calling Supabase.
 
#### Scenario 17 - No internet when opening the BQ2 step response screen
 
- Description of the situation. A team member opens the BQ2 screen without internet.
- App behavior. The call to the `get_step_response_time` function fails, and the screen shows the error state with a "Try again" button that repeats the request.
<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario18_bq2_saved_offline.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/s3_scenario18_bq2_reconnected.jpg?raw=true" width="230">
 
Since Sprint 4 the screen shows the last saved report with its date and reloads when the connection returns.
 
#### Scenario 18 - No internet when opening the Sponsored Quest Opportunity (BQ13)
 
- Description of the situation. The user opens BQ13 while the device has no internet connection.
- App behavior. The app first checks the in-memory `NSCache`. If no result is available, it checks `UserDefaults` and displays the last saved BQ13 result.
#### Scenario 19 - Connection comes back while viewing the Sponsored Quest Opportunity (BQ13)
 
- Description of the situation. The user is viewing BQ13 while offline and the connection is restored.
- App behavior. `NWPathMonitor` detects the connection change and BQ13 automatically requests updated information from Supabase. The new result is displayed and saved again in `NSCache` and `UserDefaults`.
#### Scenario 20 - No internet when opening Business Insights (BQ12)
 
- Description of the situation. A signed-in user opens Profile → Business Insights offline.
- App behavior. The screen reads the account's report from NSCache or SwiftData and shows its date. Without a saved report, it asks the user to connect. Business activation requires internet.
#### Scenario 21 - A BQ12 request fails while online
 
- Description of the situation. NetworkMonitor reports a connection, but Supabase cannot be reached.
- App behavior. The saved report remains visible with an error. The user can retry with Refresh report.
#### Scenario 22 - Connection returns on Business Insights
 
- Description of the situation. Connectivity returns while the report screen is visible.
- App behavior. NetworkMonitor triggers a fresh request. The result replaces the cached and saved report. If a request is still running, one retry waits for it to finish.

### Diagrams

1. Telemetry queue (eventual connectivity, local storage and multi-threading):

```mermaid
flowchart LR
    A[Home measures load time] -->|record, IO thread| B[(Room: telemetry_events)]
    B -->|20 or more pending| C[flush]
    D[Connection comes back] --> C
    E[App goes to background] --> C
    C -->|online and signed in| F[Supabase: batches of 50]
    F -->|sent| G[Delete sent rows from Room]
    C -->|offline| B
```

2. Activity Insights: cache, local storage, multi-threading and eventual connectivity

```mermaid
flowchart LR
    A[User opens Activity insights] --> B{NSCache has a report<br/>from the last 5 min?}
    B -- yes --> C[Show cached report]
    B -- no --> D{File saved<br/>on the phone?}
    D -- yes --> E[Show saved report]
    D -- no --> F[Empty screen with message]
    E --> G{Internet?}
    F --> G
    G -- no --> H[Offline notice<br/>with report date]
    G -- yes --> I[3 Supabase requests at the same time<br/>async let]
    I -- more than 5 s --> J[Slow connection notice]
    I --> K[Calculate report<br/>DispatchQueue.global]
    K --> L[Save file + NSCache<br/>update screen on main thread]
    H -- connection comes back --> I
```

3. Offline quest actions (eventual connectivity, local storage and multi-threading):

```mermaid
flowchart LR
    A[User starts, checks a step or gives up] --> B{Online and<br/>nothing waiting?}
    B -- yes --> C[Send to Supabase]
    C -- network error --> D
    B -- no --> D[(Room: pending_quest_actions<br/>photo in filesDir)]
    D --> E[Apply change in Room<br/>screen shows pending sync]
    D --> F[WorkManager: QuestSyncWorker<br/>runs when there is network]
    F --> G[Send actions in order<br/>Mutex]
    G -- sent --> H[Delete action and photo<br/>refresh quests]
    G -- network error --> I[Retry with backoff<br/>max 8 attempts]
    I --> F
```

4. Sponsored Quest Opportunity: cache, local storage and eventual connectivity

```mermaid
flowchart LR
    A[Sponsored Quest Opportunity] --> B{NSCache has result?}
    B -- yes --> C[Show cached result]
    B -- no --> D{UserDefaults has result?}
    D -- yes --> E[Show saved result]
    D -- no --> F[Request data from Supabase]
    C --> G[Request fresh data from Supabase]
    E --> G
    G --> H[Update screen]
    H --> I[Save to NSCache]
    I --> J[Save to UserDefaults]
```

5. Business Insights (BQ12): caching, storage and reconnection

```mermaid
flowchart LR
    A[Open Business Insights] --> B[Read account report from NSCache or SwiftData]
    B --> C{Online?}
    C -- no --> D[Show saved report and date or no-data notice]
    C -- yes --> E{Report under 5 minutes old?}
    E -- yes --> F[Show cached report]
    E -- no --> G[Check business access and fetch from Supabase]
    D -- reconnect while visible --> G
    F -- manual refresh --> G
    G -- no business access --> K[Show activation form]
    G -- success --> H[Decode in detached task]
    H --> I[Save report and update UI on MainActor]
    G -- network failure --> J[Keep saved report and show error]
```

---

## 3. Features and design details
 
### Features delivered in this sprint
 
Includes the features that we already had in Sprint 2.

> Android 

| # | Feature | Sprint it was built | Owner | Strategies used |
|---|---|---|---|---|
| 1 | Map view | Sprint 2 | Juan David | Eventual connectivity, local storage, caching |
| 2 | Log in and Sign up | Sprint 2 | Juan David and Manuela | Eventual connectivity |
| 3 | Telemetry queue and BQ1 load time screen | Sprint 3 | Juan David | Local storage, multi-threading, eventual connectivity |
| 4 | Internal analytics screen for low-use categories (BQ7) | Sprint 3 (updated in Sprint 4) | Sharik Galviz | Local storage, caching, background data processing, eventual connectivity |
| 5 | Mystery Quest recommendations cache | Sprint 3 | Sharik Galviz | Caching, eventual connectivity |
| 6 | Save Home filters with DataStore | Sprint 3 | Sharik Galviz | Local storage, reactive data streams |
| 7 | Explore search and category filtering | Sprint 3 | Sharik Galviz | Multi-threading, debouncing |
| 8 | Home / Discovery view | Sprint 2 | Sharik Galviz | MVVM, Repository, Facade, Strategy (NetworkFirst / CacheOnly), Observer |
| 9 | Mystery Quest filters (Energy level & Radius) | Sprint 2 | Sharik Galviz | MVVM, Strategy, Observer |
| 10 | Explore / Discover view | Sprint 2 | Sharik Galviz | MVVM, Repository, Facade, Observer |
| 11 | Bottom tab navigation | Sprint 2 | Sharik Galviz | MVVM, Observer |
| 12 | Main navigation integration | Sprint 2 | Sharik Galviz | MVVM, Dependency Injection, Observer |
| 13 | Active Quest and My Quests: objectives, proof photo and give up | Sprint 2 | Manuela Galarza | Eventual connectivity, local storage, multi-threading |
| 14 | Quest drop-off report (BQ8) | Sprint 2 | Manuela Galarza | Caching, local storage |
| 15 | Step response time screen (BQ2) | Sprint 3 | Manuela Galarza | Eventual connectivity |
| 16 | Offline quest actions with background sync | Sprint 3 | Manuela Galarza | Eventual connectivity, local storage, multi-threading |
| 17 | Completed quests list in Profile | Sprint 3 | Manuela Galarza | Local storage |
| 18 | See all quests button in Explore | Sprint 3 | Manuela Galarza | — |
| 19 | Open quest details from the map pins and profile shortcut in Home | Sprint 3 | Manuela Galarza | — |
| 20 | Quest details: show why a quest can't be started and mark completed quests | Sprint 3 | Manuela Galarza | — |
| 21 | Clear message in Sign up when the email already has an account | Sprint 3 | Manuela Galarza | — |


> iOS

| # | Feature | Sprint it was built | Owner | Strategies used |
|---|---|---|---|---|
| 1 | Profile: streak, level, weekly quests and achievements | Sprint 2 | Catalina | — |
| 2 | Active quest: objectives, proof photo, arrival detection and give up | Sprint 2 | Catalina | — |
| 3 | Log in, Sign up with email code and Log out | Sprint 3 | Catalina | — |
| 4 | Activity Insights (BQ9) | Sprint 3 | Catalina | Multi-threading, local storage, caching, eventual connectivity |
| 5 | App open tracking | Sprint 3 | Catalina | Local storage, eventual connectivity |
| 6 | About you form and profile completion card | Sprint 3 | Catalina | Eventual connectivity |
| 7 | Home / Discovery navigation, filters & quest and events details| Sprint 2 | Manuela Ragua| MVVM, Repository |
| 8 | Personalized Quest Recommendations (BQ5) | Sprint 2 | Manuela Ragua | MVVM, Repository, Strategy |
| 9 | Sponsored Quest Opportunity (BQ13) | Sprint 3 | Manuela Ragua| Local storage, caching, eventual connectivity |
| 10 | Sponsored Quest Opportunity Notifications | Sprint 3 | Manuela Ragua| Local storage, caching |
| 11 | Business Insights (BQ12) with business code activation and category rankings | Sprint 3 | Daniel Reales | Multi-threading, local storage, caching, eventual connectivity |
| 12 | Quest review screen after completion | Sprint 2 | Daniel Reales | MVVM, Observer |
| 13 | Quest review backend integration | Sprint 2 | Daniel Reales | Supabase RPC, server validation |
| 14 | Map with filters, nearby quests and neighborhood activity rankings (BQ11) | Sprint 2 | Daniel Reales | MVVM, Facade, GPS fallback |
| 15 | Shared tab navigation | Sprint 2 | Catalina Villacris, Manuela Ragua and Daniel Reales | SwiftUI tab navigation |

 
### Business Questions for this sprint
 
| BQ | Made by | Type | Brief rationale |
|---|---|---|---|
| BQ1: What is the average time Home takes to show the nearby quests? | Juan David | Type 1 | It measures what the user waits for when the app opens, including the GPS. It also separates data from the network and data from the cache, to see how much the cache helps. |
| BQ2: Which quest step has the highest average response time? | Manuela Galarza | Type 1 | It measures how long the app takes to answer when the user checks a step, including the photo upload. Each check is saved as a `quest_step_response` measurement with the quest, the step and if it had a photo. The screen shows the slowest step first, so we know which step makes users wait the most. |
| BQ9: What do users who haven't opened the app in the last 2 weeks have in common? | Catalina | Type 3 | It analyzes a group of users, inactive ones, to understand how the app is used and where it fails to keep people. It compares them with active users by age range, occupation, notifications and quest history. In our data, inactive users complete fewer quests and turn off notifications more often |
| BQ7: Which quest categories are used the least? | Sharik Galviz | Type 3 | It identifies categories selected fewer than 3 times per week on average over the last 4 complete weeks. The weekly breakdown helps identify categories with consistently low usage and supports decisions about the quest offering. |
| BQ13: What characteristics do highly active users (5+ completed quests per month) who have not tried a sponsored quest have, and how should we notify them? | Manuela Ragua| Type 3 | It identifies highly active users who have not tried sponsored quests and provides them with a targeted sponsored quest opportunity notification. |
| BQ12: Which quest categories are most promising for sponsored quests based on user engagement? | Daniel Reales | Type 4 | Ranks categories by completed quests, then unique participants, over the last 30 days. Ties share a rank. The results guide sponsorship opportunities without predicting revenue. |
 
### Eventual connectivity strategies
 
| Feature | Strategy | Why it makes sense here |
|---|---|---|
| Telemetry | Save while offline, send when the connection returns or the app goes to the background | Measurements must not be lost and must not block the user. |
| Map | Reload by itself when the connection returns | The user sees fresh data without refreshing by hand. |
| Log in and Sign up | Check the connection before sending | The user gets "No internet connection" at once, instead of waiting for the request to fail. |
| Activity Insights | Cache then network: show the cached or saved report first, then update it from Supabase. Reload by itself when the connection returns | The user always sees an analysis, even offline, and gets the new one without refreshing by hand. |
| App open tracking | Save while offline, send when the connection returns | If the open is lost, BQ9 would count an active user as inactive. |
| About you | Check the connection before saving | The user gets "You're offline. Your answers were not saved" right away, instead of thinking the answers were saved. |
| Internal analytics (BQ7) | Since Sprint 4: network-first with local cache fallback, manual refresh and automatic refresh on reconnection | The team needs current global category usage statistics. The saved report remains available when the connection is unstable or unavailable. |
| Mystery Quest recommendations | Use the last available recommendations as a fallback when the connection is unavailable | The user can still see previously obtained recommendations instead of an empty screen. The fallback is limited to recommendations available in the in-memory cache. |
| Active Quest and My Quests | Save while offline in a queue, send in order with WorkManager when the connection returns. My Quests reloads by itself when the connection returns | Quests happen where the signal is weak. The user keeps playing, nothing is lost and the offline notice goes away without refreshing by hand. |
| Quest drop-off report (BQ8) | Cache then network, with the saved copy as fallback | The report can be read offline, with the time of the saved copy. |
| Step response time (BQ2) | Show an error with "Try again" | The averages only exist on the server, so the user is told why it can't load. |
| Sponsored Quest Opportunity (BQ13) | Show the last available result from the local cache when offline, then refresh automatically when the connection returns | The user can still see the latest sponsored quest opportunity without internet and receives updated information automatically when connectivity is restored. |
| Business Insights (BQ12) | Show saved results offline and refresh when connectivity returns while the screen is visible | The report stays available with its date. Activation requires a successful backend response. |
 
### Local storage strategies
 
| Feature | Strategy | What we store | Why it makes sense here |
|---|---|---|---|
| Telemetry | Room table `telemetry_events` | One row per measurement: name, duration, success, metadata (JSON) and time | Measurements wait on the phone until they can be sent. The migration only creates the table, so the cache is not deleted when the app updates. |
| Activity Insights | JSON file in the Documents folder (FileManager) | The last BQ9 report: totals, most common values, percentages and date | The report can be shown without internet and after closing the app. A file fits because it is one structured object that is read and written whole. |
| App open tracking | UserDefaults (key `pendingAppOpen`) | A true/false flag that says an app open is waiting to be sent | It is a small value, so a key-value store is enough, and it survives if the app is closed before the connection returns. |
| Internal analytics (BQ7) | Local JSON file (`bq7_low_use_categories.json`) | The last successfully retrieved BQ7 report and its save timestamp | The report remains available offline and after restarting the app. Since Sprint 4, the saved copy is replaced when fresh data is successfully retrieved from Supabase. |
| Home filters | Preferences DataStore (`home_preferences`) | The selected energy level (`energy_level`) and search radius (`radius_km`) | User preferences persist across app restarts, so users do not have to configure their filters every time they open Home. |
| Active Quest | Room table `pending_quest_actions` | One row per action: type (start, complete, abandon), quest, step, photo file name, time and attempts | Actions wait on the phone in order until they can be sent, even if the app is closed. |
| Active Quest | Private folder `filesDir/pending_photos` | The JPEG of each proof photo waiting to be uploaded | Photos are vital data, so they never go to the public folder by themselves. We check there are 5 MB free before writing. |
| Quest drop-off report (BQ8) | JSON file `filesDir/bq8_dropoff_report.json` | The last report and the time it was saved | It is one object read and written whole. It is written to a temporary file first and then renamed, so it is never left half written. |
| Completed quests in Profile | Room table `quest_completions` (status `completed`) | Title, points and date of each completed quest | The list can be read offline, and quest details use it to mark a quest as already completed. |
| Sponsored Quest Opportunity | UserDefaults | The last BQ13 active-user result | The result can be recovered after restarting the app and used as an offline fallback. |
| Business Insights (BQ12) | SwiftData with one `SavedBusinessReport` per account | Category totals, reporting period, generation date and save date | Reports survive app restarts. Logout clears saved data, and denied access removes the account report. |
 
### Multi-threading strategies
 
| Feature | Strategy | What runs off the main thread | Why it makes sense here |
|---|---|---|---|
| Telemetry | Kotlin coroutines on `Dispatchers.IO`, launched in the application scope, with a `Mutex` | Saving each measurement in Room and uploading the pending ones in batches of 50 | `record` does not wait, so measuring never slows the screen. The `Mutex` stops two uploads from sending the same rows twice. The application scope lets the upload finish even if the user leaves the screen. |
| Activity Insights | Swift `async let` for the requests and GCD (`DispatchQueue.global(qos: .userInitiated)`) for the calculation, then `DispatchQueue.main` to update the UI | The 3 Supabase requests (profiles, last opens, quest history) run at the same time. Combining all users into the report and saving the file run in a background thread | The 3 requests do not depend on each other, so running them together makes the screen load faster. The calculation goes through every user, so doing it off the main thread keeps the screen from freezing. |
| Explore search and category filtering | Kotlin Flow, `debounce(300)` and `Dispatchers.Default` | Search-query and category filtering over the events and quests already available in the screen | Debouncing avoids filtering after every keystroke, while running the filtering work on a background dispatcher keeps the UI responsive. |
| Active Quest: proof photo | Coroutine on `Dispatchers.Default` | Compressing the photo to JPEG | Compressing on the main thread froze the screen for a moment. |
| Active Quest: offline sync | WorkManager `CoroutineWorker` with a `Mutex` | Sending the pending actions to Supabase | It runs even if the user leaves the app, only with network, and the `Mutex` stops two syncs from sending the same action twice. |
| Business Insights (BQ12) | `async/await` requests and `Task.detached` for JSON decoding | Report decoding runs off MainActor. Network requests suspend while waiting | The UI stays responsive. Small SwiftData operations and UI updates use MainActor. Late responses after logout or account changes are discarded. |
 
### Caching strategies
 
| Feature | Strategy | What we cache | Why it makes sense here |
|---|---|---|---|
| Home and Map: nearby quests | Room as the single source of truth, with `FetchStrategy` | Nearby quests and their tags | The screen always reads from Room, so it shows the same with or without internet. The result tells if the data is saved, and BQ1 stores it as `from_cache`. |
| Activity Insights | NSCache in memory, valid for 5 minutes | The last BQ9 report | When the user goes back to the screen, the report appears at once and Supabase is not called again while it is still fresh. NSCache frees memory by itself if iOS needs it. |
| Internal analytics (BQ7) | Since Sprint 4: network-first with an in-memory copy and local JSON file as fallback | The last report, including total starts, weekly averages, weekly breakdowns and the save timestamp | Opening or refreshing the screen requests fresh data from Supabase instead of reusing a report for 30 minutes. The saved report is used if the request fails. The cache is not yet isolated by account. |
| Mystery Quest recommendations | In-memory cache with a 10-minute validity period | Recommendations associated with the selected energy level and radius | Reusing valid results avoids repeated requests for the same filters. If the cache expires or the connection is unavailable, the app can use the last available recommendations as a fallback. |
| Quest drop-off report (BQ8) | Memory copy + JSON file, valid for 30 minutes | The last BQ8 report | Going back to the screen does not call Supabase again while it is fresh. The memory copy is skipped if the phone is low on memory. |
| Sponsored Quest Opportunity (BQ13) | NSCache | The active user and sponsored quest result | The cached result can be displayed immediately while the app obtains fresh information from Supabase. NSCache provides a fast in-memory fallback and can be cleared automatically by iOS when memory is needed. |
| Business Insights (BQ12) | NSCache keyed by account, valid for 5 minutes | The last category engagement report | Reopening avoids repeated requests while the report is fresh. Manual refresh bypasses the cache. |
 
### New features created only to use a strategy
 
| New feature | Strategy it uses | Why we created it |
|---|---|---|
| Telemetry queue | Local storage, multi-threading, eventual connectivity | No Sprint 2 feature measured performance. We needed it to answer BQ1 (and BQ2) and to use these three strategies in a real case. |
| BQ1 load time screen | Eventual connectivity | The app cannot read the telemetry table (security rules), so this internal screen asks the server for the average. Offline it shows "Try again". |
| App open tracking | Local storage, eventual connectivity | No Sprint 2 feature saved when users open the app. We needed it for BQ9, and it uses UserDefaults to keep opens made without internet until they can be sent. |
| Step response time screen (BQ2) | Eventual connectivity | The app cannot read the telemetry table (security rules), so this internal screen asks the server for the averages with `get_step_response_time`. Offline it shows "Try again". |
 
---

Ethics Video: https://www.youtube.com/watch?v=gGY43ym0FUE

[⬅️ Go to Sprint 3](Sprint-3)