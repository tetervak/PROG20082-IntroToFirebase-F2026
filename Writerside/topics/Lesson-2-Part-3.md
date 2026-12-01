# Part 3: Data Modeling with Kotlin Data Classes (25 mins)

Firestore deserializes documents into Kotlin objects using **reflection**, which requires a **public no-argument constructor**. In Kotlin, you satisfy this by giving every property a default value.

To keep our domain layer free of Firebase imports, we separate the **Firestore DTO** (Data layer) from the **Domain Model** (Domain layer).

### Domain Model (Pure Kotlin)

```kotlin
package ca.tetervak.firebaselessons.domain.model

data class Note(
    val id: String = "",
    val userId: String = "",
    val title: String = "",
    val content: String = "",
    val updatedAtMillis: Long = 0L
)

```

### Firestore DTO (Data Layer)

```kotlin
package ca.tetervak.firebaselessons.data.model

import com.google.firebase.Timestamp
import com.google.firebase.firestore.DocumentId
import com.google.firebase.firestore.ServerTimestamp

import ca.tetervak.firebaselessons.domain.model.Note

data class NoteDto(
    @DocumentId
    val id: String = "",
    val userId: String = "",
    val title: String = "",
    val content: String = "",
    @ServerTimestamp
    val updatedAt: Timestamp? = null
)

fun NoteDto.toDomainModel(): Note = Note(
    id = id,
    userId = userId,
    title = title,
    content = content,
    updatedAtMillis = updatedAt?.toDate()?.time ?: 0L
)

fun Note.toDto(): NoteDto = NoteDto(
    id = id,
    userId = userId,
    title = title,
    content = content,
    updatedAt = null // Setting null tells Firestore to populate @ServerTimestamp on write
)

```

### Key Annotations to Highlight

* **`@DocumentId`:** Automatically populates `id` with the Firestore document's ID when reading, and prevents Firestore from writing a redundant `"id"` field inside the document body.
* **`@ServerTimestamp`:** When the property is `null` on write, Firestore fills it with the **server's** authoritative clock rather than trusting the device's local clock.

---
