# Part 4: End-to-End Architecture Wrap-Up (10 mins)

Across all four lectures, the app's dependency graph stayed strictly one-directional:

| Layer | Responsibilities | Imports Firebase? |
| --- | --- | --- |
| **UI (`ui/`)** | Jetpack Compose screens (`AuthScreen`, `NotesScreen`) observing `StateFlow` | **No** |
| **Presentation (`ui/`)** | `AuthViewModel`, `NoteViewModel` transforming flows & handling user actions | **No** |
| **Domain (`domain/`)** | Pure Kotlin models (`AuthUser`, `Note`, `FeatureFlags`) & repository interfaces | **No** |
| **Data (`data/`)** | `FirebaseAuthRepository`, `FirestoreNoteRepository`, `CrashlyticsErrorLogger`, `RemoteConfigFeatureFlagRepository` | **Yes** |
| **DI (`di/`)** | `firebaseModule` & `appModule` wiring everything with Koin | **Yes** |

---