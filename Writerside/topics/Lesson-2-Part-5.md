# Part 5: Updating Koin DI & ViewModel (20 mins)


### ViewModel (`ui/notes/NoteViewModel.kt`)

With one-shot CRUD, the ViewModel explicitly reloads the list after each mutation (we will replace this manual refresh with real-time `Flow` listeners in Lecture 3).

```kotlin
package ca.tetervak.firebaselessons.ui.notes

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.firstOrNull
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

import ca.tetervak.firebaselessons.domain.model.Note
import ca.tetervak.firebaselessons.domain.repository.AuthRepository
import ca.tetervak.firebaselessons.domain.repository.NoteRepository

data class NoteListUiState(
    val notes: List<Note> = emptyList(),
    val isLoading: Boolean = false,
    val errorMessage: String? = null
)

class NoteViewModel(
    private val noteRepository: NoteRepository,
    private val authRepository: AuthRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(NoteListUiState())
    val uiState: StateFlow<NoteListUiState> = _uiState.asStateFlow()

    init {
        loadNotes()
    }

    fun loadNotes() {
        viewModelScope.launch {
            val uid = authRepository.currentUser.firstOrNull()?.uid ?: return@launch
            _uiState.update { it.copy(isLoading = true, errorMessage = null) }

            noteRepository.getNotes(uid)
                .onSuccess { notes ->
                    _uiState.update { it.copy(notes = notes, isLoading = false) }
                }
                .onFailure { error ->
                    _uiState.update { it.copy(isLoading = false, errorMessage = error.localizedMessage) }
                }
        }
    }

    fun addNote(title: String, content: String) {
        viewModelScope.launch {
            val uid = authRepository.currentUser.firstOrNull()?.uid ?: return@launch
            val newNote = Note(userId = uid, title = title.trim(), content = content.trim())

            noteRepository.addNote(newNote)
                .onSuccess { loadNotes() }
                .onFailure { error ->
                    _uiState.update { it.copy(errorMessage = error.localizedMessage) }
                }
        }
    }

    fun deleteNote(noteId: String) {
        viewModelScope.launch {
            noteRepository.deleteNote(noteId)
                .onSuccess { loadNotes() }
                .onFailure { error ->
                    _uiState.update { it.copy(errorMessage = error.localizedMessage) }
                }
        }
    }
}
```


### Koin Module (`di/FirebaseModule.kt`)

Extend the `firebaseModule` from Lecture 1 to provide `FirebaseFirestore` and `NoteRepository`:

```kotlin
package com.example.app.di

import com.example.app.data.repository.FirebaseAuthRepository
import com.example.app.data.repository.FirestoreNoteRepository
import com.example.app.domain.repository.AuthRepository
import com.example.app.domain.repository.NoteRepository
import com.example.app.ui.auth.AuthViewModel
import com.example.app.ui.notes.NoteViewModel
import com.google.firebase.Firebase
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.auth
import com.google.firebase.firestore.FirebaseFirestore
import com.google.firebase.firestore.firestore
import org.koin.core.module.dsl.viewModel
import org.koin.dsl.module

val firebaseModule = module {
    single<FirebaseAuth> { Firebase.auth }
    single<FirebaseFirestore> { Firebase.firestore }

    single<AuthRepository> { FirebaseAuthRepository(auth = get()) }
    single<NoteRepository> { FirestoreNoteRepository(firestore = get()) }
}

val appModule = module {
    viewModel { AuthViewModel(authRepository = get()) }
    viewModel { NoteViewModel(noteRepository = get(), authRepository = get()) }
}

```
---
