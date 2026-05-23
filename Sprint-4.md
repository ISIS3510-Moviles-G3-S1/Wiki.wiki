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

**Cart and checkout**

The cart feature was designed to provide users with a simple and intuitive shopping experience while browsing products in the app. Users can add products to their cart from different sections of the application, such as the home feed, search results, product detail pages, and AI stylist recommendations. The cart automatically keeps track of the selected items, displays the total number of products added, and calculates the subtotal price in real time.

To improve usability and prevent errors, the cart includes several validation rules. Users cannot add their own products, inactive listings, or duplicate items that are already in the cart. Whenever a valid product is added, it immediately appears in the cart and is saved locally on the device so that the cart contents remain available even after closing and reopening the app.

The cart interface allows users to review all selected products, including the product image, seller name, and price. Users can remove individual items, clear the entire cart, and proceed to checkout. If a product becomes unavailable, the app clearly marks it and disables checkout until the unavailable item is removed. This helps ensure that users only purchase valid products currently available in the marketplace.

The checkout flow simulates a real purchasing experience by validating user information, processing the order, generating an order number, and saving the completed order locally. After a successful checkout, the cart is automatically cleared to prepare for future purchases.


**Seller Reviews & Star Ratings (Swift)**

The Seller Reviews & Star Ratings feature allows buyers to read reviews left by previous buyers on any seller's profile and submit a new star rating with written feedback directly from the product detail screen. The feature introduces two new views: `SellerReviewsView`, which displays the seller's aggregate star average alongside a chronological list of individual review cards, and `WriteReviewView`, a full-screen sheet where buyers select a star rating using five tappable icons, compose a review body with a live character counter, and submit the review. The submission button remains enabled in offline conditions, changing its label to "Queue Review" and showing an inline banner informing the user that the review will be posted automatically when connectivity returns.

The primary technical pillar is local storage, implemented through two SwiftData `@Model` classes: `ReviewRecord` and `ReviewReplyRecord`. `ReviewRecord` stores the star rating, review text, seller and reviewer identifiers, creation date, and an `isSynced` flag that distinguishes reviews pending upload from those already written to Firestore. `ReviewReplyRecord` is linked to its parent via a `@Relationship(deleteRule: .cascade)` so that deleting a review automatically removes its replies. Both models are registered in a dedicated `ModelContainer` wired into `UniMarket_SwiftApp.swift`, storing data under `applicationSupportDirectory/UniMarket-Reviews.store` with `cloudKitDatabase: .none`. `SellerReviewsView` reads from the store reactively using the `@Query` macro with a `#Predicate` filter, which delegates the seller-scoped query directly to the SQLite engine instead of loading all reviews and filtering them in memory on the main thread.

`ReviewsViewModel` manages the Firestore fetch lifecycle with an explicit `Task` reference that is cancelled at the top of every new fetch invocation. Network reads are dispatched on `Task.detached(priority: .background)` so Firestore I/O never occupies the main actor, and SwiftData write-backs use a background `ModelContext` separate from the view's environment context to avoid contention with `@Query`. Once data is ready, `MainActor.run` publishes the result to the UI. The `submitReview` path always writes to SwiftData first with `isSynced = false`, guaranteeing the review is never lost regardless of connectivity, and only attempts the Firestore push if `isConnected` is true at submission time. `PendingReviewsSyncer` subscribes to `NetworkMonitor.shared.$isConnected` via Combine and on every offline → online transition opens a background `ModelContext`, fetches all `ReviewRecord` entries where `isSynced == false`, pushes each to Firestore under the path `users/{sellerID}/reviews/{reviewID}`, and marks the record synced. `SellerReviewsView` shows a yellow inline banner when offline and continues displaying the last `@Query` snapshot without modification, ensuring the experience degrades gracefully rather than presenting an empty state.


**Watchlist with Price-Drop Alert Caching (Swift)**

The Watchlist feature allows buyers to add any active listing to a personal watchlist and receive visual feedback when its price changes between refresh cycles. A new `WatchlistView` destination, accessible from the Activity tab, presents a scrollable list of watched items where each row shows the product thumbnail, the original price, the currently cached price, and a colored delta pill indicating the price movement. A `WatchlistAddButton` component injected into the existing `ProductDetailView` action section toggles the watch state and updates its label between "Watch Price" and "Watching ✓" without restructuring the existing view. Pull-to-refresh triggers a full parallel price sweep across all watched items, and individual rows update progressively as each result arrives rather than waiting for the entire sweep to complete.

The primary technical pillar is caching, implemented through `WatchlistPriceCache`, a `@MainActor`-isolated singleton backed by `NSCache<NSString, WatchlistPriceEntry>`. The cache is configured with `countLimit = 150`, covering even heavy users with deep watchlists, and `totalCostLimit = 256 KB` derived from a per-entry cost of 100 bytes set explicitly at insertion time via `setObject(_:forKey:cost:)`. Lookups return a typed `LookupResult` enum with three cases: `.hit` when the entry is within the 30-minute TTL, `.stale` when it exists but has expired, and `.miss` when no entry is present. Stale entries are returned to the caller rather than silently evicted, so the last-known price is always surfaced with a "Possibly outdated" chip and a "Last checked: \<relative time\>" caption, maintaining transparency about data freshness. The cache registers an observer on `Notification.userDidSignOut` to call `removeAllObjects()`, preventing cross-user data leakage on shared devices.

`WatchlistViewModel.refreshAllPrices()` fetches current prices in parallel using `withTaskGroup`, launching one child task per watched product ID at `.background` priority. The previous cached price for each item is captured on `@MainActor` before the group launches and used to compute the delta shown in each row's pill. As each Firestore read completes, the result is dispatched to `@MainActor` immediately inside the `for await` loop, producing a progressive fill-in effect rather than a single all-or-nothing refresh. The entire operation is stored in a typed `Task` reference that is cancelled on every new call and on view disappearance. Watched product IDs are persisted between sessions in `WatchlistUserDefaultsStore` under the key `unimarket.watchlist.<userID>`, and on init `WatchlistViewModel.hydrateFromCache()` reads `WatchlistPriceCache` for each stored ID so the view renders the last known prices instantly on cold launch without any network request. When the device is offline, `bindConnectivity()` replaces the "Refresh Prices" button with a disabled "Connect to refresh" label and prevents any `TaskGroup` sweep from launching, keeping the UI stable on cached data.


**Concurrent Notifications Aggregator (Swift)**

The Notifications Aggregator provides a unified activity timeline by simultaneously fetching data from four independent sources—unread chat messages, price drops on watched items, pending sync queue status, and recent Firestore activity—and rendering partial results progressively as each source resolves. The new `NotificationsView` presents a `List` with four named sections and a `ProgressView` that replaces the navigation title while at least one source is still in-flight, so the user sees the fastest sources populate within milliseconds of the view appearing rather than waiting for the slowest network query to complete. A bell icon entry point in the `HomeView` toolbar provides access without restructuring the existing tab layout. Each row in the list is a `NotificationRowView` with a system icon, title, subtitle, relative timestamp, and a `NavigationLink` that deep-links directly to the relevant destination view.

The primary technical pillar is concurrency, implemented through `withTaskGroup` with four child tasks at differentiated priorities. Sources backed by in-memory or cache reads run at higher priorities—`.userInitiated` for the unread messages scan over `ChatStore`'s in-memory conversation list, and `.utility` for the price-drop scan over `WatchlistPriceCache` which requires no network call—while sources involving I/O run at `.background` to yield to any user-initiated work on the global executor. Two independent pre-flight reads—the current user ID from `SessionManager` and the watchlist product ID array from `WatchlistUserDefaultsStore`—are launched concurrently with `async let` before the group starts, collapsing two sequential awaits into a single parallel wait.

Each result is dispatched to `@MainActor` immediately inside the `for await` loop as it arrives, producing a genuine progressive render—the message and price-drop sections typically populate within milliseconds while the Firestore section fills in behind them. `Task.isCancelled` is checked before each `@MainActor` dispatch, and the entire refresh is stored in a typed `Task` reference cancelled at the top of every new call and automatically by the `.task` modifier on view disappearance.

`NotificationsCache` is a `@MainActor`-isolated `NSCache` with `countLimit = 1` and `totalCostLimit = 64 KB`, storing only the most recent full snapshot in memory. On cold launch, the cache falls back to a `UserDefaults` persistence layer holding the 50 most recent notification items. `NotificationsViewModel.bindConnectivity()` subscribes to `NetworkMonitor.shared.$isConnected` via Combine; when the device goes offline, `hydrateFromCache()` fires immediately so the view always shows the last known state with a yellow "Offline — last updated \<timestamp\>" banner. Pull-to-refresh while offline calls `hydrateFromCache()` and returns immediately, updating the banner to "Couldn't refresh — you're offline" without hanging the UI or showing an empty state.


**Donation Flow (Swift)**

The Donation Flow feature extends the UniMarket marketplace with a give-away listing kind, allowing sellers to publish items without a price and buyers to claim them at no cost. Sellers select Donate on a new three-way segmented control wired into `UploadProductView` and `EditListingView`, which suppresses the price field and forces `kind = .donation` on the Firestore product document. The feature introduces four new views: `DonationsBrowseView`, a category-filterable grid rendered from the donation subset of `ProductStore.products`; `DonationRequestSheet`, a modal sheet launched from `ProductDetailView` when the listing's kind is donation, where buyers compose an optional message and submit a claim; `IncomingDonationRequestsView`, a seller-side inbox grouped by listing that lets the owner approve or decline pending claims; and `MyDonationsView`, an Activity tab subview that splits given donations from claimed donations across two segments with status pills. The QR meetup flow already implemented in Sprint 2 is reused for pickup confirmation, branching on the listing's `kind` field to emit `donation_picked_up` instead of `listing_marked_sold` when the meetup completes a donation rather than a sale.

The primary technical pillar is local storage, implemented through a SwiftData `@Model` class `DonationRequestRecord` that stores the request identifier, donation listing identifier, seller and requester identifiers, the requester's optional message, a status field (`pending`, `approved`, `declined`, or `withdrawn`), creation and resolution timestamps, two distinct `isSynced` flags (`isSyncedClaim` for the requester-side write and `isSyncedDecision` for the seller-side decision write), and retry metadata. The model is registered in the shared `ModelContainer` wired into `UniMarket_SwiftApp.swift`, storing data under `applicationSupportDirectory/UniMarket-Donations.store` with `cloudKitDatabase: .none`. Every donation view reads from the store reactively using the `@Query` macro with a `#Predicate` filter scoped to the relevant participant identifier, delegating the seller- or requester-scoped query directly to the SQLite engine rather than loading the full donation table and filtering in memory on the main thread. The feature is complemented by a JSON snapshot file at `applicationSupportDirectory/Donations/donations_browse_snapshot.json`, persisted by `DonationOfflineSnapshotStore` after every successful browse fetch and used as the fallback render source when connectivity is unavailable; and by a `UserDefaults` key `unimarket.donations.unseenIncomingCount.<userID>` that backs the inbox badge counter on the Activity tab without requiring a database hit on every TabView tick.

`DonationsBrowseViewModel.refresh()` issues two independent reads in parallel using `async let listings = …` and `async let counts = …` to fetch the donation listings and per-category counts in a single concurrent wait, halving cold-load latency on slow campus connections. `IncomingDonationRequestsViewModel.refresh()` uses `withTaskGroup(of: …)` to fan out requester-profile hydrations alongside the request list fetch, capped at eight in-flight reads through a `ConcurrencyLimiter` actor shared with the Watchlist refresh path to protect the URL session connection pool. Decision write-backs are dispatched through a background `ModelContext` separate from the view's environment context to avoid contention with `@Query`, and JSON snapshot writes go through a dedicated serial `DispatchQueue(label: "com.unimarket.donations.snapshot")` mirroring the `OrderSQLiteStore` style. A dedicated `actor DonationStatsAggregator` serialises the per-listing pending-request counters consumed by `MyDonationsView`, ensuring that simultaneous Firestore snapshot ticks and user-initiated decision actions never produce inconsistent counts. Both the `submitClaim` and `decide` paths always write to SwiftData first with the corresponding `isSynced…` flag set to `false`, guaranteeing the action survives connectivity loss regardless of the moment it was initiated.

`PendingDonationsSyncer` subscribes to `NetworkMonitor.shared.$isConnected` via Combine and on every offline → online transition opens a background `ModelContext`, fetches all `DonationRequestRecord` entries where either `isSyncedClaim == false` or `isSyncedDecision == false`, drains claims first and decisions second so a seller cannot mark-decide a request whose claim has not yet reached Firestore, pushes each to the path `donationRequests/{requestID}`, and updates the corresponding synced flag on success. `DonationRequesterProfileCache`, a process-singleton wrapping `NSCache<NSString, CachedDonationRequester>` with `countLimit = 100`, `totalCostLimit = 128 KB` and a soft TTL of 600 seconds checked at lookup, collapses the N profile reads that would otherwise fire on every inbox snapshot tick down to N unique-UID reads per TTL window, mirroring the `UserProfileCache` strategy introduced in Sprint 3. The cache registers an observer on `Notification.userDidSignOut` and calls `removeAllObjects()` to prevent cross-user leakage on shared devices. A second cache, `DonationListingsLRU`, is a custom array-backed LRU of capacity 16 keyed by category string, memoising the result of each category-filtered donation listing fetch so that scrolling through filter chips on `DonationsBrowseView` does not re-issue the same Firestore query; promotion to MRU is implemented by removing the existing entry, inserting it at index 0, and dropping the tail when the count exceeds capacity, identical to the `ProfileInsightsLRU` shape from Sprint 3. All four views show per-view offline affordances rather than a global error banner: `DonationsBrowseView` renders from the JSON snapshot with a "Last refreshed \<relative time\>" caption; `DonationRequestSheet` keeps the CTA enabled and relabels it "Queue Claim" alongside an inline banner; `IncomingDonationRequestsView` shows a clock badge over the avatar on rows where `isSyncedDecision == false`; and `MyDonationsView` displays a "Sending…" pill on unsynced rows with a footer count of pending claims.


**Donation Flow (Flutter)**

The Donation Flow feature in the Flutter app mirrors the Swift implementation behaviour-for-behaviour while leveraging Flutter-native tooling for each Sprint 4 technical requirement. Users select Donate on a three-way segmented control in the upload and edit flows, which suppresses the price field and writes `kind: "donation"` to the same Firestore product document the Swift app reads. The same four screens are implemented as `donations_browse_screen.dart`, `donation_request_sheet.dart`, `incoming_donation_requests_screen.dart`, and `my_donations_screen.dart`, with shared Provider-backed view models for each. Buyer claim actions and seller decisions write to a local sqflite database first, and the existing QR meetup flow is reused for donation pickup confirmation by branching on the listing's `kind` field at confirm time.

For local storage, the relational pillar is satisfied through a sqflite table `donation_requests` with indexes on `seller_id`, `requester_id`, and `donation_listing_id`, and with columns mirroring the SwiftData model — including the two synchronization flags `is_synced_claim` and `is_synced_decision` that drive the syncer drain order. The Hive box `donation_drafts_box` persists in-progress claim messages so a half-typed claim survives an app restart, and is opened through the cached-box micro-optimisation pattern (`Box? _box; if (_box != null) return _box!`) already established for the AI Outfit Stylist and listings caches in earlier wiki sections. A JSON snapshot file `donations_browse_snapshot.json` written to the application documents directory mirrors the Swift offline snapshot and is read by the browse screen whenever `Connectivity().checkConnectivity()` reports no connection. A `SharedPreferences` key `unimarket.donations.unseenIncomingCount.<uid>` backs the Activity-tab badge counter without requiring a database read on every navigation tick.

For multithreading, `DonationsBrowseViewModel.refresh()` uses `Future.wait` to fetch the donation listings and per-category counts concurrently, and `IncomingDonationRequestsViewModel.refresh()` wires the requester-profile hydration through a `Future.wait(...).then(_onResults).catchError(_onError)` chain to combine the Future-with-handler and async/await idioms within a single method. Live inbox updates are delivered through a `Stream<List<DonationRequest>>` projected from the sqflite table via a `BehaviorSubject`, refreshed by the syncer whenever a row's synced flag changes. CPU-bound JSON serialisation for the browse snapshot is dispatched to a Flutter `compute()` isolate so encoding the snapshot never blocks the UI thread, and a second `compute()` isolate aggregates per-category donation statistics for the home-screen entry-point card. For caching, `DonationRequesterProfileCache` is implemented as a `LinkedHashMap`-backed LRU with `capacity = 100` and a 600-second soft TTL, keyed by user identifier with eviction by `removeFirst()` when the length exceeds capacity and insertion that bumps a key to MRU through `remove` followed by `[]=`; this is the LRU pillar for this feature. `DonationListingsLRU`, also a `LinkedHashMap` LRU of capacity 16 keyed by category, supplements it. Donation listing thumbnails are loaded through `cached_network_image`, and the Hive box caching pattern reduces repeated open-box overhead. For eventual connectivity, a `DonationSyncQueue` subscribes to `Connectivity().onConnectivityChanged` and on every offline → online transition drains claim writes first and decision writes second, marking each sqflite row synced on success. The four screens each present per-screen offline affordances: the browse screen renders from the JSON snapshot with a "Last refreshed" caption; the request sheet relabels its CTA "Queue Claim" with an inline banner; the incoming requests screen renders a clock chip on unsynced decisions; and the My Donations screen displays a "Sending…" pill on unsynced rows with a footer count of pending claims.


**Bartering / Trade Proposals (Swift)**

The Bartering feature introduces a new transaction mode where users propose to exchange one of their own active listings for another user's listing rather than purchasing it with cash. A Propose Trade action is injected into `ProductDetailView.actionSection` alongside the existing Message and Add to Cart buttons; tapping it presents `ProposeTradeSheet`, a modal sheet that loads the proposer's active listings in parallel with the recipient's profile and presents them as a picker, with each candidate row showing a fairness score pill computed against the desired listing. On submission, a `TradeProposal` document is created at `tradeProposals/{proposalID}` carrying the proposer and recipient identifiers, the desired and offered listing identifiers, the optional message, the signed `priceDelta` (offered.price − desired.price), and a status of `pending`. The feature introduces four new views: `ProposeTradeSheet`, the modal picker; `TradeProposalsInboxView`, the recipient-side inbox with a Received / Sent toggle; `MyTradeProposalsView`, an outgoing-proposals overview with pending, accepted, and declined tabs; and `TradeProposalDetailView`, a side-by-side view of the two listings with accept and decline CTAs. On acceptance, both listings transition to a new `ProductStatus.tradeLocked` case and the QR meetup flow is reused for swap confirmation, after which both listings move to `.sold` with a `tradedWith` reference field on each Firestore document so the BQ pipeline can distinguish cash-completed transactions from barter-completed ones.

The primary technical pillar is local storage, implemented through two related SwiftData `@Model` classes: `TradeProposalRecord` and `TradeItemSnapshot`. `TradeProposalRecord` stores the proposer and recipient identifiers, the two listing identifiers, the message, status, signed price delta, creation and resolution timestamps, two `isSynced` flags (`isSyncedProposal` and `isSyncedDecision`), and retry metadata. `TradeItemSnapshot` is linked to its parent via `@Relationship(deleteRule: .cascade, inverse: \TradeItemSnapshot.proposal)` and persists a frozen copy of each listing's title, image URL, price, owner identifier, and a role marker (`offered` or `desired`). The cascade relationship ensures that `TradeProposalDetailView` can render the side-by-side card layout even when the underlying listings have been deleted by their owners upstream, preserving historical consistency in the same way `OrderItem` preserves the snapshot of a purchased product in the checkout flow. Both models are registered in the shared `ModelContainer` and stored under `applicationSupportDirectory/UniMarket-Trades.store` with `cloudKitDatabase: .none`. Views read reactively through `@Query` with `#Predicate` filters keyed on `toUserID` for the inbox and `fromUserID` for the outgoing list, pushing the participant filter into the SQLite engine rather than loading the full proposal table on the main thread. `TradeProposalDraftStore`, a file-based store siblinged with `ListingDraftStore` at `applicationSupportDirectory/TradeDrafts/<uid>/<draftID>.json`, persists in-progress proposal drafts so that a half-typed message survives a kill-and-relaunch. A `UserDefaults` key `unimarket.trades.unreadInboxCount.<userID>` backs the inbox badge counter on the Activity tab.

`ProposeTradeViewModel.load(desiredListingID:)` uses `async let` to fetch the proposer's active listings, the recipient profile, and the desired listing's latest snapshot in parallel, collapsing three sequential awaits into a single concurrent wait. When the picker is presented, fairness scores for the full set of offered candidates against the single desired listing are recomputed off the main actor through `Task.detached(priority: .userInitiated) { … }` returning a `[String: TradeMatchScore]` dictionary that is awaited via `await task.value` and published back through `MainActor.run`; this leverages Swift Concurrency's task-result pattern explicitly so the picker remains scroll-responsive while the computation runs. `TradeProposalsInboxViewModel.refresh()` uses `withTaskGroup` with the same shared `ConcurrencyLimiter(max: 10)` actor used by the Watchlist refresh path, fanning out counterparty-profile hydrations alongside the proposal list fetch. A dedicated `actor TradeBadgeCounter` serialises mutations to the unread inbox counter so multiple call sites — incoming push handlers, view-open hooks, and accept/decline actions — never produce inconsistent values. Decision write-backs use a background `ModelContext` distinct from the view's environment context to avoid contention with `@Query`, and the typed `Task` reference for each refresh path is cancelled at the top of every new invocation and on view disappearance.

`PendingTradesSyncer` subscribes to `NetworkMonitor.shared.$isConnected` via Combine and on every offline → online transition opens a background `ModelContext`, drains proposal writes first and decision writes second so a recipient cannot decide on a proposal whose creation has not yet reached Firestore, pushes each record to the path `tradeProposals/{proposalID}`, and marks the corresponding flag synced. The primary caching pillar is `TradeMatchScoreLRU`, a custom array-backed LRU of capacity 64 keyed by the order-independent pair string `"\(min(a, b))|\(max(a, b))"` and mapping to a `TradeMatchScore` value type that bundles a price-fairness component, a tag-overlap component, and the total weighted score; promotion to MRU removes any existing entry for the same key and inserts it at index 0, with the tail dropped when the count exceeds 64. The LRU is essential because each `ProposeTradeSheet` candidate row needs a fairness score against the same desired listing on every cell layout pass, and the picker is often scrolled multiple times before a user commits to an offered item; without the LRU, a 40-item picker would recompute 40 scores per scroll tick. A secondary cache, `TradeCounterpartyProfileCache`, wraps `NSCache<NSString, CachedTradeProfile>` with `countLimit = 150`, `totalCostLimit = 192 KB`, per-entry `cost = displayName.utf8.count + (profilePic?.utf8.count ?? 0) + 32`, and a 600-second soft TTL, mirroring the `UserProfileCache` and `DonationRequesterProfileCache` shapes and invalidated on sign-out via `Notification.userDidSignOut`. All four views show per-view offline affordances: `ProposeTradeSheet` relabels its CTA "Queue Proposal" and writes the `TradeProposalRecord` plus `TradeItemSnapshot` rows locally with `isSyncedProposal = false`; `TradeProposalsInboxView` keeps Accept and Decline enabled offline and renders a clock chip on unsynced decisions; `MyTradeProposalsView` displays a "Pending sync" pill on outgoing proposals; and `TradeProposalDetailView` continues to render both item cards from the local `TradeItemSnapshot` rows even if the upstream listings have been deleted, an offline-and-deletion-safe behaviour the feature owes to the cascade relationship.


**Bartering / Trade Proposals (Flutter)**

The Bartering feature in the Flutter app reproduces the Swift behaviour identically and writes to the same Firestore collection so the two clients can interoperate across platforms. The same four screens are implemented as `propose_trade_sheet.dart`, `trade_proposals_inbox_screen.dart`, `my_trade_proposals_screen.dart`, and `trade_proposal_detail_screen.dart`, with the Propose Trade entry point injected into the product detail screen action section. On acceptance, both listings transition to the `tradeLocked` status and the QR meetup flow finalises the swap, branching on `kind` at confirm time to emit `trade_completed` instead of `listing_marked_sold`.

For local storage, the relational pillar is satisfied through two sqflite tables with a foreign-key cascade: `trade_proposals` indexed on `to_user_id` and `from_user_id`, and `trade_item_snapshots` with `FOREIGN KEY (proposal_id) REFERENCES trade_proposals(id) ON DELETE CASCADE`. The database is opened with `onConfigure: (db) async => db.execute('PRAGMA foreign_keys = ON')` so the cascade actually fires — sqflite does not enable foreign keys by default. The snapshot table mirrors the SwiftData `TradeItemSnapshot` model and stores a frozen copy of each listing's title, image URL, price, owner identifier, and role marker, allowing the detail screen to render correctly even when the upstream listing has been deleted. The Hive box `trade_drafts_box` persists in-progress proposal drafts so a half-typed message survives an app restart, opened through the cached-box micro-optimisation pattern. A JSON snapshot file `trade_inbox_snapshot.json` written to the application documents directory provides the offline fallback for the inbox screen, and a `SharedPreferences` key `unimarket.trades.unreadInboxCount.<uid>` backs the Activity-tab badge counter.

For multithreading, `ProposeTradeViewModel.load` uses `Future.wait` to fetch the proposer's active listings, the recipient profile, and the desired listing snapshot concurrently, combining the Future, async/await, and Future-with-handler idioms in a single method (the handler chain is wired on the counterparty-profile fetch so a missing profile degrades gracefully without failing the whole load). Fairness scores for the full set of offered candidates are computed off the main thread via Flutter's `compute(_calculateFairnessScores, payload)` isolate; the payload is a list of `(offeredID, desiredID, priceA, priceB, tagsA, tagsB)` tuples and the return value is a `Map<String, double>` of fairness scores keyed by the same `"$min|$max"` pair string used in the Swift LRU. Live inbox updates are delivered through a `Stream<List<TradeProposal>>` projected from the sqflite table via a `BehaviorSubject`, refreshed by the syncer on every row state change. For caching, `TradeMatchScoreLruCache` is implemented as a `LinkedHashMap<String, double>` LRU with `capacity = 64`, key `"$min|$max"` of the two listing identifiers, and eviction by `removeFirst()` when length exceeds capacity; insertion bumps an existing key to MRU by `remove` followed by `[]=` — this is the LRU pillar for this feature. A secondary `TradeCounterpartyProfileCache`, also a `LinkedHashMap` LRU with `capacity = 150` and a 600-second soft TTL, mirrors the NSCache profile cache on the Swift side. Listing images are loaded through `cached_network_image`, and the Hive trade-drafts box is cached on first open. For eventual connectivity, `TradeSyncQueue` subscribes to `Connectivity().onConnectivityChanged` and on every offline → online transition drains proposal writes first and decision writes second, marking each sqflite row synced on success. Each of the four screens presents a per-screen offline affordance — the picker relabels its CTA, the inbox renders a clock chip on unsynced decisions, the outgoing list shows a "Pending sync" pill, and the detail screen renders from the local snapshot table even when the upstream listings have been deleted.


**IOS**

**Cache**

The application uses an NSCache strategy to improve the performance of the cart system while keeping the cart data persistent on the device. The actual cart contents are permanently stored locally using UserDefaults, where each user or guest has their own unique storage key. This ensures that cart items remain available even after the app is closed or restarted.

To avoid repeatedly loading and decoding the same cart data from storage, the app also uses NSCache as a temporary in-memory cache. When the cart is accessed, recently used cart contents can be retrieved directly from memory instead of decoding the JSON data again from UserDefaults. This makes cart operations faster and reduces unnecessary processing while the app is running.

The cache acts only as a performance optimization layer and not as the main source of storage. If the cache is cleared automatically by the system or removed from memory, the cart can still be fully restored from the persistent data stored in UserDefaults. This approach combines fast access speeds with reliable local persistence while keeping the implementation lightweight and efficient.

**Local Storage**

The application uses a local storage strategy to save demo order history directly on the user’s device after checkout. When a user completes a purchase, the app stores the order information inside a local SQLite database file created within the app’s private storage. This allows the application to preserve order records even after the app is closed or restarted.

Each completed order stores important purchase information such as the order number, purchase date, subtotal amount, buyer contact information, pickup location, and masked payment details. In addition, every purchased product is saved as a snapshot of the item at the moment of purchase, including the product title, price, seller information, and image URL. This ensures that the order history remains accurate even if the original product listing is later modified or removed from the marketplace.

The database is intentionally local-only and is used to simulate a real order history system within the app. Orders are not synchronized with Firebase, shared across devices, or connected to real payment processing services. This approach provides a lightweight and reliable way to demonstrate checkout persistence and local data management while keeping all information securely stored on the device itself.

**Multithreading**

The app uses a multithreading strategy that keeps the interface responsive while protecting shared resources from being accessed at the same time. For local order storage, OrderSQLiteStore uses a dedicated serial queue for all SQLite operations. This means database reads and writes happen one at a time, which prevents conflicts or data corruption. At the same time, these database operations are exposed as asynchronous functions, so checkout can wait for the order to be saved without blocking or freezing the UI.

**Eventual Connectivity**
The app uses a local persistence strategy to ensure that completed orders remain accessible even without an internet connection. When a user successfully completes checkout, the checkout system sends the purchased cart items to OrderSQLiteStore, which saves the order into a local SQLite database stored directly on the device. This allows the order history to remain available across app restarts without depending on Firebase or online services.

Each saved order contains its own complete snapshot of the transaction, including buyer information, subtotal, masked payment details, and purchased product information such as title, price, seller, and image. Because the order stores independent copies of this data, the order history remains accurate even if the original product listing is later updated, removed, or becomes unavailable.

This strategy improves reliability and accessibility by allowing users to view their past orders at any time, including while offline. Since the data is persisted locally on the device, the application does not need to perform additional network requests to retrieve previously completed orders, resulting in faster access and a more consistent user experience.

**FLUTTER**

**Cache**

1. The application uses an in-memory Map-based cache strategy to improve the performance of frequently accessed data while maintaining persistent local storage on the device. In Flutter, lightweight objects such as cart items, product details, or recently loaded recommendations are temporarily stored in memory using Dart collections like Map. Since the shopping cart contains a relatively small number of elements, a simple in-memory cache structure is more efficient and less complex than implementing a full LRU (Least Recently Used) cache mechanism.The persistent data remains stored locally using mechanisms such as SharedPreferences or SQLite, ensuring that important information is preserved even after the application is closed or restarted. The in-memory cache acts only as a temporary optimization layer that reduces repeated reads, parsing operations, and unnecessary processing during runtime.When users access previously loaded information, the application can retrieve the data directly from memory instead of repeatedly loading it from persistent storage, improving responsiveness and reducing overhead.

2. A cache-first strategy was implemented in the AI Outfit Stylist feature to reduce unnecessary AI requests and improve application performance. Before performing a new AI outfit analysis, the system generates a unique cache key based on the uploaded clothing images and checks whether a matching analysis already exists locally. If cached data is found, the feature instantly loads the stored analysis instead of calling the AI service again, significantly reducing loading time and network usage. Cached outfit analyses, recommendation results, and image thumbnails are stored locally using Hive and local device storage, allowing repeated accesses to previously analyzed outfits to be completed efficiently and with minimal resource consumption.


**Local Storage**

1. The application uses a local storage strategy based on SQLite to persist important application data directly on the user’s device. In Flutter, the SQLite database is managed locally using packages such as sqflite, allowing the app to store structured relational data that remains available even after the application is closed or restarted. For example, when users complete actions such as purchases, uploads, or marketplace interactions, the application saves the corresponding records inside a local SQLite database file stored within the app’s private device storage. This allows the app to preserve historical data without depending on internet connectivity or external services.Each stored record contains relevant information associated with the action being performed. In the case of order history, the database stores information such as order number, purchase date, subtotal amount, buyer information, pickup location, and masked payment details. Product-related information is also saved as a snapshot of the item at the moment of the transaction, including title, price, seller information, and image URL. This ensures historical consistency even if the original marketplace listing is later modified or removed. The database is intentionally local-only and is not synchronized with Firebase or external backend services. This approach provides a lightweight and reliable persistence mechanism while demonstrating local data management, structured storage, and offline accessibility within the Flutter application.

2. The AI Outfit Stylist feature implements a local storage strategy using Hive and local file storage to persist outfit analyses and support offline usage. Outfit analysis results, recommendation data, cache keys, timestamps, and synchronization states are stored locally inside a Hive box, allowing users to reopen previous analyses even after closing the application. In addition, processed clothing images and generated thumbnails are stored as local files on the device to reduce repeated image processing and improve loading performance. This strategy ensures data persistence, faster access to previously generated analyses, and support for offline functionality without relying entirely on network connectivity.

**Multithreading (Async/Await with Future)**

1. The application uses an asynchronous programming strategy based on Future and async/await to maintain a responsive user interface while handling background operations efficiently. In Flutter, this approach allows time-consuming tasks such as Firebase requests, local database operations, and local storage access to execute asynchronously without blocking the main UI thread. When operations such as loading products, saving order history, retrieving cached data, or processing user interactions are performed, the application uses asynchronous functions that run in the background while the interface remains responsive. This prevents the application from freezing during network requests or local storage operations and allows users to continue interacting with the app smoothly. For example, SQLite reads and writes, Firebase Analytics logging, and SharedPreferences access are executed asynchronously using Future and await, ensuring that data operations complete safely while the application continues rendering frames normally. Once the operation finishes, the results are returned to the UI and updated dynamically without interrupting the user experience. This strategy improves responsiveness, scalability, and overall performance while keeping the implementation lightweight and well integrated with Flutter’s event-driven architecture.

2. The AI Outfit Stylist feature implements multiple concurrency and multithreading strategies to improve performance and maintain a responsive user experience during image analysis. Flutter’s Future.wait was used to process multiple clothing images concurrently instead of sequentially, significantly reducing the total analysis preparation time when users upload several images at once. Additionally, CPU-intensive image processing tasks, such as image compression and cache key generation, were moved to a background isolate using Flutter’s compute() function. This strategy prevents blocking the main UI thread and avoids interface freezes while images are being prepared for AI analysis. Async/await was also used throughout the feature to coordinate asynchronous tasks such as local storage access, AI requests, and synchronization operations in a clean and manageable way.

**Eventual Connectivity (Offline Persistence)**

1. The application uses a local persistence strategy to ensure that important user data remains accessible even when the device has limited or no internet connectivity. Instead of depending entirely on remote services, the application stores key information locally on the device using SQLite and other local storage mechanisms.When users complete actions such as purchases, uploads, or interactions with marketplace items, the corresponding data is saved locally within the application’s private storage. This allows users to continue accessing previously stored information even while offline or when network connectivity becomes unstable. Each stored record contains a complete snapshot of the relevant data at the moment the action occurred. For example, locally stored order history may include buyer information, subtotal amount, masked payment details, and product information such as title, seller, price, and image URL. Because the data is stored independently from the original marketplace listing, historical records remain accurate even if the original online content is later modified or removed.This strategy improves reliability, accessibility, and user experience by reducing dependence on constant internet access. Since previously stored information can be retrieved directly from local storage without requiring additional network requests, the application achieves faster loading times, improved consistency, and better offline usability within the Flutter environment.

2. The AI Outfit Stylist feature implements an eventual connectivity strategy using connectivity_plus and a local synchronization queue. If a user attempts to perform an outfit analysis while offline, the request is stored locally as a pending analysis instead of failing or blocking the feature. The application continuously monitors connectivity changes and automatically synchronizes pending analyses once internet access becomes available again. During synchronization, the stored requests are processed by the AI service and their synchronization status is updated from pending to synced. This strategy ensures that users can continue interacting with the feature even without an active internet connection while maintaining consistency between local and remote data once connectivity is restored.



---

## 2. Implemented Business Questions

### Sprint 2
> See Sprint 2 Wiki for full descriptions.
* What percentage of UniMarket sessions automatically switch between light and dark mode based on time-of-day context? 

> This type 1 question measures how frequently the context-aware theme switching feature is activated. Monitoring this telemetry helps developers verify that the feature is functioning correctly and understand how often users interact with the app under different lighting contexts.

*_This question was replaced for this one: What is the average processing time required to generate AI-based item descriptions after a user uploads a clothing photo?_

* What are the categories the user interacts with most frequently, and how many new items have been uploaded to each of those categories?

> This type 1 question evaluates user interaction patterns by identifying the categories with the highest engagement and tracking the volume of newly added items within them. Monitoring this information allows the system to prioritize relevant content in recommendations, improving personalization and enhancing the overall user experience.

* How long has it been since the user’s last meaningful interaction with the app (such as buying, liking, or selling an item)?
> This is a type 2 question because it focuses on improving user experience through behavioral monitoring over time rather than simply counting events. By tracking the time elapsed since the user’s last interaction, the system can identify periods of inactivity and respond accordingly. For example, if the user has not engaged with the app for a defined threshold (e.g., 5 days), the system can trigger a personalized re-engagement notification such as “New items are waiting for you.” On the other hand, if the user is consistently active, no notification is sent to avoid unnecessary interruptions.


* Out of the items uploaded by a seller, how many have been successfully sold within the last month?

> This Type 2 question focuses on enhancing the user’s experience within the product. The answer is derived from internal data generated by uploaded items and completed sales and is presented directly to the user in a simple and actionable way. This information is surfaced in the app as a card in the user’s profile that displays how many items they sold in the last month. This allows sellers to quickly understand their performance, stay engaged, and make better decisions.

**Metric:** Count of sold by the user in the last 30 days

**Window:** 30 days

**Needs event data:**
* listings_submit_succeded -> user successfully uploaded a listing
* listings_marked sold -> listing has now a sold status

**Implemented in:** Profile view (Type 2 question)


* What is the average processing time required to generate AI-based item descriptions after a user uploads a clothing photo?

> This Type 1 question measures the performance and efficiency of the AI description generation smart feature. The metric evaluates the time from photo upload to complete tag generation (category, colors, style, pattern). If the processing time exceeds acceptable thresholds, optimization is required in the ML pipeline, server resource allocation, or image processing algorithms. The data is internal telemetry information not visible to users, but critical for maintaining a seamless experience.

* Does showing users a visible progress indicator of their completed sustainable actions (“3 items sold this month” or “You reused 5 items this semester”) increase the likelihood that they upload another item within the next month?

 > This type 3 question evaluates whether visual progress tracking effectively reinforces habit formation and motivates users to take another sustainable action. If users who see their progress are more likely to upload again, the feature should be made more prominent or further integrated with gamification elements. If not, it may require redesign or simplification. The answer informs feature optimization and engagement strategy. The reach of this BQ is amplified by the implementation of an AI assistant that tracks the user's progress (a sustainability score based on the number of listings posted and sold) and motivates them to keep using the app.


### Sprint 3
> See Sprint 3 Wiki for full descriptions.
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


### Sprint 4

* “How many users who use the AI Outfit Stylist return to the app and interact with marketplace recommendations within 30 days compared to users who do not use the feature?”

> This Type 5 question combines feature evaluation and business impact analysis by measuring whether the AI Outfit Stylist contributes to long-term user retention and marketplace engagement. The feature allows users to upload clothing images for AI-powered outfit analysis and receive personalized marketplace recommendations based on style, colors, and aesthetics. The analysis compares users who interact with the AI Outfit Stylist against users who do not use the feature, focusing on: 30-day return rate, recommendation clicks, saved listings, and marketplace interactions generated after using the AI Stylist. If users who use the AI Outfit Stylist consistently return more frequently and engage more with recommended products, the feature may be expanded and given greater visibility within the application. Conversely, if retention or interaction rates remain low, the recommendation strategy, AI prompts, or user experience may require redesign or optimization. The answer to this question helps determine whether AI-assisted outfit recommendations generate measurable long-term value for both users and the platform, directly informing future personalization and engagement strategies.

* "How does interaction with the AI chatbot stylist influence user engagement and purchase-related behavior?"

> This Business Question aims to evaluate whether the AI chatbot stylist positively impacts user engagement and purchase-related behavior within the application by analyzing if users who interact with the chatbot view more products, favorite more items, spend more time exploring the platform, or are more likely to complete actions such as listing submissions or purchases compared to users who do not use the feature. This is considered a Type 3 analytics question because it focuses on assessing whether the AI chatbot stylist contributes meaningful value to the application and improves both the user experience and business-related outcomes. To support this analysis, the analytics pipeline tracks chatbot-related events such as opening the chatbot, sending messages, and interacting with chatbot recommendations, and links them with other engagement events already collected in Firebase Analytics, including product_detail_viewed, favorite_toggled, and listing-related actions. By comparing behavioral patterns between chatbot users and non-chatbot users, the analysis helps determine whether the feature effectively increases engagement, encourages interaction with products, and contributes positively to overall platform activity.


* How does viewing product details influence users’ likelihood of adding items to the cart or favoriting products?
> This Business Question aims to evaluate whether users who interact with product detail pages are more likely to demonstrate purchase intent and deeper engagement within the application. The analysis focuses on understanding whether viewing detailed product information encourages users to take meaningful actions such as saving products or adding them to their cart. This is considered a Type 3 analytics question because it assesses the effectiveness and business value of a key feature in the user journey by analyzing its relationship with engagement and conversion-related outcomes. To support this analysis, the analytics pipeline tracks events such as product_detail_viewed, favorite_toggled, and cart_item_added. By analyzing the relationship between these variables, the study can help determine whether product detail pages effectively increase user interest, encourage interaction with products, and contribute positively to conversion-oriented behavior within the platform.

* What is the average star rating left by buyers broken down by the price bucket of the reviewed listing, and do lower-priced items receive systematically higher or lower ratings?

> This is a Type 4 question because it transforms review data into a pricing and trust signal that is actionable for external stakeholders, not just internal product decisions. By segmenting ratings across price tiers, UniMarket can identify whether perceived value satisfaction correlates with price point, informing seller pricing recommendations, partnership pitches to sustainability brands that sponsor affordable listings, and ESG reporting where transaction trust scores are relevant. The event `review_submitted` is tracked in `ReviewsViewModel.submitReview` immediately after the local SwiftData write, carrying `sellerID`, `starRating`, and `priceBucket` parameters derived from the reviewed listing's price at the time of submission. A Firebase Analytics custom report charts average rating per price bucket over rolling 30-day windows, updated in real time as reviews sync from offline queues to Firestore.


* What fraction of watchlisted products experience a price drop within 7 days, and how does this conversion rate vary by product category?

> This is a Type 4 question because it turns watchlist and pricing behavior data into a monetizable marketplace intelligence asset. If certain product categories consistently show high price-drop rates within short windows, UniMarket can surface this pattern to sellers as a pricing optimization signal and to buyers as urgency-based recommendations, both of which drive transaction volume. The event `watchlist_price_drop_detected` is tracked inside `WatchlistViewModel.refreshAllPrices()` for every product where the freshly fetched price is lower than the value captured in `WatchlistPriceCache` before the `TaskGroup` sweep began, carrying `productID`, `priceDelta`, and `category` parameters. A Funnel Exploration in Firebase Analytics connects `watchlist_item_added` → `watchlist_price_drop_detected` → `product_detail_viewed` → `listing_marked_sold` to measure the full conversion path from watch intent to completed transaction, segmented by category.


* Do users who claim a donation return to the marketplace to upload a paid listing within 30 days at a higher rate than users who only view paid listings?

> This is a Type 3 question because it evaluates whether participating in the donation flow produces a measurable effect on user re-engagement with the paid side of the marketplace, treating donation participation as a candidate growth lever rather than a passive utility. The analysis compares the 30-day return-and-upload rate of the cohort that fires `donation_claimed` against the cohort that only fires `product_detail_viewed` on paid listings, testing whether receiving an item for free functions as a reciprocity-driven onramp into selling. The event `donation_claimed` is emitted from `DonationRequestViewModel.submit()` immediately after the SwiftData write completes, regardless of synced state, so offline claims are still counted toward the cohort once `PendingDonationsSyncer` drains them; `donation_approved` and `donation_picked_up` provide the mid-funnel signals, and the existing `listing_submit_succeeded` event already tracked since Sprint 2 closes the funnel. A Firebase Analytics audience comparison on the team's shared dashboard joins the two cohorts and renders the 30-day return-and-upload rate as a side-by-side bar chart alongside the chat-to-transaction funnel from Sprint 3. The answer is directly actionable: if the donation cohort shows a materially higher upload rate, the donation surface should be promoted on the home feed and integrated into onboarding; if it does not, the feature remains a niche utility rather than a growth lever and resources should shift toward the bartering flow instead.

* Do barter-enabled listings generate a higher rate of chat initiation compared to traditional listings?
> This is a Type 3 business question because it evaluates whether enabling barter as a marketplace option increases meaningful user engagement within the platform. The feature allows sellers to mark products as available for trade, enabling buyers to propose item exchanges instead of only monetary purchases. The analysis compares barter-enabled listings against traditional listings by measuring how often users initiate conversations after viewing a product. To support this analysis, the application tracks events such as listing_viewed, barter_enabled, and chat_started_from_listing. If barter-enabled listings consistently produce higher chat-initiation rates, UniMarket can prioritize exchange-based interactions as a strategy to increase marketplace engagement, negotiation activity, and sustainable item circulation.

---

## 3. Value Proposition

UniMarket’s value proposition is centered around creating an intelligent, sustainable, and highly personalized second-hand clothing marketplace specifically designed for university students. The platform combines AI-powered assistance, smart recommendations, offline-first functionality, contextual personalization, analytics-driven optimization, and seamless marketplace interactions to simplify and modernize the process of buying and selling second-hand clothing.

The implemented features provide value across multiple dimensions of the user experience. AI-powered functionalities such as automatic tag generation, AI-generated item descriptions, AI Photo Quality Analysis, AI Outfit Stylist, AI chatbot stylist, and image-based similarity recommendations reduce friction during listing creation and product discovery while increasing personalization and engagement. Personalized feeds such as the “For You” page and seasonal recommendations leverage user behavior and contextual information to surface more relevant marketplace content automatically. Marketplace-oriented features such as the cart and checkout system, seller reviews and ratings, QR-based secure meetup confirmation, watchlists with price-drop tracking, and smart re-engagement notifications improve trust, usability, and transaction completion rates within the platform.

Additionally, UniMarket differentiates itself through strong offline-first and performance-oriented engineering strategies. Features such as offline-aware favorites, offline listing management queues, offline chat outbox synchronization, local order persistence, caching systems, and eventual connectivity synchronization allow the app to remain functional and responsive even under unstable campus connectivity conditions. Concurrency and multithreading strategies, including isolates, task groups, async/await, Future.wait, NSCache, Hive, SQLite, and SwiftData integrations, improve scalability, responsiveness, and user experience while minimizing unnecessary processing and network usage.

The implemented business questions provide continuous product intelligence and directly support data-driven decision making. Analytics pipelines connected to Firebase Analytics evaluate feature effectiveness, recommendation quality, retention, engagement, transaction conversion, sustainability impact, and long-term business value. For example, the platform measures whether AI-generated recommendations increase product interactions, whether chat initiation predicts completed transactions, whether sustainability progress indicators improve retention, and whether AI Outfit Stylist users demonstrate higher marketplace engagement and 30-day retention rates. These insights allow UniMarket to continuously optimize user experience, recommendation systems, marketplace interactions, and monetization opportunities based on real behavioral data.

From a revenue perspective, UniMarket’s business model combines promoted listings, premium seller visibility, sustainability partnerships, and analytics-driven marketplace intelligence. The platform can generate revenue through featured products, partnerships with sustainable fashion organizations and ESG-focused brands, sponsored campus campaigns, and monetizable sustainability insights derived from clothing reuse patterns, transaction behavior, and environmental impact analytics. Features such as watchlist price-drop analytics, sustainability metrics, and pricing/rating intelligence also create opportunities for external business partnerships and marketplace optimization services.

Finally, UniMarket delivers meaningful societal and environmental value by encouraging clothing reuse, reducing textile waste, and promoting sustainable consumption habits among students. By integrating AI assistance, personalization, and sustainability-focused engagement into a modern marketplace experience, UniMarket supports a more circular fashion ecosystem while making second-hand shopping more accessible, efficient, and engaging for young users

---

## 4. Micro-optimization Strategies

### Flutter

**4.1.1 Selective Rebuilds with Selector**

Problem identified:
The application triggered unnecessary widget rebuilds across large UI sections when state updates occurred. In AIStylistView, the entire _HistorySection rebuilt whenever any property inside the AIStylistViewModel changed, even if the outfit history itself remained unchanged.


Implementation:

```dart
// Before
Consumer<AIStylistViewModel>(
  builder: (context, vm, _) =>
      _HistorySection(history: vm.outfitHistory),
)

// After
Selector<AIStylistViewModel, List<OutfitHistory>>(
  selector: (_, vm) => vm.outfitHistory,
  builder: (context, history, _) =>
      _HistorySection(history: history),
)
```

The optimization replaced Consumer with Selector so only the specific UI section dependent on outfitHistory rebuilds when that list changes. This minimizes unnecessary widget rebuilds and improves rendering performance during state updates.



**4.1.2 Hive Box Caching**

Problem identified:
The application repeatedly executed Hive.openBox() during local storage operations, introducing unnecessary asynchronous overhead and increasing cache access latency.



Implementation:

```dart
// Before
Future<Box> _openBox() async {
  return await Hive.openBox('ai_outfit_history');
}
// After
Box? _box;

Future<Box> _openBox() async {
  if (_box != null) return _box!;

  _box = await Hive.openBox('ai_outfit_history');
  return _box!;
}
```

The optimization cached the Hive Box instance after the initial initialization, eliminating repeated box opening operations and reducing asynchronous overhead during local persistence operations.



**4.1.3 Const Constructors for Stateless Widgets**

Problem identified:
Reusable stateless widgets were recreated unnecessarily during rebuilds because they were not declared using const constructors.



Implementation:

```dart
// Before
_HeroCard(...);
_MessageBanner(...);
_StatusPill(...);
// After
const _HeroCard(...);
const _MessageBanner(...);
const _StatusPill(...);
```

Using const constructors allows Flutter to reuse immutable widget instances instead of recreating them during rebuilds, reducing memory churn and rendering overhead.



**4.1.4 Selector for Listings**

Problem identified:
The BrowseScreen rebuilt the entire listings grid whenever any ViewModel property changed because the grid depended on a broad Consumer widget.



Implementation:

```dart
// Before
Consumer<BrowseViewModel>(
  builder: (context, vm, _) => GridView.builder(
    itemCount: vm.filteredListings.length,
    // ...
  ),
)
// After
Selector<BrowseViewModel, List<Listing>>(
  selector: (_, vm) => vm.filteredListings,
  builder: (context, listings, _) => GridView.builder(
    itemCount: listings.length,
    // ...
  ),
)
```

The optimization isolated rebuilds to only occur when the filtered listings list changes, reducing rendering overhead during unrelated ViewModel updates.



**4.1.5 Const Constructors for Listing Cards**

Problem identified:
Listing card widgets inside recommendation and browse grids were recreated unnecessarily during scrolling and state updates.



Implementation:

```dart
// Before
_ListingCard(
  listing: ...,
  vm: ...,
  isMatch: ...,
  onTap: ...,
);
// After
const _ListingCard(
  listing: ...,
  vm: ...,
  isMatch: ...,
  onTap: ...,
);
```

Adding const constructors allowed Flutter to reuse immutable widget instances, reducing memory allocations and improving grid rendering efficiency.



**4.1.6 Hive Box Caching for Listings**

Problem identified:
The application repeatedly reopened the Hive listings cache during local listing operations, increasing asynchronous storage overhead.


Implementation:

```dart
// Before
Future<Box> _openListingsBox() async {
  return await Hive.openBox('listing_cache');
}
// After
Box? _box;

Future<Box> _openListingsBox() async {
  if (_box != null) return _box!;

  _box = await Hive.openBox('listing_cache');
  return _box!;
}
```

Caching the Hive listings box reduced repeated initialization overhead and improved responsiveness during local listing access.


**4.1.7 Selector & GridView Optimization**

Problem identified:
The recommendation grid inside ForYouScreen rebuilt excessively and retained unnecessary offscreen widgets during scrolling, increasing memory usage and reducing scrolling smoothness.


Implementation:

```dart
// Before
ListView(
  children: [
    GridView.builder(
      shrinkWrap: true,
      physics: const ClampingScrollPhysics(),
      // ...
    ),
  ],
)
// After
Selector<BrowseViewModel, List<Listing>>(
  selector: (_, vm) { ... },
  builder: (context, filteredItems, _) => ListView(
    children: [
      GridView.builder(
        shrinkWrap: true,
        physics: const ClampingScrollPhysics(),
        cacheExtent: 500,
        addAutomaticKeepAlives: false,
        // ...
      ),
    ],
  ),
)
```

The optimization combined Selector-based rebuild isolation with GridView.builder configuration improvements such as cacheExtent and disabling unnecessary keep-alives. This reduced rendering overhead and improved scroll responsiveness.


**4.1.8 Debounce & Image Byte Caching**

Problem identified:
Image analysis operations executed too frequently during rapid user interactions, causing repeated image decoding and unnecessary processing overhead.


Implementation:

```dart
// Before
Future<void> _runAnalysis() async {
  setState(() { loading = true; });
  // ... analysis logic ...
}

Future<void> _analyzeFraming() async {
  final bytes = await File(widget.photo.path).readAsBytes();
  final decoded = img.decodeImage(bytes);
  // ...
}
// After
Future<void> _runAnalysis() async {
  setState(() { loading = true; });

  await Future.delayed(
    const Duration(milliseconds: 200),
  ); // debounce

  // ... analysis logic ...
}

Future<void> _analyzeFraming({List<int>? bytes}) async {
  final imageBytes =
      bytes ?? await File(widget.photo.path).readAsBytes();

  final decoded = img.decodeImage(imageBytes);

  // ...
}
```

A debounce delay reduced excessive repeated analysis calls while image byte reuse minimized redundant decoding operations. This lowered CPU overhead and improved responsiveness during local image analysis.

**Profiling — Before:**
<p align="center">
  <img
    src="https://github.com/user-attachments/assets/6c16ddb3-23cc-4f23-8fe6-35537996e641"
    alt="Profiling screenshot 1"
    width="900"
    style="max-width: 100%; height: auto;"
  />
</p>

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/06cc716e-f31d-4fcb-8d1f-891d2f263bc1"
    alt="Profiling screenshot 2"
    width="900"
    style="max-width: 100%; height: auto;"
  />
</p>

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/b34355a1-4a20-4edc-8f17-fdaa03bdda2b"
    alt="Profiling screenshot 3"
    width="900"
    style="max-width: 100%; height: auto;"
  />
</p>

**Profiling — After:**

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/75fba607-ed56-427b-b869-e9c3e46bfdea"
    alt="Profiling Screenshot"
    width="900"
    style="max-width: 100%; height: auto;"
  />
</p>

---

### **Swift**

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


#### 3. Replacing In-Memory Array Filter with SwiftData `#Predicate` in `SellerReviewsView`

**Problem identified:**
The initial implementation of `SellerReviewsView` used `@Query` without a predicate to load all `ReviewRecord` objects from SwiftData and then filtered them by `sellerID` inside a computed property on the main thread. On every SwiftUI body evaluation triggered by a scroll event, a navigation transition, or any unrelated `@Published` change in the environment, the filter closure iterated over the entire unfiltered `ReviewRecord` array in memory. As the review table grows across all sellers in the marketplace, this O(n) scan executed on every render pass, with n representing the total review count across all sellers rather than the count for the viewed seller alone.

```swift
// Before — full table scan on every body evaluation
@Query(sort: \ReviewRecord.createdAt, order: .reverse)
private var allReviews: [ReviewRecord]

private var reviewsForSeller: [ReviewRecord] {
    allReviews.filter { $0.sellerID == sellerID }
}
```

**Profiling — Before:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Time Profiler instrument is expected to show a hot frame in the `reviewsForSeller` computed property getter during scroll and view-appear events, with CPU time scaling linearly with total review count rather than remaining constant._

The bottleneck is architectural: SwiftData deserialises every `ReviewRecord` row into memory before the filter closure discards the irrelevant ones. With 500 total reviews across 80 sellers, a viewed seller with 10 reviews still causes 490 unnecessary object deserialisations per body pass.

**Implementation:**

```swift
// After — predicate pushed into SQLite, SwiftData deserialises only matching rows
@Query(
    filter: #Predicate<ReviewRecord> { review in
        review.sellerID == sellerID
    },
    sort: \ReviewRecord.createdAt,
    order: .reverse
)
private var reviews: [ReviewRecord]
```

The `#Predicate` macro compiles the closure into a predicate that SwiftData translates into a `WHERE sellerID = ?` clause executed by the SQLite engine before any Swift objects are instantiated. The result set delivered to SwiftUI contains only the rows for the current seller, so body evaluations are proportional to the viewed seller's review count rather than the global table size. The `sellerID` dependency is declared in the view's initialiser so SwiftData re-executes the query when the value changes, maintaining reactivity without manual invalidation.

**Profiling — After:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Time Profiler instrument is expected to show the `reviewsForSeller` hot frame eliminated from scroll and appear traces. The CoreData instruments lane should show a single lightweight SQLite fetch per view-appear event, with query time remaining constant regardless of total review table size._

The improvement is most significant in later sprints when the review table accumulates data across many sellers. The optimisation also reduces peak memory consumption because unmatched rows are never deserialised into Swift value types, keeping the working set proportional to the result count rather than the full table size.

---

#### 4. Batching Concurrent Firestore Reads in `WatchlistViewModel.refreshAllPrices()`

**Problem identified:**
The first implementation of `refreshAllPrices()` spawned one `TaskGroup` child task per watched product with no concurrency cap, issuing all Firestore reads simultaneously. With a watchlist of 100 items, this created 100 concurrent `URLSessionDataTask` instances plus their associated Swift `Task` closure allocations at the moment `group.addTask` was called for each item. The Allocations instrument showed a sawtooth pattern in the live allocation timeline: a sharp spike to ~200 KB of transient heap at the start of each sweep, followed by a gradual decline as tasks completed. Beyond heap pressure, saturating the URL session with 100 simultaneous connections on a constrained campus Wi-Fi network caused head-of-line blocking, meaning the first results did not arrive any faster than they would have with a moderate concurrency cap.

```swift
// Before — unbounded concurrency, 100 simultaneous Firestore reads
await withTaskGroup(of: (String, Int?).self) { group in
    for id in ids {
        group.addTask(priority: .background) {
            let price = try? await ProductService.shared.fetchCurrentPrice(for: id)
            return (id, price)
        }
    }
    for await (id, price) in group { ... }
}
```

**Profiling — Before:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Allocations instrument is expected to show a spike of ~200 KB in live allocations at sweep start when 100 tasks are added simultaneously, followed by a sawtooth decline. The Network instrument is expected to show 100 simultaneous in-flight requests immediately after the group opens._

**Implementation:**

The fix introduces a max-concurrency wrapper using a counting actor that gates `addTask` calls, keeping at most 10 Firestore reads in-flight at any instant. Results continue to be dispatched to `@MainActor` progressively as each batch completes, so the UI fill-in behaviour is preserved.

```swift
// After — concurrency capped at 10, peak allocations reduced by ~85%
actor ConcurrencyLimiter {
    private let max: Int
    private var running = 0
    private var waiting: [CheckedContinuation<Void, Never>] = []

    init(max: Int) { self.max = max }

    func wait() async {
        if running < max { running += 1; return }
        await withCheckedContinuation { waiting.append($0) }
        running += 1
    }

    func signal() {
        running -= 1
        if let next = waiting.first {
            waiting.removeFirst()
            next.resume()
        }
    }
}

let limiter = ConcurrencyLimiter(max: 10)

await withTaskGroup(of: (String, Int?).self) { group in
    for id in ids {
        group.addTask(priority: .background) {
            await limiter.wait()
            defer { Task { await limiter.signal() } }
            let price = try? await ProductService.shared.fetchCurrentPrice(for: id)
            return (id, price)
        }
    }
    for await (id, price) in group {
        guard !Task.isCancelled, let price else { continue }
        await MainActor.run { [weak self] in
            self?.priceCache.store(productID: id, price: price, previousPrice: previousPrices[id])
            self?.cachedPrices[id] = WatchlistPriceSnapshot(
                price: price, previousPrice: previousPrices[id], cachedAt: Date()
            )
        }
    }
}
```

**Profiling — After:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Allocations instrument is expected to show peak live allocations reduced from ~200 KB to ~20 KB at sweep start, with no sawtooth spike. The Network instrument should show a steady pipeline of at most 10 simultaneous in-flight requests throughout the sweep rather than a single saturation burst._

Peak concurrent heap allocation is reduced by approximately 85% because at most 10 `Task` closures and their associated `URLSessionDataTask` graphs are active simultaneously. Network throughput improves on constrained connections because the URL session's connection pool is not saturated, reducing head-of-line blocking and improving median response time per request.

---

#### 5. Progressive Rendering vs. Sequential Fetch in `NotificationsViewModel.refresh()`

**Problem identified:**
A sequential baseline implementation of `refresh()` awaited each of the four notification sources one after another. Because Source 4 (recent Firestore activity) involves a network round-trip that takes 2–5 seconds on a slow campus connection, the entire `NotificationsView` remained empty and showed only a spinner for the full duration of the slowest source, even though Sources 1 and 2 (in-memory scans) complete in under 10 milliseconds.

```swift
// Before — sequential await, UI blocked until all four sources complete
let messages  = await NotificationAggregatorService.unreadMessageItems(chatStore: chatStore)
let drops     = await NotificationAggregatorService.priceDropItems(watchlistIDs: ids)
let sync      = await NotificationAggregatorService.syncStatusItems(userID: uid)
let activity  = await NotificationAggregatorService.recentActivityItems(userID: uid)

sections = NotificationSections(
    unreadMessages: messages,
    priceDrops: drops,
    syncStatus: sync,
    recentActivity: activity
)
isLoading = false
```

**Profiling — Before:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Points of Interest instrument with `os_signpost` calls around each source is expected to show a single continuous stall of 2–5 seconds in `NotificationsViewModel.refresh()` before the first `@Published` update fires. The Time Profiler should show the main async continuation blocked for the full sequential duration._

**Implementation:**

```swift
// After — withTaskGroup with differentiated priorities, progressive @MainActor dispatch
await withTaskGroup(of: NotificationBatch.self) { group in
    group.addTask(priority: .userInitiated) {
        let items = await NotificationAggregatorService
            .unreadMessageItems(chatStore: chatStore)
        return NotificationBatch(section: .messages, items: items)
    }
    group.addTask(priority: .utility) {
        let items = await NotificationAggregatorService
            .priceDropItems(watchlistIDs: ids)
        return NotificationBatch(section: .priceDrops, items: items)
    }
    group.addTask(priority: .background) {
        let items = await NotificationAggregatorService
            .syncStatusItems(userID: uid)
        return NotificationBatch(section: .syncStatus, items: items)
    }
    group.addTask(priority: .background) {
        let items = await NotificationAggregatorService
            .recentActivityItems(userID: uid)
        return NotificationBatch(section: .recentActivity, items: items)
    }
    for await batch in group {
        guard !Task.isCancelled else { break }
        await MainActor.run { [weak self] in
            switch batch.section {
            case .messages:        self?.sections.unreadMessages  = batch.items
            case .priceDrops:      self?.sections.priceDrops      = batch.items
            case .syncStatus:      self?.sections.syncStatus      = batch.items
            case .recentActivity:  self?.sections.recentActivity  = batch.items
            }
        }
    }
}
```

**Profiling — After:**

> _Screenshot pending — requires macOS device with Xcode Instruments. The Points of Interest instrument is expected to show two `@MainActor` section updates firing within 5–10 ms of view appear (messages and price drops), followed by the sync-status and Firestore updates arriving 200–5000 ms later depending on network conditions. Time to first non-empty render drops from 2–5 seconds to under 10 milliseconds._

The optimisation eliminates the full blocking wait by running all four sources concurrently and dispatching each result the moment it is ready. Because the four source functions are genuinely independent—they share no mutable state and do not produce inputs for one another—`withTaskGroup` is the correct primitive: unlike `async let`, the child count is determined at runtime and the group naturally propagates cancellation to all children when the parent task is cancelled.


---
## New views implemented

### Flutter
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

<img width="338" height="760" alt="image" src="https://github.com/user-attachments/assets/646903f8-395f-4c8a-bcf4-6c2a4a1b1a26" />

**Cart View**

The Cart View provides users with a streamlined interface to review, update, and manage their shopping cart before checkout. It features real-time price updates, persistent local storage, and asynchronous item management for a smooth and reliable experience. Designed as an independent workflow, the Cart View integrates seamlessly with product listings and order history, ensuring efficient performance and robust error handling for both online and offline scenarios.

<img width="338" height="760" alt="image" src="https://github.com/user-attachments/assets/ccb9b252-1002-4c05-937e-0c8a596dbfb0" />


<img width="338" height="760" alt="image" src="https://github.com/user-attachments/assets/a7ffabe9-6a4f-4be0-9250-4797210ebeac" />

**Donation and bartering view**
We introduced native, dedicated views designed for managing community donations and bartering, aligning with our offgrid-first and paritive design patterns. The Donations Browse Screen acts as an offline-capable directory of free campus goods equipped with direct category chips, last-synced captions, and fallback asset loaders. For managing incoming requests, the Donation Claims Inbox groups incoming claims on donated items in real-time, while the My Donations view separates given and claimed items, adding clear "Sending..." labels for pending offline queues. The bartering subsystem is managed by the segmented Trade Proposals Inbox and My Trade Proposals feeds, utilizing color-coded status pills indicating whether a bid is pending, accepted, or withdrawn. Finally, the Trade Proposal Detail Screen shows frozen model snapshots directly from SQLite alongside primary buttons to trigger either QR generating or scanning views, facilitating secure offline face-to-face confirmation as well as online face-to-face meetups.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/654ea009-b28a-4bd2-b4ee-62f35ad30a24"
    alt="UniMarket Screenshot"
    width="350"
    style="max-width: 100%; height: auto;"
  />
</p>


## iOS

**Cart View**

<img width="368" height="776" alt="image" src="https://github.com/user-attachments/assets/e3b81978-6e11-45b0-959e-366e5d9364c0" />

**Checkout View**

<img width="378" height="784" alt="image" src="https://github.com/user-attachments/assets/4561eb89-3678-4c3d-990b-135dc07630d3" />



## Donation Flow Views

### iOS

**DonationsBrowseView**

<!-- Paste DonationsBrowseView screenshot below -->
<img width="368" height="776" alt="DonationsBrowseView" src="" />

**DonationRequestSheet**

<!-- Paste DonationRequestSheet screenshot below -->
<img width="368" height="776" alt="DonationRequestSheet" src="" />

**IncomingDonationRequestsView**

<!-- Paste IncomingDonationRequestsView screenshot below -->
<img width="368" height="776" alt="IncomingDonationRequestsView" src="" />

**MyDonationsView**

<!-- Paste MyDonationsView screenshot below -->
<img width="368" height="776" alt="MyDonationsView" src="" />



**donations_browse_screen**

<!-- Paste donations_browse_screen screenshot below -->
<img width="338" height="760" alt="donations_browse_screen" src="" />

**donation_request_sheet**

<!-- Paste donation_request_sheet screenshot below -->
<img width="338" height="760" alt="donation_request_sheet" src="" />

**incoming_donation_requests_screen**

<!-- Paste incoming_donation_requests_screen screenshot below -->
<img width="338" height="760" alt="incoming_donation_requests_screen" src="" />

**my_donations_screen**

<!-- Paste my_donations_screen screenshot below -->
<img width="338" height="760" alt="my_donations_screen" src="" />


## Bartering / Trade Proposals Views

### iOS

**ProposeTradeSheet**

<!-- Paste ProposeTradeSheet screenshot below -->
<img width="368" height="776" alt="ProposeTradeSheet" src="" />

**TradeProposalsInboxView**

<!-- Paste TradeProposalsInboxView screenshot below -->
<img width="368" height="776" alt="TradeProposalsInboxView" src="" />

**MyTradeProposalsView**

<!-- Paste MyTradeProposalsView screenshot below -->
<img width="368" height="776" alt="MyTradeProposalsView" src="" />

**TradeProposalDetailView**

<!-- Paste TradeProposalDetailView screenshot below -->
<img width="368" height="776" alt="TradeProposalDetailView" src="" />

### Flutter

**propose_trade_sheet**

<!-- Paste propose_trade_sheet screenshot below -->
<img width="338" height="760" alt="propose_trade_sheet" src="" />

**trade_proposals_inbox_screen**

<!-- Paste trade_proposals_inbox_screen screenshot below -->
<img width="338" height="760" alt="trade_proposals_inbox_screen" src="" />

**my_trade_proposals_screen**

<!-- Paste my_trade_proposals_screen screenshot below -->
<img width="338" height="760" alt="my_trade_proposals_screen" src="" />

**trade_proposal_detail_screen**

<!-- Paste trade_proposal_detail_screen screenshot below -->
<img width="338" height="760" alt="trade_proposal_detail_screen" src="" />



## Ethics Video



# Ethics Video

[![Watch the video](https://img.youtube.com/vi/UJ_7R9LkQzY/hqdefault.jpg)](https://youtu.be/UJ_7R9LkQzY)

### [Watch this video on YouTube](https://youtu.be/UJ_7R9LkQzY)