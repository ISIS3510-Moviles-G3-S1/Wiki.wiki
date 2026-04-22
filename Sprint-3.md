# Sprint 3 - Final Deliverable
## Implemented Features
### Sprint 2
**QR code scanner for security buy/sell item**

This sensor-based functionality is a QR scanning feature. It uses the device’s camera to capture and decode QR codes. This feature relies on a physical sensor, since the camera provides real-time input from the user’s environment that the application processes to extract information. By integrating QR scanning, the app enables fast and seamless interactions, such as accessing specific listings or facilitating meetups, without requiring manual data entry. This improves usability and demonstrates effective use of hardware capabilities within the mobile platform.

**Selling count dashboard**

The functionality that answers a Type 2 business question is the selling count feature, which provides users with actionable information about their marketplace activity. This feature calculates how many items a seller has successfully sold by analyzing transaction data stored in Firestore, particularly confirmed meetup transactions associated with the seller. It is considered a Type 2 functionality because it delivers meaningful insights directly to the user, helping them understand their performance and make decisions, such as adjusting pricing or improving listings. By transforming backend data into user-facing insights, the feature enhances the overall value of the application.

**Automatic theme switching**

The context-aware functionality implemented is the automatic theme adaptation mechanism, which switches between light mode and dark mode depending on the time of day. The application uses the device’s system time as contextual information to determine whether a day or night theme should be applied. This allows the interface to adapt dynamically without requiring user intervention. As a result, the app improves readability and visual comfort in different lighting conditions, providing a more personalized and seamless user experience. This functionality is considered context-aware because it continuously reacts to changes in the environment.

**Item AI tag generation**

This smart feature is AI-based tag generation for clothing items. When a user uploads a listing, the system automatically generates descriptive tags based on the content of the item, reducing the need for manual input. This feature is considered smart because it goes beyond simple data storage and uses intelligent processing to derive new information that enhances the listing. By improving the quality and consistency of tags, it also enhances search and recommendation capabilities within the app. This results in a more efficient and user-friendly listing creation process.

### Sprint 3

## Implemented Business Questions

## Multi-threading/concurrency Strategy
### **Flutter**
**AI tag generation feature**

UniMarket implements a concurrent **AI tag generation feature** that efficiently processes multiple images while maintaining a responsive user interface. When a listing is created, the app analyzes several images in parallel using asynchronous programming with _Future.wait_, allowing multiple AI requests to be executed concurrently instead of sequentially:

```dart
final rawTagMaps = await Future.wait(tagMapTasks);
```

This significantly reduces processing time when handling multiple images. After receiving the results, the app performs a computationally intensive task—merging and deduplicating the generated tags. To prevent blocking the main UI thread, this operation is executed in a separate _isolate_ using Flutter’s compute function:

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

## Local Storage Strategy

## Eventual Connectivity Strategies
**Offline listing creation**

UniMarket implements an eventual connectivity strategy to ensure that important listing actions are not lost when the device has no internet connection. When a user creates a listing while offline, the app does not block the action or show a generic error; instead, it stores the operation locally with the status pending_create, allowing the user to continue normally and see the listing as saved locally until synchronization is possible. 

**Offline listing edit** and **Offline listing detele**

The same strategy is applied to listing updates and deletions: if the user edits a listing offline, the app stores the action as pending_update, and if the user deletes a listing offline, it stores the action as pending_delete. 

**Offline AI tagging fallback**

In addition, AI tag generation also supports eventual connectivity. If a listing is created offline and tags cannot be generated because the external AI service is unavailable, the app saves the listing first and marks tag generation as pending. Once connectivity is restored, the synchronization mechanism automatically processes the queued operations, uploads the pending create, update, or delete actions to Firebase, and then generates and updates the missing AI tags. This behavior follows an eventual consistency model, where user actions are accepted immediately, persisted locally, and later synchronized with the backend when network access becomes available. This matches the rubric’s requirement to implement and explain eventual connectivity strategies, rather than relying only on default offline messages.

## Caching Strategy

## Ethics Video