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
| 6 | TO DO | TO DO | TO DO |
 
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

#### Scenario 6 - TODO
- Description of the situation. 
- App behavior.
 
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
 
---
 
## 3. Features and design details
 
### Features delivered in this sprint
 
Includes the features that we already had in Sprint 2.

> Android 

| # | Feature | Sprint it was built | Owner | Strategies used |
|---|---|---|---|---|
| 1 | Map view | Sprint 2 | Juan David | Eventual connectivity, local storage, caching |
| 2 | Log in and Sign up | Sprint 2 | Juan David and Manuela | Eventual connectivity |
| 4 | TO DO | Sprint 2 | TO DO | TO DO |
| 3 | Telemetry queue and BQ1 load time screen | Sprint 3 | Juan David | Local storage, multi-threading, eventual connectivity |
| 4 | TO DO | Sprint 3 | TO DO | TO DO |

> iOS

| # | Feature | Sprint it was built | Owner | Strategies used |
|---|---|---|---|---|
| 1 | TO DO | Sprint 3 | TO DO | TO DO |
 
### Business Questions for this sprint
 
| BQ | Made by | Type | Brief rationale |
|---|---|---|---|
| BQ1: What is the average time Home takes to show the nearby quests? | Juan David | Type 1 | It measures what the user waits for when the app opens, including the GPS. It also separates data from the network and data from the cache, to see how much the cache helps. |
| TO DO | TO DO | TO DO | TO DO |
| TO DO | TO DO | TO DO | TO DO |
| TO DO | TO DO | TO DO | TO DO |
 
### Eventual connectivity strategies
 
| Feature | Strategy | Why it makes sense here |
|---|---|---|
| Telemetry | Save while offline, send when the connection returns or the app goes to the background | Measurements must not be lost and must not block the user. |
| Map | Reload by itself when the connection returns | The user sees fresh data without refreshing by hand. |
| Log in and Sign up | Check the connection before sending | The user gets "No internet connection" at once, instead of waiting for the request to fail. |
| TO DO | TO DO | TO DO |
 
### Local storage strategies
 
| Feature | Strategy | What we store | Why it makes sense here |
|---|---|---|---|
| Telemetry | Room table `telemetry_events` | One row per measurement: name, duration, success, metadata (JSON) and time | Measurements wait on the phone until they can be sent. The migration only creates the table, so the cache is not deleted when the app updates. |
| TO DO | TO DO | TO DO | TO DO |
 
### Multi-threading strategies
 
| Feature | Strategy | What runs off the main thread | Why it makes sense here |
|---|---|---|---|
| Telemetry | Kotlin coroutines on `Dispatchers.IO`, launched in the application scope, with a `Mutex` | Saving each measurement in Room and uploading the pending ones in batches of 50 | `record` does not wait, so measuring never slows the screen. The `Mutex` stops two uploads from sending the same rows twice. The application scope lets the upload finish even if the user leaves the screen. |
| TO DO | TO DO | TO DO | TO DO |
 
### Caching strategies
 
| Feature | Strategy | What we cache | Why it makes sense here |
|---|---|---|---|
| Home and Map: nearby quests | Room as the single source of truth, with `FetchStrategy` | Nearby quests and their tags | The screen always reads from Room, so it shows the same with or without internet. The result tells if the data is saved, and BQ1 stores it as `from_cache`. |
| TO DO | TO DO | TO DO | TO DO |
 
### New features created only to use a strategy
 
| New feature | Strategy it uses | Why we created it |
|---|---|---|
| Telemetry queue | Local storage, multi-threading, eventual connectivity | No Sprint 2 feature measured performance. We needed it to answer BQ1 (and BQ2) and to use these three strategies in a real case. |
| BQ1 load time screen | Eventual connectivity | The app cannot read the telemetry table (security rules), so this internal screen asks the server for the average. Offline it shows "Try again". |
| TO DO | TO DO | TO DO |
 
---

[⬅️ Go to Sprint 3](Sprint-3)