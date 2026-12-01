# Part 6: Koin Dependency Injection Module (15 mins)

Keep Firebase wiring isolated in its own Koin module. This makes it trivial to swap `FirebaseAuthRepository` for a `FakeAuthRepository` during testing or previewing.

```kotlin
package ca.tetervak.firebaselessons.di

import ca.tetervak.firebaselessons.data.repository.FirebaseAuthRepository
import ca.tetervak.firebaselessons.domain.repository.AuthRepository
import ca.tetervak.firebaselessons.ui.auth.AuthViewModel
import com.google.firebase.Firebase
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.auth
import org.koin.core.module.dsl.viewModel
import org.koin.dsl.module

val firebaseModule = module {
    // Provide the FirebaseAuth singleton
    single<FirebaseAuth> { Firebase.auth }

    // Bind the interface to the Firebase implementation
    single<AuthRepository> { FirebaseAuthRepository(auth = get()) }
}

val appModule = module {
    viewModel { AuthViewModel(authRepository = get()) }
}

```

Register both modules in your `Application` class:

```kotlin
class FirebaseLessonsApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidContext(this@MyApplication)
            modules(firebaseModule, appModule)
        }
    }
}

```

---