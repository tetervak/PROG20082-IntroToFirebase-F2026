# Part 1: One-Shot Reads vs. Real-Time Streams (15 mins)

In Lecture 2, `NoteViewModel` called `getNotes()` on startup and manually re-called `loadNotes()` after every `addNote()` or `deleteNote()`. That approach has two drawbacks:

* **Stale data:** If the user edits a note on another device (or in the Firebase Console), the app never sees the change until a manual refresh.
* **Boilerplate state management:** Every mutation must remember to trigger a reload.

Cloud Firestore supports **real-time snapshot listeners** (`addSnapshotListener`). Whenever a matching document is added, modified, or deleted on the server (or locally), Firestore pushes a fresh `QuerySnapshot` to the client automatically.

| Aspect | One-Shot Read (`.get().await()`) | Real-Time Stream (`addSnapshotListener`) |
| --- | --- | --- |
| **Return Type** | `suspend fun ... : Result<List<Note>>` | `fun ... : Flow<List<Note>>` |
| **UI Updates** | Manual refresh required after changes | Automatic; UI recomposes on every remote or local change |
| **Lifecycle Risk** | None (finishes immediately) | Must detach listener (`registration.remove()`) to avoid memory leaks and extra read billing |

---

