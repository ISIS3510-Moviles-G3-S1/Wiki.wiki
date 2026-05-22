# Sprint 4 - Final Deliverable

## 1. Implemented Features

### Sprint 2
<!-- Referencia al Sprint 2 Wiki — no se repite el contenido -->
> See Sprint 2 Wiki for full descriptions.

**QR code scanner for security buy/sell item**

This sensor-based functionality is a QR scanning feature. It uses the device's camera to capture and decode QR codes. This feature relies on a physical sensor, since the camera provides real-time input from the user's environment that the application processes to extract information. By integrating QR scanning, the app enables fast and seamless interactions, such as accessing specific listings or facilitating meetups, without requiring manual data entry. This improves usability and demonstrates effective use of hardware capabilities within the mobile platform.

**Selling count dashboard**

The functionality that answers a Type 2 business question is the selling count feature, which provides users with actionable information about their marketplace activity. This feature calculates how many items a seller has successfully sold by analyzing transaction data stored in Firestore, particularly confirmed meetup transactions associated with the seller. It is considered a Type 2 functionality because it delivers meaningful insights directly to the user, helping them understand their performance and make decisions, such as adjusting pricing or improving listings. By transforming backend data into user-facing insights, the feature enhances the overall value of the application.

**Automatic theme switching**

The context-aware functionality implemented is the automatic theme adaptation mechanism, which switches between light mode and dark mode depending on the time of day. The application uses the device's system time as contextual information to determine whether a day or night theme should be applied. This allows the interface to adapt dynamically without requiring user intervention. As a result, the app improves readability and visual comfort in different lighting conditions, providing a more personalized and seamless user experience. This functionality is considered context-aware because it continuously reacts to changes in the environment.

**Item AI tag generation**

This smart feature is AI-based tag generation for clothing items. When a user uploads a listing, the system automatically generates descriptive tags based on the content of the item, reducing the need for manual input. This feature is considered smart because it goes beyond simple data storage and uses intelligent processing to derive new information that enhances the listing. By improving the quality and consistency of tags, it also enhances search and recommendation capabilities within the app. This results in a more efficient and user-friendly listing creation process.

**AI Stylist**

The AI Stylist feature in UniMarket-Swift is an interactive chat assistant that helps users build outfits based on their preferences, budget, or a reference clothing photo. Through the chat interface, users can type prompts such as asking for a casual campus look or upload an image of an item they already own, and the system uses image analysis to identify details like clothing category, colors, style, and season. It then combines this context with the app's product catalog to generate personalized outfit advice and suggest matching items that users can view directly in the marketplace.

**Uploading photos with camera or gallery**

The photo upload feature in UniMarket-Swift allows users to add product images either by taking a new picture with the device camera or selecting existing images from the gallery, making the listing process more flexible and convenient. In the upload screen, users can choose up to five images, preview them before publishing, and remove any unwanted photo if needed. Gallery images are loaded through the system photo picker, while camera photos are captured using a custom image picker built with UIKit and then converted into app-ready image data. Once selected, the photos are compressed and prepared for upload as part of the product listing, ensuring they can be stored efficiently and displayed in the marketplace. This feature improves usability by giving sellers multiple ways to provide clear visuals of their items, which is essential for creating attractive and trustworthy listings.

**Personalized For You Page (FYP)**

This recommendation system delivers a personalized feed of listings based on user behavior, particularly favorites and associated item tags. It leverages user interaction data to infer preferences and surface relevant content without requiring explicit search. By automating discovery, the feature reduces user effort and increases engagement, helping users find items aligned with their interests. This demonstrates the use of data-driven personalization to improve content relevance and overall user experience.

**Season recommendations**
The Season For You feature is a personalized section on the home screen that highlights products matching the current season, helping users discover clothing that is more relevant to the time of year. The app automatically determines whether it is spring, summer, fall, or winter based on the current month, then filters marketplace listings by seasonal tags such as "spring," "summer," "fall," "winter," or "all-season." These selected items are presented in a horizontal scrollable layout with a title, subtitle, and seasonal icon to make the recommendations visually clear and easy to browse. If no listings match the current season, the feature falls back to showing general products, ensuring the section always remains useful. Overall, this feature improves product discovery by making the home feed feel more timely, curated, and relevant to users' seasonal needs.

**AI Photo Quality Analysis for Listings**

This AI-based functionality analyzes images during the listing creation process to detect issues such as blur, poor lighting, and improper framing. It processes visual input from the device's camera or uploaded photos to evaluate image quality in real time. By providing immediate feedback and actionable suggestions (e.g., hold the camera steady or adjust framing), the feature helps users improve their listings before publishing. This enhances overall marketplace quality, increases attractiveness of listings, and reduces friction by guiding users without requiring manual expertise.

**Smart Re-engagement Notifications**

This feature uses behavioral triggers to send notifications to users who have been inactive in creating listings for a defined period (e.g., 15 days). It relies on backend tracking of user activity and integrates with the device's notification system to deliver timely prompts. By nudging users to return and create new listings, the feature aims to increase platform activity and retention. It showcases how event-based automation can drive user re-engagement without requiring continuous user input.

### Sprint 3
<!-- Referencia al Sprint 3 Wiki — no se repite el contenido -->
> See Sprint 3 Wiki for full descriptions.

**Offline-first chat outbox**

This feature extends the chat experience so users can keep typing replies even with no connectivity. When a message is sent while offline, the app reserves a Firestore message ID up front, persists the outgoing record on disk under a per-user `PendingMessages` directory, and renders an optimistic bubble in the conversation with a clock icon next to the timestamp—mirroring the affordance pattern used by mainstream messaging apps. A connectivity-driven coordinator subscribes to network state and replays each queued record through Firestore on the next offline → online transition, after which the snapshot listener brings the same message back as `.delivered` and the clock icon flips to a checkmark in place. The feature was implemented by Felipe Mesa during Sprint 3 and ensures the chat thread stays usable on unstable campus Wi-Fi without losing user input.

**Offline-aware favorites and listing-management queues**

UniMarket-Swift extends Sprint 2's offline-listing-create queue with two additional file-backed queues that protect the most common buyer and seller actions on the marketplace. Save/unsave taps performed while offline are coalesced per product (last-write-wins) so re-toggling the same heart never grows the queue, and the saved-items list shows a small clock badge over hearts that haven't synced yet plus a "X favorites syncing" footer. On the seller side, listing edits, mark-as-sold toggles, and full deletes are queued as `PendingListingMutation` records, the affected listing card displays a "Pending sync" pill on its image header, and the syncer replays each record through `ProductService.updateProduct` / `deleteProduct` once connectivity returns. Together with the chat outbox, these protect four distinct views with their own per-feature offline affordances rather than a single global error message.

**In-memory caches for chat inbox and profile insights**

To reduce redundant Firestore reads and recomputations, UniMarket-Swift introduces two in-memory caches in Sprint 3. The chat inbox now consults a process-singleton `UserProfileCache` (backed by `NSCache`) before fetching the other-participant's `displayName` and `profilePic`, collapsing N user-doc reads on every conversations snapshot tick down to N unique-UID reads per TTL window. The Profile tab uses a small custom LRU (`ProfileInsightsLRU`, capacity 8) that memoizes `SustainabilityImpact.calculate` results keyed by a fingerprint of the sold-listings set, so tab re-entries and listing-event refreshes hit the cache instead of recomputing the same summary. Both caches are cleared at sign-out and described in §6.2 of this document.

**Chat-to-transaction conversion analytics (BQ#1)**

This feature closes the analytics loop end-to-end for a new Type 3 business question—whether buyers who tap "Message" from a listing detail go on to complete a transaction at a higher rate than buyers who only view it. The implementation adds a single buyer-side event (`chat_started_from_listing`) emitted synchronously on the Message tap, alongside the already-tracked `product_detail_viewed` (buyer) and `listing_marked_sold` (seller) events. All three carry `product_id` so a Firebase Analytics open-mode Funnel Exploration can join buyer- and seller-side events on the shared listing identity, producing a comparative chart inside the team's existing Sprint 2 dashboard.


### Sprint 4

**AI Outfit Stylist**

The AI Outfit Stylist is a new smart feature and view implemented in UniMarket that allows users to upload up to three clothing images for outfit analysis and styling recommendations. Unlike the listing creation flow, these images are not uploaded for selling purposes, but instead are used temporarily for AI-powered fashion assistance.

The feature analyzes the uploaded clothing items and generates:

detected clothing categories,
dominant colors,
outfit aesthetics and style,
outfit advice,
missing item suggestions,
and marketplace recommendation tags.

This feature was designed to satisfy multiple Sprint 4 technical requirements, including concurrency, local storage, caching, and eventual connectivity.

For concurrency and multithreading, the implementation uses Future.wait to process multiple images simultaneously and Flutter compute() isolates to perform CPU-intensive image preparation tasks without blocking the UI thread. This improves performance and keeps the application responsive during image analysis.

For local storage, outfit analyses and image paths are stored locally using Hive, allowing users to reopen previous analyses even after restarting the application. Local files are also used to persist image thumbnails and processed images on the device.

The feature also implements a cache-first strategy. Before making a new AI request, the application generates a cache key from the selected images and checks whether the same analysis already exists locally. If cached data is found, the result is loaded instantly without performing another API request, reducing processing time and unnecessary network usage.

To support eventual connectivity, the feature integrates connectivity_plus and an offline synchronization queue. If the user performs an outfit analysis while offline, the request is saved locally as pending and automatically synchronized once internet connectivity is restored.

Additionally, the AI Outfit Stylist integrates with the UniMarket marketplace by generating recommendation tags that can be used to suggest matching products from existing listings.

**[Feature name]**

> _Assigned to: [Name] | Platform: Flutter / Swift / Both_

[Description.]

**[Feature name]**

> _Assigned to: [Name] | Platform: Flutter / Swift / Both_

[Description.]

**[Feature name]**

> _Assigned to: [Name] | Platform: Flutter / Swift / Both_

[Description.]

**[Feature name]**

> _Assigned to: [Name] | Platform: Flutter / Swift / Both_

[Description.]

---

## 2. Implemented Business Questions

### Sprint 2
> See Sprint 2 Wiki for full descriptions.

- [BQ]
- [BQ]

### Sprint 3
> See Sprint 3 Wiki for full descriptions.

- [BQ]
- [BQ]
- [BQ]
- [BQ]
- [BQ]
- [BQ]

### Sprint 4

* [BQ text]
> [Type classification and justification. Describe what product or business decision the answer drives.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

---

## 3. Value Proposition

[Introduce UniMarket's positioning in one paragraph: who it serves, what problem it solves, and what makes it defensible against generic marketplaces.]

**Features that deliver the value:**

| Feature | Value delivered |
|---|---|
| [Feature] | [Concrete benefit to the user or platform] |
| [Feature] | [Concrete benefit] |
| [Feature] | [Concrete benefit] |

**Business questions that validate it:**

| BQ | Insight | Decision it enables |
|---|---|---|
| [BQ] | [What the data shows] | [Action the platform takes] |
| [BQ] | [What the data shows] | [Action the platform takes] |

**Revenue model:**
[Describe the monetization strategy and how the implemented features or collected data support it: e.g., sustainability data partnerships, premium seller tools, sponsored recommendations.]

---

## 4. Micro-optimization Strategies

### **Flutter**

**4.1.1 [Optimization name]**

**Problem identified:**
[Describe the bottleneck: e.g., redundant widget rebuilds, blocking computation on the main isolate, excessive Firestore reads on every frame, etc.]

**Profiling — Before:**

![Before](<!-- image URL -->)

[Describe what Flutter DevTools showed: frame render time, jank count, CPU samples, rebuild count, etc. Include concrete numbers.]

**Implementation:**

```dart
// Code before optimization
```

```dart
// Code after optimization
```

[Explain the technique applied and why it addresses the root cause. Note any trade-offs.]

**Profiling — After:**

![After](<!-- image URL -->)

[Quantify the improvement: "Frame time dropped from X ms to Y ms", "Rebuild count reduced from N to 1 per interaction", etc.]

---

**4.1.2 [Optimization name]**

**Problem identified:**
[Description.]

**Profiling — Before:**

![Before](<!-- image URL -->)

[Numbers and observations.]

**Implementation:**

```dart
// Before
```

```dart
// After
```

[Explanation.]

**Profiling — After:**

![After](<!-- image URL -->)

[Quantified improvement.]

---

### **Swift**

**4.2.1 [Optimization name]**

**Problem identified:**
[Describe the bottleneck: e.g., main-thread disk I/O, redundant recomputation, excessive Firestore round-trips, retain cycles causing memory growth, etc.]

**Profiling — Before:**

![Before](<!-- image URL -->)

[Describe what Xcode Instruments showed: Time Profiler call tree, Allocations track, Hangs track, Core Data / SwiftData fetch counts, etc. Include concrete numbers.]

**Implementation:**

```swift
// Code before optimization
```

```swift
// Code after optimization
```

[Explain the technique applied and why it addresses the root cause. Note any trade-offs.]

**Profiling — After:**

![After](<!-- image URL -->)

[Quantified improvement.]

---

**4.2.2 [Optimization name]**

**Problem identified:**
[Description.]

**Profiling — Before:**

![Before](<!-- image URL -->)

[Numbers and observations.]

**Implementation:**

```swift
// Before
```

```swift
// After
```

[Explanation.]

**Profiling — After:**

![After](<!-- image URL -->)

[Quantified improvement.]

---
## New views implemented
**AI Outfit Stylist View**

A new dedicated view called AI Outfit Stylist was implemented as part of Sprint 4. This screen provides users with an interactive AI-powered styling experience where they can upload clothing images and receive outfit analysis and fashion recommendations.

The view includes:

image selection and preview components,
AI outfit analysis generation,
loading and processing states,
locally saved outfit history,
cached analysis retrieval,
offline status handling,
and marketplace recommendation sections.

The screen was designed as a completely new workflow independent from the product listing flow already implemented in previous sprints. Users upload clothing images only for styling analysis purposes and not for marketplace publication.

The interface integrates multiple Sprint 4 technical requirements, including:

asynchronous image processing,
local persistence of outfit analyses,
cache-first loading strategies,
and eventual connectivity synchronization for offline requests.

Additionally, the view supports responsive UI updates, image previews, and navigation integration within the UniMarket application, providing a modern and intelligent user experience centered around AI-assisted fashion recommendations.

## Ethics Video