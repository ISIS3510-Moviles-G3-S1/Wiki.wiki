# Sprint 4 - Final Deliverable

## 1. Implemented Features

### Sprint 2
<!-- Copiar/pegar el bloque de features de Sprint 2 tal como aparece en el Sprint 3 Wiki -->

### Sprint 3
<!-- Copiar/pegar el bloque de features de Sprint 3 tal como aparece en el Sprint 3 Wiki -->

### Sprint 4

**[Feature name — Flutter/Swift/Both]**

> _Assigned to: [Name]_

[Description of the feature: what it does, why it was implemented, which platform(s) it targets, and how it connects to the app's value proposition.]

**[Feature name — Flutter/Swift/Both]**

> _Assigned to: [Name]_

[Description.]

**[Feature name — Flutter/Swift/Both]**

> _Assigned to: [Name]_

[Description.]

**[Feature name — Flutter/Swift/Both]**

> _Assigned to: [Name]_

[Description.]

**[Feature name — Flutter/Swift/Both]**

> _Assigned to: [Name]_

[Description.]

---

## 2. Value Proposition

<!-- [Max 10 points] Justify the value proposition of the app based on implemented features, business questions, revenue model, and collected data. -->

UniMarket is a second-hand clothing marketplace designed exclusively for university students, combining [key differentiators: e.g., AI-powered features, sustainability tracking, personalized recommendations…].

**Implemented features that support the value proposition:**
- [Feature] → [Value delivered]
- [Feature] → [Value delivered]

**Business questions that validate the proposition:**
- [BQ] → [Insight generated and decision it enables]
- [BQ] → [Insight generated and decision it enables]

**Revenue model:**
[Describe the monetization strategy: e.g., premium listings, sustainability data partnerships, sponsored recommendations, etc.]

**Data collected and its strategic value:**
[Describe what behavioral, transactional, or environmental data is collected and how it strengthens the platform's position.]

---

## 3. Implemented Business Questions

<!-- List ALL BQs across sprints, clearly labeled by sprint. -->

### Sprint 2
* [BQ text]
> [Type classification and justification. Describe what the answer enables in the system.]

* [BQ text]
> [Type classification and justification.]

### Sprint 3
* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

### Sprint 4
* [BQ text]
> [Type classification and justification. For Type 3/4, describe what product or business decision it drives.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

* [BQ text]
> [Type classification and justification.]

---

## 4. Micro-optimization Strategies

<!-- [Max 40 points] For each optimization: show profiling BEFORE, describe the implementation, show profiling AFTER. -->

### 4.1 [Optimization name — Flutter]

**Problem identified:**
[Describe the performance bottleneck observed: e.g., redundant rebuilds, blocking I/O on main thread, excessive Firestore reads, etc.]

**Profiling — Before:**

![Before profiling screenshot](<!-- image URL -->)

[Describe what the profiling tool (e.g., Flutter DevTools, Xcode Instruments) showed: frame times, memory allocations, CPU usage, number of widget rebuilds, etc.]

**Implementation:**

```dart
// Code before the optimization
```

```dart
// Code after the optimization
```

[Explain the change: what pattern was applied, why it addresses the root cause, and any trade-offs introduced.]

**Profiling — After:**

![After profiling screenshot](<!-- image URL -->)

[Quantify the improvement: e.g., "Frame render time dropped from X ms to Y ms", "Firestore reads reduced from N to 1 per TTL window."]

---

### 4.2 [Optimization name — Swift]

**Problem identified:**
[Description.]

**Profiling — Before:**

![Before profiling screenshot](<!-- image URL -->)

[Description of Instruments trace: Time Profiler, Allocations, Hangs, etc.]

**Implementation:**

```swift
// Code before
```

```swift
// Code after
```

[Explanation.]

**Profiling — After:**

![After profiling screenshot](<!-- image URL -->)

[Quantified improvement.]

---

### 4.3 [Optimization name — Flutter or Swift]

**Problem identified:**
[Description.]

**Profiling — Before:**

![Before](<!-- image URL -->)

[Description.]

**Implementation:**

```dart
// or swift
```

[Explanation.]

**Profiling — After:**

![After](<!-- image URL -->)

[Quantified improvement.]

---

## 5. Multi-threading / Concurrency Strategy

### **Flutter**

**5.1.1 [Feature name]**

[Describe the concurrency pattern used: Future, Future.wait, compute/isolate, Stream, async/await. Explain why this pattern was chosen for this specific feature and what the alternative (sequential execution) would have cost in terms of latency or UI responsiveness.]

```dart
// Representative code snippet
```

[Explain what each concurrent path does, how results are combined, and how the main thread is protected.]

**5.1.2 [Feature name]**

[Description.]

```dart
// Snippet
```

[Explanation.]

### **Swift**

**5.2.1 [Feature name]**

[Describe the Swift concurrency primitive used: async let, withTaskGroup, withThrowingTaskGroup, Task, Task.detached, actor isolation, MainActor, URLSession.bytes + AsyncThrowingStream. Justify the choice over alternatives.]

```swift
// Representative code snippet
```

[Explanation.]

**5.2.2 [Feature name]**

[Description.]

```swift
// Snippet
```

[Explanation.]

---

## 6. Local Storage Strategy

### **Flutter**

**6.1.1 [Storage mechanism — feature]**

[Describe what is stored, the storage technology chosen (SharedPreferences, Hive, SQLite…), the key schema, and why this mechanism is appropriate for this data's size, structure, and access pattern.]

```dart
// Write snippet
```

```dart
// Read snippet
```

[Describe the lifecycle: when data is written, when it is read, when it is invalidated or cleared.]

**6.1.2 [Storage mechanism — feature]**

[Description.]

```dart
// Snippet
```

### **Swift**

**6.2.1 [Storage mechanism — feature]**

[Describe what is stored: UserDefaults, FileManager + JSON, SwiftData, Keychain. Justify the choice based on data sensitivity, size, and query needs.]

```swift
// Snippet
```

[Lifecycle description.]

**6.2.2 [Storage mechanism — feature]**

[Description.]

```swift
// Snippet
```

---

## 7. Eventual Connectivity Strategies

**7.1 [Scenario name]**

[Describe the offline scenario this strategy covers. Explain what happens when the user performs the action without connectivity: is the operation queued, does the UI update optimistically, what affordance is shown to the user?]

![Diagram or screenshot](<!-- image URL -->)

[Describe the sync mechanism: what triggers the replay (NWPathMonitor, connectivity listener), how conflicts are resolved, and what the user sees when sync completes.]

**7.2 [Scenario name]**

[Description.]

![Diagram or screenshot](<!-- image URL -->)

[Sync mechanism.]

**7.3 [Scenario name]**

[Description.]

![Diagram or screenshot](<!-- image URL -->)

**7.4 [Scenario name]**

[Description.]

![Diagram or screenshot](<!-- image URL -->)

**7.5 [Scenario name]**

[Description.]

![Diagram or screenshot](<!-- image URL -->)

---

## 8. Caching Strategy

### **Flutter**

**8.1.1 [Cache name — feature]**

[Describe what is cached, the cache technology (cached_network_image, in-memory map, Hive snapshot…), the eviction policy, the TTL if applicable, and the cache key scheme.]

```dart
// Snippet
```

[Describe the cache hit/miss flow and the impact on perceived performance and data usage.]

**8.1.2 [Cache name — feature]**

[Description.]

```dart
// Snippet
```

### **Swift**

**8.2.1 [Cache name — feature]**

[Describe what is cached: NSCache, custom LRU, Kingfisher disk cache. Justify countLimit and totalCostLimit values with reasoning tied to typical session behavior. Explain thread-safety guarantees.]

```swift
// Snippet
```

[Cache hit/miss flow and measured or estimated impact.]

**8.2.2 [Cache name — feature]**

[Description.]

```swift
// Snippet
```

---

## Ethics Video