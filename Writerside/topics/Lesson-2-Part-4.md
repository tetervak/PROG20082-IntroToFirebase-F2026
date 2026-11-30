# Part 4: Implementing NoteRepository with One-Shot CRUD (35 mins)

### Repository Interface

```kotlin
package com.example.app.domain.repository

import com.example.app.domain.model.Note

interface NoteRepository {
    suspend fun getNotes(userId: String): Result<List<Note>>
    suspend fun addNote(note: Note): Result<String>
    suspend fun updateNote(note: Note): Result<Unit>
    suspend fun deleteNote(noteId: String): Result<Unit>
}

```

### Firestore Implementation

Using `kotlinx-coroutines-play-services`, every Firestore `Task<T>` converts cleanly into a suspending call with `.await()`.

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
import kotlinx.coroutines.tasks.await

class FirestoreNoteRepository(
    private val firestore: FirebaseFirestore
) : NoteRepository {

    private val notesCollection = firestore.collection("notes")

    override suspend fun getNotes(userId: String): Result<List<Note>> {
        return try {
            val snapshot = notesCollection
                .whereEqualTo("userId", userId)
                .orderBy("updatedAt", Query.Direction.DESCENDING)
                .get()
                .await()

            val notes = snapshot.toObjects<NoteDto>().map { it.toDomainModel() }
            Result.success(notes)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override suspend fun addNote(note: Note): Result<String> {
        return try {
            // .add() auto-generates a unique document ID
            val docRef = notesCollection.add(note.toDto()).await()
            Result.success(docRef.id)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override suspend fun updateNote(note: Note): Result<Unit> {
        return try {
            // .set() overwrites the document at the given ID
            notesCollection.document(note.id).set(note.toDto()).await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override suspend fun deleteNote(noteId: String): Result<Unit> {
        return try {
            notesCollection.document(noteId).delete().await()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}

```

> **Live-Demo Gotcha (Composite Index):** Combining `.whereEqualTo("userId", userId)` with `.orderBy("updatedAt", DESCENDING)` requires a **composite index** in Firestore. When you run this the first time, Firestore will throw a `FirebaseFirestoreException` in Logcat containing a direct URL—clicking that link opens the Firebase Console with the index pre-configured. Demonstrate this live so students know how to recognize and fix it!

---