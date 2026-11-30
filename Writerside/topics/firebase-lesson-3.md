# Lecture 3: Real-Time Streams, Queries & Firestore Security Rules

**Duration:** 3 Hours (2 hours lecture/live coding + 1 hour hands-on lab)

**Learning Objectives:**

1. Upgrade one-shot Firestore reads to real-time reactive streams using `addSnapshotListener` and `callbackFlow`.
2. Chain authentication state and Firestore streams in a ViewModel using `flatMapLatest` and `stateIn`.
3. Write filtered, sorted Firestore queries and explain Firestore's built-in offline persistence.
4. Author and test **Firestore Security Rules** that enforce per-user ownership and basic schema validation.

---

## Part 1: One-Shot Reads vs. Real-Time Streams (15 mins)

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

## Part 2: Upgrading `NoteRepository` with `callbackFlow` (30 mins)

Just as we wrapped `AuthStateListener` in Lecture 1, we wrap Firestore's `addSnapshotListener` inside `callbackFlow` so the domain and UI layers only ever see a standard Kotlin `Flow<List<Note>>`.

### 1. Update the Repository Interface (`domain/repository/NoteRepository.kt`)

Replace `getNotes` with `observeNotes`:

```kotlin
package com.example.app.domain.repository

import com.example.app.domain.model.Note
import kotlinx.coroutines.flow.Flow

interface NoteRepository {
    fun observeNotes(userId: String): Flow<List<Note>>
    suspend fun addNote(note: Note): Result<String>
    suspend fun updateNote(note: Note): Result<Unit>
    suspend fun deleteNote(noteId: String): Result<Unit>
}

```

### 2. Implement `observeNotes` (`data/repository/FirestoreNoteRepository.kt`)

```kotlin
package com.example.app.data.repository

import com.example.app.data.model.NoteDto
import com.example.app.data.model.toDomainModel
import com.example.app.data.model.toDto
import com.example.app.domain.model.Note
import com.example.app.domain.repository.NoteRepository
import com.google.firebase.firestore.FirebaseFirestore
import com.google.firebase.firestore.Query
import com.google.firebase.firestore.toObjects
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow
import kotlinx.coroutines.tasks.await

class FirestoreNoteRepository(
    private val firestore: FirebaseFirestore
) : NoteRepository {

    private val notesCollection = firestore.collection("notes")

    override fun observeNotes(userId: String): Flow<List<Note>> = callbackFlow {
        val query = notesCollection
            .whereEqualTo("userId", userId)
            .orderBy("updatedAt", Query.Direction.DESCENDING)

        val registration = query.addSnapshotListener { snapshot, error ->
            if (error != null) {
                // Propagates Firestore errors (e.g., PERMISSION_DENIED) to the Flow collector
                close(error)
                return@addSnapshotListener
            }

            if (snapshot != null) {
                val notes = snapshot.toObjects<NoteDto>().map { it.toDomainModel() }
                trySend(notes)
            }
        }

        // Detaches the listener when the collector stops collecting (e.g., app backgrounded)
        awaitClose {
            registration.remove()
        }
    }

    override suspend fun addNote(note: Note): Result<String> = runCatching {
        notesCollection.add(note.toDto()).await().id
    }

    override suspend fun updateNote(note: Note): Result<Unit> = runCatching {
        notesCollection.document(note.id).set(note.toDto()).await()
    }

    override suspend fun deleteNote(noteId: String): Result<Unit> = runCatching {
        notesCollection.document(noteId).delete().await()
    }
}

```

> **Note:** Firebase also ships a built-in `.snapshots()` extension function on `Query` that does this under the hood. Writing `callbackFlow` explicitly first ensures students understand how listener registration, error propagation (`close(error)`), and cleanup (`awaitClose`) actually work.

---

## Part 3: Reactive `NoteViewModel` with `flatMapLatest` (25 mins)

Now that both `authRepository.currentUser` and `noteRepository.observeNotes(uid)` are `Flow`s, we can chain them declaratively using **`flatMapLatest`**:

* When `currentUser` emits `null` (signed out), emit an empty list and cancel any active Firestore listener.
* When `currentUser` emits a user, automatically subscribe to that user's notes stream.
* When `addNote()` or `deleteNote()` succeeds, **no manual reload is needed**—the snapshot listener emits the updated list automatically.

```kotlin
package com.example.app.ui.notes

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.example.app.domain.model.Note
import com.example.app.domain.repository.AuthRepository
import com.example.app.domain.repository.NoteRepository
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.catch
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.firstOrNull
import kotlinx.coroutines.flow.flatMapLatest
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.onStart
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch

data class NoteListUiState(
    val notes: List<Note> = emptyList(),
    val isLoading: Boolean = true,
    val errorMessage: String? = null
)

class NoteViewModel(
    private val noteRepository: NoteRepository,
    private val authRepository: AuthRepository
) : ViewModel() {

    private val mutationError = MutableStateFlow<String?>(null)

    @OptIn(ExperimentalCoroutinesApi::class)
    private val notesStream = authRepository.currentUser.flatMapLatest { user ->
        if (user == null) {
            flowOf(NoteListUiState(notes = emptyList(), isLoading = false))
        } else {
            noteRepository.observeNotes(user.uid)
                .map { notes -> NoteListUiState(notes = notes, isLoading = false) }
                .onStart { emit(NoteListUiState(isLoading = true)) }
                .catch { error ->
                    emit(NoteListUiState(isLoading = false, errorMessage = error.localizedMessage))
                }
        }
    }

    val uiState: StateFlow<NoteListUiState> = combine(
        notesStream,
        mutationError
    ) { streamState, error ->
        streamState.copy(errorMessage = error ?: streamState.errorMessage)
    }.stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = NoteListUiState(isLoading = true)
    )

    fun addNote(title: String, content: String) {
        viewModelScope.launch {
            val uid = authRepository.currentUser.firstOrNull()?.uid ?: return@launch
            mutationError.value = null
            val newNote = Note(userId = uid, title = title.trim(), content = content.trim())

            noteRepository.addNote(newNote).onFailure { error ->
                mutationError.value = error.localizedMessage
            }
        }
    }

    fun deleteNote(noteId: String) {
        viewModelScope.launch {
            mutationError.value = null
            noteRepository.deleteNote(noteId).onFailure { error ->
                mutationError.value = error.localizedMessage
            }
        }
    }
}

```

### UI Cleanup (`NotesScreen.kt`)

Because updates are now real-time, you can remove the manual `Refresh` `IconButton` from `TopAppBar` in `NotesScreen.kt`.

> **Why `SharingStarted.WhileSubscribed(5_000)` Matters Here:** When the user backgrounds the app for more than 5 seconds, `stateIn` stops collecting `notesStream`, which triggers `awaitClose { registration.remove() }` in `FirestoreNoteRepository`. This prevents background battery drain and unnecessary Firestore listener connections, while the 5-second grace period survives screen rotations without re-subscribing.

---

## Part 4: Querying & Offline Persistence (15 mins)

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

## Part 5: Firestore Security Rules (35 mins)

**Core Principle:** Never trust client-side code. Anyone with your `google-services.json` and a REST client can send arbitrary HTTP requests directly to your Firestore database. **Security Rules** run on Google's servers and evaluate every single read and write request before it touches your data.

### Anatomy of a Security Rule

In the Firebase Console, go to **Firestore Database → Rules**:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // Deny everything by default
    match /{document=**} {
      allow read, write: if false;
    }

    // Rules for the "notes" collection
    match /notes/{noteId} {
      // Helper: is the user signed in?
      function isSignedIn() {
        return request.auth != null;
      }

      // Helper: does the existing document belong to this user?
      function isOwner() {
        return isSignedIn() && request.auth.uid == resource.data.userId;
      }

      // Helper: basic schema validation for incoming data
      function isValidNote() {
        let data = request.resource.data;
        return data.title is string
            && data.title.size() > 0
            && data.title.size() <= 100
            && data.content is string
            && data.content.size() <= 5000;
      }

      // Read & Delete: only the owner of the existing document
      allow read, delete: if isOwner();

      // Create: user must be signed in, set userId to their own UID, and pass validation
      allow create: if isSignedIn()
                    && request.resource.data.userId == request.auth.uid
                    && isValidNote();

      // Update: must own existing doc, cannot change ownership, and must pass validation
      allow update: if isOwner()
                    && request.resource.data.userId == resource.data.userId
                    && isValidNote();
    }
  }
}

```

### Key Variables to Explain

* `request.auth`: The authenticated user's token (`request.auth.uid`), or `null` if signed out.
* `resource.data`: The document **currently stored** in Firestore (available on `read`, `update`, `delete`).
* `request.resource.data`: The **incoming** document payload being written (available on `create`, `update`).

### The #1 Student Gotcha: "Rules Are Not Filters"

Firestore Security Rules do **not** filter query results—they evaluate whether the query itself is provably safe.

* **Fails with `PERMISSION_DENIED`:** `notesCollection.get()` — even if every document currently in the collection belongs to the signed-in user, the query asks for *all* notes, which violates `allow read: if isOwner()`.
* **Succeeds:** `notesCollection.whereEqualTo("userId", uid).get()` — the query explicitly proves it will only ever request documents where `userId == request.auth.uid`.

---

## Part 6: Hour 3 Hands-On Lab Checklist (60 mins)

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