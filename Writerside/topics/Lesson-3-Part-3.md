# Part 3: Reactive NoteViewModel with flatMapLatest (25 mins)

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
