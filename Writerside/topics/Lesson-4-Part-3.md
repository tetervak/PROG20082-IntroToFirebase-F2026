# Part 3: Feature Flags with Firebase Remote Config (35 mins)

**Firebase Remote Config** lets you change app behavior and UI appearance dynamically from the Firebase Console without publishing a new Play Store release. Google Analytics is recommended alongside Remote Config if you later want conditional targeting by user audience.

### 1. Define Feature Flags & Repository Interface

```kotlin
package com.example.app.domain.model

data class FeatureFlags(
    val showAnnouncementBanner: Boolean = false,
    val announcementText: String = "",
    val enableCompactMode: Boolean = false
)

```

```kotlin
package com.example.app.domain.repository

import com.example.app.domain.model.FeatureFlags
import kotlinx.coroutines.flow.StateFlow

interface FeatureFlagRepository {
    val flags: StateFlow<FeatureFlags>
    suspend fun refresh()
}

```

### 2. Implement `RemoteConfigFeatureFlagRepository`

Always supply **in-app defaults** so the app behaves predictably before the first network fetch succeeds. Use a short `minimumFetchIntervalInSeconds` in debug builds (e.g., `0` or `60` seconds) and a longer interval (e.g., `3600` seconds) in release builds to avoid throttling.

```kotlin
package com.example.app.data.repository

import com.example.app.BuildConfig
import com.example.app.domain.model.FeatureFlags
import com.example.app.domain.repository.FeatureFlagRepository
import com.google.firebase.remoteconfig.FirebaseRemoteConfig
import com.google.firebase.remoteconfig.remoteConfigSettings
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.tasks.await

class RemoteConfigFeatureFlagRepository(
    private val remoteConfig: FirebaseRemoteConfig
) : FeatureFlagRepository {

    companion object {
        private const val KEY_SHOW_BANNER = "show_announcement_banner"
        private const val KEY_BANNER_TEXT = "announcement_text"
        private const val KEY_COMPACT_MODE = "enable_compact_mode"
    }

    private val _flags = MutableStateFlow(FeatureFlags())
    override val flags: StateFlow<FeatureFlags> = _flags.asStateFlow()

    init {
        val configSettings = remoteConfigSettings {
            minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0L else 3600L
        }
        remoteConfig.setConfigSettingsAsync(configSettings)
        remoteConfig.setDefaultsAsync(
            mapOf(
                KEY_SHOW_BANNER to false,
                KEY_BANNER_TEXT to "",
                KEY_COMPACT_MODE to false
            )
        )
        updateFlagsFromConfig()
    }

    override suspend fun refresh() {
        runCatching {
            remoteConfig.fetchAndActivate().await()
            updateFlagsFromConfig()
        }
    }

    private fun updateFlagsFromConfig() {
        _flags.value = FeatureFlags(
            showAnnouncementBanner = remoteConfig.getBoolean(KEY_SHOW_BANNER),
            announcementText = remoteConfig.getString(KEY_BANNER_TEXT),
            enableCompactMode = remoteConfig.getBoolean(KEY_COMPACT_MODE)
        )
    }
}

```

Register in `firebaseModule`:

```kotlin
single<FirebaseRemoteConfig> { Firebase.remoteConfig }
single<FeatureFlagRepository> { RemoteConfigFeatureFlagRepository(remoteConfig = get()) }

```

### 3. Using Feature Flags in Compose

Inject `FeatureFlagRepository` into `NoteViewModel`, call `refresh()` in `init`, and expose `flags: StateFlow<FeatureFlags>` to `NotesScreen`:

```kotlin
// Inside NotesScreen.kt
val flags by viewModel.featureFlags.collectAsStateWithLifecycle()

if (flags.showAnnouncementBanner && flags.announcementText.isNotBlank()) {
    Surface(
        color = MaterialTheme.colorScheme.secondaryContainer,
        modifier = Modifier.fillMaxWidth()
    ) {
        Text(
            text = flags.announcementText,
            style = MaterialTheme.typography.bodyMedium,
            modifier = Modifier.padding(horizontal = 16.dp, vertical = 10.dp)
        )
    }
}

```

---
