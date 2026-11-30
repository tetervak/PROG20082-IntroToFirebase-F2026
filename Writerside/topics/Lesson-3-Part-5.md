# Part 5: Firestore Security Rules (35 mins)

**Core Principle:** Never trust client-side code. Anyone with your `google-services.json` and a REST client can send arbitrary HTTP requests directly to your Firestore database. **Security Rules** run on Google's servers and evaluate every single read and write request before it touches your data.

### Anatomy of a Security Rule

In the Firebase Console, go to **Firestore Database → Rules**:

```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {

    // Deny everything by default
    match /{document=**} {
      allow read, write: if false;
    }

    // Rules for the "notes" collection
    match /notes/{noteId} {
      // Helper: is the user signed in?
      function isSignedIn() {
        return request.auth != null;
      }

      // Helper: does the existing document belong to this user?
      function isOwner() {
        return isSignedIn() && request.auth.uid == resource.data.userId;
      }

      // Helper: basic schema validation for incoming data
      function isValidNote() {
        let data = request.resource.data;
        return data.title is string
            && data.title.size() > 0
            && data.title.size() <= 100
            && data.content is string
            && data.content.size() <= 5000;
      }

      // Read & Delete: only the owner of the existing document
      allow read, delete: if isOwner();

      // Create: user must be signed in, set userId to their own UID, and pass validation
      allow create: if isSignedIn()
                    && request.resource.data.userId == request.auth.uid
                    && isValidNote();

      // Update: must own existing doc, cannot change ownership, and must pass validation
      allow update: if isOwner()
                    && request.resource.data.userId == resource.data.userId
                    && isValidNote();
    }
  }
}

```

### Key Variables to Explain

* `request.auth`: The authenticated user's token (`request.auth.uid`), or `null` if signed out.
* `resource.data`: The document **currently stored** in Firestore (available on `read`, `update`, `delete`).
* `request.resource.data`: The **incoming** document payload being written (available on `create`, `update`).

### The #1 Student Gotcha: "Rules Are Not Filters"

Firestore Security Rules do **not** filter query results—they evaluate whether the query itself is provably safe.

* **Fails with `PERMISSION_DENIED`:** `notesCollection.get()` — even if every document currently in the collection belongs to the signed-in user, the query asks for *all* notes, which violates `allow read: if isOwner()`.
* **Succeeds:** `notesCollection.whereEqualTo("userId", uid).get()` — the query explicitly proves it will only ever request documents where `userId == request.auth.uid`.

---
