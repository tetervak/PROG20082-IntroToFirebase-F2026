# Part 4: Querying & Offline Persistence (15 mins)

### Common Query Operators

* **Equality & comparison:** `.whereEqualTo("userId", uid)`, `.whereGreaterThan("updatedAt", timestamp)`
* **Array membership:** `.whereArrayContains("tags", "school")`
* **Sorting & pagination:** `.orderBy("updatedAt", Query.Direction.DESCENDING).limit(20)`

### Built-In Offline Persistence

On Android, Cloud Firestore enables **local disk caching by default**:

* **Offline reads:** Queries return cached documents immediately while offline.
* **Offline writes (Latency Compensation):** When the user adds or deletes a note offline, Firestore immediately fires the local `addSnapshotListener` so the UI updates with zero perceived latency, then syncs the write to the cloud once connectivity returns.
* **Firestore Cache vs. Room:** Firestore's cache is great for straightforward cloud-synced apps, whereas **Room** is still preferred when you need complex relational SQL queries, full-text search, or strict control over local migrations.

---
