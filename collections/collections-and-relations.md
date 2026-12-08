# Collections and Relations (Database Design)

The Feedback Collection Management System stores everything in **5 collections** in MongoDB. This page shows each collection's fields, what is **embedded** inside a document, and how collections **refer** to each other. It is the MongoDB version of an ER diagram.

| Collection | What it holds |
|---|---|
| `users` | accounts: role `USER` or `ADMIN`, BCrypt password hash |
| `feedbacks` | submitted feedback, with its edit deadline and its own edit history |
| `audit_logs` | who did what and when (append-only) |
| `feedback_config` | one settings document: the edit window in minutes (default 15) |
| `revoked_tokens` | logged-out JWTs; each row is deleted automatically by a TTL index |

---

## Why each collection exists

| Collection | Its job | Without it | Written when | Read when |
|---|---|---|---|---|
| `users` | Knows **who** can log in and with which **role**. | No login, no roles, no way to say who submitted a feedback. | register; login (`lastLoginAt`); submit feedback (`feedbackCount`) | every login; submit (to copy the name) |
| `feedbacks` | The **core data**: the feedback, its `editableUntil` deadline and its edit history. | There is nothing to submit, edit or review. | submit; edit | USER's "my feedback" list; ADMIN's list of all feedback |
| `audit_logs` | A permanent record of important actions, including **rejected late edits**. | No proof that the 15-minute rule is enforced, and logins would leave no trace. | after every important action (never updated, never deleted) | investigations; showing evaluators the rule works |
| `feedback_config` | Keeps the **edit window in the database**, not hard-coded. | The 15 minutes would be fixed in Java. | first feedback submit (seeded from `EDIT_WINDOW_MINUTES`) | every submit (to compute `editableUntil`) |
| `revoked_tokens` | Makes **logout** work. A JWT stays valid until it expires, so logged-out tokens are listed here. A TTL index removes each row when the token would have expired anyway. | A logged-out token would keep working. | logout | every API call (the JWT filter checks it) |

**Why `editHistory` is not a collection of its own** but `audit_logs` is: `editHistory` is small (one entry per edit, usually 0 to 3), and always shown with its feedback, so it lives inside it. `audit_logs` covers everything (logins too), grows forever and must never change, so it gets its own collection.

---

## The diagram

**How to read it**

- A **box** is a collection (UPPER CASE) or an object embedded inside a document (lower case, e.g. `user_ref`).
- A **solid line** means **embedded**: the data is stored *inside* the parent document. No join is needed.
- A **dashed line** means **reference**: a field holds the `_id` (or another key) of a document in another collection. Reading the other side needs a second query or a `$lookup`.
- Line-end symbols are the counts: `||` exactly one, `o|` zero or one, `|{` one or more, `o{` zero or more.
- `PK` = primary key (`_id`), `FK` = holds a reference, `UK` = unique index.

To edit the diagram, paste the code below into https://mermaid.live. GitHub, IntelliJ and VS Code (with a Mermaid preview extension) also draw it directly.

```mermaid
erDiagram
    USERS {
        ObjectId _id PK
        string name
        string email UK "stored lowercase"
        string passwordHash "BCrypt, never returned"
        string role "USER, ADMIN"
        bool active
        int feedbackCount "total feedback submitted"
        date lastLoginAt
        date createdAt
        date updatedAt
        long version
    }

    FEEDBACKS {
        ObjectId _id PK
        string title
        string message
        string category "GENERAL, COURSE, FACILITY, SUPPORT, OTHER"
        int rating "1 to 5"
        object submittedBy FK "embedded user_ref"
        date submittedAt "server time, set on create"
        date editableUntil "submittedAt + editWindowMinutes (15)"
        bool edited
        date lastEditedAt
        int editCount
        array editHistory "embedded entries"
        date createdAt
        date updatedAt
        long version
    }

    user_ref {
        ObjectId userId FK "users._id"
        string name "copy of users.name"
    }

    actor_ref {
        ObjectId userId FK "users._id, null for failed login"
        string name
        string email
        string role "USER, ADMIN"
    }

    feedback_edit_entry {
        string oldTitle
        string oldMessage
        int oldRating
        object editedBy FK "embedded actor_ref"
        date editedAt "must be <= editableUntil"
    }

    AUDIT_LOGS {
        ObjectId _id PK
        string action "FEEDBACK_CREATED, FEEDBACK_EDITED, EDIT_REJECTED_EXPIRED, LOGIN_SUCCESS ..."
        object actor FK "embedded actor_ref"
        string entityType "USER, FEEDBACK, AUTH"
        string entityId "feedback id, user id or email"
        object details "free-form"
        date at
    }

    FEEDBACK_CONFIG {
        string _id PK "FEEDBACK_CONFIG"
        int editWindowMinutes "default 15, seeded from EDIT_WINDOW_MINUTES"
        object updatedBy FK "embedded actor_ref"
        date updatedAt
        long version
    }

    REVOKED_TOKENS {
        ObjectId _id PK
        string jti UK "token id"
        ObjectId userId FK "users._id"
        date revokedAt
        date expiresAt "TTL index deletes the row"
    }

    FEEDBACKS ||--|| user_ref : "1:1 · submittedBy (embedded)"
    FEEDBACKS ||--o{ feedback_edit_entry : "1:M · editHistory[] (embedded)"
    feedback_edit_entry ||--|| actor_ref : "1:1 · editedBy (embedded)"
    AUDIT_LOGS ||--|| actor_ref : "1:1 · actor (embedded)"
    FEEDBACK_CONFIG |o--o| actor_ref : "1:1 · updatedBy (embedded)"

    USERS ||..o{ user_ref : "1:M · submittedBy.userId"
    USERS |o..o{ actor_ref : "1:M · userId"
    USERS ||..o{ REVOKED_TOKENS : "1:M · userId"
    FEEDBACKS ||..o{ AUDIT_LOGS : "1:M · entityId = feedback _id"
    FEEDBACK_CONFIG ||..o{ FEEDBACKS : "1:M · editWindowMinutes applied at submit"
```

---
