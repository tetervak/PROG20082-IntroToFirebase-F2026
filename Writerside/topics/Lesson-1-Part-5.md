# Part 5: Koin Dependency Injection Module (15 mins)

Keep Firebase wiring isolated in its own Koin module. This makes it trivial to swap `FirebaseAuthRepository` for a `FakeAuthRepository` during testing or previewing.

```kotlin
package com.example.app.di

import com.example.app.data.repository.FirebaseAuthRepository
import com.example.app.domain.repository.AuthRepository
import com.example.app.ui.auth.AuthViewModel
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
class MyApplication : Application() {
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