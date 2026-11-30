# Part 1: Firebase Local Emulator Suite with Koin (40 mins)

Developing directly against a live cloud project slows down testing, consumes free-tier read/write quotas, and risks corrupting real data. The **Firebase Local Emulator Suite** runs local versions of Auth and Firestore on your workstation—including your actual `firestore.rules`—with a web UI for inspecting and wiping data on demand.

### 1. CLI Setup (Run on Instructor / Student Machine)

Requires Node.js and Java (JDK 17+):

```bash
# Install the Firebase CLI globally (one-time)
npm install -g firebase-tools

# Inside a separate folder or your repo root, initialize emulators
firebase init emulators
# Select: Authentication Emulator (port 9099) & Firestore Emulator (port 8080)
# Enable Emulator UI (port 4000)

# Start the local suite
firebase emulators:start

```

Open `http://localhost:4000` in your browser to view the **Emulator UI**.

### 2. Android Emulator Networking & Cleartext Traffic

Inside an Android Emulator (AVD), `localhost` refers to the Android device itself—not your computer. Use **`10.0.2.2`** to reach your host machine's `localhost`.

Because the local emulators serve over plain HTTP, allow cleartext traffic **only in debug builds** by creating `app/src/debug/AndroidManifest.xml`:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application android:usesCleartextTraffic="true" />
</manifest>

```

> **Security Note:** Placing this in `src/debug/` ensures release builds never allow insecure HTTP traffic.

### 3. Wiring the Emulators in Koin (`di/FirebaseModule.kt`)

Call `useEmulator(...)` immediately when creating the Koin singletons—**before** any Auth or Firestore operation runs.

```kotlin
package com.example.app.di

import com.example.app.BuildConfig
import com.example.app.data.repository.FirebaseAuthRepository
import com.example.app.data.repository.FirestoreNoteRepository
import com.example.app.domain.repository.AuthRepository
import com.example.app.domain.repository.NoteRepository
import com.google.firebase.Firebase
import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.auth
import com.google.firebase.firestore.FirebaseFirestore
import com.google.firebase.firestore.firestore
import org.koin.dsl.module

private const val EMULATOR_HOST = "10.0.2.2"
private const val AUTH_EMULATOR_PORT = 9099
private const val FIRESTORE_EMULATOR_PORT = 8080

val firebaseModule = module {
    single<FirebaseAuth> {
        Firebase.auth.apply {
            if (BuildConfig.DEBUG) {
                useEmulator(EMULATOR_HOST, AUTH_EMULATOR_PORT)
            }
        }
    }

    single<FirebaseFirestore> {
        Firebase.firestore.apply {
            if (BuildConfig.DEBUG) {
                useEmulator(EMULATOR_HOST, FIRESTORE_EMULATOR_PORT)
            }
        }
    }

    single<AuthRepository> { FirebaseAuthRepository(auth = get()) }
    single<NoteRepository> { FirestoreNoteRepository(firestore = get()) }
}

```

> **Gradle Tip:** Ensure `buildFeatures { buildConfig = true }` is enabled in `app/build.gradle.kts` so `BuildConfig.DEBUG` is generated.

---
