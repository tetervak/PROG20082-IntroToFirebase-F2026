# Part 1: Relational (Room/SQL) vs. Document NoSQL (Firestore) (25 mins)

Cloud Firestore is a cloud-hosted, schemaless **NoSQL document database**. Instead of tables, rows, and foreign-key joins, Firestore stores data as JSON-like **Documents** organized inside **Collections**.

| Concept | Relational (SQL / Room) | Cloud Firestore (NoSQL) |
| --- | --- | --- |
| **Container** | Table (`notes`) | Collection (`notes`) |
| **Record** | Row | Document (identified by a unique string ID) |
| **Fields** | Fixed columns defined by schema | Flexible key-value pairs (strings, numbers, maps, arrays, timestamps) |
| **Relationships** | Foreign keys + `JOIN` queries | **Subcollections** (`users/{uid}/notes/{noteId}`) or **denormalization** (duplicating read-heavy fields) |
| **Query Cost** | Scales with table size if unindexed | Scales with the **size of the result set**, not the total collection size (every field is indexed by default) |

### Structuring Per-User Data

For a personal notes app, there are two common patterns:

1. **Top-level collection with a `userId` field:** `notes/{noteId}` where each document contains `userId: "abc123"`. Easy to query across all notes if you ever add admin/sharing features.
2. **Subcollection under a user document:** `users/{uid}/notes/{noteId}`. Naturally isolates each user's data and simplifies security rules.

In this lecture, we will use a **top-level `notes` collection** with a `userId` field so students practice writing `.whereEqualTo()` queries and ownership-based security rules in Lecture 3.

---