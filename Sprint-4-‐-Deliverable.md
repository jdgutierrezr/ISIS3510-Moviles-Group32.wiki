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
| Value proposition | B2C: help people in Bogotá discover nearby plans with less planning effort, using gamified discovery (points, streaks, badges) to motivate them to try new things. B2B: give local businesses a discovery channel and analytics on user interest, discovery patterns and completion rates. | Both sides are delivered. Users find nearby quests and events (Home/Explore, Map, Recommended, Mystery Quest), complete them step by step with photo proof, and are rewarded with XP, levels, streaks and badges (Profile, Photo Journal). Businesses get insights on activation, sponsorship opportunities, inactive users and re-engagement (BQ9, BQ12, BQ13, BQ14). |
| User needs | Less time deciding what to do; motivation to go out and try new places; plans adapted to time, location and interests. | Nearby and personalized quests (BQ5, BQ11), quick random plans by energy level (Mystery Quest), weekly streak feedback (BQ4) and a personal record of the places documented with photos (Photo Journal). |
| Main features | Nearby quests and events, map, quest flow with objectives, rewards and streaks, profile, business analytics. | Sprint 2: Home/Explore, Map, Active quest with objectives, arrival detection and photo proof, Profile/Streak, Recommended quests. Sprint 3: sign up/log in, profile photo, About you, BQ9 insights, BQ12 and BQ13 business views, telemetry. Sprint 4: Mystery Quest, Re-engagement insights (BQ14), Photo Journal and the other teammates' Sprint 4 features. |
| Business Questions | 14 BQs across types 1 to 5 (telemetry, user-facing, feature analytics, business, and business opportunities). | BQ4, BQ5 and BQ11 (Sprint 2); BQ1, BQ9, BQ12 and BQ13 (Sprint 3); BQ14 and the photo proof BQ (Sprint 4); plus the Android BQs. They cover the user-facing gamification loop and the analytics sold to businesses. |
| Revenue model | Sponsored quests and placement for businesses, a B2B analytics dashboard, and premium features for users. | Sponsored quests are already modelled (BQ12, BQ13, BQ14 find the businesses and users to target). The share of quests with photo proof (Photo Journal) is the evidence of *verified* visits that supports charging businesses per engagement. Business insights are the base of the B2B dashboard. |
| Collected data | Location, interests, quest activity, completions, ratings. | GPS location (used live, not stored), interests and energy level, quest completions and objective completions, photo proofs, ratings and reviews, app opens and load times (telemetry), streaks, XP and badges. |

**iOS: Daniel Reales**

My Stats gives users a record of the quests they finish and the places they explore. It uses quest completion history to show progress and help users recognize their exploration habits. BQ7 contributes to the discovery experience by showing the Wandr team which place categories average fewer than three quest starts per week across the previous four complete weeks. The weekly counts help the team decide whether to give an overlooked category more visibility or review the quests available in it. Those decisions can help explorers find a wider variety of nearby plans.

---

## 3. Micro-Optimization Strategies

### 3.1 Optimization Selected

[TO BE COMPLETED]

Describe the performance problem identified in the application and explain why it was selected for optimization.

* **iOS – Catalina Villacris**

When a user uploads a photo (photo proof of a quest step, or profile photo), the app compressed it with `UIImage(data:)!.jpegData(compressionQuality:)`. `ActiveQuestService` and `ProfilePhotoService` run on the main actor (the project's default isolation), so the image was fully decoded and re-encoded **on the main thread**, at its original resolution. This blocks the UI while the user is interacting with the screen, and uploads a file much bigger than needed (the avatar is shown at most at ~300 pt). It was selected because it is in the core flow of the app (completing a quest) and in the profile.

**iOS: Daniel Reales**

My Stats walked the same completion history several times to count places, categories, activity periods and monthly totals. Reopening the view with a long history could trigger that work again after a refresh. We optimized the aggregation because its CPU cost grows with the amount of history.

### 3.2 Profiling Scenario

[TO BE COMPLETED]

- Scenario: [TO BE COMPLETED]
- Platform: [TO BE COMPLETED]
- Device: [TO BE COMPLETED]
- Profiling tool: [TO BE COMPLETED]

* **iOS – Catalina Villacris**

- **Scenario:** change the profile photo using the same photo taken with the iPhone camera (1467 KB), once with the old code and once with the new one. The quest photo proof uses the same function (`ImageDownsampler.compressForUpload`), with 1600 px instead of 800 px.
- **Platform:** iOS
- **Device:** iPhone 17, iOS 27.2.1
- **Profiling tool:** time measured inside the app with `ContinuousClock` and an `OSSignposter` interval ("Compress proof photo", visible in Instruments ▸ Points of Interest). The switch `ActiveQuestService.measureLegacyCompression` runs the old code to take the "before" numbers.

**iOS: Daniel Reales**

We compared commits `985ca1f` and `ae7be00` in an isolated iOS harness on an iPhone 17 simulator running iOS 26.2 (23C52), built with Xcode 26.2 (17C52) using Swift `-O` and debug symbols. Each version used the same synthetic fixture with 2,400 completed quests, 320 abandoned quests and a fixed cutoff date. After five warmups, each launch measured 60 calculations. We used three uninstrumented launches per version to measure thread CPU time and process memory, plus one Time Profiler trace and one Allocations trace per version. The benchmark starts with the fixture in memory and measures the calculator.


### 3.3 Before Optimization

[TO BE COMPLETED]

Describe the performance before implementing the optimization.

[PROFILING SCREENSHOT / LOG - TO BE COMPLETED]

* **iOS – Catalina Villacris**

The photo was decoded and encoded on the main thread at full resolution: **50 ms of processing, all of it blocking the main thread** (about 3 frames at 60 Hz in which the UI cannot draw or respond), and an **807 KB** file was uploaded for an image that is shown as a small avatar.

![Before](
<img width="545" height="121" alt="Screenshot 2026-11-27 at 10 18 13 PM" src="https://github.com/user-attachments/assets/fae2b8c4-e602-4a28-b913-c7035e6122a6" />
)

**iOS: Daniel Reales**

The baseline took a median of 4.050 ms of thread CPU time per calculation. The median peak physical memory for the process was 102.58 MiB. The Time Profiler export recorded the following interval for 60 calculations.

```text
Commit 985ca1f
Signpost: Quest statistics aggregation
Begin: 6522384166 ns
End: 6791312208 ns
Duration: 268.9 ms
Samples on the aggregation thread: 265
```

![Instruments Points of Interest before optimization, showing 268.93 ms for 60 calculations](https://github.com/user-attachments/assets/41eec1c4-c405-461c-aa4d-3c5f0c3d26d6)

Instruments recorded the quest statistics aggregation signpost at 268.93 ms for 60 calculations.

### 3.4 Optimization Implemented

[TO BE COMPLETED]

Describe:

- What was changed.
- Why the change should improve performance.
- Which feature or component was affected.

* **iOS – Catalina Villacris**

- **What was changed:** `ImageDownsampler.compressForUpload` creates a downsampled image directly with ImageIO (`CGImageSourceCreateThumbnailAtIndex`, max 800 px for the avatar and 1600 px for quest proofs) and encodes it inside `Task.detached(priority: .userInitiated)`.
- **Why it improves performance:** ImageIO only decodes the pixels it needs, so there is less work, and that work runs on a background thread, so the main thread stays free to draw. The smaller image also produces a much smaller file to upload.
- **Affected feature/component:** Profile (`ProfilePhotoService.uploadPhoto`) and Active quest (`ActiveQuestService.uploadProofPhoto`).

**iOS: Daniel Reales**

The calculator now counts distinct places, categories, activity periods and monthly totals in one pass through the completed quests. It fills months with no activity from the same six-month calendar window. This removes temporary category and activity arrays and repeated monthly scans. The distance calculation kept its existing algorithm.


### 3.5 Supporting Code

[TO BE COMPLETED]

Add the relevant code supporting the optimization.

* **iOS – Catalina Villacris**

```swift
// Before (ActiveQuestService, main actor)
let jpeg = UIImage(data: imageData)?.jpegData(compressionQuality: 0.7) ?? imageData

// After
let jpeg = await ImageDownsampler.compressForUpload(imageData, maxPixelSize: 1600, quality: 0.7)
```
```swift
// Shared/ImagePipeline.swift
static func downsample(_ data: Data, maxPixelSize: Int) -> UIImage? {
    let sourceOptions = [kCGImageSourceShouldCache: false] as CFDictionary
    guard let source = CGImageSourceCreateWithData(data as CFData, sourceOptions) else { return nil }
    let options = [
        kCGImageSourceCreateThumbnailFromImageAlways: true,
        kCGImageSourceShouldCacheImmediately: true,
        kCGImageSourceCreateThumbnailWithTransform: true,
        kCGImageSourceThumbnailMaxPixelSize: maxPixelSize
    ] as CFDictionary
    guard let cgImage = CGImageSourceCreateThumbnailAtIndex(source, 0, options) else { return nil }
    return UIImage(cgImage: cgImage)
}

static func compressForUpload(_ data: Data, maxPixelSize: Int = 1600, quality: CGFloat = 0.7) async -> Data {
    await Task.detached(priority: .userInitiated) {
        guard let image = ImageDownsampler.downsample(data, maxPixelSize: maxPixelSize),
              let jpeg = image.jpegData(compressionQuality: quality) else { return data }
        return jpeg
    }.value
}
```

**iOS: Daniel Reales**

#### My Stats aggregation before optimization

The calculator built a set of places, then created and grouped separate arrays for categories and completion times.

```swift
let places = Set(completions.compactMap { $0.quest?.place?.id })
let categoryNames = completions.compactMap { completion -> String? in
    guard let category = completion.quest?.place?.category?
        .trimmingCharacters(in: .whitespacesAndNewlines).lowercased(),
        !category.isEmpty else { return nil }
    return category
}
let categoryCounts = Dictionary(grouping: categoryNames, by: { $0 }).mapValues(\.count)
let categorizedCount = categoryNames.count
let activity = Dictionary(grouping: completions.compactMap { row in
    row.completedAt.map { TimeBand(hour: calendar.component(.hour, from: $0)) }
}, by: { $0 }).mapValues(\.count)
```

For each of the six months, the calculator filtered the entire history again. Each filter built a temporary array just to count its elements.

```swift
months: monthStarts.map { month in
    let count = completions.filter { completion in
        guard let date = completion.completedAt, date >= month, date <= now else { return false }
        return calendar.dateInterval(of: .month, for: date)?.start == month
    }.count
    return Month(start: month, count: count)
}
```

#### My Stats aggregation after optimization

The calculator inserts place IDs into a set and updates dictionaries for categories, time bands and months during one pass. It uses the Bogotá calendar to group the completion timestamps.

```swift
var places: Set<String> = []
var categoryCounts: [String: Int] = [:]
var categorizedCount = 0
var activity: [TimeBand: Int] = [:]
var monthCounts: [Date: Int] = [:]

for completion in completions {
    let place = completion.quest?.place
    if let place {
        places.insert(place.id)
        if let category = place.category?.trimmingCharacters(in: .whitespacesAndNewlines).lowercased(),
           !category.isEmpty {
            categoryCounts[category, default: 0] += 1
            categorizedCount += 1
        }
    }

    guard let date = completion.completedAt else { continue }
    let band = TimeBand(hour: calendar.component(.hour, from: date))
    activity[band, default: 0] += 1

    if let oldestMonth = monthStarts.first, date >= oldestMonth, date <= now,
       let month = calendar.dateInterval(of: .month, for: date)?.start {
        monthCounts[month, default: 0] += 1
    }
}
```

The report reads each monthly count from the dictionary and uses zero for months with no completions. It sorts the category counts to find the top three and calculates distance with the existing algorithm.

```swift
months: monthStarts.map { Month(start: $0, count: monthCounts[$0, default: 0]) }
```

### 3.6 After Optimization

[TO BE COMPLETED]

Describe the performance after implementing the optimization.

* **iOS – Catalina Villacris**

Processing went down to **21 ms** and it runs on a background thread, so the **main thread is blocked 0 ms**. The uploaded file went from 807 KB to **71 KB**, which also makes the upload faster on mobile data.

![After](
<img width="548" height="97" alt="Screenshot 2026-11-27 at 10 19 01 PM" src="https://github.com/user-attachments/assets/44fcff6b-cd4d-4dd1-aa88-e8ead97fadbd" />
)


[PROFILING SCREENSHOT / LOG - TO BE COMPLETED]

**iOS: Daniel Reales**

The optimized version took a median of 1.974 ms of thread CPU time per calculation. Median peak physical memory was 102.53 MiB. All ten launches produced identical statistics. The Time Profiler export recorded the following interval for 60 calculations.

```text
Commit ae7be00
Signpost: Quest statistics aggregation
Begin: 6987039166 ns
End: 7114285000 ns
Duration: 127.2 ms
Samples on the aggregation thread: 127
```

![Instruments Points of Interest after optimization, showing 127.25 ms for 60 calculations](https://github.com/user-attachments/assets/52ee8035-9c34-4e45-873e-fa27a228e72e)

Instruments recorded the same signpost at 127.25 ms for 60 calculations on the same fixture.

### 3.7 Before vs. After

| Metric | Before | After | Improvement |
|---|---|---|---|
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |


* **iOS – Catalina Villacris**

| Metric | Before | After | Improvement |
| Processing time (same 1467 KB photo) | 50 ms | 21 ms | 58% faster |
| Main thread blocked | 50 ms | 0 ms | 100% – main thread free |
| Uploaded file size | 807 KB | 71 KB | 91% smaller |

**iOS: Daniel Reales**

| Metric | Before | After | Result |
|---|---:|---:|---|
| Median thread CPU time per calculation | 4.050 ms | 1.974 ms | 51.3% lower |
| Time Profiler signpost duration for 60 calculations | 268.9 ms | 127.2 ms | 52.7% shorter |
| Median peak process physical memory | 102.58 MiB | 102.53 MiB | Effectively unchanged |

The single-pass aggregation reduced median CPU time per calculation by 51.3%, from 4.050 ms to 1.974 ms. The Instruments signpost for 60 calculations fell from 268.93 ms to 127.25 ms, a 52.7% reduction. The calculator produced identical statistics, and median peak process memory stayed near 102.6 MiB. The benchmark measured calculation time with the fixture already loaded.

CPU and memory medians summarize three uninstrumented launches per commit. The process memory measurement comes from `TASK_VM_INFO` and includes the harness and fixture. The recorded peak ranges overlap across the two versions.

---

## 4. New Views

Sprint 4 requires one new view per teammate. These views must be different from the views implemented in Sprints 2 and 3.

| Platform | New View | Owner | Description | Design Decisions |
|---|---|---|---|---|
| iOS | Mystery Quest | Manuela Ragua | Allows users to select their current energy level and receive a quest recommendation from Supabase. The view includes loading, error, quest result and retry states. | The view was designed as a separate discovery experience from the regular personalized recommendations. The energy-level selector gives users control over the type of quest, while the random recommendation preserves the mystery aspect. Loading and error states provide clear feedback during the request. |
| iOS | Reengagement Insights (BQ14) | Manuela Ragua | Internal business view that identifies users whose quest activity dropped by around 20–40% and displays personalized sponsored quest recommendations to support re-engagement. | The view separates internal business analysis from the user-facing recommendation flow. The report presents the activity drop, preferred category, recommended sponsored quest and reengagement likelihood in a compact format. It also supports offline access through locally stored data and refreshes automatically when connectivity is restored. |
| iOS | Photo Journal | Catalina Villacris | Shows how many of the user's completed quests have photo proof (X of Y, %), a ranking of the most documented categories, and a grid with all the proof photos, filterable by category. Tapping a photo opens a detail screen with the quest, place, category and date. Opened from Profile ▸ Photo journal. | The answer to the BQ is shown first (summary card) and the photos after, so the user sees their progress at a glance. Categories are shown as horizontal bars because they are compared with each other, and the top category is highlighted. The grid uses small downsampled thumbnails and only loads the big image in the detail, so scrolling stays smooth. The same filter chips work as a shortcut from the chart to the photos. Offline, an orange banner says which saved date is shown; photos that are not on the phone show a cloud icon instead of failing. |
| iOS | My Stats | Daniel Reales | From Profile, users can see completed and abandoned quest counts, completion rate, distinct places visited, top categories, completion times, six months of activity and estimated distance between consecutive quest locations. | Summary cards surface the totals first, and charts show patterns across categories, Bogotá time bands and months. The distance is labeled as an estimate based on straight-line segments. |
| iOS | Low-use Categories (BQ7) | Daniel Reales | The internal Developer Dashboard lists categories with low quest-start activity and shows weekly counts, total starts and weekly averages. | The report shows the four complete weeks used in the calculation so reviewers can interpret the average. It labels saved data with its last refresh time when offline. |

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
| Profile / Streak view and streak trend (BQ4) | Sprint 2 | iOS | Catalina Villacris | Profile with quests completed, points, active days of the week and badges, plus a chart of quests completed in each of the last 4 weeks (Supabase RPC `get_streak_summary`). |
| Active quest | Sprint 2 | iOS | Catalina Villacris | Step-by-step quest flow: check objectives, navigate to the place, arrival detection, photo proof for objectives that require it, and give up. |
| Sign up with email code, log in and log out | Sprint 3 | iOS | Catalina Villacris | Account creation with an email verification code, log in and log out, with connection checks before sending requests. |
| Profile photo, default avatars and latest badge | Sprint 3 | iOS | Catalina Villacris | Upload of a profile photo to Supabase Storage, default bear avatars and the most recent badge in the profile header. |
| Inactive users insights (BQ9) | Sprint 3 | iOS | Catalina Villacris | Business view of inactive users, with cache, local storage and offline support; it records the last app open of each user. |
| About you and profile completion | Sprint 3 | iOS | Catalina Villacris | Form for the user's interests and preferences, and a card showing how complete the profile is. |
| Photo Journal (photo proof BQ) | Sprint 4 | iOS | Catalina Villacris | New view with the share of completed quests that have photo proof, the most documented categories and a filterable gallery of proof photos. Works offline. |
| Post-quest ratings and reviews | Sprint 2 | iOS | Daniel Reales | Users can rate and review a place after completing a quest. |
| Map activity by neighborhood (BQ11) | Sprint 2 | iOS | Daniel Reales | The map shows quest activity by neighborhood. |
| Business Insights and business code (BQ12) | Sprint 3 | iOS | Daniel Reales | The business flow uses a business code and shows category engagement insights. |
| My Stats | Sprint 4 | iOS | Daniel Reales | The Profile view summarizes personal exploration and keeps the latest saved statistics available offline. |
| Low-use Categories (BQ7) | Sprint 4 | iOS | Daniel Reales | The Developer Dashboard shows the internal four-week category report and supports offline access. |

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
| NEW BQ15: How many of my completed quests have photo proof, and which categories have I documented the most? | Catalina Villacris | Type 2 | Shown directly to the user to reinforce the gamification loop: the journal turns each photo proof into a visible record of their adventures and motivates them to document more quests. For the business side, the share of documented quests per category shows which categories generate *verified* visits, which supports charging businesses per engagement in sponsored quests. |
| BQ7. Which place categories receive fewer than three quest starts per week on average over the last four complete weeks? | Daniel Reales | Type 3 | This report helps the team decide which categories may need more visibility or a review of their quest supply. Swift calls the same Supabase RPC, `get_low_use_categories`, as Kotlin. An iPhone 17 simulator run against live Supabase returned seven categories with four weekly counts each and averages below three. A separate simulator check reopened the saved report with connectivity set to offline. |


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
| Photo Journal | iOS | Catalina Villacris | Cache → local file → network. Offline it shows the saved journal and the thumbnails saved on the phone, with the banner "You're offline. Showing your journal saved on [date]". It refreshes by itself when `NetworkMonitor` reports that the connection is back. After 5 s it warns about a slow connection, and if a request fails the saved data stays on screen. | Photo Journal view and its photo detail | The journal is the user's personal history, so it must be readable anywhere (for example while walking around the city without data), and it must never show an empty screen just because the connection dropped. |
| My Stats | iOS | Daniel Reales | The view keeps the last saved report if the network is unavailable or a refresh fails. It displays the saved date and refreshes when the connection returns. Users can also retry. | Profile > My Stats | Users can still read their history on the go. The view explains when no saved report is available. |
| Low-use Categories (BQ7) | iOS | Daniel Reales | The view shows the last saved report on connection loss or request failure. It displays the saved date, offers retry and refreshes when connectivity returns. | Developer Dashboard > Low-use Categories | Internal reviewers can still read the last available results. The view distinguishes an unavailable report from a valid result with zero matching categories. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.d Local Storage Strategies

Specify the local storage strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What is stored | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | SwiftData | Latest ReengagementInsightsReport | The report can be displayed when the device is offline and can be replaced when fresh data is retrieved from Supabase. |
| Photo Journal | iOS | Catalina Villacris | JSON file per user in Application Support, with `completeFileProtection` | The last report: counts, categories and the list of photos (quest, place, category, date, storage path) | A small, read-only snapshot, so a file is simpler than a database. Application Support is not purged by iOS. The file is unreadable while the phone is locked and is deleted on log out. |
| Photo Journal thumbnails and profile avatar | iOS | Catalina Villacris | Downsampled JPEG files in Library/Caches (file name = SHA-256 of the key) | 360 px thumbnails, 1600 px detail images and the 300 px avatar | The photos can be downloaded again, so Caches is the right place (iOS can free it if it needs space). Quest photos are private, so they are deleted on log out. |
| My Stats | iOS | Daniel Reales | It stores a JSON file per account in Application Support using `completeFileProtection` and clears it on sign-out. | Last calculated statistics and their refresh timestamp. | A compact snapshot restores the dashboard offline without storing raw quest history in the file. |
| Low-use Categories (BQ7) | iOS | Daniel Reales | It stores a JSON file per account in Application Support using `completeFileProtection`. It clears the file on sign-out or when Supabase explicitly denies access. | The last category report and its refresh timestamp. | A saved copy supports offline review, and an explicit access denial removes the previous report. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.e Multi-threading Strategies

Specify the multi-threading strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What runs asynchronously / off the main thread | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | async/await + Task.detached | The Supabase request is asynchronous and JSON decoding is executed with Task.detached(priority: .utility). | Prevents network and decoding work from blocking the UI and keeps the interface responsive while the report is processed. |
| Photo Journal | iOS | Catalina Villacris | `async/await` + `Task.detached` | JSON decoding of the Supabase response, calculation of the statistics, and reading/writing the report file | The project uses the main actor as default isolation, so without `Task.detached` this work would run on the main thread. Keeps scrolling smooth with long quest histories. |
| Photo Journal thumbnails | iOS | Catalina Villacris | `ImagePipeline` actor + `withTaskGroup` with at most 4 downloads at the same time; signed URLs requested in parallel | Downloading, downsampling with ImageIO and saving the photos | Two cells asking for the same photo share one download. Limiting the downloads avoids competing with the rest of the app for the network. |
| Photo upload (Active quest and avatar) | iOS | Catalina Villacris | `Task.detached(priority: .userInitiated)` | Downsampling and JPEG encoding of the photo before uploading (MO1) | Removes the freeze when the user submits a photo proof. |
| Start a quest list | iOS | Catalina Villacris | `async let` | The quest catalog and the user's completions are requested in parallel (MO4) | The two requests do not depend on each other, so the user waits for the slower one, not for both. |
| My Stats | iOS | Daniel Reales | The view uses `async let` for independent requests and `Task.detached` for aggregation. The main actor updates the view state. | Paginated completed quests with place details and the abandoned-quest count are fetched in parallel. The calculator runs off the main actor. | The two requests can overlap, and long histories can be processed without making the interface wait on the main actor. |
| Low-use Categories (BQ7) | iOS | Daniel Reales | The view awaits one Supabase RPC asynchronously. | Supabase computes and returns the four-week aggregates in a single request. | The interface can show loading or saved data while the server prepares the report. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |

---

## 5.f Caching Strategies

Specify the caching strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | What is cached | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | NSCache with 5-minute validity | ReengagementInsightsReport and individual ReengagementRecommendation objects | Avoids unnecessary backend requests when the report is still fresh and allows the report to be displayed quickly. |
| Photo Journal | iOS | Catalina Villacris | `NSCache` per user with 5-minute validity | The last Photo Journal report | Going back and forth between Profile and the journal does not repeat the request. After 5 minutes it updates in the background while the cached data is shown. |
| Photo Journal thumbnails and profile avatar | iOS | Catalina Villacris | `NSCache` with a 40 MB cost limit (decoded bytes) + disk copy | Decoded thumbnails, detail images and the avatar | Images appear in the first frame when they are in memory. iOS empties the cache under memory pressure. Signed URLs are only requested for photos that are not on the phone yet. |
| My Stats | iOS | Daniel Reales | The shared `QuestStatisticsStore` uses a Swift dictionary typed `[UUID: QuestStatistics]`, keyed by account UUID. It treats an entry as fresh for five minutes based on `updatedAt`. Manual refresh bypasses the cache. Completing or abandoning a quest clears the dictionary. | Each entry contains the computed report and its refresh timestamp. The store can also read the account’s JSON snapshot from Application Support. | Reopening My Stats can reuse a fresh in-memory result. If there is no fresh entry, the saved snapshot can remain visible while the app refreshes online or when the device is offline. |
| Low-use Categories (BQ7) | iOS | Daniel Reales | `LowUseCategoriesStore` uses a file-backed cache with one `<account UUID>.json` file per account in `Application Support/LowUseCategories`. The view model keeps one optional `LowUseCategoriesReport` for the displayed account and reuses it for five minutes based on `updatedAt`. Manual refresh and reconnection bypass the freshness check. | The cached report contains the category totals, weekly averages, four weekly counts and its refresh timestamp. | Reopening the view can load the saved report and skip a duplicate RPC while it is fresh. The saved report can also be shown offline after the five-minute window. |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |