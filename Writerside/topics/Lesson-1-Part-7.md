# Part 7: Hour 3 Hands-On Lab Checklist (60 mins)

Have students implement the following in class:

1. Create a Firebase project, add `google-services.json`, and enable Email/Password authentication.
2. Implement `AuthUser`, `AuthRepository`, `FirebaseAuthRepository`, and `firebaseModule` in Koin.
3. Build/Verify `AuthScreen` in Jetpack Compose with:
* Email and password `OutlinedTextField`s (using `PasswordVisualTransformation`).
* Client-side validation (non-empty email, password at least 6 characters—Firebase's minimum).
* A `CircularProgressIndicator` when `uiState.isLoading` is true.
* Error banner displaying `uiState.errorMessage`.
4. Build/Verify a minimal `HomeScreen` displaying the signed-in user's email, UID, and a **Sign Out** button.
5. **Verification:** Sign up a new user in the app, confirm the account appears in the Firebase Console under **Authentication → Users**, restart the app to verify the session persists automatically, and test signing out.