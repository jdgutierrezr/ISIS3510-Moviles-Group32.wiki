# Sprint 3 - App Implementation and Definition
 
---
 
## 1. Sprint 2 feedback

Fill only if you made changes in the functionalities of Sprint 2
 
### Changes made after the feedback
 
| Feedback received | Change we made | Where to see it |
|---|---|---|
| TO DO | TO DO | TO DO |
 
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
| 10 | No internet when opening the BQ7 analytics screen | The screen displays the last saved analytics report, if one is available. | The user can still consult the latest available information without needing an internet connection. |
| 11 | No internet when requesting Mystery Quest recommendations | The app displays the last available recommendations from the cache, if they exist, instead of leaving the user without results. | Recent recommendations remain available when the connection is unstable or unavailable. |
| 12 | The user opens Home without internet or restarts the app | Home filters are restored from DataStore, including the previously selected energy level and radius. | User preferences are stored locally, so they do not need to be downloaded again every time the app opens. |
| 13 | The user searches or changes categories in Explore | Search and category filtering are performed on the events and quests already available in the screen, without requiring a new request for each filter change. | Filtering locally avoids unnecessary network requests and keeps the interaction responsive. |
 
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
 
#### Scenario 10 - No internet when opening the BQ7 analytics screen

- Description of the situation. The user opens the internal analytics screen for low-use quest categories while the device has no internet connection.
- App behavior. The screen displays the last BQ7 report saved locally as a JSON file, if one is available. The report contains aggregated category usage information from the last 4 complete weeks. If no report has been saved yet, the screen cannot retrieve new analytics until the connection returns.

#### Scenario 11 - The user requests Mystery Quest recommendations without an available connection

- Description of the situation. The user requests Mystery Quest recommendations while offline or while the connection to Supabase is unavailable.
- App behavior. The app checks the recommendations cache using the selected energy level and radius. If a valid cached result exists, it displays those recommendations instead of making a network request. If the cache has expired, the app can reuse the last available recommendations as a fallback.

#### Scenario 12 - The user closes and reopens the app after changing Home filters

- Description of the situation. The user changes the energy level or search radius in Home, closes the app and opens it again later.
- App behavior. `HomePreferencesRepository` reads the saved values from Preferences DataStore through a `Flow`. `HomeViewModel` restores the previously selected energy level and radius before loading nearby quests. If the user has never changed the filters, the default values are used: `balanced` energy and a 3 km radius.

#### Scenario 13 - The user searches or changes categories in Explore

- Description of the situation. The user types a search query or selects a different category while browsing events and quests in Explore.
- App behavior. `ExploreViewModel` observes the search query and selected category using Kotlin Flow. Search input is debounced for 300 milliseconds, and filtering runs on `Dispatchers.Default` using the events and quests already available. The filtered results are exposed through `ExploreUiState` and displayed by the screen. No new network request is needed for each search or category change.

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
| 4 | Internal analytics screen for low-use categories (BQ7) | Sprint 3 | Sharik Galviz |  Local storage, caching, background data processing |
| 5 | Mystery Quest recommendations cache | Sprint 3 | Sharik Galviz | Caching, eventual connectivity |
| 6 | Save Home filters with DataStore | Sprint 3 | Sharik Galviz | Local storage, reactive data streams |
| 7 | Explore search and category filtering | Sprint 3 | Sharik Galviz | Multi-threading, debouncing |
| 8 | Home / Discovery view | Sprint 2 | Sharik Galviz | MVVM, Repository, Facade, Strategy (NetworkFirst / CacheOnly), Observer |
| 9 | Mystery Quest filters (Energy level & Radius) | Sprint 2 | Sharik Galviz | MVVM, Strategy, Observer |
| 10 | Explore / Discover view | Sprint 2 | Sharik Galviz | MVVM, Repository, Facade, Observer |
| 11 | Bottom tab navigation | Sprint 2 | Sharik Galviz | MVVM, Observer |
| 12 | Main navigation integration | Sprint 2 | Sharik Galviz | MVVM, Dependency Injection, Observer |


> iOS

| # | Feature | Sprint it was built | Owner | Strategies used |
|---|---|---|---|---|
| 1 | Profile: streak, level, weekly quests and achievements | Sprint 2 | Catalina | — |
| 2 | Active quest: objectives, proof photo, arrival detection and give up | Sprint 2 | Catalina | — |
| 3 | Log in, Sign up with email code and Log out | Sprint 3 | Catalina | — |
| 4 | Activity Insights (BQ9) | Sprint 3 | Catalina | Multi-threading, local storage, caching, eventual connectivity |
| 5 | App open tracking | Sprint 3 | Catalina | Local storage, eventual connectivity |
| 6 | About you form and profile completion card | Sprint 3 | Catalina | Eventual connectivity |
 
### Business Questions for this sprint
 
| BQ | Made by | Type | Brief rationale |
|---|---|---|---|
| BQ1: What is the average time Home takes to show the nearby quests? | Juan David | Type 1 | It measures what the user waits for when the app opens, including the GPS. It also separates data from the network and data from the cache, to see how much the cache helps. |
| BQ9: What do users who haven't opened the app in the last 2 weeks have in common? | Catalina | Type 3 | It analyzes a group of users, inactive ones, to understand how the app is used and where it fails to keep people. It compares them with active users by age range, occupation, notifications and quest history. In our data, inactive users complete fewer quests and turn off notifications more often |
| BQ7: Which quest categories are used the least? | Sharik Galviz | Type 3 | It identifies categories selected fewer than 3 times per week on average over the last 4 complete weeks. The weekly breakdown helps identify categories with consistently low usage and supports decisions about the quest offering. |
| TO DO | TO DO | TO DO | TO DO |
 
### Eventual connectivity strategies
 
| Feature | Strategy | Why it makes sense here |
|---|---|---|
| Telemetry | Save while offline, send when the connection returns or the app goes to the background | Measurements must not be lost and must not block the user. |
| Map | Reload by itself when the connection returns | The user sees fresh data without refreshing by hand. |
| Log in and Sign up | Check the connection before sending | The user gets "No internet connection" at once, instead of waiting for the request to fail. |
| Activity Insights | Cache then network: show the cached or saved report first, then update it from Supabase. Reload by itself when the connection returns | The user always sees an analysis, even offline, and gets the new one without refreshing by hand. |
| App open tracking | Save while offline, send when the connection returns | If the open is lost, BQ9 would count an active user as inactive. |
| About you | Check the connection before saving | The user gets "You're offline. Your answers were not saved" right away, instead of thinking the answers were saved. |
| Internal analytics (BQ7) | Show the last locally saved report when offline | The user can still consult the latest available category-usage analysis without an internet connection. A new report requires the necessary data to be available. |
| Mystery Quest recommendations | Use the last available recommendations as a fallback when the connection is unavailable | The user can still see previously obtained recommendations instead of an empty screen. The fallback is limited to recommendations available in the in-memory cache. |
 
### Local storage strategies
 
| Feature | Strategy | What we store | Why it makes sense here |
|---|---|---|---|
| Telemetry | Room table `telemetry_events` | One row per measurement: name, duration, success, metadata (JSON) and time | Measurements wait on the phone until they can be sent. The migration only creates the table, so the cache is not deleted when the app updates. |
| Activity Insights | JSON file in the Documents folder (FileManager) | The last BQ9 report: totals, most common values, percentages and date | The report can be shown without internet and after closing the app. A file fits because it is one structured object that is read and written whole. |
| App open tracking | UserDefaults (key `pendingAppOpen`) | A true/false flag that says an app open is waiting to be sent | It is a small value, so a key-value store is enough, and it survives if the app is closed before the connection returns. |
| Internal analytics (BQ7) | Local JSON file | The last BQ7 report, containing aggregated category usage information | The report can be displayed offline and remains available after closing and reopening the app. |
| Home filters | Preferences DataStore (`home_preferences`) | The selected energy level (`energy_level`) and search radius (`radius_km`) | User preferences persist across app restarts, so users do not have to configure their filters every time they open Home. |
 
### Multi-threading strategies
 
| Feature | Strategy | What runs off the main thread | Why it makes sense here |
|---|---|---|---|
| Telemetry | Kotlin coroutines on `Dispatchers.IO`, launched in the application scope, with a `Mutex` | Saving each measurement in Room and uploading the pending ones in batches of 50 | `record` does not wait, so measuring never slows the screen. The `Mutex` stops two uploads from sending the same rows twice. The application scope lets the upload finish even if the user leaves the screen. |
| Activity Insights | Swift `async let` for the requests and GCD (`DispatchQueue.global(qos: .userInitiated)`) for the calculation, then `DispatchQueue.main` to update the UI | The 3 Supabase requests (profiles, last opens, quest history) run at the same time. Combining all users into the report and saving the file run in a background thread | The 3 requests do not depend on each other, so running them together makes the screen load faster. The calculation goes through every user, so doing it off the main thread keeps the screen from freezing. |
| Explore search and category filtering | Kotlin Flow, `debounce(300)` and `Dispatchers.Default` | Search-query and category filtering over the events and quests already available in the screen | Debouncing avoids filtering after every keystroke, while running the filtering work on a background dispatcher keeps the UI responsive. |
 
### Caching strategies
 
| Feature | Strategy | What we cache | Why it makes sense here |
|---|---|---|---|
| Home and Map: nearby quests | Room as the single source of truth, with `FetchStrategy` | Nearby quests and their tags | The screen always reads from Room, so it shows the same with or without internet. The result tells if the data is saved, and BQ1 stores it as `from_cache`. |
| Activity Insights | NSCache in memory, valid for 5 minutes | The last BQ9 report | When the user goes back to the screen, the report appears at once and Supabase is not called again while it is still fresh. NSCache frees memory by itself if iOS needs it. |
| Mystery Quest recommendations | In-memory cache with a 10-minute validity period | Recommendations associated with the selected energy level and radius | Reusing valid results avoids repeated requests for the same filters. If the cache expires or the connection is unavailable, the app can use the last available recommendations as a fallback. |
 
### New features created only to use a strategy
 
| New feature | Strategy it uses | Why we created it |
|---|---|---|
| Telemetry queue | Local storage, multi-threading, eventual connectivity | No Sprint 2 feature measured performance. We needed it to answer BQ1 (and BQ2) and to use these three strategies in a real case. |
| BQ1 load time screen | Eventual connectivity | The app cannot read the telemetry table (security rules), so this internal screen asks the server for the average. Offline it shows "Try again". |
| App open tracking | Local storage, eventual connectivity | No Sprint 2 feature saved when users open the app. We needed it for BQ9, and it uses UserDefaults to keep opens made without internet until they can be sent. |
 
---

[⬅️ Go to Sprint 3](Sprint-3)