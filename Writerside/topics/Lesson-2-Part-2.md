# Part 2: Console & Version Catalog Setup (15 mins)

### 1. Firebase Console Setup

1. In your Firebase Console project from Lecture 1, go to **Build → Firestore Database → Create database**.
2. Choose a nearby region (e.g., `northamerica-northeast2 (Toronto)`).
3. Select **Start in test mode** for today's lab.

> **Important:** Test mode allows any client to read/write for 30 days. We use it today to focus on CRUD mechanics, and we will lock it down with **Firestore Security Rules** in Lecture 3.

### 2. Gradle Version Catalog (`gradle/libs.versions.toml`)

Because `firebase-bom` is already configured from Lecture 1, you only need to add one library entry—no version required.

```toml
[libraries]
# ... existing Firebase entries from Lecture 1
firebase-bom = { group = "com.google.firebase", name = "firebase-bom", version.ref = "firebaseBom" }
firebase-auth = { group = "com.google.firebase", name = "firebase-auth" }
# add Firestore library
firebase-firestore = { group = "com.google.firebase", name = "firebase-firestore" }

```

### 3. App-level `app/build.gradle.kts`

```kotlin
dependencies {
    implementation(platform(libs.firebase.bom))
    implementation(libs.firebase.auth)
    implementation(libs.firebase.firestore)
    implementation(libs.kotlinx.coroutines.play.services)
}

```

---