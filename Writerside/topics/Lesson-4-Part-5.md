# Part 5: Hour 3 Hands-On Lab Checklist (60 mins)

1. **Local Emulator Suite:**
* Initialize and start the Auth and Firestore emulators locally (`firebase emulators:start`).
* Add `src/debug/AndroidManifest.xml` and update `firebaseModule` to point to `10.0.2.2`.
* Sign up a test user and add a note in the Android Emulator, then verify the account and document appear in the local Emulator UI (`http://localhost:4000`)—**not** in the cloud Firebase Console.


2. **Crashlytics Test:**
* Add `firebase-crashlytics` and its Gradle plugin via `libs.versions.toml`, and enable Crashlytics in the Firebase Console.
* Temporarily add a debug button in `NotesScreen` that throws `RuntimeException("Test Crashlytics Crash")`.
* Tap the button to crash the app, relaunch the app so the report uploads, and confirm the stack trace appears in the Firebase Console Crashlytics dashboard. Remove the crash button afterward.


3. **Remote Config Live Toggle:**
* In the Firebase Console under **Run → Remote Config**, create `show_announcement_banner` (`true`) and `announcement_text` (`"Maintenance window tonight at 10 PM"`) and click **Publish changes**.
* Relaunch the app and verify the announcement banner renders at the top of `NotesScreen`.
* Flip `show_announcement_banner` to `false`, publish, relaunch, and confirm the banner disappears without rebuilding the APK.

---