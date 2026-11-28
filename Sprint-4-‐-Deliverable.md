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

| Feedback from Sprint 3 | Change implemented in Sprint 4 | Status |
|---|---|---|
| A regular user should not have access to the Business Question views. | Moved the Business Question reports to a Developer view protected with a password. | Completed |
| The no connection messages should be more highlighted and visible. | Added a yellow notice with a border and an offline icon to My Stats and Inactive users (BQ9). | Completed |
| Eventual connectivity scenarios needed screenshots. | Added screenshots to the Android scenarios of Sprint 3 and to the new Photo journal scenarios (offline notice, photos not saved on the phone, reconnecting). | Completed |
| PR titles and descriptions were not informative enough. | Every PR now has a title that says what changes, a description with what / how / testing, and closes its issue. | Completed |
| Scenario 18 (BQ2 without connection) only showed an error and "Try again". | The BQ2 screen now saves the last report on the phone, shows it offline with an amber notice and its date, and reloads by itself when the connection returns. | Completed |
| APK bug: the quest detail sheet bounced when scrolled. | The sheet now has a fixed height, so it no longer changes size while it is dragged. | Completed |
| APK bug: raw Supabase messages ("invalid_credentials", "email_not_confirmed", "over_email_send_rate_limit"). | Supabase error codes are translated into friendly messages, for example "Wrong email or password". | Completed |
| APK bug: the account could not be confirmed because the email only had a code. | The confirmation email now includes the code (iOS) and a confirmation link (Android). | Completed |
| APK bug: the revealed Mystery Quest disappeared after opening its details. | The Mystery Quest is loaded only when Home opens or is refreshed, so the revealed quest stays. | Completed |
| Finished quests could be assigned as Mystery Quest. | Completed quests are filtered out of the Mystery Quest options. | Completed |
| APK bug: an offline step was unmarked after the connection came back. | When My Quests reloads, the app reapplies the actions that were still pending when the reload started, so steps done offline stay marked. | Completed |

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

**Android: Juan David Gutierrez**

The Map shows nearby quests around the user, so finding a plan takes little effort. Sign up and log in create a profile that keeps the user's progress. My Stats turns the quest history into visible progress, such as completion rate, places, distance and active hours, to motivate users to keep exploring. BQ1 measures how long Home takes to show quests, which helps us keep that experience fast.

For the business side, BQ9 shows who stops using the app. In our current data (partly sample data), 13 of 19 users are inactive. 46% of them never finished a quest, compared with 17% of active users. This tells the team to help users finish a first quest and keep the audience that sponsored quests and analytics depend on.

**Android: Manuela Galarza**

The quest flow is where the user actually goes out: they start a quest, check each step and add a photo as proof, even without signal, because the actions are saved on the phone and sent when the connection returns. Now they can take the photo at full quality or choose one from the gallery, and delete a quest they started by mistake without it counting as given up. The Photo journal turns those proofs into a personal record: how many completed quests have a photo, which categories they documented the most and all their photos in one place. This motivates them to document more quests.

For the business side, the share of quests with photo proof is the evidence of *verified* visits that supports charging businesses per engagement in sponsored quests. BQ16 measures how fast the journal shows the photos: in our data 79.5% of the thumbnails came from the cache, so the photos appear almost at once and without spending mobile data.

**Android: Sharik Galviz**

Sponsored Quest Opportunities brings the Sprint 3 iOS BQ13 implementation to Android. The user sees their monthly completed-quest count and active sponsored opportunities if they have completed at least five quests and have never attempted a sponsored quest. The Notifications view provides an in-app channel, with a badge in Home, read-state controls and offline synchronization. This connects active explorers with sponsored activities and supports the proposed sponsorship model without claiming that sponsorship revenue has already been generated.

The feature uses existing completion records, sponsored quest attempts, active sponsored quests and notification read status. In a functional test, a user with five completed quests received multiple sponsored recommendations. The shared Supabase RPC evaluates eligibility and creates a targeted notification; Android adds a local seven-day cooldown after successful creation and a per-user opt-out. In-app delivery is a reasonable initial choice for active users, but no comparative conversion data for email or push notifications was collected. No backend changes or additional sponsor-facing personal data collection were introduced.

---

## 3. Micro-Optimization Strategies

### 3.1 Optimization Selected

[TO BE COMPLETED]

Describe the performance problem identified in the application and explain why it was selected for optimization.

**iOS: Catalina Villacris**

When a user uploads a photo (photo proof of a quest step, or profile photo), the app compressed it with `UIImage(data:)!.jpegData(compressionQuality:)`. `ActiveQuestService` and `ProfilePhotoService` run on the main actor (the project's default isolation), so the image was fully decoded and re-encoded **on the main thread**, at its original resolution. This blocks the UI while the user is interacting with the screen, and uploads a file much bigger than needed (the avatar is shown at most at ~300 pt). It was selected because it is in the core flow of the app (completing a quest) and in the profile.

**iOS: Daniel Reales**

My Stats walked the same completion history several times to count places, categories, activity periods and monthly totals. Reopening the view with a long history could trigger that work again after a refresh. We optimized the aggregation because its CPU cost grows with the amount of history.

**Android: Juan David Gutierrez**

- **MO1, overdraw.** The window background was painted under screens that already paint their own background. Almost every screen drew those pixels twice. We selected it because it affects almost the whole app.
- **MO2, long lists.** Home and Explore used a `Column` with `verticalScroll`, which creates every card even if it is not visible. We selected it because this work grows with the number of quests.

**Android: Manuela Galarza**

The Photo journal shows the proof photos stored in Supabase Storage through **signed URLs**. A signed URL is a different string every time it is signed, so an image loader keyed by URL cannot reuse what it already downloaded. Every time the user restarted the app and opened the journal, every photo was signed and downloaded again: about one second per photo with the grid full of spinners, and mobile data spent on files that had not changed. It was selected because the journal is a new Sprint 4 view and the photos are its main content.

**Android: Sharik Galviz**

- **MO1, Batch notification read updates.** The repository sent one remote update and wrote one local snapshot for every pending read ID. This increases synchronization latency when several notifications are marked as read offline. A batch request reduces repeated network round trips and persistence operations.
- **MO2, Cache-first local access.** The repository repeatedly read and deserialized the same per-user JSON snapshot, even when a persisted copy was already present in memory. This was selected because opening Notifications and applying read actions repeatedly access the local snapshot.

### 3.2 Profiling Scenario

[TO BE COMPLETED]

- Scenario: [TO BE COMPLETED]
- Platform: [TO BE COMPLETED]
- Device: [TO BE COMPLETED]
- Profiling tool: [TO BE COMPLETED]

**iOS: Catalina Villacris**

- **Scenario:** change the profile photo using the same photo taken with the iPhone camera (1467 KB), once with the old code and once with the new one. The quest photo proof uses the same function (`ImageDownsampler.compressForUpload`), with 1600 px instead of 800 px.
- **Platform:** iOS
- **Device:** iPhone 17, iOS 27.2.1
- **Profiling tool:** time measured inside the app with `ContinuousClock` and an `OSSignposter` interval ("Compress proof photo", visible in Instruments > Points of Interest). The switch `ActiveQuestService.measureLegacyCompression` runs the old code to take the "before" numbers.

**iOS: Daniel Reales**

We compared commits `985ca1f` and `ae7be00` in an isolated iOS harness on an iPhone 17 simulator running iOS 26.2 (23C52), built with Xcode 26.2 (17C52) using Swift `-O` and debug symbols. Each version used the same synthetic fixture with 2,400 completed quests, 320 abandoned quests and a fixed cutoff date. After five warmups, each launch measured 60 calculations. We used three uninstrumented launches per version to measure thread CPU time and process memory, plus one Time Profiler trace and one Allocations trace per version. The benchmark starts with the fixture in memory and measures the calculator.

**Android: Juan David Gutierrez**

- **Platform:** Android
- **Device:** moto g52, 1080×2400 screen at 60 Hz
- **Build:** release, signed with the debug key and marked as `profileable`
- **Profiling tools:** Debug GPU Overdraw, `adb shell dumpsys gfxinfo` and `adb shell dumpsys meminfo`
- **MO1 scenario:** Home, Explore, the Explore quest list, a quest detail and Profile, in dark mode
- **MO2 scenario:** Explore on Wi-Fi with 23 quests, median of 5 runs. *Open* means tapping "See all quests". *Scroll* means 8 swipes down and 8 swipes up

**Android: Manuela Galarza**

- **Scenario:** force stop the app, open Profile > Photo journal, wait for all the photos, go back. Repeat 3 times. The same steps for both versions. The journal has 8 thumbnails.
- **Platform:** Android
- **Device:** Samsung Galaxy S26+, Wi-Fi
- **Build:** debug
- **Profiling tools:** Android Studio App Inspection (Network Inspector) and the app's own telemetry: each image load records `journal_photo_load` with its duration and Coil's `DataSource` (`memory`, `disk` or `network`), the same data BQ16 uses.

**Android: Sharik Galviz**

- **Platform/device:** Android, Samsung SM-A546E, Android 16 (API 36), physical device, debug build.
- **Measurement tools:** manual instrumentation with Kotlin `TimeSource.Monotonic` and Android Studio Logcat (`BQ13_PERFORMANCE`, `BQ13_CACHE_PERFORMANCE`). No dedicated CPU profiling trace was completed.
- **MO1 scenario:** mark 16 unread notifications as read while offline, restore connectivity and measure the pending-read synchronization. Compare one successful run per version; failed attempts are reported separately.
- **MO2 scenario:** restart the app and repeatedly open Notifications from Home, keeping the list at 18 notifications. Compare six recorded local-access operations per version, separating the first disk read from subsequent accesses.
- The counters measure application-level remote calls, logical file reads and deserializations, not transport-level packets or physical disk I/O.

### 3.3 Before Optimization

[TO BE COMPLETED]

Describe the performance before implementing the optimization.

[PROFILING SCREENSHOT / LOG - TO BE COMPLETED]

**iOS: Catalina Villacris**

The photo was decoded and encoded on the main thread at full resolution: **50 ms of processing, all of it blocking the main thread** (about 3 frames at 60 Hz in which the UI cannot draw or respond), and an **807 KB** file was uploaded for an image that is shown as a small avatar.

<img width="545" height="121" alt="Screenshot 2026-11-27 at 10 18 13 PM" src="https://github.com/user-attachments/assets/fae2b8c4-e602-4a28-b913-c7035e6122a6" />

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

**Android: Juan David Gutierrez**

**MO1.** Home, Explore and Profile had 1x overdraw on their background. Quest cards, the top bar and the bottom bar had 2x. Some filter and event cards had 3x or more. The before captures are shown next to the after captures in 3.6.

**MO2.** Results with the old `Column`.

````text
open    janky 1.9%   p50 13 ms   p90 15 ms   p99 27 ms   slowest 27 ms
scroll  janky 1.7%   p50  9 ms   p90 11 ms   p99 24 ms   slowest 30 ms
memory  PSS 137.2 MB
````

**Android: Manuela Galarza**

Image requests without cache, so every image comes from the network. After force stopping the app, all 8 thumbnails were downloaded again in the first visit.

````text
source    loads   avg_ms
network       8     1075
memory       16        0      (visits 2 and 3, same session)
````

**Android: Sharik Galviz**

**MO1.** One successful synchronization of 16 pending reads required 16 remote calls and 3306 ms. An earlier failed attempt left all 16 IDs pending.

```text
strategy=BEFORE pending=16 requests=1 successful=0 remaining=16 duration_ms=61
strategy=BEFORE pending=16 requests=16 successful=16 remaining=0 duration_ms=3306
```

**MO2.** All six accesses read the JSON file and deserialized 18 notifications. Recorded durations in microseconds: `12882, 5559, 5198, 4999, 3573, 4417`. The first read was slower than later reads; the overall mean was 6104.67 µs.


### 3.4 Optimization Implemented

[TO BE COMPLETED]

Describe:

- What was changed.
- Why the change should improve performance.
- Which feature or component was affected.

**iOS: Catalina Villacris**

- **What was changed:** `ImageDownsampler.compressForUpload` creates a downsampled image directly with ImageIO (`CGImageSourceCreateThumbnailAtIndex`, max 800 px for the avatar and 1600 px for quest proofs) and encodes it inside `Task.detached(priority: .userInitiated)`.
- **Why it improves performance:** ImageIO only decodes the pixels it needs, so there is less work, and that work runs on a background thread, so the main thread stays free to draw. The smaller image also produces a much smaller file to upload.
- **Affected feature/component:** Profile (`ProfilePhotoService.uploadPhoto`) and Active quest (`ActiveQuestService.uploadProofPhoto`).

**iOS: Daniel Reales**

The calculator now counts distinct places, categories, activity periods and monthly totals in one pass through the completed quests. It fills months with no activity from the same six-month calendar window. This removes temporary category and activity arrays and repeated monthly scans. The distance calculation kept its existing algorithm.

**Android: Juan David Gutierrez**

- **MO1 (PR #86).** We removed the window background in `MainActivity`. We also changed the screen transitions so there is always an opaque screen below, which avoids flashes. The GPU now paints fewer layers per pixel. It affects the whole app.
- **MO2 (PR #85).** Home and Explore now use `LazyColumn` with a `key` per quest, so only the visible cards are created. Explore also keeps each subtitle with `remember` and creates the `DateTimeFormatter` only once.

**Android: Manuela Galarza**

- **What was changed:**
  - The cache keys use the photo's storage path instead of the signed URL (`diskCacheKey(path)`, `memoryCacheKey("$path@$size")`).
  - The journal has its own two level cache: 40 MB in memory and 50 MB on disk (`cacheDir/photo_journal_images`), cleared on log out.
  - Before signing, the repository checks the disk in parallel and only signs the photos that are missing, in one request.
  - The grid decodes 360 px thumbnails; only the detail loads 1600 px. At most 4 downloads at a time.
- **Why it improves performance:** a photo already on the phone is read from disk or memory without asking Supabase for a URL or downloading it again.
- **Affected feature/component:** Photo journal (`PhotoJournalImages`, `PhotoJournalRepository.links()`, `PhotoJournalScreen`).

**Android: Sharik Galviz**

- **MO1:** replaced sequential pending-read updates with `markAsReadBatch`, filtering by the authenticated user and the exact pending notification IDs. A successful batch persists the updated pending set once; a failed operation retains the IDs for retry. The shared backend and iOS code remain unchanged.
- **MO2:** `FileNotificationCache.readLocal` now checks the per-user memory map under a `Mutex` before switching to `Dispatchers.IO`. On a miss it checks again under the lock, reads the persisted JSON and stores the result in memory. This avoids repeated file reads and decoding without changing the network-first policy when opening Notifications.

### 3.5 Supporting Code

[TO BE COMPLETED]

Add the relevant code supporting the optimization.

**iOS: Catalina Villacris**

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

**Android: Juan David Gutierrez**

#### MO1, remove the window background

```kotlin
// MainActivity.onCreate, after setContent
window.setBackgroundDrawable(null)
```

```kotlin
// WandrNavHost
NavHost(
    navController = navController,
    startDestination = SplashDestination,
    enterTransition = { fadeIn() },
    exitTransition = { ExitTransition.KeepUntilTransitionsFinished },
    popEnterTransition = { EnterTransition.None },
    popExitTransition = { fadeOut() },
)
```

#### MO2, lazy list in Explore

```kotlin
// Before
Column(Modifier.verticalScroll(rememberScrollState())) {
    // ...
    state.allQuests.forEach { quest -> QuestRow(/* ... */) }
}
```

```kotlin
// After, inside a LazyColumn
items(state.allQuests, key = { it.id }) { quest ->
    val subtitle = remember(quest) {
        listOfNotNull(
            quest.placeName,
            quest.distanceKm?.let { String.format(Locale.US, "%.1f km", it) },
        ).joinToString(" · ")
    }
    // ...
    QuestRow(title = quest.title, subtitle = subtitle, /* ... */)
}

private val EVENT_DATE_FORMAT = DateTimeFormatter.ofPattern("EEE · h:mm a")
````

**Android: Manuela Galarza**

```kotlin
// Before
ImageRequest.Builder(context)
    .data(url)          // signed URL, a different key every time
    .build()

// After
ImageRequest.Builder(context)
    .data(url)
    .memoryCacheKey("$path@$sizePx")
    .diskCacheKey(path)
    .size(sizePx)
    .build()
```

```kotlin
// PhotoJournalRepository.links(): sign only what is not on disk
val onDisk = stored.map { photo -> async { photo.path to images.isOnDisk(photo.path) } }
    .awaitAll()
    .toMap()
val missing = onDisk.filterValues { !it }.keys.toList()
val signed = if (online && missing.isNotEmpty()) {
    safeCall { remote.signedUrls(missing) }.getOrDefault(emptyMap())
} else {
    emptyMap()
}
```

**Android: Sharik Galviz**

#### MO1 — Batch notification updates

File: `app/src/main/java/com/kotlin/wandr/data/repository/NotificationRepository.kt` (`synchronizePendingReads`, relevant excerpts).

```kotlin
// Before: one request and one cache write per pending ID
for (notificationId in entry.pendingReadIds) {
    remote.markAsRead(userId = entry.userId, notificationId = notificationId)
    current = current.copy(pendingReadIds = current.pendingReadIds - notificationId)
    cache.write(current)
}
```

```kotlin
// After: one batch request and one cache write
remote.markAsReadBatch(
    userId = entry.userId,
    notificationIds = entry.pendingReadIds,
)
check(remote.currentUserId() == entry.userId) { "User session changed." }
val synchronized = entry.copy(pendingReadIds = emptySet())
cache.write(synchronized)
current = synchronized
```

File: `app/src/main/java/com/kotlin/wandr/data/remote/datasource/NotificationRemoteDataSource.kt` (`markAsReadBatch`, excerpt).

```kotlin
supabase.from("notifications").update({ set("read_status", true) }) {
    filter {
        eq("user_id", userId)
        eq("read_status", false)
        isIn("id", notificationIds.toList())
    }
}
```

#### MO2 — Cache-first local access

File: `app/src/main/java/com/kotlin/wandr/data/local/NotificationCache.kt` (`readLocal`, relevant excerpts).

```kotlin
// Before: reads and decodes the persisted file on each successful call
val entry = json.decodeFromString(
    NotificationCacheEntry.serializer(),
    AtomicFile(file).readFully().decodeToString(),
)
memoryCache[userId] = entry
```

```kotlin
// After: early return from memory before disk work
val cached = mutex.withLock { memoryCache[userId] }
if (cached != null && cached.userId == userId) {
    // Performance logging omitted from this excerpt.
    return cached
}
// On a miss, switch to Dispatchers.IO, recheck under the mutex,
// and read and decode the persisted snapshot only if necessary.
```

The instrumentation uses `TimeSource.Monotonic.markNow()` and records elapsed milliseconds for synchronization and microseconds for local access. The excerpts omit surrounding error handling and logging for clarity.

### 3.6 After Optimization

[TO BE COMPLETED]

Describe the performance after implementing the optimization.

**iOS: Catalina Villacris**

Processing went down to **21 ms** and it runs on a background thread, so the **main thread is blocked 0 ms**. The uploaded file went from 807 KB to **71 KB**, which also makes the upload faster on mobile data.

<img width="548" height="97" alt="Screenshot 2026-11-27 at 10 19 01 PM" src="https://github.com/user-attachments/assets/44fcff6b-cd4d-4dd1-aa88-e8ead97fadbd" />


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

**Android: Juan David Gutierrez**

**MO1.** Overdraw colors are true color 0x, blue 1x, green 2x, pink 3x and red 4x or more.

Home (before and after)

<img src="https://raw.githubusercontent.com/wiki/jdgutierrezr/ISIS3510-Moviles-Group32/images/sprint4/overdraw_home.png" alt="Home overdraw before and after" width="600">

Explore (before and after)

<img src="https://raw.githubusercontent.com/wiki/jdgutierrezr/ISIS3510-Moviles-Group32/images/sprint4/overdraw_explore.png" alt="Explore overdraw before and after" width="600">

**MO2.** Results with `LazyColumn`.

```text
open    janky 1.9%   p50 10 ms   p90 14 ms   p99 25 ms   slowest 25 ms
scroll  janky 1.7%   p50  9 ms   p90 11 ms   p99 25 ms   slowest 28 ms
memory  PSS 140.2 MB
```

**Android: Manuela Galarza**

Same steps. In the first visit after force stopping the app, nothing was downloaded: the thumbnails came from disk.

```text
source    loads   avg_ms
disk         16       13
memory       16        0
network       0        -
```

Over the whole testing period, BQ16 shows that 79.5% of the thumbnails came from the cache (45.0% memory, 34.5% disk).

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_013733_Wandr.jpg?raw=true" alt="BQ16 report" width="260">

**Android: Sharik Galviz**

**MO1.** The successful batch handled 16 pending reads in 443 ms with one remote call. A failed batch retained all 16 IDs for retry.

```text
strategy=AFTER pending=16 requests=1 successful=0 remaining=16 duration_ms=58
strategy=AFTER pending=16 requests=1 successful=16 remaining=0 duration_ms=443
```

<img width="1366" height="294" alt="image" src="https://github.com/user-attachments/assets/7ef947d2-849d-48aa-97da-205dd897d466" />

**MO2.** After the initial disk access (27757 µs), the next five calls used memory and reported `17, 18, 17, 16, 15` µs. Each returned 18 notifications. Five file reads and five deserializations were avoided.

<img width="1368" height="496" alt="image" src="https://github.com/user-attachments/assets/b57b8a3a-a312-42ff-bafd-767703b79416" />

### 3.7 Before vs. After

| Metric | Before | After | Improvement |
|---|---|---|---|
| [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] | [TO BE COMPLETED] |


**iOS: Catalina Villacris**

| Metric | Before | After | Improvement |
|---|---|---|---|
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

**Android: Juan David Gutierrez**

MO1, overdraw

| Area | Before | After | Improvement |
|---|---|---|---|
| Background of Home, Explore and Profile | 1x | 0x | 1 level less |
| Quest cards, top bar and bottom bar | 2x | 1x | 1 level less |
| Mystery Quest filter card and event card text area | 3x or more | 2x | At least 1 level less |
| Quest detail sheet (drawn in its own window) | 1x to 2x | 1x to 2x | No change |

MO2, `LazyColumn`

| Metric | Before | After | Result |
|---|---|---|---|
| Open list, p50 frame time | 13 ms | 10 ms | 23% faster |
| Open list, p90 frame time | 15 ms | 14 ms | 1 ms less |
| Open list, slowest frame | 27 ms | 25 ms | Within variation |
| Open list, janky frames | 1.9% | 1.9% | No change |
| Scroll, p90 / p99 | 11 / 24 ms | 11 / 25 ms | No clear change |
| Scroll, janky frames | 1.7% | 1.7% | No change |
| Memory (PSS) | 137.2 MB | 140.2 MB | Within variation |
| Return to the open list, slowest frame (10 runs) | 25.5 ms (19 to 85) | 39 ms (19 to 93) | Not improved, high variation |

MO1 gave a clear improvement. MO2 gave a small one, only in the p50 when opening the list. With 23 quests, creating every card is still cheap, so the benefit should appear with longer lists. Home was not measured because there were no quests within 5 km.

**Android: Manuela Galarza**

| Metric (first visit after restarting the app) | Before | After | Improvement |
|---|---|---|---|
| Thumbnails downloaded from the network | 8 of 8 | 0 of 8 | 100% fewer downloads |
| Average time per thumbnail | 1075 ms | 13 ms (disk) | About 80 times faster |
| Signed URLs requested | 8 | 0 | Only missing photos are signed |
| Visits 2 and 3 in the same session | 0 ms (memory) | 0 ms (memory) | No change |

The gain is in the case that happens in real use: closing the app and opening the journal later. Inside one session both versions reuse the image in memory. The 360 px thumbnails and the limit of 4 downloads are part of the change, but we did not measure them separately.

**Android: Sharik Galviz**

**MO1 — Batch notification updates**

| Metric | Before | After | Improvement |
|---|---:|---:|---|
| Pending IDs | 16 | 16 | Same workload |
| Remote calls | 16 | 1 | 93.75% fewer |
| Observed synchronization time | 3306 ms | 443 ms | 86.60% lower (7.46× speedup) |
| Remaining pending IDs | 0 | 0 | Same reported result |
| Local writes during successful synchronization (from code) | 16 | 1 | 93.75% fewer |

For one notification, the baseline was 186 ms and the optimized measurements were 207 and 209 ms; no latency improvement was observed for that case. The principal benefit is batching multiple pending IDs. The results are from one comparable successful batch per version, not an average. A successful remote call and an empty pending set do not independently prove that all database rows changed. Additional remote-state verification and large-batch testing remain pending.

**MO2 — Cache-first local access**

| Metric | Before | After | Improvement |
|---|---:|---:|---|
| Logical disk reads (six accesses) | 6 | 1 | 83.33% fewer |
| JSON deserializations | 6 | 1 | 83.33% fewer |
| Mean access time (all six) | 6104.67 µs | 4640 µs | 23.99% lower |
| Mean after first access | 4749.20 µs | 16.60 µs | 99.65% lower (about 286×) |
| Median access time | 5098.50 µs | 17 µs | Lower observed latency |
| First disk access | 12882 µs | 27757 µs | Slower in this run |

The warm-cache benefit is clear in the operation counters. The BEFORE timer began inside the IO dispatcher and lock, whereas the AFTER timer began before the lock and possible dispatcher switch; timings are therefore indicative rather than strictly equivalent. These are local access measurements, not end-to-end screen latency or CPU time. Dedicated profiler traces were not collected, and full post-optimization regression testing remains pending.

---

## 4. New Views

Sprint 4 requires one new view per teammate. These views must be different from the views implemented in Sprints 2 and 3.

| Platform | New View | Owner | Description | Design Decisions |
|---|---|---|---|---|
| iOS | Mystery Quest | Manuela Ragua | Allows users to select their current energy level and receive a quest recommendation from Supabase. The view includes loading, error, quest result and retry states. | The view was designed as a separate discovery experience from the regular personalized recommendations. The energy-level selector gives users control over the type of quest, while the random recommendation preserves the mystery aspect. Loading and error states provide clear feedback during the request. |
| iOS | Reengagement Insights (BQ14) | Manuela Ragua | Internal business view that identifies users whose quest activity dropped by around 20–40% and displays personalized sponsored quest recommendations to support re-engagement. | The view separates internal business analysis from the user-facing recommendation flow. The report presents the activity drop, preferred category, recommended sponsored quest and reengagement likelihood in a compact format. It also supports offline access through locally stored data and refreshes automatically when connectivity is restored. |
| iOS | Photo Journal | Catalina Villacris | Shows how many of the user's completed quests have photo proof (X of Y, %), a ranking of the most documented categories, and a grid with all the proof photos, filterable by category. Tapping a photo opens a detail screen with the quest, place, category and date. Opened from Profile > Photo journal. | The answer to the BQ is shown first (summary card) and the photos after, so the user sees their progress at a glance. Categories are shown as horizontal bars because they are compared with each other, and the top category is highlighted. The grid uses small downsampled thumbnails and only loads the big image in the detail, so scrolling stays smooth. The same filter chips work as a shortcut from the chart to the photos. Offline, an orange banner says which saved date is shown; photos that are not on the phone show a cloud icon instead of failing. |
| iOS | My Stats | Daniel Reales | From Profile, users can see completed and abandoned quest counts, completion rate, distinct places visited, top categories, completion times, six months of activity and estimated distance between consecutive quest locations. | Summary cards surface the totals first, and charts show patterns across categories, Bogotá time bands and months. The distance is labeled as an estimate based on straight-line segments. |
| iOS | Low-use Categories (BQ7) | Daniel Reales | The internal Developer Dashboard lists categories with low quest-start activity and shows weekly counts, total starts and weekly averages. | The report shows the four complete weeks used in the calculation so reviewers can interpret the average. It labels saved data with its last refresh time when offline. |
| Android | My Stats | Juan David Gutierrez | Opened from Profile > My stats. Shows completed and abandoned quests, completion rate, places visited, approximate distance, top 3 categories, active hours and quests per month for the last 6 months. | One card per topic, big numbers for totals and bars to compare. It is calculated on the phone, with no backend changes. A yellow notice with an icon marks saved data. Without completed quests it shows a message instead of empty charts. |
| Android | Photo journal | Manuela Galarza | Opened from Profile > Photo journal (mirror of the iOS view). Shows how many completed quests have photo proof (X of Y, %), the most documented categories with the top one highlighted, and a grid with every proof photo, filterable by category. Tapping a photo opens a sheet with the photo in 1600 px, quest, place, category and date. | Same rules as iOS so both apps show the same numbers: only completed quests, a photo is a non blank proof, a repeated photo counts once, category from the place. The answer comes first and the photos after. Small thumbnails in the grid, big image only in the detail. Offline, a notice says which saved date is shown and photos not on the phone show a cloud icon. Each photo shows a spinner while it loads. |
| Android | Completed quests | Manuela Galarza | Opened from a card in Profile. Lists the completed quests with date and XP; each one opens its details, where the steps show as done and the quest can be deleted. | It was a long list inside Profile; now Profile shows a card with the count and the list has its own screen. It reads from Room, so it works offline. |
| Android | Sponsored Quest Opportunities (BQ13) | Sharik Galviz | Profile entry opens the user's monthly activity and active sponsored quest recommendations when eligible. | Activity summary first, sponsor and duration on each card, reason for recommendation, existing quest-detail navigation, saved-data notice and retry. |
| Android | Notifications | Sharik Galviz | Home bell opens a list of notifications with read controls, relative timestamps and sponsored notification preferences. | Red unread badge, type-specific icons, shared reactive state, individual and bulk read actions, offline and pending-sync notices. |



**Android: Photo journal**

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012734_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012746_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012757_Wandr.jpg?raw=true" width="230">

**Android: Profile entries**

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_015313_Wandr.jpg?raw=true" width="230">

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
| Map / Nearby view | Sprint 2 | Android | Juan David Gutierrez | Google Map with the user's position, one pin per nearby quest and a list sorted by distance. |
| Log in and Sign up | Sprint 2 | Android | Juan David Gutierrez and Manuela Galarza | Email and password account access, with validation, loading and error states. |
| Telemetry queue and load time screen (BQ1) | Sprint 3 | Android | Juan David Gutierrez | Saves measurements on the phone, sends them later and shows how long Home takes to load. |
| My Stats | Sprint 4 | Android | Juan David Gutierrez | New view with the user's quest history summary. Works offline. |
| Inactive users insights (BQ9) and app open tracking | Sprint 4 | Android | Juan David Gutierrez | Compares inactive and active users, and records each app open. |
| Developer view | Sprint 4 | Android | Juan David Gutierrez | Password protected screen that groups the internal BQ reports, also in release builds. |
| Active quest and My Quests: objectives, proof photo and give up | Sprint 2 | Android | Manuela Galarza | Step by step quest flow with photo proof and give up. |
| Quest drop-off report (BQ8) | Sprint 2 | Android | Manuela Galarza | Funnel of the step where users abandon each quest. Cached and saved on the phone. |
| Offline quest actions with background sync | Sprint 3 | Android | Manuela Galarza | Start, check steps (with photo) and give up without internet; sent in order with WorkManager when the connection returns. |
| Step response time screen (BQ2) | Sprint 3 | Android | Manuela Galarza | Shows which quest step takes the longest to answer. |
| Photo journal | Sprint 4 | Android | Manuela Galarza | New view with the share of completed quests with photo proof, the most documented categories and the gallery of proofs. Works offline. |
| Photo journal load report (BQ16) | Sprint 4 | Android | Manuela Galarza | Developer view report with the average load time of the journal photos and the share that comes from the cache. |
| Full size proof photo and gallery picker | Sprint 4 | Android | Manuela Galarza | The proof photo is taken at full size, or chosen from the gallery. |
| Completed quests view | Sprint 4 | Android | Manuela Galarza | Completed quests moved from Profile to their own view; each one opens its details with the steps marked as done. |
| Delete quest | Sprint 4 | Android | Manuela Galarza | Deletes the user's progress on a quest so it goes back to not started, without counting as given up. For a completed quest its XP is taken back. Works offline. |
| Home / Discovery view and Mystery Quest filters | Sprint 2 | Android | Sharik Galviz | Nearby quests and discovery filters. |
| Explore / Discover and bottom tab navigation | Sprint 2 | Android | Sharik Galviz | Browse quests and events and navigate between main screens. |
| Low-use categories analytics (BQ7) | Sprint 3 | Android | Sharik Galviz | Aggregated category-usage report for the last four complete weeks, with saved report fallback. |
| Mystery Quest cache and persistent Home filters | Sprint 3 | Android | Sharik Galviz | Reuses recommendations and saves energy and radius preferences. |
| Explore search and category filtering | Sprint 3 | Android | Sharik Galviz | Debounced local filtering on a background dispatcher. |
| Sponsored Quest Opportunities (BQ13) | Sprint 4 | Android | Sharik Galviz | Identifies eligible active users and shows sponsored quest recommendations with offline fallback. |
| Notifications and targeted BQ13 generation | Sprint 4 | Android | Sharik Galviz | Home unread badge, notification tray, offline read synchronization, existing BQ13 RPC, local cooldown and opt-out. |


---

## 5.b Business Questions

The BQs implemented in this sprint must come from the list submitted in the Sprint 1 deliverable.

| BQ | Made by | Type | Brief rationale |
|---|---|---|---|
| BQ14: Which users whose quest activity dropped by around 30% are most likely to re-engage via personalized sponsored quests? | Manuela Ragua | Type 5 | Identifies users whose quest activity has decreased and determines which personalized sponsored quests are the most promising opportunities to re-engage them. |
| NEW BQ15: How many of my completed quests have photo proof, and which categories have I documented the most? | Catalina Villacris | Type 2 | Shown directly to the user to reinforce the gamification loop: the journal turns each photo proof into a visible record of their adventures and motivates them to document more quests. For the business side, the share of documented quests per category shows which categories generate *verified* visits, which supports charging businesses per engagement in sponsored quests. |
| BQ7: Which place categories receive fewer than three quest starts per week on average over the last four complete weeks? | Daniel Reales | Type 3 | This report helps the team decide which categories may need more visibility or a review of their quest supply. Swift calls the same Supabase RPC, `get_low_use_categories`, as Kotlin. An iPhone 17 simulator run against live Supabase returned seven categories with four weekly counts each and averages below three. A separate simulator check reopened the saved report with connectivity set to offline. |
| BQ9: What do users who haven't opened the app in the last 2 weeks have in common? | Juan David Gutierrez | Type 3 | Brings to Android the report that iOS delivered in Sprint 3. A user is inactive after more than 14 days without opening the app, or if there is no recorded open. It compares both groups by notifications and quest history, and shows the most common age range, occupation and favorite category. It helps decide who to re-engage and how. The demographics and last opens of existing users are sample data. |
| NEW BQ16: How long does the Photo journal take on average to show a photo, and what share comes from the cache (memory or disk) instead of the network? | Manuela Galarza | Type 1 | It measures what the user waits for in the journal and whether the cache is doing its job. Each image load records `journal_photo_load` with its duration, source and size (thumbnail or full). The RPCs `get_journal_photo_load` and `get_journal_photo_load_daily` compute the average, p95 and share per source, and per day. It is shown in Developer view > BQ16. In our data, 79.5% of the thumbnails came from the cache (17 ms from disk vs 2114 ms from the network). |
| BQ13: What characteristics do highly active users (5+ completed quests per month) who have not tried a sponsored quest have, and how should we notify them? | Sharik Galviz (Android port of Manuela Ragua's Sprint 3 BQ13) | Type 3 | Identifies highly active users who have not tried sponsored quests and provides a targeted sponsored quest opportunity notification. In-app is the implemented channel; no empirical email/push comparison or population-wide characterization was conducted. |

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_013728_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_013733_Wandr.jpg?raw=true" width="230">

---

## 5.c Eventual Connectivity Strategies

Specify the eventual connectivity strategies, where they were used, and why they make sense.

| Feature | Platform | Owner | Strategy | Where it was used | Why it makes sense |
|---|---|---|---|---|---|
| Reengagement Insights (BQ14) | iOS | Manuela Ragua | Offline fallback with SwiftData and automatic refresh when connectivity is restored | BQ14 / Reengagement Insights | The report remains available without connectivity while still allowing the data to be updated when the network becomes available. |
| Photo Journal | iOS | Catalina Villacris | Cache → local file → network. Offline it shows the saved journal and the thumbnails saved on the phone, with the banner "You're offline. Showing your journal saved on [date]". It refreshes by itself when `NetworkMonitor` reports that the connection is back. After 5 s it warns about a slow connection, and if a request fails the saved data stays on screen. | Photo Journal view and its photo detail | The journal is the user's personal history, so it must be readable anywhere (for example while walking around the city without data), and it must never show an empty screen just because the connection dropped. |
| My Stats | iOS | Daniel Reales | The view keeps the last saved report if the network is unavailable or a refresh fails. It displays the saved date and refreshes when the connection returns. Users can also retry. | Profile > My Stats | Users can still read their history on the go. The view explains when no saved report is available. |
| Low-use Categories (BQ7) | iOS | Daniel Reales | The view shows the last saved report on connection loss or request failure. It displays the saved date, offers retry and refreshes when connectivity returns. | Developer Dashboard > Low-use Categories | Internal reviewers can still read the last available results. The view distinguishes an unavailable report from a valid result with zero matching categories. |
| My Stats | Android | Juan David Gutierrez | Network first, saved copy as fallback. It reloads when the connection returns. Offline it shows "Offline · calculated on [date]", or "We couldn't load your stats" with "Try again" if there is no copy. | Profile > My stats | Users can read their progress anywhere, and they know how old the data is. |
| Inactive users insights (BQ9) | Android | Juan David Gutierrez | Network first, saved copy as fallback. It reloads when the connection returns. Offline it shows "Could not update the analysis. Showing the saved one.", or "We couldn't load the report" with "Try again" if there is no copy. | Developer view > Inactive users | The team can still read the last analysis without internet. |
| App open tracking | Android | Juan David Gutierrez | Save first, then send when there is connection and a signed in session. Nothing changes on screen. | App start | A lost open would count an active user as inactive in BQ9. |
| Photo journal | Android | Manuela Galarza | Memory → file → network. Offline it shows the saved journal with "You're offline. Showing your journal saved on [date]" and the photos already on the phone; the others show a cloud icon. It reloads by itself when the connection returns. After 5 s it warns about a slow connection, and if a refresh fails the current journal stays on screen. | Profile > Photo journal | It is the user's personal history, so it must be readable anywhere and never go blank because the connection dropped. |
| Delete quest | Android | Manuela Galarza | Without internet the delete is saved in `pending_quest_actions` as `delete`, applied on the phone at once, and sent in order when the connection returns. | Active quest, quest details | Same as the other quest actions: the user is often outside with weak signal. |
| BQ16 report | Android | Manuela Galarza | If a refresh fails, the last report stays on screen; without a report it shows "We couldn't load the report" with "Try again". | Developer view > BQ16 | The averages are calculated on the server, so the screen says it clearly instead of loading forever. |
| Sponsored Quest Opportunities (BQ13) | Android | Sharik Galviz | Fresh network data with memory reuse and persisted fallback; automatically refresh on reconnection while the ViewModel is active. | Profile > Sponsored Quest Opportunities | Previously saved recommendations stay available offline with a stale-data warning and retry option. |
| Notifications | Android | Sharik Galviz | Network-first on opening; use saved notifications offline, persist pending read IDs, retry synchronization on reconnect. | Home and Notifications | Users can read their tray and mark notifications as read without losing updates after an app restart. |
| BQ13 targeted notifications | Android | Sharik Galviz | Evaluate the existing RPC during fresh online notification fetches; skip when offline or local preferences prevent generation. | NotificationRepository | Existing notifications can still load if generation fails; evaluation can resume on reconnection. |

**Android: Photo journal without internet and after reconnecting**

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012909_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012942_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_013001_Wandr.jpg?raw=true" width="230">

**Android: Delete quest and photo source**

<img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_015245_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_015249_Wandr.jpg?raw=true" width="230"> <img src="https://github.com/jdgutierrezr/ISIS3510-Moviles-Group32/blob/main/.wiki-assets/ss/Screenshot_20261128_012820_Wandr.jpg?raw=true" width="230">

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
| My Stats | Android | Juan David Gutierrez | JSON file `my_stats.json` in `filesDir`, written to a temporary file and then renamed. Deleted on sign out. | Last calculated statistics and their date. | It is one object read and written whole, so a file is enough. The rename avoids a half written file. |
| Inactive users insights (BQ9) | Android | Juan David Gutierrez | JSON file `bq9_activity_insights.json` in `filesDir`, written the same way. | Last report, only with grouped data, and its date. | The report is a small snapshot that must be available offline. |
| App open tracking | Android | Juan David Gutierrez | SharedPreferences `app_open` | Boolean `pending_app_open` | One flag fits a key-value store and survives if the app is closed. |
| Photo journal | Android | Manuela Galarza | JSON file per user in `filesDir/photo_journal/<user>.json`, written to a `.tmp` file and then renamed. It checks there are 5 MB free and is deleted on log out. | The completed quests (category, has photo) and the list of photos (path, quest, place, category, date) with the date it was saved | It is one small object read and written whole, so a file is enough. The rename avoids a half written file. |
| Photo journal images | Android | Manuela Galarza | Coil disk cache in `cacheDir/photo_journal_images` (50 MB), keyed by the storage path | Downloaded proof photos | They can be downloaded again, so the cache folder is the right place; Android can free it if it needs space. Deleted on log out because the photos are private. |
| Delete quest | Android | Manuela Galarza | Room table `pending_quest_actions` (new type `delete`) | The quest to delete and when, until it is sent | Uses the same queue as the other quest actions, so they are sent in order. |
| Sponsored Quest Opportunities | Android | Sharik Galviz | Per-user JSON in `filesDir/sponsored_quests_<userId>.json`, temporary file then rename. | User activity summary, recommendations and save timestamp. | Supports reopening offline without an additional request. |
| Notifications | Android | Sharik Galviz | Per-user JSON in `filesDir/notifications_<userId>.json` using `AtomicFile`. | Notification list, read status, pending read IDs and save timestamp. | Persists changes before publishing them, preserving pending updates across restarts. |
| BQ13 notification preferences | Android | Sharik Galviz | Private SharedPreferences `bq13_preferences`, keys scoped by user ID. | Enabled flag and last successful creation timestamp. | Local opt-out and seven-day cooldown survive restarts; no shared backend changes. |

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
| My Stats | Android | Juan David Gutierrez | Coroutines with 3 parallel `async` requests, `Dispatchers.Default` and `Dispatchers.IO` | Completions, quests and places are requested together. The calculation runs on `Default` and the file on `IO`. | The requests do not depend on each other, and the calculation goes through the whole history. |
| Inactive users insights (BQ9) | Android | Juan David Gutierrez | Same pattern as My Stats | Profiles, last opens and quest history are requested together. The calculation runs on `Default` and the file on `IO`. | The calculation goes through every user, so it must not block the screen. |
| App open tracking | Android | Juan David Gutierrez | Coroutine in the application scope with a `Mutex` | Sending the pending app open. | It finishes even if the user changes screens, and the `Mutex` avoids two sends at the same time. |
| Photo journal | Android | Manuela Galarza | Coroutines: `Dispatchers.Default` for the statistics, `async`/`awaitAll` for the disk checks and the signing fallback, `Dispatchers.IO` for the file | Counting quests and categories, checking which photos are on disk, signing the missing ones and reading/writing the JSON | The statistics go through the whole history, and the disk checks do not depend on each other, so they run in parallel without blocking the screen. |
| Photo journal images | Android | Manuela Galarza | Coil fetchers on `Dispatchers.IO.limitedParallelism(4)` | Downloading and decoding the photos, at most 4 at a time | Avoids filling the network on a slow connection, and the grid keeps scrolling while the photos load. |
| BQ16 report | Android | Manuela Galarza | `coroutineScope` + 2 `async` | The two RPCs (by source and by day) | They do not depend on each other, so the screen waits for the slower one, not for both. |
| Full size proof photo | Android | Manuela Galarza | `Dispatchers.IO` to copy the gallery image, `Dispatchers.Default` to decode, rotate and compress | Reading a full size photo and scaling it to 1600 px | A full size photo takes a moment to decode, and doing it on the main thread froze the screen. |
| Sponsored Quest Opportunities | Android | Sharik Galviz | `coroutineScope` with three `async` requests, `Dispatchers.Default`, `Dispatchers.IO`. | Monthly completions, user profile and sponsored attempts are fetched concurrently; recommendation mapping runs on Default and file work on IO. | Independent requests overlap; processing and file access do not block the UI. |
| Notifications | Android | Sharik Galviz | Suspend functions, `viewModelScope`, repository/cache `Mutex`, `Dispatchers.IO`, shared `StateFlow`. | Remote reads and updates suspend; file work runs on IO; repository operations are serialized. | Prevents overlapping writes within the repository and keeps Home and Notifications in sync. Locking across network calls can delay concurrent operations. |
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
| Photo journal | Android | Manuela Galarza | Report in memory for 5 minutes, then the JSON file | The last Photo journal report | Going back and forth between Profile and the journal does not repeat the request. After 5 minutes it updates while the saved data is shown. |
| Photo journal images | Android | Manuela Galarza | Two levels: memory (40 MB) + disk (50 MB), keyed by storage path, not by signed URL | 360 px thumbnails and 1600 px detail images | A signed URL changes every time, so a URL key would never match. With the path as key, a photo already on the phone is never downloaded or signed again (see 3. Micro-optimization). |
| Sponsored Quest Opportunities | Android | Sharik Galviz | Per-user memory cache with five-minute TTL and JSON fallback. | User activity, eligibility inputs, recommendations and timestamp. | Reopening can avoid duplicate network calls; reconnection forces refresh. Month/activity invalidation and logout cleanup remain pending. |
| Notifications | Android | Sharik Galviz | One-minute memory freshness for optional cached fetches; network-first on tray entry; cache-first local access for persisted snapshots. | Notification list, pending read IDs and timestamp. | Avoids redundant disk access and JSON decoding without changing network freshness policy; account-switch isolation and logout cleanup need further validation. |

# Ethics Video and Project Board

Project Board: https://github.com/users/jdgutierrezr/projects/6

Ethics Video: https://youtu.be/ngYRU55c8zo