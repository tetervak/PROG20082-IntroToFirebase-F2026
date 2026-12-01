# Part 3: Decoupling Firebase with a Domain Model & Interface (15 mins)

If your ViewModel holds a `FirebaseUser`, you cannot easily write unit tests without mocking the Firebase SDK. Instead, define a plain Kotlin domain model and a repository interface.

```kotlin
package ca.tetervak.firebaselessons.domain.model

data class AuthUser(
    val uid: String,
    val email: String?
)

```

```kotlin
package ca.tetervak.firebaselessons.domain.repository

import ca.tetervak.firebaselessons.domain.model.AuthUser
import kotlinx.coroutines.flow.Flow

interface AuthRepository {
    // Emits the current user, or null when signed out
    val currentUser: Flow<AuthUser?>

    suspend fun signIn(email: String, password: String): Result<AuthUser>
    suspend fun signUp(email: String, password: String): Result<AuthUser>
    fun signOut()
}

```

---