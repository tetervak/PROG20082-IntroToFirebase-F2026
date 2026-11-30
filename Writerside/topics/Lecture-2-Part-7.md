# Part 7: Hour 3 Hands-On Lab Checklist (60 mins)

Have students extend their Lecture 1 app with the following:

1. Enable Cloud Firestore in the Firebase Console (Test Mode) and add `firebase-firestore` via `libs.versions.toml`.
2. Implement `Note`, `NoteDto` (with `@DocumentId` and `@ServerTimestamp`), `NoteRepository`, and `FirestoreNoteRepository`.
3. Register `FirebaseFirestore`, `NoteRepository`, and `NoteViewModel` in Koin.
4. Replace the placeholder `HomeScreen` from Lecture 1 with a `NotesScreen` in Jetpack Compose featuring:
* A `LazyColumn` displaying the user's notes (title + content preview).
* A `FloatingActionButton` that opens an `AlertDialog` to create a new note.
* A delete icon button on each note card.
* A pull-to-refresh or manual refresh icon in the `TopAppBar`.


5. **Verification:**
* Trigger the composite index error in Logcat, click the link to create the index, and verify notes load sorted by `updatedAt`.
* Create two different user accounts and confirm each user only sees their own notes.
* Inspect the raw documents in the Firebase Console to see the auto-generated IDs and server timestamps.