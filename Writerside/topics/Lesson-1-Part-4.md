# Part 4: Implementing AuthRepository with callbackFlow (35 mins)

Firebase Auth notifies the app of login/logout events using a traditional callback interface: `FirebaseAuth.AuthStateListener`. To integrate this cleanly with Compose and Coroutines, we bridge the callback into a cold `Flow` using `callbackFlow`.

## How `callbackFlow` Works

1. **Register:** When a collector starts collecting the flow, `callbackFlow` registers the listener with Firebase.
2. **Emit:** Whenever Firebase invokes the callback, we push the mapped `AuthUser?` into the flow using `trySend(...)`.
3. **Clean up:** `awaitClose { ... }` suspends until the collector cancels (e.g., ViewModel is cleared) and removes the listener—preventing memory leaks.

```kotlin
package ca.tetervak.firebaselessons.data.repository
 
import ca.tetervak.firebaselessons.domain.model.AuthUser
import ca.tetervak.firebaselessons.domain.repository.AuthRepository
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.FirebaseUser
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow
import kotlinx.coroutines.tasks.await

class FirebaseAuthRepository(
    private val auth: FirebaseAuth
) : AuthRepository {

    override val currentUser: Flow<AuthUser?> = callbackFlow {
        val listener = FirebaseAuth.AuthStateListener { firebaseAuth ->
            trySend(firebaseAuth.currentUser?.toDomainModel())
        }

        // Fires immediately with the current auth state upon registration
        auth.addAuthStateListener(listener)

        // Automatically removes the listener when the Flow is cancelled
        awaitClose {
            auth.removeAuthStateListener(listener)
        }
    }

    override suspend fun signIn(email: String, password: String): Result<AuthUser> {
        return try {
            val result = auth.signInWithEmailAndPassword(email, password).await()
            val user = result.user?.toDomainModel()
                ?: return Result.failure(IllegalStateException("User was null after sign-in"))
            Result.success(user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override suspend fun signUp(email: String, password: String): Result<AuthUser> {
        return try {
            val result = auth.createUserWithEmailAndPassword(email, password).await()
            val user = result.user?.toDomainModel()
                ?: return Result.failure(IllegalStateException("User was null after sign-up"))
            Result.success(user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }

    override fun signOut() {
        auth.signOut()
    }

    private fun FirebaseUser.toDomainModel() = AuthUser(
        uid = uid,
        email = email
    )
}

```

> **Note on `.await()`:** Firebase's `signInWithEmailAndPassword` returns a `Task<AuthResult>`, not a suspending function. Importing `kotlinx.coroutines.tasks.await` lets us suspend cleanly on a background thread without nested `.addOnSuccessListener` / `.addOnFailureListener` callbacks.

---
