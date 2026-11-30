# Part 2: Upgrading NoteRepository with callbackFlow (30 mins)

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
