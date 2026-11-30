# Part 1: BaaS vs. Custom Backend Architecture (20 mins)

Until now, your Android apps have either persisted data locally (Room) or consumed a REST API (Retrofit). **Firebase** is a Backend-as-a-Service (BaaS) platform that provides pre-built cloud infrastructure—authentication, NoSQL databases, analytics, and crash reporting—accessed directly from the client via an SDK.

| Aspect | Custom Backend (e.g., Spring Boot + Postgres) | BaaS (Firebase) |
| --- | --- | --- |
| **Setup & Maintenance** | You build, deploy, and scale servers, APIs, and databases. | Managed by Google; zero server code required for basic CRUD/Auth. |
| **Authentication** | Implement password hashing, JWTs, refresh tokens, and reset flows. | Handled by Firebase Auth SDK with built-in token management. |
| **Client Communication** | HTTP requests via Retrofit; polling or WebSockets for live data. | Firebase SDK manages connections, retries, and real-time listeners. |
| **Trade-offs** | Higher initial development time; full control over logic and hosting. | Fast prototyping; **vendor lock-in** and usage-based pricing at scale. |

> **Architectural Rule for This Course:** Treat Firebase as just another **data source** in the Data layer. Your Composables and ViewModels should never import `com.google.firebase.*`.

---