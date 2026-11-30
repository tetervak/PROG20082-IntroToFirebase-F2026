# Part 6: Hour 3 Hands-On Lab Checklist (60 mins)

1. **Real-Time Upgrade:**
* Replace `getNotes()` with `observeNotes(userId)` using `callbackFlow` in `FirestoreNoteRepository`.
* Update `NoteViewModel` to use `flatMapLatest` + `stateIn` and remove the manual refresh button from `NotesScreen`.

2. **Live Sync Demo:**
* Open the Firebase Console side-by-side with the Android Emulator.
* Edit a note's `title` directly in the Firebase Console and watch the Compose `LazyColumn` update instantaneously without touching the app.
* Turn on **Airplane Mode** on the emulator, add a new note (observe instant local update), then turn Airplane Mode off and verify it syncs to the Console.

3. **Lock Down Security Rules:**
* Replace the Test Mode rules in the Firebase Console with the production rules above and click **Publish**.
* Use the **Rules Playground** in the Console to simulate:
* An unauthenticated `get` → **Denied**.
* User A reading User B's note → **Denied**.
* User A creating a note with `userId == "userA"` and a valid title → **Allowed**.
* User A creating a note with an empty title → **Denied**.

4. **Verify "Rules Are Not Filters":**
* Temporarily comment out `.whereEqualTo("userId", userId)` in `FirestoreNoteRepository`, run the app, and observe the `PERMISSION_DENIED` error surfaced in `NotesScreen`'s `ErrorBanner`. Restore the filter afterward.