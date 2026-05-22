# Value Proposition

# Micro optimizations

#### 1. Use only the primary image in grid cards

In the past every product card creates a TabView carousel with ForEach(carouselImageURLs). In browse/search grids, users usually only need the first image. Replace the carousel there with one CachedRemoteImageView using product.primaryImageURL.

This caused unnecessary:

Image decoding
* Network/image cache access
* View hierarchy creation
* SwiftUI layout calculations
* Memory allocations
* CPU rendering work

Even though users typically only view the first image in browse/search grids.

**Previous Implementation**

Each product card rendered multiple images:

```swift
TabView {
    ForEach(carouselImageURLs, id: \.self) { imageURL in
        CachedRemoteImageView(url: imageURL)
    }
}
```

The main performance issue was that for every visible product card:

* Multiple CachedRemoteImageViews were created
* TabView gesture handling was initialized
* Several image URLs were processed
* Additional memory was allocated for carousel state

This became expensive when rendering many products in a scrolling grid.

**Profiling Results Before Optimization**
<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/9bb6079f-f3f5-45f5-bee3-d71a3a034de7" />

**CPU Usage Before**
* CPU usage around 63%
* Large spikes in rendering activity
* Observation

The app was spending significant CPU time rendering and managing multiple images per grid card.

**Memory Usage Before**
* Memory usage approached ~1 GB
This indicates unnecessary image allocations and retained UI state.

**Micro-Optimization Implemented**
Instead of rendering a carousel in grid cards, only the product’s primary image is rendered. The carousel behavior is reserved only for detail screens where users actually browse multiple images.

```swift
private var primaryImageURL: String? {
    if let url = product.imageURLs
        .map({ $0.trimmingCharacters(in: .whitespacesAndNewlines) })
        .first(where: { !$0.isEmpty }) {
        return url
    }

    if let fallback = product.imagePath?
        .trimmingCharacters(in: .whitespacesAndNewlines),
       !fallback.isEmpty {
        return fallback
    }

    return nil
}
```

The most important change was:
```swift
CachedRemoteImageView(url: primaryImageURL)
```

**Profiling Results After Optimization**

CPU:
<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/8560080b-dbe7-4262-afd8-0bd4acd98b51" />

Memory:
<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/9ee86345-88e4-45a0-b7b0-ec3f1d8fc7a5" />

After replacing the image carousel with a single primary image inside ProductGridCard, the application showed a significant improvement in rendering performance and memory efficiency. By removing the TabView and avoiding the creation of multiple image views per product card, the app reduced the amount of UI work performed during scrolling and initial grid rendering.

The profiling results demonstrated the following improvements:

* CPU usage decreased from approximately 63% to 16%.
* Memory usage decreased from approximately 1 GB to 561 MB.
* Fewer image views were created for each product card.
* The TabView carousel logic and gesture handling were eliminated from grid cells.
* The number of image decoding and rendering operations was reduced.
* SwiftUI performed fewer layout and state calculations during scrolling.
* Product grids became smoother and more responsive while browsing.
* Image loading and caching operations became more efficient.

Overall, the optimization substantially improved the app’s performance by simplifying the view hierarchy and reducing unnecessary rendering work. Since users primarily need to preview only the first image while browsing products, displaying a single primary image provided a more efficient solution without affecting the overall user experience.

**Why it works?**

This optimization works because it significantly reduces the amount of UI rendering and image processing performed for each product card in the browse and search grids. Previously, every card created a TabView carousel containing multiple CachedRemoteImageView instances, which increased CPU usage, memory allocation, image decoding, and SwiftUI layout calculations. Since users typically only need to see the first image while browsing products, rendering multiple images and carousel gestures introduced unnecessary overhead. By replacing the carousel with a single CachedRemoteImageView using only product.primaryImageURL, the app now creates fewer views, performs fewer image loading operations, and reduces rendering complexity. As a result, scrolling becomes smoother, memory consumption decreases, and CPU usage is significantly improved, making the interface more efficient and responsive.

**2. Replacing HStack with LazyHStack in Horizontal Product Rails**

The horizontal product sections were originally built using HStack inside a horizontal ScrollView. This meant that every product card in the rail could be created immediately, even if most of the cards were off-screen and not visible to the user. This increased memory usage, CPU work, SwiftUI layout calculations, and image loading overhead.

**Previous Implementation**

```swift
HStack(spacing: 14) {
    ForEach(products) { product in
        NavigationLink {
            ProductDetailView(product: product)
        } label: {
            ProductGridCard(
                product: product,
                onTapFavorite: {
                    productStore.toggleFavorite(for: product)
                },
                onTapCard: {}
            )
            .frame(width: 220)
        }
        .buttonStyle(.plain)
    }
}
```

**Profiling Results Before Optimization**
CPU: 

<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/aa113630-793c-4695-ac66-ebcf7549399e" />

Memory:

<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/bc5a4fc8-1968-4319-a658-4dc8a659b32e" />

Before the optimization, memory usage was approximately 463 MB, and CPU usage reached approximately 22% while rendering the horizontal product rail.

**Micro-Optimization Implemented**
The HStack was replaced with LazyHStack, allowing SwiftUI to create product cards only when they are needed on screen.

```swift
LazyHStack(spacing: 14) {
    ForEach(products) { product in
        NavigationLink {
            ProductDetailView(product: product)
        } label: {
            ProductGridCard(
                product: product,
                onTapFavorite: {
                    productStore.toggleFavorite(for: product)
                },
                onTapCard: {}
            )
            .frame(width: 220)
        }
        .buttonStyle(.plain)
    }
}
```

**Profiling Results After Optimization**

CPU:
<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/8a364440-a378-47d9-9640-dcc2f7bfa445" />

Memory:
<img width="2048" height="600" alt="image" src="https://github.com/user-attachments/assets/52595d5c-62f9-4f7c-b1d7-154ea25ab5fc" />

After replacing HStack with LazyHStack, the application showed a noticeable reduction in both memory usage and CPU activity during the rendering of horizontal product rails. Because views are now created lazily only when they are about to appear on screen, the app performs less work during the initial rendering process and while scrolling through products.

The profiling results demonstrated the following improvements:

* Memory usage decreased from approximately 463 MB to 325 MB.
* CPU usage decreased from approximately 22% to 3%.
* Fewer ProductGridCard views were instantiated simultaneously.
* Off-screen product cards were no longer rendered unnecessarily.
* Initial loading of horizontal product sections became more lightweight.
* Scrolling performance became smoother and more responsive.
* The number of layout calculations and image-loading operations was reduced.

Overall, the optimization significantly improved rendering efficiency by minimizing unnecessary view creation and resource allocation. Using LazyHStack allowed the application to scale more efficiently when displaying larger product collections, while maintaining the same visual behavior and user experience.

**Why this works?**

This optimization works because LazyHStack delays the creation of views until they are close to appearing on screen, instead of building every product card immediately. In a horizontal product rail, only a small number of items are visible at one time, so creating all cards upfront is unnecessary. By using LazyHStack, the app reduces the number of active ProductGridCard views, image views, navigation links, and layout calculations created during initial rendering. This lowers memory consumption, reduces CPU work, and improves responsiveness when loading or scrolling through product sections.

# Features implemented

# Strategies implemented

# Views Implemented

## iOS

**Cart View**

<img width="368" height="776" alt="image" src="https://github.com/user-attachments/assets/e3b81978-6e11-45b0-959e-366e5d9364c0" />

**Checkout View**

<img width="378" height="784" alt="image" src="https://github.com/user-attachments/assets/4561eb89-3678-4c3d-990b-135dc07630d3" />


# Business Questions

1. How does interaction with the AI chatbot stylist influence user engagement and purchase-related behavior?

This Business Question aims to evaluate whether the AI chatbot stylist positively impacts user engagement and purchase-related behavior within the application by analyzing if users who interact with the chatbot view more products, favorite more items, spend more time exploring the platform, or are more likely to complete actions such as listing submissions or purchases compared to users who do not use the feature. This is considered a Type 3 analytics question because it focuses on assessing whether the AI chatbot stylist contributes meaningful value to the application and improves both the user experience and business-related outcomes. To support this analysis, the analytics pipeline tracks chatbot-related events such as opening the chatbot, sending messages, and interacting with chatbot recommendations, and links them with other engagement events already collected in Firebase Analytics, including product_detail_viewed, favorite_toggled, and listing-related actions. By comparing behavioral patterns between chatbot users and non-chatbot users, the analysis helps determine whether the feature effectively increases engagement, encourages interaction with products, and contributes positively to overall platform activity.


# Past Sprints

## Sprint 2

QR code scanner for security buy/sell item

This sensor-based functionality is a QR scanning feature. It uses the device's camera to capture and decode QR codes. This feature relies on a physical sensor, since the camera provides real-time input from the user's environment that the application processes to extract information. By integrating QR scanning, the app enables fast and seamless interactions, such as accessing specific listings or facilitating meetups, without requiring manual data entry. This improves usability and demonstrates effective use of hardware capabilities within the mobile platform.

Selling count dashboard

The functionality that answers a Type 2 business question is the selling count feature, which provides users with actionable information about their marketplace activity. This feature calculates how many items a seller has successfully sold by analyzing transaction data stored in Firestore, particularly confirmed meetup transactions associated with the seller. It is considered a Type 2 functionality because it delivers meaningful insights directly to the user, helping them understand their performance and make decisions, such as adjusting pricing or improving listings. By transforming backend data into user-facing insights, the feature enhances the overall value of the application.

Automatic theme switching

The context-aware functionality implemented is the automatic theme adaptation mechanism, which switches between light mode and dark mode depending on the time of day. The application uses the device's system time as contextual information to determine whether a day or night theme should be applied. This allows the interface to adapt dynamically without requiring user intervention. As a result, the app improves readability and visual comfort in different lighting conditions, providing a more personalized and seamless user experience. This functionality is considered context-aware because it continuously reacts to changes in the environment.

Item AI tag generation

This smart feature is AI-based tag generation for clothing items. When a user uploads a listing, the system automatically generates descriptive tags based on the content of the item, reducing the need for manual input. This feature is considered smart because it goes beyond simple data storage and uses intelligent processing to derive new information that enhances the listing. By improving the quality and consistency of tags, it also enhances search and recommendation capabilities within the app. This results in a more efficient and user-friendly listing creation process.

AI Stylist

The AI Stylist feature in UniMarket-Swift is an interactive chat assistant that helps users build outfits based on their preferences, budget, or a reference clothing photo. Through the chat interface, users can type prompts such as asking for a casual campus look or upload an image of an item they already own, and the system uses image analysis to identify details like clothing category, colors, style, and season. It then combines this context with the app's product catalog to generate personalized outfit advice and suggest matching items that users can view directly in the marketplace.

Uploading photos with camera or gallery

The photo upload feature in UniMarket-Swift allows users to add product images either by taking a new picture with the device camera or selecting existing images from the gallery, making the listing process more flexible and convenient. In the upload screen, users can choose up to five images, preview them before publishing, and remove any unwanted photo if needed. Gallery images are loaded through the system photo picker, while camera photos are captured using a custom image picker built with UIKit and then converted into app-ready image data. Once selected, the photos are compressed and prepared for upload as part of the product listing, ensuring they can be stored efficiently and displayed in the marketplace. This feature improves usability by giving sellers multiple ways to provide clear visuals of their items, which is essential for creating attractive and trustworthy listings.

Personalized For You Page (FYP)

This recommendation system delivers a personalized feed of listings based on user behavior, particularly favorites and associated item tags. It leverages user interaction data to infer preferences and surface relevant content without requiring explicit search. By automating discovery, the feature reduces user effort and increases engagement, helping users find items aligned with their interests. This demonstrates the use of data-driven personalization to improve content relevance and overall user experience.

Season recommendations The Season For You feature is a personalized section on the home screen that highlights products matching the current season, helping users discover clothing that is more relevant to the time of year. The app automatically determines whether it is spring, summer, fall, or winter based on the current month, then filters marketplace listings by seasonal tags such as "spring," "summer," "fall," "winter," or "all-season." These selected items are presented in a horizontal scrollable layout with a title, subtitle, and seasonal icon to make the recommendations visually clear and easy to browse. If no listings match the current season, the feature falls back to showing general products, ensuring the section always remains useful. Overall, this feature improves product discovery by making the home feed feel more timely, curated, and relevant to users' seasonal needs.

AI Photo Quality Analysis for Listings

This AI-based functionality analyzes images during the listing creation process to detect issues such as blur, poor lighting, and improper framing. It processes visual input from the device's camera or uploaded photos to evaluate image quality in real time. By providing immediate feedback and actionable suggestions (e.g., hold the camera steady or adjust framing), the feature helps users improve their listings before publishing. This enhances overall marketplace quality, increases attractiveness of listings, and reduces friction by guiding users without requiring manual expertise.

Smart Re-engagement Notifications

This feature uses behavioral triggers to send notifications to users who have been inactive in creating listings for a defined period (e.g., 15 days). It relies on backend tracking of user activity and integrates with the device's notification system to deliver timely prompts. By nudging users to return and create new listings, the feature aims to increase platform activity and retention. It showcases how event-based automation can drive user re-engagement without requiring continuous user input.


## Sprint 3

**Offline-first chat outbox**

This feature extends the chat experience so users can keep typing replies even with no connectivity. When a message is sent while offline, the app reserves a Firestore message ID up front, persists the outgoing record on disk under a per-user `PendingMessages` directory, and renders an optimistic bubble in the conversation with a clock icon next to the timestamp—mirroring the affordance pattern used by mainstream messaging apps. A connectivity-driven coordinator subscribes to network state and replays each queued record through Firestore on the next offline → online transition, after which the snapshot listener brings the same message back as `.delivered` and the clock icon flips to a checkmark in place. The feature was implemented by Felipe Mesa during Sprint 3 and ensures the chat thread stays usable on unstable campus Wi-Fi without losing user input.

**Offline-aware favorites and listing-management queues**

UniMarket-Swift extends Sprint 2's offline-listing-create queue with two additional file-backed queues that protect the most common buyer and seller actions on the marketplace. Save/unsave taps performed while offline are coalesced per product (last-write-wins) so re-toggling the same heart never grows the queue, and the saved-items list shows a small clock badge over hearts that haven't synced yet plus a "X favorites syncing" footer. On the seller side, listing edits, mark-as-sold toggles, and full deletes are queued as `PendingListingMutation` records, the affected listing card displays a "Pending sync" pill on its image header, and the syncer replays each record through `ProductService.updateProduct` / `deleteProduct` once connectivity returns. Together with the chat outbox, these protect four distinct views with their own per-feature offline affordances rather than a single global error message.

**In-memory caches for chat inbox and profile insights**

To reduce redundant Firestore reads and recomputations, UniMarket-Swift introduces two in-memory caches in Sprint 3. The chat inbox now consults a process-singleton `UserProfileCache` (backed by `NSCache`) before fetching the other-participant's `displayName` and `profilePic`, collapsing N user-doc reads on every conversations snapshot tick down to N unique-UID reads per TTL window. The Profile tab uses a small custom LRU (`ProfileInsightsLRU`, capacity 8) that memoizes `SustainabilityImpact.calculate` results keyed by a fingerprint of the sold-listings set, so tab re-entries and listing-event refreshes hit the cache instead of recomputing the same summary. Both caches are cleared at sign-out and described in §6.2 of this document.

**Chat-to-transaction conversion analytics (BQ#1)**

This feature closes the analytics loop end-to-end for a new Type 3 business question—whether buyers who tap "Message" from a listing detail go on to complete a transaction at a higher rate than buyers who only view it. The implementation adds a single buyer-side event (`chat_started_from_listing`) emitted synchronously on the Message tap, alongside the already-tracked `product_detail_viewed` (buyer) and `listing_marked_sold` (seller) events. All three carry `product_id` so a Firebase Analytics open-mode Funnel Exploration can join buyer- and seller-side events on the shared listing identity, producing a comparative chart inside the team's existing Sprint 2 dashboard.


## 2. Implemented Business Questions

* How many of the items recommended to the user match their registered style preferences and size?
> This type 2 question, if a good amount of the recommended items match the user's preferred style and size, those items are prioritized and labeled as "For You." If there aren't a good amount of items that match, the system adjusts the recommendation algorithm and may notify the user when items that adjust to their preferences become available. The answer to this question leads to real-time ranking adjustments and personalized notifications, and aims to improve daily user experience through smarter recommendations.

* How does user engagement with products (clicks and favorites) differ between the For You page and the Search page?
> This Type 3 question evaluates whether a specific product feature, the For You page, is actually delivering value to users, rather than simply describing behavior or diagnosing an issue. By comparing product engagement (clicks, saves, and purchases) between the For You page and the Search page, the question assesses the effectiveness of personalized recommendations versus standard search in driving meaningful user interactions. It uses engagement as a proxy for user value, since higher interaction and conversion rates indicate that users are finding items that better match their preferences. Additionally, the comparative nature of the question provides a clear benchmark, allowing us to determine whether the feature improves the user experience or not. This makes it directly actionable for product decisions, such as whether to invest further in personalization, adjust the feature, or rethink its role in the platform.

* How effectively do users who engage with AI tagging go on to successfully create a listing?
> This Type 3 question evaluates whether the AI tagging feature is truly helping users complete the listing process, rather than just being used. By examining how often users who interact with AI tagging end up successfully creating a listing, the analysis measures the feature's real impact on user outcomes. This conversion serves as a proxy for effectiveness, since a valuable feature should facilitate progression through the listing flow. If many users engage with AI tagging but do not complete a listing, it may indicate friction in the process or limited usefulness of the feature. This makes the insight actionable, guiding decisions such as improving the post-tagging experience, simplifying the flow, or redesigning how AI-generated information supports users during listing creation.

* How long has it been since the user's last meaningful interaction with the app (such as buying, liking, or selling an item)?
> This is a type 2 question because it focuses on improving user experience through behavioral monitoring over time rather than simply counting events. By tracking the time elapsed since the user's last interaction, the system can identify periods of inactivity and respond accordingly. For example, if the user has not engaged with the app for a defined threshold (e.g., 5 days), the system can trigger a personalized re-engagement notification such as "New items are waiting for you." On the other hand, if the user is consistently active, no notification is sent to avoid unnecessary interruptions.

* Which clothing categories generate the highest collective environmental impact (CO₂ saved, water saved) per transaction, and how can UniMarket monetize this data through partnerships with sustainability organizations or ESG-focused brands?
> This is a Type 4 question because it goes beyond improving internal decisions and instead turns UniMarket's data into a monetizable asset. The platform leverages unique, transaction-based environmental impact data (CO₂, water, waste) to create value for external stakeholders such as sustainability organizations, brands, and institutions, enabling new revenue streams through data sharing, partnerships, and insights commercialization.

* Does initiating a chat from a listing detail predict a completed transaction (mark-as-sold)?
> This Type 3 question evaluates whether the in-app chat initiated from a product listing is the marketplace's dominant conversion signal, rather than just measuring raw usage. If listings that received at least one chat-start convert to mark-sold at a materially higher rate than listings that only received a product view, the chat affordance deserves greater UI prominence. If the lift is negligible, the platform should fast-path buyers to QR-confirmed pickup instead. The answer is directly actionable for prioritization and UI hierarchy.

## 3. Multi-threading/concurrency Strategy
### **Flutter**
**3.1.1 AI tag generation feature**

UniMarket implements a concurrent **AI tag generation feature** that efficiently processes multiple images while maintaining a responsive user interface. When a listing is created, the app analyzes several images in parallel using asynchronous programming with _Future.wait_, allowing multiple AI requests to be executed concurrently instead of sequentially:

```dart
final rawTagMaps = await Future.wait(tagMapTasks);
```

This significantly reduces processing time when handling multiple images. After receiving the results, the app performs a computationally intensive task—merging and deduplicating the generated tags. To prevent blocking the main UI thread, this operation is executed in a separate _isolate_ using Flutter's compute function:

```dart
final generatedTags = await compute(
  _mergeAndFlattenTagMapsIsolate,
  serializableTagMaps,
);
```

The __mergeAndFlattenTagMapsIsolate_ function runs in the background, handling data processing independently from the UI thread. 
```dart
List<String> _mergeAndFlattenTagMapsIsolate(List<Map<String, List<String>>> tagMaps) {
  final output = <String>[];

  for (final tagMap in tagMaps) {
    for (final key in const ['category', 'color', 'style', 'pattern']) {
      output.addAll(tagMap[key] ?? const []);
    }
  }

  final deduped = <String>[];
  for (final tag in output) {
    final value = tag.trim();
    if (value.isEmpty) continue;
    if (!deduped.contains(value)) {
      deduped.add(value);
    }
  }

  return deduped;
}
```
By combining parallel asynchronous execution with isolate-based background processing, the AI tag generation feature ensures high performance and smooth user experience even when processing multiple images.

**3.1.2 For You Recommendations: Concurrent Task Results Combination**

UniMarket's For You recommendations feature leverages concurrent asynchronous programming to efficiently generate personalized product suggestions. The app computes several recommendation tasks in parallel—such as matches by favorites, recent searches, and product tags—using Dart's Future and async/await. Each task runs independently, and their results are combined once all complete:

```dart
final results = await Future.wait([favoritesTask, recentSearchesTask, tagsTask]);
final recommendations = results.expand((list) => list).toList();
```
This approach allows the app to quickly aggregate multiple sources of recommendation data, improving responsiveness and ensuring that the final ranking reflects all relevant user interactions.

**3.1.3 Search: Background Processing with Isolates**

To maintain a smooth and responsive user interface during search operations, UniMarket offloads heavy filtering and matching logic to a background isolate. When a search is performed, the app spawns a Dart Isolate to process the query and product list outside the main UI thread:
```dart
await Isolate.spawn(_searchIsolateEntry, [query, _listings, receivePort.sendPort]);
```
The isolate filters and matches products, then sends the results back to the main thread for display. This strategy prevents UI blocking, allowing users to interact with the app seamlessly even when searching large catalogs.

**3.1.4 Auth Stream**

SessionViewModel subscribes to Firebase's authStateChanges() Stream in its constructor. This is a long-lived async Stream that emits a User? event every time the authentication state changes (login, logout, token refresh) without blocking the main thread. The callback _handleAuthState is invoked asynchronously, hydrates the user, and calls notifyListeners() to update the UI via Provider:
```dart
_authSubscription = _auth.authStateChanges().listen(
  _handleAuthState,
  onError: (_, __) {
    _setError('Session error. Please try again');
    _setLoading(false);
  },
);
```
signIn() and signUp() are Futures with async/await and error handlers, covering the full rubric chain (Future → Future with handler → Future + async/await):
```dart
Future<void> signIn({required String email, required String password}) async {
  _setLoading(true);
  _setError(null);
  try {
    final credential = await _auth.signInWithEmailAndPassword(
      email: email,
      password: password,
    );
    final user = await _hydrateUser(credential.user!);
    await _updateLastLogin(user.uid);
    _setUser(user);
  } on FirebaseAuthException catch (e) {
    final failure = AuthFailure.fromFirebaseException(e);
    _setError(failure.message);
    throw failure;
  } finally {
    _setLoading(false);
  }
}
```


### **Swift**
**3.2.1 Recommendations Engine with Tasks**

In buildRecommendations, there are computed four independent values:

```swift
async let favoriteTagWeights = computeFavoriteTagWeights(from: products)
async let recentSearchTerms = computeRecentSearchTerms(from: recentSearches)
async let preferredConditions = computePreferredConditions(from: products)
async let averageFavoritePrice = computeAverageFavoritePrice(from: products)
```

This means Swift starts all four operations concurrently instead of one after another.

Then the system wait for all of them to be computed:

```swift
let signals = await RecommendationSignals(
    favoriteTagWeights: favoriteTagWeights,
    recentSearchTerms: recentSearchTerms,
    preferredConditions: preferredConditions,
    averageFavoritePrice: averageFavoritePrice
)
```

We use async let to parallelize the preparation of recommendation signals. Since favorite tag weights, recent search terms, preferred conditions, and average favorite price do not depend on each other, they can be computed at the same time. This reduces total waiting time compared with computing them sequentially.

After signals are built, you score each non-favorite product using a task group:
```swift
return await withTaskGroup(of: (Product, Int)?.self, returning: [Product].self) { group in
    for product in products where !product.isFavorite {
        group.addTask {
            let score = await recommendationScore(for: product, signals: signals)
            guard score > 0 else { return nil }
            return (product, score)
        }
    }

    var rankedProducts: [(product: Product, score: Int)] = []
    for await candidate in group {
        guard let candidate else { continue }
        rankedProducts.append(candidate)
    }

    return rankedProducts
        .sorted { lhs, rhs in
            if lhs.score == rhs.score {
                return lhs.product.createdAt > rhs.product.createdAt
            }
            return lhs.score > rhs.score
        }
        .map(\.product)
}
```

We use withTaskGroup to score products concurrently. Each product is evaluated in its own child task, which makes the recommendation engine scalable because multiple products can be scored at the same time. After all tasks finish, I collect the results, sort them by score, and return the ranked products.

**Dispatch Queue in the Browse Search**

In the Browse​Search​View​Model, Dispatch​Queue is used to keep the browse search experience responsive while filtering and sorting products. The view model creates a dedicated background queue (search​Queue) to run the search logic away from the main thread, which prevents the interface from freezing when users change the query, tags, price range, or other filters. It also uses a Dispatch​Work​Item to cancel older search tasks when a new search is triggered, so only the most recent filter request is applied. Once the background filtering is finished, the results are sent back to Dispatch​Queue​.main to safely update the UI-related properties such as filtered​Products and is​Searching. This approach improves performance and ensures the browse screen feels smooth and up to date as users interact with the search controls.


**3.2.3 AI Tag Generation with Async/Await**

UniMarket implements a multi-threading strategy in the AI tag generation feature using Swift's structured concurrency model. When a user uploads a clothing photo, the network request to the external AI service is performed inside a background task using async/await, ensuring that the main thread remains free and the interface stays fully responsive during processing.
The call to the AI tagging service is executed in a background context using Task with an input/output workload:

```swift
Task {
    isLoading = true
    let start = Date()
    do {
        let tags = try await AITaggingService.shared.generateTags(from: image)
        let durationMs = Int(Date().timeIntervalSince(start) * 1000)
        await MainActor.run {
            self.generatedTags = tags
            self.isLoading = false
        }
        AnalyticsService.shared.track(
            .aiTaggingCompleted(durationMs: durationMs, tagCount: tags.count)
        )
    } catch {
        await MainActor.run {
            self.errorMessage = error.localizedDescription
            self.isLoading = false
        }
    }
}
```

The network call runs off the main thread, and once the result is ready, `MainActor.run` ensures that the UI properties (generatedTags, isLoading) are updated safely on the main thread. This pattern follows Swift's structured concurrency model and prevents data races when publishing state changes to SwiftUI views. Additionally, the elapsed time between the start of the request and the arrival of the response is measured in milliseconds and tracked as an analytics event, directly feeding the Type 1 business question about average AI processing time.

**3.2.4 Parallel Listing-Image Upload with `withThrowingTaskGroup`**

When a user publishes a listing with multiple photos, the original implementation uploaded each image to Firebase Storage one after another, so total upload time grew linearly with photo count. UniMarket-Swift now performs all image uploads in parallel using `withThrowingTaskGroup`, with each image becoming its own child task. Each result is tagged with its original index and the results are re-sorted afterwards so the user's chosen photo order is preserved:

```swift
let imageURLs: [String] = try await withThrowingTaskGroup(of: (Int, String).self) { group in
    for (index, imageData) in input.imagesData.enumerated() {
        guard let uiImage = UIImage(data: imageData) else { continue }
        group.addTask {
            let url = try await ImageUploadService.uploadListingImage(
                uiImage,
                listingId: realListingID,
                index: index
            )
            return (index, url)
        }
    }
    var results: [(Int, String)] = []
    for try await pair in group {
        results.append(pair)
    }
    return results.sorted { $0.0 < $1.0 }.map(\.1)
}
```

The same shape is reused inside `ChatStore.sendImageMessage` for chat image uploads. `withThrowingTaskGroup` was chosen over `async let` because the number of children is dynamic (1–5 photos, decided at runtime) and the group naturally short-circuits on the first failure, surfacing it as a thrown error to the caller without leaking partially-uploaded blobs into success state.

**3.2.5 Streaming LLM Responses with `URLSession.bytes` + `AsyncThrowingStream`**

The Profile tab's personalized eco-message and sustainability-impact insight are produced by an LLM call (`OpenRouterService`) that takes 3–5 seconds end-to-end. Waiting for the full payload would freeze the impact card on the cached value while the call completes. Instead, the response is streamed token-by-token using `URLSession.bytes` and surfaced as an `AsyncThrowingStream<String, Error>`:

```swift
for try await chunk in OpenRouterService.shared.streamImpactInsight(prompt: prompt) {
    buffer += chunk
    impactMessage = buffer
}
```

The network read happens off the main actor inside `URLSession.bytes`, but each chunk is consumed on `@MainActor` and appended to the `@Published impactMessage`, so the UI types out the response as it arrives—first token visible in ~400 ms instead of waiting ~3–5 s for the complete payload. The same pattern is reused for `streamEcoRecommendation`, and the warm `OpenRouterService.shared` URL session is shared across both endpoints so the second call reuses the existing TLS connection.

**3.2.6 Login-Time Profile Preload with `Task.detached(priority: .background)`**

After a successful login, `ProfileInsightsPreloader.preloadAfterLogin` warms the eco-message and sustainability-impact caches in the background, before the user ever opens the Profile tab. The work is launched on `Task.detached(priority: .background)` so it lives outside the calling actor's hierarchy and runs on the background-QoS global executor:

```swift
Task.detached(priority: .background) {
    for _ in 0..<20 {
        let ready = await MainActor.run {
            session.currentUser != nil && !productStore.products.isEmpty
        }
        if ready { break }
        try? await Task.sleep(nanoseconds: 250_000_000)
    }
    // … run preloadEco / preloadImpact off the main actor …
}
```

`Task.detached` is the right tool here because the work explicitly should *not* inherit the calling actor's priority or task-local state—the user is on the home screen and the preload is opportunistic. Using a regular `Task { }` would inherit `@MainActor` and serialize behind UI updates; `Task.detached(priority: .background)` yields to anything user-initiated like scrolling.

**3.2.7 Login Bootstrap with `async let` Returning a Typed Tuple**

`LoginBootstrapper.runAfterLogin` runs three independent post-login fetches (saved-items prefetch, prefs-warming, last-active-conversation hydration) in parallel using `async let` and merges the results into a single tuple:

```swift
async let savedItems = LoginBootstrapper.fetchSavedItems(uid: uid)
async let prefs = LoginBootstrapper.fetchPrefs(uid: uid)
async let lastConversation = LoginBootstrapper.fetchLastActiveConversation(uid: uid)

let bundle = await (savedItems, prefs, lastConversation)
```

Because the three calls are independent, `async let` runs them concurrently and the total post-login wait collapses to roughly the slowest of the three rather than their sum. This is preferred over `withTaskGroup` because the result count is fixed and the typed tuple is easier to destructure than collecting heterogeneous values from a group.

**3.2.8 Image Prefetching at Launch — Kingfisher `ImagePrefetcher`**

`ProductStore.prefetchImages(for:)` warms the Kingfisher disk cache for the first 12 listing images as soon as the home feed snapshot arrives, so the user sees images instantly when scrolling instead of triggering 12 sequential network requests. The prefetcher runs on its own background dispatch queue managed by Kingfisher and is cancelled and re-armed every time the feed updates so we never duplicate in-flight downloads:

```swift
func prefetchImages(for products: [Product]) {
    let urls = products
        .flatMap { $0.imageURLs }
        .prefix(12)
        .compactMap { URL(string: $0) }
    imagePrefetcher?.stop()
    imagePrefetcher = ImagePrefetcher(urls: Array(urls))
    imagePrefetcher?.start()
}
```

**3.2.9 Off-Main Disk I/O for Pending Queue Syncers**

Each `Pending*Syncer` introduced in Sprint 3 (`PendingListingsSyncer`, `PendingChatMessagesSyncer`, `PendingFavoritesSyncer`, `PendingListingMutationsSyncer`) is `@MainActor`-isolated so its `@Published` count and ID-set properties can be safely observed by SwiftUI banners. The underlying file-backed stores, however, perform synchronous reads that can include multi-megabyte JPEG sidecars (for the listings queue). Each disk operation is therefore wrapped in `Task.detached(priority: .utility)` so file I/O never blocks the main thread:

```swift
let materializeTask = Task.detached(priority: .utility) {
    try PendingListingsStore.shared.materialize(record)
}
let input = try await materializeTask.value
_ = try await ProductService.shared.createProduct(input: input)
```

`utility` priority is the right QoS: this is background work the user has implicitly requested by tapping Publish (or Send, or the heart icon), but it's not foreground-critical—the user has already moved on—and it should yield to anything user-initiated like scrolling.


## 4. Local Storage Strategy
### **Flutter**
**4.1.1 SharedPreference theme settings**

UniMarket implements a local storage strategy using _SharedPreferences_ to persist lightweight user settings, specifically the application's**theme mode (light, dark, or automatic)**. This approach allows the app to store the user's preference locally on the device, ensuring that the selected theme is maintained across app restarts without requiring any backend interaction. When the user changes the theme, the selected mode is saved as a string value using a unique key, enabling quick and efficient retrieval later:
```dart
final prefs = await SharedPreferences.getInstance();
await prefs.setString(
  _themeSelectionStorageKeyForScope(_currentPreferenceScope()),
  mode.name,
);
```
On application startup or when the user session changes, the app retrieves the stored preference and restores the corresponding theme strategy, ensuring a consistent user experience:
```dart
final prefs = await SharedPreferences.getInstance();
final storedValue = prefs.getString(
  _themeSelectionStorageKeyForScope(scope),
);
```
This value is then used to reapply the correct theme configuration (light, dark, or automatic), which updates the UI accordingly. By using SharedPreferences, UniMarket leverages a lightweight key-value storage mechanism that is fast, persistent, and well-suited for small configuration data, making it an appropriate choice for managing user interface preferences in an offline-first environment.

**4.1.2 Hive for draft listing + pending operations**

UniMarket implements a local storage strategy using _Hive_, a lightweight key-value database, to persist both **listing drafts and pending operations** required for eventual connectivity. Hive enables the application to store structured data locally on the device, ensuring that user input is not lost when the app is closed or when connectivity is unavailable. For draft listings, all relevant fields—including title, description, price, condition, tags, and selected image paths—are stored locally using a user-specific key. This allows users to leave the listing creation process and later resume it seamlessly. The draft is saved in Hive as a map of values:
```dart
await box.put(key, {
  'userId': userId,
  'title': title,
  'description': description,
  'price': price,
  'condition': condition,
  'exchangeType': exchangeType,
  'tags': tags,
  'tagsInput': tagsInput,
  'imagePaths': imagePaths,
  'status': 'pending',
  'updatedAt': now,
});
```
When the user returns to the listing screen, the app checks for an existing draft and retrieves it from Hive:
```dart
final raw = box.get(key);
if (raw is! Map) return null;
return Map<String, dynamic>.from(raw);
```
If a draft is found, the application presents a notification/dialog to the user, asking whether they want to restore the previous draft or discard it. This ensures that users remain in control of their data while still benefiting from automatic persistence.

In addition to draft storage, Hive is also used to support eventual connectivity by storing pending operations performed while offline. Actions such as creating, updating, or deleting a listing are saved locally with specific operation types:
```dart
static const String _typeCreate = 'pending_create';
static const String _typeUpdate = 'pending_update';
static const String _typeDelete = 'pending_delete';
```
When the device is offline, operations are serialized and added to a local queue:
```dart
await _enqueueOperation({
  'opId': _operationId(),
  'type': _typeCreate,
  'listingId': localId,
  'sellerId': user.uid,
  'listing': _serializeListingForQueue(listing, sellerId: user.uid),
  'imagePaths': images.map((e) => e.path).toList(),
  'queuedAt': DateTime.now().toUtc().toIso8601String(),
});
```
These queued operations are later synchronized with Firebase when connectivity is restored. By combining draft persistence and offline operation queuing in Hive, UniMarket ensures data reliability, supports offline-first interaction, and provides a smooth and resilient user experience.


**4.1.3 Hive for For You Page Persistence + Likes**

UniMarket leverages Hive, a lightweight key-value database, to persist relational data for the "For You" page, ensuring that user preferences and likes are retained across sessions. This approach allows the application to provide a seamless and personalized experience, even when the app is closed or reopened.

For You Page Data Persistence
The "For You" page dynamically displays personalized recommendations based on user preferences. To ensure that these recommendations remain consistent across sessions, the relational data for the "For You" page is stored locally in Hive. Each recommendation is saved with its associated metadata, including the user's like status, using a unique key:

```dart
Future<void> addRelation({required String favId, required String fypItemId}) async {
  final box = await _box();
  final current = box.get(favId)?.cast<String>() ?? <String>[];
  if (!current.contains(fypItemId)) {
    current.add(fypItemId);
    await box.put(favId, current);
  }
}
```

When the user navigates back to the "For You" page, the app retrieves the stored data from Hive:

```dart
Future<List<String>> getRelationsByFavId(String favId) async {
  final box = await _box();
  return box.get(favId)?.cast<String>() ?? <String>[];
}
```

This ensures that the recommendations and their associated like statuses are restored, providing a consistent user experience.

**Like Status Management**
User interactions, such as liking or unliking a recommendation, are immediately reflected in the local Hive database. This ensures that the like status is preserved even if the app is closed or the device goes offline:
```dart
Future<void> removeRelation({required String favId, required String fypItemId}) async {
  final box = await _box();
  final current = box.get(favId)?.cast<String>() ?? <String>[];
  current.remove(fypItemId);
  await box.put(favId, current);
}
```

**Offline-First Strategy**
When the device is offline, the app continues to use the locally stored data to display recommendations and manage likes. Any changes made while offline, such as liking or unliking a recommendation, are queued locally and synchronized with Firebase when connectivity is restored. This ensures that the user's preferences are always up-to-date, regardless of their connectivity status. By using Hive to persist relational data for the "For You" page, UniMarket ensures that user preferences and interactions are reliably stored, enabling a smooth and personalized experience across sessions.

**4.1.4 Session persistance**
After every successful login or registration, five keys are written to SharedPreferences:

```dart
static const String _prefUid         = 'auth_cached_uid';
static const String _prefEmail        = 'auth_cached_email';
static const String _prefDisplayName  = 'auth_cached_displayName';
static const String _prefProfilePic   = 'auth_cached_profilePic';
static const String _prefXp           = 'auth_cached_xpPoints';
```
This happens inside _hydrateUser(), called on every successful sign-in or sign-up:
```dart
await prefs.setString(_prefUid, user.uid);
await prefs.setString(_prefEmail, user.email);
await prefs.setString(_prefDisplayName, user.displayName);
await prefs.setString(_prefProfilePic, user.profilePic);
await prefs.setInt(_prefXp, user.xpPoints);
```
signOut() intentionally does not clear these keys. This is a deliberate design decision: keeping the last session in prefs allows signInOffline() to restore it after the user has logged out and then lost connectivity. The prefs are only overwritten on the next successful online login.


### **Swift**
**Saving the history conversations in local files**
We implemented a local storage system using FileManager and JSON encoding/decoding. Each user has their own directory, conversations are stored as individual JSON files, and a separate index file is maintained for fast listing and searching.

We store all data inside the app's Application Support directory, which is the recommended location for persistent, non-user-visible app data. We also create a structured folder hierarchy to keep the storage organized.

```swift
private func rootDirectoryURL() throws -> URL {
    let applicationSupportURL = try fileManager.url(
        for: .applicationSupportDirectory,
        in: .userDomainMask,
        appropriateFor: nil,
        create: true
    )
    let directoryURL = applicationSupportURL
        .appendingPathComponent("UniMarket-Swift", isDirectory: true)
        .appendingPathComponent("AIStylistConversations", isDirectory: true)

    if !fileManager.fileExists(atPath: directoryURL.path) {
        try fileManager.createDirectory(at: directoryURL, withIntermediateDirectories: true)
    }

    return directoryURL
}
```

Each conversation is serialized into JSON using JSONEncoder and stored as an individual file. When loading, we decode it back into a model using JSONDecoder. This makes the data portable, debuggable, and easy to evolve.

```swift
private func conversationFileURL(for id: String, userKey: String) throws -> URL {
    let filename = sanitizedFilename(for: id) + ".json"
    return try userDirectoryURL(for: userKey)
        .appendingPathComponent(filename, isDirectory: false)
}
```

Saving:

```swift
let data = try encoder.encode(conversation)
try data.write(to: fileURL, options: .atomic)
```

```swift
Loading:

let data = try Data(contentsOf: fileURL)
return try decoder.decode(AIStylistConversation.self, from: data)
```

When saving a conversation, I both persist the full file and update the index. If the conversation already exists, we update it; otherwise, we insert it. This keeps the index in sync with stored files.
```swift
private func upsertConversation(_ conversation: AIStylistConversation, for userKey: String) throws -> [AIStylistConversationSummary] {
    let fileURL = try conversationFileURL(for: conversation.id, userKey: userKey)
    let data = try encoder.encode(conversation)
    try data.write(to: fileURL, options: .atomic)

    var summaries = try loadIndex(for: userKey)
    if let existingIndex = summaries.firstIndex(where: { $0.id == conversation.id }) {
        summaries[existingIndex] = conversation.summary
    } else {
        summaries.append(conversation.summary)
    }
    return summaries
}
```


**4.2.2 UserDefaults for Theme Preference**

UniMarket implements a lightweight local storage strategy using UserDefaults to persist the user's theme preference across app sessions. This allows the automatic theme switching feature to restore the correct mode, light, dark, or time-based, every time the app is launched, without requiring any backend interaction.
When the theme changes, the selected mode is saved locally using a dedicated key:

```swift
func saveThemePreference(_ isDarkMode: Bool) {
    UserDefaults.standard.set(isDarkMode, forKey: "user_theme_preference")
}
```

On app startup, the stored value is retrieved and applied immediately before the interface is rendered, ensuring a consistent experience:

```swift
func loadThemePreference() -> Bool {
    return UserDefaults.standard.bool(forKey: "user_theme_preference")
}
```

UserDefaults was chosen for this use case because theme preference is a small, primitive value that does not require a relational schema or complex querying. It is fast, persistent across launches, and appropriate for lightweight configuration data. This complements the context-aware theme switching by ensuring the user's last known preference is always respected, even before the time-of-day logic evaluates the current hour.

**4.2.3 Keychain — Auth Token Persistence**

Firebase Auth on iOS persists the signed-in user's ID and refresh tokens in the device Keychain by default (`Auth.auth().setPersistence(.local)`), so `SessionManager`'s `addStateDidChangeListener` fires on launch with the previously authenticated user without a network call. The Keychain is the only storage on iOS that survives app uninstall (per the system's default keychain attributes) and is encrypted at rest behind the device's Secure Enclave.

```swift
authListener = Auth.auth().addStateDidChangeListener { [weak self] _, user in
    Task { @MainActor in
        self?.user = user
        if user != nil { await self?.fetchUser() }
    }
}
```

This is the minimal-surface persistence layer for the most security-sensitive piece of data the app holds. We deliberately do not write a Keychain wrapper of our own—Firebase Auth's Keychain integration is battle-tested, handles token refresh automatically, and means the app code has no direct contact with raw token bytes.

**4.2.4 File-Backed Pending Queues**

Sprint 3 adds four file-backed queues for eventual connectivity, each storing pending operations as JSON under a per-user subdirectory of `~/Library/Application Support/UniMarket-Swift/`:

| Queue | Directory | Records |
|---|---|---|
| `PendingListingsStore` | `PendingListings/{userID}/` | Listing creates that haven't been written to Firestore + Storage yet (with JPEG sidecar files for the photos) |
| `PendingChatMessagesStore` | `PendingMessages/{userID}/` | Outgoing chat messages waiting for connectivity |
| `PendingFavoritesStore` | `PendingFavorites/{userID}/` | Save/unsave operations on the user's `savedItems` set (coalesced per product) |
| `PendingListingMutationsStore` | `PendingMutations/{userID}/` | Edits / mark-as-sold / delete operations on the seller's own listings |

All four follow the same shape: a per-record JSON file, an `index.json` listing the queue order, atomic writes (`.atomic` option), and a `clearUserQueue(for:)` API called at sign-out so account switching never leaks queue state. The listings queue additionally writes JPEG sidecar files (one per attached photo) rather than base64-encoding image bytes inline—keeping JSON payloads small, debuggable, and avoiding the ~33% encoding overhead.

```swift
let dir = try userDirectory(for: userID)
try writeListing(pending, in: dir)
for (i, data) in input.imagesData.enumerated() {
    let url = dir.appendingPathComponent(imageFilename(for: pending.pendingID, index: i))
    try data.write(to: url, options: .atomic)
}
```

These queues are described from the eventual-connectivity perspective in §5; here in §4 the relevant point is that the *storage substrate is the file system*, not Firestore's offline cache, because Firebase Storage has no offline persistence layer and a Firestore-only queue would reference image URLs that never materialize.

**4.2.5 SwiftData for Chat Persistence (Local DB)**

`ChatLocalStore` uses SwiftData (Apple's relational store, backed by SQLite under the hood) to mirror the user's conversations and message threads on device, so the chat inbox renders the last-known state instantly on cold launch without waiting for the Firestore snapshot listener. Two `@Model` entities (`ChatConversationEntity` and `ChatMessageEntity`) form a one-to-many relationship; the store opens a `ModelContainer` once and reuses its `mainContext` for all reads and writes.

```swift
private init() {
    do {
        self.container = try ModelContainer(
            for: ChatConversationEntity.self,
            ChatMessageEntity.self
        )
    } catch {
        // If SwiftData fails to open the store we degrade silently — chats
        // still work via Firestore, just without offline cache.
        self.container = nil
    }
}
```

On every Firestore conversations snapshot, the parsed runtime objects are upserted into SwiftData, and `replaceMessages(_:for:)` deletes any rows no longer present in the snapshot so the local store stays the canonical mirror. SwiftData was chosen over a hand-rolled Core Data stack or a separate SQLite wrapper because (a) the data is genuinely relational (conversations have many messages), (b) the schema fits naturally into Swift's type system, and (c) the codebase already commits to Swift's structured concurrency model—SwiftData's `@MainActor` `mainContext` lines up cleanly with `ChatStore`'s own actor isolation.


## 5. Eventual Connectivity Strategies
**5.1 Offline listing creation**

UniMarket implements an eventual connectivity strategy to ensure that important listing actions are not lost when the device has no internet connection. When a user creates a listing while offline, the app does not block the action or show a generic error; instead, it stores the operation locally with the status pending_create, allowing the user to continue normally and see the listing as saved locally until synchronization is possible. 


<img width="385" height="375" alt="image" src="https://github.com/user-attachments/assets/c1b14710-711c-4e57-98c5-01e364c48787" />

**5.2 Offline listing edit** and **Offline listing detele**

The same strategy is applied to listing updates and deletions: if the user edits a listing offline, the app stores the action as pending_update, and if the user deletes a listing offline, it stores the action as pending_delete. 

<img width="385" height="375" alt="image" src="https://github.com/user-attachments/assets/723ffda0-0f2a-4f54-9a73-1ec0471cae31" />


**5.3 Offline AI tagging fallback**

In addition, AI tag generation also supports eventual connectivity. If a listing is created offline and tags cannot be generated because the external AI service is unavailable, the app saves the listing first and marks tag generation as pending. Once connectivity is restored, the synchronization mechanism automatically processes the queued operations, uploads the pending create, update, or delete actions to Firebase, and then generates and updates the missing AI tags. This behavior follows an eventual consistency model, where user actions are accepted immediately, persisted locally, and later synchronized with the backend when network access becomes available. This matches the rubric's requirement to implement and explain eventual connectivity strategies, rather than relying only on default offline messages.

<img width="385" height="375" alt="image" src="https://github.com/user-attachments/assets/5515bfe9-7ba7-48f4-9206-16dfd23799ec" />


**5.4 Offline access to the chatbot**

When internet connectivity is unavailable, the AI Stylist switches from the live AI service to a built-in mock chat system so the feature remains usable instead of failing completely. In the chat view model, the app detects offline mode and sends the styling request to a fallback chatbot that generates local demo responses based on the user's prompt and available catalog items. This ensures users can still receive outfit suggestions, interact with the stylist, and continue their experience even without a network connection. The app also informs the user that it is operating in offline demo mode, making the behavior transparent while preserving the overall functionality and responsiveness of the feature.

<img width="385" height="375" alt="image" src="https://github.com/user-attachments/assets/d62f579c-a96f-4b8f-9b46-fa6ff4946eb9" />


**5.5 Per-View Offline Protection**

UniMarket's Swift app handles offline connectivity on a per-view basis rather than relying on a single global offline message. Connectivity is monitored using NWPathMonitor, which publishes real-time network state updates to each ViewModel independently.
Each screen responds according to its context. Read-only screens like the product listing and product detail continue displaying the most recently loaded data from memory. Action-dependent screens like listing upload and QR scanner disable their primary actions and show specific, targeted messages explaining why the feature requires connectivity, rather than a generic app-wide error.
This strategy keeps the app navigable and partially functional offline while communicating limitations only where they are genuinely relevant.

<img width="385" height="375" alt="image" src="https://github.com/user-attachments/assets/e9e552e6-3bf9-493a-b6c2-8ab5b1433c04" />

**5.6 Search and For You working with cached catalog**

This scenario ensures that users can continue to browse, search, and receive recommendations even when their device is offline. UniMarket implements a cache-first strategy for the product catalog and personalized recommendations. When the user opens the Search or For You views without an internet connection, the app retrieves the most recent catalog and recommendations from local storage, allowing the user to interact with the marketplace as usual. This approach guarantees a functional and responsive experience regardless of connectivity.
<img width="702" height="714" alt="image" src="https://github.com/user-attachments/assets/4ec25694-423d-46b7-a443-8ea645df4131" />


**5.7 Likes/favorites persisted and synchronized later**

When a user attempts to access the Search or For You sections while the device is offline, the app does not block access or display a generic error. Instead, it automatically loads the last available catalog and recommendations from local storage. The user can search, filter, and browse products, as well as view personalized suggestions, all based on the locally cached data. The interface clearly indicates that the results may not be up to date, but the core functionality remains available, ensuring a seamless and uninterrupted experience.

<img width="770" height="773" alt="image" src="https://github.com/user-attachments/assets/2b54e2f2-8c72-47a6-ac1b-306d4ab647d6" />


**5.8 Offline Session Restoration and Authentication Fallback**

UniMarket implements an eventual connectivity strategy for authentication by persisting the last successful user session locally using SharedPreferences. When connectivity is lost and the user cannot authenticate against Firebase, the app does not block access or force a logout. Instead, it restores the cached session data and allows the user to continue interacting with the app in offline mode. This ensures continuity of experience and avoids unnecessary friction. Once connectivity is restored, the system revalidates the session with the backend and updates the user state accordingly. This approach follows an offline-first design, where authentication is resilient to network failures while maintaining transparency about limited functionality during offline usage.

<img width="385" height="581" alt="EC_LogIN" src="https://github.com/user-attachments/assets/60788eaf-a82d-4722-9ff8-4885bb475a9a" />

**5.9 Swift offline listing creation queue**

The Swift app brings the listing-publish path to functional parity with the Flutter `pending_create` queue described in §5.1. When the user taps **Publish** while offline, `UploadProductViewModel.postProduct` checks `NetworkMonitor.shared.isConnected`, persists the listing form fields plus its JPEG sidecars to disk via `PendingListingsStore`, dismisses the upload sheet, and surfaces an info banner: *"You're offline — we saved your listing and will publish it as soon as you're back online."* The same enqueue path is taken on a network-shaped failure mid-flight (URLError domain, `NSURLErrorNotConnectedToInternet`, lost-connection codes), with a slightly different copy: *"We couldn't reach the server — your listing is saved and we'll retry when you're back online."*

`PendingListingsSyncer` (a `@MainActor ObservableObject` singleton) subscribes to `NetworkMonitor.$isConnected` at app launch and drains the queue on every offline → online transition. Each pending record is materialized—reading the JPEG sidecars back into `Data`—and replayed through `ProductService.shared.createProduct` unchanged, so the parallel image upload from §3.2.4 flows through automatically. `MainTabView` observes the syncer and renders an aggregate banner: *"1 listing waiting for connectivity"* when idle, *"Publishing 1 queued listing…"* with a `ProgressView` during drain.

**5.10 Swift offline chat outbox**

`ChatStore.sendMessage` was previously a write-then-pray path: it appended an optimistic bubble locally and called `setData` on the message document, leaving offline taps stuck as "delivering" forever. Sprint 3 replaces that with a proper outbox. When the device is offline the message is enqueued to `PendingChatMessagesStore` with a pre-reserved Firestore document ID, and the optimistic `ChatMessage` is appended to `messagesByConversation` with `deliveryState = .pending`. `MessageBubble` renders a clock icon next to the timestamp for any `.pending` message, mirroring the affordance pattern used by mainstream messaging apps:

```swift
if message.deliveryState == .pending {
    Image(systemName: "clock")
        .font(.system(size: 10))
        .foregroundStyle(AppTheme.secondaryText)
} else {
    Image(systemName: message.readAt != nil ? "checkmark.circle.fill" : "checkmark.circle")
        // … delivered / read affordance …
}
```

`PendingChatMessagesSyncer` drains by writing each record to Firestore directly (it cannot reuse `ChatStore.sendMessage` because that path appends a *second* optimistic bubble); the snapshot listener then brings the message back with the same `id` and SwiftUI's `ForEach(messages, id: \.id)` re-uses the row in place, transitioning from `.pending` (clock) to `.delivered` (checkmark) without flicker. Image messages are deliberately *not* in the outbox—they require a blocking Firebase Storage upload, which has no offline persistence layer to lean on.

**5.11 Swift offline favorites toggle queue**

Tapping the heart on a product writes to `users/{userID}.savedItems` via `arrayUnion` / `arrayRemove`. Without a queue, taps performed offline either silently fail (the local optimistic state is overwritten on the next `loadSavedItems` call) or get buffered opaquely by Firestore's offline cache, with no UI affordance for "this hasn't synced yet." Sprint 3 introduces `PendingFavoritesStore`—a coalescing queue with one row per (userID, productID), where re-toggling the same heart cancels the existing row out:

```
existing       new        result
─────────────  ────────   ────────────────────────────
none           any        append
.save          .save      refresh queuedAt (idempotent)
.unsave        .unsave    refresh queuedAt
.save          .unsave    remove the record (cancel out)
.unsave        .save      remove the record (cancel out)
```

Coalescing at enqueue time means a user who toggles a heart five times offline ends up with at most one queued op, never five. `ProductStore.loadSavedItems` overlays the queued ops on top of Firestore's `savedItems` set, so the heart icon on launch reflects user *intent*, not just the server snapshot. The Likes tab in `ActivityView` shows a clock badge over the heart of any product whose ID is in the syncer's `pendingProductIDs: Set<String>`, plus a footer: *"X favorites syncing."*

**5.12 Swift offline listing mutations queue**

This is the symmetrical counterpart to §5.9: §5.9 queues *creates*, §5.12 queues *updates and deletes*. `ProductStore.updateProduct` and `deleteProduct` check connectivity first; offline mutations are recorded as `PendingListingMutation` entries with a snapshot of the mutated fields (`title`, `price`, `statusRaw`, `soldAt`, `imageURLs`) and applied locally so My Listings reflects the change instantly. Coalescing rules collapse repeated edits and resolve conflicting verbs:

```
existing  new       result
────────  ────────  ────────────────────────────────────────
none      any       append
.update   .update   overwrite snapshot, refresh queuedAt
.update   .delete   overwrite as .delete (the update is moot)
.delete   .update   keep the .delete; refresh queuedAt
.delete   .delete   refresh queuedAt
```

`PendingListingMutationsSyncer` rebuilds a `Product` from the snapshot on replay and routes through the unchanged `ProductService.shared.updateProduct` / `deleteProduct`, so the existing best-effort Storage-blob cleanup (concurrent `withTaskGroup` deletion, swallowing individual failures so one bad URL doesn't block the others) is reused as-is. `ListingCard` shows a *"Pending sync"* pill in the upper-right of the image header for any product in the syncer's set, mirroring the placement of the existing status badge in the upper-left.

**5.13 Banner aggregation and per-user cleanup**

All four Swift queues (§5.9–§5.12) report their counts to `MainTabView`, which renders a single aggregate banner whose label adapts to which queues have records. When a single queue type is active, the banner names that type (*"3 messages waiting for connectivity"*); when multiple queue types have records, it falls back to a generic count (*"5 changes waiting for connectivity"*). Any draining queue swaps the icon for a `ProgressView` and the verb shifts from *waiting* to *Syncing*. This keeps the banner copy concrete in the common case without exploding into a multi-line aggregate.

`SessionManager.signOut()` clears all four per-user directories in a single detached background task before clearing auth state, and every syncer subscribes to `SessionManager.shared.$user.map(\.?.uid).removeDuplicates()` so its `@Published` snapshot refreshes immediately on sign-out and on account switching, without waiting for a connectivity flip.


## 6. Caching Strategy
### **Flutter**

**6.1.1 Image caching**

UniMarket implements a caching strategy for item images using the cached_network_image library, which allows images to be stored locally on the device after their first download. This significantly improves performance by reducing repeated network requests and enabling faster loading times when users revisit listings. When an item image is requested, the app first checks whether it is already available in the local cache; if so, it loads instantly from the device, otherwise it fetches the image from Firebase Storage and stores it for future use. This approach is especially useful in low-connectivity scenarios, as previously viewed images can still be displayed even without an active internet connection. The implementation is straightforward and integrated directly into the UI:
```dart
CachedNetworkImage(
  imageUrl: listing.imageURLs.first,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
  fit: BoxFit.cover,
)
```
By leveraging cached_network_image, UniMarket follows a cache-first strategy for media content, improving user experience through reduced latency, lower data usage, and better support for offline browsing.

**6.1.2 Catalog and Recommendations Caching**
UniMarket implements a cache-first strategy for product catalog and personalized recommendations to ensure a seamless user experience even when the device is offline. When the user opens the Search or For You views, the app first attempts to load the most recent catalog and recommendations from local storage (using Hive and in-memory cache). If the device is online, the latest data is fetched from the backend and the local cache is updated. If offline, the app falls back to the locally cached snapshot, allowing users to search, filter, and browse products and recommendations without interruption.

This approach ensures that users always have access to a functional catalog and recommendations, even in low-connectivity or offline scenarios. The implementation is integrated into the view model and UI as follows:

Caching the catalog and recommendations:

```dart
// Save catalog snapshot to memory and Hive
Future<void> cacheCatalogSnapshot(Map<String, dynamic> catalog) async {
  _memoryCache.save('catalog', catalog);
  await _localStorage.put('catalog_snapshot', catalog);
}

// Retrieve catalog from cache (memory first, then Hive)
Map<String, dynamic>? getCachedCatalog() {
  return _memoryCache.retrieve('catalog') ??
         _localStorage.get('catalog_snapshot') as Map<String, dynamic>?;
}

// Save recommendations snapshot
Future<void> cacheRecommendationsSnapshot(Map<String, dynamic> recommendations) async {
  _memoryCache.save('recommendations', recommendations);
  await _localStorage.put('recommendations_snapshot', recommendations);
}

// Retrieve recommendations from cache
Map<String, dynamic>? getCachedRecommendations() {
  return _memoryCache.retrieve('recommendations') ??
         _localStorage.get('recommendations_snapshot') as Map<String, dynamic>?;
}
```

Using the cached data in the UI:
```dart
final catalog = browseViewModel.getCachedCatalog();
final recommendations = browseViewModel.getCachedRecommendations();

body: catalog == null
    ? Center(child: Text('No cached data available. Please connect to the internet.'))
    : ListView(
        children: catalog.entries.map((entry) => ListTile(
          title: Text(entry.value['title'] ?? 'Unknown'),
          subtitle: Text(entry.value['description'] ?? 'No description'),
        )).toList(),
      ),
```

By leveraging this cache-first approach for catalog and recommendations, UniMarket ensures that users can always interact with the marketplace, search, and receive personalized suggestions, regardless of their connectivity status. This results in a more robust, responsive, and user-friendly experience.



### **Swift**
**6.2.1**

We implemented an in-memory cache using NSCache to store the results of image analysis. Since analyzing images is expensive, we cache results based on the image content, so repeated uploads of the same image don't trigger redundant processing.

We used NSCache instead of a dictionary because it is thread-safe and automatically evicts objects under memory pressure. This makes it ideal for caching images or analysis results without manually managing memory.

```swift
private let cache = NSCache<NSString, AnalysisResultBox>()
```

We generated a cache key by hashing the image data using SHA-256. This ensures that identical images produce the same key, even across different instances of UIImage. It avoids relying on object identity and instead uses the actual image content.

```swift
private func cacheKey(for image: UIImage) -> NSString? {
    guard let imageData = image.jpegData(compressionQuality: 0.7) else { return nil }
    let digest = SHA256.hash(data: imageData)
    let hash = digest.map { String(format: "%02x", $0) }.joined()
    return NSString(string: hash)
}
```

Before running any analysis, we check the cache using the image hash. If a result already exists, I return it immediately, avoiding unnecessary processing.

```swift
func cachedAnalysis(for image: UIImage) -> AnalysisResult? {
    guard let key = cacheKey(for: image) else { return nil }
    return cache.object(forKey: key)?.result
}
```

After analyzing an image, we store the result in the cache so future requests for the same image can reuse it instantly.

```swift
func store(_ result: AnalysisResult, for image: UIImage) {
    guard let key = cacheKey(for: image) else { return }
    cache.setObject(AnalysisResultBox(result: result), forKey: key)
}
```

**6.2.2 NSCache for Product Listing Images**

UniMarket implements an in-memory image caching strategy using NSCache to avoid redundant network requests when displaying product images throughout the app. As users browse listings, scroll through the home feed, or revisit product detail screens, the same images would otherwise be downloaded repeatedly from Firebase Storage, increasing latency and data usage.

The cache is configured with explicit limits to control memory consumption:

```swift
private let imageCache: NSCache<NSString, UIImage> = {
    let cache = NSCache<NSString, UIImage>()
    cache.countLimit = 100
    cache.totalCostLimit = 50 * 1024 * 1024 // 50 MB
    return cache
}()
```

countLimit is set to 100 because the typical browse session involves viewing between 20 and 60 listings, so 100 slots provides enough room for a full session with margin. totalCostLimit is set to 50 MB because product images are compressed before upload and typically weigh between 200 KB and 500 KB each, meaning 100 images would occupy roughly 20–50 MB, within the limit without putting pressure on the system.
When an image URL is requested, the cache is checked first using the URL string as the key:

```swift
func loadImage(from url: URL) async -> UIImage? {
    let key = url.absoluteString as NSString
    if let cached = imageCache.object(forKey: key) {
        return cached
    }
    guard let (data, _) = try? await URLSession.shared.data(from: url),
          let image = UIImage(data: data) else { return nil }
    imageCache.setObject(image, forKey: key)
    return image
}
```

NSCache was chosen over a plain dictionary because it is thread-safe and automatically evicts objects under memory pressure, making it safe to use across concurrent tasks without additional locking. This strategy reduces perceived load times significantly when users scroll back to previously viewed items and supports a smoother browsing experience overall.

**6.2.3 NSCache for User Profile Lookups in the Chat Inbox**

`ChatStore.parseConversation` previously did a Firestore round-trip per conversation on every snapshot tick, just to read the other participant's `displayName` and `profilePic`—two short strings that almost never change minute-to-minute. With 12 active conversations, an inbound message would trigger 12 redundant `users/{uid}` reads. UniMarket-Swift introduces `UserProfileCache`, a process-singleton `NSCache<NSString, CachedEntry>` keyed by UID, with a soft TTL applied at lookup time. `parseConversation` consults the cache before going to Firestore, falls back to the network on miss or TTL expiry, and stores the result for the next tick:

```swift
if let hit = UserProfileCache.shared.lookup(uid: otherUID) {
    otherName = hit.displayName
    otherAvatar = hit.profilePic
} else if let userDoc = try? await db.collection("users").document(otherUID).getDocument(),
          let userData = userDoc.data() {
    otherName = userData["displayName"] as? String ?? "Unknown"
    otherAvatar = userData["profilePic"] as? String
    UserProfileCache.shared.store(uid: otherUID, displayName: otherName, profilePic: otherAvatar)
}
```

The cache is configured with `countLimit = 200` (a chat-active student typically has ≤30 partners; 200 covers heavy users with deep chat history) and `totalCostLimit = 256 KB` (each entry is ~1 KB—two short strings plus 32 B metadata). The TTL is 600 seconds—long enough to absorb a snapshot storm and short enough that a partner who renames themselves shows the new value within the same chat session. NSCache was chosen over a plain `Dictionary` because it is thread-safe and auto-evicts under memory pressure without external synchronization. The cache is cleared in `SessionManager.signOut()` so a different user signing in on the same device never sees another user's cached entries.

**6.2.4 Custom LRU for Profile Insights**

`ProfileViewModel.refreshSustainabilityImpact` is called on every Profile tab open and on every listing-event notification. Each call recomputes `SustainabilityImpact.calculate(from: soldListings)`—a linear walk over every sold item—even when the sold-listings set hasn't changed. UniMarket-Swift adds `ProfileInsightsLRU`, a small array-backed LRU (capacity 8) keyed by a fingerprint of the sold-listings set:

```swift
let fingerprint = ProfileInsightsLRU.fingerprint(soldProducts: soldListings)
if let hit = ProfileInsightsLRU.shared.lookup(userID: userID, fingerprint: fingerprint) {
    summary = hit
} else {
    summary = SustainabilityImpact.calculate(from: soldListings)
    ProfileInsightsLRU.shared.store(userID: userID, fingerprint: fingerprint, summary: summary)
}
```

The fingerprint is `"<count>|<sortedJoinedIDs>"`; sorting before joining means listing-reorder events do not invalidate the cache, while any change to the actual set of sold items immediately produces a different fingerprint and triggers a recompute. Capacity 8 keeps the current user's entry warm across a deep browse session without growing the array to a size where linear operations become measurable. A custom LRU was chosen over NSCache because we want deterministic eviction by recency, not opaque memory-pressure-driven eviction. The cache is `@MainActor`-isolated and cleared in `SessionManager.signOut()` so cross-user contamination is impossible on the same device.
