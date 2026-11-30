# Part 2: Production Observability with Crashlytics (35 mins)

Logcat only works while a device is plugged into Android Studio. **Firebase Crashlytics** automatically collects crash stack traces, device metadata, and custom breadcrumbs from users in the wild.

### 1. Version Catalog (`gradle/libs.versions.toml`)

Add the Crashlytics Gradle plugin (`3.0.8`) and update the Firebase BoM (`35.2.0`). Notice that Firebase's `-ktx` modules are no longer supported—the main artifacts now include all Kotlin extensions directly.

```toml
[versions]
# ... existing versions
firebaseBom = "35.2.0"
firebaseCrashlyticsPlugin = "3.0.8"

[libraries]
# ... existing Firebase entries
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-auth = { group = "com.google.firebase", name = "firebase-auth" }
firebase-firestore = { group = "com.google.firebase", name = "firebase-firestore" }
firebase-crashlytics = { group = "com.google.firebase", name = "firebase-crashlytics" }
firebase-analytics = { group = "com.google.firebase", name = "firebase-analytics" }
firebase-config = { group = "com.google.firebase", name = "firebase-config" }

[plugins]
# ... existing plugins
firebase-crashlytics = { id = "com.google.firebase.crashlytics", version.ref = "firebaseCrashlyticsPlugin" }

```

### 2. Apply the Plugin & Dependencies

In project-level `build.gradle.kts`:

```kotlin
plugins {
    alias(libs.plugins.firebase.crashlytics) apply false
}

```

In app-level `app/build.gradle.kts`:

```kotlin
plugins {
    alias(libs.plugins.google.services)
    alias(libs.plugins.firebase.crashlytics)
}

dependencies {
    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)
    implementation(libs.firebase.firestore)
    implementation(libs.firebase.crashlytics)
    implementation(libs.firebase.analytics)
    implementation(libs.firebase.config)
}

```

### 3. Decoupling Crashlytics Behind an Interface

Just like Auth and Firestore, hide `FirebaseCrashlytics` behind a domain interface so unit tests never touch Firebase:

```kotlin
package com.example.app.domain.logging

interface ErrorLogger {
    fun logMessage(message: String)
    fun recordNonFatal(throwable: Throwable)
    fun setUserId(uid: String)
}

```

```kotlin
package com.example.app.data.logging

import com.example.app.domain.logging.ErrorLogger
import com.google.firebase.crashlytics.FirebaseCrashlytics

class CrashlyticsErrorLogger(
    private val crashlytics: FirebaseCrashlytics
) : ErrorLogger {

    override fun logMessage(message: String) {
        crashlytics.log(message)
    }

    override fun recordNonFatal(throwable: Throwable) {
        crashlytics.recordException(throwable)
    }

    override fun setUserId(uid: String) {
        crashlytics.setUserId(uid)
    }
}

```

Register in `firebaseModule`:

```kotlin
single<FirebaseCrashlytics> { Firebase.crashlytics }
single<ErrorLogger> { CrashlyticsErrorLogger(crashlytics = get()) }

```

### 4. Fatal vs. Non-Fatal Reporting

* **Fatal crashes:** Uncaught exceptions are captured automatically and uploaded on the next app launch.
* **Non-fatal exceptions:** Caught errors (e.g., a failed Firestore write in `NoteViewModel`) can be sent via `errorLogger.recordNonFatal(error)` so you know when users hit silent failures.
* **Breadcrumbs:** Call `errorLogger.logMessage("User tapped delete note")` to attach a timeline of events leading up to a crash.

---
