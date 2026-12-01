# Part 2: Firebase Console & Gradle Setup (25 mins)

## 1. Firebase Console Setup

1. Open the [Firebase Console](https://console.firebase.google.com/) and create a new project (stay on the free **Spark** plan; Google Analytics is optional).
2. Click **Add app → Android** and enter your app's `applicationId` (found in `app/build.gradle.kts`, e.g., `ca.college.myapp`).
3. Download `google-services.json` and place it directly inside your project's `app/` directory.
4. In the console sidebar, go to **Build → Authentication → Get started**, and enable the **Email/Password** sign-in provider.

> **Security Note:** Add `app/google-services.json` to `.gitignore` in real team repositories if you want to avoid sharing project configs publicly, though Android API keys in this file are restricted by package name and SHA-1 fingerprint rather than acting as secret server keys.

## 2. Gradle Configuration (Kotlin DSL)

### 2.1 `gradle/libs.versions.toml`

Add these entries to the corresponding sections of your existing version catalog:

```toml
[versions]
# ... existing versions
googleServices = "4.4.2"
firebaseBom = "33.6.0"
coroutinesPlayServices = "1.9.0"
koin = "4.2.2"


[libraries]
# ... existing libraries
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
# No version.ref needed—managed by firebase-bom
firebase-auth = { group = "com.google.firebase", name = "firebase-auth" }
kotlinx-coroutines-play-services = { group = "org.jetbrains.kotlinx", name = "kotlinx-coroutines-play-services", version.ref = "coroutinesPlayServices" }
# Koin libs
koin-bom = { module = "io.insert-koin:koin-bom", version.ref = "koin" }
koin-android = { module = "io.insert-koin:koin-android" } # Android app module only
koin-compose = { module = "io.insert-koin:koin-compose" }
koin-compose-viewmodel = { module = "io.insert-koin:koin-compose-viewmodel" }
koin-compose-viewmodel-navigation = { module = "io.insert-koin:koin-compose-viewmodel-navigation" }


[plugins]
# ... existing plugins
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
# serialization for the navigation
kotlin-serialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }

```

---

### 2.2 Project-level `build.gradle.kts`

Register the plugin using `alias(...)` with `apply false`:

```kotlin
plugins {
    alias(libs.plugins.android.application) apply false
    alias(libs.plugins.kotlin.android) apply false
    alias(libs.plugins.kotlin.compose) apply false
    alias(libs.plugins.google.services) apply false
    alias(libs.plugins.kotlin.serialization)
}

```

---

### 2.3 App-level `app/build.gradle.kts`

Apply the plugin and add the dependencies using the generated `libs` accessors:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
    alias(libs.plugins.google.services)
}

dependencies {
    // ... existing Compose and Koin dependencies

    // Firebase BoM manages versions for all Firebase libraries
    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)

    // Bridges Google Play Services Task<T> APIs to Kotlin Coroutines (.await())
    implementation(libs.kotlinx.coroutines.play.services)

    // Koin libs
    implementation(platform(libs.koin.bom))
    implementation(libs.koin.android)
    implementation(libs.koin.compose)
    implementation(libs.koin.compose.viewmodel)
    implementation(libs.koin.compose.viewmodel.navigation)

}

```

> **Teaching Tip:** Point out to students that hyphens (`-`) in `libs.versions.toml` keys automatically become dots (`.`) in Kotlin DSL (e.g., `firebase-auth` → `libs.firebase.auth`), and that `firebase-auth` intentionally omits `version.ref` because `platform(libs.firebase.bom)` supplies its version.

---